# TP : Déploiement complet sur Kubernetes local

## Introduction

### Contexte du TP

Vous venez d'intégrer l'équipe de développement de **ShopDemo**,
une application e-commerce simplifiée composée de plusieurs
microservices. L'équipe utilise Kubernetes pour ses environnements
de développement et de test. Votre responsable technique vous
demande de mettre en place l'architecture applicative complète sur
votre cluster Kubernetes local (Docker Desktop), en respectant les
bonnes pratiques d'organisation et de gestion des ressources.

L'application ShopDemo est composée de trois services :

- Un **frontend** (serveur web Nginx) qui sert l'interface
  utilisateur
- Une **API catalogue** qui retourne la liste des produits
- Une **API panier** qui gère le panier d'achat

Pour ce TP, nous utiliserons des images de substitution
(`nginx` pour le front, `hashicorp/http-echo` pour les API)
afin de nous concentrer sur l'orchestration Kubernetes plutôt
que sur le code applicatif.

### Objectifs du TP

- Structurer un déploiement Kubernetes avec des namespaces
  et des quotas de ressources
- Déployer plusieurs Deployments interconnectés via des Services
- Maîtriser la communication inter-services par DNS interne
- Effectuer des opérations de maintenance : scaling, rolling
  update, rollback
- Diagnostiquer des problèmes courants avec les commandes
  d'inspection

### Durée estimée

2 heures

### Prérequis techniques

- Docker Desktop avec Kubernetes activé
- kubectl installé et configuré
- Un éditeur de texte pour les fichiers YAML
- Un terminal (bash, zsh ou PowerShell)

## Étape 1 : Préparation de l'environnement

### 1.1 Vérification du cluster

Avant de commencer, assurez-vous que votre cluster est
opérationnel :

```bash
kubectl cluster-info
kubectl get nodes
```

Le nœud `docker-desktop` doit être en état `Ready`.

### 1.2 Création du namespace et des quotas

Créez un namespace `shopdemo` avec les contraintes suivantes :

- ResourceQuota :
  - Maximum 12 pods
  - Maximum 2 CPU en requests
  - Maximum 2Gi de mémoire en requests
  - Maximum 8 Services
- LimitRange :
  - Default requests : 50m CPU, 64Mi mémoire
  - Default limits : 100m CPU, 128Mi mémoire
  - Maximum par conteneur : 500m CPU, 512Mi mémoire

Écrivez un fichier `01-namespace.yaml` contenant le Namespace,
le ResourceQuota et le LimitRange, puis appliquez-le.

Vérifiez que le namespace est créé et que le quota est actif :

```bash
kubectl describe resourcequota -n shopdemo
```

### 1.3 Configuration du namespace par défaut

Configurez votre contexte kubectl pour travailler dans le
namespace `shopdemo` par défaut :

```bash
kubectl config set-context --current \
  --namespace=shopdemo
```

## Étape 2 : Déploiement des services applicatifs

### 2.1 API Catalogue

Créez un fichier `02-api-catalogue.yaml` contenant :

- Un Deployment `api-catalogue` :
  - Image : `hashicorp/http-echo:0.2.3`
  - Argument : `-text={"products": [{"id": 1, "name": "T-shirt", "price": 19.99}, {"id": 2, "name": "Jeans", "price": 49.99}]}`
  - Port conteneur : 5678
  - 2 réplicas
  - Labels : `app: api-catalogue`, `tier: backend`
  - Resources requests : 50m CPU, 64Mi mémoire
  - Resources limits : 100m CPU, 128Mi mémoire
  - Stratégie rolling update : maxSurge 1, maxUnavailable 0
- Un Service ClusterIP `api-catalogue` :
  - Port 80 → targetPort 5678
  - Selector : `app: api-catalogue`

### 2.2 API Panier

Créez un fichier `03-api-panier.yaml` contenant :

- Un Deployment `api-panier` :
  - Image : `hashicorp/http-echo:0.2.3`
  - Argument : `-text={"cart": [], "total": 0}`
  - Port conteneur : 5678
  - 2 réplicas
  - Labels : `app: api-panier`, `tier: backend`
  - Mêmes resources que l'API catalogue
  - Même stratégie rolling update
- Un Service ClusterIP `api-panier` :
  - Port 80 → targetPort 5678
  - Selector : `app: api-panier`

### 2.3 Frontend

Créez un fichier `04-frontend.yaml` contenant :

- Un Deployment `frontend` :
  - Image : `nginx:1.27-alpine`
  - Port conteneur : 80
  - 2 réplicas
  - Labels : `app: frontend`, `tier: frontend`
  - Resources requests : 50m CPU, 64Mi mémoire
  - Resources limits : 100m CPU, 128Mi mémoire
- Un Service NodePort `frontend` :
  - Port 80 → targetPort 80
  - NodePort : 30080
  - Selector : `app: frontend`

### 2.4 Déploiement et vérification

Appliquez les trois fichiers et vérifiez :

1. Que tous les Pods (6 au total) sont en état `Running`
2. Que tous les Services sont créés avec les bons types
3. Que le frontend est accessible depuis votre navigateur
   sur `http://localhost:30080`
4. Que les APIs sont accessibles depuis un Pod temporaire
   via leur nom DNS

## Étape 3 : Opérations de maintenance

### 3.1 Scaling de l'API Catalogue

Le trafic sur le catalogue augmente. Scalez l'API Catalogue de
2 à 4 réplicas :

```bash
kubectl scale deployment api-catalogue --replicas=4
```

Vérifiez que les 4 Pods sont opérationnels et que les
endpoints du Service ont été mis à jour.

### 3.2 Rolling update de l'API Panier

L'équipe a livré une nouvelle version de l'API Panier.
Simulez la mise à jour en changeant le texte de réponse :

- Modifiez l'argument en :
  `-text={"cart": [], "total": 0, "version": "v2"}`
- Appliquez le changement
- Suivez le rolling update en temps réel
- Vérifiez que la nouvelle version répond correctement

### 3.3 Rollback

La version v2 de l'API Panier présente un bug. Effectuez un
rollback :

1. Consultez l'historique des révisions
2. Revenez à la version précédente
3. Vérifiez que la réponse ne contient plus le champ `version`

### 3.4 Vérification du quota

Consultez la consommation actuelle du ResourceQuota et
vérifiez que vous êtes dans les limites.

## Étape 4 : Diagnostic et résilience

### 4.1 Simulation de panne

Supprimez manuellement l'un des Pods de l'API Catalogue :

```bash
kubectl delete pod <nom-du-pod>
```

Observez immédiatement ce qui se passe :

1. Combien de temps faut-il pour que le Pod soit recréé ?
2. Le Service a-t-il été interrompu pendant ce temps ?
3. Les endpoints se sont-ils mis à jour automatiquement ?

### 4.2 Diagnostic d'un déploiement raté

Créez intentionnellement un problème en mettant à jour le
frontend avec une image qui n'existe pas :

```bash
kubectl set image deployment/frontend \
  nginx=nginx:version-inexistante
```

Puis diagnostiquez :

1. Quel est l'état des Pods ?
2. Que disent les events (`kubectl describe`) ?
3. Combien de Pods du frontend restent disponibles malgré
   l'erreur ?
4. Corrigez la situation par un rollback

### 4.3 Rapport de santé

Produisez un rapport de santé du namespace en utilisant les
commandes suivantes et notez les résultats :

```bash
kubectl get all -n shopdemo
kubectl describe resourcequota -n shopdemo
kubectl get events -n shopdemo \
  --sort-by='.lastTimestamp' | tail -20
```

## Correction du TP {collapsible="true"}

### Étape 1 : Préparation

Fichier `01-namespace.yaml` :

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shopdemo
  labels:
    project: shopdemo
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: shopdemo-quota
  namespace: shopdemo
spec:
  hard:
    pods: "12"
    requests.cpu: "2"
    requests.memory: 2Gi
    services: "8"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: shopdemo-limits
  namespace: shopdemo
spec:
  limits:
    - type: Container
      default:
        cpu: 100m
        memory: 128Mi
      defaultRequest:
        cpu: 50m
        memory: 64Mi
      max:
        cpu: 500m
        memory: 512Mi
```

```bash
kubectl apply -f 01-namespace.yaml
kubectl config set-context --current \
  --namespace=shopdemo
```

### Étape 2 : Déploiement

Fichier `02-api-catalogue.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-catalogue
  namespace: shopdemo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-catalogue
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: api-catalogue
        tier: backend
    spec:
      containers:
        - name: api
          image: hashicorp/http-echo:0.2.3
          args:
            - >-
              -text={"products":
              [{"id": 1, "name": "T-shirt",
              "price": 19.99},
              {"id": 2, "name": "Jeans",
              "price": 49.99}]}
          ports:
            - containerPort: 5678
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 100m
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: api-catalogue
  namespace: shopdemo
spec:
  type: ClusterIP
  selector:
    app: api-catalogue
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678
```

Fichier `03-api-panier.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-panier
  namespace: shopdemo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-panier
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: api-panier
        tier: backend
    spec:
      containers:
        - name: api
          image: hashicorp/http-echo:0.2.3
          args:
            - >-
              -text={"cart": [], "total": 0}
          ports:
            - containerPort: 5678
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 100m
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: api-panier
  namespace: shopdemo
spec:
  type: ClusterIP
  selector:
    app: api-panier
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678
```

Fichier `04-frontend.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: shopdemo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
        tier: frontend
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
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: shopdemo
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

Déploiement et vérification :

```bash
kubectl apply -f 02-api-catalogue.yaml
kubectl apply -f 03-api-panier.yaml
kubectl apply -f 04-frontend.yaml

# Vérifier les pods (6 au total)
kubectl get pods
# 2 api-catalogue + 2 api-panier + 2 frontend

# Vérifier les services
kubectl get svc
# api-catalogue  ClusterIP   ...  80/TCP
# api-panier     ClusterIP   ...  80/TCP
# frontend       NodePort    ...  80:30080/TCP

# Tester le frontend
# Navigateur : http://localhost:30080

# Tester les APIs via DNS
kubectl run test \
  --image=busybox:1.36 \
  --rm -it \
  --restart=Never -- /bin/sh

wget -qO- http://api-catalogue
# {"products": [...]}

wget -qO- http://api-panier
# {"cart": [], "total": 0}

exit
```

### Étape 3 : Maintenance

```bash
# 3.1 Scaling
kubectl scale deployment api-catalogue \
  --replicas=4
kubectl get pods -l app=api-catalogue
# 4 pods Running
kubectl get endpoints api-catalogue
# 4 endpoints listés

# 3.2 Rolling update API Panier
# Modifier 03-api-panier.yaml :
# args: -text={"cart":[],"total":0,"version":"v2"}
kubectl apply -f 03-api-panier.yaml
kubectl rollout status deployment/api-panier
# successfully rolled out

# Vérifier
kubectl run test \
  --image=busybox:1.36 \
  --rm -it \
  --restart=Never \
  -- wget -qO- http://api-panier
# {"cart": [], "total": 0, "version": "v2"}

# 3.3 Rollback
kubectl rollout history deployment/api-panier
kubectl rollout undo deployment/api-panier
kubectl rollout status deployment/api-panier

kubectl run test2 \
  --image=busybox:1.36 \
  --rm -it \
  --restart=Never \
  -- wget -qO- http://api-panier
# {"cart": [], "total": 0}

# 3.4 Quota
kubectl describe resourcequota -n shopdemo
# pods: 8/12 (4 catalogue + 2 panier + 2 front)
# requests.cpu: 400m/2
# requests.memory: 512Mi/2Gi
```

### Étape 4 : Diagnostic

```bash
# 4.1 Simulation de panne
kubectl get pods -l app=api-catalogue
# Copier le nom d'un pod
kubectl delete pod api-catalogue-xxxxx-xxxxx
# Le pod est recréé immédiatement
# (quelques secondes)
kubectl get pods -l app=api-catalogue
# Toujours 4 pods (un nouveau remplace l'ancien)

# 4.2 Déploiement raté
kubectl set image deployment/frontend \
  nginx=nginx:version-inexistante
kubectl get pods -l app=frontend
# Certains en ImagePullBackOff
# Les anciens restent Running

kubectl describe pod <pod-en-erreur> \
  | grep -A 5 Events
# Failed to pull image...

# Combien de pods disponibles ?
kubectl get deployment frontend
# READY: au moins 1/2 (selon maxUnavailable)

# Rollback
kubectl rollout undo deployment/frontend
kubectl get pods -l app=frontend
# Tous Running

# 4.3 Rapport de santé
kubectl get all -n shopdemo
kubectl describe resourcequota -n shopdemo
kubectl get events -n shopdemo \
  --sort-by='.lastTimestamp' | tail -20
```

### Nettoyage final

```bash
# Remettre le namespace par défaut
kubectl config set-context --current \
  --namespace=default

# Supprimer tout le namespace
kubectl delete namespace shopdemo
```
