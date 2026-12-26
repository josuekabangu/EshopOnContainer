# 05 — Les tableaux de Grafana : ASP.NET Core, versionnés dans le dépôt

## 1. Objectif

Le [guide 04](04-mesures-eshop.md) a fait arriver les mesures d'eShop dans Prometheus, mais elles ne se lisent encore qu'avec des requêtes écrites à la main dans *Explore*. Ce guide ajoute deux **tableaux** à Grafana : les requêtes, la latence et les erreurs de chaque service, au même endroit.

Les tableaux ne sont pas écrits ici : ce sont ceux de l'**équipe .NET**, publiés sur grafana.com. Ils ne sont pas non plus créés dans l'interface de Grafana : leurs fichiers JSON sont **dans le dépôt**, transformés en `ConfigMap` et déployés par Argo CD, comme tout le reste.

**État au 21 décembre 2026 :** l'application `grafana-dashboards` est `Synced Healthy`. Les tableaux **ASP.NET Core** et **ASP.NET Core Endpoint** sont chargés par Grafana et affichent les 9 services. Ils ont été ajoutés par la PR n°35, sans aucune commande de déploiement.

## 2. Le choix des tableaux

| Tableau | Numéro sur grafana.com | Révision | Contenu |
|---|---|---|---|
| **ASP.NET Core** | 19924 | 5, la dernière (avril 2025) | Vue d'un service : requêtes, durées, erreurs, connexions, routes les plus appelées. Environ 29 500 téléchargements |
| **ASP.NET Core Endpoint** | 19925 | 4, la dernière (avril 2025) | Détail d'une route : durées par centile, codes de retour, erreurs |

Pourquoi ceux-là :

| Vérification | Résultat |
|---|---|
| Les métriques utilisées | `http_server_request_duration_seconds_*`, `http_server_active_requests`, `kestrel_active_connections` : exactement celles qu'eShop envoie ([guide 04](04-mesures-eshop.md), section 7) |
| Les labels attendus | `job` et `instance`, ceux que crée le récepteur OTLP ; `http_route` et `http_request_method` pour le second |
| La liste des services en haut du tableau | Construite par `label_values(http_server_active_requests, job)`. Sans cette métrique, le tableau reste vide : elle a été vérifiée avant la PR |
| Le lien entre les deux | Un clic sur une route du premier ouvre le second par son identifiant, `NagEsjE4z`. Il faut donc les deux |

## 3. Comment un fichier JSON devient un tableau

```text
observability/grafana/dashboards/*.json
        │  kustomize (configMapGenerator), exécuté par Argo CD
        ▼
ConfigMap dashboard-aspnetcore…   label grafana_dashboard: "1"   espace de noms monitoring
        │  surveillé par le conteneur grafana-sc-dashboard
        ▼
fichier /tmp/dashboards/aspnetcore.json dans le pod de Grafana
        │  relu par Grafana
        ▼
Dashboards → ASP.NET Core
```

Le chaînon du milieu existe depuis le [guide 02](02-prometheus-et-grafana.md) : le *sidecar* `grafana-sc-dashboard` de `kube-prometheus-stack` surveille les `ConfigMap` portant le label `grafana_dashboard: "1"`, dans **tous** les espaces de noms (`searchNamespace: ALL`, valeur du chart), et seulement des `ConfigMap` (`resource: configmap`, section 6 du guide 02). Il n'y avait rien à changer de ce côté.

## 4. Les fichiers

### Les deux JSON, téléchargés et non écrits

Depuis la racine du dépôt :

```bash
mkdir -p observability/grafana/dashboards
curl -sL https://grafana.com/api/dashboards/19924/revisions/5/download | sed 's/\${DS_PROMETHEUS}/prometheus/g' > observability/grafana/dashboards/aspnetcore.json
curl -sL https://grafana.com/api/dashboards/19925/revisions/4/download | sed 's/\${DS_PROMETHEUS}/prometheus/g' > observability/grafana/dashboards/aspnetcore-endpoint.json
grep -c '\${DS_' observability/grafana/dashboards/*.json
python3 -m json.tool observability/grafana/dashboards/aspnetcore.json > /dev/null && python3 -m json.tool observability/grafana/dashboards/aspnetcore-endpoint.json > /dev/null && echo "JSON valides"
```

| Élément | Rôle |
|---|---|
| `/revisions/5/download`, `/revisions/4/download` | Une révision **précise**, pas « la dernière » : relancer la commande donne le même fichier |
| `sed 's/\${DS_PROMETHEUS}/prometheus/g'` | Un tableau exporté pour grafana.com désigne sa source de données par un paramètre, `${DS_PROMETHEUS}`, que l'interface demande à l'import. Chargé par un fichier, personne ne le remplit : on y met l'identifiant de notre source, `prometheus`, celui que `kube-prometheus-stack` déclare par défaut |
| `grep -c '\${DS_'` | `0` attendu dans chaque fichier : 30 et 24 occurrences remplacées |
| `python3 -m json.tool` | Vérifie que les fichiers sont des JSON valides |

**Obtenu :** `0` pour les deux fichiers, « JSON valides ». Tailles : 34,7 et 25,7 Ko, très loin de la limite d'un `ConfigMap` (1 Mo).

### `observability/grafana/dashboards/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: monitoring
generatorOptions:
  # Noms fixes : sans cela, kustomize ajoute un suffixe qui change à chaque modification du fichier
  disableNameSuffixHash: true
  labels:
    grafana_dashboard: "1"
configMapGenerator:
  - name: dashboard-aspnetcore
    files:
      - aspnetcore.json
  - name: dashboard-aspnetcore-endpoint
    files:
      - aspnetcore-endpoint.json
```

| Réglage | Pourquoi |
|---|---|
| `configMapGenerator` | Fait un `ConfigMap` de chaque fichier, sans recopier le JSON dans du YAML. Mettre à jour un tableau, c'est remplacer son fichier |
| `labels: grafana_dashboard: "1"` | Le label que le *sidecar* surveille. Entre guillemets : c'est la chaîne `"1"`, pas le nombre |
| `disableNameSuffixHash: true` | Par défaut, kustomize ajoute au nom un suffixe calculé sur le contenu, qui change à chaque modification. Utile quand un pod monte le `ConfigMap` et doit redémarrer ; inutile ici, où le *sidecar* suit les changements lui-même |
| `namespace: monitoring` | Avec Grafana. Le *sidecar* lirait aussi ailleurs, mais les tableaux restent rangés avec l'outil qui les affiche |

### `argocd/grafana-dashboards.yaml`

```yaml
spec:
  project: default
  source:
    repoURL: https://github.com/josuekabangu/EshopOnContainer.git
    targetRevision: main
    path: observability/grafana/dashboards
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Une seule source, le dépôt : Argo CD voit `kustomization.yaml` dans le dossier et exécute kustomize lui-même. Rien à installer.

### Les choix

| Choix | Écarté | Pourquoi |
|---|---|---|
| Fichiers JSON dans le dépôt | `gnetId` dans les valeurs de Grafana, qui télécharge le tableau à chaque démarrage | Le tableau est relu en PR et versionné ; le cluster n'a pas besoin de joindre grafana.com |
| kustomize | `ConfigMap` écrits à la main | Le JSON reste un fichier lisible, comparable à celui de grafana.com |
| Une `Application` à part | Les tableaux dans les valeurs de `kube-prometheus-stack` | Ajouter un tableau ne touche pas au chart le plus lourd du cluster : un fichier de plus dans le dossier suffit |
| Tableaux officiels non modifiés | Une copie retouchée, sans les sondes | Les fichiers restent identiques à ceux de grafana.com, à la source de données près : une mise à jour se compare ligne à ligne. La contrepartie est en section 7 |

## 5. La mise en place

| PR | Contenu | Contrôles | Fusion |
|---|---|---|---|
| n°35 | Les deux JSON, `kustomization.yaml`, `argocd/grafana-dashboards.yaml` | 6 contrôles verts | `afb3914`, 21 décembre à 12 h 49 |

### Un commit fait sur `main`

Le premier commit avait été fait alors que la branche active était `main`, et la branche de travail poussée **avant** ce commit. Pendant ce temps, la PR n°34 de Dependabot avait fait avancer `origin/main` de trois commits :

| Branche | Contenu |
|---|---|
| `main` locale | `4b30c09`, puis le commit des tableaux |
| `origin/main` | `4b30c09`, puis les trois commits de la n°34, jusqu'à `6965416` |
| Branche de travail sur GitHub | `4b30c09` : rien de nouveau, aucune PR possible |

`git pull` refusait (« divergent branches »), et `git rebase main` sur la branche de travail ne faisait rien. La réparation, depuis la branche de travail :

```bash
git fetch
git rebase origin/main
git branch -f main origin/main
git push --force-with-lease
```

| Commande | Rôle |
|---|---|
| `git rebase origin/main` | Replace le commit des tableaux au-dessus du vrai `main`, avec une nouvelle empreinte |
| `git branch -f main origin/main` | Remet la `main` locale sur celle de GitHub, sans changer de branche ni toucher aux fichiers. Le commit n'est pas perdu : il est sur la branche de travail |
| `git push --force-with-lease` | Nécessaire après un `rebase`, puisque l'historique de la branche a changé. Il ne touche qu'à cette branche, et refuse si quelqu'un d'autre l'a modifiée entre-temps |

Ce n'était pas la première fois ([guide 02](02-prometheus-et-grafana.md), section 8). La règle : `git switch -c <branche>` **avant** le premier changement, et `git status` affiche le nom de la branche avant chaque `git commit`.

### Après la fusion

```bash
kubectl -n argocd annotate application racine argocd.argoproj.io/refresh=normal --overwrite
kubectl -n argocd get application grafana-dashboards
kubectl -n monitoring get configmap -l grafana_dashboard=1 | grep aspnetcore
kubectl -n monitoring logs deploy/kube-prometheus-stack-grafana -c grafana-sc-dashboard --tail=30 | grep -i aspnetcore
```

| Vérification | Résultat |
|---|---|
| `grafana-dashboards` | `Synced Healthy` |
| `ConfigMap` portant le label | `dashboard-aspnetcore` et `dashboard-aspnetcore-endpoint`, une clé chacun |
| Journaux du *sidecar* | `Writing /tmp/dashboards/aspnetcore.json` à 12 h 50 min 13 s, `aspnetcore-endpoint.json` trois secondes plus tard |
| Grafana, **Dashboards** | Les deux tableaux, en plus de ceux de `kube-prometheus-stack` |

Une minute après la fusion, les tableaux étaient dans Grafana. Grafana n'a pas redémarré.

## 6. Première lecture

### Sans visiteur

Tableau **ASP.NET Core**, sur 5 minutes, vers 12 h 57 :

| Panneau | Valeur | Lecture |
|---|---|---|
| Top 10 Requested Endpoints | `GET /health` 271, `GET /alive` 136, le reste à 0 | Uniquement les sondes |
| Total Requests | 407 | Exactement 271 + 136 |
| Requests Duration | 50ᵉ centile à 2,5 ms, 99ᵉ sous 6 ms | La durée des sondes |
| Errors Rate, Unhandled Exceptions | 0 % et 0 | |

**ASP.NET Core Endpoint**, ouvert directement : *No data*. Le tableau n'était pas en cause. Ouvert sans paramètre, il prend la première route de sa liste, `GET /`. Or .NET ne crée une série qu'à la première requête d'une route ([guide 04](04-mesures-eshop.md), section 7), et aucun visiteur n'avait appelé `/` depuis le démarrage des pods. Après une visite de la boutique, une requête dans *Explore* a montré la série `GET /` sur le pod `webapp` actuel, à partir de 13 h 30, et le tableau s'est rempli.

Ouvert par un clic sur une route du premier tableau, l'usage prévu, il reçoit `job`, `route` et `method` et s'affiche correctement.

### Avec une visite

Même tableau, après une navigation vers 13 h 30 :

| Panneau | Valeur | Lecture |
|---|---|---|
| Total Requests | 454 | Les 407 des sondes et environ 47 requêtes de la visite |
| HTTP Protocol | `http/2` : 5 | Le gRPC de `basket-api`. Tout le reste est en HTTP/1.1 |
| Current Connections | Jusqu'à 22, puis retour vers 0 | La navigation |
| Current Requests | Reste à 1 | Probablement la session Blazor ouverte, comptée comme une requête en cours jusqu'à sa fermeture |
| Errors Rate | 4xx à 3,10 % au plus, 5xx à 0 % | Trois `404` sur `identity-api`, sans route : la même adresse inconnue qu'au guide 04 |
| Requests Duration | 99ᵉ centile à 1,74 s et 99,9ᵉ à 2,42 s entre 13 h 29 et 13 h 30, puis retour sous 100 ms | Voir ci-dessous |

Le pic de 2,4 s coïncide avec la **première visite** depuis le redémarrage des pods, une heure plus tôt. L'hypothèse est un démarrage à froid : compilation du code .NET à la première exécution, ouverture des connexions à PostgreSQL et à RabbitMQ, chargement de la configuration OpenID Connect. **Elle n'est pas vérifiée** : la requête qui devait désigner la route en cause n'a pas été rejouée sur le bon intervalle.

### La mémoire de Grafana

```bash
kubectl -n monitoring top pod -l app.kubernetes.io/name=grafana --containers
```

| Conteneur | Mesuré | Limite | Utilisation |
|---|---|---|---|
| `grafana` | 271 à 283 Mi | 512 Mi | 55 % |
| `grafana-sc-dashboard` | 90 Mi | 192 Mi | 47 % |
| `grafana-sc-datasources` | 78 Mi | 192 Mi | 41 % |

Deux tableaux de plus ne changent rien. Le 16 décembre, `kubectl top pod` avait affiché 447 Mi pour Grafana, pris un temps pour 87 % de sa limite de 512 Mi. C'était une erreur de lecture : 447 Mi était la somme des **trois** conteneurs du pod, alors que la limite de 512 Mi s'applique au seul conteneur `grafana`. D'où l'option `--containers`.

## 7. Les limites

| Limite | Conséquence |
|---|---|
| Les tableaux officiels comptent les sondes | Sans visiteur, ils montrent `/health` et `/alive`. Les totaux de requêtes et les durées mêlent sondes et trafic réel |
| Les sessions `/_blazor` dans les durées | Sur `webapp` et `webhook-client`, une latence haute peut être une session WebSocket longue, pas une requête lente ([guide 04](04-mesures-eshop.md), section 7) |
| Rien sur `order-processor` et `payment-processor` | Ils n'ont que leurs sondes en HTTP |
| Modification impossible dans l'interface | Le chart charge ces tableaux avec `allowUiUpdates: false` : Grafana refuse de les enregistrer. Toute modification passe par le fichier JSON et une PR |
| La CI ne valide ni le JSON ni `kustomization.yaml` | Les vérifications de la section 4, faites à la main, sont les seules avant le cluster |
| Révisions figées | Une nouvelle version sur grafana.com ne sera pas vue sans la chercher. Dependabot ne suit pas ces fichiers |
| Aucune alerte | Les tableaux montrent un problème à qui les regarde, ils ne préviennent personne |

## 8. Commandes de référence

```bash
# L'application et les ConfigMap des tableaux
kubectl -n argocd get application grafana-dashboards
kubectl -n monitoring get configmap -l grafana_dashboard=1

# Le sidecar a-t-il écrit un tableau ?
kubectl -n monitoring logs deploy/kube-prometheus-stack-grafana -c grafana-sc-dashboard --tail=30 | grep -i writing

# La mémoire de chaque conteneur de Grafana
kubectl -n monitoring top pod -l app.kubernetes.io/name=grafana --containers
```

Ajouter un tableau : déposer son JSON dans `observability/grafana/dashboards/`, remplacer `${DS_PROMETHEUS}` par `prometheus`, ajouter une entrée à `configMapGenerator`, puis ouvrir une PR.

## 9. Étape suivante

Deux points restent ouverts depuis le [guide 03](03-collecteur-opentelemetry.md) : le processeur `batch` déprécié du Collector, et les traces et journaux qu'il jette. Les journaux viennent ensuite, avec Loki.
