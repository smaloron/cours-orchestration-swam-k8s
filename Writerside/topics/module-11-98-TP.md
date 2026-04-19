# TP : déploiement sécurisé de l'application fil rouge avec réseau, stockage et configuration

## Introduction

### Contexte du TP

Votre équipe vient de terminer le développement de l'application
fil rouge : un frontend React, une API Node.js, une base de données
PostgreSQL et un cache Redis. Jusqu'ici, les déploiements de test
utilisaient des configurations en dur dans les manifestes, pas de
stockage persistant, et un réseau grand ouvert.

Le chef de projet vous demande de préparer le déploiement pour
l'environnement de pré-production. Les exigences sont claires :
configuration externalisée, données persistantes, accès réseau
sécurisé et point d'entrée HTTP unique via Ingress. Vous allez
assembler toutes les compétences acquises dans ce module pour
livrer une infrastructure Kubernetes prête pour la production.

### Objectifs du TP

- Configurer un stockage NFS persistant pour PostgreSQL et Redis
- Externaliser la configuration applicative dans des ConfigMaps et
  Secrets
- Mettre en place un Ingress pour l'exposition HTTP
- Sécuriser les communications avec des NetworkPolicies
- Valider le bon fonctionnement de bout en bout

### Durée estimée

2 heures

### Prérequis techniques

- Cluster Kubernetes multi-nœuds opérationnel sur Multipass
  (1 control-plane + 2 workers)
- CNI Calico installé (nécessaire pour les NetworkPolicies)
- NGINX Ingress Controller installé
- Serveur NFS configuré sur le nœud control-plane
- `kubectl` configuré sur la machine hôte
- Images Docker disponibles : `nginx:alpine`, `node:20-alpine`
  (ou toute API de test), `postgres:16`, `redis:7-alpine`

## Étape 1 : préparation du namespace et du stockage

### 1.1 Création du namespace

Créez un namespace `preprod` dédié à ce déploiement. Ajoutez les
labels suivants au namespace :

- `env: preprod`
- `team: filrouge`

Vérifiez la création avec `kubectl get namespace preprod --show-labels`.

### 1.2 Configuration NFS

Sur le nœud `control-plane`, créez les répertoires NFS suivants
si ce n'est pas déjà fait :

- `/srv/nfs/preprod/postgres`
- `/srv/nfs/preprod/redis`

Assurez-vous que les exports NFS sont correctement configurés et
actifs.

### 1.3 Création des PersistentVolumes et PersistentVolumeClaims

Créez les ressources de stockage suivantes :

- PV `pv-preprod-postgres` : 5 Gi, RWO, Retain, chemin NFS
  `/srv/nfs/preprod/postgres`
- PVC `postgres-data` dans le namespace `preprod` : 5 Gi, RWO
- PV `pv-preprod-redis` : 1 Gi, RWO, Retain, chemin NFS
  `/srv/nfs/preprod/redis`
- PVC `redis-data` dans le namespace `preprod` : 1 Gi, RWO

Vérifiez que les PVC passent en statut `Bound`.

## Étape 2 : configuration externalisée

### 2.1 ConfigMap applicative

Créez une ConfigMap `app-config` dans le namespace `preprod`
contenant :

| Clé | Valeur |
|-----|--------|
| `DATABASE_HOST` | `postgres` |
| `DATABASE_PORT` | `5432` |
| `DATABASE_NAME` | `filrouge_preprod` |
| `REDIS_HOST` | `redis` |
| `REDIS_PORT` | `6379` |
| `NODE_ENV` | `preprod` |

### 2.2 ConfigMap Nginx

Créez une ConfigMap `nginx-config` contenant un fichier
`default.conf` qui :

- Sert les fichiers statiques du frontend sur `/`
- Proxifie les requêtes `/api` vers le service `api` sur le
  port 3000
- Ajoute les en-têtes `X-Real-IP` et `Host` au proxy

### 2.3 Secret

Créez un Secret `app-secrets` dans le namespace `preprod`
contenant :

| Clé | Valeur |
|-----|--------|
| `DATABASE_USER` | `preprod_user` |
| `DATABASE_PASSWORD` | `Pr3pr0d!S3cure2025` |
| `REDIS_PASSWORD` | `R3d1sPr3pr0d` |

Utilisez la méthode de votre choix (impérative ou déclarative
avec `stringData`).

## Étape 3 : déploiement des services

### 3.1 PostgreSQL

Déployez PostgreSQL avec les spécifications suivantes :

- 1 réplica
- Image `postgres:16`
- Variables d'environnement `POSTGRES_USER`, `POSTGRES_PASSWORD`
  et `POSTGRES_DB` injectées depuis le Secret et la ConfigMap
- Volume persistant monté sur `/var/lib/postgresql/data` avec
  `subPath: pgdata`
- Service ClusterIP sur le port 5432

### 3.2 Redis

Déployez Redis avec les spécifications suivantes :

- 1 réplica
- Image `redis:7-alpine`
- Commande de démarrage avec authentification :
  `redis-server --requirepass $(REDIS_PASSWORD)`
- Variable `REDIS_PASSWORD` injectée depuis le Secret
- Volume persistant monté sur `/data`
- Service ClusterIP sur le port 6379

### 3.3 API

Déployez l'API avec les spécifications suivantes :

- 2 réplicas
- Image de votre choix (par exemple `node:20-alpine` avec une
  commande simple ou une image d'API de test)
- Toutes les variables de la ConfigMap `app-config` et du Secret
  `app-secrets` injectées via `envFrom`
- Service ClusterIP sur le port 3000

### 3.4 Frontend

Déployez le frontend avec les spécifications suivantes :

- 1 réplica
- Image `nginx:alpine`
- Fichier de configuration Nginx monté depuis la ConfigMap
  `nginx-config`
- Service ClusterIP sur le port 80

## Étape 4 : Ingress et NetworkPolicies

### 4.1 Ingress

Créez un Ingress `filrouge-ingress` dans le namespace `preprod`
qui :

- Utilise le host `filrouge.preprod.local`
- Route `/api` vers le service `api` (port 3000)
- Route `/` vers le service `front` (port 80)

Ajoutez l'entrée correspondante dans votre fichier `/etc/hosts`.

Testez l'accès au frontend et à l'API via le navigateur ou `curl`.

### 4.2 NetworkPolicies

Sécurisez le namespace `preprod` en appliquant le principe du
moindre privilège :

1. Politique "deny all" pour tout le trafic Ingress et Egress
2. Autorisation du DNS pour tous les pods
3. L'Ingress Controller (namespace `ingress-nginx`) peut accéder
   au frontend (port 80) et à l'API (port 3000)
4. L'API peut accéder à PostgreSQL (port 5432) et Redis (port 6379)
5. Aucune autre communication n'est autorisée

Testez les flux autorisés et refusés pour valider vos politiques.

## Étape 5 : validation et tests

### 5.1 Tests fonctionnels

Vérifiez le bon fonctionnement de chaque composant :

```bash
# PostgreSQL : connexion depuis l'API
kubectl exec -it deploy/api -n preprod \
  -- nc -zv postgres 5432

# Redis : connexion depuis l'API
kubectl exec -it deploy/api -n preprod \
  -- nc -zv redis 6379

# Frontend : accès via Ingress
curl http://filrouge.preprod.local:<nodeport>/

# API : accès via Ingress
curl http://filrouge.preprod.local:<nodeport>/api
```

### 5.2 Tests de sécurité

Vérifiez que les NetworkPolicies bloquent les flux non autorisés :

```bash
# Le frontend NE DOIT PAS pouvoir accéder à PostgreSQL
kubectl exec -it deploy/front -n preprod \
  -- wget -qO- --timeout=3 postgres:5432

# Un pod de test NE DOIT PAS pouvoir accéder à l'API
kubectl run test --rm -it \
  --image=busybox \
  --restart=Never \
  -n default \
  -- wget -qO- --timeout=3 \
  http://api.preprod.svc.cluster.local:3000
```

### 5.3 Test de persistance

Vérifiez la persistance des données PostgreSQL :

```bash
# Insérer des données de test
kubectl exec -it deploy/postgres -n preprod \
  -- psql -U preprod_user -d filrouge_preprod \
  -c "CREATE TABLE test(id serial, msg text);"
kubectl exec -it deploy/postgres -n preprod \
  -- psql -U preprod_user -d filrouge_preprod \
  -c "INSERT INTO test(msg) VALUES('persistant');"

# Supprimer le pod PostgreSQL
kubectl delete pod -l app=postgres -n preprod

# Attendre le redémarrage, puis vérifier
kubectl exec -it deploy/postgres -n preprod \
  -- psql -U preprod_user -d filrouge_preprod \
  -c "SELECT * FROM test;"
```

Les données doivent être présentes après le redémarrage du pod.

## Correction du TP {collapsible="true"}

### Étape 1 : namespace et stockage

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: preprod
  labels:
    env: preprod
    team: filrouge
---
# storage.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-preprod-postgres
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  nfs:
    server: 192.168.64.10
    path: /srv/nfs/preprod/postgres
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-preprod-redis
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  nfs:
    server: 192.168.64.10
    path: /srv/nfs/preprod/redis
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  namespace: preprod
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-data
  namespace: preprod
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

### Étape 2 : configuration

```yaml
# configmaps.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: preprod
data:
  DATABASE_HOST: "postgres"
  DATABASE_PORT: "5432"
  DATABASE_NAME: "filrouge_preprod"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
  NODE_ENV: "preprod"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
  namespace: preprod
data:
  default.conf: |
    server {
        listen 80;
        server_name localhost;

        location / {
            root /usr/share/nginx/html;
            index index.html;
            try_files $uri $uri/ /index.html;
        }

        location /api {
            proxy_pass http://api:3000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP
              $remote_addr;
        }
    }
---
# secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: preprod
type: Opaque
stringData:
  DATABASE_USER: "preprod_user"
  DATABASE_PASSWORD: "Pr3pr0d!S3cure2025"
  REDIS_PASSWORD: "R3d1sPr3pr0d"
```

### Étape 3 : déploiements et services

```yaml
# postgres.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: preprod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: DATABASE_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: DATABASE_PASSWORD
            - name: POSTGRES_DB
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: DATABASE_NAME
          volumeMounts:
            - name: pg-data
              mountPath: /var/lib/postgresql/data
              subPath: pgdata
      volumes:
        - name: pg-data
          persistentVolumeClaim:
            claimName: postgres-data
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: preprod
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
---
# redis.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: preprod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          ports:
            - containerPort: 6379
          command:
            - "redis-server"
          args:
            - "--requirepass"
            - "$(REDIS_PASSWORD)"
          env:
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: REDIS_PASSWORD
          volumeMounts:
            - name: redis-data
              mountPath: /data
      volumes:
        - name: redis-data
          persistentVolumeClaim:
            claimName: redis-data
---
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: preprod
spec:
  type: ClusterIP
  selector:
    app: redis
  ports:
    - port: 6379
      targetPort: 6379
---
# api.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: preprod
spec:
  replicas: 2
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
          image: node:20-alpine
          ports:
            - containerPort: 3000
          command:
            - "node"
            - "-e"
            - |
              const http = require('http');
              const server = http.createServer(
                (req, res) => {
                  res.writeHead(200);
                  res.end(JSON.stringify({
                    status: 'ok',
                    env: process.env.NODE_ENV
                  }));
                }
              );
              server.listen(3000);
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secrets
---
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: preprod
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - port: 3000
      targetPort: 3000
---
# front.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: front
  namespace: preprod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: front
  template:
    metadata:
      labels:
        app: front
    spec:
      containers:
        - name: front
          image: nginx:alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: nginx-conf
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
      volumes:
        - name: nginx-conf
          configMap:
            name: nginx-config
---
apiVersion: v1
kind: Service
metadata:
  name: front
  namespace: preprod
spec:
  type: ClusterIP
  selector:
    app: front
  ports:
    - port: 80
      targetPort: 80
```

### Étape 4 : Ingress et NetworkPolicies

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: filrouge-ingress
  namespace: preprod
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: filrouge.preprod.local
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 3000
          - path: /
            pathType: Prefix
            backend:
              service:
                name: front
                port:
                  number: 80
---
# network-policies.yaml
# 1. Deny all
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: preprod
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# 2. Allow DNS
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: preprod
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector: {}
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
---
# 3. Ingress Controller vers front et API
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-controller
  namespace: preprod
spec:
  podSelector:
    matchExpressions:
      - key: app
        operator: In
        values:
          - front
          - api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - port: 80
          protocol: TCP
        - port: 3000
          protocol: TCP
---
# 4. API vers PostgreSQL et Redis (ingress)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-datastores
  namespace: preprod
spec:
  podSelector:
    matchExpressions:
      - key: app
        operator: In
        values:
          - postgres
          - redis
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - port: 5432
          protocol: TCP
        - port: 6379
          protocol: TCP
---
# 5. API egress vers datastores
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-egress
  namespace: preprod
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - port: 5432
          protocol: TCP
    - to:
        - podSelector:
            matchLabels:
              app: redis
      ports:
        - port: 6379
          protocol: TCP
```

### Commandes de déploiement

```bash
# Appliquer dans l'ordre
kubectl apply -f namespace.yaml
kubectl apply -f storage.yaml
kubectl apply -f configmaps.yaml
kubectl apply -f secrets.yaml
kubectl apply -f postgres.yaml
kubectl apply -f redis.yaml
kubectl apply -f api.yaml
kubectl apply -f front.yaml
kubectl apply -f ingress.yaml
kubectl apply -f network-policies.yaml

# Vérifier l'état global
kubectl get all -n preprod
kubectl get pvc -n preprod
kubectl get ingress -n preprod
kubectl get networkpolicy -n preprod
```

### Résultats attendus

Tous les pods doivent être en statut `Running`, les PVC en
`Bound`, et l'Ingress doit afficher l'adresse du contrôleur.
Les tests de sécurité (étape 5.2) doivent montrer un timeout pour
les connexions non autorisées et un succès pour les connexions
autorisées. Le test de persistance (étape 5.3) doit confirmer que
les données survivent au redémarrage du pod PostgreSQL.
