# Observabilité

## Rôle

Ce répertoire contient les **valeurs** des outils d'observabilité du cluster : un sous-dossier par outil, avec son `values.yaml`. Les charts eux-mêmes viennent des dépôts Helm de leurs auteurs ; ce qui les déploie est leur fichier `Application` dans [argocd/](../argocd/README.md), appliqué par l'Application racine.

```text
argocd/<outil>.yaml                   ──► chart officiel, version épinglée
observability/<outil>/values.yaml     ──► les réglages de ce laboratoire
```

Rien ici n'est appliqué à la main : un outil s'ajoute, se règle ou se retire par une pull request.

## Ce qui a été fait

| Étape | Guide |
|---|---|
| Pourquoi l'observabilité, budget mémoire et CPU du laboratoire mesuré ; `metrics-server` déployé par l'Application racine, `kubectl top` disponible | [07-observabilite/01](../docs/07-observabilite/01-budget-et-metrics-server.md) |
| Prometheus et Grafana par `kube-prometheus-stack` ; mot de passe de Grafana en `SealedSecret` ; limites mémoire corrigées d'après mesure ; disque de l'hôte presque plein détecté le premier jour | [07-observabilite/02](../docs/07-observabilite/02-prometheus-et-grafana.md) |

## Les outils

| Outil | Rôle | Valeurs | Déclaration |
|---|---|---|---|
| `metrics-server` | Consommation actuelle des nœuds et des pods, pour `kubectl top` et l'autoscaling. Pas d'historique | [metrics-server/values.yaml](metrics-server/values.yaml) | [argocd/metrics-server.yaml](../argocd/metrics-server.yaml) |
| `kube-prometheus-stack` | Prometheus (historique de 2 jours), Grafana et ses tableaux, `node-exporter`, `kube-state-metrics`, l'opérateur. Espace de noms `monitoring` | [kube-prometheus-stack/values.yaml](kube-prometheus-stack/values.yaml) | [argocd/kube-prometheus-stack.yaml](../argocd/kube-prometheus-stack.yaml) |

Prévus, dans cet ordre : le collecteur OpenTelemetry pour les métriques d'eShop, Loki et Alloy pour les journaux, les alertes (Alertmanager). Les traces (Tempo) seront décidées selon le budget restant.

## Les règles de ce répertoire

| Règle | Pourquoi |
|---|---|
| *Requests* CPU basses et explicites pour chaque outil | Le CPU est la ressource rare du Worker : les valeurs par défaut des charts suffiraient à bloquer le placement |
| Une limite mémoire, pas de limite CPU | Une limite mémoire empêche un outil de prendre la mémoire d'eShop ; une limite CPU ralentirait sans rien protéger |
| Une limite mémoire se fixe après une mesure (`kubectl top pod --containers`) | Deux limites estimées pour Grafana se sont révélées trop basses : `OOMKilled`, puis 93 % de la limite au repos |
| Le rendu du chart se vérifie avec Helm avant la PR | La CI ne valide pas les outils ; le rendu local a révélé deux erreurs de réglage avant le cluster |
| Un secret passe par un `SealedSecret` dans `extraManifests` | Un mot de passe généré par le chart changerait à chaque synchronisation d'Argo CD |
| Version du chart épinglée dans l'`Application` | Une mise à jour est une PR qui change un numéro, relue et contrôlée |
| Un commentaire au-dessus de chaque réglage qui s'écarte du chart | Le fichier dit pourquoi ce laboratoire diffère des valeurs par défaut |

## Utilisation

Les commandes `kubectl` s'exécutent depuis WSL2, sur `kube-control` :

```bash
kubectl() { ssh -i $HOME/.ssh/vagrant/kube-control vagrant@192.168.57.10 kubectl "$@"; }
```

### Voir la consommation

```bash
kubectl top nodes
kubectl -n eshop top pods
```

**Attendu :** une ligne par nœud et par pod. Juste après un redémarrage de `metrics-server`, `metrics not available yet` pendant environ une minute : il lui faut deux mesures.

### Vérifier l'API de métriques

```bash
kubectl get apiservice v1beta1.metrics.k8s.io
```

| Résultat | Signification |
|---|---|
| `AVAILABLE True` | Tout fonctionne |
| `False` | `metrics-server` déployé mais injoignable ou en erreur : `kubectl -n kube-system logs deploy/metrics-server --tail=20` |
| `NotFound` | Pas encore déployé : vérifier que la racine a lu le dernier commit (`kubectl -n argocd get application racine -o jsonpath='{.status.sync.revision}'; echo`) |

### Ouvrir Grafana

L'interface répond à `http://192.168.57.22`, compte `admin`. Le mot de passe se copie directement dans le presse-papiers de Windows, sans s'afficher :

```bash
kubectl -n monitoring get secret grafana-admin -o 'jsonpath={.data.admin-password}' | base64 -d | clip.exe
```

Deux requêtes utiles dans *Explore* :

| Requête | Attendu |
|---|---|
| `up == 0` | *No data* : toutes les cibles de Prometheus répondent |
| `100 * (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) > 90` | *No data*. Une ligne `mountpoint="/vagrant"` désigne le disque de l'hôte, qui porte aussi les disques des VM |

### Ajouter ou régler un outil

| Pour… | Modifier |
|---|---|
| Changer un réglage | `observability/<outil>/values.yaml`, par une PR |
| Changer de version | `targetRevision` dans `argocd/<outil>.yaml`, par une PR, après lecture des notes de version |
| Ajouter un outil | Une PR avec `argocd/<outil>.yaml` et `observability/<outil>/values.yaml` |
| Retirer un outil | Une PR qui retire son fichier d'`argocd/` : la racine le supprime du cluster |

## Pour aller plus loin

| Sujet | Où |
|---|---|
| Le budget du laboratoire, et pourquoi c'est le CPU qui limite | [07-observabilite/01](../docs/07-observabilite/01-budget-et-metrics-server.md), section 3 |
| Pourquoi la mémoire de `kubectl top` diffère de `free -m` | [07-observabilite/01](../docs/07-observabilite/01-budget-et-metrics-server.md), section 6 |
| Comment un fichier d'`argocd/` arrive au cluster | [06-gitops/05](../docs/06-gitops/05-application-racine.md) |
| Pourquoi les composants de kubeadm, Alertmanager et les webhooks de l'opérateur sont désactivés | [07-observabilite/02](../docs/07-observabilite/02-prometheus-et-grafana.md), section 3 |
| Un conteneur `OOMKilled` : trouver lequel, et pourquoi | [07-observabilite/02](../docs/07-observabilite/02-prometheus-et-grafana.md), section 6 |
