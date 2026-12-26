# 03 — Le collecteur OpenTelemetry et le récepteur OTLP de Prometheus

## 1. Objectif

Le [guide 02](02-prometheus-et-grafana.md) a donné les métriques des **machines et des pods** : CPU, mémoire, redémarrages. Il ne dit rien de ce que fait eShop : combien de requêtes, combien de temps, combien d'erreurs. Ces mesures, eShop les produit déjà avec OpenTelemetry ([guide 01](01-budget-et-metrics-server.md), section 2), mais il ne les envoie nulle part.

Ce guide prépare leur arrivée. Il ajoute un **collecteur OpenTelemetry**, qui recevra les mesures d'eShop, et ouvre dans Prometheus un **récepteur OTLP** pour qu'il les reçoive à son tour. eShop lui-même n'est pas encore branché : c'est l'objet du [guide 04](04-mesures-eshop.md).

**État au 16 décembre 2026 :** l'application `opentelemetry-collector` est `Synced Healthy`. Le Collector tourne sur `kube-worker`, il écoute en OTLP sur les ports 4317 (gRPC) et 4318 (HTTP). Prometheus a redémarré avec son récepteur OTLP actif. Les deux ont été ajoutés par une seule PR, la n°32, sans aucune commande de déploiement.

## 2. Pourquoi un collecteur

### Deux façons de faire arriver des métriques dans Prometheus

| Mode | Fonctionnement | Ce qu'il demanderait ici |
|---|---|---|
| **Collecte (*scrape*)** | Prometheus interroge chaque service sur une route `/metrics` | Activer `MapPrometheusScrapingEndpoint` dans eShop : la ligne est commentée dans [Extensions.cs:112](../../application/eShop/src/eShop.ServiceDefaults/Extensions.cs#L112), et elle exige un paquet NuGet absent. Donc une modification du code, et les 9 images à reconstruire |
| **Envoi (OTLP)** | Chaque service envoie ses mesures à une adresse | Une seule variable d'environnement : eShop active ses exportateurs OTLP dès que `OTEL_EXPORTER_OTLP_ENDPOINT` est définie ([Extensions.cs:88-95](../../application/eShop/src/eShop.ServiceDefaults/Extensions.cs#L88-L95)) |

Le second mode a été retenu : **aucune ligne de code d'eShop à changer**, aucune image à reconstruire.

### Pourquoi ne pas envoyer directement à Prometheus

Prometheus sait recevoir de l'OTLP, mais **seulement des métriques**. Or eShop exporte trois signaux à la même adresse : métriques, traces et journaux. Le Collector se place entre les deux :

```text
                         ┌─ métriques ─► récepteur OTLP de Prometheus
9 services ─── OTLP ───► Collector ─┼─ traces ────► jetées pour l'instant
                         └─ journaux ──► jetés pour l'instant
```

| Avantage | Conséquence pour le laboratoire |
|---|---|
| Une seule adresse pour les 9 services | Le jour où les traces ou les journaux auront une destination, seule la configuration du Collector change, pas les 9 services |
| Les traces et journaux reçus puis jetés | Les services n'affichent pas d'erreur d'envoi en attendant leur destination |
| Un point de contrôle | Limiteur de mémoire, regroupement des envois, filtrage éventuel : au même endroit pour tout eShop |

## 3. Les fichiers

Même forme que les outils précédents ([guide 02](02-prometheus-et-grafana.md), section 3) : le chart vient de ses auteurs, les valeurs de ce dépôt, et l'`Application` est appliquée par la racine.

### `argocd/opentelemetry-collector.yaml`

```yaml
spec:
  sources:
    - repoURL: https://open-telemetry.github.io/opentelemetry-helm-charts
      chart: opentelemetry-collector
      targetRevision: 0.185.0
      helm:
        releaseName: opentelemetry-collector
        valueFiles:
          - $depot/observability/opentelemetry-collector/values.yaml
    - repoURL: https://github.com/josuekabangu/EshopOnContainer.git
      targetRevision: main
      ref: depot
  destination:
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

| Choix | Pourquoi |
|---|---|
| Dépôt Helm en HTTP | Le chart est aussi publié en OCI sur `ghcr.io`, mais le téléchargement y a été refusé (`403`) le 16 décembre |
| Chart `0.185.0` | Il installe le Collector `0.167.0` |
| Espace de noms `monitoring` | Avec Prometheus et Grafana : l'adresse du Collector devient `opentelemetry-collector.monitoring.svc` |
| Pas de `ServerSideApply` | Le chart ne contient aucune CRD volumineuse, contrairement à `kube-prometheus-stack` |

### `observability/opentelemetry-collector/values.yaml`

```yaml
mode: deployment

image:
  repository: otel/opentelemetry-collector-k8s

ports:
  jaeger-compact:
    enabled: false
  jaeger-thrift:
    enabled: false
  jaeger-grpc:
    enabled: false
  zipkin:
    enabled: false

config:
  receivers:
    jaeger: null
    zipkin: null
    prometheus: null
  exporters:
    debug: null
    nop: {}
    otlp_http/prometheus:
      endpoint: http://kube-prometheus-stack-prometheus.monitoring.svc:9090/api/v1/otlp
      tls:
        insecure: true
  service:
    pipelines:
      metrics:
        receivers: [otlp]
        exporters: [otlp_http/prometheus]
      traces:
        receivers: [otlp]
        exporters: [nop]
      logs:
        exporters: [nop]

resources:
  requests:
    cpu: 25m
    memory: 64Mi
  limits:
    memory: 128Mi
```

| Réglage | Pourquoi |
|---|---|
| `mode: deployment` | Un seul Collector central. Le mode `daemonset` (un par nœud) sert à lire les journaux et les métriques **des machines** : ce n'est pas le besoin, eShop envoie tout lui-même. Le chart refuse de rendre sans ce choix explicite |
| `image.repository` | Le chart exige aussi de nommer la distribution. `opentelemetry-collector-k8s` contient le récepteur OTLP et les exportateurs `otlp_http` et `nop` dont on a besoin |
| `ports.*.enabled: false` | Seuls les ports OTLP restent ouverts : eShop ne parle ni Jaeger ni Zipkin |
| `null` sous `receivers` et `exporters` | Retire ce que le chart ajoute par défaut. Les valeurs fournies sont **fusionnées** avec celles du chart : sans `null`, les récepteurs Jaeger, Zipkin et Prometheus resteraient déclarés |
| `otlp_http/prometheus` | Un exportateur OTLP en HTTP, nommé `prometheus`, vers le récepteur de Prometheus (`/api/v1/otlp`) |
| `tls.insecure: true` | Trafic interne au cluster, en HTTP, comme le reste du laboratoire |
| `nop` | Un exportateur qui jette tout : traces et journaux sont acceptés, puis abandonnés |
| `logs` sans `receivers` | Le récepteur `otlp` du chart reste dans ce pipeline : les deux listes sont fusionnées avec les valeurs par défaut du chart, et seule `exporters` est remplacée |
| `resources` | Valeurs de départ, à confirmer par la mesure (section 6), comme pour Grafana |

### `observability/kube-prometheus-stack/values.yaml`

Une seule ligne ajoutée sous `prometheus.prometheusSpec` :

```yaml
    # Accepte les mesures poussées en OTLP par le Collector (/api/v1/otlp)
    enableOTLPReceiver: true
```

Sans elle, Prometheus refuse les envois sur `/api/v1/otlp`. L'opérateur la traduit en argument de démarrage de Prometheus : le changer fait **redémarrer** le pod de Prometheus.

## 4. Vérifier le rendu avant la PR

La CI ne valide pas les `Application` des outils ([guide 02](02-prometheus-et-grafana.md), section 9). Le rendu se vérifie donc à la main, dans WSL2, depuis la racine du dépôt :

```bash
helm template opentelemetry-collector opentelemetry-collector \
  --repo https://open-telemetry.github.io/opentelemetry-helm-charts --version 0.185.0 \
  -n monitoring -f observability/opentelemetry-collector/values.yaml \
  | grep -E '^kind:|otlp_http|nop|image:|hostPort'

helm template kube-prometheus-stack kube-prometheus-stack \
  --repo https://prometheus-community.github.io/helm-charts --version 96.2.0 \
  -n monitoring -f observability/kube-prometheus-stack/values.yaml \
  | grep -n 'enableOTLPReceiver'
```

| Élément | Rôle |
|---|---|
| `helm template … --repo … --version` | Rend le chart comme Argo CD le fera, sans rien appliquer et sans accès au cluster |
| `grep -E '^kind:\|…'` | Ne garde que les lignes qui prouvent le résultat |

**Attendu, et obtenu :**
- Collector : quatre objets (`ServiceAccount`, `ConfigMap`, `Service`, `Deployment`), l'exportateur `otlp_http/prometheus`, `nop`, l'image `otel/opentelemetry-collector-k8s:0.167.0`, et **aucun** `hostPort` (il n'existe qu'en mode `daemonset`) ;
- `kube-prometheus-stack` : une ligne `enableOTLPReceiver: true`, dans l'objet `Prometheus`.

## 5. La mise en place

| PR | Contenu | Contrôles | Fusion |
|---|---|---|---|
| n°32 | `argocd/opentelemetry-collector.yaml`, `observability/opentelemetry-collector/values.yaml`, la ligne `enableOTLPReceiver` | Verts. Sur `main`, seul **Charts** a tourné : aucune image n'est concernée | `9043c60`, 16 décembre à 14 h 03 |

### Juste après la fusion

```bash
kubectl -n argocd get applications opentelemetry-collector kube-prometheus-stack -o custom-columns=NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status
kubectl -n monitoring get pods
kubectl -n monitoring get prometheus kube-prometheus-stack-prometheus -o custom-columns=OTLP:.spec.enableOTLPReceiver
kubectl -n monitoring logs deploy/opentelemetry-collector --tail=20
```

| Constat | Explication |
|---|---|
| `opentelemetry-collector` : `<none> <none>`, `Deployment` introuvable (`NotFound`) | La racine venait de créer l'`Application`, qui n'avait pas encore été synchronisée une première fois |
| `kube-prometheus-stack` : `Synced Degraded` | Prometheus redémarrait avec son nouvel argument : pod à `1/2`, 8 secondes d'âge |
| `OTLP` vaut `true` | Le réglage est déjà dans l'objet `Prometheus` |

Une relecture de la racine a été forcée, sans nécessité réelle : elle avait déjà vu le commit.

```bash
kubectl -n argocd annotate application racine argocd.argoproj.io/refresh=normal --overwrite
```

### Trois minutes plus tard

| Élément | État |
|---|---|
| `opentelemetry-collector`, `kube-prometheus-stack` | `Synced Healthy` |
| Pod du Collector | `Running 1/1` sur `kube-worker`, 0 redémarrage |
| Pod de Prometheus | `2/2 Running` |

Les journaux du Collector, abrégés :

```text
info  memorylimiter  Using percentage memory limiter  {"total_memory_mib": 128, "limit_percentage": 80, "spike_limit_percentage": 25}
info  memorylimiter  Memory limiter configured        {"limit_mib": 102, "spike_limit_mib": 32, "check_interval": 5}
warn  batchprocessor The batch processor is deprecated. Use exporter-level batching or the queue_batch processor.
info  otlpreceiver   Starting GRPC server  {"endpoint": "10.244.73.183:4317"}
info  otlpreceiver   Starting HTTP server  {"endpoint": "10.244.73.183:4318"}
info  service        Everything is ready. Begin running and processing data.
```

| Ligne | Ce qu'elle prouve |
|---|---|
| `memorylimiter` | Le chart ajoute un limiteur de mémoire, calé sur la limite du conteneur de 128 Mi. Au-delà de 70 Mi (102 − 32), le Collector refuse des envois ; à 102 Mi, il force la libération de mémoire. Il ralentit au lieu d'être tué par Kubernetes |
| `batchprocessor … deprecated` | Le chart ajoute aussi un processeur `batch`, qui regroupe les envois. Il fonctionne encore, mais il est déprécié (section 8) |
| `Starting GRPC server` et `HTTP server` | Les deux ports OTLP écoutent |
| `Everything is ready` | La configuration est valide et les trois pipelines ont démarré |

Le Collector est prêt, mais il ne reçoit encore rien : aucun service ne connaît son adresse.

## 6. La consommation

```bash
kubectl -n monitoring top pod
```

| Pod | 16 décembre, 16 h 23 | 16 décembre, 16 h 42 | Limite |
|---|---|---|---|
| Collector | 23 Mi, 3m de CPU | 27 Mi, 4m | 128 Mi |
| Prometheus | 370 Mi | 405 Mi | 1 Gi |

Les deux mesures ont été prises pendant le branchement d'eShop ([guide 04](04-mesures-eshop.md)) : la première quand 5 services sur 9 envoyaient déjà leurs mesures, la seconde avec les 9. Le Collector reste à un cinquième de sa limite. La hausse de Prometheus vient des nouvelles séries qu'il stocke.

## 7. Les erreurs du parcours

| Erreur | Conséquence | Correction |
|---|---|---|
| Fichier `argocd/opentelemetry-collector.yaml` créé alors que la branche active était `main` | Rien encore : le fichier n'était pas commité | `git switch -c observabilite/collector` avant tout commit : un fichier non suivi suit le changement de branche |
| VS Code signale « Missing property "file_format" » sur ce fichier | Fausse alerte : l'extension YAML choisit son schéma d'après le **nom** du fichier et prend cette `Application` pour une configuration déclarative d'OpenTelemetry | À ignorer : ni Argo CD ni la CI ne lisent ce schéma |
| Téléchargement du chart en OCI depuis `ghcr.io` | `403` | Dépôt Helm en HTTP (section 3) |
| État lu juste après la fusion | `<none>`, `NotFound`, puis `Degraded` : tout était en cours | Relire trois minutes plus tard, comme au [guide 02](02-prometheus-et-grafana.md), section 5 |

## 8. Les limites

| Limite | Conséquence |
|---|---|
| Processeur `batch` déprécié, ajouté par le chart | Un avertissement à chaque démarrage, et un composant appelé à disparaître. Correction prévue : le retirer et confier le regroupement à l'exportateur |
| Traces et journaux jetés | eShop les envoie déjà, mais rien ne les garde. Une erreur ne se voit encore que par `kubectl logs` |
| Un seul Collector | S'il est arrêté, les mesures d'eShop ne parviennent plus à Prometheus pendant ce temps. Les services continuent de fonctionner |
| Des séries **reçues**, et non collectées | Prometheus ne crée pas la série `up` pour ce qu'il reçoit en OTLP : `up == 0` ne verra pas un service d'eShop muet ([guide 04](04-mesures-eshop.md), section 6) |
| La CI ne valide pas les `Application` des outils | Le rendu local de la section 4 est la seule vérification avant le cluster |
| OTLP en HTTP, sans authentification | N'importe quel pod du cluster peut envoyer des mesures au Collector. Acceptable sur ce réseau privé |

## 9. Commandes de référence

```bash
# État de l'application et du pod
kubectl -n argocd get application opentelemetry-collector -o custom-columns=SYNC:.status.sync.status,HEALTH:.status.health.status
kubectl -n monitoring get pods -l app.kubernetes.io/name=opentelemetry-collector -o wide

# Le Collector a-t-il démarré ses pipelines ?
kubectl -n monitoring logs deploy/opentelemetry-collector --tail=20 | grep -E 'Everything is ready|error'

# Le récepteur OTLP de Prometheus est-il actif ?
kubectl -n monitoring get prometheus kube-prometheus-stack-prometheus -o custom-columns=OTLP:.spec.enableOTLPReceiver

# Mémoire, à comparer à la limite de 128 Mi
kubectl -n monitoring top pod -l app.kubernetes.io/name=opentelemetry-collector
```

## 10. Étape suivante

Brancher les 9 services d'eShop sur le Collector par le chart commun, puis lire leurs premières mesures dans Prometheus ([04 — Les mesures d'eShop](04-mesures-eshop.md)).
