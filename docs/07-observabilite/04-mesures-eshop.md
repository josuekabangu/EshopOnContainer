# 04 — Les mesures d'eShop : OTLP depuis le chart commun

## 1. Objectif

Le [guide 03](03-collecteur-opentelemetry.md) a installé le Collector et ouvert le récepteur OTLP de Prometheus. Ce guide y branche les **9 services d'eShop**, par quatre variables d'environnement ajoutées au chart commun `eshop-service`, puis lit leurs premières mesures dans Prometheus.

La seconde moitié du guide porte sur la **lecture** : avec très peu de trafic, plusieurs résultats de PromQL semblent faux (`NaN`, `0`, `1,11`, une latence de 10 secondes) alors qu'ils sont exacts. Chacun est expliqué avec la mesure qui l'a montré.

**État au 17 décembre 2026 :** les 9 services envoient leurs mesures. `target_info` compte 9 séries, de `eshop/basket-api` à `eshop/webhooks-api`, depuis le 16 décembre vers 16 h 24. Une visite de la boutique, commande comprise, apparaît route par route. Aucune ligne du code d'eShop n'a changé, aucune image n'a été reconstruite.

## 2. Ce qu'eShop fait déjà

Les 9 services appellent `AddServiceDefaults` ou `AddBasicServiceDefaults`, du projet commun [Extensions.cs](../../application/eShop/src/eShop.ServiceDefaults/Extensions.cs) :

| Signal | Ce qui est instrumenté | Lignes |
|---|---|---|
| Métriques | ASP.NET Core (requêtes reçues), client HTTP (requêtes émises), runtime .NET (mémoire, ramasse-miettes, threads) | 60-66 |
| Traces | ASP.NET Core, client gRPC, client HTTP | 67-79 |
| Journaux | Les journaux de l'application, avec message formaté et portées | 53-57 |

Les exportateurs ne s'activent que si une adresse est fournie :

```csharp
var useOtlpExporter = !string.IsNullOrWhiteSpace(builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]);
```

Sans cette variable, eShop mesure tout mais n'envoie rien. C'est l'état de tous les guides précédents.

## 3. Le chart commun

### Le bloc ajouté à `deployment.yaml`

Dans [deployment.yaml:47-59](../../helm/eshop-service/templates/deployment.yaml#L47-L59), après `HealthChecks__Expose` et avant les variables propres à chaque service :

```yaml
            {{- with .Values.otlpEndpoint }}
            # Mesures, traces et logs OpenTelemetry vers le Collector : sans cette variable, eShop n'exporte rien
            - name: OTEL_EXPORTER_OTLP_ENDPOINT
              value: {{ . | quote }}
            - name: OTEL_SERVICE_NAME
              value: {{ $.Release.Name }}
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: service.namespace={{ $.Release.Namespace }},service.instance.id=$(POD_NAME)
            {{- end }}
```

| Variable | Valeur rendue pour `basket-api` | Pourquoi |
|---|---|---|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://opentelemetry-collector.monitoring.svc:4317` | Active les exportateurs. Port 4317 : le SDK .NET envoie en gRPC par défaut |
| `OTEL_SERVICE_NAME` | `basket-api` | Sans elle, les 9 services s'appelleraient tous `unknown_service:dotnet` et seraient indiscernables |
| `POD_NAME` | Le nom du pod, lu par Kubernetes (`fieldRef`) | Sert à la variable suivante. Elle doit être déclarée **avant** : Kubernetes ne remplace `$(…)` que par une variable déjà définie plus haut dans la liste |
| `OTEL_RESOURCE_ATTRIBUTES` | `service.namespace=eshop,service.instance.id=basket-api-…` | L'espace de noms et l'instance : deux pods du même service restent distincts |

| Élément du modèle | Rôle |
|---|---|
| `{{- with .Values.otlpEndpoint }}` | Tout le bloc disparaît si l'adresse est vide : un service peut être débranché sans toucher au modèle |
| `{{ . \| quote }}` | Dans un `with`, `.` est l'adresse elle-même |
| `$.Release.Name`, `$.Release.Namespace` | Dans un `with`, `.` ne désigne plus les valeurs du chart : `$` revient à la racine |

### La valeur par défaut, dans `values.yaml`

```yaml
# Adresse OTLP (gRPC) du Collector OpenTelemetry ; vide : aucune exportation
otlpEndpoint: http://opentelemetry-collector.monitoring.svc:4317
```

Elle est dans les valeurs **communes** du chart ([helm/eshop-service/values.yaml](../../helm/eshop-service/values.yaml)) : les 9 services en héritent, aucun fichier de `helm/values/` ne change.

## 4. Vérifier avant la PR

Depuis la racine du dépôt, dans WSL2 :

```bash
helm lint helm/eshop-service
helm template basket-api helm/eshop-service -n eshop -f helm/values/basket-api.yaml | sed -n '/env:/,/ports:/p'
for s in basket-api catalog-api identity-api order-processor ordering-api payment-processor webapp webhook-client webhooks-api; do
  printf '%-18s ' $s; helm template $s helm/eshop-service -n eshop -f helm/values/$s.yaml | grep -c 'OTEL_'
done
```

| Commande | Attendu |
|---|---|
| `helm lint` | Aucune erreur |
| Rendu de `basket-api`, entre `env:` et `ports:` | `HealthChecks__Expose`, puis les quatre variables dans l'ordre, puis celles de `basket-api` |
| La boucle | `3` pour chacun des 9 services : les lignes `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME` et `OTEL_RESOURCE_ATTRIBUTES` |

Ici, contrairement au [guide 03](03-collecteur-opentelemetry.md), la CI vérifie vraiment le changement : `charts.yml` rend les 13 releases et valide leurs schémas ([05-ci/05](../05-ci/05-validation-charts.md)).

## 5. La mise en place

| PR | Contenu | Contrôles | Fusion |
|---|---|---|---|
| n°33 | Le bloc de `deployment.yaml` et la valeur `otlpEndpoint` | 6 contrôles verts. Sur `main`, seul **Charts** a tourné : `helm/` ne déclenche pas la construction des images | `4b30c09`, 16 décembre à 16 h 19 |

Argo CD n'a reconstruit aucune image : il a remplacé les 9 pods, avec leurs nouvelles variables.

### Le déploiement en deux temps

```bash
kubectl -n argocd get applications -o custom-columns=NAME:.metadata.name,REV:.status.sync.revision,SYNC:.status.sync.status,HEALTH:.status.health.status
kubectl -n eshop get pods
kubectl -n eshop exec deploy/basket-api -- printenv OTEL_SERVICE_NAME OTEL_RESOURCE_ATTRIBUTES
kubectl -n eshop logs deploy/basket-api --tail=50 | grep -iE 'otlp|export' || echo "aucune erreur d'export"
```

**Quatre minutes après la fusion :**

| Constat | Explication |
|---|---|
| `identity-api`, `ordering-api`, `order-processor`, `payment-processor`, `webapp` sur `4b30c09`, pods de moins de 90 s | Déjà remplacés |
| `basket-api`, `catalog-api`, `webhook-client`, `webhooks-api` encore sur `9043c60`, pods de 20 h | Pas encore relus par Argo CD : chaque `Application` a son propre cycle de 3 minutes au plus ([06-gitops/03](../06-gitops/03-synchronisation-automatique.md)) |
| `printenv` sur `basket-api` : `exit code 1` | L'ancien pod n'a pas ces variables. Ce n'est pas un échec |

**Vingt minutes après la fusion :**

| Élément | État |
|---|---|
| Les 14 applications d'eShop (13 releases et la racine) | `4b30c09`, `Synced Healthy` |
| Les 9 pods de services | Recréés il y a 17 à 20 minutes, 0 redémarrage |
| `printenv` sur `basket-api` | `basket-api` et `service.namespace=eshop,service.instance.id=basket-api-577c645ff7-28hkt` : `$(POD_NAME)` est bien remplacé par le vrai nom du pod |
| Journaux de `basket-api` | Aucune erreur d'export |

## 6. La preuve de bout en bout, dans Grafana

Dans *Explore*, source de données Prometheus.

### Les 9 services arrivent

```promql
count by (job) (target_info)
```

**Obtenu :** 9 séries, de `eshop/basket-api` à `eshop/webhooks-api`, chacune à 1, depuis 16 h 24.

Le récepteur OTLP de Prometheus traduit les attributs envoyés par eShop :

| Attribut OpenTelemetry | Devient dans Prometheus |
|---|---|
| `service.namespace` et `service.name` | Le label `job`, sous la forme `eshop/basket-api` |
| `service.instance.id` | Le label `instance`, le nom du pod |
| Les autres attributs de la ressource | La série `target_info`, une par instance |

`target_info` tient lieu de `up` : Prometheus ne crée pas `up` pour des séries **reçues** ([guide 03](03-collecteur-opentelemetry.md), section 8). Un service qui cesse d'envoyer devrait disparaître de cette requête après 5 minutes, la fenêtre de recherche par défaut de Prometheus. Ce cas n'a pas encore été provoqué dans le laboratoire.

### Le trafic des sondes

```promql
sum by (job, http_route) (rate(http_server_request_duration_seconds_count[5m]))
```

**Obtenu :** 18 séries, 9 services × 2 routes, sans aucun visiteur.

| Route | Mesuré | Sonde dans [deployment.yaml](../../helm/eshop-service/templates/deployment.yaml) |
|---|---|---|
| `/health` | 0,1 requête/s, une toutes les 10 s | `readinessProbe`, `periodSeconds: 10` |
| `/alive` | 0,05 requête/s, une toutes les 20 s | `livenessProbe`, `periodSeconds: 20` |

Les chiffres correspondent exactement aux sondes : c'est la preuve que les mesures sont justes. Entre 16 h 25 et 16 h 30, la courbe monte. Ce n'est pas une hausse du trafic : la fenêtre `[5m]` de `rate` se remplit, et il faut 5 minutes de données avant que le taux soit juste.

### Une visite de la boutique

Après une visite de `http://shop.eshop.lab`, avec connexion, panier et commande :

```promql
sum by (job, http_request_method, http_route, http_response_status_code) (increase(http_server_request_duration_seconds_count{http_route!~"/health|/alive"}[1h]))
```

| Service | Routes vues |
|---|---|
| `webapp` | `/`, `/item/{itemId}`, `/cart`, `/checkout`, `/user/orders`, `/user/login` (302), `/_blazor` |
| `catalog-api` | `items`, `items/{id}`, `items/{id}/pic`, `catalogtypes`, `catalogbrands`, `items/by`, `items/facets` |
| `identity-api` | `POST` en 302 et en 201 pour la connexion, et un `GET` en **404** |
| `ordering-api` | `GET /api/orders/`, et `POST /api/orders/` en 200 : la commande passée |
| `webhooks-api` | `GET /api/webhooks/` |
| `basket-api` | `/BasketApi.Basket/GetBasket` et les autres méthodes : c'est du **gRPC**, la route est le nom de la méthode |

`order-processor` et `payment-processor` n'apparaissent pas : ils ne reçoivent que des messages RabbitMQ, et seulement les sondes en HTTP. Leur travail ne se voit pas dans ces métriques.

## 7. Lire des mesures avec peu de trafic

Chaque ligne a été observée, et prise d'abord pour une anomalie.

| Observation | Cause | Ce qu'il faut faire |
|---|---|---|
| `increase(…[1h])` à **0** partout, alors que les séries existent | eShop envoie ses compteurs **cumulés** toutes les 60 secondes, même sans nouvelle requête. La série reste en vie avec la même valeur, elle n'augmente plus : la visite datait de plus d'une heure | Choisir une fenêtre qui contient l'activité recherchée |
| `histogram_quantile` à **`NaN`** | Aucune requête dans la fenêtre : 0 divisé par 0 | Même cause : ce n'est pas une erreur |
| Valeurs comme **1,11**, **2,22** ou **4,44** | `increase` extrapole aux bords de la fenêtre. Avec 9 minutes de données dans une fenêtre de 10, il multiplie par 10/9 : 1, 2 et 4 requêtes réelles | Lire l'ordre de grandeur, pas la décimale |
| `rate(…[1m])` : **No data** | Un envoi toutes les 60 s laisse un seul point dans une fenêtre d'une minute. `rate` en exige au moins deux | Une fenêtre d'au moins 2 minutes. Les tableaux utilisent `$__rate_interval`, que Grafana calcule pour éviter ce piège |
| Une route proposée par Grafana, sans aucune donnée | .NET ne crée une série qu'à la **première** requête d'une combinaison route, méthode et code. Un pod neuf n'a que les séries des routes déjà appelées depuis son démarrage | Appeler la route, ou élargir la période |
| 95ᵉ centile de **10 secondes** sur `webhook-client` | Une seule requête, `GET /_blazor`, code **101** : l'ouverture d'une connexion WebSocket de Blazor. ASP.NET Core enregistre sa durée à la **fermeture**, soit celle de toute la session. Elle dépasse 10 s, la dernière tranche de l'histogramme | Exclure `/_blazor.*` des mesures de latence |
| `/_blazor` à **2 571 s** de moyenne sur `webapp` | Même cause : environ 43 minutes de session, pas une requête lente | Idem |
| Une route **vide** sur `identity-api` | Les adresses de connexion OpenID Connect et les fichiers statiques sont servis avant le routage d'ASP.NET Core : ils n'ont pas de nom de route | Les regrouper sous la route vide |
| Les images (`/pic`) à 0 | Le navigateur les avait en cache | Rien |

### La latence réelle

Sondes et sessions WebSocket exclues, le 17 décembre au matin, juste après une navigation :

```promql
histogram_quantile(0.95, sum by (job, le) (rate(http_server_request_duration_seconds_bucket{http_route!~"/health|/alive|/_blazor.*"}[5m])))
```

| Service | 95ᵉ centile |
|---|---|
| `ordering-api` | 69 ms |
| `webapp` | 67 ms |
| `webhook-client` | 43 ms |
| `catalog-api` | 43 ms |
| `webhooks-api` | 21 ms |
| `identity-api` | 10 ms |
| `basket-api` | 9 ms |

Tous les services répondent en moins de 70 ms. L'alerte de 10 secondes venait uniquement de la session WebSocket.

Deux métriques d'ASP.NET Core, utiles au [guide 05](05-tableaux-grafana.md), ont aussi été vérifiées : `http_server_active_requests` (16 séries) et `kestrel_active_connections` (10 séries). La seule requête « en cours » au repos est la connexion Blazor ouverte dans le navigateur.

## 8. Les erreurs du parcours

| Erreur | Conséquence | Correction |
|---|---|---|
| Vérification lancée quatre minutes après la fusion | 4 services encore sur l'ancienne révision, `printenv` en échec sur un ancien pod, « aucune erreur d'export » sans valeur | Attendre que les 9 pods aient été recréés, ou vérifier sur un service déjà remplacé |
| `kubectl top pod+` | `unknown command "pod+"` | Faute de frappe, relancée |
| Espace laissé après `{{- end }}`, ligne 59 | Aucune : le `{{-` de la ligne suivante le supprime au rendu | Rien à faire |

## 9. Les limites

| Limite | Conséquence |
|---|---|
| Métriques HTTP seulement | `order-processor` et `payment-processor`, qui travaillent par RabbitMQ, ne montrent que leurs sondes |
| Traces et journaux toujours jetés par le Collector | Le `GET` en 404 d'`identity-api` est vu, mais rien ne dit quelle adresse a été demandée |
| Un label `instance` par nom de pod | Chaque redéploiement crée de nouvelles séries. Acceptable avec 2 jours de rétention ([guide 02](02-prometheus-et-grafana.md), section 3) |
| Envoi toutes les 60 s | Une mesure a jusqu'à une minute de retard, et les fenêtres de moins de 2 minutes sont inutilisables |
| Aucune alerte | Un service qui renvoie des 500 se voit seulement si quelqu'un regarde |

## 10. Commandes de référence

```bash
# Les variables d'un service, telles que le pod les voit
kubectl -n eshop exec deploy/<service> -- printenv OTEL_EXPORTER_OTLP_ENDPOINT OTEL_SERVICE_NAME OTEL_RESOURCE_ATTRIBUTES

# Une erreur d'envoi vers le Collector ?
kubectl -n eshop logs deploy/<service> --tail=100 | grep -iE 'otlp|export' || echo "aucune erreur d'export"
```

Dans *Explore* de Grafana :

```promql
# Les services qui envoient
count by (job) (target_info)

# Requêtes par service et par route, sans les sondes ni Blazor
sum by (job, http_route) (increase(http_server_request_duration_seconds_count{http_route!~"/health|/alive|/_blazor.*"}[10m]))

# 95e centile par service
histogram_quantile(0.95, sum by (job, le) (rate(http_server_request_duration_seconds_bucket{http_route!~"/health|/alive|/_blazor.*"}[5m])))

# Les erreurs 4xx et 5xx du dernier quart d'heure
sum by (job, http_route, http_response_status_code) (increase(http_server_request_duration_seconds_count{http_response_status_code=~"[45].."}[15m])) > 0
```

## 11. Étape suivante

Des requêtes écrites à la main suffisent pour vérifier, pas pour surveiller. Les tableaux officiels de l'équipe .NET, rangés dans le dépôt et chargés par Grafana ([05 — Les tableaux de Grafana](05-tableaux-grafana.md)).
