# Stratégies de déploiement

## Introduction

Votre application tourne en production avec 5 réplicas. Une
nouvelle version est prête. Comment la déployer sans couper le
service ? Faut-il remplacer tous les pods d'un coup, les mettre
à jour progressivement, ou faire cohabiter les deux versions ?
Le choix de la stratégie de déploiement peut faire la différence
entre une mise à jour transparente et une interruption qui impacte
des milliers d'utilisateurs.

Pensez à la rénovation d'un restaurant. Vous pouvez fermer
entièrement pendant les travaux (Recreate), remplacer les tables
une par une pendant le service (RollingUpdate), ouvrir une
deuxième salle identique et basculer les clients (Blue/Green),
ou inviter quelques habitués à tester la nouvelle salle avant de
l'ouvrir à tous (Canary). Chaque approche a ses avantages et ses
compromis. Kubernetes vous laisse choisir — encore faut-il
comprendre chaque stratégie.

### RollingUpdate : la mise à jour progressive

Comment mettre à jour une application sans aucune interruption de
service ? La stratégie RollingUpdate répond à cette question en
remplaçant les pods anciens par des pods nouveaux de manière
graduelle. C'est la stratégie par défaut de Kubernetes, et celle
que vous utiliserez le plus souvent.

Le mécanisme est le suivant : Kubernetes crée un nouveau
ReplicaSet avec la version mise à jour, y ajoute progressivement
des pods, et réduit en parallèle le nombre de pods dans l'ancien
ReplicaSet. À tout moment, un nombre minimum de pods reste
disponible pour servir le trafic.

Deux paramètres contrôlent le rythme de la mise à jour :

- `maxSurge` : nombre (ou pourcentage) de pods supplémentaires
  autorisés au-delà du nombre de réplicas désiré. Par exemple,
  avec 5 réplicas et `maxSurge: 2`, il peut y avoir jusqu'à 7
  pods actifs simultanément.
- `maxUnavailable` : nombre (ou pourcentage) de pods pouvant être
  indisponibles pendant la mise à jour. Avec 5 réplicas et
  `maxUnavailable: 1`, au moins 4 pods restent toujours
  disponibles.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-filrouge
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
        version: v1
    spec:
      containers:
        - name: api
          image: myapp/api:v1.0
          ports:
            - containerPort: 8080
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
```

```mermaid
sequenceDiagram
    participant K as Kubernetes
    participant RS1 as ReplicaSet v1
    participant RS2 as ReplicaSet v2
    participant S as Service

    Note over RS1: 5 pods v1 actifs
    K->>RS2: Crée ReplicaSet v2
    K->>RS2: Scale à 2 pods (maxSurge)
    Note over RS2: 2 pods v2 démarrent
    K->>RS1: Scale down à 4 (maxUnavailable=1)
    S-->>RS1: Trafic vers v1 (4 pods)
    S-->>RS2: Trafic vers v2 (2 pods)
    K->>RS2: Scale à 4 pods
    K->>RS1: Scale down à 2
    K->>RS2: Scale à 5 pods
    K->>RS1: Scale down à 0
    Note over RS2: 5 pods v2 actifs
```

Pour déclencher une mise à jour, il suffit de modifier l'image :

```bash
# Mettre à jour l'image
kubectl set image deployment/api-filrouge \
  api=myapp/api:v2.0

# Observer le déroulement en temps réel
kubectl rollout status deployment/api-filrouge

# Consulter l'historique
kubectl rollout history deployment/api-filrouge

# Annuler si problème
kubectl rollout undo deployment/api-filrouge
```

#### Exemple pratique {id="exemple-pratique-rolling"}

Observons un rolling update en action avec des détails :

```bash
# Déployer la v1
kubectl apply -f api-deployment-v1.yaml

# Lancer la mise à jour vers v2
kubectl set image deployment/api-filrouge \
  api=myapp/api:v2.0

# Observer les ReplicaSets
kubectl get replicasets -l app=api -w

# Résultat typique :
# NAME              DESIRED  CURRENT  READY
# api-filrouge-abc  5        5        5    ← v1
# api-filrouge-def  0        0        0    ← v2
# api-filrouge-abc  4        5        5
# api-filrouge-def  2        0        0
# api-filrouge-def  2        2        0
# api-filrouge-def  2        2        2
# ...progression...
# api-filrouge-abc  0        0        0
# api-filrouge-def  5        5        5
```

Le rolling update conserve l'ancien ReplicaSet (à 0 réplicas)
pour permettre un rollback rapide.

#### Exercice 1

Vous déployez une API avec 8 réplicas. Vous souhaitez que la mise
à jour soit prudente : au maximum 1 pod supplémentaire pendant la
transition, et jamais plus de 2 pods indisponibles simultanément.
Rédigez la section `strategy` du Deployment correspondant.

##### Correction exercice 1 {collapsible="true"}

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 2
```

**Analyse** :

Avec 8 réplicas, `maxSurge: 1` autorise jusqu'à 9 pods actifs
pendant la transition. `maxUnavailable: 2` garantit qu'au moins
6 pods (8 - 2) restent disponibles à tout moment.

Cette configuration est prudente côté ressources (peu de surplus)
mais accepte une légère baisse de capacité temporaire. Si vous
ne pouvez tolérer aucune baisse de capacité, utilisez plutôt
`maxSurge: 2` et `maxUnavailable: 0` — mais cela consommera
davantage de ressources pendant la transition.

### Recreate : arrêt total puis redémarrage

Parfois, la cohabitation de deux versions n'est pas possible. Si
votre application utilise un schéma de base de données incompatible
entre v1 et v2, ou si elle accède à une ressource exclusive (un
lock fichier, un port unique), le RollingUpdate provoquerait des
conflits. Dans ce cas, la stratégie Recreate est la solution : elle
arrête tous les pods v1 avant de lancer les pods v2.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: legacy-app
spec:
  replicas: 3
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: legacy
  template:
    metadata:
      labels:
        app: legacy
    spec:
      containers:
        - name: app
          image: myapp/legacy:v2.0
          ports:
            - containerPort: 8080
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
```

L'inconvénient est évident : il y a une période d'interruption
entre l'arrêt des anciens pods et le démarrage des nouveaux.
Cette stratégie convient aux environnements de développement, aux
applications internes qui tolèrent un bref downtime, ou aux cas
où la compatibilité des versions est impossible à maintenir.

```mermaid
graph LR
    subgraph "Phase 1 : Arrêt"
        A1["Pod v1 ①"] -->|"terminé"| X1["X"]
        A2["Pod v1 ②"] -->|"terminé"| X2["X"]
        A3["Pod v1 ③"] -->|"terminé"| X3["X"]
    end
    subgraph "Phase 2 : Downtime"
        D["Aucun pod actif"]
    end
    subgraph "Phase 3 : Démarrage"
        B1["Pod v2 ①"]
        B2["Pod v2 ②"]
        B3["Pod v2 ③"]
    end
    X1 --> D
    X2 --> D
    X3 --> D
    D --> B1
    D --> B2
    D --> B3
```

### Blue/Green : bascule instantanée

Vous souhaitez tester la nouvelle version en conditions réelles
avant de basculer le trafic, tout en gardant la possibilité de
revenir à l'ancienne version en quelques secondes ? La stratégie
Blue/Green est faite pour cela.

Le principe est simple : vous maintenez deux déploiements complets
— le « Blue » (version actuelle en production) et le « Green »
(nouvelle version prête). Un Service Kubernetes pointe vers le
déploiement Blue. Quand vous êtes prêt, vous modifiez le selector
du Service pour pointer vers le Green. Le rollback est instantané :
il suffit de re-basculer le selector.

Kubernetes ne fournit pas nativement de mécanisme Blue/Green, mais
il se réalise facilement avec deux Deployments et un Service :

```yaml
# Deployment Blue (version actuelle)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
      slot: blue
  template:
    metadata:
      labels:
        app: api
        slot: blue
        version: v1.0
    spec:
      containers:
        - name: api
          image: myapp/api:v1.0
          ports:
            - containerPort: 8080
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
---
# Deployment Green (nouvelle version)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
      slot: green
  template:
    metadata:
      labels:
        app: api
        slot: green
        version: v2.0
    spec:
      containers:
        - name: api
          image: myapp/api:v2.0
          ports:
            - containerPort: 8080
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
---
# Service pointant vers Blue
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api
    slot: blue
  ports:
    - port: 80
      targetPort: 8080
```

```mermaid
graph TB
    U[Utilisateurs] --> SVC[Service api-service]

    subgraph "Déploiement Blue - v1.0"
        B1["api-blue pod ①"]
        B2["api-blue pod ②"]
        B3["api-blue pod ③"]
    end

    subgraph "Déploiement Green - v2.0"
        G1["api-green pod ①"]
        G2["api-green pod ②"]
        G3["api-green pod ③"]
    end

    SVC -->|"selector: slot=blue"| B1
    SVC -->|"selector: slot=blue"| B2
    SVC -->|"selector: slot=blue"| B3
    SVC -.->|"après bascule"| G1
    SVC -.->|"après bascule"| G2
    SVC -.->|"après bascule"| G3
```

La bascule s'effectue en une seule commande :

```bash
# Basculer le trafic vers Green
kubectl patch service api-service \
  -p '{"spec":{"selector":{"slot":"green"}}}'

# Vérifier
kubectl describe service api-service

# Rollback instantané vers Blue
kubectl patch service api-service \
  -p '{"spec":{"selector":{"slot":"blue"}}}'
```

L'avantage principal est la rapidité de bascule et de rollback.
L'inconvénient est la consommation de ressources : les deux
versions tournent en parallèle pendant la phase de validation.

#### Exercice 2

Quels sont les avantages et les inconvénients de la stratégie
Blue/Green par rapport au RollingUpdate ? Dans quel scénario
professionnel choisiriez-vous l'une plutôt que l'autre ?

##### Correction exercice 2 {collapsible="true"}

**Avantages du Blue/Green** :

- Bascule et rollback quasi instantanés (changement de selector)
- Possibilité de tester la nouvelle version en conditions réelles
  avant de basculer le trafic
- Aucune cohabitation de versions pendant le service (pas de
  requêtes mixtes v1/v2)

**Inconvénients du Blue/Green** :

- Double consommation de ressources pendant la phase de validation
- Plus complexe à mettre en place (deux Deployments à gérer)
- Pas natif dans Kubernetes (nécessite une orchestration manuelle
  ou un outil tiers)

**Avantages du RollingUpdate** :

- Natif et simple à configurer
- Pas de ressources supplémentaires significatives
- Aucun downtime

**Scénarios de choix** :

- **RollingUpdate** : mises à jour fréquentes d'une API stateless
  compatible entre versions, équipe petite, budget ressources limité
- **Blue/Green** : mise en production majeure avec risque élevé,
  changement de schéma de données, besoin de validation complète
  avant exposition au trafic réel, conformité exigeant un rollback
  immédiat garanti

### Canary : déploiement progressif

Le canary est la stratégie la plus prudente. Son nom vient des
canaris utilisés autrefois dans les mines de charbon pour détecter
les gaz toxiques : si le canari tombait, les mineurs évacuaient.
De la même manière, un déploiement canary expose la nouvelle
version à un petit pourcentage d'utilisateurs. Si tout va bien,
on augmente progressivement ; si un problème survient, seule une
fraction des utilisateurs est impactée.

Dans sa forme la plus simple avec Kubernetes natif, le canary
repose sur le ratio de réplicas entre deux Deployments partageant
le même label. Un Service sélectionne les pods des deux
Deployments, et le ratio de trafic est approximativement
proportionnel au ratio de pods.

```yaml
# Deployment stable (90 % du trafic)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: api
      track: stable
  template:
    metadata:
      labels:
        app: api
        track: stable
    spec:
      containers:
        - name: api
          image: myapp/api:v1.0
          ports:
            - containerPort: 8080
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
---
# Deployment canary (10 % du trafic)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api
      track: canary
  template:
    metadata:
      labels:
        app: api
        track: canary
    spec:
      containers:
        - name: api
          image: myapp/api:v2.0
          ports:
            - containerPort: 8080
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
---
# Service commun (sélectionne les deux)
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 8080
```

Le Service sélectionne tous les pods ayant le label `app: api`,
soit 9 pods v1 et 1 pod v2. Environ 10 % du trafic atteint la
v2. Pour augmenter la proportion, vous modifiez les réplicas :

```bash
# Passer à 20 % canary
kubectl scale deployment api-stable --replicas=8
kubectl scale deployment api-canary --replicas=2

# Passer à 50 % canary
kubectl scale deployment api-stable --replicas=5
kubectl scale deployment api-canary --replicas=5

# Promotion complète
kubectl scale deployment api-stable --replicas=0
kubectl scale deployment api-canary --replicas=10
```

```mermaid
graph TB
    SVC[Service api-service<br/>selector: app=api]

    subgraph "api-stable - 9 réplicas v1.0"
        S1[pod v1] & S2[pod v1] & S3[pod v1]
        S4[pod v1] & S5[pod v1] & S6[pod v1]
        S7[pod v1] & S8[pod v1] & S9[pod v1]
    end

    subgraph "api-canary - 1 réplica v2.0"
        C1[pod v2]
    end

    SVC -->|"≈90%"| S1
    SVC -->|"≈10%"| C1
```

<note>
Pour un contrôle plus fin du routage du trafic (par exemple,
envoyer exactement 5 % du trafic au canary indépendamment du
nombre de réplicas), il faut utiliser un service mesh comme Istio
ou Linkerd. Ces outils sortent du cadre de cette formation mais
constituent une piste d'approfondissement intéressante.
</note>

#### Exemple pratique {id="exemple-pratique-canary"}

Mettons en place un canary et surveillons son comportement :

```bash
# Déployer les deux versions
kubectl apply -f api-stable.yaml
kubectl apply -f api-canary.yaml
kubectl apply -f api-service.yaml

# Vérifier la répartition
kubectl get pods -l app=api -o wide \
  --show-labels

# Tester la répartition du trafic
# (depuis un pod dans le cluster)
kubectl run test-client --rm -it \
  --image=busybox:1.36 -- sh -c '
  for i in $(seq 1 20); do
    wget -q -O- http://api-service/version
    echo ""
  done'
```

Vous devriez observer environ 2 réponses sur 20 provenant de la
v2 (le pod canary).

#### Exercice 3

Vous souhaitez déployer une nouvelle version de votre frontend
avec une approche canary. Vous avez actuellement 6 réplicas en
production. Vous voulez exposer la nouvelle version à environ
15 % des utilisateurs. Combien de réplicas stable et canary
devez-vous configurer ? Rédigez la section `spec` des deux
Deployments (pas besoin du Service).

##### Correction exercice 3 {collapsible="true"}

Pour obtenir environ 15 % de trafic canary, il faut un ratio
d'environ 1 pod canary pour 6 pods stable. Avec un total de 7
pods (6 stable + 1 canary), le canary reçoit environ 14,3 % du
trafic — la proportion la plus proche de 15 % avec des entiers.

Une alternative est d'utiliser 5 stable + 1 canary (≈ 16,7 %)
pour consommer moins de ressources au total.

**Option retenue : 6 stable + 1 canary (≈ 14,3 %)** :

```yaml
# Deployment stable
apiVersion: apps/v1
kind: Deployment
metadata:
  name: front-stable
spec:
  replicas: 6
  selector:
    matchLabels:
      app: front
      track: stable
  template:
    metadata:
      labels:
        app: front
        track: stable
    spec:
      containers:
        - name: front
          image: myapp/front:v1.0
          ports:
            - containerPort: 80
          resources:
            limits:
              memory: "128Mi"
              cpu: "200m"
---
# Deployment canary
apiVersion: apps/v1
kind: Deployment
metadata:
  name: front-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: front
      track: canary
  template:
    metadata:
      labels:
        app: front
        track: canary
    spec:
      containers:
        - name: front
          image: myapp/front:v2.0
          ports:
            - containerPort: 80
          resources:
            limits:
              memory: "128Mi"
              cpu: "200m"
```

**Point d'attention** : le label `app: front` est commun aux deux
Deployments pour que le Service les sélectionne tous les deux. Le
label `track` permet de les distinguer pour le scaling individuel.

## Exercice final

Votre entreprise développe une plateforme e-commerce. L'équipe
prépare une mise à jour majeure de l'API de paiement (passage de
v3.1 à v4.0) qui modifie le format des réponses. L'équipe front
a adapté son code mais vous n'êtes pas certain que tout fonctionne
parfaitement. Vous avez actuellement 10 réplicas de l'API de
paiement en production.

Proposez un plan de déploiement en trois phases :

1. **Phase 1** : déployer la v4.0 en canary à 10 % du trafic
   pendant 1 heure pour surveiller les erreurs
2. **Phase 2** : si la phase 1 est concluante, passer à 50 %
   pendant 30 minutes
3. **Phase 3** : basculer tout le trafic sur v4.0

Rédigez les manifestes YAML pour la phase 1 et donnez les
commandes `kubectl` pour les phases 2 et 3. Prévoyez également
la commande de rollback d'urgence.

### Correction exercice final {collapsible="true"}

**Phase 1 — Canary à 10 %** :

```yaml
# Deployment stable v3.1 (90 %)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: payment-api
      track: stable
  template:
    metadata:
      labels:
        app: payment-api
        track: stable
    spec:
      containers:
        - name: api
          image: myapp/payment:v3.1
          ports:
            - containerPort: 8080
          resources:
            limits:
              memory: "512Mi"
              cpu: "1"
---
# Deployment canary v4.0 (10 %)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: payment-api
      track: canary
  template:
    metadata:
      labels:
        app: payment-api
        track: canary
    spec:
      containers:
        - name: api
          image: myapp/payment:v4.0
          ports:
            - containerPort: 8080
          resources:
            limits:
              memory: "512Mi"
              cpu: "1"
---
# Service commun
apiVersion: v1
kind: Service
metadata:
  name: payment-service
spec:
  selector:
    app: payment-api
  ports:
    - port: 80
      targetPort: 8080
```

**Phase 2 — Passage à 50 %** :

```bash
kubectl scale deployment payment-stable \
  --replicas=5
kubectl scale deployment payment-canary \
  --replicas=5
```

**Phase 3 — Promotion complète** :

```bash
kubectl scale deployment payment-canary \
  --replicas=10
kubectl scale deployment payment-stable \
  --replicas=0
```

**Rollback d'urgence** (à n'importe quelle phase) :

```bash
# Remettre tout le trafic sur v3.1
kubectl scale deployment payment-stable \
  --replicas=10
kubectl scale deployment payment-canary \
  --replicas=0
```

**Points de surveillance pendant le canary** :

- Taux d'erreurs HTTP 5xx sur le pod canary
- Latence des réponses comparée au stable
- Logs d'erreurs avec `kubectl logs -l track=canary`
- Retour utilisateurs (si applicable)

Si le taux d'erreurs dépasse un seuil défini (par exemple 1 %),
appliquer immédiatement le rollback d'urgence.

## Conclusion de la partie

Vous disposez maintenant de quatre stratégies de déploiement dans
votre boîte à outils. Le RollingUpdate convient à la majorité des
cas quotidiens grâce à sa simplicité et son absence de downtime.
Le Recreate s'impose quand la cohabitation de versions est
impossible. Le Blue/Green offre une bascule et un rollback
instantanés au prix de ressources doublées. Le Canary permet de
valider une nouvelle version avec un risque minimal. En tant que
développeur, savoir choisir et justifier la bonne stratégie est
un atout majeur pour la mise en production de vos applications.
