# TP : Observabilité, sécurité et packaging Helm du projet fil rouge

## Introduction

### Contexte du TP

Vous êtes développeur dans une startup qui prépare le passage en
production de son application fil rouge (frontend React/Vue, API
Node/Python, PostgreSQL, Redis). Le responsable technique vous
demande de préparer le cluster pour la production en mettant en
place trois chantiers essentiels :

1. **L'observabilité** : l'équipe doit pouvoir visualiser les
   métriques du cluster et des applications dans Grafana, et
   recevoir des alertes en cas de problème.

2. **La sécurité** : chaque composant doit tourner avec le minimum
   de privilèges nécessaires. Les pods doivent avoir des
   ServiceAccounts dédiés, des SecurityContexts restrictifs et le
   namespace doit appliquer les Pod Security Standards.

3. **Le packaging** : l'application doit être packagée dans un chart
   Helm avec des fichiers de valeurs pour les environnements dev et
   production, afin que les déploiements soient reproductibles et
   versionnés.

### Objectifs du TP

- Déployer la stack kube-prometheus-stack et vérifier son
  fonctionnement
- Sécuriser les déploiements applicatifs avec RBAC et
  SecurityContext
- Créer un chart Helm complet pour l'application fil rouge
- Déployer l'application via Helm avec des valeurs par
  environnement

### Durée estimée

3 à 4 heures

### Prérequis techniques

- Cluster Kubernetes multi-nœuds opérationnel (Multipass +
  kubeadm, cf. module 9)
- kubectl configuré et connecté au cluster
- Helm v3 installé sur la machine hôte
- Application fil rouge (images Docker) disponible
- Connaissances des modules 7 à 11

## Étape 1 : Mise en place de l'observabilité

### 1.1 Installation de kube-prometheus-stack

Installez la stack Prometheus/Grafana via Helm dans un namespace
dédié `monitoring`.

Paramètres à configurer :

- Mot de passe administrateur Grafana : `FilRouge2024`
- Rétention des métriques Prometheus : 7 jours
- Désactivation de la persistance Prometheus (pour simplifier
  dans le cadre du TP)

Commandes attendues :

1. Ajouter le repository `prometheus-community`
2. Installer le chart avec les paramètres ci-dessus
3. Vérifier que tous les pods du namespace `monitoring` sont en
   état `Running`

### 1.2 Exploration de Grafana

Accédez à Grafana via port-forward et réalisez les actions
suivantes :

1. Connectez-vous avec les identifiants administrateur
2. Naviguez vers le dashboard « Kubernetes / Compute Resources /
   Cluster »
3. Identifiez les métriques suivantes et notez leurs valeurs :
   - Utilisation CPU totale du cluster
   - Utilisation mémoire totale du cluster
   - Nombre de pods en cours d'exécution
4. Accédez au dashboard « Kubernetes / Compute Resources /
   Namespace (Pods) » et sélectionnez le namespace `kube-system`
5. Prenez note des pods les plus consommateurs en CPU et en
   mémoire

### 1.3 Requêtes PromQL

Accédez à l'interface Prometheus via port-forward et exécutez les
requêtes suivantes :

1. Nombre total de pods par namespace
2. Utilisation CPU par nœud (en pourcentage)
3. Quantité de mémoire disponible par nœud

Notez les résultats obtenus pour chaque requête.

## Étape 2 : Sécurisation des déploiements

### 2.1 Création des ServiceAccounts

Créez les ServiceAccounts suivants dans le namespace `dev` :

- `api-sa` : pour le service API (montage de token désactivé)
- `frontend-sa` : pour le frontend (montage de token désactivé)

### 2.2 Mise en place du RBAC

Créez les rôles et liaisons suivants :

- Un Role `api-role` qui autorise la lecture des ConfigMaps et
  des Secrets dans le namespace `dev`
- Un RoleBinding `api-binding` liant `api-role` à `api-sa`
- Un Role `frontend-role` qui autorise uniquement la lecture des
  ConfigMaps dans le namespace `dev`
- Un RoleBinding `frontend-binding` liant `frontend-role` à
  `frontend-sa`

### 2.3 Application des SecurityContexts

Modifiez les déploiements de l'API et du frontend pour appliquer
les SecurityContexts suivants :

**Pour l'API** :

- Exécution non-root, UID 1000, GID 1000
- Système de fichiers en lecture seule
- Aucune escalade de privilèges
- Toutes les capabilities retirées
- Volume `emptyDir` monté sur `/tmp`

**Pour le frontend** :

- Exécution non-root, UID 1001, GID 1001
- Système de fichiers en lecture seule
- Aucune escalade de privilèges
- Toutes les capabilities retirées
- Volumes `emptyDir` montés sur `/tmp` et `/var/cache/nginx`

### 2.4 Configuration des Pod Security Standards

Appliquez les Pod Security Standards sur le namespace `dev` :

1. D'abord en mode `warn` et `audit` au niveau `restricted`
2. Vérifiez qu'aucun avertissement n'apparaît lors du déploiement
3. Passez en mode `enforce` au niveau `restricted`

## Étape 3 : Création du chart Helm

### 3.1 Initialisation du chart

Créez un chart Helm nommé `filrouge` avec la commande
`helm create`. Nettoyez les fichiers générés par défaut et
remplacez-les par vos propres templates.

Le chart doit contenir les templates suivants :

- `deployment-api.yaml`
- `deployment-frontend.yaml`
- `service-api.yaml`
- `service-frontend.yaml`
- `serviceaccount.yaml` (API et frontend)
- `ingress.yaml` (conditionnel via `ingress.enabled`)

### 3.2 Rédaction du fichier values.yaml

Créez un fichier `values.yaml` complet incluant :

- Configuration de l'API : image, réplicas, port, ressources,
  SecurityContext
- Configuration du frontend : image, réplicas, port, ressources,
  SecurityContext
- Configuration de l'Ingress : host, paths, className
- Configuration des ServiceAccounts

### 3.3 Fichiers de valeurs par environnement

Créez deux fichiers de valeurs :

- `values-dev.yaml` : 1 réplica API, 1 réplica frontend, tag
  `latest`, ressources réduites, Ingress sur
  `dev.filrouge.local`
- `values-prod.yaml` : 3 réplicas API, 2 réplicas frontend, tag
  `1.0.0`, ressources augmentées, Ingress sur
  `filrouge.example.com`

### 3.4 Validation et déploiement

1. Vérifiez la syntaxe avec `helm lint`
2. Générez les manifestes avec `helm template` pour les deux
   environnements et vérifiez visuellement le résultat
3. Installez le chart en environnement dev
4. Vérifiez que tous les composants sont opérationnels
5. Mettez à jour la release en changeant le nombre de réplicas
   de l'API à 2
6. Vérifiez l'historique des révisions
7. Faites un rollback vers la révision 1

## Étape 4 : Vérification et synthèse

### 4.1 Vérification de bout en bout

Réalisez les vérifications suivantes :

1. L'application est accessible via l'Ingress (ou port-forward)
2. Les métriques des pods applicatifs apparaissent dans Grafana
3. Les pods tournent avec les SecurityContexts restrictifs
   (`kubectl get pod -o yaml | grep security`)
4. Les ServiceAccounts sont correctement associés
5. Le chart Helm peut être mis à jour et annulé sans interruption

### 4.2 Documentation

Rédigez un court document (1 page) qui résume :

- L'architecture d'observabilité mise en place
- Les mesures de sécurité appliquées
- La structure du chart Helm et les différences entre les
  environnements dev et prod

## Correction du TP {collapsible="true"}

### Étape 1 : Observabilité

**1.1 Installation** :

```bash
# Ajout du repository
helm repo add prometheus-community \
  https://prometheus-community.github.io/\
helm-charts
helm repo update

# Installation
helm install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.adminPassword=FilRouge2024 \
  --set prometheus.prometheusSpec.\
retention=7d \
  --set prometheus.prometheusSpec.\
storageSpec=null

# Vérification
kubectl get pods -n monitoring
```

**1.2 Accès à Grafana** :

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80
# Ouvrir http://localhost:3000
# Login : admin / FilRouge2024
```

**1.3 Requêtes PromQL** :

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-kube-prometheus-prometheus \
  9090:9090
```

```promql
-- Nombre de pods par namespace
count(kube_pod_info) by (namespace)

-- Utilisation CPU par noeud (%)
100 - (avg by (instance) (
  rate(
    node_cpu_seconds_total{mode="idle"}[5m]
  )
) * 100)

-- Mémoire disponible par noeud (Mo)
node_memory_MemAvailable_bytes / 1024 / 1024
```

### Étape 2 : Sécurité

**2.1 et 2.2 : ServiceAccounts et RBAC** :

```yaml
# security.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: api-sa
  namespace: dev
automountServiceAccountToken: false
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: frontend-sa
  namespace: dev
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: api-role
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["configmaps", "secrets"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: api-binding
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: api-sa
    namespace: dev
roleRef:
  kind: Role
  name: api-role
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: frontend-role
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: frontend-binding
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: frontend-sa
    namespace: dev
roleRef:
  kind: Role
  name: frontend-role
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f security.yaml
```

**2.3 : Deployment sécurisé de l'API** :

```yaml
# deployment-api.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: filrouge
      component: api
  template:
    metadata:
      labels:
        app: filrouge
        component: api
    spec:
      serviceAccountName: api-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
      containers:
        - name: api
          image: mon-api:1.0.0
          ports:
            - containerPort: 3000
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

**Deployment sécurisé du frontend** :

```yaml
# deployment-frontend.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: dev
spec:
  replicas: 1
  selector:
    matchLabels:
      app: filrouge
      component: frontend
  template:
    metadata:
      labels:
        app: filrouge
        component: frontend
    spec:
      serviceAccountName: frontend-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        runAsGroup: 1001
        fsGroup: 1001
      containers:
        - name: frontend
          image: mon-front:1.0.0
          ports:
            - containerPort: 80
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          volumeMounts:
            - name: tmp
              mountPath: /tmp
            - name: cache
              mountPath: /var/cache/nginx
      volumes:
        - name: tmp
          emptyDir: {}
        - name: cache
          emptyDir: {}
```

**2.4 : Pod Security Standards** :

```bash
# Mode warn + audit d'abord
kubectl label namespace dev \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted

# Redéployer pour vérifier
kubectl apply -f deployment-api.yaml
kubectl apply -f deployment-frontend.yaml

# Si aucun avertissement, passer en enforce
kubectl label namespace dev \
  pod-security.kubernetes.io/\
enforce=restricted
```

### Étape 3 : Chart Helm

La structure complète du chart est documentée dans la correction de
l'exercice final de la partie 12.3. Pour le déploiement :

```bash
# Lint
helm lint filrouge/

# Template dev
helm template filrouge-dev filrouge/ \
  -f values-dev.yaml

# Installation dev
helm install filrouge-dev filrouge/ \
  --namespace dev \
  --create-namespace \
  -f values-dev.yaml

# Mise à jour (2 réplicas API)
helm upgrade filrouge-dev filrouge/ \
  --namespace dev \
  -f values-dev.yaml \
  --set api.replicaCount=2

# Historique
helm history filrouge-dev -n dev

# Rollback
helm rollback filrouge-dev 1 -n dev
```

### Étape 4 : Vérification

```bash
# Vérifier les pods
kubectl get pods -n dev -o wide

# Vérifier les SecurityContexts
kubectl get pod -n dev \
  -l component=api \
  -o jsonpath='{.items[0].spec.containers[0]\
.securityContext}'

# Vérifier les ServiceAccounts
kubectl get pod -n dev \
  -l component=api \
  -o jsonpath='{.items[0].spec\
.serviceAccountName}'

# Vérifier les métriques dans Grafana
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80
# Naviguer vers le dashboard Namespace (Pods)
# et sélectionner le namespace dev
```
