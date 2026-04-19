# Réseau avancé

## Introduction

Jusqu'à présent, vous avez exposé vos applications avec des
Services de type NodePort : fonctionnel pour du développement, mais
imaginez devoir communiquer à vos utilisateurs une URL du type
`http://192.168.64.5:31245`. Pas très professionnel, n'est-ce pas ?

En production, les utilisateurs accèdent aux applications via des
noms de domaine lisibles, avec du HTTPS, et un seul point d'entrée
qui redirige vers le bon service selon l'URL demandée. C'est comme
l'accueil d'un grand hôtel : un seul hall d'entrée, mais
l'hôtesse vous oriente vers le restaurant, le spa ou la salle de
conférence selon votre demande. Dans Kubernetes, ce rôle est joué
par l'Ingress.

Cette partie vous amène du réseau basique vers une architecture
réseau de niveau production, en revisitant les types de Services et
en découvrant l'Ingress Controller.

### Le modèle réseau de Kubernetes

Avez-vous déjà remarqué que dans Kubernetes, chaque pod possède sa
propre adresse IP ? Ce n'est pas un hasard : c'est un choix de
conception fondamental qui distingue Kubernetes de Docker classique.

Dans Docker, les conteneurs partagent souvent le réseau de l'hôte
ou utilisent un bridge avec du NAT. Kubernetes impose un modèle
plus strict, reposant sur trois règles fondamentales :

1. Chaque pod reçoit une adresse IP unique dans le cluster
2. Tous les pods peuvent communiquer entre eux sans NAT
3. Les agents sur un nœud peuvent communiquer avec tous les pods
   de ce nœud

Ce modèle est rendu possible par le plugin réseau CNI (Container
Network Interface) installé lors de la création du cluster. Si vous
avez suivi le module 9, vous avez installé Calico ou Flannel :
c'est lui qui assure cette magie.

Concrètement, quand un pod sur le nœud `worker-1` veut parler à un
pod sur `worker-2`, le CNI crée les routes nécessaires pour que le
paquet traverse le réseau physique de manière transparente. Le pod
émetteur n'a pas besoin de savoir sur quel nœud se trouve sa
destination.

```mermaid
graph TB
    subgraph "worker-1"
        P1["Pod A<br/>10.244.1.5"]
        P2["Pod B<br/>10.244.1.6"]
    end
    subgraph "worker-2"
        P3["Pod C<br/>10.244.2.3"]
        P4["Pod D<br/>10.244.2.4"]
    end
    subgraph "Réseau CNI (Calico/Flannel)"
        R["Routes inter-nœuds"]
    end
    P1 <--> R
    P2 <--> R
    P3 <--> R
    P4 <--> R
```

> **Point important** : l'adresse IP d'un pod est éphémère. Si le
> pod redémarre, il obtiendra une nouvelle IP. C'est pourquoi on
> ne s'adresse jamais directement à un pod par son IP en
> production : on utilise un Service.

### Les types de Services revisités

Vous connaissez déjà les Services depuis le module 8, mais
prenons le temps de bien comprendre chaque type et son cas
d'usage, car c'est un sujet qui revient systématiquement en
entretien technique.

Pensez aux Services comme à différents niveaux d'accessibilité
dans une entreprise. Le réseau interne (ClusterIP), la ligne
téléphonique directe (NodePort), le numéro vert public
(LoadBalancer), et le transfert d'appel vers un partenaire externe
(ExternalName).

**ClusterIP** : le type par défaut. Le Service reçoit une IP
virtuelle accessible uniquement depuis l'intérieur du cluster.
C'est le choix pour toute communication inter-services.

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
    - port: 80
      targetPort: 3000
```

**NodePort** : expose le Service sur un port statique (30000-32767)
de chaque nœud du cluster. Utile en développement, mais rarement
utilisé en production car les ports sont limités et peu lisibles.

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
    - port: 80
      targetPort: 3000
      nodePort: 30080
```

**LoadBalancer** : provisionne automatiquement un load balancer
externe chez le cloud provider (AWS ELB, GCP LB, Azure LB). En
environnement bare-metal ou Multipass, il nécessite une solution
comme MetalLB pour fonctionner.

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
    - port: 80
      targetPort: 3000
```

**ExternalName** : crée un alias DNS vers un service externe au
cluster. Aucun proxy n'est configuré, c'est un simple
enregistrement CNAME.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.exemple-externe.com
```

Le DNS interne de Kubernetes suit une convention précise. Tout
Service est accessible via :

```
<nom-service>.<namespace>.svc.cluster.local
```

Par exemple, un Service `api-service` dans le namespace `production`
sera joignable à l'adresse
`api-service.production.svc.cluster.local`. Depuis le même
namespace, le raccourci `api-service` suffit.

#### Exercice 1

Vous disposez de trois microservices : un frontend (`front`,
port 8080), une API (`api`, port 3000) et une base de données
(`postgres`, port 5432). Rédigez les manifestes Service pour
chacun, en respectant ces contraintes :

- Le frontend doit être accessible depuis l'extérieur du cluster
  via NodePort sur le port 30080
- L'API doit être accessible uniquement depuis l'intérieur du
  cluster
- PostgreSQL doit être accessible uniquement depuis l'intérieur du
  cluster

##### Correction exercice 1 {collapsible="true"}

Le frontend nécessite un NodePort pour être accessible de
l'extérieur. L'API et PostgreSQL restent en ClusterIP car seuls
d'autres pods du cluster ont besoin d'y accéder.

```yaml
# service-front.yaml
apiVersion: v1
kind: Service
metadata:
  name: front
spec:
  type: NodePort
  selector:
    app: front
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
---
# service-api.yaml
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 3000
---
# service-postgres.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
```

Le frontend accédera à l'API via l'adresse DNS `api` (même
namespace) ou `api.<namespace>.svc.cluster.local`. L'API
accédera à PostgreSQL via `postgres`. Aucun de ces services
internes n'est exposé inutilement à l'extérieur.

### Ingress : le point d'entrée HTTP unifié

Comment faire pour que `monapp.exemple.com/api` arrive sur le
backend et `monapp.exemple.com/` sur le frontend, le tout via un
seul point d'entrée ? C'est exactement le rôle de l'Ingress.

Un Ingress est une ressource Kubernetes qui définit des règles de
routage HTTP et HTTPS. Mais attention : l'Ingress seul ne fait
rien. Il a besoin d'un Ingress Controller, un composant qui lit
ces règles et les applique concrètement. Le plus courant est le
NGINX Ingress Controller.

```mermaid
graph LR
    U["Utilisateur"] -->|"monapp.com/api"| IC
    U -->|"monapp.com/"| IC
    IC["Ingress Controller<br/>(NGINX)"] -->|"/api"| S1["Service API"]
    IC -->|"/"| S2["Service Front"]
    S1 --> P1["Pod API"]
    S1 --> P2["Pod API"]
    S2 --> P3["Pod Front"]
```

**Installation du NGINX Ingress Controller sur Multipass**

L'installation se fait via un manifeste officiel. Exécutez cette
commande depuis votre machine qui a accès au cluster :

```bash
kubectl apply -f \
  https://raw.githubusercontent.com/kubernetes/\
ingress-nginx/controller-v1.11.1/deploy/static/\
provider/baremetal/deploy.yaml
```

Vérifiez que le contrôleur est opérationnel :

```bash
kubectl get pods -n ingress-nginx
```

Vous devez voir un pod `ingress-nginx-controller` en état
`Running`.

> **Note** : sur un cluster Multipass (bare-metal), le contrôleur
> expose le service en NodePort. Récupérez les ports attribués
> avec `kubectl get svc -n ingress-nginx`.

**Écriture d'un manifeste Ingress**

Voici un Ingress qui route le trafic selon le chemin de l'URL :

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: monapp.local
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: front
                port:
                  number: 80
```

Quelques points importants sur ce manifeste :

- `ingressClassName: nginx` lie cet Ingress au contrôleur NGINX
- `host` permet de router selon le nom de domaine (utile quand
  plusieurs applications partagent le même cluster)
- `pathType: Prefix` signifie que `/api` captera aussi `/api/users`
  et `/api/products`
- L'annotation `rewrite-target` réécrit l'URL avant de la
  transmettre au service backend

Pour tester localement, ajoutez l'entrée dans votre fichier
`/etc/hosts` (ou `C:\Windows\System32\drivers\etc\hosts`) :

```
192.168.64.10  monapp.local
```

Remplacez `192.168.64.10` par l'IP de n'importe quel nœud de votre
cluster.

#### Exemple pratique {id="exemple-pratique-ingress"}

Déployons un Ingress complet pour le fil rouge. On suppose que
les Deployments et Services `front` et `api` existent déjà.

Appliquez l'Ingress :

```bash
kubectl apply -f app-ingress.yaml
```

Vérifiez sa création :

```bash
kubectl get ingress
```

```
NAME          CLASS   HOSTS         ADDRESS   PORTS   AGE
app-ingress   nginx   monapp.local            80      5s
```

Récupérez le NodePort du contrôleur :

```bash
kubectl get svc -n ingress-nginx \
  ingress-nginx-controller \
  -o jsonpath='{.spec.ports[0].nodePort}'
```

Testez l'accès :

```bash
# Accès au frontend
curl http://monapp.local:<nodeport>/

# Accès à l'API
curl http://monapp.local:<nodeport>/api
```

#### Exercice 2

Vous devez configurer un Ingress pour deux applications distinctes
hébergées sur le même cluster : un blog accessible via
`blog.formation.local` et un tableau de bord accessible via
`dashboard.formation.local`. Le blog écoute sur le Service
`blog-svc` (port 80) et le dashboard sur `dashboard-svc`
(port 80). Rédigez le manifeste Ingress correspondant.

##### Correction exercice 2 {collapsible="true"}

Ici, le routage se fait par nom d'hôte (host-based routing) plutôt
que par chemin. Chaque domaine pointe vers un Service différent.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-app-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: blog.formation.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: blog-svc
                port:
                  number: 80
    - host: dashboard.formation.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: dashboard-svc
                port:
                  number: 80
```

N'oubliez pas d'ajouter les deux entrées dans `/etc/hosts` :

```
192.168.64.10  blog.formation.local
192.168.64.10  dashboard.formation.local
```

Cette approche est la plus courante en production : chaque
application reçoit son propre sous-domaine plutôt qu'un chemin
sur un domaine partagé.

## Exercice final

Vous travaillez sur un cluster Kubernetes Multipass (3 nœuds). Votre
équipe déploie trois microservices : une application React
(`frontend`, port 80), une API REST Node.js (`backend`, port 3000)
et un service d'authentification (`auth`, port 4000).

Votre mission :

1. Rédigez les trois manifestes Service. Le frontend et le backend
   doivent être accessibles via un Ingress. Le service
   d'authentification n'est utilisé que par le backend en interne.
2. Rédigez le manifeste Ingress pour que :
   - `app.formation.local/` pointe vers le frontend
   - `app.formation.local/api` pointe vers le backend
   - `app.formation.local/auth` pointe vers le service auth
3. Le service auth doit utiliser un nom DNS pleinement qualifié
   (FQDN) pour être résolu depuis un autre namespace.

### Correction exercice final {collapsible="true"}

**Étape 1 : les Services**

Le frontend et le backend sont en ClusterIP car l'Ingress
Controller se chargera de l'exposition externe. Le service auth
reste en ClusterIP pour un usage interne.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: auth
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: auth
  ports:
    - port: 80
      targetPort: 4000
```

**Étape 2 : l'Ingress**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: app.formation.local
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend
                port:
                  number: 80
          - path: /auth
            pathType: Prefix
            backend:
              service:
                name: auth
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

> **Attention à l'ordre** : les chemins les plus spécifiques
> (`/api`, `/auth`) doivent apparaître avant le chemin générique
> (`/`). Le contrôleur NGINX évalue les règles dans l'ordre et le
> chemin `/` capturerait tout si il était placé en premier.

**Étape 3 : le FQDN**

Depuis un autre namespace, le service auth est accessible via :

```
auth.production.svc.cluster.local
```

Par exemple, dans la configuration du backend :

```yaml
env:
  - name: AUTH_SERVICE_URL
    value: "http://auth.production.svc.cluster.local"
```

## Conclusion de la partie

Vous maîtrisez maintenant le modèle réseau de Kubernetes, des
adresses IP de pods jusqu'au routage HTTP avancé via Ingress. Vous
savez choisir le bon type de Service selon le besoin (ClusterIP
pour l'interne, NodePort pour le développement, LoadBalancer pour
le cloud) et configurer un Ingress Controller pour exposer
proprement vos applications derrière des noms de domaine lisibles.
Ces compétences réseau constituent le socle indispensable pour
toute mise en production sérieuse.
