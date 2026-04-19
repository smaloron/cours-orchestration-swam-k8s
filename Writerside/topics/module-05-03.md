# Stockage et volumes dans Swarm

## Introduction

Vos services tournent, communiquent entre eux via les réseaux overlay, et sont accessibles depuis l'extérieur grâce au routing mesh. Mais posez-vous cette question : que deviennent les données de votre base PostgreSQL quand Swarm décide de déplacer le conteneur d'un nœud à un autre ? Si vous n'avez pas pris de précaution particulière, la réponse est brutale : elles disparaissent.

Imaginez un artisan qui travaille dans un atelier partagé. Chaque soir, il range ses outils et ses créations en cours dans un casier qui lui est réservé. Si on lui attribue un autre atelier le lendemain, il peut récupérer son casier et reprendre son travail. Sans casier, il perdrait tout à chaque changement d'atelier. Les volumes dans Docker Swarm jouent exactement ce rôle de casier : ils offrent un espace de stockage qui survit au cycle de vie des conteneurs. Mais dans un cluster multi-nœuds, la situation se complique : le casier doit être accessible depuis n'importe quel atelier.

### Le problème de la persistance en cluster

Pourquoi le stockage est-il un sujet si critique dans un environnement orchestré ? Parce que l'orchestration est fondamentalement en tension avec la persistance des données.

Docker Swarm est conçu pour déplacer les conteneurs d'un nœud à l'autre : en cas de panne, lors d'un scaling, pendant une mise à jour ou une opération de maintenance (drain). Cette mobilité est une force pour les services stateless (sans état), mais elle devient un défi pour les services stateful (avec état) comme les bases de données, les systèmes de fichiers ou les caches persistants.

Avec un volume Docker classique (volume local), les données sont stockées sur le disque du nœud hôte, dans le répertoire `/var/lib/docker/volumes/`. Ce volume est local au nœud : si Swarm replanifie le conteneur sur un autre nœud, le nouveau conteneur ne retrouvera pas les données de l'ancien volume.

```text
Scénario problématique avec volume local :

1. PostgreSQL tourne sur worker-1 avec volume local
   worker-1: [PostgreSQL] ──▶ /var/lib/docker/volumes/pgdata

2. worker-1 tombe en panne, Swarm replanifie sur worker-2
   worker-2: [PostgreSQL] ──▶ /var/lib/docker/volumes/pgdata
                                (VIDE ! Données perdues)
```

Vous avez trois stratégies principales pour gérer ce problème :

1. **Contraindre le service** à un nœud spécifique (simple, mais supprime la haute disponibilité)
2. **Utiliser un volume partagé** accessible depuis tous les nœuds (NFS, GlusterFS)
3. **Utiliser un plugin de volume distribué** (REX-Ray, Portworx, cloud provider)

#### Exemple pratique {id="exemple-probleme-persistence"}

Démontrons le problème avec un volume local :

```bash
# Créer un service avec un volume local
docker service create \
  --name test-db \
  --mount type=volume,src=testdata,dst=/data \
  --constraint node.hostname==worker-1 \
  alpine sh -c "echo 'données importantes' \
    > /data/test.txt && sleep 3600"

# Vérifier que les données existent
docker exec $(docker ps -q -f name=test-db) \
  cat /data/test.txt
# -> données importantes

# Changer la contrainte vers worker-2
docker service update \
  --constraint-rm node.hostname==worker-1 \
  --constraint-add node.hostname==worker-2 \
  test-db

# Les données sont perdues sur worker-2
docker exec $(docker ps -q -f name=test-db) \
  cat /data/test.txt
# -> cat: can't open '/data/test.txt':
#    No such file or directory
```

Ce test illustre clairement le problème : le volume `testdata` est resté sur `worker-1`, et le nouveau conteneur sur `worker-2` a créé un volume vide.

### Volumes locaux avec contrainte de nœud

La solution la plus simple (mais la moins résiliente) est de contraindre un service stateful à toujours s'exécuter sur le même nœud. C'est une approche pragmatique pour des environnements de développement ou des petites infrastructures.

Vous utilisez les labels de nœuds et les contraintes de placement pour ancrer le service :

```bash
# Labelliser le nœud dédié au stockage
docker node update \
  --label-add storage=true \
  worker-1

# Créer le service avec contrainte
docker service create \
  --name postgres \
  --mount type=volume,src=pgdata,dst=/var/lib/postgresql/data \
  --constraint node.labels.storage==true \
  -e POSTGRES_PASSWORD=secret \
  postgres:16-alpine
```

En Compose :

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
    deploy:
      placement:
        constraints:
          - node.labels.storage == true

volumes:
  pgdata:
```

> **Attention** : cette approche sacrifie la haute disponibilité. Si le nœud labellisé tombe en panne, le service ne peut pas être replanifié ailleurs (les données ne sont pas accessibles depuis les autres nœuds). C'est acceptable pour un environnement de développement, mais insuffisant pour la production.

#### Exercice 1

Labellisez le nœud `worker-2` avec le label `db=primary`. Déployez un service PostgreSQL contraint à ce nœud avec un volume nommé `postgres-data`. Insérez des données de test en vous connectant au conteneur, puis supprimez et recréez le service avec la même contrainte et le même volume. Vérifiez que les données sont toujours présentes.

##### Correction exercice 1 {collapsible="true"}

1. **Labelliser le nœud** :

```bash
docker node update \
  --label-add db=primary \
  worker-2
```

2. **Déployer PostgreSQL** :

```bash
docker service create \
  --name pg-test \
  --mount type=volume,src=postgres-data,\
dst=/var/lib/postgresql/data \
  --constraint node.labels.db==primary \
  -e POSTGRES_PASSWORD=testpass \
  -e POSTGRES_DB=testdb \
  postgres:16-alpine
```

3. **Insérer des données** :

```bash
# Attendre le démarrage complet
sleep 15

# Se connecter et créer une table
docker exec -it $(docker ps -q -f name=pg-test) \
  psql -U postgres -d testdb -c "
    CREATE TABLE test (
      id SERIAL PRIMARY KEY,
      message TEXT
    );
    INSERT INTO test (message)
    VALUES ('Données persistantes');
  "
```

4. **Supprimer et recréer le service** :

```bash
docker service rm pg-test

# Recréer avec le même volume
docker service create \
  --name pg-test \
  --mount type=volume,src=postgres-data,\
dst=/var/lib/postgresql/data \
  --constraint node.labels.db==primary \
  -e POSTGRES_PASSWORD=testpass \
  -e POSTGRES_DB=testdb \
  postgres:16-alpine

sleep 15

# Vérifier la persistance
docker exec $(docker ps -q -f name=pg-test) \
  psql -U postgres -d testdb -c \
  "SELECT * FROM test;"
```

Les données sont toujours présentes car le volume `postgres-data` persiste sur le disque de `worker-2` indépendamment du cycle de vie du conteneur.

### Solution de volume partagé avec NFS

Comment garantir que les données restent accessibles quel que soit le nœud sur lequel Swarm planifie votre service ? La solution la plus courante en environnement on-premise est NFS (Network File System) : un système de fichiers partagé sur le réseau.

NFS existe depuis les années 1980 et reste l'une des solutions de stockage partagé les plus simples à mettre en place. Le principe est straightforward : un serveur expose un répertoire sur le réseau, et les clients le montent comme s'il était local. Dans le contexte de Swarm, cela signifie que tous les nœuds peuvent accéder aux mêmes données via le montage NFS.

```text
Architecture NFS pour Swarm :

┌──────────────────────────────────────────┐
│           Serveur NFS (manager1)         │
│     /srv/nfs/pgdata (répertoire partagé) │
└────────────┬─────────────────────────────┘
             │ NFS (port 2049)
     ┌───────┼───────┐
     ▼       ▼       ▼
┌────────┐┌────────┐┌────────┐
│manager1││worker-1││worker-2│
│ montage││ montage││ montage│
│  NFS   ││  NFS   ││  NFS   │
└────────┘└────────┘└────────┘
```

Voici la mise en place pas à pas sur les VM Multipass.

**Sur le serveur NFS** (nous utiliserons `manager1`) :

```bash
# Installer le serveur NFS
sudo apt-get update
sudo apt-get install -y nfs-kernel-server

# Créer le répertoire partagé
sudo mkdir -p /srv/nfs/pgdata
sudo chown nobody:nogroup /srv/nfs/pgdata
sudo chmod 777 /srv/nfs/pgdata

# Configurer les exports
echo "/srv/nfs/pgdata *(rw,sync,no_subtree_check,\
no_root_squash)" \
  | sudo tee -a /etc/exports

# Appliquer la configuration
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
```

**Sur chaque nœud client** (workers) :

```bash
# Installer le client NFS
sudo apt-get update
sudo apt-get install -y nfs-common
```

**Utilisation dans un service Swarm** :

```bash
# Créer un service utilisant un volume NFS
docker service create \
  --name postgres \
  --mount type=volume,src=pgdata,dst=/var/lib/\
postgresql/data,volume-driver=local,\
volume-opt=type=nfs,\
volume-opt=o=addr=<IP-MANAGER1>,\
volume-opt=device=:/srv/nfs/pgdata \
  -e POSTGRES_PASSWORD=secret \
  postgres:16-alpine
```

En fichier Compose, la syntaxe est plus lisible :

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
    deploy:
      replicas: 1

volumes:
  pgdata:
    driver: local
    driver_opts:
      type: nfs
      o: "addr=192.168.64.2,nolock,soft,rw"
      device: ":/srv/nfs/pgdata"
```

Les options NFS méritent une explication :

- `addr` : adresse IP du serveur NFS
- `nolock` : désactive le verrouillage de fichiers NFS (souvent nécessaire dans Docker)
- `soft` : en cas de panne NFS, les opérations échouent au lieu de bloquer indéfiniment
- `rw` : accès en lecture et écriture

#### Exemple pratique {id="exemple-nfs-complet"}

Mettons en place un partage NFS complet et testons la persistance entre nœuds :

```bash
# 1. Sur manager1 : configurer le serveur NFS
multipass shell manager1

sudo apt-get update && \
sudo apt-get install -y nfs-kernel-server
sudo mkdir -p /srv/nfs/appdata
sudo chown nobody:nogroup /srv/nfs/appdata
sudo chmod 777 /srv/nfs/appdata
echo "/srv/nfs/appdata *(rw,sync,\
no_subtree_check,no_root_squash)" \
  | sudo tee -a /etc/exports
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
exit

# 2. Sur chaque worker : installer nfs-common
multipass exec worker-1 -- \
  sudo apt-get install -y nfs-common
multipass exec worker-2 -- \
  sudo apt-get install -y nfs-common

# 3. Récupérer l'IP du manager
MANAGER_IP=$(multipass info manager1 \
  | grep IPv4 | awk '{print $2}')

# 4. Déployer un service avec volume NFS
multipass shell manager1
docker service create \
  --name nfs-test \
  --mount type=volume,src=shared,\
dst=/data,volume-driver=local,\
volume-opt=type=nfs,\
volume-opt=o=addr=$MANAGER_IP,\
volume-opt=device=:/srv/nfs/appdata \
  alpine sh -c \
  "echo $(hostname) > /data/host.txt \
   && sleep 3600"
```

#### Exercice 2

Configurez un serveur NFS sur `manager1` avec un partage `/srv/nfs/redis-data`. Déployez un service Redis utilisant ce volume NFS pour persister ses données dans `/data`. Écrivez une clé dans Redis, supprimez le service, recréez-le et vérifiez que la clé est toujours présente.

##### Correction exercice 2 {collapsible="true"}

1. **Configurer le partage NFS** (sur manager1) :

```bash
sudo mkdir -p /srv/nfs/redis-data
sudo chown nobody:nogroup /srv/nfs/redis-data
sudo chmod 777 /srv/nfs/redis-data
echo "/srv/nfs/redis-data *(rw,sync,\
no_subtree_check,no_root_squash)" \
  | sudo tee -a /etc/exports
sudo exportfs -ra
```

2. **Déployer Redis avec volume NFS** :

```bash
MANAGER_IP=$(hostname -I | awk '{print $1}')

docker service create \
  --name redis \
  --mount type=volume,src=redis-vol,\
dst=/data,volume-driver=local,\
volume-opt=type=nfs,\
volume-opt=o=addr=$MANAGER_IP,\
volume-opt=device=:/srv/nfs/redis-data \
  redis:7-alpine \
  redis-server --appendonly yes
```

L'option `--appendonly yes` active la persistance AOF de Redis.

3. **Écrire une clé** :

```bash
sleep 10
docker exec $(docker ps -q -f name=redis) \
  redis-cli SET test:key "valeur persistante"
docker exec $(docker ps -q -f name=redis) \
  redis-cli GET test:key
# -> "valeur persistante"
```

4. **Supprimer et recréer** :

```bash
docker service rm redis

docker service create \
  --name redis \
  --mount type=volume,src=redis-vol,\
dst=/data,volume-driver=local,\
volume-opt=type=nfs,\
volume-opt=o=addr=$MANAGER_IP,\
volume-opt=device=:/srv/nfs/redis-data \
  redis:7-alpine \
  redis-server --appendonly yes

sleep 10
docker exec $(docker ps -q -f name=redis) \
  redis-cli GET test:key
# -> "valeur persistante"
```

Les données persistent grâce au volume NFS, quel que soit le nœud sur lequel Redis est replanifié.

### Plugins de volumes distribués

NFS est une solution simple et éprouvée, mais elle a ses limites : point de défaillance unique, performances limitées en écriture concurrente, pas de réplication native. Pour des besoins plus avancés, des plugins de volumes distribués offrent des fonctionnalités supplémentaires.

Sans entrer dans le détail de leur installation (qui sort du cadre de cette formation), voici les principales solutions à connaître en tant que CDA :

- **REX-Ray** : plugin open source qui s'intègre avec les fournisseurs de stockage cloud (AWS EBS, Azure Disk, GCE PD). Idéal si votre cluster tourne chez un cloud provider
- **Portworx** : solution de stockage distribué haute performance avec réplication, snapshots et chiffrement intégré. Adapté aux workloads exigeants en production
- **GlusterFS** : système de fichiers distribué open source, alternative à NFS avec réplication et pas de point de défaillance unique
- **Longhorn** : solution de stockage distribué légère, développée par Rancher, particulièrement adaptée à Kubernetes mais utilisable avec Docker

Le choix dépend de votre contexte : cloud vs on-premise, budget, niveau de résilience requis, compétences de l'équipe.

## Exercice final

Vous devez déployer la base de données PostgreSQL du projet fil rouge avec les contraintes suivantes :

- Les données doivent persister même si le conteneur est déplacé sur un autre nœud
- Le serveur NFS est sur `manager1` avec le partage `/srv/nfs/fil-rouge-db`
- PostgreSQL doit être accessible uniquement depuis le réseau overlay `backend-net`
- La base de données doit être initialisée avec un utilisateur `app_user` et une base `fil_rouge`

Configurez le serveur NFS, créez le réseau overlay et déployez PostgreSQL avec la configuration appropriée.

### Correction exercice final {collapsible="true"}

1. **Configurer le serveur NFS** (sur manager1) :

```bash
sudo mkdir -p /srv/nfs/fil-rouge-db
sudo chown nobody:nogroup /srv/nfs/fil-rouge-db
sudo chmod 777 /srv/nfs/fil-rouge-db
echo "/srv/nfs/fil-rouge-db *(rw,sync,\
no_subtree_check,no_root_squash)" \
  | sudo tee -a /etc/exports
sudo exportfs -ra
```

2. **Créer le réseau overlay** :

```bash
docker network create \
  --driver overlay \
  --opt encrypted \
  backend-net
```

3. **Déployer PostgreSQL** avec le fichier Compose suivant :

```yaml
# docker-compose-db.yml
version: "3.8"

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD: s3cur3P@ss
      POSTGRES_DB: fil_rouge
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend-net
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure

networks:
  backend-net:
    external: true

volumes:
  pgdata:
    driver: local
    driver_opts:
      type: nfs
      o: "addr=192.168.64.2,nolock,soft,rw"
      device: ":/srv/nfs/fil-rouge-db"
```

4. **Déployer et vérifier** :

```bash
# Remplacer l'IP par celle de manager1
docker stack deploy -c docker-compose-db.yml filrouge

# Attendre le démarrage
sleep 15

# Vérifier le service
docker service ls
docker service ps filrouge_postgres

# Tester la connexion
docker exec $(docker ps -q \
  -f name=filrouge_postgres) \
  psql -U app_user -d fil_rouge -c "\l"
```

5. **Tester la persistance** :

```bash
# Insérer des données
docker exec $(docker ps -q \
  -f name=filrouge_postgres) \
  psql -U app_user -d fil_rouge -c "
    CREATE TABLE users (
      id SERIAL PRIMARY KEY,
      name VARCHAR(100)
    );
    INSERT INTO users (name) VALUES ('Alice');
  "

# Forcer le redéploiement
docker service update \
  --force filrouge_postgres

sleep 15

# Vérifier la persistance
docker exec $(docker ps -q \
  -f name=filrouge_postgres) \
  psql -U app_user -d fil_rouge -c \
  "SELECT * FROM users;"
# -> 1 | Alice
```

Les données survivent au redéploiement grâce au volume NFS partagé.

## Conclusion de la partie

Le stockage persistant est le maillon essentiel qui permet de faire tourner des services stateful dans un cluster Swarm. Vous avez vu que les volumes locaux, bien que simples, ne survivent pas au déplacement d'un conteneur entre nœuds. La contrainte de nœud est un palliatif acceptable en développement, mais NFS offre une solution de partage accessible depuis tous les nœuds du cluster. Vous maîtrisez désormais la configuration d'un serveur NFS, la déclaration de volumes NFS dans Docker et leur utilisation dans les stacks Compose. Pour des besoins plus exigeants en production, des plugins comme Portworx ou GlusterFS complètent l'offre. Dans la partie suivante, vous apprendrez à protéger les données sensibles — comme le mot de passe PostgreSQL que nous avons laissé en clair dans nos exemples.
