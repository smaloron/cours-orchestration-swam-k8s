# Réseau overlay

## Introduction

Dans les modules précédents, vos services Swarm tournaient déjà et communiquaient entre eux. Mais vous êtes-vous demandé *comment* un conteneur sur le nœud `worker-1` parvient à joindre un conteneur sur `worker-2`, alors qu'ils n'ont aucune connaissance l'un de l'autre ? La réponse tient en deux mots : réseau overlay.

Pensez à un réseau overlay comme à un réseau téléphonique interne d'entreprise. Chaque collaborateur a un numéro court (le nom du service), et le standard (le DNS interne de Swarm) se charge de router l'appel vers le bon poste, peu importe dans quel bâtiment il se trouve. Les collaborateurs n'ont pas besoin de connaître l'adresse physique du bâtiment de leur interlocuteur : le réseau interne s'en occupe. C'est exactement ce que fait un réseau overlay dans Docker Swarm : il crée un réseau virtuel qui s'étend sur tous les nœuds du cluster, rendant la communication inter-nœuds transparente pour les conteneurs.

### Rappel des drivers réseau Docker

Avant de plonger dans l'overlay, avez-vous encore en tête les différents types de réseaux Docker que vous avez utilisés en mode standalone ? Un rapide rappel s'impose pour bien comprendre ce que l'overlay apporte de nouveau.

En mode Docker classique (hors Swarm), vous avez travaillé avec trois drivers réseau principaux. Le driver **bridge** crée un réseau local isolé sur un seul hôte : les conteneurs connectés au même bridge peuvent communiquer entre eux, mais pas avec les conteneurs d'un autre hôte. Le driver **host** supprime l'isolation réseau et le conteneur partage directement la pile réseau de l'hôte. Le driver **none** désactive complètement le réseau du conteneur.

Ces trois drivers partagent une limite fondamentale : ils ne fonctionnent que sur un seul hôte. Or, dans un cluster Swarm, vos conteneurs sont répartis sur plusieurs nœuds. C'est là qu'intervient le driver **overlay** : il crée un réseau virtuel distribué qui relie des conteneurs exécutés sur des nœuds différents, comme s'ils étaient sur le même réseau local.

```text
Mode standalone (bridge)        Mode Swarm (overlay)
┌─────────────────────┐         ┌──────────────────────────────┐
│ Hôte unique         │         │ Cluster multi-nœuds          │
│ ┌─────┐   ┌─────┐  │         │ ┌─────────┐  ┌─────────┐    │
│ │ C1  │───│ C2  │  │         │ │ Nœud 1  │  │ Nœud 2  │    │
│ └─────┘   └─────┘  │         │ │ ┌────┐  │  │ ┌────┐  │    │
│     bridge          │         │ │ │ C1 │  │  │ │ C2 │  │    │
└─────────────────────┘         │ │ └──┬─┘  │  │ └──┬─┘  │    │
                                │ └────┼────┘  └────┼────┘    │
                                │      └──overlay───┘         │
                                └──────────────────────────────┘
```

#### Exemple pratique {id="exemple-drivers-reseau"}

Pour bien visualiser la différence, voici comment lister les réseaux disponibles sur un nœud Swarm et identifier ceux créés automatiquement :

```bash
# Sur le nœud manager, lister tous les réseaux
docker network ls
```

Vous obtiendrez une sortie similaire à :

```text
NETWORK ID     NAME              DRIVER    SCOPE
a1b2c3d4e5f6   bridge            bridge    local
f6e5d4c3b2a1   docker_gwbridge   bridge    local
9a8b7c6d5e4f   host              host      local
1f2e3d4c5b6a   ingress           overlay   swarm
7b8c9d0e1f2a   none              null      local
```

Remarquez deux réseaux spécifiques au mode Swarm : `ingress` (le réseau overlay par défaut pour le routage mesh) et `docker_gwbridge` (le bridge qui connecte les réseaux overlay au réseau physique du nœud).

### Création d'un réseau overlay

Comment créer votre propre réseau overlay pour isoler la communication entre vos services ? C'est plus simple que vous ne le pensez, et c'est une pratique essentielle pour toute architecture micro-services en production.

Par défaut, quand vous déployez une stack Swarm, Docker utilise le réseau `ingress` pour le routage externe. Mais pour la communication *interne* entre vos services, vous devez créer des réseaux overlay dédiés. Cela vous donne deux avantages majeurs : l'isolation (seuls les services attachés au réseau peuvent communiquer) et la clarté architecturale (vous définissez explicitement quels services peuvent se parler).

La création d'un réseau overlay se fait avec une commande simple :

```bash
# Créer un réseau overlay
docker network create \
  --driver overlay \
  --subnet 10.0.10.0/24 \
  my-app-network
```

Le paramètre `--subnet` est optionnel : si vous ne le spécifiez pas, Docker attribue automatiquement un sous-réseau. Cependant, le définir explicitement est une bonne pratique quand vous gérez plusieurs réseaux overlay pour éviter les conflits d'adresses.

Un point important à comprendre : un réseau overlay n'est réellement instancié sur un nœud worker que lorsqu'un service connecté à ce réseau y est planifié. Si aucun conteneur n'utilise le réseau sur `worker-2`, le réseau n'y existe pas encore physiquement. C'est une optimisation de Swarm.

Dans un fichier Compose pour stack, vous déclarez vos réseaux dans la section `networks` :

```yaml
# docker-compose.yml
version: "3.8"

services:
  api:
    image: my-api:1.0
    networks:
      - backend

  frontend:
    image: my-front:1.0
    networks:
      - backend
    ports:
      - "80:80"

  db:
    image: postgres:16
    networks:
      - backend

networks:
  backend:
    driver: overlay
```

#### Exemple pratique {id="exemple-creation-overlay"}

Mettons en place un réseau overlay dédié et vérifions son fonctionnement sur notre cluster de 3 nœuds :

```bash
# Sur le manager : créer le réseau overlay
docker network create \
  --driver overlay \
  --attachable \
  test-overlay

# Déployer deux services sur ce réseau
docker service create \
  --name web \
  --network test-overlay \
  --replicas 2 \
  nginx:alpine

docker service create \
  --name api \
  --network test-overlay \
  --replicas 2 \
  httpd:alpine

# Vérifier que les services sont sur le réseau
docker network inspect test-overlay \
  --format '{{range .Containers}}{{.Name}} {{end}}'
```

Le flag `--attachable` est utile en développement : il permet à des conteneurs standalone (non gérés par Swarm) de se connecter au réseau overlay, ce qui facilite le débogage.

#### Exercice 1

Créez un réseau overlay nommé `app-net` avec le sous-réseau `10.0.20.0/24`. Déployez ensuite un service `web-test` (image `nginx:alpine`, 2 réplicas) et un service `app-test` (image `httpd:alpine`, 1 réplica) sur ce réseau. Vérifiez que les deux services sont bien connectés au réseau en inspectant celui-ci.

##### Correction exercice 1 {collapsible="true"}

Voici la démarche étape par étape :

1. **Créer le réseau overlay** avec le sous-réseau spécifié :

```bash
docker network create \
  --driver overlay \
  --subnet 10.0.20.0/24 \
  app-net
```

2. **Déployer les deux services** sur ce réseau :

```bash
docker service create \
  --name web-test \
  --network app-net \
  --replicas 2 \
  nginx:alpine

docker service create \
  --name app-test \
  --network app-net \
  --replicas 1 \
  httpd:alpine
```

3. **Vérifier la connexion** au réseau :

```bash
docker network inspect app-net \
  --format '{{json .Containers}}' | python3 -m json.tool
```

Vous devriez voir les conteneurs des deux services listés. Notez que seuls les conteneurs présents sur le nœud manager apparaissent dans l'inspection locale. Pour voir tous les conteneurs du réseau, vous pouvez inspecter le service directement :

```bash
docker service inspect web-test \
  --format '{{json .Spec.TaskTemplate.Networks}}'
```

### Service discovery : la résolution DNS interne

Vous venez de connecter deux services au même réseau overlay. Mais comment le frontend sait-il à quelle adresse IP joindre l'API, sachant que ces adresses changent à chaque redéploiement ? La réponse est le service discovery intégré de Docker Swarm.

Imaginez un annuaire téléphonique automatique dans une entreprise. Vous ne composez pas le numéro direct de votre collègue (qui peut changer de bureau), vous appelez simplement "Service Comptabilité" et le standard vous connecte automatiquement à un membre disponible. Docker Swarm fonctionne de la même manière : chaque service est enregistré dans un DNS interne, et vous pouvez le joindre simplement par son nom.

Concrètement, quand vous créez un service nommé `api` sur un réseau overlay, Docker enregistre automatiquement une entrée DNS `api` qui résout vers une adresse IP virtuelle (VIP). Cette VIP distribue ensuite le trafic entre tous les réplicas du service grâce à un load balancer intégré basé sur IPVS.

```text
┌──────────────────────────────────────────────┐
│           Réseau overlay "backend"           │
│                                              │
│  frontend ──DNS──▶ "api" ──▶ VIP 10.0.1.5   │
│                              │               │
│                    ┌─────────┼─────────┐     │
│                    ▼         ▼         ▼     │
│                 api.1     api.2     api.3    │
│               (worker1) (worker2) (worker1)  │
└──────────────────────────────────────────────┘
```

Pour vérifier le fonctionnement du DNS interne, vous pouvez exécuter des commandes depuis l'intérieur d'un conteneur :

```bash
# Entrer dans un conteneur du service frontend
docker exec -it $(docker ps -q \
  -f name=frontend) sh

# Résoudre le nom du service API
nslookup api

# Tester la connectivité
wget -qO- http://api:8080/health
```

Il existe aussi un mode DNS round-robin (DNSRR) comme alternative au mode VIP. En mode DNSRR, la requête DNS renvoie directement la liste des adresses IP de tous les réplicas, sans passer par une VIP. Ce mode est utile pour certains clients qui gèrent eux-mêmes le load balancing :

```bash
docker service create \
  --name api \
  --network backend \
  --endpoint-mode dnsrr \
  --replicas 3 \
  my-api:1.0
```

#### Exemple pratique {id="exemple-dns-discovery"}

Vérifions concrètement la résolution DNS entre deux services :

```bash
# Créer un réseau et deux services
docker network create --driver overlay demo-net

docker service create \
  --name server \
  --network demo-net \
  nginx:alpine

docker service create \
  --name client \
  --network demo-net \
  alpine sleep 3600

# Attendre que les services démarrent
sleep 10

# Depuis le conteneur client, résoudre "server"
docker exec $(docker ps -q -f name=client) \
  nslookup server

# Tester l'accès HTTP par nom de service
docker exec $(docker ps -q -f name=client) \
  wget -qO- http://server
```

La résolution DNS renverra l'adresse VIP du service `server`, et la requête HTTP sera automatiquement routée vers un réplica disponible.

#### Exercice 2

Déployez trois services sur un même réseau overlay `micro-net` : un service `gateway` (nginx:alpine), un service `users-api` (httpd:alpine, 2 réplicas) et un service `orders-api` (httpd:alpine, 2 réplicas). Depuis un conteneur du service `gateway`, vérifiez que vous pouvez résoudre les noms DNS des deux autres services et accéder à leur port 80.

##### Correction exercice 2 {collapsible="true"}

1. **Créer le réseau et les services** :

```bash
docker network create --driver overlay micro-net

docker service create \
  --name gateway \
  --network micro-net \
  nginx:alpine

docker service create \
  --name users-api \
  --network micro-net \
  --replicas 2 \
  httpd:alpine

docker service create \
  --name orders-api \
  --network micro-net \
  --replicas 2 \
  httpd:alpine
```

2. **Vérifier la résolution DNS** depuis le gateway :

```bash
# Identifier un conteneur du service gateway
GATEWAY_ID=$(docker ps -q -f name=gateway)

# Résoudre les noms DNS
docker exec $GATEWAY_ID nslookup users-api
docker exec $GATEWAY_ID nslookup orders-api

# Tester la connectivité HTTP
docker exec $GATEWAY_ID \
  wget -qO- http://users-api
docker exec $GATEWAY_ID \
  wget -qO- http://orders-api
```

Les deux commandes `nslookup` doivent renvoyer des adresses IP (VIP) dans le sous-réseau du réseau overlay. Les commandes `wget` doivent renvoyer le contenu HTML par défaut de chaque service.

**Point important** : vous n'avez jamais spécifié d'adresse IP. Le DNS interne de Swarm a tout géré automatiquement. Si vous recréez un service avec le même nom, l'entrée DNS sera mise à jour sans intervention de votre part.

### Réseau overlay chiffré

Les données qui transitent sur un réseau overlay traversent le réseau physique entre les nœuds. Par défaut, ces données ne sont pas chiffrées. Dans un environnement de production, surtout si vos nœuds communiquent via un réseau non sécurisé, le chiffrement du trafic overlay est une mesure de sécurité importante.

Docker Swarm permet d'activer le chiffrement IPsec sur un réseau overlay avec une simple option :

```bash
docker network create \
  --driver overlay \
  --opt encrypted \
  secure-net
```

Avec cette option, tout le trafic de données entre les nœuds sur ce réseau est chiffré via IPsec (protocole ESP). Le trafic de contrôle du cluster Swarm (entre les managers) est déjà chiffré par défaut avec TLS, mais le trafic de données applicatives ne l'est que si vous activez cette option.

En fichier Compose :

```yaml
networks:
  secure-backend:
    driver: overlay
    driver_opts:
      encrypted: "true"
```

> **Note** : le chiffrement ajoute une surcharge en termes de performance (environ 10-15 % de latence supplémentaire selon la charge). Activez-le quand la sécurité des données en transit est critique, mais évaluez l'impact sur les performances dans votre contexte.

## Exercice final

Vous travaillez sur une application composée de trois micro-services : un service `web-app` (frontend), un service `api-server` (backend) et un service `database` (PostgreSQL). Votre mission est de concevoir l'architecture réseau overlay de cette application en respectant les contraintes suivantes :

- Le frontend et le backend doivent pouvoir communiquer entre eux
- Le backend doit pouvoir communiquer avec la base de données
- Le frontend ne doit **pas** pouvoir communiquer directement avec la base de données
- Le trafic entre le backend et la base de données doit être chiffré
- Le frontend doit être accessible depuis l'extérieur sur le port 80

Créez les réseaux overlay nécessaires et déployez les trois services avec la configuration réseau appropriée.

### Correction exercice final {collapsible="true"}

Pour isoler la base de données du frontend tout en permettant au backend de communiquer avec les deux, nous avons besoin de **deux réseaux overlay** :

- `frontend-net` : relie le frontend et le backend
- `backend-net` : relie le backend et la base de données (chiffré)

Le backend est connecté aux deux réseaux, servant de pont contrôlé.

```text
┌───────────────────────────────────────────────┐
│              frontend-net (overlay)            │
│  ┌──────────┐         ┌──────────────┐        │
│  │ web-app  │◄───────►│  api-server  │        │
│  │ :80      │  DNS    │              │        │
│  └──────────┘         └──────┬───────┘        │
└──────────────────────────────┼────────────────┘
                               │
┌──────────────────────────────┼────────────────┐
│        backend-net (overlay, chiffré)         │
│                       ┌──────┴───────┐        │
│                       │  api-server  │        │
│                       │              │        │
│                       └──────┬───────┘        │
│                              │ DNS            │
│                       ┌──────┴───────┐        │
│                       │   database   │        │
│                       │  PostgreSQL  │        │
│                       └──────────────┘        │
└───────────────────────────────────────────────┘
```

Voici les commandes :

```bash
# Créer les deux réseaux overlay
docker network create \
  --driver overlay \
  frontend-net

docker network create \
  --driver overlay \
  --opt encrypted \
  backend-net

# Déployer la base de données (backend-net uniquement)
docker service create \
  --name database \
  --network backend-net \
  -e POSTGRES_PASSWORD=secret \
  postgres:16-alpine

# Déployer l'API (les deux réseaux)
docker service create \
  --name api-server \
  --network frontend-net \
  --network backend-net \
  --replicas 2 \
  httpd:alpine

# Déployer le frontend (frontend-net + port)
docker service create \
  --name web-app \
  --network frontend-net \
  --publish 80:80 \
  nginx:alpine
```

**Vérification** : depuis un conteneur `web-app`, la résolution de `database` doit échouer (pas sur le même réseau), tandis que la résolution de `api-server` doit fonctionner. Depuis un conteneur `api-server`, les deux résolutions doivent fonctionner.

```bash
# Test depuis web-app (doit échouer pour database)
docker exec $(docker ps -q -f name=web-app) \
  nslookup database
# -> ** server can't find database: NXDOMAIN

# Test depuis api-server (doit réussir pour les deux)
docker exec $(docker ps -q -f name=api-server) \
  nslookup database
# -> Name: database  Address: 10.0.x.x
```

## Conclusion de la partie

Dans cette partie, vous avez découvert comment le réseau overlay permet à des conteneurs répartis sur différents nœuds de communiquer comme s'ils étaient sur le même réseau local. Vous avez appris à créer des réseaux overlay dédiés, à exploiter le service discovery DNS intégré de Swarm pour résoudre les noms de services en adresses IP virtuelles, et à chiffrer le trafic inter-nœuds avec l'option `encrypted`. Vous avez également vu comment utiliser plusieurs réseaux overlay pour segmenter les communications et isoler les services sensibles comme les bases de données. Ces fondamentaux réseau sont la colonne vertébrale de toute architecture micro-services sur Swarm.
