# Workflows GitHub Actions

## Rôle

Ce répertoire contient la **CI** d'eShop : deux workflows qui tournent sur GitHub, à chaque push sur `main`.

| Workflow | Déclenché par | Ce qu'il produit |
|---|---|---|
| [images.yml](images.yml) | Le code (`application/`), les `Dockerfile` (`docker/src/`), `.dockerignore`, le workflow lui-même | Les neuf images testées, publiées sur `ghcr.io` et analysées, puis leur étiquette écrite dans `helm/values/` |
| [charts.yml](charts.yml) | Les charts (`helm/`), l'`ApplicationSet` (`argocd/`), le workflow lui-même ; aussi les pull requests | Un verdict sur les charts : lint, rendu des 13 releases, schémas Kubernetes |

Les deux se lancent aussi à la main (`workflow_dispatch`). Ils ne touchent jamais au cluster : c'est **Argo CD** qui déploie ce que `main` contient ([argocd/](../../argocd/README.md)). La CI s'arrête au commit des étiquettes.

## Ce qui a été fait

| Étape | Guide |
|---|---|
| Les neuf images construites et publiées par GitHub Actions, sans jeton personnel | [05-ci/01](../../docs/05-ci/01-construction-images.md) |
| Leur étiquette écrite dans `helm/values/` par un commit du robot, et non plus à la main | [05-ci/02](../../docs/05-ci/02-etiquettes-helm.md) |
| Les tests unitaires lancés avant toute construction | [05-ci/03](../../docs/05-ci/03-tests.md) |
| Chaque image analysée par Trivy : une faille grave corrigeable bloque le déploiement | [05-ci/04](../../docs/05-ci/04-analyse-images.md) |
| Les charts vérifiés : rendu des valeurs du robot avant son commit, et workflow `charts.yml` pour les modifications de `helm/` et `argocd/` | [05-ci/05](../../docs/05-ci/05-validation-charts.md) |

## Les rôles

### `images.yml` : trois jobs à la suite

```text
test  ──►  build (×9, en parallèle)  ──►  update-values
```

Chaque job ne part que si le précédent a réussi : un test rouge, une image qui ne se construit pas ou une faille bloquante, et **aucune étiquette n'est écrite**, donc rien n'est déployé.

| Job | Rôle |
|---|---|
| `test` — Tests unitaires | Les quatre projets de tests unitaires d'eShop, sans base de données ni Docker. Lecture seule |
| `build` — un par service | Construit l'image depuis la racine du dépôt, la publie sur `ghcr.io/<propriétaire>/<service>:<commit>`, puis l'analyse par Trivy. Une faille `CRITICAL` ou `HIGH` qui a un correctif fait échouer le job. Un service en échec n'arrête pas les huit autres |
| `update-values` — Étiquettes dans helm/values | Écrit l'étiquette dans les neuf fichiers de valeurs, vérifie que les charts se rendent avec elles, puis commite et pousse sous le nom `github-actions[bot]`. Seul job à pouvoir écrire dans le dépôt |

Une image refusée par Trivy est **publiée** sur `ghcr.io`, l'analyse se faisant sur l'image publiée, mais elle n'est **jamais déployée** : son étiquette n'est écrite nulle part.

### `charts.yml` : un job

| Étape | Rôle |
|---|---|
| Installer Helm et kubeconform | Versions épinglées, archives vérifiées par leur somme SHA-256 |
| Lire les releases | La liste des 13 couples release et chart vient d'[argocd/eshop.yaml](../../argocd/eshop.yaml) : une release ajoutée à Argo CD est contrôlée d'office |
| Lint et rendu | `helm lint`, puis `helm template` de chaque release, avec les mêmes entrées qu'Argo CD |
| Valider les objets | `kubeconform` en mode strict, pour la version de Kubernetes du cluster, avec les schémas des CRD (`SealedSecret`, `Gateway`, `HTTPRoute`, `EnvoyProxy`) |

Les commits du robot ne déclenchent pas `charts.yml` : un push fait avec le jeton du workflow ne lance aucun autre workflow. C'est pourquoi `update-values` vérifie lui-même le rendu avant de commiter.

### Les règles communes

| Règle | Raison |
|---|---|
| Actions désignées par l'**empreinte de leur commit**, la version en commentaire | Une étiquette comme `v7` peut être déplacée vers un autre code ; une empreinte, non |
| Outils (Helm, kubeconform, image de Trivy) épinglés et vérifiés | Le même outil à chaque exécution, et une archive altérée est refusée |
| `GITHUB_TOKEN` seulement, aucun secret stocké | Le jeton est créé pour l'exécution et expire à sa fin |
| Droits au plus juste | `contents: read` par défaut ; `packages: write` pour publier ; `contents: write` pour le seul job `update-values` |
| `concurrency` sur `images.yml`, sans annulation | Deux exécutions ne se chevauchent jamais, et aucune image publiée ne reste sans étiquette écrite |

## Utilisation

### Suivre une exécution

Dans l'onglet **Actions** du dépôt sur GitHub. Après un push de code, le commit du robot apparaît sur `main` (« CI : images `<commit>` dans helm/values ») : il faut le récupérer avant le prochain push.

```bash
git pull --rebase origin main
```

### Relancer à la main

Onglet **Actions** → le workflow → **Run workflow**. Une relance d'`images.yml` sur un commit déjà traité ne crée pas de nouveau commit : les étiquettes sont déjà à jour.

### Faire bloquer `charts.yml`

Sur un push direct sur `main`, `charts.yml` est une **alarme** : il devient rouge, mais le commit est déjà là et Argo CD l'applique. Pour qu'il soit une **barrière**, la modification passe par une branche et une pull request : le contrôle s'affiche dans la pull request avant la fusion. Tant que `main` n'est pas protégée (« Require status checks to pass »), le bouton de fusion reste actif même avec un contrôle rouge : la barrière dépend de celui qui fusionne.

### Vérifier en local avant de pousser

Les mêmes contrôles que `charts.yml`, depuis WSL2 : [05-ci/05](../../docs/05-ci/05-validation-charts.md), section 4.

## État actuel

- Un push de code passe par les tests, la construction, l'analyse et le rendu des charts avant d'atteindre `helm/values/`. Argo CD déploie ensuite sans intervention.
- Chaque blocage a été prouvé par un essai volontaire : test cassé, règle Trivy durcie, étiquette qui ne se rend pas, chart invalide dans une pull request.
- `main` n'est pas protégée : un push direct reste possible.

## Pour aller plus loin

| Sujet | Où |
|---|---|
| Pourquoi un seul workflow à matrice plutôt qu'un par service | [05-ci/01](../../docs/05-ci/01-construction-images.md), section 2 |
| L'erreur `permission_denied` sur des paquets créés à la main | [05-ci/01](../../docs/05-ci/01-construction-images.md), section 4 |
| Pourquoi l'étiquette est écrite entre guillemets | [05-ci/03](../../docs/05-ci/03-tests.md), section 5 |
| Pourquoi 24 failles par image ne bloquent rien | [05-ci/04](../../docs/05-ci/04-analyse-images.md), section 3 |
| Les trois niveaux de contrôle des charts, et ce qu'aucun ne voit | [05-ci/05](../../docs/05-ci/05-validation-charts.md), sections 2 et 8 |
| Les limites de chaque étape | Section « Les limites » de chaque guide de [05-ci](../../docs/05-ci/) |
