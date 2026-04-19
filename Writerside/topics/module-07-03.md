# Objets fondamentaux de Kubernetes

## Introduction

Vous connaissez maintenant les composants internes du cluster. Mais
au quotidien, en tant que développeur, vous n'interagissez pas
directement avec le kube-scheduler ou le controller-manager. Vous
travaillez avec des objets : des ressources déclaratives qui
décrivent ce que vous voulez obtenir. Kubernetes se charge du
comment.

Pensez à un restaurant. Vous ne dites pas au chef "prenez une
poêle, faites chauffer de l'huile à 180 °C, saisissez le filet
pendant 3 minutes de chaque côté". Vous commandez simplement "un
filet de boeuf à point". La commande est l'objet déclaratif, le
chef et sa brigade sont le cluster qui exécute. Si le premier filet
tombe par terre, le chef en refait un sans que vous ayez besoin de
renouveler votre commande. C'est exactement le fonctionnement de
Kubernetes : vous déclarez l'état désiré, le cluster le maintient.

Cette partie vous présente les six objets que vous utiliserez le
plus souvent. Comprendre leur rôle et leurs relations est essentiel
avant de commencer à écrire des manifestes YAML.

### Le Pod : l'unité fondamentale

Pourquoi Kubernetes n'a-t-il pas choisi le conteneur comme unité de
base ? Parce que certaines applications ont besoin de conteneurs qui
fonctionnent ensemble, qui partagent le même réseau et le même
espace de stockage. C'est de cette nécessité qu'est né le Pod.

Un Pod est la plus petite unité déployable dans Kubernetes. Il
encapsule un ou plusieurs conteneurs qui partagent le même espace
réseau (même adresse IP, mêmes ports) et les mêmes volumes. Les
conteneurs d'un même Pod sont toujours co-localisés sur le même
nœud et démarrés ou arrêtés ensemble.

Dans la grande majorité des cas, un Pod contient un seul conteneur.
Le pattern multi-conteneurs est réservé à des cas spécifiques :
un conteneur "sidecar" qui collecte les logs, un proxy local, ou
un conteneur d'initialisation qui prépare des données avant le
démarrage du conteneur principal.

> **Parallèle Swarm** : Dans Docker Swarm, l'unité de base est la
> "task" (tâche), qui correspond à un conteneur unique. Kubernetes
> ajoute une couche d'abstraction avec le Pod, permettant de
> grouper des conteneurs liés.

```mermaid
graph TB
    subgraph "Pod (IP unique : 10.244.1.5)"
        C1["Conteneur principal<br/>(app Node.js)<br/>port 3000"]
        C2["Sidecar<br/>(collecteur de logs)<br/>port 9100"]
        VOL["Volume partagé<br/>/var/log/app"]
    end

    C1 --> VOL
    C2 --> VOL
```

Un Pod est éphémère par nature. Il peut être supprimé, redémarré
ou déplacé sur un autre nœud à tout moment. C'est pourquoi on ne
déploie presque jamais un Pod directement — on utilise des
contrôleurs de plus haut niveau (Deployment, StatefulSet) qui
gèrent le cycle de vie des Pods pour vous.

Chaque Pod reçoit sa propre adresse IP au sein du cluster. Deux
conteneurs dans le même Pod communiquent via `localhost`. Deux Pods
différents communiquent via leurs adresses IP respectives, quel que
soit le nœud sur lequel ils s'exécutent.

#### Exemple pratique {id="exemple-pod"}

Voici la définition YAML minimale d'un Pod exécutant un conteneur
Nginx :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mon-nginx
  labels:
    app: nginx
    env: dev
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Décortiquons la structure :

- `apiVersion: v1` — la version de l'API Kubernetes pour cet objet
- `kind: Pod` — le type d'objet que l'on crée
- `metadata` — les informations d'identification : nom et labels
- `spec` — la spécification technique : quels conteneurs, quelles
  images, quels ports

Les labels (`app: nginx`, `env: dev`) sont des paires clé-valeur
libres que vous définissez. Ils n'ont pas de signification
technique pour Kubernetes, mais ils sont essentiels pour
l'organisation : les Services et les ReplicaSets utilisent les
labels pour cibler les Pods qu'ils gèrent.

#### Exercice 1

Écrivez un manifeste YAML pour un Pod nommé `api-fil-rouge`
contenant un unique conteneur basé sur l'image `node:20-alpine`,
exposant le port 3000. Ajoutez-lui deux labels : `app: api` et
`project: fil-rouge`.

##### Correction exercice 1 {collapsible="true"}

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-fil-rouge
  labels:
    app: api
    project: fil-rouge
spec:
  containers:
    - name: api
      image: node:20-alpine
      ports:
        - containerPort: 3000
```

Les points importants :

- Le `name` dans `metadata` identifie le Pod dans le cluster (doit
  être unique au sein du namespace)
- Le `name` dans `containers` identifie le conteneur au sein du Pod
  (utile quand il y en a plusieurs)
- `containerPort` est informatif : il documente le port exposé par
  le conteneur, mais ne crée pas de règle réseau à lui seul
- Les labels sont libres, mais il est recommandé de suivre des
  conventions de nommage cohérentes dans votre projet

### Le ReplicaSet : garantir le nombre

Que se passe-t-il quand le nœud qui héberge votre Pod unique tombe
en panne ? Votre application est indisponible. C'est exactement ce
qu'un ReplicaSet résout.

Un ReplicaSet garantit qu'un nombre spécifié de réplicas d'un Pod
est en cours d'exécution à tout moment. Si un Pod meurt, le
ReplicaSet en crée un nouveau. S'il y a trop de Pods, il en
supprime. C'est une boucle de réconciliation permanente entre
l'état désiré (le nombre de réplicas souhaité) et l'état réel (le
nombre de Pods effectivement en cours d'exécution).

> **Parallèle Swarm** : Le ReplicaSet est l'équivalent du mécanisme
> de réplicas que vous configuriez avec `docker service create
> --replicas 3` ou dans la section `deploy.replicas` du fichier
> Compose. La différence est que dans Kubernetes, c'est un objet
> distinct et explicite.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: api-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: mon-api:1.0
          ports:
            - containerPort: 3000
```

Notez la structure en deux parties dans `spec` :

- `selector.matchLabels` : les labels que le ReplicaSet utilise
  pour identifier "ses" Pods. Il ne gère que les Pods qui portent
  ces labels.
- `template` : le modèle (la "moule") utilisé pour créer de
  nouveaux Pods. Ce template contient lui-même une section
  `metadata.labels` qui doit correspondre au selector.

En pratique, vous créerez rarement un ReplicaSet directement. Vous
utiliserez un Deployment, qui est une couche d'abstraction
au-dessus du ReplicaSet. Mais comprendre le ReplicaSet est
important car il est le mécanisme sous-jacent qui assure la
réplication.

### Le Deployment : le pilote automatique

Comment mettre à jour votre application sans interruption de
service ? Comment revenir à la version précédente si la nouvelle
version pose problème ? C'est le rôle du Deployment.

Un Deployment est l'objet le plus utilisé de Kubernetes. Il gère un
ou plusieurs ReplicaSets et orchestre les mises à jour de manière
contrôlée. Quand vous modifiez l'image d'un Deployment, il crée un
nouveau ReplicaSet, monte progressivement les nouveaux Pods et
réduit les anciens — c'est le rolling update.

> **Parallèle Swarm** : Le Deployment combine ce que faisaient
> `docker service create`, `docker service update` et
> `docker service rollback` dans Swarm. Les paramètres
> `--update-parallelism` et `--update-delay` trouvent leur
> équivalent dans la stratégie de mise à jour du Deployment.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: mon-api:1.0
          ports:
            - containerPort: 3000
```

La section `strategy` contrôle le comportement lors des mises à
jour :

- `maxSurge: 1` — au maximum 1 Pod supplémentaire au-delà du
  nombre de réplicas souhaité pendant la mise à jour
- `maxUnavailable: 0` — aucun Pod ne peut être indisponible
  pendant la mise à jour (zéro downtime)

Avec ces paramètres, Kubernetes crée d'abord un nouveau Pod (v2),
attend qu'il soit prêt, puis supprime un ancien Pod (v1), et ainsi
de suite jusqu'à ce que tous les Pods soient en v2.

```mermaid
sequenceDiagram
    participant D as Deployment
    participant RS1 as ReplicaSet v1
    participant RS2 as ReplicaSet v2

    Note over D: Image mise à jour v1 → v2
    D->>RS2: Création (0 réplicas)
    RS2->>RS2: Scale up → 1 pod v2
    Note over RS2: Pod v2 Ready
    RS1->>RS1: Scale down → 2 pods v1
    RS2->>RS2: Scale up → 2 pods v2
    Note over RS2: Pod v2 Ready
    RS1->>RS1: Scale down → 1 pod v1
    RS2->>RS2: Scale up → 3 pods v2
    Note over RS2: Pod v2 Ready
    RS1->>RS1: Scale down → 0 pods v1
    Note over D: Mise à jour terminée
```

Le Deployment conserve l'historique des ReplicaSets précédents, ce
qui permet un rollback instantané en cas de problème.

#### Exercice 2

Expliquez en vos propres mots la relation hiérarchique entre
Deployment, ReplicaSet et Pod. Pourquoi Kubernetes a-t-il créé
trois niveaux d'abstraction au lieu d'un seul objet qui ferait
tout ?

##### Correction exercice 2 {collapsible="true"}

La relation est une hiérarchie de responsabilités :

- Le **Pod** gère l'exécution : quels conteneurs lancer, avec
  quels volumes et quels ports.
- Le **ReplicaSet** gère le nombre : combien de copies de ce Pod
  doivent tourner. Il crée ou supprime des Pods pour maintenir le
  compte exact.
- Le **Deployment** gère les transitions : comment passer d'une
  version à une autre (rolling update), comment revenir en arrière
  (rollback), quelle stratégie adopter.

Kubernetes a séparé ces responsabilités pour deux raisons :

1. **Le principe de responsabilité unique** : chaque objet fait une
   chose et la fait bien. Le ReplicaSet ne sait pas gérer les mises
   à jour ; le Deployment ne sait pas lancer de conteneurs. Cette
   séparation rend le système plus simple à comprendre et à
   déboguer.

2. **La flexibilité** : d'autres types de contrôleurs (StatefulSet,
   DaemonSet, Job) gèrent des Pods avec des comportements
   différents sans dupliquer la logique de base. Si tout était dans
   un seul objet monolithique, il serait impossible de gérer la
   diversité des cas d'usage.

### Le Service : l'adresse stable

Les Pods sont éphémères. Ils naissent, meurent et changent
d'adresse IP en permanence. Comment un frontend peut-il contacter
un backend dont l'IP change à chaque redémarrage ? C'est le
problème que résout le Service.

Un Service est une abstraction réseau qui fournit une adresse IP
stable et un nom DNS devant un ensemble de Pods. Il agit comme un
load balancer interne. Les Pods cibles sont identifiés par un
sélecteur de labels.

> **Parallèle Swarm** : Le Service Kubernetes remplit un rôle
> similaire au service Swarm avec sa VIP (Virtual IP) et le DNS
> intégré. Dans Swarm, vous accédiez à un service par son nom
> (`api`, `postgres`) ; dans Kubernetes, vous utilisez le nom du
> Service de la même manière, avec une notation DNS plus complète :
> `api.default.svc.cluster.local`.

Il existe quatre types de Services :

| Type          | Accès                   | Cas d'usage              |
|---------------|-------------------------|--------------------------|
| ClusterIP     | Interne au cluster      | Communication inter-pods |
| NodePort      | IP du nœud + port fixe  | Développement, tests     |
| LoadBalancer  | IP externe (cloud)      | Production cloud         |
| ExternalName  | Alias DNS externe       | Service externe          |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
  type: ClusterIP
```

Ce Service crée un point d'accès interne nommé `api-service`. Tout
Pod dans le cluster peut contacter l'API via
`http://api-service:80`. Kubernetes route automatiquement le trafic
vers l'un des Pods qui portent le label `app: api`, sur leur port
3000.

```mermaid
graph TB
    FRONT["Pod Frontend<br/>accède à api-service:80"]
    
    SVC["Service api-service<br/>ClusterIP: 10.96.45.12<br/>port: 80"]
    
    P1["Pod API #1<br/>10.244.1.5:3000"]
    P2["Pod API #2<br/>10.244.2.8:3000"]
    P3["Pod API #3<br/>10.244.1.9:3000"]
    
    FRONT --> SVC
    SVC --> P1
    SVC --> P2
    SVC --> P3
```

Le champ `port` est le port exposé par le Service (celui que les
clients utilisent). Le champ `targetPort` est le port sur lequel
les conteneurs cibles écoutent. Les deux peuvent être différents,
ce qui permet de découpler l'interface externe de l'implémentation
interne.

#### Exemple pratique {id="exemple-service-dns"}

Dans Kubernetes, chaque Service reçoit automatiquement une entrée
DNS au format suivant :

```
<nom-du-service>.<namespace>.svc.cluster.local
```

Depuis un Pod du même namespace, vous pouvez utiliser le nom court.
Depuis un autre namespace, utilisez le nom complet :

```bash
# Depuis le même namespace (default)
curl http://api-service:80

# Depuis un namespace différent
curl http://api-service.default.svc.cluster.local:80
```

C'est cette résolution DNS qui permet à vos micro-services de
communiquer sans connaître les adresses IP réelles des Pods.

### Le Namespace : l'isolation logique

Quand plusieurs équipes partagent le même cluster, comment éviter
les conflits de noms ? Comment limiter les ressources consommées
par chaque projet ? Comment appliquer des politiques de sécurité
différentes selon l'environnement ? Les Namespaces répondent à ces
questions.

Un Namespace est un espace de noms virtuel qui isole logiquement
les ressources. Deux Deployments portant le même nom peuvent
coexister dans deux Namespaces différents. Les quotas de ressources
et les politiques RBAC s'appliquent au niveau du Namespace.

> **Parallèle Swarm** : Docker Swarm n'a pas d'équivalent direct
> aux Namespaces. L'isolation se fait plutôt par stack ou par
> réseau overlay, mais sans la granularité des Namespaces
> Kubernetes (quotas, RBAC par namespace).

Kubernetes crée automatiquement plusieurs Namespaces :

- `default` — le namespace utilisé quand vous n'en spécifiez aucun
- `kube-system` — les composants internes du cluster (apiserver,
  CoreDNS, kube-proxy)
- `kube-public` — ressources accessibles publiquement (rarement
  utilisé)
- `kube-node-lease` — baux de nœuds (mécanisme de heartbeat)

En tant que développeur, vous créerez typiquement des Namespaces
pour séparer vos environnements :

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

#### Exercice 3

Votre application fil rouge sera composée de quatre composants :
un frontend React, une API Node.js, une base PostgreSQL et un cache
Redis. Listez les objets Kubernetes (Deployments et Services) que
vous devrez créer pour déployer cette application, en précisant le
type de Service adapté pour chacun.

##### Correction exercice 3 {collapsible="true"}

Pour l'application fil rouge, voici les objets nécessaires :

**Deployments (4)** :

| Deployment    | Image             | Réplicas | Justification      |
|---------------|-------------------|----------|---------------------|
| front         | front:1.0         | 2        | Haute disponibilité |
| api           | api:1.0           | 3        | Charge + HA         |
| postgresql    | postgres:16       | 1        | Stateful (simple)   |
| redis         | redis:7-alpine    | 1        | Cache unique        |

Note : en production, PostgreSQL serait mieux géré par un
StatefulSet, que nous verrons au Module 10. Pour l'instant, un
Deployment suffit pour comprendre les concepts.

**Services (4)** :

| Service          | Type        | port | targetPort | Justification                           |
|------------------|-------------|------|------------|-----------------------------------------|
| front-service    | NodePort    | 80   | 3000       | Accessible depuis l'extérieur           |
| api-service      | ClusterIP   | 80   | 3000       | Interne, exposé via Ingress plus tard   |
| postgres-service | ClusterIP   | 5432 | 5432       | Interne, accès réservé à l'API          |
| redis-service    | ClusterIP   | 6379 | 6379       | Interne, accès réservé à l'API          |

Les Services de type ClusterIP sont suffisants pour les composants
internes (API, BDD, cache). Le frontend est exposé en NodePort pour
le développement ; en production, on utiliserait un Ingress ou un
LoadBalancer.

### Labels et selectors : le ciment de l'architecture

Comment un Service sait-il vers quels Pods envoyer le trafic ?
Comment un ReplicaSet sait-il quels Pods lui "appartiennent" ?
La réponse est le mécanisme de labels et selectors, le système de
filtrage transversal de Kubernetes.

Les labels sont des paires clé-valeur attachées à n'importe quel
objet Kubernetes. Les selectors sont des requêtes qui filtrent les
objets selon leurs labels. Ce mécanisme découple les objets entre
eux : un Service ne connaît pas les Pods par leur nom, mais par
leurs labels. Si un Pod porte les bons labels, il est
automatiquement inclus dans le Service.

```yaml
# Un Deployment qui crée des Pods avec le label app: api
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  selector:
    matchLabels:
      app: api         # <-- selector
  template:
    metadata:
      labels:
        app: api       # <-- labels des Pods créés
# ...

---
# Un Service qui cible les Pods avec le label app: api
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api           # <-- même label que les Pods
  ports:
    - port: 80
      targetPort: 3000
```

Ce couplage par labels est extrêmement flexible. Vous pouvez
ajouter ou retirer un Pod d'un Service simplement en modifiant ses
labels — sans toucher ni au Service ni au Deployment.

```mermaid
graph TB
    SVC["Service<br/>selector: app=api"]
    
    P1["Pod 1<br/>labels: app=api, version=v1"]
    P2["Pod 2<br/>labels: app=api, version=v1"]
    P3["Pod 3<br/>labels: app=api, version=v2"]
    P4["Pod 4<br/>labels: app=front"]
    
    SVC --> P1
    SVC --> P2
    SVC --> P3
    SVC -. "Non sélectionné<br/>(label différent)" .-> P4
```

Les bonnes pratiques recommandent d'utiliser des labels
standardisés pour identifier vos ressources :

- `app` — le nom de l'application (api, front, postgres)
- `version` — la version déployée (v1.0, v2.3)
- `env` — l'environnement (dev, staging, production)
- `project` — le projet d'appartenance (fil-rouge)

## Exercice final

Écrivez les manifestes YAML complets (Deployments et Services) pour
déployer une version simplifiée de l'application fil rouge composée
de deux composants : une API Node.js (3 réplicas, image
`api:1.0`, port 3000) et une base PostgreSQL (1 réplica, image
`postgres:16`, port 5432). L'API doit être accessible en
NodePort (port 30080). PostgreSQL doit être accessible uniquement
en interne. Utilisez des labels cohérents et assurez-vous que les
selectors des Services correspondent aux labels des Pods.

### Correction exercice final {collapsible="true"}

Voici les quatre manifestes nécessaires. Ils peuvent être placés
dans un seul fichier YAML, séparés par `---`, ou dans des fichiers
distincts.

**Deployment de l'API :**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels:
    app: api
    project: fil-rouge
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
        project: fil-rouge
    spec:
      containers:
        - name: api
          image: api:1.0
          ports:
            - containerPort: 3000
```

**Service de l'API (NodePort) :**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
  labels:
    app: api
    project: fil-rouge
spec:
  type: NodePort
  selector:
    app: api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
      nodePort: 30080
```

**Deployment de PostgreSQL :**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  labels:
    app: postgres
    project: fil-rouge
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
        project: fil-rouge
    spec:
      containers:
        - name: postgres
          image: postgres:16
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              value: "changeme"
```

**Service de PostgreSQL (ClusterIP) :**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
  labels:
    app: postgres
    project: fil-rouge
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
    - protocol: TCP
      port: 5432
      targetPort: 5432
```

**Points importants :**

- Les labels dans `selector.matchLabels` du Deployment doivent
  correspondre exactement aux labels dans `template.metadata.labels`
- Les labels dans `spec.selector` du Service doivent correspondre
  aux labels des Pods (pas du Deployment lui-même)
- Le `nodePort: 30080` doit être compris entre 30000 et 32767
  (plage par défaut de Kubernetes)
- Le mot de passe PostgreSQL est défini en clair ici pour la
  simplicité de l'exercice ; en production, on utiliserait un
  Secret (que nous verrons au Module 11)
- L'API peut contacter PostgreSQL via `postgres-service:5432`
  grâce à la résolution DNS interne

## Conclusion de la partie

Vous maîtrisez maintenant les six objets fondamentaux de
Kubernetes : le Pod (unité d'exécution), le ReplicaSet (garantie
de nombre), le Deployment (gestion des mises à jour), le Service
(adresse réseau stable), le Namespace (isolation logique) et le
mécanisme de labels et selectors qui relie le tout.

Ces objets forment un vocabulaire que vous utiliserez chaque jour.
La partie suivante vous montrera comment interagir concrètement
avec le cluster en utilisant `kubectl` et des manifestes YAML.
