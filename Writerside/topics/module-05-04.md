# Secrets et configs

## Introduction

Dans toutes les parties précédentes de ce module, vous avez probablement remarqué un problème récurrent : les mots de passe et informations sensibles apparaissent en clair dans les commandes et les fichiers Compose. Le mot de passe PostgreSQL `s3cur3P@ss` est visible dans le fichier YAML, versionné sur Git, lisible par quiconque a accès au dépôt. En production, c'est une faille de sécurité inacceptable.

Pensez aux coffres-forts dans les hôtels. Chaque chambre dispose d'un petit coffre où vous rangez vos objets de valeur — passeport, argent, bijoux. Le coffre est dans la chambre (accessible par le client autorisé), mais son contenu est protégé et invisible pour le personnel d'entretien qui passe chaque jour. Les secrets Docker fonctionnent de la même façon : ils stockent vos données sensibles de manière chiffrée dans le cluster et ne les rendent accessibles qu'aux services qui en ont explicitement besoin, sous forme de fichiers temporaires en mémoire (tmpfs), jamais écrits sur disque.

### Les secrets Docker

Comment protéger un mot de passe de base de données pour qu'il ne traîne plus jamais en clair dans un fichier Compose ou une variable d'environnement visible avec `docker inspect` ? Les secrets Docker répondent précisément à ce besoin.

Un secret Docker est une donnée sensible — mot de passe, clé API, certificat TLS, clé SSH — stockée de manière chiffrée dans le store Raft du cluster Swarm. Seuls les managers détiennent la clé de chiffrement, et le secret n'est transmis qu'aux nœuds qui exécutent un service ayant explicitement déclaré avoir besoin de ce secret. Sur le nœud worker, le secret est monté en mémoire (tmpfs) dans le conteneur, à l'emplacement `/run/secrets/<nom_du_secret>`. Il n'est jamais écrit sur le disque du worker.

```text
Cycle de vie d'un secret Docker :

1. Création        2. Stockage chiffré     3. Distribution
   (manager)          (store Raft)            (au service)

┌──────────┐      ┌──────────────────┐    ┌──────────────┐
│ docker   │      │   Managers       │    │  Conteneur   │
│ secret   │─────▶│   Store Raft     │───▶│  /run/secrets│
│ create   │      │   (chiffré AES)  │    │  /db_password │
└──────────┘      └──────────────────┘    │  (tmpfs, RAM)│
                                          └──────────────┘
```

La création d'un secret peut se faire de deux manières :

```bash
# Méthode 1 : depuis un fichier
echo "MonSuperMotDePasse" > password.txt
docker secret create db_password password.txt
rm password.txt  # Supprimer le fichier source !

# Méthode 2 : depuis stdin (plus sécurisé)
echo "MonSuperMotDePasse" \
  | docker secret create db_password -

# Ou avec printf (évite le \n final de echo)
printf "MonSuperMotDePasse" \
  | docker secret create db_password -
```

La méthode stdin est préférable car elle évite de créer un fichier temporaire contenant le secret en clair sur le disque.

Pour lister et inspecter les secrets :

```bash
# Lister tous les secrets
docker secret ls

# Inspecter un secret (métadonnées uniquement)
docker secret inspect db_password
```

> **Point important** : `docker secret inspect` ne révèle jamais la valeur du secret. Il affiche uniquement les métadonnées (nom, date de création, taille). C'est une protection fondamentale : même un administrateur qui a accès au cluster ne peut pas lire la valeur d'un secret via la CLI Docker.

#### Exemple pratique {id="exemple-creation-secret"}

Créons un secret et attachons-le à un service pour vérifier son fonctionnement :

```bash
# Créer le secret
printf "P@ssw0rd_S3cur3" \
  | docker secret create postgres_pass -

# Vérifier la création
docker secret ls

# Créer un service qui utilise ce secret
docker service create \
  --name secret-test \
  --secret postgres_pass \
  alpine cat /run/secrets/postgres_pass

# Consulter les logs du service
docker service logs secret-test
# -> P@ssw0rd_S3cur3
```

Le secret est accessible à l'intérieur du conteneur comme un simple fichier texte dans `/run/secrets/`. L'application lit ce fichier pour récupérer la valeur sensible.

### Utiliser les secrets avec PostgreSQL

PostgreSQL et de nombreuses images Docker officielles supportent nativement la lecture de secrets depuis des fichiers grâce à la convention `_FILE`. Au lieu de passer le mot de passe en variable d'environnement classique (visible avec `docker inspect`), vous indiquez à PostgreSQL de lire le mot de passe depuis un fichier.

```bash
# Créer les secrets
printf "app_user" \
  | docker secret create pg_user -
printf "S3cur3_P@ssw0rd!" \
  | docker secret create pg_password -

# Déployer PostgreSQL avec les secrets
docker service create \
  --name postgres \
  --secret pg_user \
  --secret pg_password \
  -e POSTGRES_USER_FILE=/run/secrets/pg_user \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/pg_password \
  -e POSTGRES_DB=myapp \
  postgres:16-alpine
```

La convention `_FILE` est supportée par de nombreuses images officielles : PostgreSQL, MySQL, MariaDB, Redis, WordPress, etc. L'image lit le contenu du fichier pointé par la variable et l'utilise comme valeur de configuration.

En fichier Compose :

```yaml
version: "3.8"

services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER_FILE: /run/secrets/pg_user
      POSTGRES_PASSWORD_FILE: /run/secrets/pg_password
      POSTGRES_DB: myapp
    secrets:
      - pg_user
      - pg_password
    networks:
      - backend
    deploy:
      replicas: 1

secrets:
  pg_user:
    external: true
  pg_password:
    external: true

networks:
  backend:
    driver: overlay
```

Le mot-clé `external: true` indique que les secrets existent déjà dans le cluster (créés manuellement). Vous pouvez aussi définir les secrets directement dans le Compose en pointant vers un fichier :

```yaml
secrets:
  pg_user:
    file: ./secrets/pg_user.txt
  pg_password:
    file: ./secrets/pg_password.txt
```

> **Attention** : avec `file:`, le contenu du fichier est lu au moment du `docker stack deploy` et stocké comme secret dans le cluster. Le fichier source n'a pas besoin de rester sur le disque après le déploiement. Cependant, veillez à ne **pas** versionner ces fichiers sur Git (ajoutez-les au `.gitignore`).

#### Exercice 1

Créez deux secrets : `api_key` (valeur : `sk-abc123def456`) et `jwt_secret` (valeur : `monSecretJWT2024!`). Déployez un service `api` (image alpine) qui a accès aux deux secrets. Vérifiez depuis l'intérieur du conteneur que les secrets sont bien montés dans `/run/secrets/` et que leurs valeurs sont correctes.

##### Correction exercice 1 {collapsible="true"}

1. **Créer les secrets** :

```bash
printf "sk-abc123def456" \
  | docker secret create api_key -
printf "monSecretJWT2024!" \
  | docker secret create jwt_secret -
```

2. **Déployer le service** :

```bash
docker service create \
  --name api \
  --secret api_key \
  --secret jwt_secret \
  alpine sleep 3600
```

3. **Vérifier les secrets** :

```bash
# Lister les fichiers secrets
docker exec $(docker ps -q -f name=api) \
  ls -la /run/secrets/

# Lire les valeurs
docker exec $(docker ps -q -f name=api) \
  cat /run/secrets/api_key
# -> sk-abc123def456

docker exec $(docker ps -q -f name=api) \
  cat /run/secrets/jwt_secret
# -> monSecretJWT2024!
```

Les deux fichiers sont présents dans `/run/secrets/`, montés en tmpfs (en mémoire). Notez les permissions : par défaut, seul l'utilisateur root du conteneur peut lire les secrets (mode `0444`).

### Rotation et mise à jour des secrets

Comment mettre à jour un mot de passe sans interrompre le service ? Docker ne permet pas de modifier un secret existant (il est immuable). La stratégie consiste à créer un nouveau secret et à mettre à jour le service pour utiliser le nouveau.

```bash
# 1. Créer le nouveau secret
printf "NouveauMotDePasse!" \
  | docker secret create pg_password_v2 -

# 2. Mettre à jour le service
docker service update \
  --secret-rm pg_password \
  --secret-add source=pg_password_v2,\
target=pg_password \
  postgres
```

L'option `target=pg_password` est essentielle : elle fait apparaître le nouveau secret sous l'ancien nom de fichier (`/run/secrets/pg_password`). Ainsi, l'application n'a pas besoin d'être modifiée — elle continue à lire le même chemin de fichier, mais le contenu a changé.

```text
Rotation d'un secret :

Avant : /run/secrets/pg_password
        ──▶ contenu de "pg_password" (ancien)

Commande : --secret-rm pg_password
           --secret-add source=pg_password_v2,
                        target=pg_password

Après : /run/secrets/pg_password
        ──▶ contenu de "pg_password_v2" (nouveau)
```

Swarm effectue un rolling update du service : les conteneurs sont recréés progressivement avec le nouveau secret, sans interruption globale du service.

#### Exemple pratique {id="exemple-rotation-secret"}

Simulons une rotation complète de mot de passe :

```bash
# Secret initial
printf "MotDePasse_v1" \
  | docker secret create db_pass -

# Service utilisant le secret
docker service create \
  --name rotation-demo \
  --secret db_pass \
  alpine sh -c \
  "cat /run/secrets/db_pass && sleep 3600"

# Vérifier
docker service logs rotation-demo
# -> MotDePasse_v1

# Créer le nouveau secret
printf "MotDePasse_v2" \
  | docker secret create db_pass_v2 -

# Rotation
docker service update \
  --secret-rm db_pass \
  --secret-add source=db_pass_v2,target=db_pass \
  rotation-demo

# Vérifier la mise à jour
sleep 5
docker service logs rotation-demo --tail 1
# -> MotDePasse_v2
```

### Les configs Docker

Les configs Docker sont le pendant non sensible des secrets. Elles servent à stocker des fichiers de configuration — fichier `nginx.conf`, `prometheus.yml`, paramètres applicatifs — de manière centralisée dans le cluster, sans avoir à les intégrer dans l'image Docker ou les monter depuis l'hôte.

Contrairement aux secrets, les configs ne sont pas chiffrées et sont montées directement comme fichiers dans le conteneur (pas en tmpfs). Elles sont adaptées aux données de configuration qui ne sont pas sensibles.

```bash
# Créer une config depuis un fichier
docker config create nginx_conf ./nginx.conf

# Créer une config depuis stdin
echo "worker_processes auto;" \
  | docker config create nginx_workers -

# Lister les configs
docker config ls

# Inspecter une config (la valeur est visible !)
docker config inspect nginx_conf --pretty
```

> **Différence clé** : `docker config inspect` affiche la valeur de la config (encodée en base64), alors que `docker secret inspect` ne révèle jamais la valeur du secret.

#### Exemple pratique {id="exemple-config-nginx"}

Créons une configuration Nginx personnalisée et déployons-la via une config Docker :

```bash
# Écrire la configuration Nginx
cat > custom-nginx.conf << 'EOF'
server {
    listen 80;
    server_name localhost;

    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    location /api {
        proxy_pass http://api:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP
          $remote_addr;
    }

    location /health {
        access_log off;
        return 200 'OK';
        add_header Content-Type text/plain;
    }
}
EOF

# Créer la config Docker
docker config create \
  nginx_site custom-nginx.conf

# Déployer Nginx avec cette config
docker service create \
  --name web \
  --config source=nginx_site,\
target=/etc/nginx/conf.d/default.conf \
  --publish 80:80 \
  nginx:alpine

# Vérifier le fonctionnement
curl http://<IP-NOEUD>/health
# -> OK
```

Le paramètre `target` spécifie le chemin complet dans le conteneur où la config sera montée. Cela remplace le fichier de configuration par défaut de Nginx.

En fichier Compose :

```yaml
version: "3.8"

services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    configs:
      - source: nginx_site
        target: /etc/nginx/conf.d/default.conf
    deploy:
      replicas: 2

configs:
  nginx_site:
    file: ./custom-nginx.conf
```

#### Exercice 2

Créez un fichier de configuration pour un reverse proxy Nginx qui route les requêtes `/` vers un service `frontend` (port 3000) et `/api` vers un service `backend` (port 8080). Déployez cette configuration en tant que config Docker et créez le service Nginx qui l'utilise. Vous n'avez pas besoin de déployer les services frontend et backend eux-mêmes — vérifiez simplement que Nginx démarre correctement avec la configuration.

##### Correction exercice 2 {collapsible="true"}

1. **Écrire la configuration** :

```bash
cat > proxy.conf << 'EOF'
upstream frontend_upstream {
    server frontend:3000;
}

upstream backend_upstream {
    server backend:8080;
}

server {
    listen 80;

    location / {
        proxy_pass
          http://frontend_upstream;
        proxy_set_header Host $host;
    }

    location /api/ {
        proxy_pass
          http://backend_upstream;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP
          $remote_addr;
    }
}
EOF
```

2. **Créer la config et le service** :

```bash
docker config create proxy_conf proxy.conf

docker service create \
  --name reverse-proxy \
  --config source=proxy_conf,\
target=/etc/nginx/conf.d/default.conf \
  --publish 80:80 \
  nginx:alpine
```

3. **Vérifier le démarrage** :

```bash
# Vérifier que le service tourne
docker service ps reverse-proxy

# Vérifier les logs (pas d'erreur de config)
docker service logs reverse-proxy

# Vérifier que la config est bien montée
docker exec $(docker ps -q \
  -f name=reverse-proxy) \
  cat /etc/nginx/conf.d/default.conf
```

Nginx démarre correctement même si les services `frontend` et `backend` n'existent pas encore. Il renverra une erreur 502 Bad Gateway si on tente d'y accéder, mais la configuration est valide.

### Mise à jour des configs

Comme les secrets, les configs Docker sont immuables. Pour mettre à jour une configuration, vous suivez le même processus de rotation :

```bash
# Nouvelle version de la config
docker config create nginx_site_v2 \
  ./new-nginx.conf

# Mise à jour du service
docker service update \
  --config-rm nginx_site \
  --config-add source=nginx_site_v2,\
target=/etc/nginx/conf.d/default.conf \
  web
```

### Secrets vs configs : quand utiliser quoi ?

| Critère | Secret | Config |
|---------|--------|--------|
| Données | Sensibles (mdp, clés, certificats) | Non sensibles (fichiers de conf) |
| Chiffrement | Oui (AES au repos) | Non |
| Montage | tmpfs (RAM) | Fichier sur disque |
| Inspection | Valeur jamais visible | Valeur visible (base64) |
| Taille max | 500 Ko | 500 Ko |
| Cas d'usage | `POSTGRES_PASSWORD`, clé API, certificat TLS | `nginx.conf`, `prometheus.yml`, variables applicatives |

## Exercice final

Vous devez déployer la stack complète du projet fil rouge avec une gestion sécurisée de toutes les données sensibles et configurations. Votre stack comprend :

- **PostgreSQL** : utilisateur `fil_rouge_user`, mot de passe protégé par un secret, base `fil_rouge_db`
- **Redis** : mot de passe protégé par un secret
- **API** : a besoin de connaître les credentials de PostgreSQL et Redis (secrets), et d'un fichier de configuration contenant l'URL de la base et le port d'écoute (config)
- **Nginx** (frontend) : configuration personnalisée pour router vers l'API (config)

Écrivez les commandes de création des secrets et configs, puis le fichier Compose complet de la stack.

### Correction exercice final {collapsible="true"}

1. **Créer les secrets** :

```bash
printf "fil_rouge_user" \
  | docker secret create pg_user -
printf "Str0ng_P@ssw0rd_2024!" \
  | docker secret create pg_password -
printf "R3dis_S3cure_P@ss!" \
  | docker secret create redis_password -
```

2. **Créer la config API** :

```bash
cat > api-config.json << 'EOF'
{
  "database": {
    "host": "postgres",
    "port": 5432,
    "name": "fil_rouge_db"
  },
  "redis": {
    "host": "redis",
    "port": 6379
  },
  "server": {
    "port": 8080
  }
}
EOF

docker config create api_config api-config.json
```

3. **Créer la config Nginx** :

```bash
cat > nginx-proxy.conf << 'EOF'
server {
    listen 80;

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
        proxy_set_header
          X-Forwarded-For
          $proxy_add_x_forwarded_for;
    }
}
EOF

docker config create nginx_proxy nginx-proxy.conf
```

4. **Fichier Compose complet** :

```yaml
# docker-compose-fil-rouge.yml
version: "3.8"

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER_FILE: /run/secrets/pg_user
      POSTGRES_PASSWORD_FILE: /run/secrets/pg_password
      POSTGRES_DB: fil_rouge_db
    secrets:
      - pg_user
      - pg_password
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.storage == true

  redis:
    image: redis:7-alpine
    command: >
      sh -c "redis-server
      --requirepass $$(cat /run/secrets/redis_password)
      --appendonly yes"
    secrets:
      - redis_password
    volumes:
      - redisdata:/data
    networks:
      - backend
    deploy:
      replicas: 1

  api:
    image: my-api:1.0
    secrets:
      - pg_user
      - pg_password
      - redis_password
    configs:
      - source: api_config
        target: /app/config.json
    networks:
      - backend
      - frontend
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s

  web:
    image: nginx:alpine
    ports:
      - "80:80"
    configs:
      - source: nginx_proxy
        target: /etc/nginx/conf.d/default.conf
    networks:
      - frontend
    deploy:
      replicas: 2

networks:
  backend:
    driver: overlay
    driver_opts:
      encrypted: "true"
  frontend:
    driver: overlay

volumes:
  pgdata:
    driver: local
    driver_opts:
      type: nfs
      o: "addr=192.168.64.2,nolock,soft,rw"
      device: ":/srv/nfs/fil-rouge-db"
  redisdata:
    driver: local
    driver_opts:
      type: nfs
      o: "addr=192.168.64.2,nolock,soft,rw"
      device: ":/srv/nfs/fil-rouge-redis"

secrets:
  pg_user:
    external: true
  pg_password:
    external: true
  redis_password:
    external: true

configs:
  api_config:
    external: true
  nginx_proxy:
    external: true
```

5. **Déployer** :

```bash
docker stack deploy \
  -c docker-compose-fil-rouge.yml \
  fil-rouge

# Vérifier
docker stack services fil-rouge
docker stack ps fil-rouge
```

**Points clés de cette architecture** :

- Aucun mot de passe n'apparaît en clair dans le Compose
- Le réseau `backend` est chiffré pour protéger le trafic vers la base de données
- PostgreSQL et Redis utilisent la convention `_FILE` pour lire les secrets
- L'API accède aux secrets et à sa configuration via des fichiers montés
- Les volumes NFS assurent la persistance des données sur tout le cluster

## Conclusion de la partie

Les secrets et les configs Docker complètent votre boîte à outils pour des déploiements Swarm dignes de la production. Les secrets protègent vos données sensibles avec du chiffrement au repos et un montage en mémoire, tandis que les configs centralisent vos fichiers de configuration dans le cluster. Vous avez appris à créer, attacher et faire tourner ces objets sans interruption de service. Combinés avec les réseaux overlay chiffrés et le stockage NFS des parties précédentes, vous disposez maintenant de tous les éléments pour déployer une application sécurisée et résiliente sur Docker Swarm.
