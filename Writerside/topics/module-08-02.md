# Déploiement d'un premier Pod

## Introduction

Vous avez un cluster Kubernetes opérationnel. Il attend
patiemment vos instructions. Mais par où commencer ? Dans
Docker, vous lanciez un conteneur avec `docker run`. Dans
Kubernetes, l'unité de base n'est pas le conteneur — c'est
le **Pod**.

Imaginez un appartement dans un immeuble. Le conteneur, c'est
une personne qui vit dans cet appartement. Le Pod, c'est
l'appartement lui-même : il peut héberger une personne seule
(un conteneur) ou un couple de colocataires (plusieurs
conteneurs) qui partagent le même espace — la même adresse IP,
les mêmes volumes. Dans la grande majorité des cas, un Pod
contient un seul conteneur, mais cette capacité de colocation
est précieuse dans certains scénarios avancés.

Dans cette partie, nous allons écrire notre premier manifeste
YAML, déployer un Pod, l'inspecter sous toutes les coutures,
et y accéder depuis notre navigateur.

### Le manifeste YAML : la carte d'identité de vos objets

Avez-vous déjà rempli un formulaire administratif très détaillé ?
Nom, prénom, adresse, profession... Un manifeste Kubernetes, c'est
exactement cela : un document qui décrit précisément ce que vous
voulez créer. La différence, c'est que vous le rédigez en YAML
et que Kubernetes s'occupe de tout le reste.

En Docker, vous donniez des instructions impératives :
"Lance ce conteneur avec cette image, sur ce port". En Kubernetes,
vous adoptez une approche **déclarative** : "Voici ce que je veux
obtenir. Débrouille-toi pour que ça existe."

Cette différence est fondamentale. Avec l'approche déclarative,
Kubernetes compare en permanence l'état actuel du cluster avec
l'état désiré décrit dans vos manifestes, et agit pour combler
l'écart. Si un Pod tombe, Kubernetes le détecte et en recrée un.
Vous n'avez pas besoin de surveiller ni d'intervenir.

Tout manifeste Kubernetes suit la même structure de base :

```yaml
apiVersion: v1          # Version de l'API
kind: Pod               # Type d'objet
metadata:               # Métadonnées (nom, labels)
  name: mon-pod
  labels:
    app: mon-app
spec:                   # Spécification (ce qu'on veut)
  containers:
    - name: mon-conteneur
      image: nginx:1.27
```

<deflist>
<def title="apiVersion">
La version de l'API Kubernetes à utiliser pour cet objet.
Pour un Pod, c'est <code>v1</code>. Pour un Deployment,
ce sera <code>apps/v1</code>. Cette information indique à
Kubernetes quel schéma de validation appliquer.
</def>
<def title="kind">
Le type d'objet à créer : Pod, Deployment, Service,
ConfigMap, etc.
</def>
<def title="metadata">
Les informations d'identification : le nom (obligatoire et
unique dans un namespace), les labels (paires clé/valeur
pour organiser et filtrer), les annotations (métadonnées
informatives).
</def>
<def title="spec">
La spécification technique de l'objet. Son contenu varie
selon le <code>kind</code>. Pour un Pod, elle décrit les
conteneurs à exécuter.
</def>
</deflist>

```mermaid
graph TB
    MANIFEST["Manifeste YAML"]
    MANIFEST --> AV["apiVersion: v1"]
    MANIFEST --> K["kind: Pod"]
    MANIFEST --> MD["metadata"]
    MANIFEST --> SP["spec"]
    MD --> NAME["name: mon-pod"]
    MD --> LABELS["labels: app: mon-app"]
    SP --> CONTAINERS["containers"]
    CONTAINERS --> C1["name: mon-conteneur"]
    CONTAINERS --> C2["image: nginx:1.27"]
```

#### Exemple pratique {id="exemple-premier-pod"}

Créons notre tout premier Pod. Nous allons déployer un serveur
Nginx :

Créez un fichier `pod-nginx.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-demo
  labels:
    app: nginx
    env: dev
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80
```

Puis appliquez-le :

```bash
# Créer le pod
kubectl apply -f pod-nginx.yaml
# pod/nginx-demo created
```

<note>
La commande <code>kubectl apply -f</code> est idempotente :
vous pouvez l'exécuter plusieurs fois. Si le pod existe déjà,
Kubernetes appliquera les modifications. La commande
<code>kubectl create -f</code> échouerait dans ce cas. Préférez
toujours <code>apply</code> pour un workflow déclaratif.
</note>

### Inspection et diagnostic d'un Pod

Votre Pod est créé. Mais comment savoir s'il fonctionne
correctement ? Comment le diagnostiquer en cas de problème ?
Kubernetes offre plusieurs commandes d'inspection, chacune avec
un niveau de détail différent.

Quand vous allez chez le médecin, il commence par un examen
général (température, tension), puis approfondit si nécessaire
(analyses, radios). Avec kubectl, c'est pareil : on commence
par un coup d'oeil rapide, puis on zoome si quelque chose ne va
pas.

#### Vue d'ensemble avec `get`

```bash
# Liste des pods (namespace default)
kubectl get pods

# NAME         READY   STATUS    RESTARTS   AGE
# nginx-demo   1/1     Running   0          30s
```

Les colonnes importantes :

<deflist>
<def title="READY">
Nombre de conteneurs prêts sur le total. <code>1/1</code>
signifie que le seul conteneur du Pod est opérationnel.
</def>
<def title="STATUS">
L'état du Pod : <code>Running</code> (en cours),
<code>Pending</code> (en attente de scheduling),
<code>CrashLoopBackOff</code> (crash répété),
<code>ImagePullBackOff</code> (image introuvable).
</def>
<def title="RESTARTS">
Nombre de redémarrages. Un chiffre élevé indique un problème
récurrent.
</def>
</deflist>

Vous pouvez enrichir l'affichage :

```bash
# Afficher plus d'informations
kubectl get pods -o wide
# Ajoute les colonnes IP, NODE, etc.

# Filtrer par label
kubectl get pods -l app=nginx

# Format YAML complet
kubectl get pod nginx-demo -o yaml
```

#### Détails avec `describe`

```bash
kubectl describe pod nginx-demo
```

Cette commande affiche un rapport complet : métadonnées,
configuration des conteneurs, volumes montés, conditions,
et surtout la section **Events** en bas, précieuse pour le
diagnostic :

```text
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  45s   default-scheduler  Successfully
          assigned default/nginx-demo to docker-desktop
  Normal  Pulled     44s   kubelet            Container
          image "nginx:1.27-alpine" already present
  Normal  Created    44s   kubelet            Created
          container nginx
  Normal  Started    44s   kubelet            Started
          container nginx
```

#### Logs avec `logs`

```bash
# Voir les logs du pod
kubectl logs nginx-demo

# Suivre les logs en temps réel (comme tail -f)
kubectl logs nginx-demo -f

# Si le pod a plusieurs conteneurs
kubectl logs nginx-demo -c nginx
```

#### Exécution de commandes avec `exec`

```bash
# Ouvrir un shell dans le pod
kubectl exec -it nginx-demo -- /bin/sh

# Exécuter une commande directe
kubectl exec nginx-demo -- cat /etc/nginx/nginx.conf
```

```mermaid
graph LR
    subgraph "Commandes d'inspection"
        GET["kubectl get"]
        DESC["kubectl describe"]
        LOGS["kubectl logs"]
        EXEC["kubectl exec"]
    end
    GET -->|"vue rapide"| POD["Pod"]
    DESC -->|"détails + events"| POD
    LOGS -->|"sortie standard"| POD
    EXEC -->|"shell interactif"| POD
```

#### Exercice 2

Déployez un pod à partir du manifeste suivant et diagnostiquez
pourquoi il ne fonctionne pas :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug-pod
spec:
  containers:
    - name: app
      image: nginx:version-inexistante
      ports:
        - containerPort: 80
```

Utilisez les commandes d'inspection pour identifier le problème,
puis corrigez le manifeste et redéployez.

##### Correction exercice 2 {collapsible="true"}

Après avoir appliqué le manifeste :

```bash
kubectl apply -f debug-pod.yaml
```

La commande `kubectl get pods` montre un statut anormal :

```bash
kubectl get pods
# NAME        READY   STATUS             RESTARTS   AGE
# debug-pod   0/1     ImagePullBackOff   0          30s
```

Le statut `ImagePullBackOff` indique que Kubernetes n'arrive
pas à télécharger l'image. Pour en savoir plus :

```bash
kubectl describe pod debug-pod
```

Dans la section Events, on trouve :

```text
Warning  Failed   ...  Failed to pull image
  "nginx:version-inexistante": ...not found
```

Le tag `version-inexistante` n'existe pas sur le registre
Docker Hub. Il faut corriger le manifeste avec un tag valide :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug-pod
spec:
  containers:
    - name: app
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80
```

Puis supprimer l'ancien pod et redéployer :

```bash
kubectl delete pod debug-pod
kubectl apply -f debug-pod.yaml
kubectl get pods
# NAME        READY   STATUS    RESTARTS   AGE
# debug-pod   1/1     Running   0          5s
```

**Point clé** : le statut `ImagePullBackOff` et la commande
`describe` sont vos meilleurs alliés pour diagnostiquer les
problèmes de démarrage.

### Accéder au Pod avec port-forward

Votre Pod Nginx tourne, mais comment y accéder depuis votre
navigateur ? Le Pod a sa propre adresse IP interne au cluster,
inaccessible directement depuis votre machine hôte.

Imaginez que votre Pod est dans un bureau fermé à clé. La
commande `port-forward` ouvre un tunnel temporaire entre
votre machine et ce bureau, comme si vous passiez un tuyau
sous la porte.

```bash
# Rediriger le port 8080 local vers le port 80 du pod
kubectl port-forward nginx-demo 8080:80
# Forwarding from 127.0.0.1:8080 -> 80
```

Ouvrez votre navigateur à l'adresse `http://localhost:8080` :
vous verrez la page d'accueil Nginx.

```mermaid
sequenceDiagram
    participant B as Navigateur
    participant K as kubectl port-forward
    participant P as Pod nginx-demo
    B->>K: GET http://localhost:8080
    K->>P: Tunnel vers port 80
    P-->>K: Réponse HTML Nginx
    K-->>B: Page d'accueil Nginx
```

<warning>
Le port-forward est un outil de <strong>développement et
debug</strong>. Il n'est pas conçu pour exposer des services
en production. Pour cela, nous utiliserons les Services
Kubernetes (partie 8.4). Le processus <code>port-forward</code>
reste actif tant que vous ne l'interrompez pas (Ctrl+C).
</warning>

### Nettoyage d'un Pod

Pour supprimer un pod :

```bash
# Suppression par nom
kubectl delete pod nginx-demo

# Suppression via le fichier manifeste
kubectl delete -f pod-nginx.yaml

# Vérification
kubectl get pods
# No resources found in default namespace.
```

<note>
Un Pod supprimé disparaît définitivement. C'est l'une des
raisons pour lesquelles on ne déploie presque jamais un Pod
seul en production : on utilise un Deployment qui recrée
automatiquement les Pods supprimés. Nous verrons cela dans
la partie suivante.
</note>

## Exercice final

Vous êtes chargé de déployer deux Pods qui devront cohabiter
dans le cluster :

1. Un Pod `web-server` exécutant l'image `httpd:2.4-alpine`
   (Apache) sur le port 80, avec les labels `app: web` et
   `tier: frontend`
2. Un Pod `api-server` exécutant l'image
   `hashicorp/http-echo:0.2.3` avec l'argument
   `-text="Hello from API"` sur le port 5678, avec les labels
   `app: api` et `tier: backend`

Rédigez les deux manifestes YAML (dans des fichiers séparés ou
dans un fichier multi-documents séparé par `---`), déployez-les,
vérifiez qu'ils sont en état `Running`, accédez à chacun via
port-forward, puis nettoyez.

### Correction exercice final {collapsible="true"}

Créez un fichier `pods-exercice.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-server
  labels:
    app: web
    tier: frontend
spec:
  containers:
    - name: httpd
      image: httpd:2.4-alpine
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: api-server
  labels:
    app: api
    tier: backend
spec:
  containers:
    - name: echo
      image: hashicorp/http-echo:0.2.3
      args:
        - "-text=Hello from API"
      ports:
        - containerPort: 5678
```

Déploiement et vérification :

```bash
# Déployer les deux pods
kubectl apply -f pods-exercice.yaml
# pod/web-server created
# pod/api-server created

# Vérifier l'état
kubectl get pods -o wide
# NAME         READY   STATUS    RESTARTS   AGE
# web-server   1/1     Running   0          10s
# api-server   1/1     Running   0          10s

# Filtrer par label
kubectl get pods -l tier=frontend
# NAME         READY   STATUS    RESTARTS   AGE
# web-server   1/1     Running   0          30s

kubectl get pods -l tier=backend
# NAME         READY   STATUS    RESTARTS   AGE
# api-server   1/1     Running   0          30s
```

Accès via port-forward (dans deux terminaux séparés) :

```bash
# Terminal 1 : accès au web-server
kubectl port-forward web-server 8080:80
# Navigateur : http://localhost:8080 → "It works!"

# Terminal 2 : accès à l'api-server
kubectl port-forward api-server 8081:5678
# Navigateur : http://localhost:8081
#   → "Hello from API"
```

Nettoyage :

```bash
kubectl delete -f pods-exercice.yaml
# pod "web-server" deleted
# pod "api-server" deleted
```

**Points clés de cet exercice** :

- Le séparateur `---` permet de regrouper plusieurs manifestes
  dans un seul fichier YAML.
- Les labels sont libres : vous choisissez les clés et valeurs.
  Ils seront essentiels pour les Services et les sélecteurs.
- Chaque port-forward nécessite son propre terminal et un port
  local différent.

## Conclusion de la partie

Vous savez désormais créer un Pod à partir d'un manifeste YAML,
l'inspecter avec `get`, `describe` et `logs`, y accéder via
`port-forward`, et le supprimer proprement. Vous avez aussi
découvert un réflexe essentiel : quand un Pod ne démarre pas,
la commande `kubectl describe` et sa section Events vous
donnent les indices pour comprendre le problème. Dans la
prochaine partie, nous passerons au niveau supérieur avec les
Deployments, qui ajoutent la réplication, les mises à jour
progressives et les rollbacks automatiques.
