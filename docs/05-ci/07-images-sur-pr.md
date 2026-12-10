# 07 — Les tests et les images sur les *pull requests*

## 1. Objectif

Le [guide 06](06-protection-main.md) a protégé `main`, avec une limite : `images.yml` ne tournait pas sur les *pull requests*. Une modification du code d'`application/` était donc fusionnée **avant** que ses tests tournent. Les tests et Trivy bloquaient le déploiement, mais pas la fusion.

Ce guide fait passer les tests, les constructions et l'analyse Trivy **avant** la fusion, et en fait un second contrôle obligatoire de la règle `main` : `Tests, images et Trivy`.

**État au 10 décembre 2026 :**

| Élément | État |
|---|---|
| `images.yml` sur les *pull requests* | Actif depuis la PR n°6 : tests, 9 constructions et analyses, sans rien publier ni commiter |
| Règle `main` | Deux contrôles obligatoires : `Lint, rendu et schémas` et `Tests, images et Trivy` |
| Failles trouvées en chemin | Deux, traitées différemment : une exception datée (section 5) et un correctif (section 6) |
| Preuve du blocage | PR n°10 : un test cassé, contrôle rouge marqué **Required**, bouton de fusion grisé |
| Cluster | 13 applications Argo CD `Synced Healthy`, les 9 `Deployment` en `:70587dc` |

## 2. Les choix

| Question | Choix | Raison |
|---|---|---|
| Que faire sur une PR | Les mêmes tests, constructions et analyses que sur `main` | Le contrôle doit voir exactement ce que `main` verra après la fusion |
| Publier les images d'une PR | **Non** : l'image reste dans le Docker du runner (`load: true`) | Une PR n'a pas à remplir `ghcr.io` d'images qui ne seront jamais déployées |
| Commiter les étiquettes | **Jamais** sur une PR | Rien ne doit arriver sur `main` sans fusion. De toute façon, l'environnement `values` est réservé à `main` : la clé de déploiement ne serait pas lisible |
| Filtre de chemins sur les PR | **Aucun** au niveau du workflow ; un job `changes` décide | Un contrôle obligatoire qui ne se lance pas laisse la PR en attente pour toujours (guide 06, section 3) |
| Quel contrôle exiger | Un seul job final, `verdict`, qui résume les autres | Les 9 constructions sont des jobs de matrice : les exiger un par un ferait 11 noms à tenir à jour dans la règle |
| Plusieurs pushs sur une PR | La nouvelle exécution annule l'ancienne | Seul le dernier commit compte. Sur `main`, jamais d'annulation (guide 02) |

## 3. Le workflow

Le fichier complet : [.github/workflows/images.yml](../../.github/workflows/images.yml). Commits `0fee0f8` et `78971b1`, fusionnés par la PR n°6.

### Les déclencheurs

```yaml
on:
  push:
    branches: [main]
    paths:
      - application/**
      - docker/src/**
      - .dockerignore
      - .trivyignore.yaml
      - .github/workflows/images.yml
  # Sans filtre : le contrôle obligatoire doit toujours être rendu ; le job changes décide quoi lancer
  pull_request:
  workflow_dispatch:

concurrency:
  # main : une exécution à la fois, jamais annulée. Une PR : un nouveau push annule l'exécution en cours
  group: images-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

| Élément | Rôle |
|---|---|
| `paths` sur `push` seulement | Sur `main`, rien ne change : seul un changement de code ou d'image relance la chaîne |
| `pull_request` sans filtre | Le workflow démarre sur **toutes** les PR, donc le contrôle obligatoire est toujours rendu |
| `.trivyignore.yaml` | Nouveau fichier surveillé (section 5) : modifier une exception relance les analyses |
| `group: images-${{ github.ref }}` | Un groupe par branche : `refs/heads/main` pour `main`, `refs/pull/<n>/merge` pour une PR |

### Les cinq jobs

```text
changes ──► test ──► build (×9) ──► update-values (main seulement)
   │          │          │
   └──────────┴──────────┴──► verdict (toujours)
```

### `changes` : faut-il tout vérifier ?

```yaml
  changes:
    name: Fichiers modifiés
    runs-on: ubuntu-latest
    outputs:
      app: ${{ steps.diff.outputs.app }}
    steps:
      - name: Récupérer le dépôt
        if: github.event_name == 'pull_request'
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
        with:
          # Tout l'historique : il faut l'ancêtre commun de la PR et de main
          fetch-depth: 0

      # Hors PR, le filtre paths du push a déjà décidé : on vérifie tout
      - name: Chercher une modification du code ou des images
        id: diff
        env:
          BASE_SHA: ${{ github.event.pull_request.base.sha }}
          HEAD_SHA: ${{ github.event.pull_request.head.sha }}
        run: |
          if [ "$GITHUB_EVENT_NAME" != pull_request ]; then
            echo "app=true" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          git diff --name-only "$BASE_SHA...$HEAD_SHA" | tee fichiers.txt
          # Les mêmes chemins que le filtre du push
          if grep -qE '^(application/|docker/src/|\.dockerignore$|\.trivyignore\.yaml$|\.github/workflows/images\.yml$)' fichiers.txt; then
            echo "app=true" >> "$GITHUB_OUTPUT"
          else
            echo "app=false" >> "$GITHUB_OUTPUT"
          fi
```

| Élément | Rôle |
|---|---|
| `fetch-depth: 0` | `checkout` ne récupère par défaut qu'un commit. Le diff à trois points a besoin de l'ancêtre commun |
| `BASE_SHA...HEAD_SHA` | Trois points : les fichiers modifiés **par la PR** depuis qu'elle a quitté `main`, sans les commits arrivés sur `main` entre-temps, par exemple ceux du robot |
| `env:` plutôt que `${{ }}` dans le script | Les valeurs de l'événement ne sont jamais collées dans le code du script |
| `tee` | La liste des fichiers reste lisible dans le journal |
| La même liste que `paths` | Deux copies à tenir alignées : une modification de l'une doit être reportée dans l'autre |

Le job `test` porte la condition, `build` et `update-values` en héritent par `needs` : un job dont le prédécesseur est ignoré est ignoré aussi.

```yaml
  test:
    name: Tests unitaires
    runs-on: ubuntu-latest
    needs: changes
    # Ni code ni images modifiés : test et build sont ignorés
    if: needs.changes.outputs.app == 'true'
```

### `build` : construire sans publier

Trois étapes changent selon l'événement :

```yaml
      - name: Se connecter à ghcr.io
        if: github.event_name != 'pull_request'
        # …

      - name: Construire et publier
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc  # v7.4.0
        with:
          # …
          # PR : l'image reste dans le Docker du runner pour Trivy, rien n'est publié
          push: ${{ github.event_name != 'pull_request' }}
          load: ${{ github.event_name == 'pull_request' }}

      - name: Analyser l'image (Trivy)
        # …
        run: |
          # Sur une PR, l'image est déjà locale
          if [ "$GITHUB_EVENT_NAME" != pull_request ]; then
            docker pull --quiet "$IMAGE"
          fi
```

| Élément | Sur `main` | Sur une PR |
|---|---|---|
| Connexion à `ghcr.io` | Oui, pour publier | Non : rien à publier, et rien à lire, les images de base viennent de `mcr.microsoft.com` |
| `push` / `load` | Publiée sur `ghcr.io` | Chargée dans le Docker du runner |
| `docker pull` | Oui, Trivy analyse l'image publiée | Non : l'image est déjà là, sous le même nom |
| Trivy | Par le socket de Docker | Pareil : le même nom désigne l'image locale |

L'étiquette reste `${GITHUB_SHA::7}`. Sur une PR, `GITHUB_SHA` désigne le commit de fusion que GitHub prépare (`refs/pull/<n>/merge`), pas le dernier commit de la branche : l'étiquette ne correspond donc à aucun commit visible, ce qui est sans importance pour une image jamais publiée.

### `update-values` : jamais sur une PR

```yaml
  update-values:
    name: Étiquettes dans helm/values
    needs: build
    # Jamais sur une PR : rien ne doit arriver sur main sans fusion
    if: github.event_name != 'pull_request'
```

Sans cette condition, le job demanderait l'environnement `values`, réservé à `main` : GitHub refuserait le job, et le workflow serait rouge sur toutes les PR.

### `verdict` : le contrôle obligatoire

```yaml
  verdict:
    name: Tests, images et Trivy
    # Toujours lancé, même si un job est ignoré ou en échec : c'est le contrôle obligatoire de la règle main
    if: always()
    needs: [changes, test, build]
    runs-on: ubuntu-latest
    steps:
      - name: Résultat
        env:
          CHANGES: ${{ needs.changes.result }}
          TEST: ${{ needs.test.result }}
          BUILD: ${{ needs.build.result }}
        run: |
          echo "changes=$CHANGES test=$TEST build=$BUILD"
          case "$CHANGES/$TEST/$BUILD" in
            success/success/success) echo "Tests, constructions et analyses réussis" ;;
            success/skipped/skipped) echo "Ni code ni images modifiés : rien à vérifier" ;;
            *) echo "::error::Vérification en échec ou incomplète"; exit 1 ;;
          esac
```

| Élément | Rôle |
|---|---|
| `if: always()` | Sans lui, `verdict` serait **ignoré** dès qu'un job précédent échoue. Or GitHub compte un contrôle obligatoire ignoré comme **réussi** : la PR deviendrait fusionnable justement quand elle casse quelque chose |
| `needs.<job>.result` | `success`, `failure`, `cancelled` ou `skipped`. Pour `build`, le résultat de la matrice entière : une seule image en échec suffit à donner `failure` |
| Deux cas acceptés, tout le reste refusé | Liste blanche : un état imprévu, par exemple `cancelled`, donne un contrôle rouge plutôt qu'un vert par défaut |
| `success/skipped/skipped` | Une PR qui ne touche ni au code ni aux images : vert en quelques secondes |
| `update-values` absent de `needs` | Il est toujours ignoré sur une PR, et sur `main` le verdict ne sert plus à rien après la fusion |

## 4. La règle `main`

**Settings → Rules → Rulesets → `main` → Require status checks to pass → Add checks** : `Tests, images et Trivy`, source **GitHub Actions**. Ajouté le 10 décembre 2026, après la fusion de la PR n°6 : GitHub ne propose un contrôle qu'une fois qu'il a tourné au moins une fois.

```bash
curl -s https://api.github.com/repos/<propriétaire>/EshopOnContainer/rules/branches/main
```

La règle `required_status_checks` contient désormais les deux contrôles, chacun avec `"integration_id": 15368`, l'application GitHub Actions :

```json
"required_status_checks": [
  { "context": "Lint, rendu et schémas", "integration_id": 15368 },
  { "context": "Tests, images et Trivy", "integration_id": 15368 }
]
```

Le nom exigé est le `name:` du job, sans le nom du workflow : l'interface affiche `Images / Tests, images et Trivy (pull_request)`, mais la règle attend `Tests, images et Trivy`. Renommer le job sans mettre à jour la règle laisserait toutes les PR en attente.

## 5. Première faille : une exception datée

### Ce que la PR n°6 a trouvé

Images n°18, sur `0fee0f8` : l'étape Trivy échoue sur **les neuf** services.

| Élément | Valeur |
|---|---|
| Faille | `CVE-2026-136270`, `HIGH` |
| Paquets | `libc6` et `libc-bin` (glibc) `2.39-0ubuntu8.12`, corrigés en `8.13` |
| Origine | L'image de base `mcr.microsoft.com/dotnet/aspnet:10.0`, commune aux neuf services |
| Code d'eShop concerné | Aucun |

Ce n'était pas une conséquence de la PR : la faille était dans l'image de base, et elle aurait bloqué le prochain push sur `main` de la même façon. La PR l'a seulement vue en premier.

### Les trois options

| Option | Ce qu'elle fait | Pourquoi pas, ou pourquoi |
|---|---|---|
| A. `apt-get upgrade` dans chaque `Dockerfile` | Installe la glibc corrigée par-dessus l'image de Microsoft | Une image de base qu'on modifie soi-même, neuf `Dockerfile` à retoucher, et une étape à retirer plus tard. Réservé à l'urgence : faille exploitable, exposée, sans autre issue |
| B. Attendre | Rien ne se construit tant que Microsoft n'a pas reconstruit `aspnet:10.0` | Plus aucune modification du code ne peut être fusionnée, pendant une durée qui ne dépend pas de nous |
| C. **Exception datée** | Trivy ignore cette faille, avec sa raison, **jusqu'à une date** | Retenue : le risque est évalué et écrit, et l'exception s'éteint seule |

C'est le fonctionnement habituel en entreprise : une faille est **triée** (qui est concerné, est-ce exploitable ici, un correctif existe-t-il), puis corrigée dans un délai fixé par sa gravité, ou acceptée temporairement par une exception tracée, qui expire.

### Le fichier `.trivyignore.yaml`

À la racine du dépôt, commit `78971b1` :

```yaml
# Failles acceptées temporairement par le blocage Trivy du workflow images.yml.
# Chaque entrée dit pourquoi, et expire : à sa date, Trivy bloque de nouveau.
# Le rapport complet, sans exception, reste affiché dans chaque exécution.
vulnerabilities:
  - id: CVE-2026-136270
    # glibc (libc6, libc-bin) 2.39-0ubuntu8.12 dans mcr.microsoft.com/dotnet/aspnet:10.0, corrigée en 8.13
    statement: >-
      Faille de l'image de base de Microsoft, pas du code d'eShop : correctif publié par Ubuntu,
      image aspnet:10.0 pas encore reconstruite. Exploitation : il faut contrôler la variable
      OUTPUT_CHARSET d'un processus du conteneur, ce que les services n'exposent pas.
      Levée attendue : nouvelle image aspnet:10.0, proposée par Dependabot.
    expired_at: 2026-12-23
```

| Élément | Rôle |
|---|---|
| Format YAML plutôt que `.trivyignore` texte | Chaque entrée porte sa raison (`statement`) et sa date de fin (`expired_at`), lues par Trivy |
| `expired_at` | À cette date, Trivy ne tient plus compte de l'entrée : le blocage revient sans que personne ait à y penser |
| `statement` | Pourquoi le risque est accepté, et ce qui permettra de lever l'exception |

### Le passage à Trivy

```yaml
          run_trivy() {
            docker run --rm -v trivy-cache:/root/.cache/trivy \
              -v /var/run/docker.sock:/var/run/docker.sock \
              -v "$GITHUB_WORKSPACE/.trivyignore.yaml:/trivyignore.yaml:ro" \
              "$TRIVY" image --scanners vuln --no-progress "$@" "$IMAGE"
          }
          # …
          run_trivy --skip-db-update --severity CRITICAL,HIGH --ignore-unfixed \
            --ignorefile /trivyignore.yaml --exit-code 1
```

| Élément | Rôle |
|---|---|
| `-v …:/trivyignore.yaml:ro` | Trivy tourne dans un conteneur : le fichier du dépôt y est monté, en lecture seule |
| `--ignorefile` sur le **second passage seulement** | Le rapport complet continue d'afficher la faille à chaque exécution ; seul le blocage l'ignore |

Dans le journal du second passage, Trivy l'annonce : `Some vulnerabilities have been ignored/suppressed`.

Images n°19, sur `78971b1` : vert en 2 min 30, les 9 analyses passent, `Étiquettes dans helm/values` ignoré.

## 6. Seconde faille : un correctif

### Ce que `main` a trouvé

La PR n°6 fusionnée (`9c43ea4`), Images n°20 tourne sur `main` et échoue en 3 min 15, sur une **autre** faille, apparue dans la base de Trivy entre les deux exécutions :

| Élément | Valeur |
|---|---|
| Faille | `CVE-2026-128145`, `HIGH`, déni de service |
| Paquet | `Microsoft.Bcl.Cryptography` `10.0.2`, corrigé en `10.0.16` |
| Origine | Une dépendance **transitive** des services .NET : aucun projet ne la demande directement |
| Conséquence | Les images étaient publiées, mais aucune étiquette écrite : le cluster est resté sur les images précédentes |

C'est la barrière du guide 04 qui a joué, sur `main` : la faille est apparue après la PR, elle ne pouvait pas y être vue.

### Pourquoi un correctif, et pas une exception

| Critère | `CVE-2026-136270` (glibc) | `CVE-2026-128145` (Bcl.Cryptography) |
|---|---|---|
| Où | L'image de base de Microsoft | Les dépendances d'eShop, donc les nôtres |
| Correctif applicable par nous | Seulement en modifiant l'image de base | Oui : une ligne |
| Décision | Exception datée | **Correction** |

Une exception sert quand on ne peut pas corriger tout de suite. Ici, on pouvait.

### Une ligne dans `Directory.Packages.props`

eShop gère toutes les versions de paquets dans un seul fichier, avec l'épinglage des dépendances transitives activé (`ManagePackageVersionsCentrally` et `CentralPackageTransitivePinningEnabled`). Une ligne suffit donc à imposer la version corrigée à tous les projets. Dans `application/eShop/Directory.Packages.props`, commit `18fd7d8` :

```xml
    <!-- Dépendance transitive épinglée : CVE-2026-128145 (HIGH), corrigée en 10.0.16 -->
    <PackageVersion Include="Microsoft.Bcl.Cryptography" Version="10.0.16" />
```

C'est une modification du code d'eShop : elle a son propre commit et sa ligne dans le tableau des adaptations d'[application/README.md](../../application/README.md), comme l'exige la règle du répertoire.

| Exécution | Résultat |
|---|---|
| Images n°21, PR n°7 | Vert en 3 min 32 |
| Images n°22, `main` (`e1fd51f`) | Vert en 3 min 33 |
| Commit du robot | `412c055`, puis Charts n°15 vert |

## 7. Les preuves

### Une PR qui touche au code passe toute la chaîne

PR n°7 (correctif ci-dessus), puis PR n°8 et n°9 (la ligne du tableau d'`application/README.md`) : `Fichiers modifiés` donne `app=true`, les tests, les 9 constructions et les analyses tournent, `Étiquettes dans helm/values` est ignoré. Sur `main`, après la fusion de la PR n°9 (`70587dc`), Images n°26 est vert en 2 min 31 et le robot commite `0a40d47`.

Le cluster, le 10 décembre 2026 :

```bash
kubectl -n argocd get applications
kubectl -n eshop get deploy -o custom-columns=NOM:.metadata.name,IMAGE:.spec.template.spec.containers[0].image,PRETS:.status.readyReplicas
```

13 applications `Synced Healthy`, les 9 `Deployment` en `:70587dc`, chacun avec 1 réplique prête.

### Un test cassé bloque la fusion

La même casse qu'au [guide 03](03-tests.md) : `42` devient `43` dans une assertion.

```bash
git switch -c test/test-casse-bloque
sed -i 's/Assert.AreEqual(42, response.Items\[0\].ProductId);/Assert.AreEqual(43, response.Items[0].ProductId);/' \
  application/eShop/tests/Basket.UnitTests/BasketServiceTests.cs
git diff
git commit -am "Test : test unitaire faussé, la PR doit rester bloquée"
git push -u origin test/test-casse-bloque
```

PR n°10, commit `d5d950a`, le 10 décembre 2026 (heures UTC relevées par l'API de GitHub) :

| Contrôle | Résultat |
|---|---|
| `Fichiers modifiés` | Vert en 11 s, `app=true` |
| `Tests unitaires` | **Échec** en 1 min 5 |
| 9 constructions | **Ignorées**, affichées sous le nom `matrix.service` : la matrice n'est jamais dépliée |
| `Étiquettes dans helm/values` | Ignoré |
| `Tests, images et Trivy` | **Échec** en 2 s, `Vérification en échec ou incomplète`, marqué **Required** |
| `Lint, rendu et schémas` (Charts n°20) | Vert en 10 s, **Required** |
| Bouton « Merge pull request » | **Grisé** |
| `main` et cluster | Inchangés |

La PR a été fermée sans fusion (`merged: false` selon l'API), puis la branche supprimée.

### Une PR sans code passe en quelques secondes

La PR de ce guide, n°11 (commit `cf7873d`), ne touche que `docs/`, `README.md` et `.github/workflows/README.md`. Le 10 décembre 2026 :

| Contrôle | Résultat |
|---|---|
| Images n°28 | Vert en **13 s** au total |
| `Fichiers modifiés` | Vert en 5 s : aucun chemin du code ni des images |
| `Tests unitaires`, 9 constructions (`matrix.service`), `Étiquettes dans helm/values` | Ignorés |
| `Tests, images et Trivy` | Vert en 3 s : le cas `success/skipped/skipped` |
| Charts n°21 | Vert en 9 s |
| Fusion | 6 contrôles passés, fusionnée en `2b3af13` |

Sur `main`, aucune exécution d'Images ni de Charts après la fusion : le filtre `paths` des deux workflows ne retient pas `docs/`. Rien n'est reconstruit ni redéployé pour une modification de documentation hors d'`application/`.

Les deux cas qu'accepte `verdict` sont donc vérifiés : 13 s pour une PR de documentation, 2 à 4 minutes pour une PR de code.

## 8. Travailler avec les deux contrôles

| Situation | Ce qui se passe |
|---|---|
| PR de documentation, de charts ou d'Argo CD | `Tests, images et Trivy` vert en quelques secondes ; `Lint, rendu et schémas` fait son travail |
| PR qui touche `application/`, `docker/src/`, `.dockerignore`, `.trivyignore.yaml` ou `images.yml` | Toute la chaîne : 2 à 4 minutes avant de pouvoir fusionner |
| Test rouge, image qui ne se construit pas, faille bloquante | Bouton de fusion grisé |
| Nouveau push sur la PR | L'exécution en cours est annulée, la nouvelle la remplace |
| Après la fusion | La chaîne tourne une seconde fois sur `main`, publie les images et écrit les étiquettes |
| Faille apparue entre la PR et `main` | La PR était verte, mais `main` bloque le déploiement (section 6). Corriger par une nouvelle PR |

## 9. Les limites

| Limite | Conséquence |
|---|---|
| Une PR peut modifier le workflow qui la contrôle | Sur `pull_request`, GitHub exécute le workflow de la PR elle-même. Une PR qui retire les tests d'`images.yml` les retire aussi de son propre contrôle. Avec une seule personne sur le dépôt, aucune relecture ne peut l'empêcher ; à plusieurs, un fichier `CODEOWNERS` et une approbation exigée sur `.github/` le feraient |
| La chaîne tourne deux fois | Une fois sur la PR, une fois sur `main` après la fusion : 2 à 4 minutes de plus par changement de code. C'est le prix d'un contrôle avant fusion sans publier d'images de PR |
| Une faille peut apparaître entre les deux | La base de Trivy change tous les jours : une PR verte peut être suivie d'un `main` rouge (section 6). La barrière du déploiement reste là pour ce cas |
| ~~`application/README.md` relance toute la chaîne~~ | ~~Une simple ligne de documentation dans `application/` reconstruit et redéploie les 9 services (PR n°8 et n°9). L'exclure demande de modifier `paths` et la liste du job `changes` ensemble~~ **Levée le 10 décembre 2026** : `'!application/README.md'` dans `paths`, et le fichier retiré de la liste avant le `grep` du job `changes` (section 10) |
| Deux listes de chemins à aligner | Le filtre `paths` du push et le job `changes` doivent rester identiques, exclusion d'`application/README.md` comprise |
| L'exception de la glibc expire le 23 décembre 2026 | Si Microsoft n'a pas reconstruit `aspnet:10.0` d'ici là, les analyses bloqueront de nouveau : il faudra décider de prolonger, avec une nouvelle raison écrite, ou de corriger |
| ~~Les images de base ne sont pas suivies~~ | ~~`aspnet:10.0` et `sdk:10.0` sont des étiquettes flottantes : une image reconstruite par Microsoft arrive sans prévenir, au prochain build. Les désigner par leur empreinte et laisser Dependabot proposer les mises à jour rendrait chaque changement visible, dans une PR~~ **Levée le 10 décembre 2026** : empreintes et Dependabot, [guide 08](08-dependabot.md) |
| Le commentaire de l'étape Trivy | Il parle encore de « l'image publiée », ce qui n'est vrai que sur `main` |

## 10. Complément : `application/README.md` ne déclenche plus la chaîne

Le 10 décembre 2026, après les PR n°8 et n°9 : ajouter une ligne au tableau des adaptations d'`application/README.md` avait reconstruit et redéployé les 9 services, alors que ce fichier n'entre dans aucune image.

Dans le filtre du push, une exclusion, placée **après** le motif qu'elle restreint : GitHub lit les motifs dans l'ordre, et le dernier qui correspond décide.

```yaml
    paths:
      - application/**
      # Sa documentation ne change pas les images : pas de reconstruction ni de déploiement
      - '!application/README.md'
```

Dans le job `changes`, la même exclusion avant le `grep` :

```bash
git diff --name-only "$BASE_SHA...$HEAD_SHA" | tee fichiers.txt
# Les mêmes chemins que le filtre du push, sans application/README.md.
# Pas de tube : avec pipefail, un grep -q qui s'arrête tôt peut faire échouer le premier grep
grep -vx 'application/README.md' fichiers.txt > retenus.txt || true
if grep -qE '^(application/|docker/src/|…)' retenus.txt; then
```

| Élément | Rôle |
|---|---|
| Guillemets autour de `!application/README.md` | En YAML, une valeur qui commence par `!` est lue comme une étiquette de type |
| `grep -vx` | Retire la ligne qui vaut **exactement** `application/README.md` ; `application/eShop/README.md` reste, il fait partie du contexte de construction des images |
| `|| true` | `grep -v` sort en erreur s'il ne garde aucune ligne, par exemple quand la PR ne modifie que ce fichier : sans lui, `bash -e` arrêterait l'étape |
| Un fichier plutôt qu'un tube | GitHub lance les scripts avec `-o pipefail`. Dans `grep -v … | grep -q …`, le second `grep` s'arrête à la première correspondance ; si le premier écrit encore, il reçoit `SIGPIPE` et le tube entier passe pour un échec : `app=false` alors que le code a changé |

Vérifié en local avant le commit :

| Fichiers de la PR | `app` |
|---|---|
| `application/README.md` seul | `false` |
| `application/README.md` et `docs/…` | `false` |
| `application/README.md` et un fichier du code | `true` |
| `application/eShop/README.md` | `true` |
| `.github/workflows/README.md` | `false` |
