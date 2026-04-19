# Probes : liveness, readiness et startup

## Introduction

Votre application est déployée, les pods sont en état `Running`...
mais est-elle vraiment opérationnelle ? Un conteneur peut être
démarré sans que l'application à l'intérieur soit prête à traiter
des requêtes. Il peut aussi tomber dans un état bloqué — deadlock,
boucle infinie, fuite mémoire — tout en restant techniquement
« vivant ». Comment Kubernetes peut-il distinguer ces situations
et réagir automatiquement ?

Imaginez un restaurant avec des serveurs. Le responsable de salle
fait trois vérifications différentes : est-ce que le serveur est
arrivé et a fini de préparer sa station (startup) ? Est-ce qu'il
est disponible pour prendre de nouvelles commandes (readiness) ?
Est-ce qu'il est toujours en état de travailler, ou s'est-il
endormi dans l'arrière-salle (liveness) ? Kubernetes utilise
exactement cette logique avec trois types de probes pour surveiller
la santé de vos conteneurs.

### La liveness probe : le conteneur est-il vivant ?

Avez-vous déjà eu une application qui tourne mais ne répond plus
à rien ? Le processus est actif, le conteneur semble fonctionner,
mais en réalité l'application est figée — un deadlock, une boucle
infinie, une corruption de l'état interne. Sans intervention, le
pod reste en état `Running` indéfiniment pendant que les
utilisateurs reçoivent des timeouts.

La liveness probe détecte ces situations. Kubernetes interroge
périodiquement le conteneur : « Es-tu vivant ? ». Si la réponse
est négative (ou absente) un nombre de fois consécutif, Kubernetes
redémarre le conteneur. Ce n'est pas un redéploiement — c'est un
restart du conteneur dans le même pod, ce qui est plus rapide.

Trois mécanismes de vérification sont disponibles :

- `httpGet` : envoie une requête HTTP à un endpoint. Un code de
  réponse entre 200 et 399 est considéré comme un succès.
- `tcpSocket` : tente d'ouvrir une connexion TCP sur un port. Si
  la connexion s'établit, c'est un succès.
- `exec` : exécute une commande dans le conteneur. Un code de
  retour 0 est un succès.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-filrouge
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
          image: myapp/api:v1.0
          ports:
            - containerPort: 8080
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
            successThreshold: 1
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
```

Les paramètres de la probe méritent une explication détaillée :

- `initialDelaySeconds` (15) : attend 15 secondes après le
  démarrage du conteneur avant la première vérification. Cela
  laisse le temps à l'application de s'initialiser.
- `periodSeconds` (10) : effectue une vérification toutes les
  10 secondes.
- `timeoutSeconds` (3) : si la réponse n'arrive pas en 3 secondes,
  la vérification est considérée comme échouée.
- `failureThreshold` (3) : après 3 échecs consécutifs, Kubernetes
  redémarre le conteneur.
- `successThreshold` (1) : un seul succès suffit pour considérer
  le conteneur comme vivant après des échecs.

```mermaid
graph TB
    K[kubelet] -->|"GET /healthz<br/>toutes les 10s"| C[Conteneur API]

    C -->|"HTTP 200"| OK["Succès :<br/>rien à faire"]
    C -->|"HTTP 500 ou timeout"| F1["Échec 1/3"]
    F1 -->|"prochain check"| F2["Échec 2/3"]
    F2 -->|"prochain check"| F3["Échec 3/3"]
    F3 -->|"failureThreshold atteint"| R["Restart du conteneur"]
```

Voici un exemple avec les deux autres types de probe :

```yaml
# Probe TCP (pour une base de données)
livenessProbe:
  tcpSocket:
    port: 5432
  initialDelaySeconds: 30
  periodSeconds: 15

# Probe exec (commande personnalisée)
livenessProbe:
  exec:
    command:
      - cat
      - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 10
```

#### Exemple pratique {id="exemple-pratique-liveness"}

Créons un pod qui simule une panne après 30 secondes pour observer
le comportement de la liveness probe :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command:
        - sh
        - -c
        - >
          touch /tmp/healthy;
          echo "Application démarrée";
          sleep 30;
          rm -f /tmp/healthy;
          echo "Panne simulée";
          sleep 600
      livenessProbe:
        exec:
          command:
            - cat
            - /tmp/healthy
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 3
      resources:
        limits:
          memory: "32Mi"
          cpu: "50m"
```

```bash
kubectl apply -f liveness-demo.yaml

# Observer les événements
kubectl describe pod liveness-demo

# Après ~45 secondes, vous verrez :
# Warning  Unhealthy  Liveness probe failed:
#   cat: can't open '/tmp/healthy'
# Normal   Killing    Container app failed
#   liveness probe, will be restarted
```

Le conteneur est automatiquement redémarré. Consultez le compteur
de restarts avec `kubectl get pod liveness-demo` — il augmente à
chaque redémarrage.

#### Exercice 1

Un collègue a configuré la liveness probe suivante pour une API
Node.js qui met environ 20 secondes à démarrer :

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 3
  failureThreshold: 2
```

Identifiez le problème et proposez une configuration corrigée.

##### Correction exercice 1 {collapsible="true"}

**Problème identifié** : l'application met 20 secondes à démarrer,
mais la liveness probe commence à vérifier après seulement 5
secondes. Avec un `periodSeconds` de 3 et un `failureThreshold`
de 2, le conteneur sera redémarré après 5 + 3 + 3 = 11 secondes
— bien avant que l'application ne soit prête. Cela provoque une
boucle de redémarrages infinie (CrashLoopBackOff).

**Configuration corrigée** :

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3
```

En augmentant `initialDelaySeconds` à 30 (marge au-delà des 20
secondes de démarrage), l'application a le temps de s'initialiser.
Le `periodSeconds` de 10 et le `failureThreshold` de 3 laissent
30 secondes de tolérance avant un redémarrage, ce qui évite les
faux positifs sur des lenteurs passagères.

**Meilleure solution** : utiliser une startup probe (voir section
suivante) pour protéger la phase de démarrage, et garder une
liveness probe réactive une fois l'application démarrée.

### La readiness probe : le conteneur est-il prêt ?

Un conteneur peut être vivant sans être prêt à recevoir du
trafic. Pensez au démarrage d'une application Java qui charge un
cache volumineux, ou à une API qui attend la connexion à la base
de données. Pendant cette phase, le conteneur est vivant mais
envoyer du trafic vers lui provoquerait des erreurs.

La readiness probe répond à cette question : « Es-tu prêt à
recevoir des requêtes ? ». Tant que la readiness probe échoue,
Kubernetes retire le pod des endpoints du Service — le pod ne
reçoit aucun trafic. Dès que la probe réussit, le pod est ajouté
aux endpoints et commence à recevoir des requêtes.

La différence fondamentale avec la liveness probe est la
conséquence de l'échec :

- **Liveness échoue** → Kubernetes **redémarre** le conteneur
- **Readiness échoue** → Kubernetes **retire le pod du Service**
  (pas de redémarrage)

```yaml
containers:
  - name: api
    image: myapp/api:v1.0
    ports:
      - containerPort: 8080
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 2
      failureThreshold: 3
      successThreshold: 2
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 10
      failureThreshold: 3
```

Notez le `successThreshold: 2` sur la readiness : il faut 2
succès consécutifs pour que le pod soit considéré comme prêt.
C'est plus prudent que le défaut de 1, car cela évite qu'un
pod instable alterne entre prêt et non prêt.

```mermaid
sequenceDiagram
    participant K as kubelet
    participant P as Pod API
    participant E as Endpoints
    participant S as Service

    Note over P: Démarrage du conteneur
    K->>P: readiness check
    P-->>K: HTTP 503 (pas prêt)
    Note over E: Pod NON inclus
    K->>P: readiness check
    P-->>K: HTTP 200 (prêt)
    K->>P: readiness check (2e succès)
    P-->>K: HTTP 200
    K->>E: Ajouter le pod
    E->>S: Pod reçoit du trafic
    Note over P: Plus tard...
    K->>P: readiness check
    P-->>K: HTTP 503 (surcharge)
    K->>E: Retirer le pod
    Note over S: Trafic redirigé<br/>vers autres pods
```

<tip>
Il est recommandé d'utiliser des endpoints différents pour la
liveness et la readiness. L'endpoint `/healthz` vérifie que
l'application est vivante (peut répondre). L'endpoint `/ready`
vérifie qu'elle est prête à traiter du trafic (connexion BDD
active, cache chargé, etc.). Un pod peut être vivant mais pas
prêt — dans ce cas, il ne doit pas être redémarré, simplement
retiré du trafic temporairement.
</tip>

#### Exemple pratique {id="exemple-pratique-readiness"}

Observons comment la readiness probe affecte les endpoints :

```bash
# Déployer avec readiness probe
kubectl apply -f api-with-probes.yaml

# Observer les endpoints du Service
kubectl get endpoints api-service -w

# Dans un autre terminal, simuler une surcharge
# en supprimant le fichier de readiness
kubectl exec -it api-pod-xyz -- \
  rm /tmp/ready

# Observer : le pod disparaît des endpoints
# mais n'est PAS redémarré
kubectl get endpoints api-service
kubectl get pods  # pas de restart
```

### La startup probe : protection au démarrage

Certaines applications mettent un temps considérable à démarrer :
une application Java avec Spring Boot et un cache volumineux,
un système de migration de données au premier lancement, une
application legacy qui charge des fichiers de configuration
complexes. Comment protéger ces applications sans fausser la
configuration de la liveness probe ?

La startup probe résout ce problème. Tant que la startup probe
n'a pas réussi, les liveness et readiness probes sont désactivées.
Cela permet de configurer une liveness probe réactive (vérification
fréquente, seuil bas) sans risquer un redémarrage pendant la
phase de démarrage qui peut être longue.

```yaml
containers:
  - name: api
    image: myapp/api:v1.0
    ports:
      - containerPort: 8080
    startupProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 10
      failureThreshold: 30
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      periodSeconds: 5
      failureThreshold: 3
```

Dans cet exemple, la startup probe donne jusqu'à 300 secondes
(10 x 30) à l'application pour démarrer. Une fois la startup
probe réussie, la liveness probe prend le relais avec des
paramètres plus stricts. Si l'application ne démarre pas dans
les 300 secondes, le conteneur est tué et redémarré.

```mermaid
stateDiagram-v2
    [*] --> Startup: Conteneur créé
    Startup --> Startup: probe échoue<br/>(< failureThreshold)
    Startup --> Running: probe réussit
    Startup --> Killed: failureThreshold<br/>atteint (30 échecs)
    Killed --> Startup: Restart du conteneur

    state Running {
        [*] --> LivenessOK
        LivenessOK --> LivenessOK: probe réussit
        LivenessOK --> LivenessFail: probe échoue
        LivenessFail --> LivenessOK: probe réussit
        LivenessFail --> Restart: 3 échecs<br/>consécutifs
    }

    Running --> [*]: Pod supprimé
    Restart --> Startup: Conteneur redémarré
```

#### Exemple pratique {id="exemple-pratique-startup"}

Voici un manifeste complet combinant les trois probes pour une
application réaliste :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-prod
  template:
    metadata:
      labels:
        app: api-prod
    spec:
      containers:
        - name: api
          image: myapp/api:v1.0
          ports:
            - containerPort: 8080
          startupProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 5
            failureThreshold: 60
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
            successThreshold: 2
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
            requests:
              memory: "128Mi"
              cpu: "250m"
```

La startup probe accorde jusqu'à 5 minutes (5 x 60) pour le
démarrage. Ensuite, la liveness vérifie toutes les 10 secondes
et redémarre après 30 secondes d'échec. La readiness vérifie
toutes les 5 secondes et retire le pod du trafic après 15
secondes de non-réponse. Cette configuration est adaptée à une
application de production avec un temps de démarrage variable.

#### Exercice 2

Pour chaque scénario, indiquez quel type de probe est le plus
approprié et quel mécanisme de vérification (`httpGet`, `tcpSocket`
ou `exec`) vous utiliseriez. Justifiez brièvement.

1. Vérifier qu'un serveur PostgreSQL accepte les connexions
2. Vérifier qu'une API REST est capable de traiter des requêtes
3. Vérifier qu'un worker de traitement d'images n'est pas bloqué
4. Protéger le démarrage d'une application Java lourde

##### Correction exercice 2 {collapsible="true"}

1. **PostgreSQL accepte les connexions** → **Liveness** avec
   **`tcpSocket`** sur le port 5432. On vérifie que le processus
   PostgreSQL est vivant et accepte des connexions TCP. Un
   `httpGet` n'est pas possible car PostgreSQL ne parle pas HTTP.

2. **API REST traite des requêtes** → **Readiness** avec
   **`httpGet`** sur un endpoint `/ready`. On veut s'assurer que
   l'API est non seulement vivante mais prête à répondre
   correctement (connexion BDD établie, cache chargé). Si elle
   n'est pas prête, on la retire du trafic sans la redémarrer.

3. **Worker de traitement d'images bloqué** → **Liveness** avec
   **`exec`**. Le worker n'expose probablement pas de port HTTP.
   On peut vérifier l'existence d'un fichier de heartbeat que le
   worker met à jour régulièrement :
   `exec: command: ["test", "-f", "/tmp/heartbeat"]`.
   Si le fichier est absent ou ancien, le worker est bloqué et
   doit être redémarré.

4. **Démarrage d'une application Java lourde** → **Startup** avec
   **`httpGet`** sur `/healthz`. La startup probe protège la phase
   de démarrage longue (chargement du contexte Spring, migrations)
   sans avoir à augmenter le `initialDelaySeconds` de la liveness
   probe.

## Exercice final

Vous déployez l'application fil rouge complète avec trois
composants : le frontend (React, démarrage rapide), l'API
(Node.js, 10 secondes de démarrage, dépend de la BDD) et
PostgreSQL (30 secondes de démarrage). Rédigez un manifeste
Deployment pour l'API qui inclut les trois probes configurées
de manière appropriée. L'API expose les endpoints suivants :

- `/healthz` : retourne 200 si le processus Node.js répond
- `/ready` : retourne 200 si la connexion à PostgreSQL est active
- Port d'écoute : 3000

Ajoutez aussi une liveness probe TCP pour un pod PostgreSQL
(StatefulSet déjà existant, port 5432, démarrage en 30 secondes).

### Correction exercice final {collapsible="true"}

**Deployment de l'API avec les trois probes** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-filrouge
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-filrouge
  template:
    metadata:
      labels:
        app: api-filrouge
    spec:
      containers:
        - name: api
          image: myapp/api:v1.0
          ports:
            - containerPort: 3000
          startupProbe:
            httpGet:
              path: /healthz
              port: 3000
            periodSeconds: 5
            failureThreshold: 12
          livenessProbe:
            httpGet:
              path: /healthz
              port: 3000
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
            successThreshold: 2
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
            requests:
              memory: "128Mi"
              cpu: "250m"
```

**Explications des choix** :

- **Startup probe** : `periodSeconds: 5` x `failureThreshold: 12`
  = 60 secondes maximum. L'API met 10 secondes à démarrer, mais
  on prend une marge confortable pour les cas où la connexion à
  la BDD est lente.
- **Liveness probe** : vérifie `/healthz` (le processus Node.js
  répond-il ?). Si 3 échecs consécutifs en 30 secondes, le
  conteneur est redémarré.
- **Readiness probe** : vérifie `/ready` (la connexion BDD est-elle
  active ?). Si la BDD est temporairement indisponible, le pod est
  retiré du trafic mais pas redémarré — il reprendra
  automatiquement quand la BDD reviendra.

**Liveness probe pour PostgreSQL** :

```yaml
# À ajouter dans le StatefulSet existant
containers:
  - name: postgres
    image: postgres:16-alpine
    ports:
      - containerPort: 5432
    startupProbe:
      tcpSocket:
        port: 5432
      periodSeconds: 5
      failureThreshold: 30
    livenessProbe:
      tcpSocket:
        port: 5432
      periodSeconds: 15
      timeoutSeconds: 5
      failureThreshold: 3
    resources:
      limits:
        memory: "256Mi"
        cpu: "500m"
```

La startup probe pour PostgreSQL accorde 150 secondes (5 x 30)
de démarrage. La liveness utilise `tcpSocket` car PostgreSQL
n'expose pas d'endpoint HTTP. Le `periodSeconds` de 15 secondes
évite de surcharger le serveur de base de données avec des
vérifications trop fréquentes.

## Conclusion de la partie

Les probes sont un mécanisme essentiel pour garantir la fiabilité
de vos déploiements Kubernetes. La liveness probe détecte les
conteneurs bloqués et les redémarre, la readiness probe protège
vos utilisateurs en retirant du trafic les pods non prêts, et la
startup probe évite les faux positifs pendant les démarrages
longs. Combinées intelligemment, ces trois probes transforment
Kubernetes en un système auto-réparateur capable de maintenir
la disponibilité de votre application sans intervention manuelle.
