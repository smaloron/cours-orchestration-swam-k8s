# ConfigMaps et Secrets

## Introduction

Ouvrez n'importe quel projet applicatif en entreprise et cherchez
le fichier de configuration : vous y trouverez des URL de bases
de données, des clés d'API, des mots de passe. Maintenant, imaginez
que ces valeurs soient codées en dur dans votre image Docker. Pour
changer l'URL de la base entre l'environnement de développement et
la production, il faudrait reconstruire l'image entière. Et pour
les mots de passe, ils seraient visibles par quiconque a accès à
l'image. Impensable.

C'est comme si un chef cuisinier gravait la recette directement
sur chaque casserole. Impossible de réutiliser la casserole pour
une autre recette, et tout le monde dans la cuisine peut lire les
ingrédients secrets. La bonne pratique, c'est d'écrire les
recettes courantes sur un tableau visible (les ConfigMaps) et de
garder les recettes secrètes dans un coffre-fort à accès restreint
(les Secrets).

Kubernetes propose deux objets pour externaliser la configuration :
les ConfigMaps pour les données non sensibles et les Secrets pour
les données confidentielles.

### ConfigMap : la configuration en clair

À quoi sert une ConfigMap et comment l'utiliser dans vos
déploiements ? Les ConfigMaps stockent des données de configuration
sous forme de paires clé-valeur ou de fichiers entiers, et les
injectent dans vos pods sans modifier l'image Docker.

Les cas d'usage typiques : URL de services externes, paramètres
d'application, fichiers de configuration (nginx.conf, application
.properties), variables d'environnement spécifiques à un
environnement.

Il existe plusieurs façons de créer une ConfigMap.

**Création impérative** (utile pour du prototypage rapide) :

```bash
# Depuis des valeurs littérales
kubectl create configmap app-config \
  --from-literal=DATABASE_HOST=postgres \
  --from-literal=DATABASE_PORT=5432 \
  --from-literal=REDIS_HOST=redis \
  -n production

# Depuis un fichier
kubectl create configmap nginx-config \
  --from-file=nginx.conf \
  -n production

# Depuis un répertoire entier
kubectl create configmap app-configs \
  --from-file=config/ \
  -n production
```

**Création déclarative** (recommandée pour la production) :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  DATABASE_HOST: "postgres"
  DATABASE_PORT: "5432"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
  LOG_LEVEL: "info"
```

Pour stocker un fichier de configuration complet, utilisez la
syntaxe multi-lignes YAML :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
  namespace: production
data:
  nginx.conf: |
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
        }
    }
```

**Injection dans un pod** : deux méthodes principales.

Méthode 1 — Variables d'environnement :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: production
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
          image: monapi:1.0
          # Injecter toutes les clés d'un coup
          envFrom:
            - configMapRef:
                name: app-config
          # Ou injecter des clés individuelles
          env:
            - name: DB_HOST
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: DATABASE_HOST
```

Méthode 2 — Montage en volume (idéal pour les fichiers) :

```yaml
spec:
  containers:
    - name: nginx
      image: nginx:alpine
      volumeMounts:
        - name: nginx-conf
          mountPath: /etc/nginx/conf.d/default.conf
          subPath: nginx.conf
  volumes:
    - name: nginx-conf
      configMap:
        name: nginx-config
```

> **Avantage du montage en volume** : si vous modifiez la
> ConfigMap, le fichier monté est automatiquement mis à jour
> (avec un délai pouvant aller jusqu'à une minute). Les variables
> d'environnement, elles, ne sont pas mises à jour sans
> redémarrage du pod.

#### Exemple pratique {id="exemple-pratique-configmap"}

Créons une ConfigMap pour l'API du fil rouge et vérifions
qu'elle est bien injectée.

```bash
# Création de la ConfigMap
kubectl apply -f - <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
  namespace: production
data:
  DATABASE_HOST: "postgres"
  DATABASE_PORT: "5432"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
  NODE_ENV: "production"
EOF

# Vérification du contenu
kubectl describe configmap api-config -n production
```

Vérifiez que les variables sont bien injectées dans le pod :

```bash
kubectl exec -it deploy/api -n production \
  -- env | grep -E "DATABASE|REDIS|NODE_ENV"
```

```
DATABASE_HOST=postgres
DATABASE_PORT=5432
REDIS_HOST=redis
REDIS_PORT=6379
NODE_ENV=production
```

#### Exercice 1

Créez une ConfigMap nommée `front-config` dans le namespace
`production` contenant un fichier `config.json` avec le contenu
suivant : `{"apiUrl": "http://api:3000", "appName": "FilRouge"}`.
Puis rédigez l'extrait de Deployment qui monte ce fichier dans le
conteneur à l'emplacement `/usr/share/nginx/html/config.json`.

##### Correction exercice 1 {collapsible="true"}

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: front-config
  namespace: production
data:
  config.json: |
    {
      "apiUrl": "http://api:3000",
      "appName": "FilRouge"
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: front
  namespace: production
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
          image: monfront:1.0
          volumeMounts:
            - name: config-vol
              mountPath: /usr/share/nginx/html/config.json
              subPath: config.json
      volumes:
        - name: config-vol
          configMap:
            name: front-config
```

Le `subPath` est essentiel ici : sans lui, le montage
remplacerait tout le contenu du répertoire
`/usr/share/nginx/html/` par le seul fichier `config.json`,
supprimant ainsi les fichiers du frontend. Avec `subPath`, seul
le fichier `config.json` est ajouté au répertoire existant.

### Secret : les données sensibles

Quelle est la différence entre un ConfigMap et un Secret du point
de vue de Kubernetes ? Les Secrets sont conçus pour stocker des
données sensibles : mots de passe, tokens, clés SSH, certificats
TLS.

Attention toutefois à une idée reçue courante : les Secrets
Kubernetes ne sont pas chiffrés par défaut. Ils sont simplement
encodés en base64, ce qui n'est pas du chiffrement. Quiconque
ayant accès au Secret peut décoder les valeurs instantanément.

Alors pourquoi utiliser des Secrets plutôt que des ConfigMaps pour
les données sensibles ? Pour plusieurs raisons :

- Kubernetes peut être configuré pour chiffrer les Secrets au repos
  dans etcd (encryption at rest)
- Les Secrets sont montés en mémoire (tmpfs) et jamais écrits sur
  disque dans le pod
- Les politiques RBAC peuvent restreindre l'accès aux Secrets
  indépendamment des ConfigMaps
- Les outils de l'écosystème (Sealed Secrets, Vault) s'intègrent
  spécifiquement avec les Secrets

**Création impérative** :

```bash
# Mot de passe en ligne de commande
kubectl create secret generic db-credentials \
  --from-literal=POSTGRES_USER=admin \
  --from-literal=POSTGRES_PASSWORD=S3cur3P@ss! \
  -n production

# Depuis un fichier
kubectl create secret generic tls-cert \
  --from-file=cert.pem \
  --from-file=key.pem \
  -n production
```

**Création déclarative** (les valeurs doivent être en base64) :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: production
type: Opaque
data:
  # echo -n "admin" | base64
  POSTGRES_USER: YWRtaW4=
  # echo -n "S3cur3P@ss!" | base64
  POSTGRES_PASSWORD: UzNjdXIzUEBzcyE=
```

Vous pouvez aussi utiliser `stringData` pour éviter l'encodage
manuel :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: production
type: Opaque
stringData:
  POSTGRES_USER: "admin"
  POSTGRES_PASSWORD: "S3cur3P@ss!"
```

> **Bonne pratique** : utilisez `stringData` pour la lisibilité
> lors du développement, mais sachez que Kubernetes convertira
> automatiquement en `data` (base64) lors du stockage.

**Injection dans un pod** :

```yaml
spec:
  containers:
    - name: postgres
      image: postgres:16
      env:
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: POSTGRES_USER
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: POSTGRES_PASSWORD
```

Ou via `envFrom` pour injecter toutes les clés :

```yaml
spec:
  containers:
    - name: postgres
      image: postgres:16
      envFrom:
        - secretRef:
            name: db-credentials
```

#### Exemple pratique {id="exemple-pratique-secret"}

Créons les credentials pour PostgreSQL et vérifions que le Secret
est correctement encodé et injecté.

```bash
# Création du Secret
kubectl create secret generic db-credentials \
  --from-literal=POSTGRES_USER=filrouge_user \
  --from-literal=POSTGRES_PASSWORD=Kub3rn3t3s! \
  -n production

# Inspection (les valeurs apparaissent en base64)
kubectl get secret db-credentials \
  -n production -o yaml
```

```yaml
data:
  POSTGRES_PASSWORD: S3ViM3JuM3QzcyE=
  POSTGRES_USER: Zmlscm91Z2VfdXNlcg==
```

Pour décoder et vérifier :

```bash
kubectl get secret db-credentials \
  -n production \
  -o jsonpath='{.data.POSTGRES_USER}' \
  | base64 -d
```

```
filrouge_user
```

#### Exercice 2

L'API du fil rouge a besoin de trois informations sensibles :
le mot de passe PostgreSQL (`DB_PASSWORD`), une clé JWT pour
l'authentification (`JWT_SECRET`) et une clé API pour un service
externe (`EXTERNAL_API_KEY`). Créez un Secret nommé `api-secrets`
dans le namespace `production` en utilisant la syntaxe
`stringData`, puis rédigez l'extrait de Deployment qui injecte
ces valeurs comme variables d'environnement.

##### Correction exercice 2 {collapsible="true"}

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-secrets
  namespace: production
type: Opaque
stringData:
  DB_PASSWORD: "Kub3rn3t3s!"
  JWT_SECRET: "m0nSuperS3cr3tJWT2025"
  EXTERNAL_API_KEY: "ak_live_x7K9mP2qR5"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: production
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
          image: monapi:1.0
          envFrom:
            - configMapRef:
                name: api-config
            - secretRef:
                name: api-secrets
```

Notez la combinaison de `configMapRef` et `secretRef` dans
`envFrom` : le pod reçoit à la fois les variables de configuration
non sensibles (depuis la ConfigMap) et les variables sensibles
(depuis le Secret). En cas de conflit de nom de clé, le dernier
`envFrom` dans la liste a la priorité.

### Bonnes pratiques pour la gestion des Secrets

Comment éviter que vos Secrets se retrouvent dans votre dépôt Git ?
C'est une question fondamentale de sécurité que tout développeur
doit se poser.

**Ne jamais commiter de Secrets dans Git.** Même si votre dépôt
est privé, les mots de passe en clair ou en base64 dans un
fichier YAML versionné sont un risque majeur. Ajoutez les fichiers
de Secrets à votre `.gitignore`.

**Utiliser des outils spécialisés.** L'écosystème Kubernetes
propose plusieurs solutions :

- **Sealed Secrets** (Bitnami) : chiffre les Secrets côté client
  avant de les commiter. Seul le contrôleur dans le cluster peut
  les déchiffrer.
- **SOPS** (Mozilla) : chiffre les fichiers YAML avec des clés
  PGP, AWS KMS ou GCP KMS. Compatible avec Git.
- **External Secrets Operator** : synchronise les Secrets depuis
  des gestionnaires externes (AWS Secrets Manager, HashiCorp
  Vault, Azure Key Vault).

Voici un aperçu du workflow avec Sealed Secrets :

```mermaid
graph LR
    D["Développeur"] -->|"1. Crée un Secret"| K["kubeseal<br/>(CLI)"]
    K -->|"2. Chiffre"| SS["SealedSecret<br/>(committable)"]
    SS -->|"3. Push Git"| G["Dépôt Git"]
    G -->|"4. Apply"| C["Cluster K8s"]
    C -->|"5. Déchiffre"| SC["Sealed Secrets<br/>Controller"]
    SC -->|"6. Crée"| S["Secret K8s"]
```

Pour un CDA, la recommandation minimale est la suivante :

- En développement : `kubectl create secret` suffit
- En staging/production : utilisez Sealed Secrets ou SOPS
- Jamais de Secrets en clair dans un dépôt Git, même privé

## Exercice final

Vous devez externaliser toute la configuration de l'application
fil rouge. Voici les données à gérer :

**Configuration non sensible** (ConfigMap `app-config`) :
- `DATABASE_HOST` : `postgres`
- `DATABASE_PORT` : `5432`
- `DATABASE_NAME` : `filrouge`
- `REDIS_HOST` : `redis`
- `REDIS_PORT` : `6379`
- `NODE_ENV` : `production`
- `LOG_LEVEL` : `warn`

**Configuration sensible** (Secret `app-secrets`) :
- `DATABASE_USER` : `filrouge_admin`
- `DATABASE_PASSWORD` : `Pr0duct10n!S3cure`
- `JWT_SECRET` : `jwt_k8s_formation_2025`
- `REDIS_PASSWORD` : `R3d1sP@ss`

**Fichier de configuration Nginx** (ConfigMap `nginx-config`) :
contenu à rédiger pour router `/` vers le frontend et `/api`
vers le service `api` sur le port 3000.

Rédigez tous les manifestes (ConfigMaps, Secret, et les
Deployments pour `front`, `api` et `postgres`) en intégrant
correctement les configurations par injection de variables
d'environnement et par montage de volumes.

### Correction exercice final {collapsible="true"}

**ConfigMap `app-config`** :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  DATABASE_HOST: "postgres"
  DATABASE_PORT: "5432"
  DATABASE_NAME: "filrouge"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
  NODE_ENV: "production"
  LOG_LEVEL: "warn"
```

**ConfigMap `nginx-config`** :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
  namespace: production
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
```

**Secret `app-secrets`** :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: production
type: Opaque
stringData:
  DATABASE_USER: "filrouge_admin"
  DATABASE_PASSWORD: "Pr0duct10n!S3cure"
  JWT_SECRET: "jwt_k8s_formation_2025"
  REDIS_PASSWORD: "R3d1sP@ss"
```

**Deployment Frontend** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: front
  namespace: production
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
          image: monfront:1.0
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
```

**Deployment API** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: production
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
          image: monapi:1.0
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secrets
```

**Deployment PostgreSQL** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: production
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
            claimName: postgres-pvc
```

Points importants de cette architecture :

1. L'API reçoit toute la configuration via `envFrom`, ce qui est
   simple et efficace.
2. PostgreSQL n'utilise que les clés dont il a besoin via
   `valueFrom`, car les noms de variables attendus par l'image
   PostgreSQL (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`)
   diffèrent des noms dans nos ConfigMap/Secret.
3. Le frontend ne reçoit aucune variable d'environnement sensible :
   sa seule configuration est le fichier Nginx monté en volume.
4. Le PVC `postgres-pvc` provient de la partie précédente sur le
   stockage persistant.

## Conclusion de la partie

Vous savez maintenant externaliser proprement la configuration de
vos applications Kubernetes. Les ConfigMaps prennent en charge les
données non sensibles (URL, paramètres, fichiers de configuration)
tandis que les Secrets protègent les données confidentielles (mots
de passe, tokens, clés). Cette séparation entre le code applicatif
et sa configuration est un principe fondamental du développement
cloud-native, inscrit dans la méthodologie Twelve-Factor App. En
production, l'utilisation d'outils comme Sealed Secrets ou External
Secrets Operator renforce la sécurité de cette approche.
