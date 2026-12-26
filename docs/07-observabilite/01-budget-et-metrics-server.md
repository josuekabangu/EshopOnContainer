# 01 — Pourquoi l'observabilité, le budget du laboratoire et `metrics-server`

## 1. Objectif

Jusqu'ici, on sait **si** eShop tourne : Argo CD dit `Healthy`, les sondes de Kubernetes redémarrent un service bloqué. On ne sait pas **comment** il tourne : combien de mémoire consomme chaque service, combien de requêtes il reçoit, combien de temps elles prennent, ce qui s'est passé avant une panne. Cette série ajoute ces réponses au laboratoire.

Ce premier guide pose le pourquoi, mesure ce que le laboratoire peut encore accueillir, et installe le plus petit composant, `metrics-server`, qui donne la consommation actuelle des nœuds et des pods. C'est aussi le premier outil ajouté par un simple fichier dans `argocd/`, grâce à l'Application racine ([06-gitops/05](../06-gitops/05-application-racine.md)).

**État au 11 décembre 2026 :** `metrics-server` est déployé par Argo CD depuis la fusion de la PR n°21, sans aucune commande de déploiement. `kubectl top` répond pour les deux nœuds et les 12 pods d'eShop. Le budget mesuré laisse la place à une pile légère sur le Worker ; c'est le **CPU**, pas la mémoire, qui limitera.

## 2. Ce que l'observabilité apporte

| Signal | Question à laquelle il répond | Outil prévu dans cette série |
|---|---|---|
| **Métriques** | Combien ? À quelle vitesse ? (mémoire, requêtes par seconde, latence, erreurs) | `metrics-server` pour l'instant présent ; Prometheus pour l'historique |
| **Journaux** | Que s'est-il passé, ligne par ligne, dans quel service ? | Loki, alimenté par Grafana Alloy |
| **Traces** | Par quels services une commande est-elle passée, et lequel a été lent ? | Tempo, si le budget le permet |
| **Alertes** | Qui prévenir, et quand, sans regarder les tableaux ? | Alertmanager, avec Prometheus |
| **Tableaux** | Tout cela lisible au même endroit | Grafana |

Sans ces signaux, un incident se diagnostique avec `kubectl logs` et `kubectl describe`, pod par pod, et seulement pour le présent : un pod redémarré a perdu ses journaux, et rien ne dit ce qu'il consommait avant de tomber.

### Ce qu'eShop fournit déjà

eShop est instrumenté avec **OpenTelemetry** dans son projet commun, [Extensions.cs](../../application/eShop/src/eShop.ServiceDefaults/Extensions.cs) : métriques d'ASP.NET Core, du client HTTP et du runtime .NET, traces des requêtes (HTTP et gRPC), journaux. Tout est exporté en OTLP dès que la variable `OTEL_EXPORTER_OTLP_ENDPOINT` est définie. Les métriques et les traces de l'application ne demandent donc **aucune modification de son code** : un collecteur dans le cluster et quelques variables dans le chart commun suffisent ([guide 03](03-collecteur-opentelemetry.md) et [guide 04](04-mesures-eshop.md)).

## 3. Le budget du laboratoire

Les outils d'observabilité tournent sur les mêmes machines qu'eShop. Avant d'en choisir, on mesure ce qui reste. Mesures du 11 décembre 2026, depuis WSL2 :

```bash
ssh kube-worker 'free -m'
ssh kube-control 'free -m'
kubectl describe nodes | grep -A8 "Allocated resources"
```

### La mémoire de chaque machine

| Nœud | Total | `used` | `buff/cache` | `available` |
|---|---|---|---|---|
| `kube-control` | 2968 Mo | 1728 Mo | 1152 Mo | **1050 Mo** |
| `kube-worker` | 5922 Mo | 1773 Mo | 3980 Mo | **3495 Mo** |

La colonne à lire est `available`, pas `free` (167 Mo sur le Worker). Le noyau utilise la mémoire libre comme cache de fichiers (`buff/cache`) et la rend dès qu'un programme en a besoin. Il n'y a pas de *swap* : si la mémoire manque vraiment, le noyau arrête un processus (*OOM killer*).

### Ce que Kubernetes a réservé

Kubernetes ne place pas un pod selon la mémoire libre, mais selon les **requests** déjà réservées sur chaque nœud :

| Nœud | CPU réservé | Mémoire réservée | Limites mémoire |
|---|---|---|---|
| `kube-control` | 1100m (55 %) | 240 Mi (8 %) | 340 Mi (11 %) |
| `kube-worker` | 1160m (57 %) | 2400 Mi (41 %) | **8448 Mi (145 %)** |

| Lecture | Conséquence |
|---|---|
| Mémoire réservée du Worker à 41 % | Environ 1 Go de *requests* d'observabilité le porterait vers 58 % : la mémoire passe |
| CPU réservé du Worker à 57 % | Il reste 840m sur 2 vCPU. Chaque outil devra déclarer des *requests* CPU basses et explicites : les valeurs par défaut de certains charts suffiraient à bloquer le placement |
| `kube-control` | Le *taint* du control-plane n'y laisse venir que les `DaemonSet` (un agent par nœud). Il reste 1 Go disponible, pour des agents d'environ 100 Mo |
| Limites à 145 % | La somme des limites dépasse la mémoire du Worker : si tous les pods montaient en même temps à leur limite, il en manquerait. Ce **surengagement** est courant et accepté, mais il doit être surveillé : ce sera l'une des premières alertes de la série |

D'où vient ce 145 % : les 9 services ont chacun une limite de 512 Mi (4608 Mi), PostgreSQL 512 Mi, RabbitMQ 1 Gi, Redis 1280 Mi, auxquels s'ajoutent les composants du système.

### La décision

Pas de reconstruction du laboratoire avec plus de mémoire : une pile **réglée au plus juste** tient sur le Worker.

| Composant prévu | Mémoire visée |
|---|---|
| Prometheus, rétention courte | 400 à 600 Mo |
| Grafana | ~150 Mo |
| Opérateur et `kube-state-metrics` | ~100 Mo |
| Collecteur OpenTelemetry | ~100 Mo |
| Loki, en un seul binaire | ~200 Mo |
| Alloy et `node-exporter`, par nœud | ~100 Mo |
| **Total sur le Worker** | **environ 1,1 à 1,3 Go**, sur 3,4 Go disponibles |

Les traces (Tempo) restent optionnelles : elles seront décidées une fois les autres en place et mesurées.

## 4. `metrics-server`

### Son rôle

`metrics-server` interroge le **kubelet** de chaque nœud, qui connaît la consommation de chaque conteneur, et expose le résultat dans l'API de Kubernetes sous `metrics.k8s.io`. C'est cette API que lisent `kubectl top` et l'autoscaling des pods (`HorizontalPodAutoscaler`).

Il ne garde **que la dernière mesure** : pas d'historique, pas de graphique, pas d'alerte. Il répond à « combien maintenant ? » ; Prometheus répondra à « combien hier à 14 h ? ».

### Le fichier `argocd/metrics-server.yaml`

```yaml
# metrics-server : l'usage CPU et mémoire des nœuds et des pods (kubectl top, autoscaling).
# Chart publié par ses auteurs ; valeurs dans ce dépôt (sources multiples, liées par ref)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: metrics-server
  namespace: argocd
spec:
  project: default
  sources:
    - repoURL: https://kubernetes-sigs.github.io/metrics-server/
      chart: metrics-server
      targetRevision: 3.14.0
      helm:
        releaseName: metrics-server
        valueFiles:
          - $depot/observability/metrics-server/values.yaml
    - repoURL: https://github.com/josuekabangu/EshopOnContainer.git
      targetRevision: main
      ref: depot
  destination:
    server: https://kubernetes.default.svc
    namespace: kube-system
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - ServerSideApply=true
```

| Élément | Rôle |
|---|---|
| `sources`, au pluriel | Deux sources pour une seule application : le chart vient du dépôt Helm de ses auteurs, les valeurs de **notre** dépôt |
| `chart`, `targetRevision: 3.14.0` | Le chart officiel, version épinglée : 3.14.0 (application 0.9.0), la dernière publiée, le 19 août 2026. Une nouvelle version demande une PR qui change ce numéro |
| `ref: depot` | La seconde source ne déploie rien : elle donne un nom à notre dépôt, que la première utilise |
| `$depot/observability/…` | Le chemin du fichier de valeurs dans notre dépôt. Pas de copie du chart chez nous, pas de valeurs écrites dans `argocd/` |
| `namespace: kube-system` | L'emplacement habituel de `metrics-server`, à côté des autres composants du cluster |

Pas de `CreateNamespace` : `kube-system` existe toujours.

### Le fichier `observability/metrics-server/values.yaml`

```yaml
# Les kubelets de kubeadm ont des certificats auto-signés : sans cette option, metrics-server refuse de les interroger.
# Limite du laboratoire ; la solution propre (serverTLSBootstrap + approbation des certificats) est pour la série sécurité
args:
  - --kubelet-insecure-tls

# Le CPU est la ressource rare du worker (57 % réservés) : réservation basse, explicite
resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    memory: 128Mi
```

| Réglage | Pourquoi |
|---|---|
| `--kubelet-insecure-tls` | Avec kubeadm, chaque kubelet présente un certificat qu'il a signé lui-même, que `metrics-server` ne peut pas vérifier. Sans cette option, l'API reste indisponible (`AVAILABLE False`) |
| `requests` basses | Le chart demande par défaut 100m de CPU et 200 Mi de mémoire, bien plus que le besoin d'un cluster de deux nœuds |
| Limite mémoire, pas de limite CPU | Même règle que les services d'eShop : une limite CPU ralentit sans rien protéger, une limite mémoire empêche un composant de prendre la mémoire des autres |

## 5. Les preuves (11 décembre 2026)

| Étape | Résultat |
|---|---|
| PR n°21, deux fichiers | Charts n°36 et Images n°41 verts en 13 s (aucun code : tests et constructions ignorés). Fusionnée en `04f1951` ; Charts n°37 vert sur `main` |
| Après la fusion, aucune commande de déploiement | La racine passe sur `04f1951` et crée l'application `metrics-server` : **15** applications `Synced Healthy` |
| Ressources de la racine | `metrics-server eshop` : les deux fichiers d'`argocd/` |
| Pod | `metrics-server-…` `Running`, 0 redémarrage, dans `kube-system` |
| API | `v1beta1.metrics.k8s.io` → `kube-system/metrics-server`, `AVAILABLE True` |
| `kubectl top nodes` | Répond (section 6) |

Ajouter un outil au cluster a demandé exactement ce que l'Application racine promettait : deux fichiers dans une PR.

## 6. Première lecture des mesures

```bash
kubectl top nodes
kubectl -n eshop top pods
```

### Les nœuds

| Nœud | CPU | Mémoire |
|---|---|---|
| `kube-control` | 147m (7 %) | 2010 Mi (70 %) |
| `kube-worker` | 327m (16 %) | 3980 Mi (68 %) |

La mémoire de `kubectl top` n'est pas le `used` de `free -m` : c'est le *working set*, la mémoire utilisée **plus** la partie du cache que le noyau ne peut pas rendre tout de suite. Elle est donc plus haute (3980 Mi contre 1773 Mo de `used` sur le Worker), et c'est sur elle que Kubernetes juge une pression mémoire. Les deux mesures sont justes : elles ne répondent pas à la même question.

### Les pods d'eShop, au repos

| Pod | CPU | Mémoire | *Request* mémoire | Limite mémoire |
|---|---|---|---|---|
| `identity-api` | 1m | 117 Mi | 128 Mi | 512 Mi |
| `ordering-api` | 1m | 111 Mi | 128 Mi | 512 Mi |
| `catalog-api` | 1m | 97 Mi | 128 Mi | 512 Mi |
| `webhooks-api` | 1m | 96 Mi | 128 Mi | 512 Mi |
| `basket-api` | 1m | 69 Mi | 128 Mi | 512 Mi |
| `order-processor` | 1m | 65 Mi | 128 Mi | 512 Mi |
| `webapp` | 1m | 59 Mi | 128 Mi | 512 Mi |
| `webhook-client` | 1m | 48 Mi | 128 Mi | 512 Mi |
| `payment-processor` | 1m | 47 Mi | 128 Mi | 512 Mi |
| `rabbitmq-0` | **91m** | 124 Mi | 256 Mi | 1 Gi |
| `postgres-0` | 6m | 79 Mi | 128 Mi | 512 Mi |
| `redis-0` | 4m | 4 Mi | 64 Mi | 1280 Mi |
| **Total** | | **916 Mi** | 1600 Mi | |

| Lecture | Ce qu'elle dit |
|---|---|
| Les 9 services sous leur *request* de 128 Mi | Les réservations sont bien dimensionnées au repos ; `identity-api` et `ordering-api` en sont proches. Sous charge, ils la dépasseront : c'est permis, la *request* n'est qu'une réservation |
| `rabbitmq-0` à 91m, presque sa *request* de 100m, sans aucune commande en cours | La machine virtuelle Erlang garde des fils d'exécution actifs en attente de travail (*busy waiting*). C'est le plus gros consommateur de CPU d'eShop, au repos. À mesurer de nouveau sous charge avec Prometheus |
| `redis-0` à 4 Mi pour une limite de 1280 Mi | Le panier est presque vide. La limite est placée au-dessus du `--maxmemory 1gb` de Redis, pour qu'il refuse les écritures avant que le noyau ne l'arrête : elle ne dit rien de sa consommation |
| 916 Mi pour eShop entier | Moins que le total des *requests* (1600 Mi), très loin du total des limites. Le risque des 145 % est un risque de pointe, pas de repos |

Ces chiffres sont une photographie, au repos, sans utilisateur. Ils servent de point de départ : Prometheus montrera leur évolution pendant une commande.

## 7. Les erreurs du parcours

### Lire l'état trop tôt

Juste après la fusion, `kubectl -n argocd get applications` ne montrait que 14 applications, et l'API `metrics.k8s.io` répondait `NotFound`. Rien n'était cassé : la liste avait été lue avant que la racine ait relu `main`.

| Indice | Ce qu'il dit |
|---|---|
| `racine` `Synced` | Conforme au dernier commit **qu'elle a lu**, pas forcément au dernier commit de `main` |
| `.status.sync.revision` de la racine | Le commit effectivement lu : c'est lui qu'il faut comparer au commit de fusion |
| `NotFound` sur l'`apiservice`, pas `False` | L'objet n'existe pas encore : rien n'a été déployé. `False` aurait signalé un `metrics-server` déployé mais injoignable (le TLS des kubelets, le plus souvent) |

```bash
kubectl -n argocd get application racine -o jsonpath='{.status.sync.revision}'; echo
```

Quand la question a été posée, la racine était déjà sur `04f1951`, avant le *Refresh* forcé par `argocd.argoproj.io/refresh=normal` : elle avait lu `main` toute seule. Le *Refresh* n'a rien changé, mais il empêche de donner une durée fiable entre la fusion et la création de l'application.

### Une vérification inutile dans la liste des commandes

`git show --stat HEAD`, avant le commit, affichait le dernier commit de `main` (la fusion de la PR n°20), pas ce qui allait être commité. La vérification utile était `git diff --cached --stat` : **2 fichiers**, ce qu'il fallait.

## 8. Les limites

| Limite | Conséquence |
|---|---|
| `--kubelet-insecure-tls` | `metrics-server` ne vérifie pas l'identité des kubelets. La solution propre, `serverTLSBootstrap` sur les kubelets et l'approbation de leurs certificats, est prévue pour la série sécurité |
| Pas d'historique | `metrics-server` ne garde que la dernière mesure : la consommation pendant un incident passé est perdue. C'est le rôle de Prometheus |
| Mesures au repos seulement | Les chiffres de la section 6 ne disent rien d'un pic de charge |
| Les `Application` d'`argocd/` ne sont pas validées par la CI | Une faute dans `metrics-server.yaml` ne se serait vue que dans Argo CD ([06-gitops/05](../06-gitops/05-application-racine.md), section 7) |
| Version du chart épinglée sans suivi | Dependabot ne suit pas les charts déclarés dans une `Application` Argo CD : une nouvelle version de `metrics-server` ne sera pas proposée automatiquement |

## 9. Commandes de référence

```bash
kubectl() { ssh -i $HOME/.ssh/vagrant/kube-control vagrant@192.168.57.10 kubectl "$@"; }

# Mémoire des machines, et réservations de Kubernetes
ssh kube-worker 'free -m'
kubectl describe nodes | grep -A8 "Allocated resources"

# Consommation actuelle
kubectl top nodes
kubectl -n eshop top pods
kubectl -n kube-system top pods -l app.kubernetes.io/name=metrics-server

# L'API de métriques, et la cause si elle est indisponible
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl -n kube-system logs deploy/metrics-server --tail=20

# Le commit effectivement lu par la racine
kubectl -n argocd get application racine -o jsonpath='{.status.sync.revision}'; echo
```

## 10. Étape suivante

Prometheus et Grafana, réglés pour ce budget : l'historique des métriques des nœuds et des pods, et les premiers tableaux ([02 — Prometheus et Grafana](02-prometheus-et-grafana.md)).
