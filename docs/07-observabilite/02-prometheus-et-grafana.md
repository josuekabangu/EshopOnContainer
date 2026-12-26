# 02 — Prometheus et Grafana : `kube-prometheus-stack`

## 1. Objectif

Le [guide 01](01-budget-et-metrics-server.md) a donné la consommation **actuelle** des nœuds et des pods. Ce guide ajoute l'**historique** et les **tableaux** : Prometheus collecte et garde les métriques, Grafana les affiche. Les deux, avec leurs collecteurs, arrivent par un seul chart, `kube-prometheus-stack`, déclaré comme `metrics-server` : un fichier dans `argocd/`, ses valeurs dans `observability/`.

Le guide montre aussi pourquoi un réglage se **mesure** avant de se figer : deux limites mémoire estimées ont dû être corrigées par deux PR, chiffres à l'appui.

**État au 15 décembre 2026 :** l'application `kube-prometheus-stack` est `Synced Healthy`. Prometheus collecte les deux nœuds, Kubernetes et les 12 pods d'eShop ; aucune cible n'est en échec (`up == 0` ne renvoie rien). Grafana répond à `http://192.168.57.22`, son mot de passe vient d'un `SealedSecret`. Le tout consomme environ 900 Mi de mémoire. Moins d'une heure après sa mise en service, Grafana a signalé un vrai risque que personne n'avait vu : le disque de l'hôte qui porte les VM était plein à 91 % (section 7).

## 2. Ce que contient le chart

| Composant | Rôle | Où il tourne |
|---|---|---|
| **Opérateur Prometheus** | Transforme des objets Kubernetes (`Prometheus`, `ServiceMonitor`, `PrometheusRule`) en configuration de Prometheus | Worker |
| **Prometheus** | Interroge chaque cible toutes les 30 secondes, garde les séries sur disque, évalue les règles | Worker, avec un volume |
| **Grafana** | Les tableaux, la source de données Prometheus déjà déclarée, l'exploration libre | Worker |
| **`node-exporter`** | Les métriques de la machine : CPU, mémoire, disques, réseau | Un pod **par nœud** (`DaemonSet`), control-plane compris |
| **`kube-state-metrics`** | L'état des objets Kubernetes : déploiements, pods, redémarrages, *requests* et limites | Worker |
| Tableaux et règles prêts à l'emploi | Une trentaine de tableaux (`ConfigMap`) et 30 groupes de règles (`PrometheusRule`) | Lus par Grafana et Prometheus |

Les métriques des conteneurs (CPU, mémoire de chaque pod) viennent du kubelet de chaque nœud, interrogé directement par Prometheus.

**Pourquoi ce chart, plutôt que Prometheus et Grafana séparés :** il livre ensemble ce qui doit fonctionner ensemble, avec les tableaux et les règles de la communauté pour Kubernetes. Le prix : un chart volumineux, qui change de version majeure presque chaque semaine (section 8).

## 3. Les fichiers

### `argocd/kube-prometheus-stack.yaml`

```yaml
spec:
  sources:
    - repoURL: https://prometheus-community.github.io/helm-charts
      chart: kube-prometheus-stack
      # Une version majeure presque chaque semaine (changements de CRD) : chaque montée passe par une PR
      targetRevision: 96.2.0
      helm:
        releaseName: kube-prometheus-stack
        valueFiles:
          - $depot/observability/kube-prometheus-stack/values.yaml
    - repoURL: https://github.com/josuekabangu/EshopOnContainer.git
      targetRevision: main
      ref: depot
  destination:
    namespace: monitoring
  syncPolicy:
    syncOptions:
      # Obligatoire : les CRD de Prometheus dépassent la taille permise par un apply classique
      - ServerSideApply=true
      - CreateNamespace=true
```

Même forme que `metrics-server` ([guide 01](01-budget-et-metrics-server.md), section 4) : le chart vient de ses auteurs, les valeurs de ce dépôt.

| Choix | Pourquoi |
|---|---|
| `ServerSideApply=true` | **Nécessaire ici**, pas seulement par cohérence : un `apply` classique recopie tout l'objet dans une annotation limitée à 256 Ko, que les CRD de l'opérateur dépassent |
| `CreateNamespace=true` | `monitoring` n'existe pas sur un cluster neuf |
| Version `96.2.0` épinglée | Publiée le 11 décembre ; la 94, la 95 et la 96 sont sorties en deux semaines |

### `observability/kube-prometheus-stack/values.yaml`

Chaque réglage qui s'écarte du chart y est précédé de sa raison. Les principaux :

| Réglage | Valeur | Pourquoi |
|---|---|---|
| `kubeControllerManager`, `kubeScheduler`, `kubeEtcd`, `kubeProxy` | `enabled: false` | kubeadm les fait écouter sur `127.0.0.1` : Prometheus ne les atteint pas, et le chart déclencherait des alertes `…Down` permanentes. Leurs règles et tableaux disparaissent avec eux |
| `alertmanager.enabled` | `false` | Il arrivera avec le guide des alertes. Les règles sont quand même évaluées, visibles dans Prometheus |
| `prometheusOperator.admissionWebhooks.enabled` | `false` | Ces webhooks reposent sur des `Job` Helm et un certificat généré à chaque rendu : écarts permanents dans Argo CD |
| `prometheusOperator.tls.enabled` | `false` | **Imposé par le précédent** : sans webhooks, plus rien ne crée le certificat de l'opérateur, et le chart refuse de rendre (`fail` explicite dans son template) |
| `prometheusSpec.retention`, `retentionSize` | `2d`, `4GB` | Assez pour comparer hier et aujourd'hui ; `retentionSize` borne le disque si le volume de séries grossit |
| `prometheusSpec.storageSpec` | 5 Gi, `local-path` | Les métriques survivent à un redémarrage du pod, comme les données de PostgreSQL |
| `*SelectorNilUsesHelmValues` | `false` (cinq clés) | Prometheus lit **tous** les `ServiceMonitor`, `PodMonitor` et règles du cluster, pas seulement ceux du chart : un objet ajouté par une autre release est pris en compte sans modifier ce chart. eShop, lui, n'en a pas besoin : il envoie ses mesures en OTLP ([guide 03](03-collecteur-opentelemetry.md)) |
| `grafana.service` | `LoadBalancer`, `192.168.57.22` | Une adresse fixe de MetalLB, comme Argo CD en `.21`, hors du point d'entrée d'eShop ([06-gitops/01](../06-gitops/01-installation.md), section 4) |
| `grafana.sidecar.*.resource` | `configmap` | Section 6 |
| `grafana.testFramework.enabled` | `false` | Le chart ajoute un pod réservé à `helm test`, qu'Argo CD ne lance jamais |
| `grafana.persistence` | Non activé | Tableaux et source de données sont déclarés par le chart : rien à sauvegarder |
| *Requests* et limites de chaque composant | Section 6 | *Requests* CPU basses et explicites, une limite mémoire, pas de limite CPU ([observability/README.md](../../observability/README.md)) |

**Le rendu a été vérifié avant la PR**, avec Helm 4.3.1 dans WSL2 et le chart téléchargé : 94 objets, aucun `Job`, aucun webhook. C'est ce rendu qui a révélé l'obligation de `tls.enabled: false` et le pod de test inutile, avant qu'ils n'atteignent le cluster.

## 4. Le mot de passe de Grafana

Sans réglage, le chart tire un mot de passe au hasard **à chaque rendu**. Argo CD rend le chart à chaque synchronisation : le mot de passe changerait sans cesse, et l'application resterait `OutOfSync`.

Le secret est donc un `SealedSecret`, déclaré dans les valeurs grâce à `extraManifests`, et désigné par `grafana.admin.existingSecret` :

```yaml
grafana:
  admin:
    existingSecret: grafana-admin
    userKey: admin-user
    passwordKey: admin-password

extraManifests:
  - apiVersion: bitnami.com/v1alpha1
    kind: SealedSecret
    metadata:
      name: grafana-admin
      namespace: monitoring
    spec:
      encryptedData:
        admin-user: AgA…        # chiffré
        admin-password: AgA…    # chiffré
```

Le fichier a d'abord été écrit avec deux marqueurs, `A_REMPLACER_PAR_KUBESEAL_USER` et `…_PASS`, puis chacun remplacé par sa valeur chiffrée, depuis la racine du dépôt :

```bash
GF_PASS=$(openssl rand -base64 24)
F=observability/kube-prometheus-stack/values.yaml
C=kubernetes/sealed-secrets-cert.pem
sed -i "s|A_REMPLACER_PAR_KUBESEAL_USER|$(printf '%s' admin | kubeseal --raw --cert $C --namespace monitoring --name grafana-admin --from-file=/dev/stdin)|" "$F"
sed -i "s|A_REMPLACER_PAR_KUBESEAL_PASS|$(printf '%s' "$GF_PASS" | kubeseal --raw --cert $C --namespace monitoring --name grafana-admin --from-file=/dev/stdin)|" "$F"
unset GF_PASS
grep -c A_REMPLACER "$F"
```

| Élément | Rôle |
|---|---|
| `openssl rand` | Tire le mot de passe dans une variable : il ne s'affiche jamais, personne ne le lit |
| `kubeseal --raw` | Chiffre **une seule valeur**, liée à l'espace de noms `monitoring` et au nom `grafana-admin` : elle ne se déchiffre nulle part ailleurs |
| `--cert` | La clé publique du cluster, déjà dans le dépôt ([03-kubernetes/04](../03-kubernetes/04-secrets.md), section 3) : aucun accès au cluster nécessaire |
| `sed -i "s\|…\|…\|"` | Le séparateur `\|` évite les `/` et `+` du base64 |
| `grep -c A_REMPLACER` | `0` attendu : aucun marqueur oublié |

Le mot de passe se retrouve ensuite depuis le cluster, directement dans le presse-papiers de Windows :

```bash
kubectl -n monitoring get secret grafana-admin -o 'jsonpath={.data.admin-password}' | base64 -d | clip.exe
```

## 5. La mise en place

Trois PR, toutes fusionnées après des contrôles verts. Aucune commande de déploiement : la racine a créé l'`Application`, et l'`Application` lit ses valeurs sur `main`.

| PR | Contenu | Contrôles | Fusion |
|---|---|---|---|
| n°23 | `argocd/kube-prometheus-stack.yaml` et `observability/kube-prometheus-stack/values.yaml` | Charts n°39 (18 s), Images n°43 (14 s) ; sur `main`, Charts n°40 (11 s) | `d0586ee`, 14 décembre |
| n°24 | *Sidecars* de Grafana limités aux `ConfigMap`, limite relevée à 192 Mi | Charts n°41 et n°42, Images n°44 et n°45 | `e1be9bf`, 14 décembre |
| n°26 | Mémoire de Grafana relevée à 256 Mi réservés et 512 Mi de limite, d'après mesure | Charts et Images verts | `cda9f42`, 15 décembre |

Les contrôles sont courts : ces fichiers ne touchent aucun chart d'eShop. Images vérifie seulement qu'aucune image n'est concernée.

### Le premier passage

Juste après la fusion de la n°23, la racine n'avait pas encore relu `main` (révision `4e7449b`). Une relecture forcée l'a fait créer l'`Application` :

```bash
kubectl -n argocd annotate application racine argocd.argoproj.io/refresh=normal --overwrite
```

| Moment | `kube-prometheus-stack` | Signification |
|---|---|---|
| Quelques secondes après | `OutOfSync Missing`, révision vide | L'`Application` existe, rien n'est encore appliqué |
| Une minute plus tard | `Synced Degraded`, opération `Succeeded` | Tous les objets acceptés par l'API ; au moins un en mauvaise santé |

L'état `Degraded` venait du pod Grafana : `1/3`, `OOMKilled`, 6 redémarrages en moins de trois minutes. Tout le reste était en place :

| Élément | État |
|---|---|
| Révisions | `96.2.0` et `d0586ee` |
| Prometheus | `2/2 Running`, volume `Bound` de 5 Gi en `local-path` |
| Opérateur, `kube-state-metrics` | `Running`, 0 redémarrage |
| `node-exporter` | Un pod sur chaque nœud, `kube-control` compris |
| Service Grafana | `192.168.57.22`, annoncé par MetalLB depuis `kube-worker` |
| `SealedSecret` `grafana-admin` | Déchiffré : `Secret` présent, 2 clés |

## 6. Les réglages corrigés par la mesure

### Les *sidecars* de Grafana : `OOMKilled` à 96 Mi

Le détail par conteneur, sans caractère spécial pour traverser `ssh` (section 8) :

```bash
kubectl -n monitoring get pod -l app.kubernetes.io/name=grafana -o custom-columns=CONTENEURS:.status.containerStatuses[*].name,RAISON:.status.containerStatuses[*].lastState.terminated.reason,REDEMARRAGES:.status.containerStatuses[*].restartCount
```

```text
CONTENEURS                                            RAISON                REDEMARRAGES
grafana,grafana-sc-dashboard,grafana-sc-datasources   OOMKilled,OOMKilled   0,5,5
```

Grafana lui-même n'avait jamais redémarré. Les deux conteneurs tués chargent les tableaux et la source de données depuis des `ConfigMap`. Leur limite de 96 Mi avait été **estimée, pas mesurée**.

Le rendu du chart a donné la cause : chaque *sidecar* tournait avec `RESOURCE=both` et `NAMESPACE=ALL`. Il surveillait **tous les `ConfigMap` et tous les `Secret` de tous les espaces de noms** et gardait leur contenu en mémoire pour y chercher son étiquette, y compris les secrets d'Argo CD et d'eShop. Or tout ce qu'il doit charger est en `ConfigMap` : les tableaux et la source de données.

Correction, PR n°24 :

```yaml
  sidecar:
    dashboards:
      resource: configmap
    datasources:
      resource: configmap
```

Deux gains : moins de mémoire, et un accès plus étroit au cluster. Ces conteneurs ne lisent plus aucun secret.

### Grafana : 93 % de sa limite au repos

Une fois le pod stable, la mesure de chaque conteneur :

```bash
kubectl -n monitoring top pod --containers
```

| Conteneur | 14 décembre | Limite d'alors | 15 décembre | Limite actuelle |
|---|---|---|---|---|
| `grafana` | **237 Mi** | **256 Mi (93 %)** | 298 Mi | 512 Mi (58 %) |
| `grafana-sc-dashboard` | 81 Mi | 192 Mi | 78 Mi | 192 Mi |
| `grafana-sc-datasources` | 85 Mi | 192 Mi | 78 Mi | 192 Mi |
| `prometheus` | 339 Mi | 1 Gi | 369 Mi | 1 Gi |
| `config-reloader` | 11 Mi | 32 Mi | 10 Mi | 32 Mi |
| Opérateur | 23 Mi | 128 Mi | 27 Mi | 128 Mi |
| `kube-state-metrics` | 19 Mi | 128 Mi | 21 Mi | 128 Mi |
| `node-exporter` (×2) | 10 Mi | 64 Mi | 13 et 11 Mi | 64 Mi |

Deux constats ont donné la PR n°26 :

- Grafana tournait à 93 % de sa limite **sans qu'aucune page n'ait été ouverte**. Le lendemain, après quelques consultations, il était à 298 Mi : avec l'ancienne limite, il aurait été tué. Réservation portée à 256 Mi, limite à 512 Mi.
- Les *sidecars* consomment environ 80 Mi même limités aux `ConfigMap` : 96 Mi ne couvraient pas leur pic de démarrage. La limite reste à 192 Mi, au lieu d'être resserrée comme prévu d'abord.

Total du chart : environ **815 Mi** le 14 décembre, **905 Mi** le 15, dans l'enveloppe prévue au [guide 01](01-budget-et-metrics-server.md), section 3 (0,8 à 1 Go). CPU réservé : environ 255m sur le Worker, 25m sur le control-plane (`node-exporter`).

## 7. Première lecture dans Grafana

Connexion : `http://192.168.57.22`, compte `admin`, mot de passe copié par la commande de la section 4.

| Vérification | Résultat | Ce que ça prouve |
|---|---|---|
| *Explore*, `up == 0` | *No data* | Toutes les cibles répondent |
| Tableau **Node Exporter / Nodes**, `192.168.57.10` | CPU vers 5 %, mémoire 73,4 %, `/` à 28,6 % ; interfaces `eth0`, `eth1`, `cali…`, `tunl0` | `node-exporter` voit la machine, réseau de Calico compris |
| Tableau **Kubernetes / Compute Resources / Namespace (Pods)**, `eshop` | CPU à 11,9 % des *requests* ; mémoire à 55,5 % des *requests* et 12 % des limites | Les métriques des conteneurs et de `kube-state-metrics` arrivent |
| Même tableau, `argocd` | Les pods d'Argo CD et leur consommation | Tous les espaces de noms sont couverts |

« CPU Utilisation (from limits) : *No data* » est normal : les services n'ont pas de limite CPU, il n'y a rien à diviser.

Première information utile sur eShop : trois services sont proches de leur *request* mémoire de 128 Mi, `identity-api` (79 %), `webhooks-api` (77 %) et `catalog-api` (72 %). Ce n'est pas un risque, leur limite est à 512 Mi, mais c'est la base d'un futur réglage.

### Le disque de l'hôte, plein à 91 %

La page d'accueil de Grafana affichait : « 2 hosts above 90% disk · 192.168.57.10 at 91% ». Sur les nœuds, pourtant, rien d'anormal :

```bash
kubectl describe nodes | grep -E '^Name:|DiskPressure'
ssh -i $HOME/.ssh/vagrant/kube-control vagrant@192.168.57.10 df -h -x tmpfs -x overlay -x devtmpfs
```

| Nœud | `/` (31 Go) | `DiskPressure` |
|---|---|---|
| `kube-control` | 25 % | `False` |
| `kube-worker` | 53 % | `False` |

La requête qui a trouvé le montage en cause, dans *Explore* :

```promql
100 * (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) > 90
```

Résultat : `mountpoint="/vagrant"`, `fstype="fuse.vmhgfs-fuse"`, 90,9077 % sur les **deux** nœuds. Ce n'est pas un disque des VM, mais le dossier du projet sur l'hôte Windows, partagé par Vagrant. Les deux nœuds mesuraient le même disque.

Ce disque porte aussi les **disques virtuels des deux VM**, au format VMware, qui grossissent avec l'usage : 8,9 Go et 18,7 Go, avec encore ~36 Go de croissance possible, pour 21,6 Go libres. Plein, il aurait fait suspendre les VM par VMware : tout le cluster arrêté.

Après libération d'environ 33 Go sur l'hôte : 54,3 Go libres, 77 % d'occupation, et la série a disparu de la requête (`> 90`).

**Ce montage reste mesuré, volontairement.** Ce n'est pas une fausse alerte à faire taire : c'est le seul signal qui voit le disque dont dépend tout le laboratoire.

## 8. Les erreurs du parcours

| Erreur | Conséquence | Correction |
|---|---|---|
| Limites mémoire de Grafana et de ses *sidecars* estimées, pas mesurées | `OOMKilled` en boucle, puis Grafana à 93 % de sa limite | Deux PR, n°24 et n°26, chiffres de `kubectl top --containers` à l'appui. Règle retenue : une limite se fixe après une mesure |
| Espaces dans une expression jsonpath : `'{.status.sync.revision} {.status.sync.status}'` | La fonction `kubectl` passe par `ssh`, dont le shell distant redécoupe la commande : `kubectl` a cherché des applications nommées `{.status.sync.status}` | Même piège qu'en [06-gitops/05](../06-gitops/05-application-racine.md), section 6 |
| Des `;` dans une expression jsonpath : `'{range …}{.name}={…};{end}'` | Le shell distant les a lus comme des fins de commande, puis a tenté d'exécuter `{end}` | `-o custom-columns=…` : aucun caractère spécial à protéger |
| `REV <none>` pris pour une absence de synchronisation | Une `Application` à plusieurs sources range ses révisions dans `.status.sync.revisions`, au pluriel | `-o jsonpath='{.status.sync.revisions}'` : `["96.2.0","d0586ee…"]` |
| État lu juste après la fusion | `NotFound`, puis `Missing` : Argo CD n'avait pas encore lu `main` | Vérifier d'abord la révision de la racine, forcer une relecture si besoin ([guide 01](01-budget-et-metrics-server.md), section 7) |
| Lignes `testFramework` supprimées en collant le nouveau bloc `sidecar` | Le pod de test inutile serait revenu | Vu dans le `git diff` avant fusion, rétabli par un second commit sur la même PR (`5c45504`). Les consignes de remplacement doivent nommer la **première et la dernière** ligne à remplacer |
| Modification du fichier avant `git switch main` | `switch` refusé, `pull` lancé sur la branche fusionnée, nouvelle branche créée depuis l'ancienne. Le `main` local, jamais avancé depuis la PR n°22, faisait apparaître le fichier entier comme nouveau dans `git diff main` | Sans gravité : l'ancienne branche était déjà dans `main`, contenu identique. `git branch -f main origin/main` a remis `main` à niveau |

## 9. Les limites

| Limite | Conséquence |
|---|---|
| Contrôleur, ordonnanceur, etcd et kube-proxy non surveillés | Une panne de l'un d'eux ne se voit pas dans Grafana. Les ouvrir demande de modifier kubeadm par Ansible (`bind-address`, `listen-metrics-urls`) |
| Pas d'Alertmanager | Personne n'est prévenu. Le même jour, 9 déploiements d'eShop sont restés bloqués environ quatre heures en `ImagePullBackOff` (jeton du registre expiré, [03-kubernetes/01](../03-kubernetes/01-registre-images.md), section 7) : vus par `kubectl`, pas par une alerte |
| Pas de webhooks d'admission | Une `PrometheusRule` mal écrite est acceptée par l'API et rejetée seulement par Prometheus |
| Grafana en HTTP, un seul compte `admin` | Acceptable sur le réseau privé du laboratoire, pas au-delà |
| Rétention de 2 jours | Pas de comparaison d'une semaine sur l'autre |
| Volume `local-path` | Les métriques sont liées au disque du Worker, et perdues à la reconstruction du laboratoire |
| Les disques des VM sur le même disque que le reste de l'hôte | Sa saturation arrête tout le cluster. Seule la mesure de `/vagrant` la voit venir |
| Chart volumineux, majeures très fréquentes | Chaque montée de version demande de lire les notes de version et de refaire le rendu. Dependabot ne suit pas les charts déclarés dans une `Application` |
| La CI ne valide pas les `Application` des outils | Le rendu local avec Helm, fait avant la PR, est la seule vérification |
| Métriques d'eShop hors du périmètre de ce guide | Ce guide montre la consommation des pods, pas les requêtes, la latence ou les erreurs de chaque service : elles sont traitées aux guides [03](03-collecteur-opentelemetry.md), [04](04-mesures-eshop.md) et [05](05-tableaux-grafana.md) |

## 10. Commandes de référence

```bash
# État de l'application et de ses deux révisions (chart, commit)
kubectl -n argocd get application kube-prometheus-stack -o custom-columns=SYNC:.status.sync.status,HEALTH:.status.health.status
kubectl -n argocd get application kube-prometheus-stack -o jsonpath='{.status.sync.revisions}'; echo

# Les pods, et la mémoire de chaque conteneur
kubectl -n monitoring get pods -o wide
kubectl -n monitoring top pod --containers

# Un conteneur qui redémarre : lequel, et pourquoi
kubectl -n monitoring get pod -l app.kubernetes.io/name=grafana -o custom-columns=CONTENEURS:.status.containerStatuses[*].name,RAISON:.status.containerStatuses[*].lastState.terminated.reason,REDEMARRAGES:.status.containerStatuses[*].restartCount

# Le mot de passe de Grafana, dans le presse-papiers de Windows
kubectl -n monitoring get secret grafana-admin -o 'jsonpath={.data.admin-password}' | base64 -d | clip.exe
```

Dans *Explore* de Grafana :

```promql
up == 0
100 * (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) > 90
```

## 11. Étape suivante

Les métriques d'eShop lui-même : requêtes, latences et erreurs de chaque service. eShop les envoie en OTLP à un collecteur OpenTelemetry, qui les transmet au récepteur OTLP de Prometheus ([03 — Le collecteur OpenTelemetry](03-collecteur-opentelemetry.md)).
