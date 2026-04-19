# Modes de déploiement et contraintes de placement

## Introduction

Quand vous organisez un dîner, vous ne placez pas vos invités au hasard. Tante Marie doit être à côté de quelqu'un qui parle fort (elle est un peu sourde), les enfants sont regroupés à une table dédiée, et le cousin allergique au chat est placé loin de la fenêtre ouverte sur le jardin. Vous avez des règles de placement qui dépendent des contraintes de chaque convive.

Docker Swarm fonctionne de la même manière. Par défaut, il distribue les tâches en essayant d'équilibrer la charge, mais vous pouvez (et devez souvent) influencer ce placement. Certains services doivent tourner sur chaque nœud sans exception (agents de monitoring), d'autres uniquement sur des nœuds spécifiques (applications GPU, zones géographiques), et tous ont des besoins en ressources qu'il faut respecter.

### Mode replicated vs mode global

Avez-vous remarqué la différence entre un boulanger et un vigile dans un centre commercial ? Le boulanger travaille dans sa boutique et on peut en embaucher un deuxième si la demande augmente. Le vigile, lui, doit être présent à chaque entrée du bâtiment : une entrée, un vigile. On n'en met pas trois à la même porte si la seconde porte n'est pas gardée.

Docker Swarm propose deux modes de déploiement qui reflètent ces deux logiques :

**Le mode `replicated`** (par défaut) crée un nombre fixe de réplicas que Swarm distribue au mieux sur les nœuds. C'est le mode adapté aux applications métier : API, frontend, workers de traitement. Vous décidez du nombre, Swarm décide de l'emplacement.

```bash
# Mode replicated (par défaut)
docker service create \
  --name api \
  --replicas 3 \
  nginx:alpine
```

**Le mode `global`** déploie exactement une tâche sur chaque nœud du cluster, sans exception. Quand un nouveau nœud rejoint le cluster, il reçoit automatiquement une tâche. Quand un nœud quitte le cluster, sa tâche disparaît. Ce mode est idéal pour les agents qui doivent être présents partout : collecteurs de logs, agents de monitoring, antivirus.

```bash
# Mode global : une tâche par nœud
docker service create \
  --name node-exporter \
  --mode global \
  --publish 9100:9100 \
  prom/node-exporter
```

```mermaid
graph TD
    subgraph "Mode replicated (replicas=3)"
        SR[Service API] --> R1[Tâche 1<br>worker-1]
        SR --> R2[Tâche 2<br>worker-2]
        SR --> R3[Tâche 3<br>worker-1]
        NR[manager-1<br>aucune tâche]
    end

    subgraph "Mode global"
        SG[Service monitoring] --> G1[Tâche<br>manager-1]
        SG --> G2[Tâche<br>worker-1]
        SG --> G3[Tâche<br>worker-2]
    end

    style SR fill:#4a90d9,stroke:#2c5282,color:#fff
    style SG fill:#48bb78,stroke:#276749,color:#fff
    style R1 fill:#ed8936,stroke:#c05621,color:#fff
    style R2 fill:#ed8936,stroke:#c05621,color:#fff
    style R3 fill:#ed8936,stroke:#c05621,color:#fff
    style G1 fill:#9f7aea,stroke:#6b46c1,color:#fff
    style G2 fill:#9f7aea,stroke:#6b46c1,color:#fff
    style G3 fill:#9f7aea,stroke:#6b46c1,color:#fff
    style NR fill:#e2e8f0,stroke:#a0aec0,color:#4a5568
```

La différence clé : on ne peut pas scaler un service en mode global avec `docker service scale`. Le nombre de réplicas est automatiquement déterminé par le nombre de nœuds dans le cluster. En revanche, les services en mode global bénéficient des mêmes fonctionnalités de rolling update que les services replicated.

#### Exemple pratique {id="exemple-pratique-modes"}

Déployons un agent de monitoring en mode global et observons son comportement :

```bash
# Déploiement global
docker service create \
  --name monitoring-agent \
  --mode global \
  prom/node-exporter

# Vérification : une tâche par nœud
docker service ps monitoring-agent
# monitoring-agent.xyz  worker-1   Running
# monitoring-agent.abc  worker-2   Running
# monitoring-agent.def  manager1   Running

# Tentative de scaling (échouera)
docker service scale monitoring-agent=5
# Error: cannot scale a global service
```

#### Exercice 1

Vous gérez un cluster de 3 nœuds (1 manager + 2 workers). Vous devez déployer :

- Un service `app` en mode replicated avec 4 réplicas
- Un service `log-collector` en mode global

Après le déploiement, répondez : combien de conteneurs tournent au total sur le cluster ? Comment ce nombre évoluerait-il si vous ajoutiez un nouveau worker au cluster ?

##### Correction exercice 1 {collapsible="true"}

```bash
# Service replicated
docker service create \
  --name app \
  --replicas 4 \
  nginx:alpine

# Service global
docker service create \
  --name log-collector \
  --mode global \
  alpine \
  tail -f /dev/null

# Vérification
docker service ls
docker service ps app
docker service ps log-collector
```

**Nombre total de conteneurs** : 4 (app) + 3 (log-collector, un par nœud) = **7 conteneurs**.

**Si un nouveau worker rejoint le cluster** :

- `app` reste à 4 réplicas (pas de changement automatique, mais Swarm pourrait redistribuer si on scale)
- `log-collector` passe automatiquement à 4 tâches (une sur le nouveau nœud)
- Total : 4 + 4 = **8 conteneurs**

C'est l'avantage du mode global : il s'adapte automatiquement à la taille du cluster sans intervention manuelle.

### Contraintes de placement

Dans un immeuble de bureaux, le service comptabilité est au 3e étage, le service juridique au 4e, et la salle serveur est au sous-sol dans une pièce climatisée. On ne met pas les serveurs dans un bureau standard au 5e étage. De même, dans un cluster, certains services ne doivent tourner que sur des nœuds ayant les caractéristiques appropriées.

Les contraintes de placement permettent de contrôler sur quels nœuds Swarm peut planifier les tâches d'un service. Elles utilisent le mot-clé `--constraint` et s'expriment sous la forme `attribut==valeur` ou `attribut!=valeur`.

Les attributs disponibles par défaut sont :

| Attribut | Description | Exemple |
|----------|-------------|---------|
| `node.id` | Identifiant unique du nœud | `node.id==abc123` |
| `node.hostname` | Nom d'hôte du nœud | `node.hostname==worker-1` |
| `node.role` | Rôle du nœud | `node.role==worker` |
| `node.platform.os` | Système d'exploitation | `node.platform.os==linux` |
| `node.platform.arch` | Architecture CPU | `node.platform.arch==x86_64` |
| `node.labels.*` | Labels personnalisés | `node.labels.zone==eu-west` |

L'utilisation la plus courante consiste à restreindre les applications métier aux workers, en réservant les managers pour l'orchestration :

```bash
# L'API ne tourne que sur les workers
docker service create \
  --name api \
  --replicas 3 \
  --constraint node.role==worker \
  mon-api:latest
```

Pour des cas plus spécifiques, les **labels personnalisés** permettent de catégoriser vos nœuds librement :

```bash
# Ajout de labels aux nœuds
docker node update \
  --label-add zone=eu-west \
  --label-add tier=frontend \
  worker-1

docker node update \
  --label-add zone=eu-east \
  --label-add tier=backend \
  worker-2

# Contrainte sur un label personnalisé
docker service create \
  --name api \
  --replicas 2 \
  --constraint node.labels.tier==backend \
  mon-api:latest
```

Vous pouvez combiner plusieurs contraintes. Toutes doivent être satisfaites (logique ET) :

```bash
# Le service doit tourner sur un worker
# dans la zone eu-west
docker service create \
  --name web-eu \
  --replicas 2 \
  --constraint node.role==worker \
  --constraint node.labels.zone==eu-west \
  nginx:alpine
```

<warning>
Si aucun nœud ne satisfait les contraintes, les tâches resteront en état `Pending` indéfiniment. Swarm ne placera jamais une tâche sur un nœud qui ne respecte pas les contraintes, même si cela signifie que le service n'a aucun réplica actif.
</warning>

#### Exemple pratique {id="exemple-pratique-contraintes"}

Configurons un cluster avec des labels et déployons des services avec des contraintes :

```bash
# Ajout de labels sur les nœuds
docker node update --label-add app=true worker-1
docker node update --label-add app=true worker-2
docker node update --label-add db=true worker-2

# Vérification des labels
docker node inspect --pretty worker-1
docker node inspect --pretty worker-2

# API uniquement sur les nœuds labellisés "app"
docker service create \
  --name api \
  --replicas 3 \
  --constraint node.labels.app==true \
  nginx:alpine

# BDD uniquement sur le nœud labellisé "db"
docker service create \
  --name postgres \
  --replicas 1 \
  --constraint node.labels.db==true \
  postgres:16-alpine

# Vérification du placement
docker service ps api
docker service ps postgres
```

### Préférences de placement

Les contraintes sont des règles strictes : si un nœud ne les respecte pas, il est exclu. Les **préférences de placement** sont plus souples : elles influencent la distribution sans l'imposer.

La préférence `spread` répartit les tâches de manière équilibrée selon la valeur d'un label :

```bash
# Répartition équilibrée entre datacenters
docker service create \
  --name api \
  --replicas 6 \
  --placement-pref spread=node.labels.datacenter \
  mon-api:latest
```

Si vous avez 3 nœuds dans le datacenter `paris` et 3 dans le datacenter `lyon`, Swarm placera 3 réplicas dans chaque datacenter. C'est utile pour la haute disponibilité géographique.

```mermaid
graph TD
    S[Service API<br>6 réplicas<br>spread=datacenter] --> P[Datacenter Paris]
    S --> L[Datacenter Lyon]
    P --> P1[worker-1<br>api.1]
    P --> P2[worker-2<br>api.2]
    P --> P3[worker-3<br>api.3]
    L --> L1[worker-4<br>api.4]
    L --> L2[worker-5<br>api.5]
    L --> L3[worker-6<br>api.6]

    style S fill:#4a90d9,stroke:#2c5282,color:#fff
    style P fill:#48bb78,stroke:#276749,color:#fff
    style L fill:#ed8936,stroke:#c05621,color:#fff
```

#### Exercice 2

Sur votre cluster de 3 nœuds, effectuez les opérations suivantes :

1. Ajoutez un label `env=production` sur `worker-1` et `env=staging` sur `worker-2`
2. Déployez un service `api-prod` avec 2 réplicas, contraint aux nœuds ayant le label `env=production`
3. Déployez un service `api-staging` avec 1 réplica, contraint aux nœuds ayant le label `env=staging`
4. Vérifiez que chaque service tourne sur le bon nœud
5. Que se passe-t-il si vous essayez de scaler `api-prod` à 5 réplicas alors qu'un seul nœud a le label `env=production` ?

##### Correction exercice 2 {collapsible="true"}

```bash
# Étape 1 : Labels
docker node update --label-add env=production worker-1
docker node update --label-add env=staging worker-2

# Étape 2 : Service production
docker service create \
  --name api-prod \
  --replicas 2 \
  --constraint node.labels.env==production \
  nginx:alpine

# Étape 3 : Service staging
docker service create \
  --name api-staging \
  --replicas 1 \
  --constraint node.labels.env==staging \
  nginx:alpine

# Étape 4 : Vérification
docker service ps api-prod
# Toutes les tâches sur worker-1

docker service ps api-staging
# Tâche sur worker-2

# Étape 5 : Scale up sur un seul nœud
docker service scale api-prod=5
docker service ps api-prod
# Les 5 réplicas tournent tous sur worker-1
```

**Réponse à la question** : les 5 réplicas tournent tous sur `worker-1`, car c'est le seul nœud satisfaisant la contrainte `env=production`. Swarm accepte de placer plusieurs réplicas sur le même nœud si c'est la seule option. Ce n'est pas idéal pour la haute disponibilité, mais c'est préféré au non-déploiement.

### Limites de ressources

Au-delà du placement, vous pouvez contrôler les ressources allouées à chaque tâche d'un service. Docker Swarm distingue deux concepts :

**Les réservations** (`--reserve-cpu`, `--reserve-memory`) garantissent qu'un minimum de ressources est disponible pour la tâche. Swarm ne planifiera pas la tâche sur un nœud qui n'a pas assez de ressources libres.

**Les limites** (`--limit-cpu`, `--limit-memory`) plafonnent la consommation maximale d'une tâche. Si un conteneur dépasse sa limite mémoire, il est arrêté (OOMKilled). Si il dépasse sa limite CPU, il est simplement ralenti (throttled).

```bash
# Service avec réservation et limites
docker service create \
  --name api \
  --replicas 3 \
  --reserve-cpu 0.25 \
  --reserve-memory 128M \
  --limit-cpu 0.5 \
  --limit-memory 256M \
  mon-api:latest
```

```mermaid
graph LR
    subgraph "Nœud worker-1 (2 CPU, 4 Go RAM)"
        A["api.1<br>Réservé: 0.25 CPU, 128M<br>Limite: 0.5 CPU, 256M"]
        B["api.2<br>Réservé: 0.25 CPU, 128M<br>Limite: 0.5 CPU, 256M"]
        R["Restant disponible<br>1.5 CPU, 3.75 Go"]
    end

    style A fill:#4a90d9,stroke:#2c5282,color:#fff
    style B fill:#4a90d9,stroke:#2c5282,color:#fff
    style R fill:#e2e8f0,stroke:#a0aec0,color:#4a5568
```

<tip>
En production, définissez toujours au minimum des limites de mémoire pour vos services. Un conteneur sans limite mémoire peut consommer toute la RAM d'un nœud et affecter les autres services. Les réservations sont recommandées pour les services critiques afin de garantir leurs ressources.
</tip>

## Exercice final

Vous êtes chargé de déployer l'architecture suivante sur votre cluster Swarm de 3 nœuds :

1. Préparez les nœuds :
   - `worker-1` : labels `tier=frontend`, `zone=paris`
   - `worker-2` : labels `tier=backend`, `zone=lyon`
   - `manager1` : aucun label applicatif

2. Déployez les services suivants :
   - `monitoring` : mode global, image `prom/node-exporter`, port 9100
   - `frontend` : 2 réplicas, image `nginx:alpine`, port 80, contraint aux nœuds `tier=frontend`, limité à 0.25 CPU et 128M de RAM
   - `api` : 3 réplicas, image `nginx:alpine`, port 8080, contraint aux workers uniquement, réservation de 0.1 CPU et 64M de RAM
   - `database` : 1 réplica, image `postgres:16-alpine`, contraint au nœud `tier=backend`, réservation de 0.5 CPU et 256M

3. Vérifiez le placement de chaque service et expliquez pourquoi certaines tâches se retrouvent sur tel ou tel nœud.

### Correction exercice final {collapsible="true"}

```bash
# Étape 1 : Configuration des labels
docker node update \
  --label-add tier=frontend \
  --label-add zone=paris \
  worker-1

docker node update \
  --label-add tier=backend \
  --label-add zone=lyon \
  worker-2

# Vérification
docker node inspect --pretty worker-1
docker node inspect --pretty worker-2

# Étape 2a : Monitoring en mode global
docker service create \
  --name monitoring \
  --mode global \
  --publish 9100:9100 \
  prom/node-exporter

# Étape 2b : Frontend sur les nœuds frontend
docker service create \
  --name frontend \
  --replicas 2 \
  --publish 80:80 \
  --constraint node.labels.tier==frontend \
  --limit-cpu 0.25 \
  --limit-memory 128M \
  nginx:alpine

# Étape 2c : API sur les workers uniquement
docker service create \
  --name api \
  --replicas 3 \
  --publish 8080:80 \
  --constraint node.role==worker \
  --reserve-cpu 0.1 \
  --reserve-memory 64M \
  nginx:alpine

# Étape 2d : Database sur le nœud backend
docker service create \
  --name database \
  --replicas 1 \
  --constraint node.labels.tier==backend \
  --reserve-cpu 0.5 \
  --reserve-memory 256M \
  -e POSTGRES_PASSWORD=secret \
  postgres:16-alpine

# Étape 3 : Vérification complète
docker service ls
docker service ps monitoring
docker service ps frontend
docker service ps api
docker service ps database
```

**Analyse du placement** :

- `monitoring` : 3 tâches, une sur chaque nœud (manager1, worker-1, worker-2). C'est le comportement du mode global.
- `frontend` : 2 tâches, toutes sur `worker-1` (seul nœud avec `tier=frontend`). Ce n'est pas idéal pour la haute disponibilité, mais c'est la conséquence de la contrainte.
- `api` : 3 tâches réparties entre `worker-1` et `worker-2` (les seuls workers). Le manager est exclu par la contrainte `node.role==worker`.
- `database` : 1 tâche sur `worker-2` (seul nœud avec `tier=backend`).

**En production**, pour améliorer la haute disponibilité du frontend, il faudrait ajouter le label `tier=frontend` à un deuxième nœud.

## Conclusion de la partie

Vous maîtrisez maintenant les deux modes de déploiement (replicated et global) et savez contrôler finement le placement des tâches grâce aux contraintes, aux préférences et aux limites de ressources. Ces outils vous permettent de modéliser des architectures réalistes où chaque composant est déployé sur les nœuds appropriés. Dans la partie suivante, nous verrons comment rassembler tous ces services dans un fichier Compose pour déployer une stack multi-services en une seule commande.
