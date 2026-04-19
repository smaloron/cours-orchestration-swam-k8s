# Namespaces et organisation

## Introduction

Jusqu'ici, toutes vos ressources ont atterri dans le namespace
`default`. Cela fonctionne pour apprendre, mais imaginez un
immeuble de bureaux sans étages ni numéros de porte : toutes les
entreprises seraient dans le même open space, partageant les mêmes
ressources, se marchant sur les pieds.

Les **Namespaces** sont les étages de votre cluster Kubernetes.
Chaque namespace isole logiquement un ensemble de ressources :
vous pouvez avoir un Deployment nommé `api` dans le namespace
`dev` et un autre Deployment nommé `api` dans le namespace
`production`, sans conflit. Les namespaces permettent aussi de
contrôler qui a accès à quoi (RBAC) et combien de ressources
chaque équipe ou environnement peut consommer (quotas).

Dans cette partie, nous allons créer des namespaces, y déployer
des applications, et appliquer des quotas pour simuler un
partage de cluster en conditions réelles.

### Les namespaces par défaut

Quand vous installez Kubernetes, plusieurs namespaces existent
déjà. Chacun a un rôle précis.

Avez-vous remarqué que certaines commandes kubectl affichent des
résultats surprenants ? Par exemple, `kubectl get pods` ne montre
rien, alors que vous savez que des dizaines de pods système
tournent. C'est parce que kubectl ne montre que les pods du
namespace courant (`default`), et les pods système vivent
ailleurs.

```bash
# Lister tous les namespaces
kubectl get namespaces

# NAME              STATUS   AGE
# default           Active   1d
# kube-system       Active   1d
# kube-public       Active   1d
# kube-node-lease   Active   1d
```

<deflist>
<def title="default">
Le namespace par défaut. Toute ressource créée sans spécifier
de namespace atterrit ici. Convient pour les tests rapides,
mais déconseillé en production.
</def>
<def title="kube-system">
Les composants système de Kubernetes : CoreDNS, kube-proxy,
le controller-manager, le scheduler. Ne modifiez jamais ce
namespace sauf si vous savez exactement ce que vous faites.
</def>
<def title="kube-public">
Ressources accessibles à tous, même aux utilisateurs non
authentifiés. Rarement utilisé en pratique.
</def>
<def title="kube-node-lease">
Contient les objets Lease utilisés par kubelet pour signaler
la santé des nœuds au control plane. Entièrement géré par
Kubernetes.
</def>
</deflist>

```bash
# Voir les pods de TOUS les namespaces
kubectl get pods --all-namespaces
# ou en version courte :
kubectl get pods -A
```

### Créer et utiliser des namespaces

La création d'un namespace est une opération simple mais
structurante. En entreprise, on crée typiquement des namespaces
par environnement (`dev`, `staging`, `production`), par équipe
(`team-backend`, `team-frontend`), ou par projet.

#### Création par manifeste YAML

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  labels:
    env: development
```

```bash
kubectl apply -f namespace-dev.yaml
```

#### Création par commande

```bash
# Créer rapidement
kubectl create namespace staging
kubectl create namespace production
```

#### Travailler dans un namespace

Trois façons de cibler un namespace :

```bash
# Option 1 : flag -n à chaque commande
kubectl get pods -n dev
kubectl apply -f app.yaml -n dev

# Option 2 : changer le namespace par défaut
kubectl config set-context --current \
  --namespace=dev
# Désormais, toutes les commandes ciblent "dev"

# Option 3 : utiliser kubens (si installé)
kubens dev
```

<tip>
L'option 2 est pratique au quotidien, mais attention : vous
pourriez oublier dans quel namespace vous travaillez et
déployer au mauvais endroit. Pensez à afficher le namespace
courant dans votre prompt de terminal, ou utilisez
<code>kubens</code> qui affiche toujours le namespace actif.
</tip>

#### Exemple pratique {id="exemple-deploiement-namespace"}

Déployons l'application dans le namespace `dev` :

```bash
# Créer le namespace
kubectl create namespace dev

# Déployer dans dev
kubectl apply -f deployment-api.yaml -n dev

# Vérifier (dans dev)
kubectl get pods -n dev
# Les pods de l'API apparaissent

# Vérifier (dans default)
kubectl get pods
# Aucun pod (default est vide)

# Les Services aussi sont dans le namespace
kubectl apply -f service-api.yaml -n dev
kubectl get svc -n dev
```

#### Exercice 7

Créez trois namespaces (`dev`, `staging`, `production`) et
déployez un Deployment `nginx-test` (1 réplica) dans chacun
d'eux. Vérifiez que chaque namespace contient bien son propre
Deployment indépendant. Puis supprimez le namespace `staging`
et constatez que toutes ses ressources sont supprimées
automatiquement.

##### Correction exercice 7 {collapsible="true"}

```bash
# Créer les namespaces
kubectl create namespace dev
kubectl create namespace staging
kubectl create namespace production

# Déployer dans chaque namespace
kubectl create deployment nginx-test \
  --image=nginx:1.27-alpine -n dev
kubectl create deployment nginx-test \
  --image=nginx:1.27-alpine -n staging
kubectl create deployment nginx-test \
  --image=nginx:1.27-alpine -n production

# Vérifier chaque namespace
kubectl get deployments -n dev
kubectl get deployments -n staging
kubectl get deployments -n production
# Chacun affiche son propre nginx-test

# Vérifier tous les namespaces d'un coup
kubectl get deployments -A | grep nginx-test
# dev          nginx-test   1/1     1
# staging      nginx-test   1/1     1
# production   nginx-test   1/1     1

# Supprimer staging
kubectl delete namespace staging
# namespace "staging" deleted

# Vérifier
kubectl get deployments -A | grep nginx-test
# dev          nginx-test   1/1     1
# production   nginx-test   1/1     1
# → staging et tout son contenu ont disparu
```

**Point clé** : la suppression d'un namespace entraîne la
suppression **récursive** de toutes les ressources qu'il
contient (Pods, Deployments, Services, etc.). C'est à la fois
pratique (nettoyage rapide) et dangereux (pas de confirmation
supplémentaire). Soyez vigilant, surtout avec les namespaces
de production.

### Communication entre namespaces

Lorsque vos applications sont réparties dans des namespaces
différents, elles peuvent toujours communiquer entre elles.
Il suffit d'utiliser le nom DNS complet :

```text
<service>.<namespace>.svc.cluster.local
```

Par exemple, un frontend dans le namespace `dev` peut joindre
une base de données dans le namespace `shared` via :

```text
postgres-svc.shared.svc.cluster.local
```

```mermaid
graph LR
    subgraph "Namespace: dev"
        FRONT["Pod Frontend"]
    end
    subgraph "Namespace: shared"
        DB_SVC["Service postgres-svc"]
        DB["Pod PostgreSQL"]
    end
    FRONT -->|"postgres-svc.shared<br/>.svc.cluster.local"| DB_SVC
    DB_SVC --> DB
```

<note>
Par défaut, tous les namespaces peuvent communiquer entre eux.
Pour restreindre cette communication, vous utiliserez les
<strong>NetworkPolicies</strong> (module 11). C'est une bonne
pratique de sécurité en production.
</note>

### ResourceQuota et LimitRange

En entreprise, plusieurs équipes partagent souvent le même
cluster. Comment empêcher une équipe de consommer toutes les
ressources au détriment des autres ? Grâce aux
**ResourceQuota** et **LimitRange**.

Imaginez un forfait de téléphone partagé entre plusieurs
collaborateurs. Le ResourceQuota définit l'enveloppe globale
du forfait (100 Go de data au total pour l'équipe), tandis
que le LimitRange fixe les limites par utilisateur (max 20 Go
par personne).

#### ResourceQuota : enveloppe globale

Un ResourceQuota fixe les limites maximales pour un namespace
entier :

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "4"
    limits.memory: 4Gi
    pods: "10"
    services: "5"
```

Ce quota dit : dans le namespace `dev`, l'ensemble des Pods ne
peut pas demander plus de 2 CPU et 2 Gi de mémoire, et il ne
peut pas y avoir plus de 10 Pods ou 5 Services.

```bash
kubectl apply -f quota-dev.yaml

# Vérifier la consommation
kubectl describe resourcequota dev-quota -n dev
# Affiche Used vs Hard pour chaque ressource
```

<warning>
Quand un ResourceQuota avec des limites CPU/mémoire est actif
dans un namespace, <strong>chaque Pod doit obligatoirement
spécifier des requests et limits</strong> dans ses manifestes.
Sans cela, Kubernetes rejettera la création du Pod. C'est
pourquoi le LimitRange est souvent défini en complément.
</warning>

#### LimitRange : valeurs par défaut et limites par Pod

Un LimitRange définit des valeurs par défaut et des bornes
pour chaque conteneur individuel :

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:
        cpu: 200m
        memory: 256Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      max:
        cpu: "1"
        memory: 1Gi
      min:
        cpu: 50m
        memory: 64Mi
```

<deflist>
<def title="default">
Les valeurs de <code>limits</code> appliquées automatiquement
aux conteneurs qui n'en spécifient pas.
</def>
<def title="defaultRequest">
Les valeurs de <code>requests</code> appliquées automatiquement
aux conteneurs qui n'en spécifient pas.
</def>
<def title="max / min">
Les bornes supérieure et inférieure. Tout conteneur qui
dépasse le max ou descend sous le min sera rejeté.
</def>
</deflist>

#### Exemple pratique {id="exemple-quota-limitrange"}

Mettons en place un quota et un LimitRange dans le namespace
`dev`, puis observons leur effet :

```bash
# Appliquer le quota et le LimitRange
kubectl apply -f quota-dev.yaml
kubectl apply -f limitrange-dev.yaml

# Déployer un pod SANS spécifier de ressources
kubectl run test-default \
  --image=nginx:1.27-alpine -n dev

# Vérifier que les defaults ont été appliqués
kubectl describe pod test-default -n dev \
  | grep -A 4 "Limits"
# Limits:
#   cpu:     200m
#   memory:  256Mi
# Requests:
#   cpu:     100m
#   memory:  128Mi

# Vérifier la consommation du quota
kubectl describe resourcequota dev-quota -n dev
# requests.cpu: 100m / 2
# requests.memory: 128Mi / 2Gi
# pods: 1 / 10
```

#### Exercice 8

Dans le namespace `dev` (créez-le s'il n'existe plus) :

1. Appliquez un ResourceQuota limitant le namespace à 4 Pods
   maximum et 500m de CPU total en requests
2. Appliquez un LimitRange avec des defaults de 100m CPU
   et 128Mi mémoire
3. Déployez un Deployment avec 3 réplicas (cela devrait
   fonctionner)
4. Scalez le Deployment à 5 réplicas et observez ce qui se
   passe (le quota de 4 Pods devrait bloquer la création
   du 5e)

##### Correction exercice 8 {collapsible="true"}

```bash
# Créer le namespace
kubectl create namespace dev

# Appliquer le quota
kubectl apply -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata:
  name: test-quota
  namespace: dev
spec:
  hard:
    pods: "4"
    requests.cpu: 500m
EOF

# Appliquer le LimitRange
kubectl apply -f - <<EOF
apiVersion: v1
kind: LimitRange
metadata:
  name: test-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:
        cpu: 100m
        memory: 128Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
EOF

# Déployer avec 3 réplicas
kubectl create deployment quota-test \
  --image=nginx:1.27-alpine \
  --replicas=3 -n dev

kubectl get pods -n dev
# 3 pods Running

# Scaler à 5
kubectl scale deployment quota-test \
  --replicas=5 -n dev

kubectl get pods -n dev
# Toujours 4 pods maximum (le quota bloque)

# Voir les events du ReplicaSet
kubectl get events -n dev --sort-by='.lastTimestamp'
# Warning FailedCreate ... forbidden:
#   exceeded quota: test-quota
```

Le ReplicaSet essaie de créer le 5e Pod mais le quota
l'en empêche. Le message d'erreur dans les events est
explicite : `exceeded quota`. Le Deployment montre
`4/5` dans la colonne READY.

## Exercice final

Simulez un cluster partagé entre deux environnements :

1. Créez deux namespaces : `app-dev` et `app-staging`
2. Dans `app-dev`, appliquez :
   - Un ResourceQuota : max 6 pods, 1 CPU request, 1Gi mémoire
     request
   - Un LimitRange avec des defaults raisonnables
3. Dans `app-staging`, appliquez :
   - Un ResourceQuota : max 4 pods, 500m CPU request, 512Mi
     mémoire request
   - Un LimitRange avec des defaults identiques
4. Déployez l'application fil rouge (front 2 réplicas + API
   3 réplicas) dans `app-dev` avec les Services appropriés
5. Tentez de déployer la même application dans `app-staging`
   et observez les limitations du quota (5 pods demandés mais
   max 4 autorisés)
6. Vérifiez la consommation des quotas dans chaque namespace

### Correction exercice final {collapsible="true"}

Fichier `namespaces-setup.yaml` :

```yaml
# --- Namespaces ---
apiVersion: v1
kind: Namespace
metadata:
  name: app-dev
---
apiVersion: v1
kind: Namespace
metadata:
  name: app-staging
---
# --- Quota dev ---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: quota
  namespace: app-dev
spec:
  hard:
    pods: "6"
    requests.cpu: "1"
    requests.memory: 1Gi
---
# --- LimitRange dev ---
apiVersion: v1
kind: LimitRange
metadata:
  name: limits
  namespace: app-dev
spec:
  limits:
    - type: Container
      default:
        cpu: 150m
        memory: 128Mi
      defaultRequest:
        cpu: 100m
        memory: 64Mi
---
# --- Quota staging ---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: quota
  namespace: app-staging
spec:
  hard:
    pods: "4"
    requests.cpu: 500m
    requests.memory: 512Mi
---
# --- LimitRange staging ---
apiVersion: v1
kind: LimitRange
metadata:
  name: limits
  namespace: app-staging
spec:
  limits:
    - type: Container
      default:
        cpu: 150m
        memory: 128Mi
      defaultRequest:
        cpu: 100m
        memory: 64Mi
```

Fichier `filrouge-namespaced.yaml` :

```yaml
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
            - "-text=Fil Rouge API"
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
    - port: 80
      targetPort: 5678
---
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
    - port: 80
      targetPort: 80
```

Commandes d'exécution :

```bash
# 1-3. Setup
kubectl apply -f namespaces-setup.yaml

# 4. Déployer dans app-dev (5 pods : OK)
kubectl apply -f filrouge-namespaced.yaml \
  -n app-dev
kubectl get pods -n app-dev
# 5 pods Running (3 API + 2 front)

# 5. Déployer dans app-staging (5 pods : KO)
kubectl apply -f filrouge-namespaced.yaml \
  -n app-staging
kubectl get pods -n app-staging
# Seulement 4 pods Running sur 5 demandés

kubectl get events -n app-staging \
  --sort-by='.lastTimestamp' | tail -5
# exceeded quota

# 6. Vérifier les quotas
kubectl describe resourcequota quota \
  -n app-dev
# pods: 5/6, requests.cpu: 500m/1

kubectl describe resourcequota quota \
  -n app-staging
# pods: 4/4, requests.cpu: 400m/500m
```

**Points clés** :

- Les quotas protègent le cluster contre la surconsommation.
  C'est une pratique essentielle en entreprise.
- Le LimitRange garantit que les Pods sans ressources
  explicites reçoivent des valeurs par défaut, évitant le
  rejet par le quota.
- La même application peut être déployée dans plusieurs
  namespaces avec des contraintes différentes : c'est la
  base de la gestion multi-environnements.

## Conclusion de la partie

Les namespaces sont un outil d'organisation fondamental dans
Kubernetes. Ils permettent d'isoler les environnements, de
contrôler la consommation de ressources, et de préparer le
terrain pour les politiques de sécurité (RBAC, NetworkPolicies)
que vous découvrirez dans les modules suivants. En combinant
namespaces, quotas et LimitRanges, vous disposez d'un cadre
solide pour partager un cluster entre plusieurs équipes ou
environnements sans risque de débordement. Ce module se termine
ici : vous maîtrisez les bases de Kubernetes local avec Docker
Desktop, des Pods aux Services en passant par les Deployments
et les Namespaces.
