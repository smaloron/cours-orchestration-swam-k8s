# Services et exposition

## Introduction

Vos Deployments maintiennent des Pods en bonne santé, mais un
problème demeure : comment les autres applications ou les
utilisateurs peuvent-ils joindre vos Pods ? Chaque Pod a une
adresse IP, mais cette IP change à chaque fois que le Pod est
recréé. S'appuyer sur l'IP d'un Pod, c'est comme noter le
numéro de téléphone d'un remplaçant temporaire — demain, ce
numéro ne fonctionnera plus.

Imaginez un standard téléphonique dans une entreprise. Peu
importe quel employé décroche, vous composez toujours le même
numéro : celui du standard. Le **Service** Kubernetes joue
exactement ce rôle. Il offre une adresse stable (IP et nom
DNS) devant un groupe de Pods, et répartit le trafic entre eux.

Dans cette partie, nous allons créer des Services, comprendre
les différents types disponibles, et faire communiquer nos
applications entre elles grâce au DNS interne du cluster.

### ClusterIP : le service interne par défaut

Comment une API peut-elle contacter une base de données dans le
cluster sans connaître l'IP exacte du Pod qui l'héberge ? C'est
le problème que résout le Service de type **ClusterIP**.

Un Service ClusterIP crée une adresse IP virtuelle stable,
accessible uniquement depuis l'intérieur du cluster. Quand un
Pod envoie une requête à cette adresse, le Service la redirige
vers l'un des Pods correspondant à son sélecteur, en répartissant
la charge.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678
```

<deflist>
<def title="selector">
Les labels qui identifient les Pods cibles. Le Service
redirige le trafic vers tous les Pods dont les labels
correspondent. C'est le même mécanisme que le
<code>matchLabels</code> du Deployment.
</def>
<def title="port">
Le port sur lequel le Service écoute. C'est le port que les
autres applications utiliseront pour joindre le Service.
</def>
<def title="targetPort">
Le port du conteneur dans le Pod cible. Le Service fait la
traduction : il reçoit sur <code>port</code> et redirige
vers <code>targetPort</code>.
</def>
</deflist>

```mermaid
graph TB
    CLIENT["Pod client"]
    SVC["Service api-service<br/>ClusterIP: 10.96.x.x<br/>Port: 80"]
    P1["Pod API 1<br/>Port: 5678"]
    P2["Pod API 2<br/>Port: 5678"]
    P3["Pod API 3<br/>Port: 5678"]
    CLIENT -->|"port 80"| SVC
    SVC -->|"targetPort 5678"| P1
    SVC -->|"targetPort 5678"| P2
    SVC -->|"targetPort 5678"| P3
```

#### Exemple pratique {id="exemple-clusterip"}

Créons un Deployment et son Service ClusterIP :

```bash
# Déployer l'API (si pas encore fait)
kubectl apply -f deployment-api.yaml

# Créer le Service
kubectl apply -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678
EOF

# Vérifier le Service
kubectl get services
# NAME          TYPE        CLUSTER-IP    PORT(S)
# api-service   ClusterIP   10.96.45.12   80/TCP
# kubernetes    ClusterIP   10.96.0.1     443/TCP

# Voir les Pods ciblés (endpoints)
kubectl get endpoints api-service
# NAME          ENDPOINTS
# api-service   10.1.0.5:5678,10.1.0.6:5678,...
```

Le Service `api-service` a reçu une ClusterIP stable
(ici `10.96.45.12`). Les endpoints montrent les IPs réelles
des Pods ciblés par le sélecteur `app: api`.

### NodePort : exposer un service sur un port du nœud

Le ClusterIP est accessible uniquement depuis l'intérieur du
cluster. Pour accéder à votre application depuis votre machine
hôte (votre navigateur, par exemple), vous avez besoin d'un
Service de type **NodePort**.

Un NodePort ouvre un port sur chaque nœud du cluster (dans la
plage 30000-32767 par défaut) et redirige le trafic vers le
Service, qui le redirige vers les Pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-nodeport
spec:
  type: NodePort
  selector:
    app: api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678
      nodePort: 30080
```

<deflist>
<def title="nodePort">
Le port ouvert sur le nœud. Facultatif : si omis, Kubernetes
en attribue un automatiquement dans la plage 30000-32767.
Avec Docker Desktop, vous accédez au service via
<code>localhost:30080</code>.
</def>
</deflist>

```mermaid
graph TB
    USER["Navigateur<br/>localhost:30080"]
    NODE["Nœud docker-desktop<br/>NodePort: 30080"]
    SVC["Service api-nodeport<br/>ClusterIP + port 80"]
    P1["Pod API 1"]
    P2["Pod API 2"]
    P3["Pod API 3"]
    USER --> NODE
    NODE --> SVC
    SVC --> P1
    SVC --> P2
    SVC --> P3
```

```bash
# Créer le Service NodePort
kubectl apply -f service-nodeport.yaml

# Vérifier
kubectl get services
# NAME           TYPE       CLUSTER-IP    PORT(S)
# api-nodeport   NodePort   10.96.78.34   80:30080/TCP

# Accéder depuis le navigateur
# http://localhost:30080
```

<note>
Un Service NodePort crée automatiquement un ClusterIP
en interne. Il est donc aussi accessible depuis l'intérieur
du cluster via son ClusterIP, en plus d'être accessible
depuis l'extérieur via le NodePort.
</note>

#### Exercice 5

Créez un Deployment `web-front` avec l'image
`nginx:1.27-alpine` et 2 réplicas, puis exposez-le via un
Service NodePort sur le port 30088. Vérifiez que la page
Nginx est accessible dans votre navigateur à
`http://localhost:30088`.

##### Correction exercice 5 {collapsible="true"}

Fichier `front-deploy-svc.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-front
spec:
  replicas: 2
  selector:
    matchLabels:
      app: front
  template:
    metadata:
      labels:
        app: front
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: front-nodeport
spec:
  type: NodePort
  selector:
    app: front
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30088
```

```bash
kubectl apply -f front-deploy-svc.yaml
kubectl get svc front-nodeport
# TYPE: NodePort, PORT(S): 80:30088/TCP

# Navigateur : http://localhost:30088
# → Page d'accueil Nginx
```

### Le type LoadBalancer

Le type **LoadBalancer** est conçu pour les environnements
cloud (AWS, GCP, Azure). Il provisionne automatiquement un
load balancer externe fourni par le fournisseur cloud et lui
attribue une IP publique.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-lb
spec:
  type: LoadBalancer
  selector:
    app: api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678
```

Sur Docker Desktop, un Service LoadBalancer fonctionne comme
un NodePort amélioré : Docker Desktop simule un load balancer
et rend le service accessible sur `localhost` au port spécifié.

```bash
kubectl apply -f service-lb.yaml
kubectl get svc api-lb
# NAME     TYPE           CLUSTER-IP    EXTERNAL-IP
# api-lb   LoadBalancer   10.96.x.x     localhost

# Accessible sur http://localhost:80
```

<tip>
En production cloud, le LoadBalancer est le type de Service
le plus courant pour exposer des applications aux utilisateurs
finaux. Sur un cluster local ou bare-metal, on utilise
généralement NodePort ou un Ingress Controller (que nous
verrons dans un module ultérieur).
</tip>

### DNS interne : la communication entre services

Comment le frontend sait-il où trouver l'API ? Pas en codant
une adresse IP en dur — ce serait fragile. Kubernetes fournit
un **service de découverte DNS** intégré grâce à CoreDNS.

Chaque Service créé dans le cluster reçoit automatiquement une
entrée DNS au format :

```text
<nom-service>.<namespace>.svc.cluster.local
```

Par exemple, le Service `api-service` dans le namespace
`default` est accessible via :

```text
api-service.default.svc.cluster.local
```

Et pour les Pods du même namespace, le raccourci fonctionne :

```text
api-service
```

```mermaid
graph LR
    FRONT["Pod Frontend"]
    DNS["CoreDNS"]
    SVC["Service api-service"]
    API["Pods API"]
    FRONT -->|"résolution DNS :<br/>api-service"| DNS
    DNS -->|"10.96.45.12"| FRONT
    FRONT -->|"requête HTTP"| SVC
    SVC -->|"load balance"| API
```

#### Exemple pratique {id="exemple-dns-interne"}

Vérifions la résolution DNS depuis un Pod de test :

```bash
# Lancer un pod temporaire avec les outils
# réseau
kubectl run dns-test \
  --image=busybox:1.36 \
  --rm -it \
  --restart=Never \
  -- /bin/sh

# Dans le shell du pod :
# Résolution DNS complète
nslookup api-service.default.svc.cluster.local
# Address: 10.96.45.12

# Raccourci (même namespace)
nslookup api-service
# Address: 10.96.45.12

# Appel HTTP
wget -qO- http://api-service
# "API v1"

# Quitter le pod
exit
```

Ce mécanisme est fondamental : dans vos configurations
applicatives, vous n'utilisez jamais d'adresses IP. Vous
utilisez les noms de Services. Par exemple, une variable
d'environnement comme `DATABASE_URL=postgresql://db-service:5432/mydb`
pointera vers le Service `db-service`, quelle que soit l'IP
réelle du Pod PostgreSQL.

#### Exercice 6

Mettez en place la communication entre le frontend et l'API :

1. Déployez un Deployment `api-backend` avec l'image
   `hashicorp/http-echo:0.2.3` (argument `-text="Hello
   from backend"`, port 5678, 2 réplicas)
2. Créez un Service ClusterIP nommé `api-backend` pour ce
   Deployment (port 80 → targetPort 5678)
3. Lancez un Pod temporaire `busybox` et vérifiez que vous
   pouvez joindre le backend via son nom DNS `api-backend`

##### Correction exercice 6 {collapsible="true"}

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:0.2.3
          args:
            - "-text=Hello from backend"
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: api-backend
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678
```

```bash
# Déployer
kubectl apply -f backend.yaml

# Vérifier le Service
kubectl get svc api-backend

# Tester la résolution DNS
kubectl run dns-test \
  --image=busybox:1.36 \
  --rm -it \
  --restart=Never \
  -- /bin/sh

# Dans le pod :
wget -qO- http://api-backend
# Hello from backend

nslookup api-backend
# Address: 10.96.x.x

exit
```

**Point clé** : le nom du Service (`api-backend`) sert
directement de nom d'hôte DNS dans le cluster. C'est ce nom
que vous configurez dans vos variables d'environnement
applicatives.

## Exercice final

Déployez l'architecture front + API du projet fil rouge avec
la communication entre les deux :

1. Déployez un Deployment `filrouge-api` (image
   `hashicorp/http-echo:0.2.3`, argument `-text="Fil Rouge API
   v1"`, port 5678, 3 réplicas) avec un Service ClusterIP
   nommé `filrouge-api` (port 80)
2. Déployez un Deployment `filrouge-front` (image
   `nginx:1.27-alpine`, port 80, 2 réplicas) avec un Service
   NodePort nommé `filrouge-front` (nodePort 30090)
3. Vérifiez que le frontend est accessible depuis votre
   navigateur sur `http://localhost:30090`
4. Depuis un Pod temporaire, vérifiez que le DNS
   `filrouge-api` résout correctement et retourne la réponse
   de l'API
5. Listez tous les Services et endpoints pour vérifier
   l'ensemble

### Correction exercice final {collapsible="true"}

Fichier `filrouge-front-api.yaml` :

```yaml
# --- API ---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: filrouge-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: filrouge-api
  template:
    metadata:
      labels:
        app: filrouge-api
    spec:
      containers:
        - name: api
          image: hashicorp/http-echo:0.2.3
          args:
            - "-text=Fil Rouge API v1"
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: filrouge-api
spec:
  type: ClusterIP
  selector:
    app: filrouge-api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678
---
# --- FRONTEND ---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: filrouge-front
spec:
  replicas: 2
  selector:
    matchLabels:
      app: filrouge-front
  template:
    metadata:
      labels:
        app: filrouge-front
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: filrouge-front
spec:
  type: NodePort
  selector:
    app: filrouge-front
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30090
```

Commandes de vérification :

```bash
# Déployer tout
kubectl apply -f filrouge-front-api.yaml

# 3. Vérifier le frontend
# Navigateur : http://localhost:30090
# → Page Nginx

# 4. Tester le DNS de l'API
kubectl run test-dns \
  --image=busybox:1.36 \
  --rm -it \
  --restart=Never \
  -- /bin/sh

# Dans le pod :
wget -qO- http://filrouge-api
# Fil Rouge API v1
exit

# 5. Lister les Services et endpoints
kubectl get svc
# NAME             TYPE        CLUSTER-IP    PORT(S)
# filrouge-api     ClusterIP   10.96.x.x     80/TCP
# filrouge-front   NodePort    10.96.x.x     80:30090/TCP

kubectl get endpoints
# NAME             ENDPOINTS
# filrouge-api     10.1.0.x:5678,10.1.0.x:5678,...
# filrouge-front   10.1.0.x:80,10.1.0.x:80
```

**Architecture déployée** :

```mermaid
graph TB
    USER["Navigateur<br/>localhost:30090"]
    SVC_F["Service filrouge-front<br/>NodePort 30090"]
    SVC_A["Service filrouge-api<br/>ClusterIP"]
    F1["Pod Front 1"]
    F2["Pod Front 2"]
    A1["Pod API 1"]
    A2["Pod API 2"]
    A3["Pod API 3"]
    USER --> SVC_F
    SVC_F --> F1
    SVC_F --> F2
    F1 -.->|"DNS: filrouge-api"| SVC_A
    F2 -.->|"DNS: filrouge-api"| SVC_A
    SVC_A --> A1
    SVC_A --> A2
    SVC_A --> A3
```

**Points clés** :

- Le frontend est exposé en NodePort (accessible depuis
  l'extérieur), tandis que l'API reste en ClusterIP (accessible
  uniquement depuis le cluster).
- En production, le frontend serait configuré pour appeler
  l'API via le nom DNS `filrouge-api` (variable d'environnement
  ou configuration nginx reverse proxy).
- Les endpoints confirment que les Services ont bien découvert
  les Pods correspondants grâce aux labels.

## Conclusion de la partie

Vous maîtrisez maintenant les trois types de Services
essentiels : ClusterIP pour la communication interne, NodePort
pour l'accès externe en développement, et LoadBalancer pour
les environnements cloud. Plus important encore, vous comprenez
le DNS interne du cluster, qui permet à vos applications de
communiquer entre elles par nom plutôt que par adresse IP.
Cette abstraction est au cœur de l'architecture microservices
sur Kubernetes. Dans la prochaine partie, nous organiserons
nos ressources avec les Namespaces.
