# Sécurité de base dans Kubernetes

## Introduction

Imaginez un immeuble de bureaux sans badges d'accès, sans serrures
sur les portes et où chaque employé aurait les clés du coffre-fort.
Absurde ? C'est pourtant l'état par défaut d'un cluster Kubernetes
si vous ne configurez pas la sécurité : tous les pods peuvent
communiquer entre eux, tourner en tant que root et accéder à
l'API server avec des permissions étendues.

La sécurité Kubernetes repose sur un principe fondamental : **le
moindre privilège**. Chaque composant ne doit disposer que des
permissions strictement nécessaires à son fonctionnement. Dans cette
partie, nous allons verrouiller progressivement notre cluster en
abordant le RBAC, les ServiceAccounts, les SecurityContexts et les
Pod Security Standards.

### RBAC : le contrôle d'accès basé sur les rôles

Vous travaillez dans une entreprise. Le comptable a accès aux
fichiers financiers, le développeur au code source, le stagiaire à
la documentation. Personne n'a accès à tout, et c'est normal. Le
RBAC (Role-Based Access Control) applique exactement cette logique
à Kubernetes.

#### Les quatre objets du RBAC

Le système RBAC de Kubernetes repose sur quatre objets qui
fonctionnent par paires :

```mermaid
flowchart TD
    subgraph Portée Namespace
        R[Role] -->|définit| P1[Permissions]
        RB[RoleBinding] -->|lie| R
        RB -->|à| S1[Sujet]
    end

    subgraph Portée Cluster
        CR[ClusterRole] -->|définit| P2[Permissions]
        CRB[ClusterRoleBinding] -->|lie| CR
        CRB -->|à| S2[Sujet]
    end

    S1 --> U1[User]
    S1 --> G1[Group]
    S1 --> SA1[ServiceAccount]

    S2 --> U2[User]
    S2 --> G2[Group]
    S2 --> SA2[ServiceAccount]

    style R fill:#f0f0f0,stroke:#333
    style CR fill:#f0f0f0,stroke:#333
    style RB fill:#f0f0f0,stroke:#333
    style CRB fill:#f0f0f0,stroke:#333
```

- **Role** : définit un ensemble de permissions (verbes sur des
  ressources) dans un namespace spécifique
- **ClusterRole** : même chose, mais valable sur tout le cluster
- **RoleBinding** : associe un Role à un ou plusieurs sujets
  (utilisateur, groupe ou ServiceAccount) dans un namespace
- **ClusterRoleBinding** : associe un ClusterRole à des sujets sur
  l'ensemble du cluster

#### Écriture d'un Role

Un Role spécifie les **ressources** (pods, services, deployments...)
et les **verbes** (get, list, watch, create, update, delete) autorisés :

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: api-reader
  namespace: dev
rules:
  # Lecture seule sur les pods et les logs
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
  # Lecture seule sur les services
  - apiGroups: [""]
    resources: ["services"]
    verbs: ["get", "list"]
  # Lecture et mise à jour des deployments
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "update"]
```

**Points clés** :

- `apiGroups: [""]` désigne le core API group (pods, services,
  configmaps, secrets)
- `apiGroups: ["apps"]` désigne le groupe qui contient les
  Deployments, StatefulSets, DaemonSets
- Les verbes déterminent les actions autorisées : `get` pour lire
  une ressource spécifique, `list` pour lister toutes les
  ressources, `watch` pour observer les changements en temps réel

#### Écriture d'un RoleBinding

Le RoleBinding fait le lien entre le Role et le sujet qui en
bénéficie :

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: api-reader-binding
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: api-sa
    namespace: dev
roleRef:
  kind: Role
  name: api-reader
  apiGroup: rbac.authorization.k8s.io
```

Ce RoleBinding accorde au ServiceAccount `api-sa` les permissions
définies dans le Role `api-reader`, uniquement dans le namespace
`dev`.

#### Exemple pratique {id="exemple-pratique-rbac"}

Créons un rôle limité pour un développeur qui doit pouvoir consulter
les pods mais pas les supprimer :

```bash
# Créer le namespace
kubectl create namespace dev

# Appliquer le Role
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: dev-viewer
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
EOF

# Créer un ServiceAccount
kubectl create serviceaccount dev-sa \
  -n dev

# Lier le rôle au ServiceAccount
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-viewer-binding
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: dev-sa
    namespace: dev
roleRef:
  kind: Role
  name: dev-viewer
  apiGroup: rbac.authorization.k8s.io
EOF

# Tester : cette commande devrait fonctionner
kubectl get pods -n dev \
  --as=system:serviceaccount:dev:dev-sa

# Tester : cette commande devrait être refusée
kubectl delete pod nginx -n dev \
  --as=system:serviceaccount:dev:dev-sa
```

La dernière commande renverra une erreur de type `Forbidden`, ce qui
confirme que le RBAC fonctionne correctement.

#### Exercice 1

Vous devez créer un Role nommé `deployer` dans le namespace
`staging` qui permet de :

- lire, créer et mettre à jour les Deployments
- lire les pods et leurs logs
- lire les services

Écrivez le manifeste YAML du Role et un RoleBinding qui lie ce rôle
à un ServiceAccount nommé `ci-bot`.

##### Correction exercice 1 {collapsible="true"}

Voici les deux manifestes à créer :

```yaml
# role-deployer.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer
  namespace: staging
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create",
            "update"]
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["services"]
    verbs: ["get", "list", "watch"]
---
# rolebinding-deployer.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: deployer-binding
  namespace: staging
subjects:
  - kind: ServiceAccount
    name: ci-bot
    namespace: staging
roleRef:
  kind: Role
  name: deployer
  apiGroup: rbac.authorization.k8s.io
```

**Explication** : le Role `deployer` autorise les opérations de
lecture et de création/mise à jour sur les Deployments, mais pas la
suppression (`delete` n'est pas dans les verbes). Les pods et les
services sont en lecture seule, ce qui est suffisant pour un agent
de CI/CD qui déploie et vérifie le résultat. Le RoleBinding associe
ce rôle au ServiceAccount `ci-bot` dans le namespace `staging`
uniquement.

---

### ServiceAccount : l'identité des pods

Quand un être humain se connecte à un système, il utilise un nom
d'utilisateur et un mot de passe. Mais un pod n'est pas un humain.
Comment s'identifie-t-il auprès de l'API server ? C'est le rôle du
ServiceAccount.

#### Fonctionnement des ServiceAccounts

Chaque pod dans Kubernetes est associé à un ServiceAccount. Si vous
n'en spécifiez pas, le pod utilise le ServiceAccount `default` du
namespace, qui dispose de permissions minimales.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: api-sa
  namespace: dev
automountServiceAccountToken: true
```

Pour associer un ServiceAccount à un déploiement :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: dev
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
      serviceAccountName: api-sa
      containers:
        - name: api
          image: mon-api:v1
```

**Bonne pratique** : créez un ServiceAccount dédié pour chaque
application plutôt que d'utiliser le ServiceAccount `default`. Si
votre application n'a pas besoin d'accéder à l'API Kubernetes,
désactivez le montage automatique du token :

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: api-sa
  namespace: dev
automountServiceAccountToken: false
```

Cela empêche le pod d'interagir avec l'API server, ce qui réduit la
surface d'attaque en cas de compromission du conteneur.

---

### SecurityContext : verrouiller les conteneurs

Avez-vous déjà laissé la porte d'entrée de votre appartement grande
ouverte en partant au travail ? Probablement pas. Pourtant, par
défaut, un conteneur Kubernetes tourne en tant que root avec un
accès complet au système de fichiers. Le SecurityContext permet de
verrouiller ces comportements.

#### SecurityContext au niveau pod et conteneur

Le SecurityContext peut être défini à deux niveaux : au niveau du
pod (appliqué à tous les conteneurs) et au niveau de chaque
conteneur (surcharge les valeurs du pod).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: dev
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
      serviceAccountName: api-sa
      # SecurityContext au niveau pod
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
      containers:
        - name: api
          image: mon-api:v1
          # SecurityContext au niveau conteneur
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          # Volumes pour les répertoires
          # en écriture nécessaires
          volumeMounts:
            - name: tmp
              mountPath: /tmp
            - name: cache
              mountPath: /app/cache
      volumes:
        - name: tmp
          emptyDir: {}
        - name: cache
          emptyDir: {}
```

**Explications des directives clés** :

- `runAsNonRoot: true` : interdit au conteneur de tourner en root
- `runAsUser: 1000` : force l'exécution avec l'UID 1000
- `readOnlyRootFilesystem: true` : le système de fichiers du
  conteneur est en lecture seule
- `allowPrivilegeEscalation: false` : empêche un processus
  d'acquérir plus de privilèges que son parent
- `capabilities.drop: [ALL]` : retire toutes les capabilities Linux
  (accès réseau bas niveau, chargement de modules noyau, etc.)

Lorsque `readOnlyRootFilesystem` est activé, les répertoires
nécessitant de l'écriture (comme `/tmp`) doivent être montés via des
volumes `emptyDir`.

#### Exercice 2

Modifiez le déploiement suivant pour appliquer un SecurityContext
restrictif :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: mon-front:v1
          ports:
            - containerPort: 3000
```

Le conteneur doit tourner en tant que non-root (UID 1001), avec un
système de fichiers en lecture seule et sans possibilité d'escalade
de privilèges. Le frontend écrit dans `/tmp` pour ses fichiers
temporaires.

##### Correction exercice 2 {collapsible="true"}

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        runAsGroup: 1001
        fsGroup: 1001
      containers:
        - name: frontend
          image: mon-front:v1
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

**Explication** : le SecurityContext au niveau pod fixe l'identité
d'exécution (UID/GID 1001, non-root). Au niveau conteneur, on
verrouille le système de fichiers et on retire toutes les
capabilities. Le volume `emptyDir` monté sur `/tmp` fournit un
espace d'écriture sans compromettre le reste du système de fichiers.

---

### Pod Security Standards

Les SecurityContexts sont puissants mais doivent être configurés pod
par pod. Comment s'assurer que tous les pods d'un namespace
respectent un niveau de sécurité minimum ? C'est le rôle des
**Pod Security Standards** (PSS), qui définissent trois niveaux de
restriction :

| Niveau | Description | Usage typique |
|--------|-------------|---------------|
| **Privileged** | Aucune restriction | Agents système, CNI |
| **Baseline** | Restrictions minimales sensées | Applications standards |
| **Restricted** | Restrictions maximales | Applications sensibles |

L'application se fait via des labels sur le namespace :

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  labels:
    # Applique le niveau restricted
    pod-security.kubernetes.io/enforce: restricted
    # Avertit si baseline n'est pas respecté
    pod-security.kubernetes.io/warn: restricted
    # Audite les violations
    pod-security.kubernetes.io/audit: restricted
```

Les trois modes d'action sont complémentaires :

- **enforce** : les pods non conformes sont refusés
- **warn** : un avertissement est affiché mais le pod est accepté
- **audit** : la violation est enregistrée dans les logs d'audit

**Bonne pratique pour un CDA** : commencez par `warn` et `audit` en
mode `restricted` pour identifier les pods non conformes, puis
passez en `enforce` une fois les manifestes corrigés.

#### Bonnes pratiques de sécurité pour un CDA

Pour résumer les principes essentiels à retenir :

1. **Images minimales** : utilisez des images de base légères
   (`alpine`, `distroless`) pour réduire la surface d'attaque
2. **Scan de vulnérabilités** : intégrez un scanner d'images
   (Trivy, Grype) dans votre pipeline CI/CD
3. **Moindre privilège** : chaque ServiceAccount ne doit avoir que
   les permissions nécessaires
4. **Pas de root** : configurez `runAsNonRoot: true` sur tous vos
   déploiements
5. **Système de fichiers en lecture seule** : activez
   `readOnlyRootFilesystem` et montez des volumes temporaires si
   nécessaire
6. **NetworkPolicies** : restreignez les communications réseau
   (vu dans le module 11)
7. **Secrets** : ne commitez jamais de secrets dans Git, utilisez
   les objets Secret de Kubernetes ou des outils comme Sealed
   Secrets

## Exercice final

Vous devez sécuriser le déploiement de l'API du projet fil rouge.
Réalisez les actions suivantes :

1. Créez un ServiceAccount nommé `api-sa` dans le namespace `dev`
   avec le montage de token désactivé (l'API n'a pas besoin de
   contacter l'API server Kubernetes)
2. Créez un Role `api-role` qui autorise uniquement la lecture des
   ConfigMaps et des Secrets dans le namespace `dev`
3. Créez un RoleBinding liant `api-role` à `api-sa`
4. Modifiez le déploiement de l'API pour utiliser `api-sa` et
   appliquer un SecurityContext restrictif (non-root, UID 1000,
   système de fichiers en lecture seule, aucune capability)
5. Configurez le namespace `dev` avec les Pod Security Standards
   en mode `restricted` (warn + audit d'abord, enforce ensuite)

### Correction exercice final {collapsible="true"}

**Étape 1 : ServiceAccount**

```yaml
# serviceaccount.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: api-sa
  namespace: dev
automountServiceAccountToken: false
```

**Étape 2 : Role**

```yaml
# role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: api-role
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["configmaps", "secrets"]
    verbs: ["get", "list", "watch"]
```

**Étape 3 : RoleBinding**

```yaml
# rolebinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: api-role-binding
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: api-sa
    namespace: dev
roleRef:
  kind: Role
  name: api-role
  apiGroup: rbac.authorization.k8s.io
```

**Étape 4 : Deployment sécurisé**

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: dev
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
      serviceAccountName: api-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
      containers:
        - name: api
          image: mon-api:v1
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

**Étape 5 : Pod Security Standards sur le namespace**

```bash
# D'abord en mode warn + audit
kubectl label namespace dev \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted

# Vérifier les éventuels avertissements
# puis passer en enforce
kubectl label namespace dev \
  pod-security.kubernetes.io/enforce=restricted
```

**Explication** : l'approche progressive (warn puis enforce) permet
de détecter les pods non conformes avant de bloquer leur déploiement.
Le ServiceAccount avec `automountServiceAccountToken: false` empêche
le pod d'accéder à l'API Kubernetes, mais le Role est tout de même
créé au cas où cette fonctionnalité serait réactivée ultérieurement.

## Conclusion de la partie

La sécurité Kubernetes repose sur des couches complémentaires. Le
RBAC contrôle qui peut faire quoi sur le cluster. Les
ServiceAccounts donnent une identité aux pods, permettant de leur
appliquer des permissions spécifiques. Les SecurityContexts
verrouillent le comportement des conteneurs au niveau système. Les
Pod Security Standards garantissent un niveau de sécurité minimal
à l'échelle du namespace. Combinées, ces mesures transforment un
cluster ouvert par défaut en un environnement maîtrisé et conforme
au principe du moindre privilège.
