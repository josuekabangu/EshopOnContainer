# Argo CD

## Rôle

Ce répertoire dit à **Argo CD** quoi déployer. Tout ce qu'il contient est appliqué par l'**Application racine**, [racine.yaml](racine.yaml), la seule déposée par Ansible :

| Fichier | Objet | Ce qu'il déploie |
|---|---|---|
| [racine.yaml](racine.yaml) | `Application` | Le dossier `argocd/` lui-même, sauf ce fichier |
| [eshop.yaml](eshop.yaml) | `ApplicationSet` | Les 13 releases d'eShop, chacune avec son chart et son fichier de valeurs de [helm/](../helm/README.md) |
| [metrics-server.yaml](metrics-server.yaml) | `Application` | `metrics-server`, chart officiel, valeurs dans [observability/](../observability/README.md) |
| [kube-prometheus-stack.yaml](kube-prometheus-stack.yaml) | `Application` | Prometheus, Grafana et leurs collecteurs, chart officiel, valeurs dans `observability/` |
| [opentelemetry-collector.yaml](opentelemetry-collector.yaml) | `Application` | Le collecteur OpenTelemetry qui reçoit les mesures d'eShop, chart officiel, valeurs dans `observability/` |
| [grafana-dashboards.yaml](grafana-dashboards.yaml) | `Application` | Les tableaux de Grafana du dossier `observability/grafana/dashboards/`, rendus par kustomize |

Ajouter un outil au cluster revient à ajouter son fichier ici.

Argo CD tourne dans le cluster. Il lit la branche `main` du dépôt sur GitHub et applique au cluster ce qu'il y trouve : c'est l'approche GitOps, où le dépôt est la seule description de ce qui doit tourner. Personne ne lance `helm` ni `kubectl apply` pour déployer eShop.

## Ce qui a été fait

| Étape | Guide |
|---|---|
| Argo CD installé par un rôle Ansible, son interface exposée à une adresse fixe de MetalLB | [06-gitops/01](../docs/06-gitops/01-installation.md) |
| Les 13 releases déclarées par un seul `ApplicationSet` ; les objets déployés par Helm repris sans coupure, après correction de deux écarts permanents dans les charts | [06-gitops/02](../docs/06-gitops/02-applicationset.md) |
| La synchronisation rendue automatique, Helm retiré de la boucle, la chaîne complète prouvée : un push de code arrive au cluster sans aucune commande | [06-gitops/03](../docs/06-gitops/03-synchronisation-automatique.md) |
| L'`ApplicationSet` appliqué par Ansible : un cluster reconstruit se remplit seul depuis GitHub | [06-gitops/04](../docs/06-gitops/04-amorcage.md) |
| Chaque modification de ce répertoire vérifiée par la CI, avec le rendu des 13 releases qu'il déclare | [05-ci/05](../docs/05-ci/05-validation-charts.md) |
| L'Application racine : le dossier géré par Argo CD lui-même, l'`ApplicationSet` adopté sans coupure ; Ansible ne dépose plus qu'elle | [06-gitops/05](../docs/06-gitops/05-application-racine.md) |
| Les outils d'observabilité ajoutés chacun par un fichier : `metrics-server`, `kube-prometheus-stack`, le collecteur OpenTelemetry, les tableaux de Grafana | [07-observabilite/01](../docs/07-observabilite/01-budget-et-metrics-server.md) à [05](../docs/07-observabilite/05-tableaux-grafana.md) |

## Les rôles

### La chaîne de déploiement

| Acteur | Rôle |
|---|---|
| GitHub Actions | Construit les images et écrit leur étiquette dans `helm/values/`, sur `main` ([.github/workflows/](../.github/workflows/README.md)) |
| Argo CD | Voit le nouveau commit, rend les charts et applique les objets au cluster |
| Ansible | Installe Argo CD et dépose l'Application racine à la construction du laboratoire ; il ne déploie rien lui-même |
| Helm | Ne sert plus qu'à **rendre** les charts, à l'intérieur d'Argo CD ; il n'installe plus de release |

### Le fichier `racine.yaml`

| Partie | Rôle |
|---|---|
| `path: argocd`, `directory` | Applique les fichiers YAML du dossier, premier niveau seulement (`recurse: false`) |
| `exclude: racine.yaml` | La racine ne se gère pas elle-même : sa modification passe par `kubectl apply` ou une reconstruction |
| Pas de *finalizer* | Supprimer la racine ne supprime rien de ce qu'elle a créé |
| `automated`, `prune`, `selfHeal` | Un fichier ajouté est appliqué, un fichier retiré retire son outil. Sauf `eshop.yaml`, protégé par l'annotation `Prune=false` |

### Le fichier `eshop.yaml`

| Partie | Rôle |
|---|---|
| `generators.list` | Les 13 couples release et chart : quatre charts propres (`eshop-platform`, `postgres`, `redis`, `rabbitmq`) et neuf services sur `eshop-service` |
| `template` | Le modèle d'`Application` : le contrôleur en génère une par couple, du nom de la release. Chaque service se synchronise et se dépanne séparément |
| `source` | Le dépôt, la branche `main`, le chemin `helm/<chart>` et le fichier de valeurs `../values/<release>.yaml`, relatif au chart |
| `destination` | Le cluster lui-même, espace de noms `eshop` |
| `goTemplate`, `missingkey=error` | Une clé mal orthographiée fait échouer la génération au lieu de produire un nom vide |
| `automated`, `selfHeal`, `prune` | Ce qui est dans `main` est appliqué ; une modification faite à la main est annulée ; un objet retiré du dépôt est supprimé |
| `ServerSideApply`, `CreateNamespace` | Application côté serveur, comme Helm 4 ; l'espace de noms créé s'il manque, sur un cluster neuf |
| `preserveResourcesOnDeletion` | Supprimer l'`ApplicationSet` ne supprime pas ce qui tourne, PostgreSQL et ses données compris |

## Utilisation

Les commandes `kubectl` s'exécutent depuis WSL2, sur `kube-control` :

```bash
kubectl() { ssh -i $HOME/.ssh/vagrant/kube-control vagrant@192.168.57.10 kubectl "$@"; }
```

### Voir l'état des 13 applications

```bash
kubectl -n argocd get applications -o custom-columns=NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision
```

**Attendu :** les 13 `Synced Healthy`, sur le dernier commit de `main`.

### Se connecter à l'interface

L'interface répond à `https://192.168.57.21`, avec un certificat auto-signé : le navigateur avertit, c'est attendu. Le compte est `admin`. Son mot de passe est généré par Argo CD à l'installation ; il se copie directement dans le presse-papiers de Windows :

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o 'jsonpath={.data.password}' | base64 -d | clip.exe
```

| Élément | Rôle |
|---|---|
| `jsonpath={.data.password}` | Le seul champ utile du secret, encodé en base64 |
| `base64 -d` | Le décode, dans WSL2 |
| `clip.exe` | Le place dans le presse-papiers de Windows : **rien ne s'affiche** |

Le mot de passe se colle ensuite dans la page de connexion. Il ne doit apparaître ni à l'écran ni dans un fichier. Chaque reconstruction du laboratoire installe un nouvel Argo CD, donc un nouveau mot de passe ([06-gitops/01](../docs/06-gitops/01-installation.md), section 4).

### Changer ce qui tourne

Par un commit sur `main`, jamais par `kubectl` : Argo CD annulerait la modification.

| Pour… | Modifier |
|---|---|
| Une nouvelle version d'un service | Rien : la CI écrit l'étiquette, Argo CD déploie |
| Une configuration, un port, un secret | Le chart ou le fichier de valeurs, dans [helm/](../helm/README.md) |
| Revenir en arrière | `git revert` du commit fautif, puis push. `helm rollback` ne s'applique plus |

### Modifier ce dossier

| Pour… | Faire |
|---|---|
| Modifier `eshop.yaml` (une release, une option) | Une PR. Après la fusion, la racine l'applique seule |
| Ajouter un outil | Une PR qui ajoute son fichier `Application` ici |
| Retirer un outil | Une PR qui retire son fichier : `prune` le supprime du cluster |
| Modifier `racine.yaml` (rare) | Une PR, puis, après la fusion, depuis la racine du dépôt : `kubectl apply -f - < argocd/racine.yaml` |

Le fichier est envoyé par l'entrée standard : `kubectl` tourne sur la VM, le fichier est sur le poste. Ce qu'on applique à la main doit être ce qui est déjà sur `main`.

## État actuel

- L'Application racine gère le dossier `argocd/` : 18 applications `Synced Healthy`, la racine, les 13 d'eShop, `metrics-server`, `kube-prometheus-stack`, `opentelemetry-collector` et `grafana-dashboards`.
- Les 13 applications sont générées par l'`ApplicationSet` et synchronisées automatiquement sur `main`.
- Une reconstruction du laboratoire donne un cluster qui se remplit seul depuis GitHub, sans commande de déploiement.
- Un push de code arrive au cluster sans intervention, en moins de cinq minutes.

## Pour aller plus loin

| Sujet | Où |
|---|---|
| Pourquoi un `ApplicationSet` plutôt que 13 `Application` ou une application parente | [06-gitops/02](../docs/06-gitops/02-applicationset.md), section 2 |
| Pourquoi l'interface n'est pas derrière le point d'entrée d'eShop | [06-gitops/01](../docs/06-gitops/01-installation.md), section 4 |
| Un écart qui ne disparaît pas après une synchronisation | [06-gitops/02](../docs/06-gitops/02-applicationset.md), section 5 |
| Pourquoi une racine en plus de l'`ApplicationSet`, et ce qui l'a prouvée | [06-gitops/05](../docs/06-gitops/05-application-racine.md) |
| Les limites : projet `default`, pas de webhook, compte `admin` unique, `Application` des outils non validées par la CI | Section « Les limites » de chaque guide de [06-gitops](../docs/06-gitops/) |
| L'installation d'Argo CD | Le rôle [lab-local/ansible/roles/argocd/](../lab-local/ansible/roles/argocd/tasks/main.yml) |
