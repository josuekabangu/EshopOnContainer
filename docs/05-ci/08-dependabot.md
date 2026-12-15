# 08 — Dependabot : les images de base et les actions

## 1. Objectif

Le [guide 07](07-images-sur-pr.md) a laissé deux limites :

- les images de base `sdk:10.0` et `aspnet:10.0` étaient des **étiquettes flottantes** : une image reconstruite par Microsoft arrivait au build suivant, sans que rien ne le montre ;
- l'exception Trivy sur la glibc (`CVE-2026-136270`) attend une nouvelle image `aspnet:10.0`, mais rien ne prévenait de sa sortie.

Ce guide désigne les images de base par leur **empreinte** et confie leur suivi à **Dependabot**, ainsi que celui des actions des workflows. Chaque mise à jour arrive en *pull request* et passe les deux contrôles obligatoires de `main`, comme une modification faite à la main.

**État au 10 décembre 2026 :**

| Élément | État |
|---|---|
| Images de base | Les 18 lignes `FROM` des 9 `Dockerfile` désignées par étiquette **et** empreinte (commit `f9ce201`) |
| `.github/dependabot.yml` | Actif depuis la PR n°13 (`020e7e7`) : `docker` chaque jour, `github-actions` chaque semaine |
| Première PR de Dependabot | N°14, `docker/login-action` 4.6.0 → 4.8.0, fusionnée (`267ebaf`) |
| Exception glibc | Toujours nécessaire : Microsoft n'a pas reconstruit `aspnet:10.0` |
| Cluster | 13 applications `Synced Healthy`, les 9 `Deployment` en `:267ebaf` |

## 2. Les notions

| Notion | Ce que c'est |
|---|---|
| Étiquette flottante | `aspnet:10.0` désigne la **dernière** image 10.0. Microsoft la reconstruit à chaque correctif de .NET ou d'Ubuntu : la même ligne `FROM` donne une autre image d'un jour à l'autre |
| Empreinte (*digest*) | `sha256:…` calculé sur le contenu de l'image. Une empreinte ne désigne qu'une seule image, pour toujours |
| `image:étiquette@sha256:…` | Docker utilise l'empreinte et **ignore** l'étiquette. L'étiquette reste pour le lecteur, et pour que Dependabot sache quelle série suivre |
| Index multi-architecture | L'empreinte relevée est celle de l'index (`manifest list`), qui regroupe `amd64`, `arm64`… Docker choisit l'image de la bonne architecture |
| Dependabot | Service de GitHub qui lit `.github/dependabot.yml`, cherche des versions plus récentes et ouvre une PR par mise à jour, ou par groupe |

Désigner par empreinte sans outil de suivi serait pire qu'une étiquette flottante : l'image ne bougerait plus jamais, même pour un correctif de sécurité. Les deux vont ensemble.

## 3. Les empreintes dans les `Dockerfile`

Les empreintes ont été relevées le 10 décembre 2026 sur `mcr.microsoft.com`, sans connexion :

```bash
for img in sdk aspnet; do
  curl -sI -H "Accept: application/vnd.docker.distribution.manifest.list.v2+json" \
    "https://mcr.microsoft.com/v2/dotnet/$img/manifests/10.0" | grep -i docker-content-digest
done
```

| Image | Empreinte |
|---|---|
| `dotnet/sdk:10.0` | `sha256:aff8e56307cc2389d1b07d60a2d9512402361d445be6e24630e1edf89ae50bcd` |
| `dotnet/aspnet:10.0` | `sha256:e4f02c02f087efd118ac2d279306df7ef2c686945dd9e42e53a5666564830cd7` |

Les 9 `Dockerfile` ont la même structure : une étape `build` sur le SDK, une étape `final` sur le runtime. Un seul `sed` les modifie tous :

```bash
sed -i \
  -e 's#^FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build#FROM mcr.microsoft.com/dotnet/sdk:10.0@sha256:aff8e56307cc2389d1b07d60a2d9512402361d445be6e24630e1edf89ae50bcd AS build#' \
  -e 's#^FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final#FROM mcr.microsoft.com/dotnet/aspnet:10.0@sha256:e4f02c02f087efd118ac2d279306df7ef2c686945dd9e42e53a5666564830cd7 AS final#' \
  docker/src/*/Dockerfile
grep -n '^FROM' docker/src/*/Dockerfile     # 18 lignes, toutes avec @sha256:
```

| Élément | Rôle |
|---|---|
| `#` comme séparateur | Les chemins d'image contiennent des `/` |
| `^FROM …` sans `$` | Le motif ne touche pas la fin de ligne : les `Dockerfile` en CRLF le restent |
| `AS build` / `AS final` dans le motif | Seules les lignes attendues sont remplacées : un `Dockerfile` différent ressortirait au `grep` |

Résultat, par exemple dans `docker/src/Basket.API/Dockerfile` :

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0@sha256:aff8e56307cc2389d1b07d60a2d9512402361d445be6e24630e1edf89ae50bcd AS build
# …
FROM mcr.microsoft.com/dotnet/aspnet:10.0@sha256:e4f02c02f087efd118ac2d279306df7ef2c686945dd9e42e53a5666564830cd7 AS final
```

## 4. Le fichier `.github/dependabot.yml`

Commit `11c2a8e`. Le fichier complet : [.github/dependabot.yml](../../.github/dependabot.yml).

```yaml
version: 2
updates:
  - package-ecosystem: docker
    directories:
      - /docker/src/*
    schedule:
      interval: daily
    # Rester sur .NET 10 : un passage à une version majeure se décide, il ne se reçoit pas
    ignore:
      - dependency-name: "*"
        update-types: [version-update:semver-major, version-update:semver-minor]
    # Une seule PR pour les neuf Dockerfile : les services restent sur la même image
    groups:
      images-dotnet:
        patterns: ["*"]
    commit-message:
      prefix: "CI"

  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    groups:
      actions:
        patterns: ["*"]
    commit-message:
      prefix: "CI"
```

| Élément | Rôle |
|---|---|
| Emplacement | **`.github/dependabot.yml`**, à la racine du dépôt. Ni dans `.github/workflows/`, où GitHub le prendrait pour un workflow invalide, ni dans `application/eShop/.github/`, que GitHub ne lit pas (section 7) |
| `directories: /docker/src/*` | Les 9 répertoires des `Dockerfile` d'un coup |
| `interval: daily` pour `docker` | Une image reconstruite par Microsoft corrige souvent une faille : l'exception de la glibc en attend une |
| `ignore` majeures et mineures | Seule la nouvelle empreinte de `10.0` est proposée, jamais `11.0`. Changer de version de .NET demande de modifier `global.json` et le code d'eShop : c'est un chantier, pas une mise à jour |
| `groups` | Sans eux : une PR par `Dockerfile`, donc 9 PR pour la même image, et des services qui divergent si on n'en fusionne qu'une partie |
| `github-actions`, `directory: /` | Dependabot lit lui-même `.github/workflows/`. Les actions sont désignées par l'empreinte de leur commit (guide 01) : sans suivi, elles ne bougeraient jamais |
| `interval: weekly` pour les actions | Moins urgent : une action n'est pas dans les images déployées |
| `commit-message.prefix` | Les commits de Dependabot commencent par `CI`, comme les autres commits de la CI |

### Pourquoi pas NuGet

| Raison | Détail |
|---|---|
| La règle d'`application/` | Le code d'eShop ne se modifie pas sans nécessité ([application/README.md](../../application/README.md)). Les PR NuGet toucheraient `Directory.Packages.props` à chaque version d'un des dizaines de paquets |
| Les failles des paquets sont déjà vues | Trivy les trouve dans les images : c'est ainsi que `CVE-2026-128145` a été corrigée ([guide 07](07-images-sur-pr.md), section 6) |
| Ce qu'on corrige reste une adaptation | Un épinglage décidé à la main, avec son commit et sa ligne dans le tableau des adaptations |

## 5. Les premiers passages

### La PR qui active Dependabot

PR n°13, deux commits (`f9ce201` et `11c2a8e`). Elle touche `docker/src/` : toute la chaîne tourne.

| Exécution | Résultat |
|---|---|
| Images n°30, PR n°13 | Vert en 2 min 21, 14 contrôles |
| Images n°31, `main` (`020e7e7`) | Vert, robot `2974426`, Charts n°25 vert |

Les images ont été reconstruites sur les empreintes épinglées. Ce sont celles que l'étiquette désignait le même jour : les images de base ne changent pas, seule l'étiquette de commit des 9 images change.

### Dependabot démarre seul

Dès la fusion, sans rien lancer, Dependabot a vérifié les deux écosystèmes : 2 passages `docker` et 2 passages `github-actions` à 13:43 UTC, tous réussis. Ils apparaissent dans l'onglet *Actions* sous les noms `docker in /docker/src/* - Update #…` et `github_actions in /. - Update #…`, et dans *Insights → Dependency graph → Dependabot*.

| Écosystème | Résultat |
|---|---|
| `docker` | **Aucune PR** : les empreintes épinglées sont les dernières de `sdk:10.0` et `aspnet:10.0` |
| `github-actions` | Une PR : `docker/login-action` 4.6.0 → 4.8.0 |

### La PR n°14

Ouverte par `dependabot[bot]`, titre `CI: Bump docker/login-action from 4.6.0 to 4.8.0 in the actions group`, étiquettes `dependencies` et `github_actions`. Une ligne :

```diff
-        uses: docker/login-action@dbcb813823bdd20940b903addbd779551569679f  # v4.6.0
+        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550  # v4.8.0
```

Dependabot garde la forme du dépôt : une empreinte de commit, la version en commentaire.

| Exécution | Résultat |
|---|---|
| Images n°32, lancé par `dependabot[bot]` | Vert en 2 min 18 : la PR touche `images.yml`, toute la chaîne tourne |
| Charts n°24 | Vert |
| Fusion | `267ebaf` |
| Images n°33, `main` | Vert en 2 min 24, robot `b273880`, Charts n°26 vert |
| Cluster | 13 applications `Synced Healthy`, les 9 `Deployment` en `:267ebaf` |

Un workflow lancé par Dependabot reçoit un `GITHUB_TOKEN` en lecture seule et ne voit pas les secrets du dépôt. La chaîne de PR a tourné en entier quand même : elle ne publie rien et n'a pas besoin de la clé de déploiement.

### L'exception de la glibc reste

Le rapport complet de Trivy dans Images n°33, pour `basket-api`, affiche toujours :

```text
│ libc-bin │ CVE-2026-136270 │ HIGH │ … │ 2.39-0ubuntu8.12 │ 2.39-0ubuntu8.13 │ The OUTPUT_CHARSET environment variable is not sanitized and …
│ libc6    │ CVE-2026-136270 │ HIGH │ … │ 2.39-0ubuntu8.12 │ 2.39-0ubuntu8.13 │ …
```

Cohérent avec l'absence de PR `docker` : Microsoft n'a pas encore reconstruit `aspnet:10.0`. L'entrée de [.trivyignore.yaml](../../.trivyignore.yaml) reste, jusqu'au 23 décembre 2026.

> **Mise à jour du 15 décembre 2026 : exception levée.** Le cycle de la section 6 s'est déroulé tel que prévu, avec une étape de preuve en plus :
>
> | Étape | Preuve |
> |---|---|
> | PR n°25 de Dependabot : nouvelles empreintes `sdk` et `aspnet` dans les 9 `Dockerfile` | 14 contrôles verts ; fusion `24193f0`, images publiées et étiquette écrite par le robot (`f62e0aa`) |
> | PR n°27 : l'entrée retirée de `.trivyignore.yaml`, remplacée par `vulnerabilities: []` | Modifier ce fichier relance les 9 constructions et Trivy (`images.yml`, filtre `paths`). Images n°49 verte **sans aucune exception** : la faille a bien disparu. Fusion `444144f` |
>
> Un contrôle vert sur la PR n°25 ne suffisait pas à conclure : l'exception masquait encore la faille. C'est la PR qui retire l'exception qui sert de test.
>
> Le déploiement des nouvelles images a ensuite été bloqué environ quatre heures par l'expiration du jeton de lecture du registre ([03-kubernetes/01](../03-kubernetes/01-registre-images.md), section 7). Les images corrigées, `444144f`, tournent depuis le 15 décembre vers 15 h 30.

## 6. Le cycle attendu

```text
Microsoft reconstruit aspnet:10.0
      │
      ▼
Dependabot (quotidien) ──► PR « CI: Bump dotnet/aspnet … in the images-dotnet group »
      │                     9 Dockerfile, nouvelle empreinte
      ▼
Images sur la PR : tests, 9 constructions, Trivy ──► rapport : 136270 a-t-il disparu ?
      │
      ▼
Fusion ──► main : publication, robot, Argo CD
      │
      ▼
PR suivante : retirer l'entrée de .trivyignore.yaml
```

| Situation | Que faire |
|---|---|
| PR `docker` verte, `136270` absent du rapport | Fusionner, puis retirer l'exception par une PR à part |
| PR `docker` verte, `136270` toujours là | Fusionner : l'image est plus récente. L'exception reste |
| PR rouge sur une nouvelle faille | Même tri qu'au guide 07 : corriger si c'est possible, sinon exception datée |
| Rien avant le 23 décembre | L'exception expire, Trivy bloque de nouveau. Décider : prolonger avec une raison écrite, ou passer par l'option A du guide 07 (`apt-get upgrade`) |

## 7. Les erreurs du parcours

| Erreur | Conséquence | Correction |
|---|---|---|
| Le contenu collé dans `application/eShop/.github/dependabot.yml` | Ce fichier existait : la configuration NuGet d'origine d'eShop. Il était écrasé, et GitHub ne l'aurait de toute façon pas lu : seul le `.github/` de la racine compte, comme pour les workflows (`git status` : `M`) | Copie à la racine, puis `git restore` du fichier d'eShop |
| Puis dans `.github/workflows/dependabot.yml` | Dependabot ne l'aurait pas lu, et GitHub Actions l'aurait pris pour un workflow sans `on:`, affiché en erreur | `mv` vers `.github/dependabot.yml`, avant tout commit |
| PR n°12 fermée au lieu de fusionnée | La section 7 du guide 07 n'est pas arrivée sur `main` (`merged: false` selon l'API) | Le commit, toujours présent en local, repris par `git cherry-pick` dans une nouvelle PR, n°15 |
| Branches distantes laissées après fusion | `git fetch --prune` ne les retire pas : il n'efface que les références de branches déjà supprimées sur GitHub | `git push origin --delete …`, et *Settings → General → Automatically delete head branches* |

## 8. Les limites

| Limite | Conséquence |
|---|---|
| Une action utilisée seulement sur `main` n'est pas testée par sa PR | `docker/login-action` est ignorée sur une PR : le contrôle vert de la PR n°14 prouvait que le reste n'était pas cassé, pas que la nouvelle version marchait. La vraie vérification a eu lieu sur `main`, après la fusion (Images n°33). Même chose pour le `checkout` par clé SSH d'`update-values`. Si elle échoue, rien n'est déployé, mais `main` reste rouge jusqu'à un retour en arrière |
| Dependabot ne suit que ce qui est écrit dans les fichiers | L'image de Trivy (`aquasec/trivy:0.76.2@sha256:…`), Helm et kubeconform sont dans des variables `env` ou des scripts : Dependabot ne les voit pas. Leur mise à jour reste manuelle |
| Les images de PostgreSQL, Redis et RabbitMQ | Déclarées dans les charts (`helm/`), pas dans des `Dockerfile` : non suivies |
| Fusionner sans lire | Une PR de Dependabot verte reste un changement de code d'un tiers. Les notes de version et le score *compatibility* affiché dans la PR aident à décider ; les contrôles ne remplacent pas cette lecture |
| `dependabot.yml` n'est pas validé par la CI | Une erreur dans le fichier se voit seulement dans *Insights → Dependency graph → Dependabot* |
