# 05 — L'Application racine : le dossier `argocd/` géré par Argo CD lui-même

## 1. Objectif

Jusqu'ici, Argo CD ne connaissait qu'un objet, l'`ApplicationSet` `eshop`, déposé par Ansible ([guide 04](04-amorcage.md)). Ce guide en relevait la limite : une modification d'`argocd/eshop.yaml` demandait `kubectl apply` ou un nouveau passage du playbook, et un **nouvel outil** (`metrics-server`, Prometheus, Grafana…) aurait demandé à chaque fois un nouveau fichier dans `argocd/`, une nouvelle tâche Ansible et une commande sur le cluster en place.

Ce guide ajoute une **Application racine** (*app of apps*) : une `Application` qui surveille le dossier `argocd/` sur `main` et applique tout ce qu'il contient. Ansible ne dépose plus qu'elle.

**État au 11 décembre 2026 :** la racine tourne et a **adopté** l'`ApplicationSet` existant, sans le recréer. Une modification d'`eshop.yaml` est arrivée au cluster par la seule fusion de sa PR. Les 13 applications d'eShop n'ont pas bougé : aucun pod recréé, aucun redémarrage. Le rôle Ansible dépose désormais la racine ; ce chemin ne sera éprouvé qu'à la prochaine reconstruction du laboratoire (section 7).

## 2. Pourquoi une racine maintenant

Le [guide 02](02-applicationset.md), section 2, avait écarté l'*app of apps* pour les 13 releases d'eShop : 13 fichiers presque identiques, là où un `ApplicationSet` n'en demande qu'un. Ce choix reste bon. La situation a changé autour :

| | Les 13 releases d'eShop | Les outils à venir |
|---|---|---|
| Forme | 13 fois le même modèle : un chart du dépôt, un fichier de valeurs | Chacun différent : chart publié par ses auteurs, version, espace de noms, options |
| Bon outil | Un `ApplicationSet` (une liste, un modèle) | Une `Application` par outil |

Les deux se combinent : la racine applique le dossier `argocd/`, qui contient l'`ApplicationSet` d'eShop **et** les `Application` des outils.

```text
Ansible ──dépose──► racine (Application)
                       │  surveille argocd/ sur main
                       ├──► eshop (ApplicationSet) ──► 13 Application ──► eShop
                       └──► metrics-server, Prometheus… (une Application par outil)
```

| Option écartée | Raison |
|---|---|
| Un fichier par pile, ajouté à Ansible | Chaque outil demande une tâche Ansible de plus, et un `kubectl apply` à la main sur le cluster en place |
| Un `ApplicationSet` pour les outils | Les outils n'ont presque rien en commun : le modèle serait fait d'exceptions |

## 3. Les fichiers

### `argocd/racine.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: racine
  namespace: argocd
  # Pas de finalizer resources-finalizer.argocd.argoproj.io : supprimer la racine ne supprime rien de ce qu'elle a créé
spec:
  project: default
  source:
    repoURL: https://github.com/josuekabangu/EshopOnContainer.git
    targetRevision: main
    path: argocd
    directory:
      recurse: false
      exclude: racine.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - ServerSideApply=true
```

| Élément | Rôle |
|---|---|
| `path: argocd`, `directory` | Une source « dossier » : Argo CD applique les fichiers YAML et JSON qu'il y trouve. `README.md` est ignoré |
| `recurse: false` | Seul le premier niveau : rien de caché dans un sous-dossier |
| `exclude: racine.yaml` | La racine ne se gère pas elle-même. Une racine qui se modifie elle-même peut se casser sans moyen de se réparer depuis Git ; la sienne passe par Ansible ou `kubectl apply` |
| Pas de *finalizer* | Supprimer la racine laisse en place l'`ApplicationSet` et les outils. Avec `resources-finalizer.argocd.argoproj.io`, sa suppression supprimerait tout ce qu'elle a créé |
| `prune: true` | Retirer le fichier d'un outil retire l'outil : le dossier décrit exactement ce qui tourne |
| `ServerSideApply=true` | Comme les 13 applications d'eShop ([guide 02](02-applicationset.md)) |

### `argocd/eshop.yaml` : protégé du `prune`

```yaml
metadata:
  name: eshop
  namespace: argocd
  # Géré par l'Application racine, mais jamais supprimé par elle (prune) :
  # retirer ce fichier par erreur ne doit pas retirer les 13 releases
  annotations:
    argocd.argoproj.io/sync-options: Prune=false
```

`prune: true` sur la racine est voulu pour les outils, pas pour eShop. Sans cette annotation, un `eshop.yaml` supprimé ou renommé par erreur ferait supprimer l'`ApplicationSet`. Ses `Application` seraient supprimées avec lui ; `preserveResourcesOnDeletion` garderait les objets d'eShop en place, mais plus rien ne les synchroniserait. Avec `Prune=false`, la racine signale l'objet comme en trop et ne le supprime pas.

### Le rôle Ansible

Dans [control_plane.yml](../../lab-local/ansible/group_vars/control_plane.yml), la variable change de nom et de fichier :

```yaml
argocd_racine_path: "/etc/kubernetes/argocd-racine.yaml"
```

Dans [roles/argocd/tasks/main.yml](../../lab-local/ansible/roles/argocd/tasks/main.yml), les trois tâches du [guide 04](04-amorcage.md), section 2, gardent leur forme (copie depuis le dépôt, `kubectl diff`, `kubectl apply` si écart) et déposent `argocd/racine.yaml` au lieu d'`argocd/eshop.yaml` :

```yaml
# Amorçage : une fois l'Application racine en place, Argo CD applique tout le dossier argocd/ depuis GitHub
# (l'ApplicationSet d'eShop, puis les outils). Le fichier vient du dépôt, pas du rôle : une seule source
- name: Déposer l'Application racine
  ansible.builtin.copy:
    src: "{{ playbook_dir }}/../../argocd/racine.yaml"
    dest: "{{ argocd_racine_path }}"
    # owner, group, mode : inchangés
```

Les deux tâches suivantes, `Comparer…` et `Appliquer…`, utilisent `argocd_racine_path` et enregistrent `argocd_racine_diff`.

## 4. La mise en place sur le cluster en place

Ansible ne dépose la racine qu'à la construction du laboratoire. Sur le cluster déjà construit, une seule commande, depuis WSL2 :

```bash
kubectl() { ssh -i $HOME/.ssh/vagrant/kube-control vagrant@192.168.57.10 kubectl "$@"; }
kubectl apply -f - < argocd/racine.yaml
```

Le fichier passe par l'entrée standard : `kubectl` tourne sur `kube-control`, le fichier est sur le poste.

### L'adoption de l'`ApplicationSet`

L'`ApplicationSet` `eshop` existait déjà, créé par Ansible. La racine ne le recrée pas : elle le compare à `argocd/eshop.yaml` sur `main`, applique l'écart, et le marque comme sien.

```bash
kubectl -n argocd get applicationset eshop -o jsonpath='{.metadata.annotations}'; echo
```

| Annotation | Ce qu'elle montre |
|---|---|
| `argocd.argoproj.io/tracking-id: racine:argoproj.io/ApplicationSet:argocd/eshop` | L'objet appartient à l'application `racine` : c'est ainsi qu'Argo CD sait ce qu'il gère, et ce qu'il pourrait supprimer par `prune` |
| `argocd.argoproj.io/sync-options: Prune=false` | Arrivée avec la fusion de la PR n°18 (section 5) |

## 5. Les preuves (11 décembre 2026)

| Étape | Résultat |
|---|---|
| `kubectl apply` de la racine | `application.argoproj.io/racine created` ; lue aussitôt : `OutOfSync Healthy`, la première synchronisation n'était pas finie |
| Quelques minutes plus tard | **14** applications `Synced Healthy` : la racine et les 13 d'eShop |
| `tracking-id` sur `eshop` | Présent : l'`ApplicationSet` est adopté, pas recréé |
| PR n°18 (`racine.yaml`, annotation, variable) | Charts n°31 vert en 10 s, Images n°38 vert en 16 s (aucun code : tests et constructions ignorés). Fusionnée en `7de2977` ; Charts n°32 vert sur `main` |
| Après la fusion, **sans aucune commande** | `Prune=false` présent sur l'`ApplicationSet` : la racine a lu `main` et appliqué la modification d'`eshop.yaml` |
| PR n°19 (tâches Ansible, section 6) | Images n°39 vert en 12 s, Charts n°33 vert en 9 s ; fusionnée en `20dfb52` |
| Pods d'eShop | Les 12, `Running`, **0 redémarrage**, âgés de 20 h (services) et 8 jours (PostgreSQL, RabbitMQ, Redis) : rien n'a été recréé |

La deuxième ligne du tableau précédent est le changement apporté par ce guide : avant, modifier `eshop.yaml` demandait `kubectl apply` après le push ([argocd/README.md](../../argocd/README.md)). Désormais, la fusion suffit.

## 6. Les erreurs du parcours

### La racine appliquée avant sa PR

La racine a été appliquée au cluster depuis le fichier local, **avant** que la PR n°18 existe. Sans conséquence, et instructif : la racine lit `argocd/` **sur `main`, à GitHub**, pas sur le poste. Elle a donc adopté l'`ApplicationSet` tel qu'il était sur `main`, sans l'annotation `Prune=false` encore locale. L'annotation n'est arrivée qu'avec la fusion.

L'ordre correct : fusionner d'abord, appliquer ensuite. Ce qu'on applique à la main doit être ce qui est sur `main`.

### Une PR qui laisse `main` incohérent

La PR n°18 devait contenir quatre fichiers, elle n'en contenait que trois : `main.yml` n'avait pas été modifié. Le `grep` de vérification l'avait montré (6 lignes avec l'ancienne variable), et `git commit` aussi (`3 files changed`).

| Entre `7de2977` et `20dfb52` | |
|---|---|
| `control_plane.yml` | Définit `argocd_racine_path` |
| `roles/argocd/tasks/main.yml` | Utilise toujours `argocd_applicationset_path` |
| Conséquence | Une reconstruction aurait échoué sur `'argocd_applicationset_path' is undefined` : Argo CD installé, mais rien à déployer |
| Pourquoi la CI n'a rien vu | Aucun workflow ne vérifie Ansible |

Corrigé par la PR n°19. À retenir : lire le résultat d'un contrôle avant d'enchaîner la commande suivante, et compter les fichiers du commit.

### `jsonpath` et `{"\n"}` à travers `ssh`

```text
error: error parsing jsonpath {.metadata.annotations}{\n}, unrecognized character in action: U+005C '\'
```

La fonction `kubectl` de WSL2 passe par `ssh`, et `ssh` envoie la commande au shell de `kube-control`, qui la **relit**. Les guillemets simples protègent l'expression sur le poste ; sur la VM, les guillemets doubles autour de `\n` sont retirés, et `kubectl` reçoit `{\n}`. Avec cette fonction, on termine la ligne par `; echo` plutôt que par `{"\n"}` dans l'expression. Pour la même raison, une expression qui contient une espace (`{range …}`) est coupée en plusieurs arguments sur la VM.

## 7. Les limites

| Limite | Conséquence |
|---|---|
| Le chemin Ansible n'a pas encore été éprouvé | La racine a été appliquée à la main sur le cluster en place. Une reconstruction prouvera que le rôle la dépose et que le cluster se remplit seul, comme au [guide 04](04-amorcage.md) |
| La racine ne se gère pas elle-même | Modifier `racine.yaml` demande toujours `kubectl apply` ou une reconstruction. C'est voulu (section 3), et ce fichier change rarement |
| La CI ne vérifie que l'`ApplicationSet` | `charts.yml` lit les releases d'`eshop.yaml` ; les `Application` des outils et `racine.yaml` ne sont validées par aucun workflow. Une faute ne se verra que dans Argo CD |
| Ansible n'est vérifié par aucun workflow | L'erreur de la section 6 serait passée inaperçue jusqu'à la prochaine reconstruction |
| Le projet `default` | La racine peut créer n'importe quel objet dans n'importe quel espace de noms. En équipe, un `AppProject` limiterait ce que le dossier `argocd/` a le droit de déclarer |

La limite du [guide 04](04-amorcage.md), « l'`ApplicationSet` est appliqué par Ansible, pas géré par Argo CD », est levée.

## 8. Commandes de référence

```bash
kubectl() { ssh -i $HOME/.ssh/vagrant/kube-control vagrant@192.168.57.10 kubectl "$@"; }

# La racine et les applications qu'elle a créées
kubectl -n argocd get applications

# À qui appartient l'ApplicationSet, et ses options de synchronisation
kubectl -n argocd get applicationset eshop -o jsonpath='{.metadata.annotations}'; echo

# Modifier racine.yaml lui-même (rare) : après la fusion
kubectl apply -f - < argocd/racine.yaml
```

## 9. Étape suivante

Ajouter le premier outil par un simple fichier dans `argocd/` : `metrics-server`, qui ouvre la série sur l'observabilité ([07-observabilite/01](../07-observabilite/01-budget-et-metrics-server.md)).
