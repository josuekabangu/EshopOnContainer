# EshopOnContainer

**Projet DevOps — Automatisation, conteneurisation et orchestration d’une application e-commerce.**

## Présentation

EshopOnContainer est un projet de mise en pratique des pratiques DevOps autour d’une application e-commerce basée sur une architecture microservices.

L’objectif est de construire progressivement une plateforme reproductible, automatisée et observable, depuis la préparation de l’infrastructure jusqu’au déploiement et à l’exploitation des services applicatifs.

Le projet privilégie une approche progressive : chaque brique technique est configurée, testée et documentée avant de passer à la suivante.

## Objectifs

* Automatiser le provisionnement et la configuration de l’infrastructure.
* Déployer un cluster Kubernetes multi-nœuds.
* Conteneuriser les services de l’application e-commerce.
* Automatiser les tests et la construction des images avec GitHub Actions.
* Déployer les applications avec Helm et mettre en place une approche GitOps avec Argo CD.
* Superviser les applications et l’infrastructure.
* Intégrer progressivement les pratiques de sécurité.
* Étudier le déploiement sur une infrastructure cloud avec Terraform.

## Architecture du projet

Le projet est organisé autour de trois domaines principaux :

| Domaine                  | Responsabilité                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------ |
| Laboratoire local        | Préparer l’environnement Kubernetes et automatiser la configuration des machines.    |
| Application e-commerce   | Héberger les services applicatifs et leurs dépendances.                              |
| Industrialisation DevOps | Mettre en place le déploiement, la CI/CD, le GitOps, l’observabilité et la sécurité. |

### Technologies

| Domaine                 | Technologie                 | État    |
| ----------------------- | --------------------------- | ------- |
| Virtualisation          | VMware Workstation          | Utilisé |
| Provisionnement local   | Vagrant                     | Utilisé |
| Poste de contrôle       | WSL2 Ubuntu                 | Utilisé |
| Configuration système   | Ansible                     | Utilisé |
| Runtime de conteneurs   | containerd                  | Utilisé |
| Orchestration           | Kubernetes (kubeadm)        | Utilisé |
| Réseau Kubernetes       | Calico                      | Utilisé |
| Adresses `LoadBalancer` | MetalLB (laboratoire)       | Utilisé |
| Point d'entrée          | Gateway API, Envoy Gateway  | Utilisé |
| Construction des images | Docker et Docker Compose    | Utilisé |
| Secrets du cluster      | Sealed Secrets (laboratoire) ; External Secrets et AWS Secrets Manager (EKS) | Utilisé au laboratoire |
| Déploiement applicatif  | Helm 4                      | Utilisé |
| CI/CD                   | GitHub Actions              | Utilisé : tests unitaires, images construites, publiées et analysées par Trivy, charts Helm validés, `main` protégée |
| GitOps                  | Argo CD                     | Utilisé |
| Observabilité           | metrics-server ; Prometheus, Grafana et Loki | En cours : `metrics-server`, Prometheus et Grafana déployés par Argo CD ; métriques d'eShop, Loki et alertes prévus |
| Sécurité                | Trivy et SonarQube          | En cours : Trivy utilisé dans la CI ; SonarQube prévu |
| Infrastructure as Code  | Terraform                   | Prévu   |
| Cloud                   | AWS : EKS, stockage EBS CSI | Prévu   |

« Utilisé » signifie que la technologie est en place, testée et documentée dans ce dépôt. « En cours » signifie qu'elle est partiellement en place. « Prévu » signifie qu'elle fait partie de la feuille de route, sans être encore intégrée.

## État d’avancement

Le premier objectif était de construire un laboratoire Kubernetes local reproductible. Il est atteint : le cluster se reconstruit à partir de machines neuves en une seule commande, le script `lab-local/scripts/rebuild.ps1`, en un peu plus de cinq minutes. Voir la [documentation du laboratoire local](lab-local/README.md).

### Laboratoire local

* [x] Création des machines virtuelles avec Vagrant et VMware.
* [x] Automatisation de la configuration avec Ansible.
* [x] Préparation des nœuds pour Kubernetes.
* [x] Initialisation du Control Plane, automatisée avec Ansible.
* [x] Configuration du réseau des pods avec Calico, automatisée avec Ansible.
* [x] Intégration du Worker au cluster, automatisée avec Ansible.
* [x] Reconstruction complète du cluster validée à partir de machines neuves.
* [x] Tests du réseau du cluster : Pod à Pod entre nœuds, Service et DNS.
* [x] Documentation du laboratoire, en dix-neuf guides.
* [x] Fournisseur de volumes `local-path-provisioner`, installé par Ansible, persistance des données vérifiée.
* [x] Contrôleur Sealed Secrets, installé par Ansible, avec une clé qui survit aux reconstructions.
* [x] MetalLB, installé par Ansible : adresses `LoadBalancer` sur le réseau privé, joignables depuis Windows.
* [x] Envoy Gateway, installé par Ansible : point d'entrée selon Gateway API, routage par nom vérifié depuis Windows.
* [x] CoreDNS configuré par Ansible : les noms de l'application résolus vers le point d'entrée depuis les pods.
* [x] Poste de contrôle préparé par Ansible : Helm, `kubeseal`, et l'accès au cluster recopié à chaque reconstruction.
* [x] Argo CD installé par Ansible, interface à une adresse fixe, application déclarée à chaque reconstruction.
* [x] Inventaire Ansible portable, sans chemin lié à un compte utilisateur.
* [x] Enchaînement de la reconstruction en une seule commande.

### Application et conteneurisation

* [x] Import des sources de l’application eShop dans le dépôt, à une version identifiée.
* [x] Image Docker du service `Catalog.API` construite et testée avec PostgreSQL et RabbitMQ.
* [x] Images Docker des huit autres services construites et testées.
* [x] PostgreSQL démarré avec Docker Compose.
* [x] Redis démarré avec Docker Compose.
* [x] RabbitMQ démarré avec Docker Compose.
* [x] Identity.API et Catalog.API démarrés avec Docker Compose.
* [x] Basket.API démarré avec Docker Compose.
* [x] Ordering.API démarré avec Docker Compose.
* [x] OrderProcessor démarré avec Docker Compose, rétablissement vérifié s'il démarre avant les tables.
* [x] PaymentProcessor démarré avec Docker Compose, échange de messages vérifié avec Ordering.API.
* [x] Webhooks.API démarré avec Docker Compose.
* [x] WebApp démarrée avec Docker Compose : connexion d'un utilisateur et commande menée jusqu'au paiement depuis le navigateur.
* [x] WebhookClient démarré avec Docker Compose : abonnement et notification vérifiés.
* [x] Démarrage de l’ensemble des services avec Docker Compose : 9 services et 3 dépendances.
* [x] Contrôles de santé sur les 12 conteneurs, démarrage ordonné par l'état `healthy` des dépendances.
* [x] Redémarrage automatique, rotation des journaux, plafonds de mémoire, image PostgreSQL officielle à version figée.

### Déploiement sur Kubernetes

* [x] Images publiées sur un registre privé (`ghcr.io`), étiquetées par l'identifiant du commit, téléchargées par le cluster.
* [x] Fournisseur de volumes pour les données persistantes : `local-path` au laboratoire, EBS CSI prévu sur AWS.
* [x] PostgreSQL déployé sur le cluster, données conservées après suppression du pod et du `StatefulSet`.
* [x] Secrets versionnés dans le dépôt, chiffrés : un cluster neuf retrouve tout depuis les fichiers, sans ressaisie.
* [x] Redis déployé sur le cluster : mot de passe exigé et invisible, données conservées après suppression du pod.
* [x] RabbitMQ déployé sur le cluster : version figée, nom de nœud stable, mot de passe exigé, données conservées après suppression du pod.
* [x] Identity.API déployé : image privée, chaîne de connexion chiffrée, base créée, santé vérifiée par le `Service`.
* [x] Catalog.API déployé : deux chaînes de connexion chiffrées, 101 articles, connexion AMQP à RabbitMQ vérifiée.
* [x] Basket.API déployé : gRPC en HTTP/2 et probes en HTTP/1.1, appel gRPC et mot de passe Redis vérifiés.
* [x] Ordering.API déployé : tables créées, appel sans jeton valide refusé (`401`).
* [x] OrderProcessor déployé : tâche de fond sans `Service`, recherche périodique observée dans PostgreSQL.
* [x] PaymentProcessor déployé : un événement a traversé le bus jusqu'à Ordering.API.
* [x] Webhooks.API déployé : abonnements en place, événement « commande payée » reçu.
* [x] Point d'entrée unique (`192.168.57.20`, noms en `.eshop.lab`) et émetteur des jetons commun au navigateur et aux pods, sans modification du code.
* [x] WebApp déployée : connexion d'`alice`, panier, commandes menées à `Paid` depuis le navigateur.
* [x] WebhookClient déployé, avec une adaptation du code pour la connexion en HTTP : notification livrée au paiement d'une commande.
* [x] Reconstruction complète du laboratoire, avec toute l'application réappliquée d'un coup depuis le dépôt : commande payée et notification livrée sans intervention, grâce à l'attente de RabbitMQ au démarrage.

### Suite du projet

* [x] Validation de l’application e-commerce complète.
* [x] Déploiement applicatif avec Helm : un chart commun pour les neuf services, un chart par dépendance, 13 releases déployées sur un cluster neuf en moins de trois minutes.
* [x] GitHub Actions : les neuf images construites et publiées à chaque push, leur étiquette écrite dans `helm/values/` ; images de la CI déployées et vérifiées dans le navigateur.
* [x] Argo CD : les 13 releases reprises à Helm sans coupure, synchronisation automatique ; un commit sur `main` arrive jusqu'au cluster sans intervention, et un cluster reconstruit se remplit seul depuis GitHub.
* [x] Tests unitaires dans GitHub Actions : un test en échec bloque la construction des images et donc le déploiement (vérifié le 26 novembre 2026).
* [x] Analyse des images par Trivy dans GitHub Actions : une faille `CRITICAL` ou `HIGH` corrigeable bloque le déploiement (blocage vérifié le 27 novembre 2026).
* [x] Validation des charts Helm dans GitHub Actions : les valeurs écrites par le robot sont rendues avant son commit, et chaque modification de `helm/` ou `argocd/` passe `helm lint`, le rendu des 13 releases et `kubeconform` (blocages vérifiés les 28 novembre et 2 décembre 2026).
* [x] Protection de `main` : toute modification passe par une pull request au contrôle vert ; seul le robot de la CI pousse directement, par une clé de déploiement (vérifié le 8 décembre 2026).
* [x] Tests, constructions et analyse Trivy sur chaque pull request, second contrôle obligatoire de `main` : un test cassé bloque la fusion (vérifié le 10 décembre 2026).
* [x] Dependabot : images de base .NET désignées par leur empreinte, mises à jour des images et des actions proposées en pull request (première PR fusionnée le 10 décembre 2026).
* [ ] Intégration de l’observabilité et des contrôles de sécurité.
* [ ] Étude du déploiement cloud avec Terraform.

## Structure du dépôt

```text
EshopOnContainer/
├── .github/
│   ├── dependabot.yml           # mises à jour des images de base et des actions
│   └── workflows/
│       ├── README.md
│       ├── charts.yml           # validation des charts Helm
│       └── images.yml           # construction et publication des images
│
├── application/
│   ├── README.md
│   └── eShop/
│
├── docker/
│   ├── README.md
│   ├── docker-compose.yaml
│   ├── .env.example
│   ├── scripts/
│   └── src/
│       ├── Catalog.API/
│       ├── ...
│       └── Webhooks.API/
│
├── docs/
│   ├── 01-lab-local/
│   │   ├── 01-architecture.md
│   │   ├── ...
│   │   ├── 14-local-path.md
│   │   ├── 15-sealed-secrets.md
│   │   ├── 16-metallb.md
│   │   ├── 17-envoy-gateway.md
│   │   ├── 18-lab-dns.md
│   │   └── 19-workstation.md
│   ├── 02-docker/
│   │   ├── 01-catalog-api.md
│   │   ├── 02-autres-services.md
│   │   ├── 03-compose-postgres.md
│   │   ├── 04-compose-redis.md
│   │   ├── 05-compose-rabbitmq.md
│   │   ├── 06-compose-identity.md
│   │   ├── 07-compose-catalog.md
│   │   ├── 08-compose-basket.md
│   │   ├── 09-compose-ordering.md
│   │   ├── 10-compose-order-processor.md
│   │   ├── 11-compose-payment-processor.md
│   │   ├── 12-compose-webhooks.md
│   │   ├── 13-compose-webapp.md
│   │   ├── 14-compose-webhook-client.md
│   │   ├── 15-controles-de-sante.md
│   │   └── 16-robustesse-compose.md
│   ├── 03-kubernetes/
│   │   ├── 01-registre-images.md
│   │   ├── 02-stockage.md
│   │   ├── 03-postgres.md
│   │   ├── 04-secrets.md
│   │   ├── 05-redis.md
│   │   ├── 06-rabbitmq.md
│   │   ├── 07-identity-api.md
│   │   ├── 08-catalog-api.md
│   │   ├── 09-basket-api.md
│   │   ├── 10-ordering-api.md
│   │   ├── 11-order-processor.md
│   │   ├── 12-payment-processor.md
│   │   ├── 13-webhooks-api.md
│   │   ├── 14-point-entree.md
│   │   ├── 15-webapp.md
│   │   ├── 16-webhook-client.md
│   │   └── 17-ordre-de-demarrage.md
│   ├── 04-helm/
│   │   ├── 01-chart-commun.md
│   │   ├── 02-reprise.md
│   │   ├── 03-dependances-plateforme.md
│   │   └── 04-deploiement.md
│   ├── 05-ci/
│   │   ├── 01-construction-images.md
│   │   ├── 02-etiquettes-helm.md
│   │   ├── 03-tests.md
│   │   ├── 04-analyse-images.md
│   │   ├── 05-validation-charts.md
│   │   ├── 06-protection-main.md
│   │   ├── 07-images-sur-pr.md
│   │   └── 08-dependabot.md
│   ├── 06-gitops/
│   │   ├── 01-installation.md
│   │   ├── 02-applicationset.md
│   │   ├── 03-synchronisation-automatique.md
│   │   ├── 04-amorcage.md
│   │   └── 05-application-racine.md
│   └── 07-observabilite/
│       ├── 01-budget-et-metrics-server.md
│       ├── 02-prometheus-et-grafana.md
│       ├── 03-collecteur-opentelemetry.md
│       ├── 04-mesures-eshop.md
│       └── 05-tableaux-grafana.md
│
├── argocd/
│   ├── README.md
│   ├── racine.yaml              # l'Application racine : applique tout ce dossier
│   ├── eshop.yaml               # les 13 releases déclarées à Argo CD
│   ├── metrics-server.yaml      # premier outil : chart officiel, valeurs dans observability/
│   ├── kube-prometheus-stack.yaml  # Prometheus, Grafana et leurs collecteurs
│   ├── opentelemetry-collector.yaml  # reçoit les mesures d'eShop en OTLP
│   └── grafana-dashboards.yaml  # les tableaux de observability/grafana/dashboards/
│
├── observability/
│   ├── README.md
│   ├── metrics-server/values.yaml
│   ├── kube-prometheus-stack/values.yaml
│   ├── opentelemetry-collector/values.yaml
│   └── grafana/dashboards/      # tableaux JSON et kustomization.yaml
│
├── helm/
│   ├── README.md
│   ├── deploy.sh                # trace de l'étape Helm : le déploiement est confié à Argo CD
│   ├── eshop-service/
│   ├── eshop-platform/
│   ├── postgres/  redis/  rabbitmq/
│   └── values/
│
├── lab-local/
│   ├── README.md
│   ├── vagrant/
│   ├── ansible/
│   ├── scripts/
│   └── tests/
│
├── kubernetes/                  # manifestes écrits à la main : trace de l'étape avant Helm
│   ├── README.md
│   ├── sealed-secrets-cert.pem
│   ├── namespace-eshop.yaml
│   ├── sealedsecret-ghcr-pull.yaml
│   ├── basket-api/
│   ├── catalog-api/
│   ├── gateway/
│   ├── identity-api/
│   ├── order-processor/
│   ├── ordering-api/
│   ├── payment-processor/
│   ├── webapp/
│   ├── webhook-client/
│   ├── webhooks-api/
│   ├── postgres/
│   ├── rabbitmq/
│   └── redis/
│
└── README.md
```

Cette structure évoluera avec l’intégration de l’application et des composants de la chaîne DevOps.

## Documentation

Pour démarrer : [guide du laboratoire local](lab-local/README.md).

Les guides techniques se lisent dans l'ordre de construction du laboratoire :

| Guide | Sujet |
| ----- | ----- |
| [01 — Architecture](docs/01-lab-local/01-architecture.md) | Machines, réseaux, état du laboratoire |
| [02 — Vagrant](docs/01-lab-local/02-vagrant.md) | Création et gestion des machines |
| [03 — WSL2](docs/01-lab-local/03-wsl.md) | Poste de contrôle |
| [04 — Ansible](docs/01-lab-local/04-ansible.md) | Installation et configuration |
| [05 — Inventaire](docs/01-lab-local/05-inventory.md) | Inventaire et accès SSH |
| [06 — Rôles](docs/01-lab-local/06-roles.md) | Rôles, playbook et validation |
| [07 — Prérequis Kubernetes](docs/01-lab-local/07-kubernetes-prerequisites.md) | Préparation des systèmes |
| [08 — containerd](docs/01-lab-local/08-containerd.md) | Runtime de conteneurs |
| [09 — Kubernetes](docs/01-lab-local/09-kubernetes.md) | Installation des composants |
| [10 — Control Plane](docs/01-lab-local/10-control-plane.md) | Initialisation du cluster |
| [11 — Calico](docs/01-lab-local/11-calico.md) | Réseau des Pods |
| [12 — Worker](docs/01-lab-local/12-worker.md) | Jonction du Worker et tests réseau |
| [13 — Dépannage](docs/01-lab-local/13-troubleshooting.md) | Problèmes rencontrés et corrections |
| [14 — Volumes](docs/01-lab-local/14-local-path.md) | Fournisseur de volumes `local-path`, test de persistance |
| [15 — Sealed Secrets](docs/01-lab-local/15-sealed-secrets.md) | Contrôleur qui déchiffre les secrets, sauvegarde et restauration de sa clé |
| [16 — MetalLB](docs/01-lab-local/16-metallb.md) | Adresses des `Service` de type `LoadBalancer` sur le réseau privé |
| [17 — Envoy Gateway](docs/01-lab-local/17-envoy-gateway.md) | Point d'entrée selon Gateway API, choix face à Ingress, routage par nom |
| [18 — CoreDNS](docs/01-lab-local/18-lab-dns.md) | Les noms de l'application résolus vers le point d'entrée depuis les pods |
| [19 — Le poste de contrôle](docs/01-lab-local/19-workstation.md) | Helm, `kubeseal` et l'accès au cluster, installés par Ansible |

Conteneurisation de l'application :

| Guide | Sujet |
| ----- | ----- |
| [Application eShop](application/README.md) | Provenance et version du code source |
| [Dossier Docker](docker/README.md) | Les `Dockerfile` des neuf services et l'environnement Compose : rôles et utilisation |
| [01 — Catalog.API](docs/02-docker/01-catalog-api.md) | Image Docker du premier service, test avec ses dépendances |
| [02 — Autres services](docs/02-docker/02-autres-services.md) | Images des huit autres services, test de démarrage, configuration attendue |
| [03 — Compose : PostgreSQL](docs/02-docker/03-compose-postgres.md) | Base de données décrite dans Docker Compose, identifiants hors du dépôt |
| [04 — Compose : Redis](docs/02-docker/04-compose-redis.md) | Stockage des paniers, mot de passe et persistance |
| [05 — Compose : RabbitMQ](docs/02-docker/05-compose-rabbitmq.md) | Messagerie entre services, nom de nœud fixe, interface d'administration locale |
| [06 — Compose : Identity.API](docs/02-docker/06-compose-identity.md) | Premier service, construction de l'image par Compose, attente de PostgreSQL |
| [07 — Compose : Catalog.API](docs/02-docker/07-compose-catalog.md) | Catalogue, connexion à RabbitMQ, attente de la réponse du service |
| [08 — Compose : Basket.API](docs/02-docker/08-compose-basket.md) | Panier, Redis, gRPC en HTTP/2, dépendance à Identity.API |
| [09 — Compose : Ordering.API](docs/02-docker/09-compose-ordering.md) | Commandes, tables partagées avec OrderProcessor, contrôle d'accès |
| [10 — Compose : OrderProcessor](docs/02-docker/10-compose-order-processor.md) | Tâche de fond, vérification sans API, démarrage avant les tables |
| [11 — Compose : PaymentProcessor](docs/02-docker/11-compose-payment-processor.md) | Paiement simulé, liaisons RabbitMQ, événement de test à travers le bus |
| [12 — Compose : Webhooks.API](docs/02-docker/12-compose-webhooks.md) | Abonnements des applications extérieures, valeur d'origine remplacée, trois événements |
| [13 — Compose : WebApp](docs/02-docker/13-compose-webapp.md) | Boutique, adresse unique d'Identity.API, fichier `hosts`, parcours de commande de bout en bout |
| [14 — Compose : WebhookClient](docs/02-docker/14-compose-webhook-client.md) | Site de démonstration des webhooks, adresse vue du réseau Docker, notification reçue |
| [15 — Les contrôles de santé](docs/02-docker/15-controles-de-sante.md) | Routes `/health` et `/alive` activables, contrôle sans `curl`, démarrage par vagues |
| [16 — Robustesse du fichier Compose](docs/02-docker/16-robustesse-compose.md) | Redémarrage, journaux, plafonds de mémoire, image PostgreSQL, revue extérieure |

Déploiement sur Kubernetes :

| Guide | Sujet |
| ----- | ----- |
| [Manifestes Kubernetes](kubernetes/README.md) | Manifestes écrits à la main, conservés comme trace de l'étape avant Helm |
| [01 — Le registre d'images](docs/03-kubernetes/01-registre-images.md) | Images privées sur `ghcr.io`, étiquette du commit, jetons, secret d'accès du cluster |
| [02 — Le stockage](docs/03-kubernetes/02-stockage.md) | Options de stockage, usage en entreprise, choix du laboratoire et d'AWS |
| [03 — PostgreSQL](docs/03-kubernetes/03-postgres.md) | `StatefulSet`, probes, conservation des données vérifiée |
| [04 — Les secrets](docs/03-kubernetes/04-secrets.md) | Secrets chiffrés dans le dépôt avec `kubeseal`, options d'entreprise, cluster neuf sans ressaisie, changement de mot de passe |
| [05 — Redis](docs/03-kubernetes/05-redis.md) | Version figée, mot de passe exigé et absent des arguments du processus, persistance vérifiée |
| [06 — RabbitMQ](docs/03-kubernetes/06-rabbitmq.md) | Version figée, nom de nœud stable fourni par le `StatefulSet`, mot de passe exigé, persistance vérifiée |
| [07 — Identity.API](docs/03-kubernetes/07-identity-api.md) | Premier service : `Deployment`, image privée, chaîne de connexion chiffrée, clé de signature publique héritée d'eShop |
| [08 — Catalog.API](docs/03-kubernetes/08-catalog-api.md) | Deux chaînes de connexion chiffrées sans saisie, extension `vector`, première connexion AMQP |
| [09 — Basket.API](docs/03-kubernetes/09-basket-api.md) | gRPC en HTTP/2 et probes en HTTP/1.1, appel gRPC par le `Service`, mot de passe Redis de la chaîne vérifié |
| [10 — Ordering.API](docs/03-kubernetes/10-ordering-api.md) | Tables du schéma `ordering`, premier contrôle d'accès vérifié : `401` sans jeton valide |
| [11 — OrderProcessor](docs/03-kubernetes/11-order-processor.md) | Tâche de fond : probes HTTP sans `Service`, une seule copie, travail observé dans `pg_stat_activity` malgré la probe qui le masque |
| [12 — PaymentProcessor](docs/03-kubernetes/12-payment-processor.md) | Seconde tâche de fond, liaison à son événement, chaîne de messages vérifiée jusqu'à Ordering.API |
| [13 — Webhooks.API](docs/03-kubernetes/13-webhooks-api.md) | Abonnements aux événements, événement de test construit pour ne pas toucher au stock |
| [14 — Le point d'entrée](docs/03-kubernetes/14-point-entree.md) | `Gateway` d'eShop à adresse fixe, noms communs au navigateur et aux pods, émetteur partagé sans modifier le code |
| [15 — WebApp](docs/03-kubernetes/15-webapp.md) | La boutique de bout en bout depuis le navigateur : connexion, panier, commandes payées |
| [16 — WebhookClient](docs/03-kubernetes/16-webhook-client.md) | Adaptation des cookies `a6647c9`, image à part, notification livrée dans le cluster |
| [17 — L'ordre de démarrage](docs/03-kubernetes/17-ordre-de-demarrage.md) | Services abonnés à rien après une reconstruction, faute de `depends_on` ; attente de RabbitMQ par `initContainer` |

Déploiement par Helm :

| Guide | Sujet |
| ----- | ----- |
| [Charts Helm](helm/README.md) | Les 5 charts et les 13 fichiers de valeurs : rôles et utilisation |
| [01 — Le chart commun](docs/04-helm/01-chart-commun.md) | Un chart pour les neuf services, un fichier de valeurs par service ; noms et sélecteurs conservés |
| [02 — La reprise](docs/04-helm/02-reprise.md) | Objets créés par `kubectl apply` repris sans coupure ; Helm 4 et l'application côté serveur |
| [03 — Dépendances et plateforme](docs/04-helm/03-dependances-plateforme.md) | Charts de PostgreSQL, Redis, RabbitMQ et du point d'entrée ; champs non modifiables d'un `StatefulSet` |
| [04 — Le déploiement](docs/04-helm/04-deploiement.md) | `helm/deploy.sh` : 13 releases sur un cluster neuf, en moins de trois minutes ; conservé comme trace depuis Argo CD |

Intégration continue :

| Guide | Sujet |
| ----- | ----- |
| [Workflows GitHub Actions](.github/workflows/README.md) | `images.yml` et `charts.yml` : jobs, règles communes, utilisation |
| [01 — La construction des images](docs/05-ci/01-construction-images.md) | Un workflow, neuf images publiées sur `ghcr.io` sans jeton personnel ; le droit de publier sur des paquets créés à la main |
| [02 — Les étiquettes dans `helm/values/`](docs/05-ci/02-etiquettes-helm.md) | Commit du robot après publication, sans boucle ; images de la CI déployées et vérifiées |
| [03 — Les tests unitaires](docs/05-ci/03-tests.md) | Tests avant toute construction, blocage prouvé par un test cassé ; leçon de l'étiquette `3045452` lue comme un nombre |
| [04 — L'analyse des images](docs/05-ci/04-analyse-images.md) | Trivy sur les 9 images : rapport complet, blocage sur les failles graves corrigeables, preuve par une règle durcie |
| [05 — La validation des charts](docs/05-ci/05-validation-charts.md) | Rendu Helm des valeurs du robot avant son commit ; workflow `charts.yml` (lint, rendu des 13 releases, `kubeconform` avec les CRD) ; deux blocages prouvés |
| [06 — La protection de `main`](docs/05-ci/06-protection-main.md) | Pull request et contrôle vert obligatoires ; le robot pousse par une clé de déploiement rangée dans un environnement ; trois preuves |
| [07 — Les tests et les images sur les pull requests](docs/05-ci/07-images-sur-pr.md) | Tests, constructions et Trivy avant la fusion, sans rien publier ; contrôle `verdict` obligatoire ; une faille acceptée par une exception datée, une autre corrigée |
| [08 — Dependabot](docs/05-ci/08-dependabot.md) | Images de base désignées par leur empreinte ; Dependabot propose leurs mises à jour et celles des actions, en pull request contrôlée ; première PR fusionnée |

GitOps :

| Guide | Sujet |
| ----- | ----- |
| [Argo CD](argocd/README.md) | L'Application racine, l'`ApplicationSet` des 13 releases, la chaîne de déploiement, la connexion à l'interface |
| [01 — L'installation d'Argo CD](docs/06-gitops/01-installation.md) | Rôle Ansible, interface en HTTPS à une adresse fixe de MetalLB, mot de passe jamais affiché |
| [02 — L'`ApplicationSet`](docs/06-gitops/02-applicationset.md) | Les 13 releases déclarées par un seul objet ; reprise des objets de Helm ; deux écarts permanents dus aux valeurs par défaut de Kubernetes |
| [03 — La synchronisation automatique](docs/06-gitops/03-synchronisation-automatique.md) | `selfHeal` et `prune`, Helm retiré de la boucle, boucle complète du commit au cluster |
| [04 — L'amorçage](docs/06-gitops/04-amorcage.md) | Un cluster reconstruit qui se remplit seul ; course entre sonde et serveur sur le cookie de RabbitMQ |
| [05 — L'Application racine](docs/06-gitops/05-application-racine.md) | Le dossier `argocd/` géré par Argo CD lui-même ; l'`ApplicationSet` adopté sans coupure ; ajouter un outil = ajouter un fichier |

Observabilité :

| Guide | Sujet |
| ----- | ----- |
| [Observabilité](observability/README.md) | Les valeurs des outils, leurs règles, la consommation du cluster |
| [01 — Pourquoi, budget et `metrics-server`](docs/07-observabilite/01-budget-et-metrics-server.md) | Métriques, journaux, traces, alertes ; mémoire et CPU du laboratoire mesurés ; premier outil ajouté par un fichier dans `argocd/` ; consommation d'eShop au repos |
| [02 — Prometheus et Grafana](docs/07-observabilite/02-prometheus-et-grafana.md) | `kube-prometheus-stack` réglé pour le budget ; mot de passe en `SealedSecret` ; limites mémoire corrigées d'après mesure ; disque de l'hôte presque plein détecté le premier jour |
| [03 — Le collecteur OpenTelemetry](docs/07-observabilite/03-collecteur-opentelemetry.md) | Pourquoi un Collector ; récepteur OTLP de Prometheus ; traces et journaux reçus puis jetés |
| [04 — Les mesures d'eShop](docs/07-observabilite/04-mesures-eshop.md) | Quatre variables dans le chart commun, sans modifier le code ; preuve de bout en bout ; lire PromQL avec peu de trafic |
| [05 — Les tableaux de Grafana](docs/07-observabilite/05-tableaux-grafana.md) | Tableaux ASP.NET Core de l'équipe .NET, en JSON dans le dépôt, chargés par le *sidecar* ; première lecture |

## Feuille de route

1. **Fondations :** construire un laboratoire Kubernetes local reproductible. Étape réalisée.
2. **Application :** intégrer et valider l’application e-commerce.
3. **Déploiement :** conteneuriser les services et préparer les charts Helm.
4. **Automatisation :** construire la chaîne CI/CD avec GitHub Actions.
5. **GitOps :** automatiser la synchronisation des déploiements avec Argo CD. Étape réalisée le 24 novembre 2026.
6. **Exploitation :** ajouter l’observabilité, les contrôles de sécurité et les procédures de maintenance.
7. **Cloud :** étudier l’industrialisation de l’infrastructure avec Terraform, sur AWS. Le cluster y sera un cluster **EKS**, géré par AWS, avec le stockage EBS CSI : c’est l’usage courant en entreprise. Décision du 16 octobre 2026. Conséquence : Ansible ne sert qu’à construire le laboratoire local, et reste donc dans `lab-local/ansible/`.

## Philosophie du projet

Le projet suit quelques principes fondamentaux :

* Automatiser les opérations répétitives.
* Séparer les responsabilités entre les composants.
* Favoriser la reproductibilité et l’idempotence.
* Documenter les choix techniques et les procédures.
* Valider chaque étape avant d’ajouter de la complexité.
* Ne déclarer un composant opérationnel qu’après l’avoir testé.

## Objectif final

Disposer d’un projet DevOps documenté et démontrable, illustrant le cycle de vie d’une application e-commerce : infrastructure, automatisation, conteneurisation, orchestration, déploiement continu, observabilité et sécurité.
