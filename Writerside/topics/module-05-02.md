# Routage mesh (ingress)

## Introduction

Vous savez désormais que les services communiquent entre eux via les réseaux overlay. Mais comment un utilisateur externe accède-t-il à votre application ? Si votre service `web-app` tourne sur `worker-2`, l'utilisateur doit-il connaître l'adresse IP de ce nœud précis ? Et que se passe-t-il si Swarm déplace le conteneur sur un autre nœud ?

Imaginez un centre d'appels avec plusieurs opérateurs répartis dans différents bureaux. Vous, en tant que client, composez un seul numéro — le numéro public de l'entreprise. Le standard reçoit votre appel et le redirige vers un opérateur disponible, peu importe dans quel bureau il se trouve. Vous n'avez jamais besoin de connaître la ligne directe de l'opérateur. Le routage mesh de Docker Swarm fonctionne exactement de cette manière : tout nœud du cluster peut recevoir le trafic sur un port publié, et Swarm se charge de le router vers un conteneur qui héberge le service, où qu'il se trouve dans le cluster.

### Principe du routing mesh

Avez-vous déjà eu un client qui vous demande "sur quelle machine tourne mon application ?" Dans un cluster Swarm, la réponse est : "peu importe, n'importe quel nœud peut la servir." C'est la magie du routing mesh.

Quand vous publiez un port avec `-p 80:80` sur un service Swarm, Docker ouvre ce port sur **chaque nœud** du cluster, pas seulement sur ceux qui exécutent le service. Tout nœud qui reçoit du trafic sur ce port le redirige automatiquement vers un conteneur du service, même si aucun réplica ne tourne localement sur ce nœud.

Ce mécanisme repose sur trois composants internes :

- Le réseau overlay **ingress** : créé automatiquement lors de l'initialisation du Swarm, il relie tous les nœuds participants
- **IPVS** (IP Virtual Server) : un load balancer de niveau 4 intégré au noyau Linux, qui distribue le trafic entre les réplicas
- Une **VIP** (Virtual IP) : une adresse IP virtuelle attribuée au service, qui sert de point d'entrée pour le load balancing

```text
         Requête HTTP sur port 80
                  │
    ┌─────────────┼─────────────┐
    ▼             ▼             ▼
┌────────┐  ┌────────┐  ┌────────┐
│manager1│  │worker-1│  │worker-2│
│ :80    │  │ :80    │  │ :80    │
└───┬────┘  └───┬────┘  └───┬────┘
    │           │           │
    └─────────┬─┴───────────┘
              │ Réseau ingress
              │ (IPVS)
        ┌─────┴─────┐
        ▼           ▼
    ┌───────┐  ┌───────┐
    │ web.1 │  │ web.2 │
    │(wkr-1)│  │(wkr-2)│
    └───────┘  └───────┘
```

Ce schéma illustre le point central : l'utilisateur peut frapper n'importe lequel des trois nœuds sur le port 80, et IPVS routera la requête vers l'un des deux réplicas du service `web`, où qu'ils se trouvent.

#### Exemple pratique {id="exemple-routing-mesh"}

Créons un service avec un port publié et vérifions le routing mesh en action :

```bash
# Déployer un service avec port publié
docker service create \
  --name demo-web \
  --publish 8080:80 \
  --replicas 2 \
  nginx:alpine

# Vérifier sur quels nœuds tournent les réplicas
docker service ps demo-web

# Récupérer les IP de tous les nœuds
docker node ls \
  --format '{{.Hostname}} {{.Status}}'
```

Supposons que les réplicas tournent sur `worker-1` et `worker-2`. Testons l'accès depuis l'hôte via chaque nœud, y compris `manager1` qui n'héberge aucun réplica :

```bash
# Récupérer les IP des VM Multipass
multipass list

# Tester l'accès via chaque nœud
curl http://<IP-manager1>:8080
curl http://<IP-worker-1>:8080
curl http://<IP-worker-2>:8080
```

Les trois commandes `curl` doivent renvoyer la page d'accueil Nginx. Le manager, bien qu'il n'héberge aucun réplica du service, accepte la connexion et la route vers un worker via le réseau ingress.

### Publication de ports : modes et options

Quelles sont les différentes façons de publier un port dans Swarm ? Selon votre besoin — load balancing automatique ou contrôle précis du routage — vous choisirez un mode différent.

Docker Swarm propose deux modes de publication de ports :

**Mode ingress (par défaut)** : le port est ouvert sur tous les nœuds, le routing mesh distribue le trafic. C'est le mode standard pour la plupart des applications web.

```bash
# Les deux syntaxes sont équivalentes
docker service create \
  --name web \
  --publish 80:80 \
  nginx:alpine

docker service create \
  --name web \
  --publish published=80,target=80,mode=ingress \
  nginx:alpine
```

**Mode host** : le port est ouvert uniquement sur les nœuds qui exécutent effectivement un réplica du service. Le routing mesh est contourné, et le trafic arrive directement au conteneur local.

```bash
docker service create \
  --name web \
  --publish published=80,target=80,mode=host \
  --mode global \
  nginx:alpine
```

Le mode host est utile dans certains cas spécifiques :

- Quand vous avez besoin de connaître l'adresse IP réelle du client (le routing mesh fait du SNAT qui masque l'IP source)
- Quand vous utilisez un load balancer externe qui gère déjà la distribution du trafic
- Pour des raisons de performance, car le routage direct évite un saut réseau supplémentaire

> **Attention** : en mode host, si deux réplicas sont planifiés sur le même nœud, il y aura un conflit de port. C'est pourquoi le mode host est souvent combiné avec le mode `global` (un réplica par nœud) ou des contraintes de placement.

En fichier Compose, la configuration se fait ainsi :

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      # Mode ingress (par défaut)
      - "80:80"
    deploy:
      replicas: 3

  monitoring:
    image: cadvisor:latest
    ports:
      # Mode host explicite
      - target: 8080
        published: 8080
        mode: host
    deploy:
      mode: global
```

#### Exercice 1

Déployez un service `web-ingress` (nginx:alpine, 2 réplicas) avec publication en mode ingress sur le port 8081, puis un service `web-host` (nginx:alpine, mode global) avec publication en mode host sur le port 8082. Depuis votre machine hôte, testez l'accès aux deux services sur chaque nœud du cluster. Notez les différences de comportement.

##### Correction exercice 1 {collapsible="true"}

1. **Déployer les deux services** :

```bash
# Service en mode ingress
docker service create \
  --name web-ingress \
  --publish 8081:80 \
  --replicas 2 \
  nginx:alpine

# Service en mode host + global
docker service create \
  --name web-host \
  --publish published=8082,target=80,mode=host \
  --mode global \
  nginx:alpine
```

2. **Identifier les nœuds et leurs réplicas** :

```bash
docker service ps web-ingress
docker service ps web-host
```

3. **Tester l'accès** :

```bash
# Mode ingress : TOUS les nœuds répondent
curl http://<IP-manager1>:8081  # OK
curl http://<IP-worker-1>:8081  # OK
curl http://<IP-worker-2>:8081  # OK

# Mode host : seuls les nœuds avec réplica
curl http://<IP-manager1>:8082  # OK (global)
curl http://<IP-worker-1>:8082  # OK (global)
curl http://<IP-worker-2>:8082  # OK (global)
```

En mode global, les trois nœuds répondent car chacun a un réplica. Mais si le service `web-host` n'avait que 2 réplicas (mode `replicated`), seuls les deux nœuds hébergeant un réplica répondraient sur le port 8082.

**Différence clé** : en mode ingress, même un nœud sans réplica route le trafic. En mode host, un nœud sans réplica ne répond pas.

### Load balancing interne et externe

Le routing mesh assure un load balancing de niveau 4 (transport) entre les réplicas d'un service. Mais comment fonctionne cette distribution et quelles sont ses limites ?

Le load balancer IPVS intégré utilise un algorithme round-robin par défaut : chaque nouvelle connexion est envoyée au réplica suivant dans la liste. C'est simple et efficace pour la plupart des cas. Cependant, il a quelques limitations à connaître :

- Il opère au niveau TCP/UDP (niveau 4), pas au niveau HTTP (niveau 7). Il ne peut pas router selon l'URL, les headers ou les cookies
- Il ne gère pas la persistance de session (sticky sessions) nativement
- Il masque l'adresse IP source du client (SNAT)

Pour des besoins plus avancés (routage niveau 7, terminaison SSL, sticky sessions), vous placerez un reverse proxy comme Traefik ou Nginx devant vos services :

```yaml
services:
  traefik:
    image: traefik:v2.11
    command:
      - "--providers.docker.swarmMode=true"
      - "--entrypoints.web.address=:80"
    ports:
      - "80:80"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    deploy:
      placement:
        constraints:
          - node.role == manager
    networks:
      - webproxy

  api:
    image: my-api:1.0
    deploy:
      replicas: 3
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.api.rule=\
           PathPrefix(`/api`)"
        - "traefik.http.services.api.\
           loadbalancer.server.port=8080"
    networks:
      - webproxy

networks:
  webproxy:
    driver: overlay
```

#### Exemple pratique {id="exemple-load-balancing"}

Pour visualiser la distribution du trafic, déployons un service qui affiche le hostname du conteneur répondant :

```bash
# Service qui renvoie son hostname
docker service create \
  --name whoami \
  --publish 8090:80 \
  --replicas 3 \
  traefik/whoami

# Envoyer plusieurs requêtes
for i in $(seq 1 6); do
  curl -s http://<IP-manager1>:8090 \
    | grep Hostname
done
```

Vous verrez les requêtes distribuées entre les trois réplicas, confirmant le load balancing round-robin du routing mesh.

## Exercice final

Vous déployez une application composée d'un frontend web et d'une API backend. Le frontend doit être accessible publiquement sur le port 80. L'API ne doit pas être accessible directement depuis l'extérieur — elle communique uniquement avec le frontend via le réseau overlay interne.

Cependant, pour le monitoring, vous devez aussi déployer un service `cadvisor` en mode global avec publication en mode host sur le port 9090, car votre outil de supervision externe a besoin de connaître l'IP réelle de chaque nœud.

Déployez cette architecture complète et vérifiez :

1. Le frontend est accessible sur le port 80 depuis n'importe quel nœud
2. L'API n'est pas accessible directement depuis l'extérieur
3. Le frontend peut joindre l'API par son nom DNS interne
4. cAdvisor est accessible sur le port 9090 de chaque nœud

### Correction exercice final {collapsible="true"}

L'architecture nécessite un réseau overlay pour la communication frontend-API, et deux modes de publication différents :

```bash
# Réseau overlay pour la communication interne
docker network create --driver overlay app-internal

# Frontend : port publié en mode ingress
docker service create \
  --name frontend \
  --network app-internal \
  --publish 80:80 \
  --replicas 2 \
  nginx:alpine

# API : PAS de port publié (interne uniquement)
docker service create \
  --name api \
  --network app-internal \
  --replicas 3 \
  httpd:alpine

# cAdvisor : mode host + global
docker service create \
  --name cadvisor \
  --publish published=9090,target=8080,mode=host \
  --mode global \
  --mount type=bind,src=/,dst=/rootfs,ro \
  --mount type=bind,src=/var/run,dst=/var/run \
  --mount type=bind,src=/sys,dst=/sys,ro \
  gcr.io/cadvisor/cadvisor:latest
```

**Vérifications** :

```bash
# 1. Frontend accessible partout sur le port 80
curl http://<IP-manager1>:80   # OK
curl http://<IP-worker-1>:80   # OK
curl http://<IP-worker-2>:80   # OK

# 2. API non accessible de l'extérieur
curl http://<IP-manager1>:80   # Timeout/refusé
# (aucun port publié pour le service api)

# 3. Résolution DNS interne
docker exec $(docker ps -q -f name=frontend) \
  nslookup api
# -> renvoie l'adresse VIP de l'API

# 4. cAdvisor accessible sur chaque nœud
curl http://<IP-manager1>:9090
curl http://<IP-worker-1>:9090
curl http://<IP-worker-2>:9090
```

**Points clés de cette architecture** :
- Le frontend sert de point d'entrée unique grâce au routing mesh
- L'API est isolée du trafic externe car aucun port n'est publié
- Le service discovery DNS permet la communication frontend → API par nom
- Le mode host pour cAdvisor permet au système de monitoring externe d'identifier chaque nœud individuellement

## Conclusion de la partie

Le routage mesh est l'un des atouts majeurs de Docker Swarm : il simplifie considérablement l'exposition des services en rendant chaque nœud du cluster capable de recevoir et router le trafic. Vous avez appris la différence entre le mode ingress (load balancing automatique via IPVS) et le mode host (accès direct au conteneur local), ainsi que les cas d'usage appropriés pour chacun. Vous avez également vu les limites du load balancing niveau 4 intégré et comment le compléter avec un reverse proxy pour des besoins plus avancés. Ces mécanismes réseau, combinés aux réseaux overlay de la partie précédente, vous donnent une maîtrise complète de la connectivité dans un cluster Swarm.
