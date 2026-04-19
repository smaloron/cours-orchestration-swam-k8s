# TP : déploiement sécurisé d'une application micro-services sur Swarm

## Introduction

### Contexte du TP

Vous êtes développeur dans une startup qui lance une application de gestion de tâches collaboratives. L'application est composée de quatre micro-services : un frontend Nginx servant l'interface utilisateur, une API backend, une base de données PostgreSQL et un cache Redis. Votre responsable technique vous demande de déployer cette application sur le cluster Swarm existant (1 manager + 2 workers) en respectant les bonnes pratiques de production : réseau segmenté, données persistantes, secrets protégés et configuration externalisée.

Jusqu'ici, l'équipe déployait l'application avec des mots de passe en clair dans les fichiers Compose et des volumes locaux. Après une revue de sécurité, il est temps de passer à une architecture robuste. Ce TP reprend l'ensemble des compétences acquises dans ce module : réseaux overlay, routage mesh, volumes NFS, secrets et configs.

### Objectifs du TP

- Concevoir et implémenter une architecture réseau overlay segmentée pour une application micro-services
- Configurer un stockage NFS partagé pour les services stateful
- Protéger toutes les données sensibles avec des secrets Docker
- Externaliser la configuration applicative avec les configs Docker
- Déployer et valider la stack complète avec un fichier Compose

### Durée estimée

2 heures

### Prérequis techniques

- Cluster Swarm opérationnel : 1 manager (`manager1`) + 2 workers (`worker-1`, `worker-2`) sur Multipass
- Docker installé et fonctionnel sur les 3 nœuds
- Accès SSH à toutes les VM
- Connaissance des commandes Swarm de base (modules 3 et 4)

## Étape 1 : conception de l'architecture réseau

### 1.1 Analyse des flux de communication

Avant de créer les réseaux, identifiez les flux de communication nécessaires entre les services :

- Le **frontend** (Nginx) doit pouvoir joindre l'**API**
- L'**API** doit pouvoir joindre **PostgreSQL** et **Redis**
- Le **frontend** ne doit **pas** pouvoir joindre directement PostgreSQL ou Redis
- Le **frontend** doit être accessible depuis l'extérieur sur le port 80
- L'**API** doit être accessible depuis l'extérieur sur le port 8080 (pour le développement)

Dessinez sur papier (ou dans un fichier texte) le schéma des réseaux overlay nécessaires, en indiquant quels services sont connectés à quels réseaux.

### 1.2 Création des réseaux overlay

Créez les réseaux overlay suivants sur le manager :

- `task-frontend` : réseau pour la communication frontend ↔ API
- `task-backend` : réseau chiffré pour la communication API ↔ PostgreSQL ↔ Redis

Vérifiez la création avec `docker network ls`.

### 1.3 Labellisation des nœuds

Préparez les nœuds pour les contraintes de placement :

- Labellisez `worker-1` avec `role=app` (pour les services applicatifs)
- Labellisez `worker-2` avec `role=data` (pour les services de données)

## Étape 2 : mise en place du stockage NFS

### 2.1 Configuration du serveur NFS

Sur `manager1`, installez et configurez le serveur NFS avec deux partages :

- `/srv/nfs/taskapp-db` : pour les données PostgreSQL
- `/srv/nfs/taskapp-redis` : pour les données Redis

Assurez-vous que les exports sont configurés pour autoriser l'accès depuis tous les nœuds du cluster.

### 2.2 Configuration des clients NFS

Sur `worker-1` et `worker-2`, installez le client NFS (`nfs-common`).

### 2.3 Test de connectivité NFS

Depuis chaque worker, vérifiez que le partage NFS est accessible :

```bash
# Tester le montage (remplacer IP)
sudo mount -t nfs <IP-MANAGER>:/srv/nfs/taskapp-db \
  /mnt
ls /mnt
sudo umount /mnt
```

## Étape 3 : création des secrets et configs

### 3.1 Secrets

Créez les secrets suivants (inventez des valeurs réalistes et sécurisées) :

- `taskapp_pg_user` : nom d'utilisateur PostgreSQL
- `taskapp_pg_password` : mot de passe PostgreSQL
- `taskapp_redis_password` : mot de passe Redis
- `taskapp_jwt_secret` : clé secrète pour les tokens JWT de l'API

Utilisez exclusivement la méthode `stdin` (pas de fichiers temporaires).

### 3.2 Configs

Créez les configs suivantes :

**Config Nginx** (`taskapp_nginx_conf`) : un fichier de configuration Nginx qui :

- Sert le contenu statique sur `/`
- Proxy les requêtes `/api/` vers le service `api` sur le port 8080
- Expose un endpoint `/health` renvoyant un code 200

**Config API** (`taskapp_api_conf`) : un fichier JSON contenant :

- L'hôte et le port de PostgreSQL
- L'hôte et le port de Redis
- Le nom de la base de données
- Le port d'écoute de l'API

> **Rappel** : les configs contiennent les paramètres non sensibles. Les credentials (user, password, JWT) sont dans les secrets.

## Étape 4 : rédaction du fichier Compose et déploiement

### 4.1 Rédaction du fichier Compose

Rédigez un fichier `docker-compose-taskapp.yml` qui déploie les quatre services avec les contraintes suivantes :

**Service `web`** (frontend) :

- Image : `nginx:alpine`
- Réseaux : `task-frontend`
- Port : 80 (mode ingress)
- Config : `taskapp_nginx_conf` montée sur `/etc/nginx/conf.d/default.conf`
- Réplicas : 2

**Service `api`** (backend) :

- Image : `httpd:alpine` (simulation de l'API)
- Réseaux : `task-frontend` et `task-backend`
- Port : 8080 (mode ingress)
- Secrets : `taskapp_pg_user`, `taskapp_pg_password`, `taskapp_redis_password`, `taskapp_jwt_secret`
- Config : `taskapp_api_conf` montée sur `/app/config.json`
- Réplicas : 3
- Contrainte : `node.labels.role == app`
- Rolling update : parallélisme 1, délai 15s

**Service `postgres`** :

- Image : `postgres:16-alpine`
- Réseau : `task-backend`
- Secrets : `taskapp_pg_user`, `taskapp_pg_password` (utiliser la convention `_FILE`)
- Volume NFS : données persistantes
- Réplica : 1
- Contrainte : `node.labels.role == data`

**Service `redis`** :

- Image : `redis:7-alpine`
- Réseau : `task-backend`
- Secret : `taskapp_redis_password`
- Volume NFS : données persistantes avec `--appendonly yes`
- Réplica : 1
- Contrainte : `node.labels.role == data`

Déclarez les réseaux comme `external: true` et les secrets comme `external: true`.

### 4.2 Déploiement

Déployez la stack avec le nom `taskapp` et vérifiez que tous les services démarrent correctement.

### 4.3 Validations

Effectuez les vérifications suivantes et notez les résultats :

1. `docker stack services taskapp` : tous les services ont le bon nombre de réplicas
2. Accès au frontend via `curl http://<IP-noeud>:80` depuis n'importe quel nœud
3. Accès à l'API via `curl http://<IP-noeud>:8080` depuis n'importe quel nœud
4. Résolution DNS : depuis un conteneur `web`, vérifier que `nslookup api` fonctionne
5. Isolation : depuis un conteneur `web`, vérifier que `nslookup postgres` échoue
6. Secrets : depuis un conteneur `api`, vérifier que `/run/secrets/taskapp_pg_password` est accessible
7. Persistance : insérer des données dans PostgreSQL, forcer le redéploiement avec `docker service update --force`, vérifier que les données sont toujours là

## Correction du TP {collapsible="true"}

### Étape 1 : architecture réseau

Schéma de l'architecture :

```text
                   Port 80        Port 8080
                     │               │
┌────────────────────┼───────────────┼──────────┐
│            task-frontend (overlay)            │
│  ┌──────────┐              ┌──────────┐       │
│  │   web    │◄────DNS─────▶│   api    │       │
│  │ (nginx)  │              │ (httpd)  │       │
│  │ 2 repli. │              │ 3 repli. │       │
│  └──────────┘              └─────┬────┘       │
└──────────────────────────────────┼────────────┘
                                   │
┌──────────────────────────────────┼────────────┐
│       task-backend (overlay, chiffré)         │
│                            ┌─────┴────┐       │
│                            │   api    │       │
│                            └──┬────┬──┘       │
│                     DNS       │    │  DNS     │
│                  ┌────────────┘    └───────┐  │
│            ┌─────┴──────┐          ┌───────┴┐ │
│            │  postgres  │          │ redis  │ │
│            │  (NFS vol) │          │(NFS v.)│ │
│            └────────────┘          └────────┘ │
└───────────────────────────────────────────────┘
```

Commandes :

```bash
# Réseaux overlay
docker network create --driver overlay \
  task-frontend
docker network create --driver overlay \
  --opt encrypted task-backend

# Labels
docker node update --label-add role=app worker-1
docker node update --label-add role=data worker-2

# Vérification
docker network ls | grep task
docker node inspect worker-1 \
  --format '{{.Spec.Labels}}'
docker node inspect worker-2 \
  --format '{{.Spec.Labels}}'
```

### Étape 2 : stockage NFS

Sur `manager1` :

```bash
sudo apt-get update
sudo apt-get install -y nfs-kernel-server

sudo mkdir -p /srv/nfs/taskapp-db
sudo mkdir -p /srv/nfs/taskapp-redis
sudo chown nobody:nogroup /srv/nfs/taskapp-db
sudo chown nobody:nogroup /srv/nfs/taskapp-redis
sudo chmod 777 /srv/nfs/taskapp-db
sudo chmod 777 /srv/nfs/taskapp-redis

cat << 'EOF' | sudo tee -a /etc/exports
/srv/nfs/taskapp-db *(rw,sync,no_subtree_check,no_root_squash)
/srv/nfs/taskapp-redis *(rw,sync,no_subtree_check,no_root_squash)
EOF

sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
```

Sur chaque worker :

```bash
sudo apt-get update
sudo apt-get install -y nfs-common
```

Test de connectivité :

```bash
# Sur worker-1
MANAGER_IP=<IP de manager1>
sudo mount -t nfs \
  $MANAGER_IP:/srv/nfs/taskapp-db /mnt
echo "test" | sudo tee /mnt/test.txt
sudo umount /mnt

# Sur worker-2 (vérifier que le fichier est visible)
sudo mount -t nfs \
  $MANAGER_IP:/srv/nfs/taskapp-db /mnt
cat /mnt/test.txt  # -> test
sudo umount /mnt
```

### Étape 3 : secrets et configs

Secrets :

```bash
printf "taskapp_admin" \
  | docker secret create taskapp_pg_user -
printf "Str0ng!P@ss_2024#Task" \
  | docker secret create taskapp_pg_password -
printf "R3d1s_S3cur3_K3y!" \
  | docker secret create taskapp_redis_password -
printf "jwt_s3cr3t_k3y_f0r_t0k3ns_2024" \
  | docker secret create taskapp_jwt_secret -

docker secret ls
```

Config Nginx :

```bash
cat > taskapp-nginx.conf << 'EOF'
server {
    listen 80;
    server_name localhost;

    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://api:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP
          $remote_addr;
        proxy_set_header X-Forwarded-For
          $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto
          $scheme;
    }

    location /health {
        access_log off;
        return 200 'OK';
        add_header Content-Type text/plain;
    }
}
EOF

docker config create \
  taskapp_nginx_conf taskapp-nginx.conf
```

Config API :

```bash
cat > taskapp-api.json << 'EOF'
{
  "database": {
    "host": "postgres",
    "port": 5432,
    "name": "taskapp_db"
  },
  "redis": {
    "host": "redis",
    "port": 6379
  },
  "server": {
    "port": 8080,
    "log_level": "info"
  }
}
EOF

docker config create \
  taskapp_api_conf taskapp-api.json
```

Vérification :

```bash
docker config ls
docker secret ls
```

### Étape 4 : fichier Compose et déploiement

```yaml
# docker-compose-taskapp.yml
version: "3.8"

services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    configs:
      - source: taskapp_nginx_conf
        target: /etc/nginx/conf.d/default.conf
    networks:
      - task-frontend
    deploy:
      replicas: 2
      restart_policy:
        condition: on-failure
        delay: 5s

  api:
    image: httpd:alpine
    ports:
      - "8080:80"
    secrets:
      - taskapp_pg_user
      - taskapp_pg_password
      - taskapp_redis_password
      - taskapp_jwt_secret
    configs:
      - source: taskapp_api_conf
        target: /app/config.json
    networks:
      - task-frontend
      - task-backend
    deploy:
      replicas: 3
      placement:
        constraints:
          - node.labels.role == app
      update_config:
        parallelism: 1
        delay: 15s
        order: start-first
      restart_policy:
        condition: on-failure

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER_FILE: /run/secrets/taskapp_pg_user
      POSTGRES_PASSWORD_FILE: >-
        /run/secrets/taskapp_pg_password
      POSTGRES_DB: taskapp_db
    secrets:
      - taskapp_pg_user
      - taskapp_pg_password
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - task-backend
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.role == data
      restart_policy:
        condition: on-failure

  redis:
    image: redis:7-alpine
    command: >
      sh -c "redis-server
      --requirepass
      $$(cat /run/secrets/taskapp_redis_password)
      --appendonly yes"
    secrets:
      - taskapp_redis_password
    volumes:
      - redisdata:/data
    networks:
      - task-backend
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.role == data
      restart_policy:
        condition: on-failure

networks:
  task-frontend:
    external: true
  task-backend:
    external: true

volumes:
  pgdata:
    driver: local
    driver_opts:
      type: nfs
      o: "addr=192.168.64.2,nolock,soft,rw"
      device: ":/srv/nfs/taskapp-db"
  redisdata:
    driver: local
    driver_opts:
      type: nfs
      o: "addr=192.168.64.2,nolock,soft,rw"
      device: ":/srv/nfs/taskapp-redis"

secrets:
  taskapp_pg_user:
    external: true
  taskapp_pg_password:
    external: true
  taskapp_redis_password:
    external: true
  taskapp_jwt_secret:
    external: true

configs:
  taskapp_nginx_conf:
    external: true
  taskapp_api_conf:
    external: true
```

> **Note** : remplacez `192.168.64.2` par l'adresse IP réelle de votre `manager1` (obtenue avec `multipass info manager1`).

Déploiement :

```bash
docker stack deploy \
  -c docker-compose-taskapp.yml taskapp
```

### Validations

```bash
# 1. Vérifier les services
docker stack services taskapp
# Tous les réplicas doivent être au bon nombre

# 2. Accès frontend
curl http://<IP-manager1>:80/health
curl http://<IP-worker-1>:80/health
curl http://<IP-worker-2>:80/health
# -> OK (routing mesh)

# 3. Accès API
curl http://<IP-manager1>:8080
curl http://<IP-worker-2>:8080
# -> Page par défaut httpd

# 4. Résolution DNS (frontend -> API)
docker exec $(docker ps -q \
  -f name=taskapp_web) nslookup api
# -> Renvoie une adresse IP (VIP)

# 5. Isolation (frontend -> postgres = ÉCHEC)
docker exec $(docker ps -q \
  -f name=taskapp_web) nslookup postgres
# -> ** server can't find postgres: NXDOMAIN

# 6. Secrets accessibles depuis l'API
docker exec $(docker ps -q \
  -f name=taskapp_api) \
  cat /run/secrets/taskapp_pg_password
# -> Str0ng!P@ss_2024#Task

# 7. Persistance PostgreSQL
docker exec $(docker ps -q \
  -f name=taskapp_postgres) \
  psql -U taskapp_admin -d taskapp_db -c "
    CREATE TABLE tasks (
      id SERIAL PRIMARY KEY,
      title VARCHAR(200)
    );
    INSERT INTO tasks (title)
    VALUES ('Tâche persistante');
  "

# Forcer le redéploiement
docker service update --force taskapp_postgres
sleep 20

# Vérifier la persistance
docker exec $(docker ps -q \
  -f name=taskapp_postgres) \
  psql -U taskapp_admin -d taskapp_db \
  -c "SELECT * FROM tasks;"
# -> 1 | Tâche persistante
```

Tous les points de validation doivent être confirmés pour que le TP soit considéré comme réussi. L'architecture mise en place respecte les bonnes pratiques : segmentation réseau, chiffrement du trafic backend, stockage persistant partagé et protection des données sensibles.
