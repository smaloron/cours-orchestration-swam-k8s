# Helm : le gestionnaire de packages Kubernetes

## Introduction

Vous avez déjà utilisé `apt install` sur Ubuntu ou `npm install`
dans un projet Node.js ? Ces outils vous épargnent la tâche
fastidieuse de télécharger, configurer et assembler manuellement
chaque dépendance. Helm joue exactement le même rôle pour
Kubernetes : il transforme un ensemble complexe de manifestes YAML
en un **package installable en une commande**, configurable via un
fichier de valeurs et versionné.

Sans Helm, déployer une application comme Prometheus nécessiterait
d'appliquer manuellement des dizaines de manifestes (Deployments,
Services, ConfigMaps, ServiceAccounts, RBAC...) dans le bon ordre.
Avec Helm, une seule commande `helm install` suffit. Dans cette
partie, nous allons apprendre à utiliser des charts existants, puis
à créer notre propre chart pour l'application fil rouge.

### Concepts fondamentaux de Helm

Avant d'installer quoi que ce soit, prenons le temps de comprendre
le vocabulaire. Comme un développeur qui découvre npm doit
comprendre la différence entre un `package.json` et un
`node_modules`, un utilisateur de Helm doit maîtriser quatre
concepts clés.

#### Chart, Release, Repository, Values

```mermaid
flowchart TD
    R[Repository Helm] -->|contient| C[Charts]
    C -->|est un package de| M[Manifestes templates]
    V[Fichier values.yaml] -->|personnalise| M
    M -->|helm install| REL[Release]
    REL -->|crée| K[Objets Kubernetes]
    REL -->|helm upgrade| REL
    REL -->|helm rollback| REL

    style C fill:#f0f0f0,stroke:#333
    style REL fill:#f0f0f0,stroke:#333
```

- **Chart** : un package Helm. C'est un répertoire ou une archive
  contenant des templates de manifestes Kubernetes, un fichier de
  valeurs par défaut et des métadonnées. Comparable à un package npm
  ou un paquet Debian.

- **Release** : une instance installée d'un chart sur un cluster.
  Vous pouvez installer le même chart plusieurs fois avec des noms
  de release différents (par exemple `monitoring-dev` et
  `monitoring-prod`).

- **Repository** : un serveur qui héberge des charts. Les plus
  connus sont le repository officiel de Bitnami, celui de la
  communauté Prometheus et le Artifact Hub qui agrège les charts
  de multiples sources.

- **Values** : les paramètres de configuration d'un chart. Chaque
  chart a un fichier `values.yaml` avec des valeurs par défaut que
  vous pouvez surcharger lors de l'installation.

#### Installation de Helm

Helm est un binaire unique à installer sur votre machine locale
(pas sur le cluster) :

```bash
# macOS
brew install helm

# Linux (script officiel)
curl https://raw.githubusercontent.com/helm/helm/\
main/scripts/get-helm-3 | bash

# Windows (Chocolatey)
choco install kubernetes-helm

# Vérification
helm version
```

Helm utilise votre fichier kubeconfig pour se connecter au cluster,
exactement comme `kubectl`. Aucune installation côté serveur n'est
nécessaire (contrairement à Helm v2 qui nécessitait Tiller).

#### Exemple pratique {id="exemple-pratique-helm-concepts"}

Explorons les commandes de base avec un chart simple :

```bash
# Ajouter un repository
helm repo add bitnami \
  https://charts.bitnami.com/bitnami

# Mettre à jour le cache des charts
helm repo update

# Rechercher un chart
helm search repo nginx
helm search repo bitnami/nginx --versions

# Voir les valeurs par défaut d'un chart
helm show values bitnami/nginx | head -50

# Voir les infos du chart
helm show chart bitnami/nginx
```

Ces commandes vous permettent d'explorer l'écosystème des charts
disponibles avant d'en installer un.

#### Exercice 1

En utilisant les commandes Helm, répondez aux questions suivantes :

1. Ajoutez le repository `prometheus-community` (URL :
   `https://prometheus-community.github.io/helm-charts`)
2. Recherchez tous les charts contenant le mot « prometheus »
3. Affichez les 30 premières lignes des valeurs par défaut du
   chart `kube-prometheus-stack`

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Ajouter le repository
helm repo add prometheus-community \
  https://prometheus-community.github.io/\
helm-charts
helm repo update

# 2. Rechercher les charts
helm search repo prometheus

# 3. Afficher les valeurs par défaut
helm show values \
  prometheus-community/kube-prometheus-stack \
  | head -30
```

**Explication** : `helm repo add` enregistre le repository
localement sous un nom court. `helm repo update` télécharge
l'index des charts disponibles. `helm search repo` cherche parmi
tous les repositories ajoutés. `helm show values` affiche le
fichier `values.yaml` complet du chart, qui documente toutes les
options de configuration disponibles.

---

### Utilisation de charts existants

Savoir trouver et utiliser un chart existant est la compétence Helm
la plus immédiatement utile. Pourquoi réécrire des manifestes
complexes quand la communauté maintient des charts testés et
documentés ?

#### Installer, mettre à jour, revenir en arrière

Le cycle de vie d'une release Helm suit trois opérations principales :

```bash
# Installation avec valeurs par défaut
helm install ma-release bitnami/nginx \
  --namespace web \
  --create-namespace

# Installation avec valeurs personnalisées
helm install ma-release bitnami/nginx \
  --namespace web \
  --create-namespace \
  --set replicaCount=3 \
  --set service.type=ClusterIP

# Installation depuis un fichier de valeurs
helm install ma-release bitnami/nginx \
  --namespace web \
  --create-namespace \
  -f mes-valeurs.yaml
```

Un fichier de valeurs personnalisé est plus lisible et versionnable
qu'une série de `--set` :

```yaml
# mes-valeurs.yaml
replicaCount: 3
service:
  type: ClusterIP
  port: 80
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi
```

**Mise à jour d'une release** :

```bash
# Modifier les valeurs et mettre à jour
helm upgrade ma-release bitnami/nginx \
  -f mes-valeurs.yaml \
  --namespace web

# Voir l'historique des révisions
helm history ma-release -n web

# Revenir à la révision précédente
helm rollback ma-release 1 -n web
```

**Gestion des releases** :

```bash
# Lister les releases installées
helm list --all-namespaces

# Voir le statut d'une release
helm status ma-release -n web

# Désinstaller une release
helm uninstall ma-release -n web
```

#### Exemple pratique {id="exemple-pratique-helm-install"}

Installons un Redis via Helm pour le projet fil rouge :

```bash
# Installation de Redis avec des valeurs
# personnalisées
helm install redis bitnami/redis \
  --namespace dev \
  --set auth.password=monRedisPassword \
  --set architecture=standalone \
  --set master.persistence.size=1Gi

# Vérifier le déploiement
kubectl get pods -n dev -l app.kubernetes.io/\
name=redis

# Obtenir le mot de passe (stocké en Secret)
kubectl get secret redis -n dev \
  -o jsonpath='{.data.redis-password}' \
  | base64 -d

# Tester la connexion
kubectl run redis-test --rm -it \
  --image=redis:alpine -n dev -- \
  redis-cli -h redis-master \
  -a monRedisPassword ping
```

#### Exercice 2

Installez PostgreSQL via le chart Bitnami avec les paramètres
suivants :

- Nom de release : `postgres-filrouge`
- Namespace : `dev`
- Nom de la base de données : `filrouge`
- Nom d'utilisateur : `appuser`
- Mot de passe : `SecurePass123`
- Taille du volume persistant : `2Gi`

Puis listez les releases installées et vérifiez que les pods sont
en état Running.

##### Correction exercice 2 {collapsible="true"}

```bash
# Ajouter le repo si ce n'est pas déjà fait
helm repo add bitnami \
  https://charts.bitnami.com/bitnami

# Installer PostgreSQL
helm install postgres-filrouge \
  bitnami/postgresql \
  --namespace dev \
  --create-namespace \
  --set auth.database=filrouge \
  --set auth.username=appuser \
  --set auth.password=SecurePass123 \
  --set primary.persistence.size=2Gi

# Lister les releases
helm list -n dev

# Vérifier les pods
kubectl get pods -n dev \
  -l app.kubernetes.io/name=postgresql

# Tester la connexion
kubectl run pg-test --rm -it \
  --image=postgres:16-alpine -n dev -- \
  psql -h postgres-filrouge-postgresql \
  -U appuser -d filrouge
```

**Explication** : le chart `bitnami/postgresql` crée automatiquement
un Deployment (ou StatefulSet), un Service, un PVC pour la
persistance et un Secret pour les identifiants. Les paramètres
`--set` surchargent les valeurs par défaut du chart. Le nom du
service est dérivé du nom de la release par convention.

---

### Création d'un chart Helm

Utiliser des charts existants est un bon début, mais en tant que
CDA, vous devrez souvent packager vos propres applications. Créer
un chart Helm, c'est transformer vos manifestes YAML statiques en
templates configurables.

#### Structure d'un chart

```bash
# Générer la structure d'un chart
helm create mon-app
```

Cette commande crée l'arborescence suivante :

```
mon-app/
  Chart.yaml          # Métadonnées du chart
  values.yaml         # Valeurs par défaut
  charts/             # Dépendances (sous-charts)
  templates/          # Templates de manifestes
    deployment.yaml
    service.yaml
    ingress.yaml
    hpa.yaml
    serviceaccount.yaml
    _helpers.tpl      # Fonctions template
    NOTES.txt         # Message post-installation
    tests/
      test-connection.yaml
```

#### Le fichier Chart.yaml

```yaml
apiVersion: v2
name: filrouge
description: >-
  Application fil rouge de la formation
  orchestration
type: application
version: 0.1.0
appVersion: "1.0.0"
```

- `version` : la version du chart (incrémentée à chaque
  modification du chart)
- `appVersion` : la version de l'application packagée

#### Le fichier values.yaml

C'est le cœur de la configurabilité du chart. Chaque valeur
définit un paramètre que l'utilisateur peut surcharger :

```yaml
# values.yaml pour le projet fil rouge
api:
  replicaCount: 2
  image:
    repository: mon-api
    tag: "1.0.0"
    pullPolicy: IfNotPresent
  service:
    type: ClusterIP
    port: 3000
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 250m
      memory: 256Mi

frontend:
  replicaCount: 1
  image:
    repository: mon-front
    tag: "1.0.0"
    pullPolicy: IfNotPresent
  service:
    type: ClusterIP
    port: 80

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: filrouge.local
      paths:
        - path: /api
          pathType: Prefix
          service: api
        - path: /
          pathType: Prefix
          service: frontend
```

#### Les templates Go

Les templates Helm utilisent le langage de template Go. Les valeurs
du fichier `values.yaml` sont accessibles via `.Values` :

```yaml
# templates/deployment-api.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "filrouge.fullname" . }}-api
  labels:
    {{- include "filrouge.labels" . | nindent 4 }}
    component: api
spec:
  replicas: {{ .Values.api.replicaCount }}
  selector:
    matchLabels:
      {{- include
        "filrouge.selectorLabels" . | nindent 6 }}
      component: api
  template:
    metadata:
      labels:
        {{- include
          "filrouge.selectorLabels" . | nindent 8 }}
        component: api
    spec:
      containers:
        - name: api
          image: "{{ .Values.api.image.repository }}\
:{{ .Values.api.image.tag }}"
          ports:
            - containerPort: \
{{ .Values.api.service.port }}
          resources:
            {{- toYaml
              .Values.api.resources | nindent 12 }}
```

**Fonctions courantes dans les templates** :

- `{{ .Values.x }}` : accède à une valeur du fichier values.yaml
- `{{ include "nom" . }}` : appelle un template nommé défini dans
  `_helpers.tpl`
- `{{ toYaml .Values.x | nindent N }}` : convertit une structure
  en YAML et l'indente de N espaces
- `{{- ... }}` : le tiret supprime les espaces blancs avant le tag
- `{{ if .Values.x }}...{{ end }}` : inclusion conditionnelle
- `{{ range .Values.list }}...{{ end }}` : itération sur une liste

#### Tester et empaqueter un chart

```bash
# Vérifier la syntaxe du chart
helm lint mon-app/

# Générer les manifestes sans installer
# (debug)
helm template ma-release mon-app/ \
  -f values-dev.yaml

# Installer le chart local
helm install ma-release mon-app/ \
  --namespace dev \
  --create-namespace \
  -f values-dev.yaml

# Empaqueter le chart en archive
helm package mon-app/
# Produit : mon-app-0.1.0.tgz
```

La commande `helm template` est particulièrement utile pendant le
développement : elle affiche les manifestes YAML générés sans rien
installer sur le cluster, ce qui permet de vérifier que les
templates produisent le résultat attendu.

#### Fichiers de valeurs par environnement

Un des grands avantages de Helm est la possibilité de maintenir
des fichiers de valeurs différents par environnement :

```yaml
# values-dev.yaml
api:
  replicaCount: 1
  image:
    tag: "latest"
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 100m
      memory: 128Mi

ingress:
  hosts:
    - host: dev.filrouge.local
```

```yaml
# values-prod.yaml
api:
  replicaCount: 3
  image:
    tag: "1.0.0"
  resources:
    requests:
      cpu: 250m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

ingress:
  hosts:
    - host: filrouge.example.com
```

```bash
# Déploiement en dev
helm install filrouge-dev ./filrouge \
  -f values-dev.yaml -n dev

# Déploiement en production
helm install filrouge-prod ./filrouge \
  -f values-prod.yaml -n production
```

#### Exemple pratique {id="exemple-pratique-chart-creation"}

Créons un chart minimal pour une application web :

```bash
# Créer la structure
helm create webapp

# Nettoyer les templates par défaut
rm webapp/templates/tests/*
```

Modifiez `webapp/values.yaml` :

```yaml
replicaCount: 2
image:
  repository: nginx
  tag: "1.25-alpine"
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  port: 80
```

Testez et installez :

```bash
# Vérifier
helm lint webapp/

# Prévisualiser
helm template test webapp/

# Installer
helm install webapp ./webapp \
  -n dev --create-namespace

# Vérifier
kubectl get all -n dev
```

#### Exercice 3

Créez un chart Helm nommé `filrouge` qui contient :

1. Un fichier `Chart.yaml` avec les métadonnées du projet
2. Un fichier `values.yaml` avec les paramètres pour l'API
   (image, réplicas, port, ressources)
3. Un template `deployment-api.yaml` qui utilise les valeurs

Écrivez le contenu de ces trois fichiers.

##### Correction exercice 3 {collapsible="true"}

**Chart.yaml** :

```yaml
apiVersion: v2
name: filrouge
description: >-
  Application fil rouge - formation
  orchestration conteneurs
type: application
version: 0.1.0
appVersion: "1.0.0"
```

**values.yaml** :

```yaml
api:
  replicaCount: 2
  image:
    repository: mon-api
    tag: "1.0.0"
    pullPolicy: IfNotPresent
  service:
    type: ClusterIP
    port: 3000
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 250m
      memory: 256Mi
```

**templates/deployment-api.yaml** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-api
  labels:
    app: {{ .Release.Name }}-api
spec:
  replicas: {{ .Values.api.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-api
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-api
    spec:
      containers:
        - name: api
          image: >-
            {{ .Values.api.image.repository }}:
            {{- .Values.api.image.tag }}
          imagePullPolicy: >-
            {{ .Values.api.image.pullPolicy }}
          ports:
            - containerPort: \
{{ .Values.api.service.port }}
          resources:
            {{- toYaml
              .Values.api.resources
              | nindent 12 }}
```

**Explication** : `{{ .Release.Name }}` est une variable fournie
par Helm qui contient le nom de la release. Cela garantit l'unicité
des noms de ressources même si le chart est installé plusieurs fois.
`toYaml` convertit la structure Go en YAML valide, et `nindent 12`
l'indente correctement dans le manifeste.

## Exercice final

Créez un chart Helm complet pour l'application fil rouge qui
comprend :

1. Le fichier `Chart.yaml` avec les métadonnées
2. Un fichier `values.yaml` avec des paramètres pour l'API et le
   frontend (images, réplicas, ports, ressources)
3. Deux fichiers de valeurs par environnement : `values-dev.yaml`
   (1 réplica API, tag latest) et `values-prod.yaml` (3 réplicas
   API, tag 1.0.0)
4. Un template de Deployment pour l'API
5. Un template de Service pour l'API

Testez votre chart avec `helm lint` et `helm template`.

### Correction exercice final {collapsible="true"}

**Chart.yaml** :

```yaml
apiVersion: v2
name: filrouge
description: >-
  Application micro-services fil rouge
type: application
version: 0.1.0
appVersion: "1.0.0"
```

**values.yaml** (valeurs par défaut) :

```yaml
api:
  replicaCount: 2
  image:
    repository: mon-api
    tag: "1.0.0"
    pullPolicy: IfNotPresent
  service:
    type: ClusterIP
    port: 3000
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 250m
      memory: 256Mi

frontend:
  replicaCount: 1
  image:
    repository: mon-front
    tag: "1.0.0"
    pullPolicy: IfNotPresent
  service:
    type: ClusterIP
    port: 80
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 100m
      memory: 128Mi
```

**values-dev.yaml** :

```yaml
api:
  replicaCount: 1
  image:
    tag: "latest"
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 100m
      memory: 128Mi

frontend:
  replicaCount: 1
  image:
    tag: "latest"
```

**values-prod.yaml** :

```yaml
api:
  replicaCount: 3
  image:
    tag: "1.0.0"
  resources:
    requests:
      cpu: 250m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

frontend:
  replicaCount: 2
  image:
    tag: "1.0.0"
```

**templates/deployment-api.yaml** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-api
  labels:
    app: {{ .Release.Name }}
    component: api
spec:
  replicas: {{ .Values.api.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
      component: api
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
        component: api
    spec:
      containers:
        - name: api
          image: >-
            {{ .Values.api.image.repository }}:
            {{- .Values.api.image.tag }}
          imagePullPolicy: >-
            {{ .Values.api.image.pullPolicy }}
          ports:
            - containerPort: \
{{ .Values.api.service.port }}
          resources:
            {{- toYaml
              .Values.api.resources
              | nindent 12 }}
```

**templates/service-api.yaml** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-api
  labels:
    app: {{ .Release.Name }}
    component: api
spec:
  type: {{ .Values.api.service.type }}
  ports:
    - port: {{ .Values.api.service.port }}
      targetPort: {{ .Values.api.service.port }}
      protocol: TCP
      name: http
  selector:
    app: {{ .Release.Name }}
    component: api
```

**Validation** :

```bash
# Vérifier la syntaxe
helm lint filrouge/

# Prévisualiser avec les valeurs dev
helm template filrouge-dev filrouge/ \
  -f values-dev.yaml

# Prévisualiser avec les valeurs prod
helm template filrouge-prod filrouge/ \
  -f values-prod.yaml
```

**Explication** : les labels `app` et `component` permettent de
distinguer les différents composants de l'application tout en les
regroupant sous un même nom d'application. Les fichiers
`values-dev.yaml` et `values-prod.yaml` ne contiennent que les
valeurs qui diffèrent des valeurs par défaut, ce qui évite la
duplication. La commande `helm template` avec chaque fichier de
valeurs permet de vérifier visuellement que les manifestes générés
sont corrects avant d'installer.

## Conclusion de la partie

Helm simplifie considérablement le cycle de vie des applications
Kubernetes. En tant qu'utilisateur, vous pouvez installer des
applications complexes en une commande, les configurer via des
fichiers de valeurs et les mettre à jour ou les annuler facilement.
En tant que créateur de charts, vous transformez vos manifestes
statiques en packages réutilisables et configurables par
environnement. La combinaison de templates Go, de fichiers de valeurs
par environnement et du versionnage intégré fait de Helm un outil
incontournable dans la boîte à outils du CDA travaillant avec
Kubernetes.
