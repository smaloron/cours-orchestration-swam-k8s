# Deployments et ReplicaSets

## Introduction

Dans la partie précédente, vous avez déployé des Pods individuels.
Mais un Pod seul est fragile : s'il tombe, personne ne le
remplace. En production, c'est inacceptable.

Imaginez un restaurant avec un seul serveur. Si ce serveur tombe
malade, le restaurant ferme. La solution ? Embaucher plusieurs
serveurs et avoir un maître d'hôtel qui s'assure qu'il y en a
toujours le bon nombre en salle. En Kubernetes, le maître d'hôtel
s'appelle un **Deployment**, et les serveurs sont des Pods gérés
par un **ReplicaSet**.

Dans cette partie, nous allons découvrir comment le Deployment
maintient un nombre désiré de Pods, gère les mises à jour
d'image sans interruption de service, et permet de revenir en
arrière si quelque chose tourne mal.

### Le ReplicaSet : gardien du nombre de réplicas

Pourquoi ne pas simplement créer trois Pods identiques à la main ?
Parce que si l'un d'eux tombe, rien ne se passe. Il faudrait que
quelqu'un surveille en permanence et recrée les Pods manquants.
C'est exactement le rôle du ReplicaSet.

Un **ReplicaSet** est un objet Kubernetes dont la mission est
simple mais essentielle : garantir qu'un nombre précis de Pods
identiques tournent à tout instant. Si un Pod disparaît, le
ReplicaSet en crée un nouveau. Si un Pod est en trop (par
exemple après un scaling vers le bas), il en supprime un.

En pratique, vous ne créez presque jamais un ReplicaSet
directement. Vous utilisez un **Deployment**, qui crée et gère
les ReplicaSets pour vous. Mais comprendre le ReplicaSet est
important pour savoir ce qui se passe "sous le capot".

```mermaid
graph TB
    DEP["Deployment<br/>nginx-app"]
    DEP --> RS["ReplicaSet<br/>nginx-app-6d9f5c8b7"]
    RS --> P1["Pod 1<br/>nginx"]
    RS --> P2["Pod 2<br/>nginx"]
    RS --> P3["Pod 3<br/>nginx"]
    style DEP fill:#f0f0f0,stroke:#333
    style RS fill:#e8e8e8,stroke:#333
```

### Le Deployment : l'objet que vous utiliserez au quotidien

Le Deployment est l'objet le plus utilisé en Kubernetes. Il
encapsule un ReplicaSet et ajoute des fonctionnalités essentielles :
les mises à jour progressives (rolling updates), les rollbacks, et
un historique des révisions.

Voici la hiérarchie : le Deployment gère un ReplicaSet, qui gère
des Pods, qui contiennent des conteneurs. Chaque niveau a son rôle
précis. Le Deployment décide "quoi déployer", le ReplicaSet
s'assure du "combien", et le Pod exécute le "comment".

Voici un manifeste Deployment complet :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 100m
              memory: 128Mi
```

Décortiquons les éléments clés :

<deflist>
<def title="spec.replicas">
Le nombre de Pods souhaités. Kubernetes maintiendra
exactement ce nombre en permanence.
</def>
<def title="spec.selector.matchLabels">
Le sélecteur qui indique au Deployment quels Pods lui
appartiennent. Les labels doivent correspondre à ceux du
template.
</def>
<def title="spec.template">
Le modèle de Pod à créer. C'est un manifeste Pod complet
(metadata + spec), sans le <code>apiVersion</code> ni le
<code>kind</code>.
</def>
<def title="resources.requests">
La quantité minimale de CPU et mémoire garantie au Pod.
Le scheduler utilise cette valeur pour placer le Pod sur
un nœud disposant de suffisamment de ressources.
</def>
<def title="resources.limits">
La quantité maximale autorisée. Si le conteneur dépasse la
limite mémoire, il est tué (OOMKilled). S'il dépasse le CPU,
il est simplement ralenti (throttled).
</def>
</deflist>

<warning>
Les labels du <code>selector.matchLabels</code> doivent
correspondre exactement aux labels du
<code>template.metadata.labels</code>. Si ce n'est pas le cas,
Kubernetes rejettera le manifeste avec une erreur de validation.
</warning>

#### Exemple pratique {id="exemple-deploiement-nginx"}

Déployons et observons :

```bash
# Créer le deployment
kubectl apply -f deployment-nginx.yaml

# Observer la création progressive
kubectl get deployments
# NAME       READY   UP-TO-DATE   AVAILABLE   AGE
# nginx-app  3/3     3            3           15s

# Voir le ReplicaSet généré automatiquement
kubectl get replicasets
# NAME                 DESIRED   CURRENT   READY   AGE
# nginx-app-6d9f5c8b7  3         3         3       20s

# Voir les Pods créés par le ReplicaSet
kubectl get pods
# NAME                       READY   STATUS    AGE
# nginx-app-6d9f5c8b7-abc12  1/1     Running   25s
# nginx-app-6d9f5c8b7-def34  1/1     Running   25s
# nginx-app-6d9f5c8b7-ghi56  1/1     Running   25s
```

Remarquez la convention de nommage : le nom du Pod est composé
du nom du Deployment, du hash du ReplicaSet, et d'un identifiant
aléatoire. Cela garantit l'unicité.

### Scaling : ajuster le nombre de réplicas

Le scaling est l'une des forces de Kubernetes. Besoin de plus
de puissance ? Augmentez le nombre de réplicas. La charge
diminue ? Réduisez-le. Le ReplicaSet s'occupe du reste.

```bash
# Passer de 3 à 5 réplicas
kubectl scale deployment nginx-app --replicas=5

# Observer la montée en charge
kubectl get pods -w
# Le flag -w (watch) affiche les changements
# en temps réel

# Vérifier
kubectl get deployment nginx-app
# READY: 5/5
```

Vous pouvez aussi modifier directement le manifeste YAML
et réappliquer :

```yaml
spec:
  replicas: 5  # Modifié de 3 à 5
```

```bash
kubectl apply -f deployment-nginx.yaml
```

<tip>
Les deux approches sont valides. La commande
<code>kubectl scale</code> est rapide pour un ajustement
ponctuel. La modification du manifeste est préférable pour
un changement durable, car elle garde votre fichier YAML
synchronisé avec l'état réel du cluster.
</tip>

### Rolling update : mise à jour sans interruption

Comment mettre à jour une application en production sans
interruption de service ? Avec un rolling update, Kubernetes
remplace progressivement les anciens Pods par de nouveaux,
en s'assurant qu'un nombre minimum de Pods reste disponible
à chaque instant.

Imaginez le changement d'équipe dans une usine qui tourne
24h/24. On ne renvoie pas tous les ouvriers d'un coup pour
les remplacer. On procède par rotation : quelques nouveaux
arrivent, quelques anciens partent, jusqu'à ce que toute
l'équipe soit remplacée.

```bash
# Mettre à jour l'image
kubectl set image deployment/nginx-app \
  nginx=nginx:1.27

# Observer le rolling update en temps réel
kubectl rollout status deployment/nginx-app
# Waiting for deployment "nginx-app" rollout
#   to finish:
# 1 out of 3 new replicas have been updated...
# 2 out of 3 new replicas have been updated...
# 3 out of 3 new replicas have been updated...
# deployment "nginx-app" successfully rolled out
```

Pendant le rolling update, un nouveau ReplicaSet est créé
avec la nouvelle version de l'image. L'ancien ReplicaSet est
progressivement réduit à zéro :

```bash
kubectl get replicasets
# NAME                 DESIRED   CURRENT   READY
# nginx-app-6d9f5c8b7  0         0         0
# nginx-app-7f8a4d9e2  3         3         3
```

```mermaid
sequenceDiagram
    participant D as Deployment
    participant RS1 as ReplicaSet v1
    participant RS2 as ReplicaSet v2

    Note over D: kubectl set image
    D->>RS2: Crée RS v2 (0 réplicas)
    D->>RS2: Scale up à 1
    D->>RS1: Scale down à 2
    Note over RS2: Pod v2 prêt
    D->>RS2: Scale up à 2
    D->>RS1: Scale down à 1
    Note over RS2: Pod v2 prêt
    D->>RS2: Scale up à 3
    D->>RS1: Scale down à 0
    Note over D: Rollout terminé
```

Vous pouvez contrôler la vitesse et le comportement du rolling
update dans le manifeste :

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

<deflist>
<def title="maxSurge">
Nombre (ou pourcentage) de Pods supplémentaires autorisés
au-delà du nombre de réplicas désiré pendant la mise à jour.
Avec <code>maxSurge: 1</code> et 3 réplicas, il peut y avoir
jusqu'à 4 Pods simultanément.
</def>
<def title="maxUnavailable">
Nombre (ou pourcentage) de Pods pouvant être indisponibles
pendant la mise à jour. Avec <code>maxUnavailable: 0</code>,
Kubernetes garantit que les 3 réplicas restent disponibles
à tout moment.
</def>
</deflist>

#### Exercice 3

Déployez un Deployment avec l'image `httpd:2.4-alpine` et
3 réplicas. Effectuez ensuite un rolling update vers l'image
`httpd:2.4` (sans le suffixe `-alpine`). Observez la progression
avec `kubectl rollout status` et vérifiez les ReplicaSets créés.

##### Correction exercice 3 {collapsible="true"}

Manifeste `deployment-httpd.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: httpd
  template:
    metadata:
      labels:
        app: httpd
    spec:
      containers:
        - name: httpd
          image: httpd:2.4-alpine
          ports:
            - containerPort: 80
```

```bash
# Déploiement initial
kubectl apply -f deployment-httpd.yaml
kubectl get pods
# 3 pods Running avec httpd:2.4-alpine

# Rolling update
kubectl set image deployment/httpd-app \
  httpd=httpd:2.4

# Observer la progression
kubectl rollout status deployment/httpd-app
# ... successfully rolled out

# Vérifier les ReplicaSets
kubectl get rs
# Deux ReplicaSets : l'ancien (0/0/0)
# et le nouveau (3/3/3)
```

### Rollback : revenir en arrière

Une mise à jour qui casse tout ? Pas de panique. Kubernetes
conserve l'historique de vos déploiements et permet de revenir
à n'importe quelle version précédente.

```bash
# Voir l'historique des révisions
kubectl rollout history deployment/nginx-app

# REVISION  CHANGE-CAUSE
# 1         <none>
# 2         <none>

# Détails d'une révision spécifique
kubectl rollout history deployment/nginx-app \
  --revision=1

# Rollback à la révision précédente
kubectl rollout undo deployment/nginx-app

# Rollback à une révision spécifique
kubectl rollout undo deployment/nginx-app \
  --to-revision=1

# Vérifier le statut
kubectl rollout status deployment/nginx-app
```

<tip>
Pour que la colonne <code>CHANGE-CAUSE</code> soit renseignée,
ajoutez l'annotation
<code>kubernetes.io/change-cause</code> lors du déploiement :
<code>kubectl annotate deployment/nginx-app
kubernetes.io/change-cause="Update to v1.27"</code>.
Cela vous aidera à identifier chaque révision.
</tip>

```mermaid
graph LR
    R1["Révision 1<br/>nginx:1.27-alpine"]
    R2["Révision 2<br/>nginx:1.27"]
    R3["Révision 3<br/>rollback vers R1"]
    R1 --> R2
    R2 --> R3
    R3 -.->|"même config que"| R1
```

#### Exercice 4

Simulez un déploiement raté :

1. Déployez un Deployment `test-rollback` avec l'image
   `nginx:1.27-alpine` et 3 réplicas
2. Faites un rolling update vers une image qui n'existe pas :
   `nginx:version-cassee`
3. Observez l'état des Pods (certains seront en erreur)
4. Effectuez un rollback
5. Vérifiez que tout est revenu à la normale

##### Correction exercice 4 {collapsible="true"}

```bash
# 1. Déploiement initial
kubectl create deployment test-rollback \
  --image=nginx:1.27-alpine --replicas=3
kubectl get pods
# 3 pods Running

# 2. Mise à jour avec image invalide
kubectl set image deployment/test-rollback \
  nginx=nginx:version-cassee

# 3. Observer l'état
kubectl get pods
# Certains pods en ImagePullBackOff
# Les anciens pods restent Running
#   (grâce à maxUnavailable)

kubectl rollout status deployment/test-rollback
# Waiting for deployment... (bloqué)
# Ctrl+C pour interrompre l'attente

# 4. Rollback
kubectl rollout undo deployment/test-rollback

# 5. Vérification
kubectl rollout status deployment/test-rollback
# deployment "test-rollback" successfully rolled out

kubectl get pods
# 3 pods Running avec nginx:1.27-alpine

# Nettoyage
kubectl delete deployment test-rollback
```

**Point clé** : grâce au rolling update, une mise à jour
ratée ne casse pas tout. Les anciens Pods restent disponibles
tant que les nouveaux ne sont pas prêts. Le rollback restaure
la configuration précédente en quelques secondes.

## Exercice final

Vous développez l'API du projet fil rouge. Votre mission :

1. Créez un fichier `deployment-api.yaml` qui déploie un
   Deployment nommé `api-filrouge` avec les caractéristiques
   suivantes :
   - Image : `hashicorp/http-echo:0.2.3` avec l'argument
     `-text="API v1"`
   - 3 réplicas
   - Labels : `app: api`, `version: v1`
   - Port du conteneur : 5678
   - Ressources : request 25m CPU / 32Mi mémoire,
     limit 50m CPU / 64Mi mémoire
   - Stratégie de rolling update :
     `maxSurge: 1`, `maxUnavailable: 0`
2. Déployez et vérifiez que les 3 Pods tournent
3. Scalez à 5 réplicas
4. Simulez une mise à jour vers "API v2" en changeant
   l'argument en `-text="API v2"` (modifiez le YAML et
   réappliquez)
5. Vérifiez que le rolling update s'est bien déroulé
6. Effectuez un rollback vers la v1
7. Consultez l'historique des révisions

### Correction exercice final {collapsible="true"}

Fichier `deployment-api.yaml` (version v1) :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-filrouge
  labels:
    app: api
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
        version: v1
    spec:
      containers:
        - name: api
          image: hashicorp/http-echo:0.2.3
          args:
            - "-text=API v1"
          ports:
            - containerPort: 5678
          resources:
            requests:
              cpu: 25m
              memory: 32Mi
            limits:
              cpu: 50m
              memory: 64Mi
```

Étapes de déploiement et manipulation :

```bash
# 2. Déployer
kubectl apply -f deployment-api.yaml
kubectl get pods -l app=api
# 3 pods Running

# 3. Scaler à 5
kubectl scale deployment api-filrouge \
  --replicas=5
kubectl get pods -l app=api
# 5 pods Running

# 4. Mise à jour vers v2
# Modifier le YAML : "-text=API v2"
# et version: v2 dans les labels du template
kubectl apply -f deployment-api.yaml

# 5. Vérifier le rolling update
kubectl rollout status deployment/api-filrouge
# successfully rolled out

# Tester un pod
kubectl port-forward \
  deployment/api-filrouge 8080:5678
# http://localhost:8080 → "API v2"

# 6. Rollback
kubectl rollout undo deployment/api-filrouge

# Vérifier
kubectl port-forward \
  deployment/api-filrouge 8080:5678
# http://localhost:8080 → "API v1"

# 7. Historique
kubectl rollout history deployment/api-filrouge
# REVISION  CHANGE-CAUSE
# 1         <none>
# 3         <none>
```

**Points d'attention** :

- Après un rollback, la révision 2 disparaît de la liste car
  elle est devenue la révision 3 (le rollback crée une nouvelle
  révision).
- La commande `kubectl port-forward deployment/...` cible
  automatiquement l'un des Pods du Deployment, ce qui est
  pratique pour tester rapidement.
- Les labels du `selector` ne doivent pas changer entre les
  versions, sinon Kubernetes crée un nouveau Deployment au lieu
  de mettre à jour l'existant.

## Conclusion de la partie

Les Deployments sont la pierre angulaire de vos déploiements
Kubernetes. Ils garantissent que le bon nombre de Pods tourne
en permanence, permettent des mises à jour progressives sans
interruption, et offrent un filet de sécurité avec le rollback.
Vous ne déploierez plus jamais un Pod seul — le Deployment
s'en charge pour vous. Dans la prochaine partie, nous verrons
comment exposer ces Pods au monde extérieur grâce aux Services.
