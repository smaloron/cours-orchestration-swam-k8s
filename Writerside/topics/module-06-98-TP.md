# TP : Projet fil rouge Swarm

## Introduction

### Contexte du TP

Vous avez été recruté comme développeur dans une startup qui
lance une application web de gestion de tâches collaboratives.
L'application est composée de quatre micro-services : un
frontend React, une API Node.js, une base de données PostgreSQL
et un cache Redis. L'équipe technique a choisi Docker Swarm
pour l'orchestration et vous a confié la mise en production.

Votre mission est de déployer cette application de manière
professionnelle sur votre cluster Swarm de 3 noeuds, en
appliquant toutes les bonnes pratiques vues dans les modules
3 à 6 : réseau overlay dédié, stockage persistant, secrets,
healthchecks, rolling updates, monitoring, et haute
disponibilité.

Ce TP constitue une évaluation formative : il ne s'agit pas
seulement de faire tourner l'application, mais de démontrer
que vous maîtrisez les concepts d'orchestration Swarm dans un
contexte réaliste.

### Objectifs du TP

- Déployer une application micro-services complète en production
  simulée sur Docker Swarm
- Configurer le réseau, le stockage, les secrets et le monitoring
  selon les bonnes pratiques
- Démontrer la résilience du déploiement face aux pannes
- Présenter l'architecture déployée de manière claire et
  structurée

### Durée estimée

3 à 4 heures

### Prérequis techniques

- Cluster Swarm opérationnel : 1 manager + 2 workers sur
  Multipass
- Docker installé sur les 3 noeuds
- Partage NFS configuré entre les VM (cf. Module 5)
- Accès aux images Docker : `nginx:alpine`,
  `node:18-alpine`, `postgres:15-alpine`, `redis:alpine`
- Les fichiers applicatifs du fil rouge (fournis par le
  formateur ou issus du dépôt Git partagé)

## Étape 1 : Préparation de l'environnement

### 1.1 Vérification du cluster

Avant de déployer, vérifiez que votre cluster est dans un état
sain. Tous les noeuds doivent être `Ready` et `Active`.

```bash
# Vérifier les noeuds
docker node ls

# Nettoyer les éventuels services de test
docker service ls
docker service rm $(docker service ls -q) 2>/dev/null

# Nettoyer les stacks de test
docker stack ls
docker stack rm $(docker stack ls --format "{{.Name}}") \
  2>/dev/null
```

### 1.2 Préparation du réseau

Créez un réseau overlay dédié à l'application, séparé du réseau
de monitoring. Le réseau applicatif doit être chiffré pour
protéger les communications entre services.

```bash
# Réseau applicatif chiffré
docker network create \
  --driver overlay \
  --opt encrypted \
  app-network

# Réseau de monitoring (non chiffré, moins critique)
docker network create \
  --driver overlay \
  monitoring-network
```

### 1.3 Préparation du stockage NFS

Vérifiez que le partage NFS est opérationnel et accessible
depuis tous les noeuds. Créez les répertoires nécessaires
pour PostgreSQL.

```bash
# Sur le manager (serveur NFS)
sudo mkdir -p /srv/nfs/postgres-data
sudo chown -R 999:999 /srv/nfs/postgres-data
# (999 est l'UID de l'utilisateur postgres
# dans l'image officielle)

# Sur chaque worker, vérifier le montage NFS
showmount -e <ip-manager>
```

### 1.4 Création des secrets

Créez les secrets nécessaires à l'application. Ne stockez
jamais les mots de passe en clair dans les fichiers Compose.

```bash
# Mot de passe PostgreSQL
echo "S3cur3P@ssw0rd_Pr0d" \
  | docker secret create postgres_password -

# Mot de passe utilisateur applicatif
echo "AppUs3r_P@ss" \
  | docker secret create app_db_password -

# Vérifier la création des secrets
docker secret ls
```

## Étape 2 : Rédaction du fichier Compose de production

### 2.1 Architecture cible

Rédigez un fichier `docker-compose.prod.yml` qui respecte
l'architecture suivante :

- **Frontend** : 1 réplica, exposé sur le port 80, image
  `nginx:alpine` (ou votre image front personnalisée)
- **API** : 3 réplicas, non exposée directement (accès via le
  front), image `node:18-alpine` (ou votre image API)
- **PostgreSQL** : 1 réplica, volume NFS persistant, mot de
  passe via secret, contraint aux noeuds labellisés `db=true`
- **Redis** : 1 réplica, pas de persistence nécessaire (cache)

### 2.2 Exigences de déploiement

Votre fichier Compose doit inclure :

- Section `deploy` pour chaque service avec le nombre de réplicas
- `update_config` : rolling update avec parallélisme de 1 et
  délai de 10 secondes
- `rollback_config` : rollback automatique en cas d'échec
- `restart_policy` : redémarrage automatique avec un maximum
  de 3 tentatives
- Healthchecks pour l'API et PostgreSQL
- Contraintes de placement : PostgreSQL sur le noeud labellisé
  `db=true`, API sur les workers uniquement
- Limites de ressources : CPU et mémoire pour chaque service
- Réseau overlay `app-network` pour tous les services applicatifs

### 2.3 Labels de noeuds

Avant de déployer, configurez les labels nécessaires :

```bash
# Labelliser un worker pour la base de données
docker node update --label-add db=true worker1

# Labelliser les workers pour l'application
docker node update --label-add app=true worker1
docker node update --label-add app=true worker2

# Vérifier les labels
docker node inspect --format \
  '{{.Spec.Labels}}' worker1
```

## Étape 3 : Déploiement de l'application

### 3.1 Déploiement de la stack applicative

Déployez votre stack et vérifiez que tous les services
démarrent correctement :

```bash
docker stack deploy \
  -c docker-compose.prod.yml filrouge

# Surveiller le déploiement
watch docker stack services filrouge

# Vérifier chaque service en détail
docker service ps filrouge_api
docker service ps filrouge_frontend
docker service ps filrouge_postgres
docker service ps filrouge_redis
```

### 3.2 Vérification fonctionnelle

Testez que l'application est accessible et que les services
communiquent correctement :

```bash
# Accéder au frontend
curl -s http://<ip-manager>:80 | head -5

# Tester la résolution DNS interne
# (depuis un conteneur de l'API)
docker exec -it $(docker ps -q \
  --filter name=filrouge_api) \
  nslookup postgres

docker exec -it $(docker ps -q \
  --filter name=filrouge_api) \
  nslookup redis
```

### 3.3 Test du rolling update

Simulez une mise à jour de l'API vers une nouvelle version :

```bash
# Mettre à jour l'image de l'API
docker service update \
  --image node:18-alpine \
  filrouge_api

# Observer le rolling update
watch docker service ps filrouge_api

# Si la mise à jour échoue, rollback
docker service rollback filrouge_api
```

## Étape 4 : Monitoring et observabilité

### 4.1 Déploiement de la stack de monitoring

Déployez la stack de monitoring complète (Portainer + Prometheus
+ Grafana) sur le réseau `monitoring-network`. Utilisez le
fichier Compose développé dans la partie 6.1.

```bash
docker stack deploy \
  -c monitoring-stack.yml monitoring
```

### 4.2 Configuration de Grafana

Configurez Grafana pour surveiller votre application :

1. Ajoutez Prometheus comme source de données
2. Importez un dashboard Docker (ID 193)
3. Vérifiez que les métriques de vos conteneurs applicatifs
   apparaissent dans les graphiques

### 4.3 Vérification dans Portainer

Connectez-vous à Portainer et vérifiez :

- La liste des stacks déployées
- Le détail de chaque service (réplicas, logs, tâches)
- Les réseaux overlay créés
- Les secrets configurés

## Étape 5 : Tests de résilience

### 5.1 Simulation de panne d'un worker

Arrêtez le worker qui ne porte pas la base de données et
observez le comportement :

```bash
# Identifier la répartition actuelle
docker service ps filrouge_api

# Arrêter un worker (pas celui avec PostgreSQL)
multipass stop worker2

# Observer le re-scheduling
sleep 15
docker service ps filrouge_api

# Vérifier que l'application répond toujours
curl http://<ip-manager>:80

# Redémarrer le worker
multipass start worker2
```

### 5.2 Simulation de panne d'un conteneur

Supprimez manuellement un conteneur de l'API et observez la
recréation automatique :

```bash
# Identifier un conteneur API
docker ps --filter name=filrouge_api

# Le supprimer
docker rm -f <container-id>

# Observer la recréation (quelques secondes)
docker service ps filrouge_api
```

### 5.3 Test de persistance de la base de données

Vérifiez que les données PostgreSQL survivent à un redéploiement :

```bash
# Insérer des données de test
docker exec -it $(docker ps -q \
  --filter name=filrouge_postgres) \
  psql -U postgres -c \
  "CREATE TABLE test (id SERIAL, msg TEXT);"

docker exec -it $(docker ps -q \
  --filter name=filrouge_postgres) \
  psql -U postgres -c \
  "INSERT INTO test (msg) VALUES ('persistence ok');"

# Supprimer et recréer le service PostgreSQL
docker service update --force filrouge_postgres

# Attendre le redémarrage
sleep 20

# Vérifier que les données sont toujours là
docker exec -it $(docker ps -q \
  --filter name=filrouge_postgres) \
  psql -U postgres -c "SELECT * FROM test;"
```

## Étape 6 : Documentation et soutenance

### 6.1 Schéma d'architecture

Réalisez un schéma d'architecture de votre déploiement qui
inclut : les noeuds du cluster avec leurs rôles et labels,
les services déployés avec leur répartition, les réseaux
overlay, les volumes et les secrets. Vous pouvez utiliser un
outil de diagramme ou un schéma ASCII.

### 6.2 Présentation

Préparez une présentation de 10 minutes qui couvre :

1. L'architecture choisie et les justifications
2. Une démonstration live : accès à l'application, scaling de
   l'API, simulation de panne, visualisation dans Grafana
3. Les difficultés rencontrées et les solutions apportées
4. Les limites de Swarm identifiées dans ce contexte

### 6.3 Rétrospective

Après les présentations, participez à la rétrospective
collective :

- Quels aspects de Swarm avez-vous trouvé simples et efficaces ?
- Quelles limitations avez-vous rencontrées ?
- Quels besoins nécessiteraient un orchestrateur plus avancé
  comme Kubernetes ?

## Correction du TP {collapsible="true"}

Voici un exemple de fichier `docker-compose.prod.yml` complet
répondant à toutes les exigences :

```yaml
# docker-compose.prod.yml
version: "3.8"

services:
  frontend:
    image: nginx:alpine
    ports:
      - "80:80"
    networks:
      - app-network
    deploy:
      replicas: 1
      update_config:
        parallelism: 1
        delay: 10s
      rollback_config:
        parallelism: 1
      restart_policy:
        condition: on-failure
        max_attempts: 3
      resources:
        limits:
          cpus: "0.25"
          memory: 128M
        reservations:
          cpus: "0.1"
          memory: 64M
    healthcheck:
      test: ["CMD", "wget", "-qO-",
        "http://localhost:80"]
      interval: 30s
      timeout: 5s
      retries: 3

  api:
    image: node:18-alpine
    networks:
      - app-network
    secrets:
      - app_db_password
    environment:
      - DB_HOST=postgres
      - DB_PORT=5432
      - DB_USER=app_user
      - DB_PASSWORD_FILE=/run/secrets/app_db_password
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
      rollback_config:
        parallelism: 1
      restart_policy:
        condition: on-failure
        max_attempts: 3
      placement:
        constraints:
          - node.role == worker
          - node.labels.app == true
      resources:
        limits:
          cpus: "0.5"
          memory: 256M
        reservations:
          cpus: "0.25"
          memory: 128M
    healthcheck:
      test: ["CMD", "wget", "-qO-",
        "http://localhost:3000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 15s

  postgres:
    image: postgres:15-alpine
    networks:
      - app-network
    secrets:
      - postgres_password
    environment:
      - POSTGRES_PASSWORD_FILE=/run/secrets/postgres_password
      - POSTGRES_DB=filrouge
    volumes:
      - postgres-data:/var/lib/postgresql/data
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.db == true
      restart_policy:
        condition: on-failure
        max_attempts: 3
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 256M
    healthcheck:
      test: ["CMD-SHELL",
        "pg_isready -U postgres"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s

  redis:
    image: redis:alpine
    networks:
      - app-network
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
        max_attempts: 3
      resources:
        limits:
          cpus: "0.25"
          memory: 128M
        reservations:
          cpus: "0.1"
          memory: 64M
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 30s
      timeout: 5s
      retries: 3

networks:
  app-network:
    external: true

volumes:
  postgres-data:
    driver: local
    driver_opts:
      type: nfs
      o: addr=<ip-manager>,rw,nolock
      device: ":/srv/nfs/postgres-data"

secrets:
  postgres_password:
    external: true
  app_db_password:
    external: true
```

Points clés de cette configuration :

- Le réseau `app-network` est déclaré `external` car il a été
  créé manuellement avec le chiffrement activé
- Les secrets sont déclarés `external` car ils ont été créés
  avec `docker secret create`
- PostgreSQL utilise `POSTGRES_PASSWORD_FILE` pour lire le mot
  de passe depuis le fichier secret monté par Swarm
- Les healthchecks utilisent des outils légers disponibles dans
  les images Alpine
- L'API a un `start_period` plus long car l'application Node.js
  met quelques secondes à démarrer
- PostgreSQL est contraint au noeud labellisé `db=true` pour
  garantir l'affinité avec le volume NFS
- Le `failure_action: rollback` sur l'API permet un rollback
  automatique si une mise à jour échoue

Commandes de déploiement et vérification :

```bash
# Déployer
docker stack deploy \
  -c docker-compose.prod.yml filrouge

# Vérifier le déploiement complet
docker stack services filrouge

# Sortie attendue :
# ID    NAME               MODE       REPLICAS  IMAGE
# ...   filrouge_frontend  replicated 1/1       nginx:alpine
# ...   filrouge_api       replicated 3/3       node:18-alpine
# ...   filrouge_postgres  replicated 1/1       postgres:15-alpine
# ...   filrouge_redis     replicated 1/1       redis:alpine

# Vérifier les healthchecks
docker service ps filrouge_api
docker service ps filrouge_postgres
# Les colonnes doivent montrer "Running" et non
# "Starting" de manière prolongée
```

Pour le schéma d'architecture attendu :

```
Cluster Swarm - Projet Fil Rouge
================================

┌─────────────────────────────────────────────┐
│              app-network (overlay chiffré)   │
│                                             │
│  ┌──────────┐  ┌─────────┐  ┌───────────┐  │
│  │ Manager  │  │ Worker1 │  │ Worker2   │  │
│  │          │  │ db=true │  │ app=true  │  │
│  │          │  │ app=true│  │           │  │
│  │ frontend │  │ postgres│  │ api (x2)  │  │
│  │ redis    │  │ api (x1)│  │           │  │
│  └──────────┘  └─────────┘  └───────────┘  │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│          monitoring-network (overlay)        │
│                                             │
│  Portainer + Prometheus + Grafana           │
│  cAdvisor (global sur chaque noeud)         │
└─────────────────────────────────────────────┘

Volumes : postgres-data (NFS → /srv/nfs/postgres-data)
Secrets : postgres_password, app_db_password
Ports exposés : 80 (frontend), 9443 (Portainer),
                9090 (Prometheus), 3000 (Grafana)
```
