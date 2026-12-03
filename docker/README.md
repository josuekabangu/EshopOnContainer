# Docker

## Rôle

Ce répertoire contient deux choses :

- **les `Dockerfile` des neuf services** d'eShop, dans `src/`. Ce sont eux qui produisent les images déployées sur le cluster : GitHub Actions les construit à chaque push de code ([.github/workflows/](../.github/workflows/README.md)) ;
- **un environnement Docker Compose**, qui fait tourner toute l'application sur le poste : les neuf services et leurs trois dépendances, sans cluster.

Le code des services n'est pas ici : il est dans [application/](../application/README.md), et n'est pas modifié pour la conteneurisation. Les `Dockerfile` sont rangés à part, avec le même nom de dossier que le service.

## Ce qui a été fait

| Étape | Guide |
|---|---|
| Une première image, celle de `Catalog.API`, qui fixe la forme de toutes les autres | [02-docker/01](../docs/02-docker/01-catalog-api.md) |
| Les huit autres images, sur le même modèle | [02-docker/02](../docs/02-docker/02-autres-services.md) |
| Les trois dépendances lancées par Compose : PostgreSQL avec pgvector, Redis, RabbitMQ | [02-docker/03](../docs/02-docker/03-compose-postgres.md) à [05](../docs/02-docker/05-compose-rabbitmq.md) |
| Les neuf services ajoutés un par un, chacun vérifié avant le suivant, jusqu'à une commande payée et sa notification reçue | [02-docker/06](../docs/02-docker/06-compose-identity.md) à [14](../docs/02-docker/14-compose-webhook-client.md) |
| Un contrôle de santé pour chaque conteneur ; chaque service attend que ses dépendances soient prêtes | [02-docker/15](../docs/02-docker/15-controles-de-sante.md) |
| Redémarrage automatique, journaux et mémoire plafonnés, image de PostgreSQL à une version figée | [02-docker/16](../docs/02-docker/16-robustesse-compose.md) |

## Les rôles

### Les `Dockerfile` : `src/`

Les neuf ont la même forme, en deux étapes :

| Étape | Rôle |
|---|---|
| `build`, image `dotnet/sdk:10.0` | Copie les fichiers de configuration .NET et les sources de `application/eShop/`, restaure les dépendances, publie le service |
| `final`, image `dotnet/aspnet:10.0` | Ne garde que le résultat publié : ni SDK ni sources dans l'image livrée |
| `USER $APP_UID` | Le service tourne sous l'utilisateur non privilégié fourni par l'image de Microsoft, pas en `root` |

Le contexte de construction est la **racine du dépôt** : un `Dockerfile` lit `application/eShop/`. Le fichier [.dockerignore](../.dockerignore), à la racine, limite ce qui est envoyé à la construction.

| Dossier | Image | Service |
|---|---|---|
| [Identity.API](src/Identity.API/Dockerfile) | `identity-api` | Comptes et connexion |
| [Catalog.API](src/Catalog.API/Dockerfile) | `catalog-api` | Catalogue des articles |
| [Basket.API](src/Basket.API/Dockerfile) | `basket-api` | Paniers, en gRPC |
| [Ordering.API](src/Ordering.API/Dockerfile) | `ordering-api` | Commandes |
| [OrderProcessor](src/OrderProcessor/Dockerfile) | `order-processor` | Traitement des commandes en arrière-plan |
| [PaymentProcessor](src/PaymentProcessor/Dockerfile) | `payment-processor` | Paiement simulé |
| [Webhooks.API](src/Webhooks.API/Dockerfile) | `webhooks-api` | Abonnements aux notifications |
| [WebApp](src/WebApp/Dockerfile) | `webapp` | Le site marchand |
| [WebhookClient](src/WebhookClient/Dockerfile) | `webhook-client` | Reçoit les notifications |

### L'environnement Compose

| Fichier | Rôle |
|---|---|
| [docker-compose.yaml](docker-compose.yaml) | Les 12 conteneurs, sur un réseau commun, avec trois volumes pour les données (`pg_data`, `redis_data`, `rmq_data`). Les ports ne sont publiés que sur `127.0.0.1` : rien n'est joignable depuis le réseau |
| [.env.example](.env.example) | Le modèle des identifiants de PostgreSQL, Redis et RabbitMQ. Le vrai fichier, `.env`, n'est jamais versionné |
| [scripts/postgres/init-db.sh](scripts/postgres/init-db.sh) | Crée au premier démarrage les quatre bases : `catalogdb`, `orderingdb`, `webhooksdb`, `identitydb` |
| [scripts/linux/add-hosts-entry.sh](scripts/linux/add-hosts-entry.sh), [scripts/windows/add-hosts-entry.ps1](scripts/windows/add-hosts-entry.ps1) | Ajoutent `127.0.0.1 identity-api` au fichier `hosts` du poste, ou le retirent : le navigateur et les conteneurs doivent joindre le service de connexion par la même adresse |

Ce que le fichier Compose règle pour tous les conteneurs :

| Réglage | Rôle |
|---|---|
| `restart: unless-stopped` | Un conteneur arrêté redémarre seul, par exemple un service lancé avant sa base |
| Contrôles de santé, `depends_on: service_healthy` | Un service ne démarre que lorsque ses dépendances répondent. Les images n'ont ni `curl` ni `wget` : le contrôle passe par `bash` et `/dev/tcp` |
| Journaux et mémoire plafonnés | 3 fichiers de 10 Mo au plus par conteneur ; 512 Mo de mémoire, davantage pour Redis et RabbitMQ |
| Images de dépendances à version figée | `pgvector/pgvector:0.8.7-pg15` plutôt que `latest`, qui change de contenu d'une machine à l'autre |

## Utilisation

### Construire une image seule

Depuis la racine du dépôt, dans WSL2 :

```bash
docker build -f docker/src/Catalog.API/Dockerfile -t catalog-api .
```

Le `.` final est le contexte : la racine du dépôt, comme dans la CI.

### Lancer toute l'application avec Compose

Une seule fois, préparer le poste :

```bash
cp docker/.env.example docker/.env                  # puis y écrire ses propres identifiants
sudo bash docker/scripts/linux/add-hosts-entry.sh   # sous Windows : scripts/windows/add-hosts-entry.ps1, en administrateur
```

Puis, depuis la racine du dépôt :

```bash
docker compose -f docker/docker-compose.yaml config --quiet && echo OK
docker compose -f docker/docker-compose.yaml up -d
docker compose -f docker/docker-compose.yaml ps
```

**Attendu :** les 12 conteneurs `healthy`. Le site répond à `http://localhost:5045`, l'interface de RabbitMQ à `http://localhost:15672`.

| Pour… | Commande |
|---|---|
| Arrêter, en gardant les données | `docker compose -f docker/docker-compose.yaml down` |
| Repartir de zéro, volumes supprimés | `docker compose -f docker/docker-compose.yaml down -v` |
| Voir le journal d'un service | `docker compose -f docker/docker-compose.yaml logs -f catalog-api` |

## État actuel

- Les neuf `Dockerfile` produisent les images de la CI, publiées sur `ghcr.io` et déployées sur le cluster.
- L'environnement Compose fait tourner l'application complète sur le poste, parcours d'achat et notification compris. Il ne sert pas au déploiement : le cluster est géré par [Argo CD](../argocd/README.md).

## Pour aller plus loin

| Sujet | Où |
|---|---|
| Pourquoi le contexte de construction est la racine du dépôt | [02-docker/01](../docs/02-docker/01-catalog-api.md) |
| Pourquoi `identity-api` dans le fichier `hosts` | [02-docker/13](../docs/02-docker/13-compose-webapp.md), sections 3 et 4 |
| La connexion de `WebApp` sans HTTPS, et le fichier de remplacement abandonné | [02-docker/02](../docs/02-docker/02-autres-services.md), sections 8 et 8 bis |
| Les erreurs attendues au premier démarrage | [02-docker/15](../docs/02-docker/15-controles-de-sante.md) |
| Pourquoi PostgreSQL reste en version 15 | [02-docker/16](../docs/02-docker/16-robustesse-compose.md) |
| Le passage de Compose à Kubernetes | [kubernetes/](../kubernetes/README.md) |
