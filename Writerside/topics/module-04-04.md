# Stacks et fichiers Compose pour Swarm

## Introduction

Jusqu'à présent, vous avez créé chaque service individuellement avec `docker service create`. C'est un peu comme monter un meuble IKEA en devinant les étapes au fur et à mesure, sans consulter la notice. Ça fonctionne, mais c'est fastidieux, sujet aux erreurs, et impossible à reproduire fidèlement.

Les stacks Docker Swarm résolvent ce problème en vous permettant de décrire l'intégralité de votre application multi-services dans un seul fichier YAML, le fameux `docker-compose.yml`. Une seule commande suffit ensuite pour déployer, mettre à jour ou supprimer l'ensemble. C'est le passage de l'artisanat à l'industrialisation du déploiement.

Si vous avez déjà utilisé Docker Compose en développement, vous retrouverez la même syntaxe avec quelques sections supplémentaires propres à l'orchestration. Cette partie va vous permettre de capitaliser sur vos connaissances Compose et de les transposer dans un contexte de production.

### La section `deploy` : le pont entre Compose et Swarm

Vous connaissez probablement déjà la structure d'un fichier `docker-compose.yml` : services, réseaux, volumes. Ce qui change en mode Swarm, c'est l'ajout d'une section `deploy` à chaque service. Cette section contient toutes les directives d'orchestration que vous avez apprises dans les parties précédentes : réplicas, contraintes, ressources, stratégie de mise à jour.

Pensez-y comme la différence entre un plan de maison et un permis de construire. Le plan décrit ce que vous voulez bâtir (les services, leurs images, leurs ports). Le permis ajoute les contraintes réglementaires (où construire, combien d'étages, quels matériaux). La section `deploy` est ce permis de construire.

Voici la structure d'un fichier Compose avec les directives Swarm :

```yaml
# docker-compose.yml
version: "3.8"

services:
  api:
    image: mon-api:1.0
    ports:
      - "8080:3000"
    environment:
      - NODE_ENV=production
    networks:
      - app-network
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
      rollback_config:
        parallelism: 1
        delay: 5s
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
        window: 120s
      placement:
        constraints:
          - node.role == worker
      resources:
        limits:
          cpus: "0.50"
          memory: 256M
        reservations:
          cpus: "0.25"
          memory: 128M

networks:
  app-network:
    driver: overlay

volumes:
  db-data:
```

Détaillons les sous-sections de `deploy` :

| Directive | Description |
|-----------|-------------|
| `replicas` | Nombre de réplicas du service |
| `update_config` | Stratégie de rolling update |
| `rollback_config` | Stratégie de rollback |
| `restart_policy` | Politique de redémarrage en cas d'échec |
| `placement` | Contraintes et préférences de placement |
| `resources` | Limites et réservations de ressources |
| `mode` | `replicated` (défaut) ou `global` |

<note>
Certaines directives du fichier Compose sont ignorées en mode Swarm : `build`, `container_name`, `depends_on`, `restart`. Swarm utilise ses propres mécanismes pour gérer les dépendances et les redémarrages via la section `deploy`.
</note>

#### Exemple pratique {id="exemple-pratique-compose-swarm"}

Voici un fichier Compose complet pour une application web avec API et base de données :

```yaml
# docker-compose.yml
version: "3.8"

services:
  frontend:
    image: nginx:alpine
    ports:
      - "80:80"
    networks:
      - front-network
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
      placement:
        constraints:
          - node.role == worker

  api:
    image: hashicorp/http-echo
    command: ["-text=API OK", "-listen=:5678"]
    ports:
      - "8080:5678"
    networks:
      - front-network
      - back-network
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 15s
        failure_action: rollback
      resources:
        limits:
          cpus: "0.50"
          memory: 256M
      placement:
        constraints:
          - node.role == worker

  database:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: secret123
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - back-network
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.db == true

networks:
  front-network:
    driver: overlay
  back-network:
    driver: overlay

volumes:
  db-data:
```

```mermaid
graph TD
    U[Utilisateurs] -->|port 80| FE[frontend<br>2 réplicas<br>nginx]
    U -->|port 8080| API[api<br>3 réplicas<br>http-echo]
    API -->|back-network| DB[database<br>1 réplica<br>PostgreSQL]
    FE ---|front-network| API

    subgraph "Réseaux overlay"
        FN[front-network]
        BN[back-network]
    end

    style FE fill:#4a90d9,stroke:#2c5282,color:#fff
    style API fill:#48bb78,stroke:#276749,color:#fff
    style DB fill:#ed8936,stroke:#c05621,color:#fff
    style U fill:#e2e8f0,stroke:#a0aec0,color:#4a5568
```

#### Exercice 1

Écrivez un fichier `docker-compose.yml` pour déployer les services suivants en mode Swarm :

- Un service `redis` basé sur `redis:7-alpine`, sans port publié (accessible uniquement en interne), avec 1 réplica et une limite mémoire de 128M
- Un service `worker` basé sur `alpine` (commande : `sleep infinity`), avec 2 réplicas, contraint aux workers, connecté au même réseau overlay que Redis

Pensez à déclarer le réseau overlay.

##### Correction exercice 1 {collapsible="true"}

```yaml
# docker-compose.yml
version: "3.8"

services:
  redis:
    image: redis:7-alpine
    networks:
      - app-internal
    deploy:
      replicas: 1
      resources:
        limits:
          memory: 128M

  worker:
    image: alpine
    command: ["sleep", "infinity"]
    networks:
      - app-internal
    deploy:
      replicas: 2
      placement:
        constraints:
          - node.role == worker

networks:
  app-internal:
    driver: overlay
```

**Points clés** :

- Redis n'a pas de section `ports` car il n'a pas besoin d'être accessible depuis l'extérieur du cluster. Les autres services du même réseau overlay peuvent y accéder via le nom DNS `redis`.
- Le réseau `app-internal` est de type `overlay` pour permettre la communication entre conteneurs situés sur des nœuds différents.
- La commande `sleep infinity` du worker est un placeholder. En production, ce serait un vrai processus de traitement.

### Déploiement avec `docker stack deploy`

La commande `docker stack deploy` est l'équivalent Swarm de `docker compose up`. Elle lit le fichier Compose et crée tous les services, réseaux et volumes décrits :

```bash
# Déploiement d'une stack
docker stack deploy \
  -c docker-compose.yml \
  mon-app
```

Le dernier argument (`mon-app`) est le nom de la stack. Il sert de préfixe pour tous les objets créés : les services s'appelleront `mon-app_frontend`, `mon-app_api`, etc. Les réseaux et volumes suivent la même convention.

Les commandes de gestion des stacks sont les suivantes :

```bash
# Lister les stacks déployées
docker stack ls

# Lister les services d'une stack
docker stack services mon-app

# Lister toutes les tâches d'une stack
docker stack ps mon-app

# Supprimer une stack (tous les services)
docker stack rm mon-app
```

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant M as Manager Swarm
    participant C as Cluster

    U->>M: docker stack deploy -c compose.yml mon-app
    M->>M: Lecture du fichier YAML
    M->>C: Création réseau mon-app_front-network
    M->>C: Création réseau mon-app_back-network
    M->>C: Création volume mon-app_db-data
    M->>C: Création service mon-app_frontend (2 réplicas)
    M->>C: Création service mon-app_api (3 réplicas)
    M->>C: Création service mon-app_database (1 réplica)
    C-->>M: Stack déployée
    M-->>U: Stack mon-app déployée
```

#### Exemple pratique {id="exemple-pratique-stack-deploy"}

Déployons la stack de l'exemple précédent et explorons les résultats :

```bash
# Assurez-vous d'être sur un nœud manager
# Préparez le label pour la base de données
docker node update --label-add db=true worker-2

# Déploiement
docker stack deploy \
  -c docker-compose.yml \
  mon-app

# Explorer la stack
docker stack ls
# NAME      SERVICES   ORCHESTRATOR
# mon-app   3          Swarm

docker stack services mon-app
# ID       NAME              MODE        REPLICAS  IMAGE
# ...      mon-app_frontend  replicated  2/2       nginx:alpine
# ...      mon-app_api       replicated  3/3       hashicorp/http-echo
# ...      mon-app_database  replicated  1/1       postgres:16-alpine

docker stack ps mon-app
# Affiche toutes les tâches de tous les services

# Test d'accès
curl http://localhost:80
curl http://localhost:8080
```

#### Exercice 2

Vous avez une stack `mon-app` déployée avec 3 services. L'équipe développement livre une nouvelle version de l'API. Pour mettre à jour, il suffit de modifier l'image dans le fichier `docker-compose.yml` et de relancer `docker stack deploy`.

1. Modifiez le fichier pour changer la commande du service `api` (simulant une nouvelle version)
2. Redéployez la stack avec la même commande `docker stack deploy`
3. Observez le rolling update en cours
4. Vérifiez que les autres services n'ont pas été affectés

##### Correction exercice 2 {collapsible="true"}

```yaml
# Modification dans docker-compose.yml
# Changez la ligne command du service api :
  api:
    image: hashicorp/http-echo
    command: ["-text=API v2.0", "-listen=:5678"]
    # ... reste identique
```

```bash
# Redéploiement (même commande)
docker stack deploy \
  -c docker-compose.yml \
  mon-app

# Observer le rolling update
watch docker stack ps mon-app
# Les tâches de mon-app_api sont remplacées
# progressivement

# Vérification
curl http://localhost:8080
# Résultat : API v2.0

# Les autres services n'ont pas changé
docker service ps mon-app_frontend
docker service ps mon-app_database
# Aucune tâche redémarrée
```

**Point important** : `docker stack deploy` est idempotent. Si vous le relancez avec le même fichier sans modification, rien ne change. Swarm compare l'état désiré (fichier YAML) avec l'état actuel (cluster) et n'intervient que sur les différences. Les services non modifiés ne sont pas touchés.

### Bonnes pratiques pour les fichiers Compose en production

Après avoir vu la mécanique, voici les pratiques recommandées pour vos déploiements :

**Versionner vos fichiers Compose** : stockez-les dans Git avec votre code source. Chaque déploiement est ainsi traçable et reproductible.

**Ne jamais utiliser le tag `latest`** : spécifiez toujours une version précise de l'image (`nginx:1.25-alpine` plutôt que `nginx:latest`). En production, vous devez savoir exactement quelle version tourne.

**Configurer les healthchecks** : ils permettent à Swarm de vérifier que vos conteneurs fonctionnent réellement, pas seulement qu'ils tournent.

```yaml
services:
  api:
    image: mon-api:1.2.3
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    deploy:
      replicas: 3
```

**Séparer les réseaux par responsabilité** : le frontend n'a pas besoin d'accéder directement à la base de données. Utilisez des réseaux overlay distincts pour isoler les couches.

**Externaliser les données sensibles** : nous verrons dans le module suivant comment utiliser les secrets et les configs Docker pour éviter de mettre les mots de passe en clair dans le fichier Compose.

<warning>
Ne commitez jamais de mots de passe ou de clés d'API dans vos fichiers Compose. Utilisez les secrets Docker (abordés dans le module 5) ou des variables d'environnement injectées au déploiement. Le fichier Compose de cet exemple utilise un mot de passe en clair à des fins pédagogiques uniquement.
</warning>

## Exercice final

Vous devez déployer l'application fil rouge de la formation en stack Swarm. L'application comprend :

- **Frontend** (`nginx:alpine`) : 2 réplicas, port 80, réseau `front-net`, limité à 0.25 CPU et 128M, rolling update 1 par 1 avec 10s de délai
- **API** (`hashicorp/http-echo` avec texte "Fil rouge API v1") : 3 réplicas, port 8080 (interne 5678), réseaux `front-net` et `back-net`, contraint aux workers, réservation 0.1 CPU et 64M, rolling update 1 par 1 avec 15s de délai et rollback automatique
- **PostgreSQL** (`postgres:16-alpine`) : 1 réplica, pas de port publié, réseau `back-net`, volume `pg-data`, contraint au nœud labellisé `db=true`, réservation 0.5 CPU et 256M
- **Redis** (`redis:7-alpine`) : 1 réplica, pas de port publié, réseau `back-net`, limite mémoire 128M

Rédigez le fichier `docker-compose.yml` complet, déployez-le en stack nommée `filrouge`, puis vérifiez le bon fonctionnement de chaque service.

### Correction exercice final {collapsible="true"}

Voici le fichier Compose complet :

```yaml
# docker-compose.yml - Stack fil rouge Swarm
version: "3.8"

services:
  frontend:
    image: nginx:alpine
    ports:
      - "80:80"
    networks:
      - front-net
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
      resources:
        limits:
          cpus: "0.25"
          memory: 128M

  api:
    image: hashicorp/http-echo
    command: ["-text=Fil rouge API v1", "-listen=:5678"]
    ports:
      - "8080:5678"
    networks:
      - front-net
      - back-net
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
      placement:
        constraints:
          - node.role == worker

  database:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: filrouge
      POSTGRES_USER: app
      POSTGRES_PASSWORD: changeme
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - back-net
    deploy:
      replicas: 1
      resources:
        reservations:
          cpus: "0.50"
          memory: 256M
      placement:
        constraints:
          - node.labels.db == true

  redis:
    image: redis:7-alpine
    networks:
      - back-net
    deploy:
      replicas: 1
      resources:
        limits:
          memory: 128M

networks:
  front-net:
    driver: overlay
  back-net:
    driver: overlay

volumes:
  pg-data:
```

Commandes de déploiement et vérification :

```bash
# Préparation : label pour la BDD
docker node update --label-add db=true worker-2

# Déploiement de la stack
docker stack deploy -c docker-compose.yml filrouge

# Vérification globale
docker stack ls
docker stack services filrouge

# Vérification détaillée par service
docker stack ps filrouge

# Tests d'accès
curl http://localhost:80    # Frontend Nginx
curl http://localhost:8080  # API

# Vérification des réseaux créés
docker network ls | grep filrouge
# filrouge_front-net   overlay
# filrouge_back-net    overlay

# Vérification du volume
docker volume ls | grep filrouge
# filrouge_pg-data
```

**Points de vérification** :

- `filrouge_frontend` : 2/2 réplicas sur les workers
- `filrouge_api` : 3/3 réplicas exclusivement sur les workers
- `filrouge_database` : 1/1 réplica sur le nœud avec label `db=true`
- `filrouge_redis` : 1/1 réplica sur n'importe quel nœud
- Les réseaux overlay `front-net` et `back-net` sont créés automatiquement
- Le volume `pg-data` est créé automatiquement

Ce fichier Compose constitue la base de votre infrastructure fil rouge. Dans les modules suivants, nous l'enrichirons avec les secrets, les configs, les healthchecks avancés et le monitoring.

## Conclusion de la partie

Vous savez maintenant décrire une application multi-services complète dans un fichier Compose et la déployer en une seule commande avec `docker stack deploy`. Cette approche déclarative et versionnée est la pierre angulaire d'un déploiement professionnel : chaque modification est traçable, chaque déploiement est reproductible, et la mise à jour se fait par simple redéploiement du fichier modifié. Combinée aux compétences acquises sur les services, le scaling, les contraintes et les rolling updates, vous disposez désormais de tous les outils nécessaires pour orchestrer des applications en production avec Docker Swarm.
