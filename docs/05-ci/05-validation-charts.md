# 05 — La validation des charts Helm

## 1. Objectif

Les tests vérifient le code ([guide 03](03-tests.md)), Trivy vérifie les images ([guide 04](04-analyse-images.md)). Rien ne vérifiait encore **ce qui décrit le déploiement** : les charts de `helm/` et leurs fichiers de valeurs. Une erreur y était découverte seulement par Argo CD, sur le cluster :

| Erreur | Ce qu'on voyait sur le cluster |
|---|---|
| Erreur de rendu : un `required` non rempli, une faute dans un modèle, un `fail` déclenché | L'application en `ComparisonError` : plus rien ne se synchronise |
| Objet refusé par Kubernetes : champ mal orthographié, mauvais type | L'application `Degraded` ou bloquée en synchronisation |
| Valeur acceptée par tous mais fausse | Visible seulement quand les pods tournent, comme l'étiquette `3045452` lue comme un nombre ([guide 03, section 5](03-tests.md)) |

Ce guide ajoute un contrôle des charts **avant** qu'Argo CD ne les lise.

**État au 2 décembre 2026 :** le contrôle est en place à deux endroits.

| Qui modifie `helm/` | Contrôle | Effet |
|---|---|---|
| Le robot, sur les étiquettes | Rendu des 9 services dans `images.yml`, avant son commit (section 5) | **Barrière** : en cas d'échec, rien n'est commité. Prouvé en simulant la panne du 26 novembre |
| Une personne, sur `helm/` ou `argocd/` | Workflow `charts.yml` : `helm lint`, rendu des 13 releases, `kubeconform` sur les 39 objets (section 7) | **Alarme** sur un push direct sur `main` ; contrôle affiché sur une *pull request*. Prouvé par une PR contenant une faute de frappe |

> **Mise à jour du 8 décembre 2026.** `charts.yml` est devenu une **barrière** : depuis le 7 décembre, `main` n'accepte que des *pull requests* dont le contrôle est vert, et le robot pousse par une clé de déploiement qui déclenche aussi `charts.yml` ([guide 06](06-protection-main.md)). Le tableau ci-dessus décrit l'état du 2 décembre.

## 2. Les trois niveaux de contrôle

| Niveau | Outil | Ce qu'il vérifie | Ce qu'il ne voit pas |
|---|---|---|---|
| 1. Structure | `helm lint` | `Chart.yaml`, la syntaxe des modèles, un rendu possible avec les valeurs données, des bonnes pratiques | Les valeurs réelles d'une release, si on ne les lui donne pas |
| 2. Rendu | `helm template` | Le rendu **exact** d'une release, avec son nom et son fichier de valeurs : `required`, `fail`, erreurs de modèle, YAML produit invalide | Si les objets produits sont acceptés par Kubernetes |
| 3. Schéma | `kubeconform` | Chaque objet rendu contre le schéma de l'API Kubernetes : champ inconnu, mauvais type, champ obligatoire absent | Ce qui dépend du cluster : un Secret absent, une image inexistante, un webhook d'admission |

Un quatrième niveau, `kubectl apply --dry-run=server`, ferait valider les objets par le vrai serveur d'API, CRD comprises. Il est impossible ici : le cluster est sur un poste personnel, GitHub ne peut pas le joindre.

### Une précision sur la panne `3.045452e+06`

Aucun de ces trois niveaux n'aurait arrêté la panne **d'origine** : le rendu était valide, et `ghcr.io/…:3.045452e+06` est une chaîne correcte pour un schéma. Seul Kubernetes, en créant le pod, a refusé le `+`. C'est le garde-fou ajouté ensuite dans le modèle (`kindIs "string"` puis `fail`, [guide 01 de Helm](../04-helm/01-chart-commun.md)) qui transforme ce cas en **erreur de rendu**. Le contrôle de ce guide sert à déclencher ce garde-fou avant le cluster.

## 3. Rendre comme Argo CD

Un contrôle n'a de valeur que s'il rend les charts **avec les mêmes entrées qu'Argo CD**. L'ApplicationSet ([argocd/eshop.yaml](../../argocd/eshop.yaml)) rend chaque release ainsi :

```text
chart    : helm/<chart>
release  : <release>                    (les noms des objets en dépendent)
valeurs  : helm/values/<release>.yaml
namespace: eshop
```

Il y a 13 releases pour 5 charts, dont 9 avec `eshop-service`. `helm lint helm/eshop-service` sans fichier de valeurs ne vérifierait que les valeurs par défaut (`tag: ""`), pas ce qui est déployé : il faut rendre **13 fois**.

## 4. La base locale

Dans WSL2, à la racine du dépôt, le 27 novembre 2026 :

```bash
helm version --short
for r in eshop-platform:eshop-platform postgres:postgres redis:redis rabbitmq:rabbitmq \
         identity-api:eshop-service catalog-api:eshop-service basket-api:eshop-service \
         ordering-api:eshop-service order-processor:eshop-service payment-processor:eshop-service \
         webhooks-api:eshop-service webapp:eshop-service webhook-client:eshop-service; do
  release=${r%%:*}; chart=${r##*:}
  echo "===== $release ($chart)"
  helm lint "helm/$chart" -f "helm/values/$release.yaml" 2>&1 | tail -n 3
  helm template "$release" "helm/$chart" -f "helm/values/$release.yaml" -n eshop > /dev/null \
    && echo "rendu : OK"
done
```

| Élément | Rôle |
|---|---|
| `${r%%:*}` et `${r##*:}` | Découpent `basket-api:eshop-service` en release et chart, comme l'ApplicationSet |
| `tail -n 3` | Garde la fin de `helm lint` : les messages et le bilan |
| `> /dev/null` | Le rendu n'est pas affiché : on veut seulement savoir s'il réussit |

| Contrôle | Résultat |
|---|---|
| Version | `v4.3.1+gc0d08d0` |
| `helm lint` | 13 fois `1 chart(s) linted, 0 chart(s) failed` |
| `helm template` | 13 fois `rendu : OK` |
| Messages | `[INFO] Chart.yaml: icon is recommended` sur chacun des 5 charts |

Le message `icon is recommended` est **accepté** : c'est une information, pas un avertissement, et il ne fait pas échouer le lint. Une icône sert à présenter un chart dans un catalogue public comme Artifact Hub ; ces charts n'y sont pas publiés.

### Les schémas, avec `kubeconform`

Le 28 novembre 2026, `kubeconform` v0.8.0 a été installé dans `~/.local/bin`, après vérification de sa somme publiée dans le fichier `CHECKSUMS` de la version. Les 13 rendus ont été concaténés dans un seul fichier, puis validés contre la version du cluster :

```bash
V=$(kubectl version -o yaml | awk '/serverVersion:/{f=1} f && /gitVersion:/{print $2; exit}' | sed 's/^v//')
kubeconform -strict -summary -kubernetes-version "$V" "$out"
```

| Option | Rôle |
|---|---|
| `-kubernetes-version` | Les schémas de la version du cluster, **1.36.5** : un champ ajouté dans une version récente serait refusé avec les schémas d'une version plus ancienne |
| `-strict` | Refuse aussi les **champs inconnus**. Sans elle, une faute de frappe dans un champ facultatif passe, comme Kubernetes l'ignore |

Trois passages ont été comparés :

| Passage | Bilan sur 39 objets |
|---|---|
| Schémas Kubernetes seuls | Valides : 22. Erreurs : **17**, `could not find schema` : 12 `SealedSecret`, 3 `HTTPRoute`, 1 `Gateway`, 1 `EnvoyProxy` |
| Avec `-ignore-missing-schemas` | Valides : 22. Sautés : 17. Vert, mais 44 % des objets n'ont pas été regardés |
| Avec le catalogue `datreeio/CRDs-catalog`, épinglé sur le commit `b50f3fb…` | **Valides : 39**, aucun invalide, aucune erreur, aucun sauté |

Le catalogue est retenu. Les `SealedSecret` ont peu d'intérêt à valider : ce sont surtout des blocs chiffrés recopiés. Mais `Gateway`, `HTTPRoute` et `EnvoyProxy` sont écrits à la main dans les modèles et décrivent le routage du site : une faute y coupe l'accès.

**Leçon :** `-ignore-missing-schemas` rend le contrôle vert en laissant de côté ce qu'il ne sait pas lire. Un bilan `Skipped` différent de 0 est une zone non contrôlée, pas un succès.

## 5. Le contrôle des étiquettes écrites par le robot

### Le piège du déclencheur

Le fichier de `helm/` le plus souvent modifié, c'est `helm/values/<service>.yaml`, **par le robot**, à chaque exécution. Or un push fait avec le `GITHUB_TOKEN` ne déclenche aucun workflow ([guide 02](02-etiquettes-helm.md)). Un workflow déclenché « sur push dans `helm/**` » ne verrait donc **jamais** les commits du robot, alors que la panne du 26 novembre venait d'eux.

> **Note du 8 décembre 2026.** Depuis le 7 décembre, le robot pousse par une clé de déploiement, et ses commits déclenchent `charts.yml` ([guide 06](06-protection-main.md)). Le contrôle décrit ici reste la **barrière** : il passe avant le commit, `charts.yml` après.

Le contrôle des valeurs du robot est donc placé **dans son propre job**, `update-values`, entre l'écriture des étiquettes et le commit :

```text
sed (écrit les étiquettes) → Installer Helm → Vérifier le rendu → Commiter et pousser → Argo CD
                                                     │
                                                 en échec : rien n'est commité, Argo CD ne voit rien
```

### Les deux étapes

Le fichier complet : [.github/workflows/images.yml](../../.github/workflows/images.yml).

```yaml
      # Helm épinglé : même version qu'en local, archive vérifiée par sa somme SHA-256
      - name: Installer Helm
        env:
          HELM_VERSION: v4.3.1
          HELM_SHA256: 0403a88ae20913d11b10a2467b50087721fea7581736da6b9d3992f5357fe54b
        run: |
          cd "$RUNNER_TEMP"
          curl -fsSLo helm.tgz "https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz"
          echo "${HELM_SHA256}  helm.tgz" | sha256sum -c -
          tar -xzf helm.tgz linux-amd64/helm
          echo "$RUNNER_TEMP/linux-amd64" >> "$GITHUB_PATH"

      # Rendu des neuf services avec les étiquettes qui viennent d'être écrites, comme Argo CD le fera.
      # Un échec arrête le job avant le commit : Argo CD ne voit jamais des valeurs qui ne se rendent pas
      - name: Vérifier le rendu des charts
        run: |
          helm version --short
          for s in identity-api catalog-api basket-api ordering-api order-processor \
                   payment-processor webhooks-api webapp webhook-client; do
            echo "== $s"
            helm template "$s" helm/eshop-service -f "helm/values/${s}.yaml" -n eshop > /dev/null
          done
```

| Choix | Raison |
|---|---|
| Helm téléchargé, pas celui du runner | `ubuntu-latest` fournit un Helm dont la version change sans prévenir. Ici, c'est la même version qu'en local |
| Somme SHA-256 écrite dans le workflow | Relevée le 27 novembre 2026 avec `curl -fsSL https://get.helm.sh/helm-v4.3.1-linux-amd64.tar.gz.sha256sum`. Si l'archive change sur le serveur, `sha256sum -c` échoue avant que le binaire soit utilisé |
| `cd "$RUNNER_TEMP"` | L'archive est téléchargée hors du dépôt : elle ne peut pas être commitée par erreur |
| Seulement `eshop-service` | Le robot ne modifie que les valeurs des 9 services |
| Pas de `set -e` | GitHub lance `run` avec `bash -e` : le premier rendu en échec arrête la boucle et le job |

## 6. Vérifier le contrôle du robot

### Le cas normal

Exécution n°12, commit `9e33b3a`, le 27 novembre 2026. Heures en UTC, relevées par l'API de GitHub :

| Contrôle | Résultat |
|---|---|
| Durée totale | 2 min 12 |
| `Étiquettes dans helm/values` | Vert en 7 s : les deux nouvelles étapes coûtent 1 s |
| `Installer Helm` | `helm.tgz: OK` : la somme correspond |
| `Vérifier le rendu des charts` | `v4.3.1+gc0d08d0`, puis les 9 lignes `== <service>` sans erreur |
| Commit du robot | `741902f`, « CI : images 9e33b3a dans helm/values » |
| Cluster | 13 applications `Synced Healthy` sur `741902f`, les 9 images en `:9e33b3a` |

### La preuve du blocage

La panne du 26 novembre ne se reproduit pas à la demande : il faudrait un commit dont l'empreinte ne contient que des chiffres. Elle a donc été **simulée** : dans le commit `48b6fd9`, le `sed` du robot écrit une étiquette en chiffres, sans guillemets.

```bash
            sed -i -E "s/^(  tag: )\"?[0-9a-f]+\"?/\11234567/" "helm/values/${s}.yaml"
```

`\11234567` se lit `\1` puis `1234567` : `sed` ne connaît que les références `\1` à `\9`.

La ligne a d'abord été essayée en local, sur une copie d'un fichier de valeurs :

```bash
s=identity-api
tmp=$(mktemp --suffix=.yaml)
cp "helm/values/$s.yaml" "$tmp"
sed -i -E "s/^(  tag: )\"?[0-9a-f]+\"?/\11234567/" "$tmp"
grep -n '^  tag:' "helm/values/$s.yaml" "$tmp"
helm template "$s" helm/eshop-service -f "$tmp" -n eshop > /dev/null; echo "code de sortie : $?"
rm "$tmp"
```

```text
/tmp/tmp.….yaml:4:  tag: 1234567
Error: execution error at (eshop-service/templates/deployment.yaml:33:10): image.tag doit être une chaîne : mettre l'étiquette entre guillemets
code de sortie : 1
```

Puis en CI, exécution n°13 du 28 novembre 2026 :

| Contrôle | Résultat |
|---|---|
| `Tests unitaires` | Vert, 1 min 01 |
| Les 9 constructions, avec Trivy | Vertes, de 43 s à 54 s |
| `Étiquettes dans helm/values` | **Rouge** en 6 s |
| `Vérifier le rendu des charts` | `== identity-api`, puis le même message qu'en local, à `deployment.yaml:33:10`, puis `exit code 1` |
| `Commiter et pousser` | Ignoré |
| Dépôt | Aucun commit du robot après `48b6fd9` |
| Images `:48b6fd9` | Publiées sur ghcr.io, jamais désignées par un fichier de valeurs |
| Cluster | Argo CD n'a rien reçu de nouveau : il reste sur `741902f`, les images en `:9e33b3a` |
| Durée totale | 2 min 8 |

La simulation a été annulée dans le commit `c5705d5` ; `git diff 9e33b3a -- .github/workflows/images.yml` ne montre plus aucune différence. L'exécution n°14 qui a suivi est verte en 2 min 19 : les 9 rendus passent et le robot commite `c618b35` avec l'étiquette `c5705d5`. Le cluster l'a suivi : les 9 images en `:c5705d5`.

**Leçon :** un garde-fou dans un modèle ne protège que si quelque chose le déclenche avant le cluster. Le 26 novembre, il n'existait pas ; aujourd'hui, il existe et il est exécuté entre la modification automatique et le déploiement automatique.

## 7. Le workflow des charts

### Alarme ou barrière

Les modifications faites à la main dans `helm/` et `argocd/` sont poussées directement sur `main`. Le workflow et Argo CD partent alors **en même temps**, et Argo CD n'attend pas le workflow. Sur un push direct, ce workflow est une **alarme** : il signale en une dizaine de secondes un chart cassé qu'Argo CD a peut-être déjà lu.

Il devient une **barrière** seulement avec une *pull request* : la modification reste sur une branche, qu'Argo CD ne suit pas, tant qu'elle n'est pas fusionnée. Le déclencheur `pull_request` est donc présent dès maintenant.

> **Note du 8 décembre 2026.** C'est fait : `main` est protégée par une règle qui exige ce contrôle, et le filtre `paths` a été retiré du déclencheur `pull_request` pour qu'il se lance sur toutes les *pull requests* ([guide 06](06-protection-main.md)). Le fichier ci-dessous montre l'état du 28 novembre.

### Le fichier

Le fichier complet : [.github/workflows/charts.yml](../../.github/workflows/charts.yml).

```yaml
on:
  push:
    branches: [main]
    paths: [helm/**, argocd/**, .github/workflows/charts.yml]   # écrit en liste dans le fichier
  pull_request:
    paths: [helm/**, argocd/**, .github/workflows/charts.yml]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  validate:
    name: Lint, rendu et schémas
    runs-on: ubuntu-latest
    env:
      HELM_VERSION: v4.3.1
      HELM_SHA256: 0403a88ae20913d11b10a2467b50087721fea7581736da6b9d3992f5357fe54b
      KUBECONFORM_VERSION: v0.8.0
      KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
      KUBERNETES_VERSION: 1.36.5
      CRD_SCHEMAS: https://raw.githubusercontent.com/datreeio/CRDs-catalog/b50f3fbc45169a14b6d2d3f767b32fd96ef4a3fa/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json
    steps:
      # checkout, puis installation de Helm et kubeconform : archives vérifiées par leur somme
      - name: Lire les releases dans argocd/eshop.yaml
        run: |
          sed -nE 's/^ *- \{release: ([a-z0-9-]+), chart: ([a-z0-9-]+)\}.*/\1 \2/p' \
            argocd/eshop.yaml > "$RUNNER_TEMP/releases.txt"
          cat "$RUNNER_TEMP/releases.txt"
          n=$(wc -l < "$RUNNER_TEMP/releases.txt")
          echo "$n releases"
          [ "$n" -gt 0 ] || { echo "::error::Aucune release lue dans argocd/eshop.yaml"; exit 1; }
      - name: Lint et rendu
        run: |
          mkdir -p "$RUNNER_TEMP/rendu"
          while read -r release chart; do
            echo "== $release ($chart)"
            helm lint "helm/$chart" -f "helm/values/$release.yaml" --quiet
            helm template "$release" "helm/$chart" -f "helm/values/$release.yaml" -n eshop \
              > "$RUNNER_TEMP/rendu/$release.yaml"
          done < "$RUNNER_TEMP/releases.txt"
      - name: Valider les objets (kubeconform)
        run: |
          kubeconform -strict -summary -kubernetes-version "$KUBERNETES_VERSION" \
            -schema-location default -schema-location "$CRD_SCHEMAS" "$RUNNER_TEMP/rendu"
```

| Choix | Raison |
|---|---|
| La liste lue dans `argocd/eshop.yaml` | Une release ajoutée à Argo CD est contrôlée d'office, sans quatrième copie de la liste. Le format `{release: …, chart: …}` est régulier : `sed` suffit, sans installer `yq`. Le fichier est en CRLF : le `.*` final absorbe le `\r` |
| `[ "$n" -gt 0 ]` | Si le format de la liste change et que `sed` ne lit plus rien, le contrôle échoue au lieu de passer à vide |
| `helm lint --quiet` | Seulement les avertissements et les erreurs : le message `icon is recommended` disparaît |
| Un fichier par release | En cas d'objet invalide, le nom du fichier dit quelle release est en cause |
| Pas de `-ignore-missing-schemas` | Une nouvelle sorte d'objet sans schéma est une erreur, pas un objet sauté (section 4) |
| `contents: read` | Le workflow ne publie et ne commite rien |

### Le cas normal

Exécution n°1, commit `2fdd9e0`, déclenchée par le push de `charts.yml` le 28 novembre 2026 :

| Étape | Résultat |
|---|---|
| Durée du job | 10 s |
| Lire les releases | Les 13 lignes `release chart`, puis `13 releases` |
| Lint et rendu | 13 lignes `== <release> (<chart>)`, aucun message de lint |
| kubeconform | `Summary: 39 resources found in 13 files - Valid: 39, Invalid: 0, Errors: 0, Skipped: 0` |

### La preuve du blocage

Pour prouver le blocage sans toucher au site, la faute est passée par une **branche et une pull request** : Argo CD ne suit que `main`. La faute choisie, `containerPort` écrit `contanerPort` à la ligne 52 du modèle du `Deployment`, n'est visible que par `kubeconform`.

```bash
git switch -c test/charts-champ-invalide
sed -i '52s/containerPort/contanerPort/' helm/eshop-service/templates/deployment.yaml
helm template basket-api helm/eshop-service -f helm/values/basket-api.yaml -n eshop > /tmp/basket.yaml && echo "rendu : OK"
kubeconform -strict -summary -kubernetes-version 1.36.5 /tmp/basket.yaml
```

En local : `rendu : OK`, puis `Deployment basket-api is invalid` avec deux messages, `missing property 'containerPort'` et `additional properties 'contanerPort' not allowed`.

La branche a été poussée (commit `05ff493`), puis la *pull request* n°1 ouverte vers `main`. Exécution n°2 du workflow, le 2 décembre 2026 :

| Contrôle | Résultat |
|---|---|
| Déclencheur | `pull_request` : le push de la branche seul n'a rien lancé |
| Durée du job | Échec en 7 s |
| Lint et rendu | **Vert** : Helm ne voit pas la faute |
| kubeconform | **Rouge** : les 9 `Deployment` d'`eshop-service` rejetés, chacun avec `at '/spec/template/spec/containers/0/ports/0': additional properties 'contanerPort' not allowed`. Bilan `Valid: 30, Invalid: 9, Errors: 0, Skipped: 0` |
| Page de la PR | « All checks have failed », 1 contrôle en échec |
| Bouton « Merge pull request » | **Toujours actif** : sans règle de protection sur `main`, le contrôle informe mais n'empêche pas la fusion |
| `main` et cluster | Inchangés |

La PR n°1 a été fermée sans fusion le 2 décembre 2026 (`merged: false` selon l'API de GitHub), et la branche supprimée, en local comme sur GitHub. La PR fermée reste consultable comme trace de la preuve.

**Leçon :** les niveaux de contrôle ne se remplacent pas. La même faute passe `helm lint` et `helm template`, et seul le schéma la voit ; à l'inverse, le garde-fou `kindIs` du modèle n'existe que pour le rendu.

## 8. Les limites

| Limite | Conséquence |
|---|---|
| ~~Les modifications faites à la main dans `helm/` et `argocd/` ne sont pas encore contrôlées~~ | ~~Un chart cassé poussé seul n'est vu qu'au déploiement.~~ Réglé le 28 novembre 2026 par le workflow `charts.yml` (section 7), avec la réserve de la ligne suivante |
| ~~Sur un push direct sur `main`, le workflow est une alarme~~ | ~~Argo CD peut lire un chart cassé avant la fin du contrôle.~~ Réglé le 7 décembre 2026 : `main` n'accepte plus que des *pull requests* au contrôle vert, prouvé le 8 décembre ([guide 06](06-protection-main.md)) |
| ~~Le rendu ne valide pas les objets~~ | ~~Un champ mal orthographié dans un `Deployment` passe `helm template`.~~ Réglé par `kubeconform` dans le workflow `charts.yml` ; prouvé le 2 décembre 2026. Le contrôle du robot dans `images.yml`, lui, ne fait que le rendu : les valeurs du robot ne changent que l'étiquette |
| Les schémas Kubernetes ne sont pas épinglés | `kubeconform` les lit dans `yannh/kubernetes-json-schema`, branche `master`, au moment du contrôle. Le catalogue des CRD, lui, est épinglé sur un commit. Les schémas pourraient être épinglés de la même façon avec `-schema-location` |
| Les schémas des CRD ne sont pas ceux du cluster | Le catalogue décrit les versions qu'il a publiées, pas forcément celles de Gateway API, Envoy Gateway et Sealed Secrets installées. Un écart pourrait refuser un champ valide ou en accepter un que le cluster refuse |
| `KUBERNETES_VERSION` est écrite à la main | Après une mise à jour du cluster, elle doit être changée dans `charts.yml` |
| Aucune validation côté serveur | `kubectl apply --dry-run=server` ferait tout valider par le vrai serveur d'API, CRD et webhooks compris. Impossible depuis GitHub : le cluster n'est pas joignable |
| La somme SHA-256 vient du même serveur que l'archive | Elle garantit que le binaire reste celui publié le 27 novembre 2026, pas qu'il est authentique. La signature GPG (`.asc`), vérifiée avec la clé des mainteneurs de Helm, le prouverait. Même remarque pour le fichier `CHECKSUMS` de `kubeconform` |
| La liste des 9 services est écrite trois fois dans `images.yml` | La matrice, le `sed` et le rendu. Un service ajouté doit l'être aux trois endroits |
| Les valeurs elles-mêmes ne sont pas décrites | Un fichier `values.schema.json` dans le chart ferait refuser par Helm, et donc par Argo CD, une étiquette qui n'est pas une chaîne de 7 caractères hexadécimaux. Il remplacerait le garde-fou `kindIs` |
