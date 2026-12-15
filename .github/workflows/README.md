# Workflows GitHub Actions

## Rôle

Ce répertoire contient la **CI** d'eShop : deux workflows qui tournent sur GitHub : sur chaque pull request, pour décider si elle peut être fusionnée, puis sur `main` après la fusion.

| Workflow | Déclenché par | Ce qu'il produit |
|---|---|---|
| [images.yml](images.yml) | Sur `main` : le code (`application/`, sauf son `README.md`), les `Dockerfile` (`docker/src/`), `.dockerignore`, `.trivyignore.yaml`, le workflow lui-même. Toutes les pull requests | Sur `main` : les neuf images testées, publiées sur `ghcr.io` et analysées, puis leur étiquette écrite dans `helm/values/`. Sur une pull request : les mêmes tests, constructions et analyses, sans rien publier ; le contrôle `Tests, images et Trivy` est exigé pour fusionner |
| [charts.yml](charts.yml) | Sur `main` : les charts (`helm/`), l'`ApplicationSet` (`argocd/`), le workflow lui-même. Toutes les pull requests | Un verdict sur les charts : lint, rendu des 13 releases, schémas Kubernetes. C'est le contrôle exigé pour fusionner dans `main` |

Les deux se lancent aussi à la main (`workflow_dispatch`). Ils ne touchent jamais au cluster : c'est **Argo CD** qui déploie ce que `main` contient ([argocd/](../../argocd/README.md)). La CI s'arrête au commit des étiquettes.

## Ce qui a été fait

| Étape | Guide |
|---|---|
| Les neuf images construites et publiées par GitHub Actions, sans jeton personnel | [05-ci/01](../../docs/05-ci/01-construction-images.md) |
| Leur étiquette écrite dans `helm/values/` par un commit du robot, et non plus à la main | [05-ci/02](../../docs/05-ci/02-etiquettes-helm.md) |
| Les tests unitaires lancés avant toute construction | [05-ci/03](../../docs/05-ci/03-tests.md) |
| Chaque image analysée par Trivy : une faille grave corrigeable bloque le déploiement | [05-ci/04](../../docs/05-ci/04-analyse-images.md) |
| Les charts vérifiés : rendu des valeurs du robot avant son commit, et workflow `charts.yml` pour les modifications de `helm/` et `argocd/` | [05-ci/05](../../docs/05-ci/05-validation-charts.md) |
| `main` protégée : pull request et contrôle `charts.yml` vert obligatoires ; le robot pousse par une clé de déploiement, seule exception | [05-ci/06](../../docs/05-ci/06-protection-main.md) |
| `images.yml` sur les pull requests, second contrôle obligatoire ; exceptions Trivy datées dans `.trivyignore.yaml` | [05-ci/07](../../docs/05-ci/07-images-sur-pr.md) |
| Images de base désignées par leur empreinte ; Dependabot ([../dependabot.yml](../dependabot.yml)) propose leurs mises à jour et celles des actions | [05-ci/08](../../docs/05-ci/08-dependabot.md) |

## Les rôles

### `images.yml` : cinq jobs

```text
changes ──► test ──► build (×9, en parallèle) ──► update-values (main seulement)
   │          │          │
   └──────────┴──────────┴──► verdict (toujours)
```

Chaque job de la chaîne ne part que si le précédent a réussi : un test rouge, une image qui ne se construit pas ou une faille bloquante, et **aucune étiquette n'est écrite**, donc rien n'est déployé.

| Job | Rôle |
|---|---|
| `changes` — Fichiers modifiés | Sur une pull request, regarde si elle touche au code ou aux images. Sinon, `test` et `build` sont ignorés. Sur `main`, le filtre `paths` a déjà décidé : tout est vérifié |
| `test` — Tests unitaires | Les quatre projets de tests unitaires d'eShop, sans base de données ni Docker. Lecture seule |
| `build` — un par service | Construit l'image depuis la racine du dépôt, la publie sur `ghcr.io/<propriétaire>/<service>:<commit>` (sur une pull request, la garde dans le Docker du runner), puis l'analyse par Trivy. Une faille `CRITICAL` ou `HIGH` qui a un correctif fait échouer le job, sauf exception datée de [.trivyignore.yaml](../../.trivyignore.yaml). Un service en échec n'arrête pas les huit autres |
| `update-values` — Étiquettes dans helm/values | Écrit l'étiquette dans les neuf fichiers de valeurs, vérifie que les charts se rendent avec elles, puis commite et pousse sous le nom `github-actions[bot]`. Seul job à pouvoir écrire dans le dépôt : il entre dans l'environnement `values`, qui lui donne la clé de déploiement. Jamais lancé sur une pull request |
| `verdict` — Tests, images et Trivy | Lancé dans tous les cas, il résume `changes`, `test` et `build` : vert si tout a réussi, ou si rien n'était à vérifier ; rouge sinon. C'est le contrôle exigé par la règle `main` |

Sur `main`, une image refusée par Trivy est **publiée** sur `ghcr.io`, l'analyse se faisant sur l'image publiée, mais elle n'est **jamais déployée** : son étiquette n'est écrite nulle part.

### `charts.yml` : un job

| Étape | Rôle |
|---|---|
| Installer Helm et kubeconform | Versions épinglées, archives vérifiées par leur somme SHA-256 |
| Lire les releases | La liste des 13 couples release et chart vient d'[argocd/eshop.yaml](../../argocd/eshop.yaml) : une release ajoutée à Argo CD est contrôlée d'office |
| Lint et rendu | `helm lint`, puis `helm template` de chaque release, avec les mêmes entrées qu'Argo CD |
| Valider les objets | `kubeconform` en mode strict, pour la version de Kubernetes du cluster, avec les schémas des CRD (`SealedSecret`, `Gateway`, `HTTPRoute`, `EnvoyProxy`) |

Les commits du robot déclenchent aussi `charts.yml` : ils sont poussés par une clé de déploiement, et non par le jeton du workflow, qui ne lance aucun autre workflow. Ce contrôle vient **après** leur arrivée sur `main` ; la barrière, pour eux, reste le rendu fait par `update-values` avant de commiter.

### Les règles communes

| Règle | Raison |
|---|---|
| Actions désignées par l'**empreinte de leur commit**, la version en commentaire | Une étiquette comme `v7` peut être déplacée vers un autre code ; une empreinte, non |
| Mises à jour des actions et des images de base proposées par Dependabot, en pull request | Une empreinte figée ne reçoit plus de correctifs : Dependabot les propose, et chaque PR passe les deux contrôles |
| Outils (Helm, kubeconform, image de Trivy) épinglés et vérifiés | Le même outil à chaque exécution, et une archive altérée est refusée |
| `GITHUB_TOKEN` pour lire et publier | Le jeton est créé pour l'exécution et expire à sa fin |
| Un seul secret stocké : la clé de déploiement `VALUES_DEPLOY_KEY` | Rangée dans l'environnement `values`, réservé à `main` : seul `update-values` la lit, jamais un workflow lancé par une pull request |
| Droits au plus juste | `contents: read` partout, `update-values` compris : son push passe par la clé ; `packages: write` pour publier |
| `concurrency` sur `images.yml`, sans annulation sur `main` | Deux exécutions ne se chevauchent jamais, et aucune image publiée ne reste sans étiquette écrite. Sur une pull request, un nouveau push annule l'exécution en cours |
| Exceptions Trivy datées, dans `.trivyignore.yaml` | Une faille acceptée porte sa raison et sa date d'expiration ; le rapport complet l'affiche toujours |

## Utilisation

### Suivre une exécution

Dans l'onglet **Actions** du dépôt sur GitHub. Après la fusion d'un changement de code, le commit du robot apparaît sur `main` (« CI : images `<commit>` dans helm/values ») : `git pull` sur `main` le récupère avant de créer la branche suivante.

### Relancer à la main

Onglet **Actions** → le workflow → **Run workflow**. Une relance d'`images.yml` sur un commit déjà traité ne crée pas de nouveau commit : les étiquettes sont déjà à jour.

### Modifier le dépôt : toujours par une pull request

`main` est protégée par une règle (*Settings → Rules → Rulesets*, règle `main`) : un push direct est refusé (`GH013`), et une pull request ne se fusionne que si deux contrôles sont verts : `Lint, rendu et schémas` de `charts.yml` et `Tests, images et Trivy` d'`images.yml`.

```bash
git switch -c docs/sujet
# … modifications, puis git add et git commit …
git push -u origin docs/sujet
# ouvrir la pull request avec le lien affiché, attendre les deux contrôles verts, fusionner
git switch main
git pull
git branch -d docs/sujet
```

Seule exception : les clés de déploiement, c'est-à-dire le robot. Aucune autre clé ne doit recevoir le droit d'écriture.

### Vérifier en local avant de pousser

Les mêmes contrôles que `charts.yml`, depuis WSL2 : [05-ci/05](../../docs/05-ci/05-validation-charts.md), section 4.

## État actuel

- Un push de code passe par les tests, la construction, l'analyse et le rendu des charts avant d'atteindre `helm/values/`. Argo CD déploie ensuite sans intervention.
- Chaque blocage a été prouvé par un essai volontaire : test cassé, règle Trivy durcie, étiquette qui ne se rend pas, chart invalide dans une pull request, push direct refusé, fusion bloquée par un contrôle rouge, test cassé dans une pull request.
- `main` est protégée : `charts.yml` et `images.yml` sont deux barrières pour les modifications faites à la main.
- Un changement de code passe ses tests, ses constructions et ses analyses **avant** la fusion, puis une seconde fois sur `main` avant d'être déployé.
- Aucune exception Trivy en cours : `.trivyignore.yaml` contient `vulnerabilities: []`. La dernière, `CVE-2026-136270` (glibc de l'image de base), a été levée après la nouvelle image `aspnet:10.0` apportée par Dependabot, preuve faite par une analyse sans exception ([05-ci/08](../../docs/05-ci/08-dependabot.md), section 5).
- Une PR de Dependabot qui modifie une action réservée à `main` (`login-action`, `checkout` par clé SSH) n'est vraiment testée qu'après sa fusion.

## Pour aller plus loin

| Sujet | Où |
|---|---|
| Pourquoi un seul workflow à matrice plutôt qu'un par service | [05-ci/01](../../docs/05-ci/01-construction-images.md), section 2 |
| L'erreur `permission_denied` sur des paquets créés à la main | [05-ci/01](../../docs/05-ci/01-construction-images.md), section 4 |
| Pourquoi l'étiquette est écrite entre guillemets | [05-ci/03](../../docs/05-ci/03-tests.md), section 5 |
| Pourquoi 24 failles par image ne bloquent rien | [05-ci/04](../../docs/05-ci/04-analyse-images.md), section 3 |
| Les trois niveaux de contrôle des charts, et ce qu'aucun ne voit | [05-ci/05](../../docs/05-ci/05-validation-charts.md), sections 2 et 8 |
| Pourquoi une clé de déploiement, et pas une exception pour GitHub Actions | [05-ci/06](../../docs/05-ci/06-protection-main.md), section 3 |
| Pourquoi un job `verdict` plutôt que les onze jobs en contrôles obligatoires | [05-ci/07](../../docs/05-ci/07-images-sur-pr.md), section 3 |
| Exception datée ou correctif : les deux failles du 9 et du 10 décembre 2026 | [05-ci/07](../../docs/05-ci/07-images-sur-pr.md), sections 5 et 6 |
| Le premier essai de la clé, vert sans rien prouver | [05-ci/06](../../docs/05-ci/06-protection-main.md), section 5 |
| Les limites de chaque étape | Section « Les limites » de chaque guide de [05-ci](../../docs/05-ci/) |
