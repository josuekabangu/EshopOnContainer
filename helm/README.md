# Charts Helm

## Rôle

Ce répertoire décrit **tout ce qu'eShop déploie** dans l'espace de noms `eshop` du cluster : les neuf services, leurs trois dépendances et le point d'entrée commun. Il le fait avec **5 charts** et **13 fichiers de valeurs**, un par release.

Personne n'applique ces charts à la main : **Argo CD** les rend et les applique depuis la branche `main` ([argocd/](../argocd/eshop.yaml)). Modifier ce répertoire, c'est modifier le cluster.

## Ce qui a été fait

| Étape | Guide |
|---|---|
| Les manifestes de `kubernetes/`, écrits un par un, remplacés par un chart commun aux neuf services et un fichier de valeurs par service | [04-helm/01](../docs/04-helm/01-chart-commun.md) |
| Les objets qui tournaient déjà repris par Helm, sans recréer les pods ni toucher aux volumes | [04-helm/02](../docs/04-helm/02-reprise.md) |
| Un chart par dépendance (PostgreSQL, Redis, RabbitMQ) et un chart de plateforme pour ce que partagent les services | [04-helm/03](../docs/04-helm/03-dependances-plateforme.md) |
| L'application construite sur un cluster neuf par les seuls charts, avec `deploy.sh` | [04-helm/04](../docs/04-helm/04-deploiement.md) |
| Les étiquettes d'images écrites dans `values/` par la CI, et non plus à la main | [05-ci/02](../docs/05-ci/02-etiquettes-helm.md) |
| Un garde-fou dans le modèle : une étiquette lue comme un nombre arrête le rendu | [05-ci/03](../docs/05-ci/03-tests.md), section 5 |
| Le déploiement confié à Argo CD ; `deploy.sh` conservé comme trace | [06-gitops/02](../docs/06-gitops/02-applicationset.md) |
| Chaque modification vérifiée par la CI : lint, rendu des 13 releases, schémas Kubernetes | [05-ci/05](../docs/05-ci/05-validation-charts.md) |

## Les rôles

### Les charts

| Chart | Releases | Objets produits | Rôle |
|---|---|---|---|
| [eshop-service/](eshop-service/) | 9 : `identity-api`, `catalog-api`, `basket-api`, `ordering-api`, `order-processor`, `payment-processor`, `webhooks-api`, `webapp`, `webhook-client` | `Deployment`, `Service`, `SealedSecret`, `HTTPRoute` (selon les valeurs) | Le chart commun : les neuf services .NET ont la même forme, une correction se fait une fois |
| [eshop-platform/](eshop-platform/) | `eshop-platform` | `Gateway` (classe `eg`), `EnvoyProxy`, `SealedSecret` `ghcr-pull` | Ce que partagent les services : le point d'entrée HTTP et l'accès au registre d'images privé |
| [postgres/](postgres/) | `postgres` | `StatefulSet`, `Service`, `SealedSecret` | Les bases des services, image `pgvector/pgvector`, avec l'extension pgvector du catalogue |
| [redis/](redis/) | `redis` | `StatefulSet`, `Service`, `SealedSecret` | Les paniers de `basket-api` |
| [rabbitmq/](rabbitmq/) | `rabbitmq` | `StatefulSet`, `Service`, `SealedSecret` | Les événements échangés entre services |

### Les fichiers de valeurs : `values/`

Chaque release lit `values/<release>.yaml`, qui complète le `values.yaml` de son chart. C'est **ce qui distingue les 13 déploiements** :

| Valeur (services) | Rôle |
|---|---|
| `image.repository`, `image.tag` | L'image du service sur `ghcr.io`. L'étiquette est le commit qui l'a produite, **écrite par la CI** : ne pas la modifier à la main |
| `port`, `portName`, `probePort` | Le port de l'application ; `basket-api` a un second port réservé aux sondes, car son port principal ne parle que HTTP/2 |
| `route.enabled`, `route.hostname` | Une `HTTPRoute` pour les trois services exposés : `shop.eshop.lab` (`webapp`), `identity.eshop.lab` (`identity-api`), `webhooks.eshop.lab` (`webhook-client`) |
| `waitForRabbitMQ` | Un conteneur d'attente, tant que RabbitMQ ne répond pas, pour les sept services qui en dépendent |
| `env` | Les variables propres au service |
| `encryptedData` | Les secrets du service, **chiffrés** par `kubeseal` : seul le contrôleur Sealed Secrets du cluster peut les déchiffrer |

### Les autres fichiers

| Fichier | Rôle |
|---|---|
| [deploy.sh](deploy.sh) | Le déploiement des 13 releases par Helm, d'avant Argo CD. **Historique** : il refuse de s'exécuter, sauf avec `ESHOP_HELM_DEPLOY=1` sur un cluster sans Argo CD |
| [values/script_gen/generate.sh](values/script_gen/generate.sh) | A produit les fichiers de valeurs des services à partir des manifestes de `kubernetes/`, une seule fois, pour la migration. **Historique** |

## Utilisation

### Voir ce qu'Argo CD va déployer

Depuis la racine du dépôt, avec les mêmes entrées qu'Argo CD :

```bash
helm template basket-api helm/eshop-service -f helm/values/basket-api.yaml -n eshop
```

Pour une autre release : son nom, son chart et son fichier de valeurs. La liste des 13 couples release et chart est dans [argocd/eshop.yaml](../argocd/eshop.yaml).

### Vérifier avant de pousser

```bash
helm lint helm/eshop-service -f helm/values/basket-api.yaml
helm template basket-api helm/eshop-service -f helm/values/basket-api.yaml -n eshop > /dev/null && echo "rendu : OK"
```

La vérification complète, sur les 13 releases et avec `kubeconform`, est décrite dans [docs/05-ci/05-validation-charts.md](../docs/05-ci/05-validation-charts.md), section 4.

### Modifier un déploiement

1. Modifier le chart ou le fichier de valeurs, puis vérifier le rendu en local.
2. Commiter et pousser sur `main`.
3. Le workflow [charts.yml](../.github/workflows/charts.yml) contrôle la modification ; Argo CD l'applique au cluster.

Un secret se chiffre avec `kubeseal` et la clé publique [kubernetes/sealed-secrets-cert.pem](../kubernetes/sealed-secrets-cert.pem) ; seul le résultat chiffré va dans `encryptedData`. Le secret en clair n'est jamais écrit dans le dépôt.

## État actuel

- Les 13 releases sont déployées par Argo CD, synchronisées sur `main`.
- Les étiquettes des neuf services sont mises à jour par la CI à chaque construction d'images.
- Les 13 releases passent `helm lint`, `helm template` et `kubeconform` en mode strict : 39 objets valides, y compris les ressources des CRD.

## Pour aller plus loin

| Sujet | Où |
|---|---|
| Pourquoi un chart commun plutôt qu'un chart par service | [04-helm/01](../docs/04-helm/01-chart-commun.md), section 2 |
| Pourquoi pas les charts publiés de PostgreSQL, Redis ou RabbitMQ | [04-helm/03](../docs/04-helm/03-dependances-plateforme.md), section 2 |
| Les limites des contrôles de la CI sur ces charts | [05-ci/05](../docs/05-ci/05-validation-charts.md), section 8 |
| Les manifestes d'origine, avant Helm | [kubernetes/](../kubernetes/README.md), conservés comme trace |
