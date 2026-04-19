# TP : Déploiement d'une application micro-services sur Docker Swarm

## Introduction

### Contexte du TP

Vous venez d'être recruté comme développeur dans une startup qui développe une plateforme de gestion de tâches collaboratives. L'équipe a travaillé sur une première version composée de plusieurs micro-services, et votre mission est de la déployer sur le cluster Swarm de pré-production.

L'application se compose d'un frontend web (Nginx servant une page statique), d'une API backend (simulée par un serveur HTTP echo), d'une base de données PostgreSQL pour la persistance et d'un cache Redis pour améliorer les performances. Votre responsable vous demande de rédiger le fichier Compose, de déployer la stack, de simuler un cycle de mise à jour complet (rolling update puis rollback), et de documenter la procédure pour l'équipe.

Ce TP mobilise l'ensemble des compétences acquises dans ce module : création de services, scaling, rolling updates, modes de déploiement, contraintes de placement et stacks Compose.

### Objectifs du TP

- Concevoir un fichier `docker-compose.yml` complet pour une application multi-services avec les directives `deploy`
- Déployer et vérifier une stack Swarm fonctionnelle
- Effectuer un cycle complet de mise à jour et de rollback
- Simuler un pic de charge avec du scaling dynamique
- Mettre en place un agent de monitoring en mode global

### Durée estimée

2 heures

### Prérequis techniques

- Cluster Swarm opérationnel avec 3 nœuds (1 manager + 2 workers) sur Multipass
- Docker installé sur tous les nœuds
- Accès SSH au nœud manager
- Connaissances des parties 4.1 à 4.4 du module

## Étape 1 : Préparation de l'infrastructure

### 1.1 Vérification du cluster

Connectez-vous au nœud manager et vérifiez l'état du cluster :

```bash
multipass shell manager1
docker node ls
```

Tous les nœuds doivent être en état `Ready` et `Active`. Si un nœud est en état `Down`, relancez-le avec `multipass start`.

### 1.2 Configuration des labels

Préparez les nœuds avec les labels suivants pour organiser le placement des services :

- `worker-1` : `tier=app` (services applicatifs)
- `worker-2` : `tier=data` (services de données)

Vérifiez les labels avec `docker node inspect --pretty`.

### 1.3 Création de la page d'accueil personnalisée

Créez un fichier HTML simple qui servira de page d'accueil pour le frontend. Stockez-le sur le manager dans `/home/ubuntu/frontend/index.html` :

```html
<!DOCTYPE html>
<html>
<head>
    <title>TaskManager - Accueil</title>
</head>
<body>
    <h1>TaskManager v1.0</h1>
    <p>Plateforme de gestion de taches</p>
</body>
</html>
```

## Étape 2 : Rédaction du fichier Compose

### 2.1 Architecture cible

Rédigez un fichier `docker-compose.yml` qui décrit l'architecture suivante :

**Service `frontend`** :
- Image : `nginx:1.25-alpine`
- Port publié : 80
- Réplicas : 2
- Réseau : `public-net`
- Contrainte : nœuds avec `tier=app`
- Ressources : limite 0.25 CPU, 128M RAM
- Rolling update : 1 à la fois, délai 10s

**Service `api`** :
- Image : `hashicorp/http-echo`
- Commande : `-text=TaskManager API v1.0 -listen=:5678`
- Port publié : 8080 (vers port interne 5678)
- Réplicas : 3
- Réseaux : `public-net` et `private-net`
- Contrainte : `node.role == worker`
- Ressources : réservation 0.1 CPU et 64M RAM, limite 0.5 CPU et 256M RAM
- Rolling update : 1 à la fois, délai 15s, rollback automatique en cas d'échec

**Service `database`** :
- Image : `postgres:16-alpine`
- Variables d'environnement : `POSTGRES_DB=taskmanager`, `POSTGRES_USER=taskapp`, `POSTGRES_PASSWORD=tp-secret-2024`
- Volume nommé : `pg-data` monté sur `/var/lib/postgresql/data`
- Réplicas : 1
- Réseau : `private-net`
- Contrainte : nœuds avec `tier=data`
- Ressources : réservation 0.5 CPU et 256M RAM

**Service `redis`** :
- Image : `redis:7-alpine`
- Réplicas : 1
- Réseau : `private-net`
- Ressources : limite 64M RAM

**Service `monitoring`** :
- Image : `prom/node-exporter`
- Port publié : 9100
- Mode : global
- Réseaux : aucun réseau applicatif (réseau par défaut)

Déclarez les réseaux `public-net` et `private-net` en overlay et le volume `pg-data`.

### 2.2 Validation du fichier

Avant de déployer, vérifiez la syntaxe de votre fichier :

```bash
docker compose -f docker-compose.yml config
```

Cette commande affiche la configuration résolue. Si une erreur de syntaxe existe, elle sera signalée.

## Étape 3 : Déploiement et vérification

### 3.1 Déploiement de la stack

Déployez votre stack avec le nom `taskmanager` :

```bash
docker stack deploy -c docker-compose.yml taskmanager
```

### 3.2 Vérification complète

Effectuez les vérifications suivantes et notez les résultats :

1. Listez les stacks déployées
2. Listez les services de la stack avec leur nombre de réplicas
3. Affichez toutes les tâches et vérifiez le placement de chaque service
4. Vérifiez que le monitoring tourne sur chaque nœud
5. Testez l'accès au frontend (port 80) et à l'API (port 8080) depuis n'importe quel nœud
6. Vérifiez la création des réseaux overlay et du volume

## Étape 4 : Cycle de mise à jour

### 4.1 Simulation d'un pic de charge

L'équipe marketing lance une campagne. Scalez le service `api` à 6 réplicas en modifiant le fichier Compose et en redéployant la stack. Observez la création des nouvelles tâches et leur répartition sur les nœuds.

### 4.2 Mise à jour de l'API

L'équipe développement a livré la version 2.0 de l'API. Modifiez le fichier Compose pour changer le texte renvoyé par le service `api` en "TaskManager API v2.0". Redéployez la stack et observez le rolling update en temps réel avec :

```bash
watch docker stack ps taskmanager
```

Vérifiez que l'API renvoie bien le nouveau texte.

### 4.3 Rollback d'urgence

Un bug critique est découvert dans la v2.0. Effectuez un rollback du service `api` :

```bash
docker service rollback taskmanager_api
```

Vérifiez que l'API renvoie à nouveau le texte de la v1.0.

### 4.4 Retour à la normale

La campagne marketing est terminée et le bug est corrigé dans la v2.1. Effectuez les deux opérations suivantes en modifiant le fichier Compose :

1. Réduisez l'API à 3 réplicas
2. Remettez à jour le texte vers "TaskManager API v2.1"

Redéployez et vérifiez.

## Étape 5 : Documentation

### 5.1 Rapport de déploiement

Rédigez un court document (10-15 lignes) résumant :

- L'architecture déployée (services, réplicas, placement)
- Les commandes clés utilisées
- Les points d'attention identifiés durant le TP
- Les améliorations possibles pour un passage en production réelle

## Correction du TP {collapsible="true"}

### Étape 1 : Préparation

```bash
# 1.1 Vérification
docker node ls
# ID      HOSTNAME   STATUS   AVAILABILITY   MANAGER STATUS
# ...     manager1   Ready    Active         Leader
# ...     worker-1   Ready    Active
# ...     worker-2   Ready    Active

# 1.2 Labels
docker node update --label-add tier=app worker-1
docker node update --label-add tier=data worker-2

# Vérification
docker node inspect --pretty worker-1 | grep -A5 Labels
docker node inspect --pretty worker-2 | grep -A5 Labels

# 1.3 Page HTML
mkdir -p /home/ubuntu/frontend
cat > /home/ubuntu/frontend/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>TaskManager - Accueil</title>
</head>
<body>
    <h1>TaskManager v1.0</h1>
    <p>Plateforme de gestion de taches</p>
</body>
</html>
EOF
```

### Étape 2 : Fichier Compose

```yaml
# docker-compose.yml
version: "3.8"

services:
  frontend:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
    networks:
      - public-net
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
      resources:
        limits:
          cpus: "0.25"
          memory: 128M
      placement:
        constraints:
          - node.labels.tier == app

  api:
    image: hashicorp/http-echo
    command:
      - "-text=TaskManager API v1.0"
      - "-listen=:5678"
    ports:
      - "8080:5678"
    networks:
      - public-net
      - private-net
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 15s
        failure_action: rollback
      resources:
        reservations:
          cpus: "0.10"
          memory: 64M
        limits:
          cpus: "0.50"
          memory: 256M
      placement:
        constraints:
          - node.role == worker

  database:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: taskmanager
      POSTGRES_USER: taskapp
      POSTGRES_PASSWORD: tp-secret-2024
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - private-net
    deploy:
      replicas: 1
      resources:
        reservations:
          cpus: "0.50"
          memory: 256M
      placement:
        constraints:
          - node.labels.tier == data

  redis:
    image: redis:7-alpine
    networks:
      - private-net
    deploy:
      replicas: 1
      resources:
        limits:
          memory: 64M

  monitoring:
    image: prom/node-exporter
    ports:
      - "9100:9100"
    deploy:
      mode: global

networks:
  public-net:
    driver: overlay
  private-net:
    driver: overlay

volumes:
  pg-data:
```

### Étape 3 : Déploiement et vérification

```bash
# 3.1 Déploiement
docker stack deploy -c docker-compose.yml taskmanager

# 3.2 Vérifications
# 1. Stacks
docker stack ls
# NAME          SERVICES   ORCHESTRATOR
# taskmanager   5          Swarm

# 2. Services
docker stack services taskmanager
# NAME                     MODE        REPLICAS  IMAGE
# taskmanager_frontend     replicated  2/2       nginx:1.25-alpine
# taskmanager_api          replicated  3/3       hashicorp/http-echo
# taskmanager_database     replicated  1/1       postgres:16-alpine
# taskmanager_redis        replicated  1/1       redis:7-alpine
# taskmanager_monitoring   global      3/3       prom/node-exporter

# 3. Placement
docker stack ps taskmanager
# frontend     -> worker-1 (tier=app)
# api          -> worker-1 et worker-2
# database     -> worker-2 (tier=data)
# redis        -> n'importe quel nœud
# monitoring   -> tous les nœuds

# 4. Monitoring global
docker service ps taskmanager_monitoring
# 3 tâches, une par nœud

# 5. Tests d'accès
curl http://localhost:80      # Page Nginx
curl http://localhost:8080    # TaskManager API v1.0
curl http://localhost:9100    # Métriques node-exporter

# 6. Réseaux et volumes
docker network ls | grep taskmanager
# taskmanager_public-net    overlay
# taskmanager_private-net   overlay

docker volume ls | grep taskmanager
# taskmanager_pg-data
```

### Étape 4 : Cycle de mise à jour

```bash
# 4.1 Scale up de l'API
# Modifier docker-compose.yml : replicas: 6 pour api
docker stack deploy -c docker-compose.yml taskmanager
docker stack services taskmanager
# taskmanager_api  replicated  6/6

# 4.2 Mise à jour API v2.0
# Modifier docker-compose.yml :
#   command: ["-text=TaskManager API v2.0", "-listen=:5678"]
docker stack deploy -c docker-compose.yml taskmanager
watch docker stack ps taskmanager
# Observer le remplacement progressif des tâches

curl http://localhost:8080
# TaskManager API v2.0

# 4.3 Rollback
docker service rollback taskmanager_api
docker service ps taskmanager_api
curl http://localhost:8080
# TaskManager API v1.0

# 4.4 Retour à la normale
# Modifier docker-compose.yml :
#   replicas: 3 pour api
#   command: ["-text=TaskManager API v2.1", "-listen=:5678"]
docker stack deploy -c docker-compose.yml taskmanager
docker stack services taskmanager
# taskmanager_api  replicated  3/3

curl http://localhost:8080
# TaskManager API v2.1
```

### Étape 5 : Exemple de rapport

La stack `taskmanager` a été déployée avec succès sur un cluster Swarm de 3 nœuds. L'architecture comprend 5 services : un frontend Nginx (2 réplicas sur le nœud applicatif), une API HTTP Echo (3 réplicas sur les workers), une base PostgreSQL (1 réplica sur le nœud de données), un cache Redis (1 réplica) et un agent de monitoring Node Exporter en mode global (1 par nœud).

Les commandes clés sont `docker stack deploy` pour le déploiement et les mises à jour, `docker service rollback` pour les retours arrière, et `docker stack services`/`docker stack ps` pour la supervision.

Points d'attention identifiés : le mot de passe PostgreSQL est en clair dans le fichier Compose (à remplacer par des secrets Docker en production), le frontend avec contrainte sur un seul nœud n'est pas hautement disponible, et le volume PostgreSQL est local au nœud (à remplacer par du stockage distribué).

Améliorations pour la production : utiliser les secrets Docker pour les credentials, mettre en place un stockage NFS ou distribué, ajouter des healthchecks à tous les services, configurer un registre privé pour les images applicatives, et séparer le fichier Compose en fichiers de surcharge pour dev/staging/production.
