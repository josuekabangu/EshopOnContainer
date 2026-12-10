# 06 — La protection de `main`

## 1. Objectif

Le [guide 05](05-validation-charts.md) a ajouté le workflow `charts.yml`, mais il restait une **alarme** : sur un push direct sur `main`, il devient rouge alors que le commit est déjà là, et Argo CD l'applique. Même dans une *pull request*, le bouton de fusion restait actif avec un contrôle rouge (PR n°1, 2 décembre 2026).

Ce guide en fait une **barrière** : `main` ne reçoit plus que des *pull requests* dont le contrôle `Lint, rendu et schémas` est vert. Seul le robot de la CI garde le droit de pousser directement, pour écrire les étiquettes des images.

**État au 8 décembre 2026 :** la règle est active depuis le 7 décembre. Trois preuves :

| Preuve | Résultat |
|---|---|
| Push direct sur `main` | Refusé par GitHub, avec deux raisons : pas de *pull request*, contrôle obligatoire absent |
| *Pull request* avec un chart cassé | Contrôle rouge marqué **Required**, bouton de fusion grisé |
| Commit du robot après la construction des images | Accepté, et il déclenche `charts.yml`, ce qu'il ne faisait pas avant |

## 2. Les choix

| Question | Choix | Raison |
|---|---|---|
| Outil de GitHub | Un *ruleset* (*Settings → Rules → Rulesets*) | Le mécanisme proposé aujourd'hui par GitHub, avec une liste d'exceptions par rôle, application ou clé de déploiement |
| Ce qui est exigé | Une *pull request*, et le contrôle `Lint, rendu et schémas` vert | Le contrôle n'a de valeur que s'il passe **avant** que la modification arrive sur `main`, la seule branche qu'Argo CD suit |
| Approbations | 0 | Une seule personne sur le dépôt : GitHub ne laisse pas approuver sa propre *pull request* |
| Branche à jour avant fusion | Non exigé | Le robot avance `main` à chaque construction : il faudrait mettre sa branche à jour avant presque chaque fusion |
| Exception pour le propriétaire du dépôt | **Aucune** | Avec une exception, la règle redeviendrait une alarme pour la seule personne qui pousse |
| Exception pour le robot | Une **clé de déploiement**, seule exception (section 4) | Ses commits d'étiquettes doivent continuer à arriver sur `main` sans intervention |

## 3. Les deux obstacles

Créer la règle telle quelle aurait cassé deux choses.

### Un contrôle obligatoire qui ne se lance pas

`charts.yml` ne se lançait sur une *pull request* que si elle touchait `helm/`, `argocd/` ou le workflow. Une *pull request* de documentation n'aurait donc jamais reçu le contrôle, et GitHub l'aurait attendu indéfiniment (« Expected — Waiting for status to be reported ») : impossible à fusionner.

Le filtre est retiré pour les *pull requests* seulement (commit `88745dd`, 7 décembre 2026) :

```yaml
on:
  push:
    branches: [main]
    paths:
      - helm/**
      - argocd/**
      - .github/workflows/charts.yml
  # Sans filtre : un controle obligatoire qui ne se lance pas laisse la PR en attente pour toujours
  pull_request:
  workflow_dispatch:
```

Le contrôle dure une dizaine de secondes : le lancer sur toutes les *pull requests* ne coûte presque rien.

### Le robot ne peut pas être exempté

Le job `update-values` d'`images.yml` pousse sur `main` avec le `GITHUB_TOKEN`. Avec la règle, ce push serait refusé, et plus aucune image ne serait déployée.

La liste des exceptions d'un *ruleset* propose des rôles, les *Deploy keys* et les applications installées, mais **pas** « GitHub Actions » sur ce dépôt personnel : une recherche `action` dans *Add bypass* répond « No suggestions ». Le `GITHUB_TOKEN` ne peut donc pas être exempté.

| Piste | Pourquoi elle ne marche pas |
|---|---|
| Le robot ouvre une *pull request* | Une *pull request* créée avec le `GITHUB_TOKEN` ne lance aucun workflow : le contrôle obligatoire ne viendrait jamais |
| Un jeton personnel (PAT) | Il agit au nom du propriétaire : l'exempter revient à exempter le propriétaire, et la barrière disparaît |
| Une clé de déploiement | Retenue : une clé SSH propre à ce dépôt, exemptée seule |

## 4. La clé de déploiement

Une *deploy key* est une clé SSH qui donne accès à **un seul dépôt**, sans lien avec le compte de son propriétaire. La partie publique est déclarée dans le dépôt ; la partie privée est donnée au job, et à lui seul.

### Créer la clé, sans afficher la partie privée

Dans WSL2, hors du dépôt :

```bash
d=$(mktemp -d)
ssh-keygen -t ed25519 -N '' -C 'eshop-ci-update-values' -f "$d/deploy_key" -q
cat "$d/deploy_key.pub"
```

| Élément | Rôle |
|---|---|
| `mktemp -d` | Un répertoire temporaire hors du dépôt : la clé ne peut pas être commitée par erreur |
| `-N ''` | Pas de phrase secrète : le job ne pourrait pas la saisir |
| `-C` | Un commentaire qui dit à quoi sert la clé |
| `cat … .pub` | Seule la clé **publique** est affichée |

La clé publique est déclarée dans **Settings → Deploy keys**, sous le nom `ci-update-values`, avec **Allow write access** : sans cette case, le push du robot serait refusé.

### Ranger la clé privée dans un environnement

La clé privée est rangée dans un **environnement** GitHub, pas dans les secrets du dépôt.

**Settings → Environments → New environment** :

| Réglage | Valeur | Raison |
|---|---|---|
| Nom | `values` | |
| *Deployment branches and tags* | *Selected branches and tags* : `main` | Seul un job qui tourne sur `main` peut entrer dans l'environnement. Un workflow lancé par une *pull request* ne peut pas lire la clé, même s'il modifie `images.yml` |
| Relecteurs, délai | Aucun | Le robot doit pousser sans intervention |
| Secret | `VALUES_DEPLOY_KEY` | La clé privée |

Pour le secret, la clé passe par le presse-papiers sans s'afficher, puis elle est effacée :

```bash
clip.exe < "$d/deploy_key"     # puis Ctrl+V dans le champ du secret, et « Add secret »
rm -rf "$d"
printf '' | clip.exe
```

Si l'historique du presse-papiers de Windows est activé (Win+V), l'entrée y reste : elle doit y être supprimée aussi.

Une clé privée perdue ne se récupère pas : il faut en créer une nouvelle et remplacer la clé publique dans *Deploy keys*. L'effacement vient donc **après** l'enregistrement du secret.

### Le job `update-values`

Le fichier complet : [.github/workflows/images.yml](../../.github/workflows/images.yml).

```yaml
  update-values:
    name: Étiquettes dans helm/values
    # Seulement si les neuf images ont été publiées
    needs: build
    runs-on: ubuntu-latest
    # Environnement réservé à main : seul ce job peut lire la clé de déploiement
    environment: values
    # Le push passe par la clé SSH, plus par le GITHUB_TOKEN : la lecture suffit
    permissions:
      contents: read
    steps:
      - name: Récupérer le dépôt
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
        with:
          # Clé de déploiement : seule exception à la règle qui protège main
          ssh-key: ${{ secrets.VALUES_DEPLOY_KEY }}
```

| Élément | Rôle |
|---|---|
| `environment: values` | Donne accès aux secrets de l'environnement. Sans lui, `secrets.VALUES_DEPLOY_KEY` vaut une **chaîne vide**, sans erreur |
| `ssh-key` | `checkout` règle `origin` en SSH avec cette clé : le `git pull --rebase` et le `git push` de la dernière étape l'utilisent |
| `contents: read` | Le job n'a plus besoin d'écrire avec le `GITHUB_TOKEN`. Surtout, si la clé manque, le push **échoue** au lieu de repasser en silence par le jeton |

Le reste du job ne change pas.

### Un effet nouveau : le robot déclenche `charts.yml`

Un push fait avec le `GITHUB_TOKEN` ne déclenche aucun workflow ([guide 02](02-etiquettes-helm.md)) ; un push fait avec une clé de déploiement, si. Les commits du robot touchent `helm/values/` : ils lancent désormais `charts.yml`, une validation de plus, gratuite.

Il n'y a pas de boucle : `images.yml` ne surveille pas `helm/`, et `charts.yml` ne commite rien.

## 5. Vérifier le robot, avant la règle

Le passage à la clé a été vérifié **avant** d'activer la règle : un robot en panne n'aurait alors bloqué aucun déploiement.

### Le premier essai ne prouvait rien

Le premier commit (`ff6bb1d`) n'ajoutait que `with: ssh-key`, sans `environment: values`, et gardait `contents: write`. L'exécution n°15 d'Images est verte en 3 min 49, et le robot a bien commité `f339c9d`. Mais :

| Indice | Ce qu'il montre |
|---|---|
| Le secret est un secret d'environnement | Sans `environment`, le job ne le voit pas : `ssh-key` reçoit une chaîne vide, et `checkout` utilise le `GITHUB_TOKEN` |
| `contents: write` toujours là | Le jeton pouvait pousser : rien n'a échoué |
| Aucun run de `charts.yml` pour `f339c9d` | Le push venait du `GITHUB_TOKEN`, qui ne déclenche aucun workflow |

**Leçon :** un essai vert ne prouve que ce qui ne pouvait pas réussir autrement. Ici, l'ancien chemin restait ouvert ; c'est `contents: read` qui l'a fermé.

### Le second essai

Commit `5faab3a`, avec `environment: values` et `contents: read`. Le 7 décembre 2026, heures en UTC relevées par l'API de GitHub :

| Contrôle | Résultat |
|---|---|
| Images n°16 | Vert en 2 min 10 |
| Commit du robot | `7757072`, « CI : images 5faab3a dans helm/values », auteur `github-actions[bot]` |
| Charts n°6 | **Déclenché par ce commit** (`push`), vert en 10 s |

Le job ne pouvait plus écrire avec le jeton, et son commit a lancé un workflow : le push est passé par la clé.

La page du dépôt affiche désormais **Deployments · values** : GitHub enregistre un « déploiement » à chaque passage d'un job dans un environnement. Sans conséquence ; Argo CD reste le seul à déployer sur le cluster.

## 6. La règle

**Settings → Rules → Rulesets → New ruleset → New branch ruleset**, créée le 7 décembre 2026 à 15:49 UTC :

| Réglage | Valeur |
|---|---|
| Nom | `main` |
| *Enforcement status* | **Active** |
| *Bypass list* | **Deploy keys**, *Always allow*. Rien d'autre |
| *Target branches* | *Include default branch* |
| *Restrict deletions* | Oui |
| *Block force pushes* | Oui |
| *Require a pull request before merging* | Oui, 0 approbation, fusion par *merge*, *squash* ou *rebase* |
| *Require status checks to pass* | `Lint, rendu et schémas`, source GitHub Actions. *Require branches to be up to date* : non |

L'option *Require an additional approval for unattributed Copilot pull requests* est cochée par défaut ; d'après sa description, elle ne joue que si un nombre d'approbations non nul est exigé.

Les règles appliquées à `main` se lisent sans connexion, le dépôt étant public :

```bash
curl -s https://api.github.com/repos/<propriétaire>/EshopOnContainer/rules/branches/main
```

Réponse : `deletion`, `non_fast_forward`, `pull_request` (`required_approving_review_count: 0`) et `required_status_checks` (`"context": "Lint, rendu et schémas"`, `"integration_id": 15368`, l'application GitHub Actions). La liste des exceptions, elle, n'est visible que dans les réglages.

## 7. Les trois preuves

### Un push direct est refusé

```bash
git commit --allow-empty -m "Test : push direct, doit être refusé"
git push
```

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "Lint, rendu et schémas" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

Le commit de test est annulé en local avec `git reset --soft HEAD~1` ; `git status -sb` affiche ensuite `## main...origin/main`, sans avance.

### Une *pull request* cassée ne se fusionne pas

La même casse que la panne du 26 novembre : une étiquette numérique sans guillemets, que le garde-fou `kindIs` du chart refuse.

```bash
git switch -c test/pr-bloquee
sed -i -E 's/^(  tag: )"?[0-9a-f]+"?/\13045452/' helm/values/catalog-api.yaml
git diff
git commit -am "Test : étiquette numérique, la PR doit rester bloquée"
git push -u origin test/pr-bloquee
```

*Pull request* n°2, le 8 décembre 2026 :

| Contrôle | Résultat |
|---|---|
| Charts n°7 | Déclenché par `pull_request`, **échec** en 8 s |
| Étape « Lint et rendu » | Les 5 premières releases passent ; à `== catalog-api (eshop-service)`, le garde-fou du chart : `Error: execution error at (eshop-service/templates/deployment.yaml:33:10): image.tag doit être une chaîne : mettre l'étiquette entre guillemets`, puis `exit code 1` |
| Étape « Valider les objets (kubeconform) » | Ignorée : le rendu a déjà échoué |
| Contrôle affiché | `Charts / Lint, rendu et schémas (pull_request)`, marqué **Required** |
| Bouton « Merge pull request » | **Grisé**. Aucune case pour fusionner malgré la règle : le propriétaire n'est pas dans les exceptions |
| Différence avec la PR n°1 du 2 décembre | Même contrôle rouge, mais le bouton restait actif |
| `main` et cluster | Inchangés |

La *pull request* a été fermée sans fusion (`merged: false` selon l'API de GitHub), puis la branche supprimée en local et sur GitHub. La suppression de la branche distante est permise : la règle ne protège que `main`.

### Le robot pousse toujours

Images lancé à la main (*Run workflow*), le 8 décembre 2026 :

| Contrôle | Résultat |
|---|---|
| Images n°17 | `workflow_dispatch` sur `7757072`, vert en 2 min 23 |
| Commit du robot | `fb843be`, « CI : images 7757072 dans helm/values », accepté sur `main` malgré la règle |
| Charts n°8 | Déclenché par ce commit, vert |
| Cluster | 13 applications Argo CD `Synced Healthy`, les 9 `Deployment` d'`eshop` en `:7757072` |

## 8. Travailler avec la règle

Chaque modification passe par une branche et une *pull request* :

```bash
git switch -c docs/sujet
# … modifications …
git add …
git commit -m "…"
git push -u origin docs/sujet
# ouvrir la PR avec le lien affiché par git push, attendre le contrôle vert, fusionner
git switch main
git pull
git branch -d docs/sujet
```

| Situation | Ce qui se passe |
|---|---|
| Push direct sur `main` | Refusé (`GH013`) |
| *Pull request* qui ne touche pas `helm/` | Le contrôle tourne quand même, une dizaine de secondes, et passe |
| *Pull request* qui casse un chart | Bouton de fusion grisé tant que le contrôle est rouge |
| Le robot a commité pendant la *pull request* | Fusion possible sans mise à jour de la branche : *Require branches to be up to date* n'est pas exigé |

## 9. Les limites

| Limite | Conséquence |
|---|---|
| La clé de déploiement est un secret puissant | Elle peut écrire dans tout le dépôt et contourne la règle. Elle est limitée par l'environnement `values`, réservé à `main` : seul un job qui tourne sur `main` et déclare cet environnement la lit, et toute modification des workflows passe désormais par une *pull request* |
| L'exception porte sur **toutes** les clés de déploiement | GitHub n'exempte pas une clé précise. Une autre clé ajoutée avec l'écriture contournerait aussi la règle : `ci-update-values` doit rester la seule clé en écriture |
| La clé n'expire pas | Aucun renouvellement automatique. La remplacer demande les mêmes étapes que sa création |
| Le propriétaire peut désactiver la règle | Elle protège des erreurs, pas d'un administrateur décidé |
| Les commits du robot ne passent pas par une *pull request* | Ils sont contrôlés avant leur commit par le rendu des 9 services ([guide 05](05-validation-charts.md), section 5), puis par `charts.yml` après leur arrivée sur `main` : une alarme, en plus de la barrière |
| ~~`images.yml` ne tourne pas sur les *pull requests*~~ | ~~Une modification du code d'`application/` est fusionnée sans que les tests aient tourné. Les tests et Trivy restent une barrière pour le **déploiement** (aucune étiquette écrite en cas d'échec), mais pas pour la fusion~~ **Levée le 10 décembre 2026** : second contrôle obligatoire `Tests, images et Trivy`, [guide 07](07-images-sur-pr.md) |
