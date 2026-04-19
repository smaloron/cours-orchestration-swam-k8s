# TP : déploiement avancé de l'application fil rouge

## Introduction

### Contexte du TP

Votre entreprise développe une application web composée de trois
micro-services : un frontend React, une API Node.js et une base de
données PostgreSQL. L'application a été déployée avec des
Deployments basiques dans le module précédent. Votre responsable
technique vous demande maintenant de la rendre « production-ready »
en ajoutant : des workloads adaptés à chaque composant, des probes
de santé sur tous les services, un autoscaling sur l'API pour
absorber les pics de trafic, et un déploiement canary pour tester
une nouvelle version de l'API en toute sécurité.

Ce TP met en pratique l'ensemble des notions vues dans ce module.
Vous travaillerez sur le cluster Kubernetes multi-nœuds mis en
place avec Multipass dans le module 9.

### Objectifs du TP

- Déployer PostgreSQL en StatefulSet avec un volume persistant
- Configurer les trois types de probes sur l'API et le frontend
- Mettre en place un HPA sur l'API
- Implémenter un déploiement canary de l'API
- Déployer un DaemonSet de collecte de logs

### Durée estimée

3 heures

### Prérequis techniques

- Cluster Kubernetes multi-nœuds opérationnel (1 control plane +
  2 workers)
- kubectl configuré et connecté au cluster
- metrics-server installé et fonctionnel
- Namespace `filrouge` créé
- Images Docker disponibles : `nginx:1.27-alpine`,
  `node:20-alpine`, `postgres:16-alpine`, `busybox:1.36`

## Étape 1 : mise en place de l'infrastructure de base

### 1.1 Création du namespace et des secrets

Commencez par créer le namespace dédié et les secrets nécessaires
au fonctionnement de l'application.

Créez un fichier `00-namespace.yaml` contenant :

- Un Namespace nommé `filrouge`
- Un Secret nommé `pg-credentials` dans ce namespace, contenant
  les clés `POSTGRES_USER` (valeur : `filrouge_user`),
  `POSTGRES_PASSWORD` (valeur : `SecureP@ss2024`) et
  `POSTGRES_DB` (valeur : `filrouge_db`)

Appliquez les manifestes et vérifiez que le namespace et le secret
sont bien créés.

### 1.2 Déploiement de PostgreSQL en StatefulSet

La base de données PostgreSQL nécessite un stockage persistant et
une identité réseau stable. Créez un fichier `01-postgres.yaml`
contenant :

- Un Service headless nommé `postgres-headless` sur le port 5432
- Un StatefulSet nommé `postgres` avec :
  - 1 réplica
  - L'image `postgres:16-alpine`
  - Les variables d'environnement issues du Secret `pg-credentials`
  - La variable `PGDATA` pointant vers
    `/var/lib/postgresql/data/pgdata`
  - Un `volumeClaimTemplate` demandant 2 Gi en `ReadWriteOnce`
  - Une startup probe TCP sur le port 5432 (failureThreshold: 30,
    periodSeconds: 5)
  - Une liveness probe TCP sur le port 5432 (periodSeconds: 15,
    failureThreshold: 3)
  - Des requests de 100m CPU et 128Mi mémoire, des limits de
    500m CPU et 256Mi mémoire

Déployez et vérifiez que le pod `postgres-0` est en état `Running`
et que le PVC est créé.

## Étape 2 : déploiement de l'API avec probes et autoscaling

### 2.1 Deployment de l'API

Créez un fichier `02-api.yaml` contenant un Deployment nommé
`api-filrouge` avec :

- 3 réplicas
- L'image `node:20-alpine` avec la commande
  `["node", "-e", "..."]` simulant un serveur HTTP sur le port
  3000 (vous pouvez utiliser le serveur HTTP minimal suivant) :

```javascript
const http = require('http');
const server = http.createServer((req, res) => {
  if (req.url === '/healthz') {
    res.writeHead(200);
    res.end('OK');
  } else if (req.url === '/ready') {
    res.writeHead(200);
    res.end('Ready');
  } else if (req.url === '/version') {
    res.writeHead(200);
    res.end('v1.0');
  } else {
    // Simuler du travail CPU
    let sum = 0;
    for (let i = 0; i < 1000000; i++) {
      sum += Math.sqrt(i);
    }
    res.writeHead(200);
    res.end('API v1.0 - ' + sum);
  }
});
server.listen(3000);
```

- Une startup probe HTTP GET sur `/healthz` port 3000
  (failureThreshold: 12, periodSeconds: 5)
- Une liveness probe HTTP GET sur `/healthz` port 3000
  (periodSeconds: 10, failureThreshold: 3)
- Une readiness probe HTTP GET sur `/ready` port 3000
  (periodSeconds: 5, failureThreshold: 3, successThreshold: 2)
- Des requests de 100m CPU et 64Mi mémoire, des limits de 300m
  CPU et 128Mi mémoire
- Un label `version: v1.0` sur le template

Créez également un Service `api-service` de type ClusterIP
exposant le port 80 vers le port 3000, sélectionnant les pods
avec le label `app: api-filrouge`.

### 2.2 Configuration du HPA

Créez un fichier `03-hpa.yaml` contenant un
HorizontalPodAutoscaler pour le Deployment `api-filrouge` :

- Minimum 2 réplicas, maximum 8
- Cible : 50 % d'utilisation CPU moyenne
- Comportement de scale up : stabilisation 30 secondes, maximum
  3 pods ajoutés par minute
- Comportement de scale down : stabilisation 300 secondes, maximum
  1 pod retiré par minute

Déployez le HPA et vérifiez que la métrique CPU est bien collectée
avec `kubectl get hpa -n filrouge`.

### 2.3 Test de l'autoscaling

Générez de la charge sur l'API pour observer le scaling :

```bash
kubectl run load-test -n filrouge --rm -it \
  --image=busybox:1.36 -- sh -c '
  while true; do
    wget -q -O- http://api-service:80/;
    done'
```

Dans un second terminal, observez :

```bash
kubectl get hpa -n filrouge -w
kubectl get pods -n filrouge -w
```

Notez le nombre de réplicas atteint sous charge. Arrêtez la
charge et observez le scale down progressif.

## Étape 3 : déploiement canary de l'API v2

### 3.1 Préparation de la version canary

L'équipe a développé une v2 de l'API. Vous devez la tester en
conditions réelles en exposant seulement 10 % du trafic à la
nouvelle version.

Créez un fichier `04-canary.yaml` contenant :

- Modification du Deployment `api-filrouge` existant : ajoutez un
  label `track: stable` sur le template et réduisez les réplicas
  à 9
- Un nouveau Deployment `api-canary` avec :
  - 1 réplica
  - L'image `node:20-alpine` avec un serveur similaire mais
    retournant `v2.0` sur l'endpoint `/version`
  - Les mêmes probes que l'API stable
  - Le label `track: canary` sur le template
  - Le label `app: api-filrouge` identique à l'API stable

Le Service `api-service` existant sélectionne `app: api-filrouge`
sans distinction de `track` — il routera naturellement vers les
deux Deployments proportionnellement au nombre de pods.

### 3.2 Validation du canary

Testez la répartition du trafic :

```bash
kubectl run test-canary -n filrouge --rm -it \
  --image=busybox:1.36 -- sh -c '
  for i in $(seq 1 100); do
    wget -q -O- \
      http://api-service:80/version 2>/dev/null
    echo ""
  done | sort | uniq -c'
```

Vérifiez que vous obtenez environ 90 réponses `v1.0` et 10
réponses `v2.0`.

### 3.3 Promotion ou rollback

Si le canary est satisfaisant, procédez à la promotion :

- Scalez `api-canary` à 10 réplicas
- Scalez `api-filrouge` à 0 réplicas

Si un problème est détecté, procédez au rollback :

- Supprimez le Deployment `api-canary`
- Remettez `api-filrouge` à 10 réplicas

## Étape 4 : DaemonSet de collecte de logs et CronJob

### 4.1 DaemonSet de collecte de logs

Créez un fichier `05-monitoring.yaml` contenant un DaemonSet
nommé `log-collector` :

- Image `busybox:1.36`
- Commande simulant une collecte de logs :
  `sh -c "while true; do echo \"[$(date)] Collecte logs nœud $(hostname)\"; sleep 60; done"`
- Montage de `/var/log` du nœud en lecture seule
- Requests de 25m CPU et 32Mi mémoire

Vérifiez qu'un pod tourne sur chaque nœud worker.

### 4.2 CronJob de rapport quotidien

Ajoutez au même fichier un CronJob nommé `daily-report` :

- Planification : tous les jours à 6 h du matin
- Image `busybox:1.36`
- Commande :
  `sh -c "echo Rapport du $(date +%F) - Pods actifs dans filrouge && wget -q -O- http://api-service:80/version"`
- Conservation de 3 Jobs réussis et 1 échoué
- Interdiction des exécutions concurrentes

Déclenchez manuellement le CronJob pour tester :

```bash
kubectl create job --from=cronjob/daily-report \
  test-report -n filrouge
```

Vérifiez les logs du Job créé.

## Correction du TP {collapsible="true"}

### Étape 1

**00-namespace.yaml** :

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: filrouge
---
apiVersion: v1
kind: Secret
metadata:
  name: pg-credentials
  namespace: filrouge
type: Opaque
stringData:
  POSTGRES_USER: filrouge_user
  POSTGRES_PASSWORD: "SecureP@ss2024"
  POSTGRES_DB: filrouge_db
```

**01-postgres.yaml** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: filrouge
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: filrouge
spec:
  serviceName: postgres-headless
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
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: pg-credentials
                  key: POSTGRES_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: pg-credentials
                  key: POSTGRES_PASSWORD
            - name: POSTGRES_DB
              valueFrom:
                secretKeyRef:
                  name: pg-credentials
                  key: POSTGRES_DB
            - name: PGDATA
              value: >-
                /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: pg-data
              mountPath: >-
                /var/lib/postgresql/data
          startupProbe:
            tcpSocket:
              port: 5432
            failureThreshold: 30
            periodSeconds: 5
          livenessProbe:
            tcpSocket:
              port: 5432
            periodSeconds: 15
            failureThreshold: 3
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
  volumeClaimTemplates:
    - metadata:
        name: pg-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 2Gi
```

### Étape 2

**02-api.yaml** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-filrouge
  namespace: filrouge
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-filrouge
  template:
    metadata:
      labels:
        app: api-filrouge
        version: v1.0
    spec:
      containers:
        - name: api
          image: node:20-alpine
          command:
            - node
            - -e
            - |
              const http = require('http');
              const srv = http.createServer(
                (req, res) => {
                if (req.url === '/healthz') {
                  res.writeHead(200);
                  res.end('OK');
                } else if (
                  req.url === '/ready'
                ) {
                  res.writeHead(200);
                  res.end('Ready');
                } else if (
                  req.url === '/version'
                ) {
                  res.writeHead(200);
                  res.end('v1.0');
                } else {
                  let s = 0;
                  for (
                    let i = 0;
                    i < 1000000;
                    i++
                  ) { s += Math.sqrt(i); }
                  res.writeHead(200);
                  res.end('API v1.0 - ' + s);
                }
              });
              srv.listen(3000);
          ports:
            - containerPort: 3000
          startupProbe:
            httpGet:
              path: /healthz
              port: 3000
            failureThreshold: 12
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 3000
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            periodSeconds: 5
            failureThreshold: 3
            successThreshold: 2
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "300m"
              memory: "128Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: api-service
  namespace: filrouge
spec:
  selector:
    app: api-filrouge
  ports:
    - port: 80
      targetPort: 3000
```

**03-hpa.yaml** :

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-filrouge-hpa
  namespace: filrouge
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-filrouge
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Pods
          value: 3
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Pods
          value: 1
          periodSeconds: 60
```

### Étape 3

**04-canary.yaml** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-filrouge
  namespace: filrouge
spec:
  replicas: 9
  selector:
    matchLabels:
      app: api-filrouge
      track: stable
  template:
    metadata:
      labels:
        app: api-filrouge
        track: stable
        version: v1.0
    spec:
      containers:
        - name: api
          image: node:20-alpine
          command:
            - node
            - -e
            - |
              const http = require('http');
              const srv = http.createServer(
                (req, res) => {
                if (req.url === '/healthz') {
                  res.writeHead(200);
                  res.end('OK');
                } else if (
                  req.url === '/ready'
                ) {
                  res.writeHead(200);
                  res.end('Ready');
                } else if (
                  req.url === '/version'
                ) {
                  res.writeHead(200);
                  res.end('v1.0');
                } else {
                  let s = 0;
                  for (
                    let i = 0;
                    i < 1000000;
                    i++
                  ) { s += Math.sqrt(i); }
                  res.writeHead(200);
                  res.end('API v1.0 - ' + s);
                }
              });
              srv.listen(3000);
          ports:
            - containerPort: 3000
          startupProbe:
            httpGet:
              path: /healthz
              port: 3000
            failureThreshold: 12
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 3000
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            periodSeconds: 5
            failureThreshold: 3
            successThreshold: 2
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "300m"
              memory: "128Mi"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-canary
  namespace: filrouge
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api-filrouge
      track: canary
  template:
    metadata:
      labels:
        app: api-filrouge
        track: canary
        version: v2.0
    spec:
      containers:
        - name: api
          image: node:20-alpine
          command:
            - node
            - -e
            - |
              const http = require('http');
              const srv = http.createServer(
                (req, res) => {
                if (req.url === '/healthz') {
                  res.writeHead(200);
                  res.end('OK');
                } else if (
                  req.url === '/ready'
                ) {
                  res.writeHead(200);
                  res.end('Ready');
                } else if (
                  req.url === '/version'
                ) {
                  res.writeHead(200);
                  res.end('v2.0');
                } else {
                  let s = 0;
                  for (
                    let i = 0;
                    i < 1000000;
                    i++
                  ) { s += Math.sqrt(i); }
                  res.writeHead(200);
                  res.end('API v2.0 - ' + s);
                }
              });
              srv.listen(3000);
          ports:
            - containerPort: 3000
          startupProbe:
            httpGet:
              path: /healthz
              port: 3000
            failureThreshold: 12
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 3000
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            periodSeconds: 5
            failureThreshold: 3
            successThreshold: 2
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "300m"
              memory: "128Mi"
```

**Commandes de promotion** :

```bash
kubectl scale deployment api-canary \
  -n filrouge --replicas=10
kubectl scale deployment api-filrouge \
  -n filrouge --replicas=0
```

**Commandes de rollback** :

```bash
kubectl delete deployment api-canary -n filrouge
kubectl scale deployment api-filrouge \
  -n filrouge --replicas=10
```

### Étape 4

**05-monitoring.yaml** :

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-collector
  namespace: filrouge
spec:
  selector:
    matchLabels:
      app: log-collector
  template:
    metadata:
      labels:
        app: log-collector
    spec:
      containers:
        - name: collector
          image: busybox:1.36
          command:
            - sh
            - -c
            - >
              while true; do
                echo "[$(date)] Collecte logs
                noeud $(hostname)";
                sleep 60;
              done
          volumeMounts:
            - name: host-logs
              mountPath: /var/log
              readOnly: true
          resources:
            requests:
              cpu: "25m"
              memory: "32Mi"
            limits:
              cpu: "50m"
              memory: "64Mi"
      volumes:
        - name: host-logs
          hostPath:
            path: /var/log
---
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-report
  namespace: filrouge
spec:
  schedule: "0 6 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: reporter
              image: busybox:1.36
              command:
                - sh
                - -c
                - >
                  echo "Rapport du
                  $(date +%F)" &&
                  echo "Pods actifs
                  dans filrouge" &&
                  wget -q -O-
                  http://api-service:80/version
              resources:
                limits:
                  memory: "32Mi"
                  cpu: "50m"
```

**Vérifications finales** :

```bash
# Vérifier tous les workloads
kubectl get all -n filrouge

# Vérifier les DaemonSet pods
kubectl get pods -n filrouge \
  -l app=log-collector -o wide

# Tester le CronJob
kubectl create job \
  --from=cronjob/daily-report \
  test-report -n filrouge
kubectl logs job/test-report -n filrouge
```
