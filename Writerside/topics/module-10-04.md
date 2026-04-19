# Autoscaling

## Introduction

Vous avez configuré votre application avec un nombre fixe de
réplicas. Mais que se passe-t-il lors d'un pic de trafic —
une vente flash, un lancement produit, un article viral ? Avec un
nombre fixe de pods, soit vous sur-provisionnez en permanence (et
gaspillez des ressources), soit vous sous-provisionnez (et vos
utilisateurs subissent des lenteurs). Comment adapter
automatiquement la capacité à la demande réelle ?

Pensez à un centre d'appels. En période calme, 5 opérateurs
suffisent. Pendant les soldes, il en faut 30. Un bon gestionnaire
ne garde pas 30 opérateurs en permanence — il embauche des
intérimaires quand le volume d'appels augmente et réduit l'effectif
quand il diminue. Le HorizontalPodAutoscaler (HPA) de Kubernetes
joue exactement ce rôle : il surveille la charge de vos pods et
ajuste leur nombre en temps réel.

### Le metrics-server : source de données pour le scaling

Avant de configurer l'autoscaling, une question se pose :
comment Kubernetes connaît-il la consommation de CPU et de mémoire
de chaque pod ? Par défaut, il ne la connaît pas. C'est le rôle
du metrics-server, un composant léger qui collecte les métriques
de ressources auprès des kubelets de chaque nœud.

Le metrics-server est le fournisseur des données utilisées par
`kubectl top` et par le HPA. Sans lui, l'autoscaling ne peut pas
fonctionner. Sur un cluster kubeadm, il doit être installé
manuellement.

```bash
# Vérifier si metrics-server est installé
kubectl get deployment metrics-server \
  -n kube-system

# Si absent, installer via le manifeste officiel
kubectl apply -f \
  https://github.com/kubernetes-sigs/\
metrics-server/releases/latest/download/\
components.yaml
```

<warning>
Sur un cluster Multipass avec des certificats auto-signés, le
metrics-server peut échouer à se connecter aux kubelets. Dans ce
cas, ajoutez l'argument `--kubelet-insecure-tls` au Deployment
du metrics-server. Ce paramètre ne doit jamais être utilisé en
production.
</warning>

Pour vérifier que le metrics-server fonctionne :

```bash
# Métriques des nœuds
kubectl top nodes

# Métriques des pods
kubectl top pods

# Résultat attendu :
# NAME        CPU(cores)  MEMORY(bytes)
# api-xyz     25m         64Mi
# api-abc     30m         68Mi
```

Si `kubectl top` retourne des résultats, le metrics-server est
opérationnel et le HPA pourra fonctionner.

#### Exemple pratique {id="exemple-pratique-metrics"}

Explorons les métriques disponibles :

```bash
# Métriques détaillées par namespace
kubectl top pods -n default \
  --sort-by=cpu

# Métriques d'un pod spécifique
kubectl top pod api-filrouge-xyz

# Métriques de tous les conteneurs d'un pod
kubectl top pod api-filrouge-xyz \
  --containers
```

Ces commandes vous permettent de comprendre la consommation de
vos pods et de choisir des seuils de scaling pertinents.

### Le HorizontalPodAutoscaler (HPA)

Le HPA est le mécanisme central de l'autoscaling dans Kubernetes.
Il surveille une ou plusieurs métriques (CPU, mémoire, métriques
personnalisées) et ajuste automatiquement le nombre de réplicas
d'un Deployment, d'un ReplicaSet ou d'un StatefulSet.

Le fonctionnement du HPA suit un cycle simple :

1. Toutes les 15 secondes (par défaut), le HPA interroge le
   metrics-server
2. Il calcule le ratio entre la valeur actuelle et la valeur cible
3. Il déduit le nombre de réplicas nécessaire
4. Il ajuste le nombre de réplicas dans les limites configurées

La formule de calcul est :

```
réplicas désirés = ceil(
  réplicas actuels
  × (métrique actuelle / métrique cible)
)
```

Par exemple, avec 3 réplicas et une utilisation CPU de 75 % pour
une cible de 50 % :

```
réplicas = ceil(3 × (75 / 50)) = ceil(4.5) = 5
```

Kubernetes passera à 5 réplicas pour ramener l'utilisation moyenne
autour de 50 %.

Voici un manifeste HPA complet :

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-filrouge
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Pods
          value: 2
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Percent
          value: 100
          periodSeconds: 60
```

Analysons les sections importantes :

- `scaleTargetRef` : cible du scaling (ici le Deployment
  `api-filrouge`)
- `minReplicas` / `maxReplicas` : bornes du scaling (jamais
  moins de 2, jamais plus de 10)
- `metrics` : la cible est 50 % d'utilisation CPU moyenne et
  70 % de mémoire. Le HPA utilise la métrique qui demande le
  plus de réplicas.
- `behavior.scaleDown` : réduit de maximum 2 pods par minute,
  avec une fenêtre de stabilisation de 5 minutes (évite les
  oscillations)
- `behavior.scaleUp` : peut doubler le nombre de pods par
  minute, avec seulement 30 secondes de stabilisation (réaction
  rapide aux pics)

```mermaid
sequenceDiagram
    participant HPA as HPA Controller
    participant MS as metrics-server
    participant D as Deployment
    participant P as Pods

    loop Toutes les 15 secondes
        HPA->>MS: Récupérer métriques CPU
        MS-->>HPA: CPU moyen = 75%
        HPA->>HPA: Calcul : ceil(3 × 75/50) = 5
        HPA->>D: Scale à 5 réplicas
        D->>P: Crée 2 pods supplémentaires
    end

    Note over HPA: Plus tard, trafic diminue
    loop Toutes les 15 secondes
        HPA->>MS: Récupérer métriques CPU
        MS-->>HPA: CPU moyen = 30%
        HPA->>HPA: Calcul : ceil(5 × 30/50) = 3
        Note over HPA: Stabilisation 5 min
        HPA->>D: Scale à 3 réplicas
        D->>P: Supprime 2 pods
    end
```

<tip>
Le champ `behavior` est optionnel mais fortement recommandé en
production. Sans lui, le HPA peut osciller rapidement entre scale
up et scale down (phénomène de « flapping »). La fenêtre de
stabilisation de 300 secondes pour le scale down est une bonne
pratique courante.
</tip>

Un point crucial : pour que le HPA fonctionne, les conteneurs
doivent avoir des `requests` de ressources définies. Le HPA
calcule le pourcentage d'utilisation par rapport aux requests,
pas aux limits :

```yaml
containers:
  - name: api
    image: myapp/api:v1.0
    resources:
      requests:
        cpu: "250m"
        memory: "128Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
```

Si le pod utilise 125m de CPU avec un request de 250m,
l'utilisation est de 50 %.

#### Exemple pratique {id="exemple-pratique-hpa"}

Mettons en place un HPA et générons de la charge pour observer le
scaling :

```bash
# 1. Déployer l'application avec requests
kubectl apply -f api-deployment.yaml

# 2. Créer le HPA
kubectl apply -f api-hpa.yaml

# 3. Vérifier l'état du HPA
kubectl get hpa api-hpa

# Résultat :
# NAME     REFERENCE           TARGETS  MIN  MAX  REPLICAS
# api-hpa  Deployment/api-fr.  12%/50%  2    10   2

# 4. Générer de la charge
kubectl run load-generator --rm -it \
  --image=busybox:1.36 -- sh -c '
  while true; do
    wget -q -O- http://api-service:8080/;
    done'

# 5. Observer le scaling en temps réel
kubectl get hpa api-hpa -w

# 6. Observer les pods apparaître
kubectl get pods -l app=api -w
```

Après quelques minutes de charge, vous verrez le nombre de
réplicas augmenter. En arrêtant le générateur de charge
(Ctrl+C), les réplicas diminueront progressivement après la
fenêtre de stabilisation.

#### Exercice 1

Le HPA suivant est configuré pour une API de e-commerce :

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: shop-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: shop-api
  minReplicas: 1
  maxReplicas: 50
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 80
```

L'API a actuellement 4 réplicas avec une utilisation CPU moyenne
de 120 %. Combien de réplicas le HPA va-t-il demander ? Identifiez
également deux problèmes potentiels dans cette configuration.

##### Correction exercice 1 {collapsible="true"}

**Calcul du nombre de réplicas** :

```
réplicas = ceil(4 × (120 / 80)) = ceil(6) = 6
```

Le HPA va passer à 6 réplicas.

**Problèmes identifiés** :

1. **`minReplicas: 1` est risqué** pour un e-commerce. Si le
   trafic diminue, le HPA peut descendre à 1 seul pod. Si ce pod
   tombe en panne, l'application est entièrement indisponible le
   temps qu'un nouveau pod démarre. Un minimum de 2 ou 3 est plus
   prudent pour la haute disponibilité.

2. **`averageUtilization: 80` est trop élevé**. À 80 %
   d'utilisation moyenne, les pods travaillent presque à pleine
   capacité. Un pic soudain dépassera 100 % avant que le HPA
   n'ait le temps de créer de nouveaux pods (le cycle de
   vérification est de 15 secondes, plus le temps de démarrage
   des pods). Une cible de 50-60 % laisse une marge de manœuvre
   pour absorber les variations.

3. **Absence de `behavior`**. Sans fenêtre de stabilisation, le
   HPA peut osciller rapidement. De plus, `maxReplicas: 50` sans
   politique de scale up progressive pourrait créer 50 pods d'un
   coup et surcharger le cluster.

### Introduction au VerticalPodAutoscaler (VPA)

Le HPA ajuste le nombre de pods. Mais que faire si un pod unique
a besoin de plus de CPU ou de mémoire ? C'est le rôle du
VerticalPodAutoscaler (VPA), qui ajuste les requests et limits
des conteneurs plutôt que le nombre de réplicas.

Le VPA n'est pas inclus par défaut dans Kubernetes — c'est un
projet complémentaire qui doit être installé séparément. Son
fonctionnement repose sur trois composants :

- **Recommender** : analyse l'historique de consommation et
  propose des valeurs de requests/limits
- **Updater** : applique les recommandations en redémarrant les
  pods concernés
- **Admission Controller** : injecte les valeurs recommandées
  dans les nouveaux pods

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: api-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-filrouge
  updatePolicy:
    updateMode: "Off"
  resourcePolicy:
    containerPolicies:
      - containerName: api
        minAllowed:
          cpu: "100m"
          memory: "64Mi"
        maxAllowed:
          cpu: "2"
          memory: "1Gi"
```

Dans cet exemple, `updateMode: "Off"` signifie que le VPA ne
modifie pas automatiquement les pods — il se contente de fournir
des recommandations consultables. C'est le mode le plus sûr pour
commencer :

```bash
# Consulter les recommandations
kubectl describe vpa api-vpa

# Résultat typique :
# Recommendation:
#   Container Recommendations:
#     Container Name: api
#     Lower Bound:
#       Cpu:     100m
#       Memory:  128Mi
#     Target:
#       Cpu:     250m
#       Memory:  256Mi
#     Upper Bound:
#       Cpu:     500m
#       Memory:  512Mi
```

Les trois modes du VPA sont :

- `Off` : recommandations uniquement, pas de modification
- `Initial` : applique les valeurs uniquement aux nouveaux pods
- `Auto` : redémarre les pods existants pour appliquer les
  nouvelles valeurs

<warning>
Le HPA et le VPA ne doivent pas être utilisés simultanément sur
la même métrique (par exemple, les deux sur CPU). Cela crée un
conflit : le HPA ajoute des pods tandis que le VPA modifie les
requests, ce qui fausse les calculs du HPA. Si vous utilisez les
deux, configurez le HPA sur CPU et le VPA uniquement sur la
mémoire, ou inversement.
</warning>

#### Exercice 2

Votre équipe hésite entre le HPA et le VPA pour une application
de traitement de fichiers qui reçoit un volume variable de
requêtes. Chaque requête est gourmande en mémoire (traitement
d'images). Quelle stratégie d'autoscaling recommanderiez-vous ?
Justifiez votre choix.

##### Correction exercice 2 {collapsible="true"}

**Recommandation : combiner HPA et VPA avec une répartition des
métriques.**

Pour une application de traitement d'images à volume variable :

- **HPA sur CPU** : le nombre de requêtes varie, donc le nombre
  de pods doit s'adapter. Le HPA ajuste le nombre de réplicas
  en fonction de la charge CPU (indicateur du nombre de
  traitements en cours).

- **VPA sur mémoire (mode Off ou Initial)** : chaque image
  consomme une quantité de mémoire variable selon sa taille. Le
  VPA analyse la consommation réelle et recommande des requests
  mémoire adaptées. En mode `Off`, l'équipe applique manuellement
  les recommandations après analyse ; en mode `Initial`, les
  nouvelles pods utilisent les valeurs optimisées.

Cette combinaison évite le conflit HPA/VPA (métriques différentes)
tout en adaptant à la fois le nombre de pods (volume de requêtes)
et les ressources par pod (taille des images traitées).

**Alternative plus simple** : si l'équipe débute avec le scaling,
un HPA sur CPU avec des requests mémoire généreuses (basées sur
les observations de `kubectl top`) est un bon compromis entre
simplicité et efficacité.

## Exercice final

Vous êtes responsable du déploiement de l'API fil rouge sur le
cluster Kubernetes. L'application connaît des pics de trafic
quotidiens entre 12 h et 14 h (pause déjeuner) et entre 18 h et
20 h (sortie du travail). En dehors de ces créneaux, le trafic est
faible. Actuellement, 3 réplicas tournent en permanence.

Rédigez un manifeste complet comprenant :

1. Un Deployment pour l'API avec des requests et limits de
   ressources appropriées
2. Un HPA qui scale entre 2 et 8 réplicas avec une cible CPU
   de 50 %, et qui inclut des politiques de scaling prudentes
   (scale down lent, scale up rapide)

Expliquez vos choix de configuration et comment tester le bon
fonctionnement de l'autoscaling.

### Correction exercice final {collapsible="true"}

**Deployment avec requests et limits** :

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
            - containerPort: 8080
          resources:
            requests:
              cpu: "200m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 10
            failureThreshold: 3
```

**HPA avec politiques de scaling** :

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-filrouge-hpa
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
          value: 4
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Pods
          value: 1
          periodSeconds: 120
```

**Explications des choix** :

- **Requests CPU à 200m** : basé sur une observation typique de
  consommation au repos. La cible HPA de 50 % signifie que le
  scaling se déclenche quand l'utilisation dépasse 100m par pod.
- **minReplicas: 2** : garantit la haute disponibilité même en
  période creuse. Si un pod tombe, l'autre continue de servir.
- **maxReplicas: 8** : limite raisonnable pour éviter de saturer
  le cluster. 8 pods à 200m de requests = 1600m de CPU demandé
  au maximum.
- **Scale up rapide** : stabilisation de 30 secondes et jusqu'à
  4 pods ajoutés par minute. Les pics de 12 h et 18 h arrivent
  progressivement mais nécessitent une réaction rapide.
- **Scale down lent** : stabilisation de 5 minutes et maximum 1
  pod retiré toutes les 2 minutes. Cela évite de réduire trop
  vite et de devoir re-scaler immédiatement si le trafic
  remonte.

**Procédure de test** :

```bash
# 1. Déployer
kubectl apply -f api-deployment.yaml
kubectl apply -f api-hpa.yaml

# 2. Vérifier l'état initial
kubectl get hpa api-filrouge-hpa

# 3. Générer un pic de charge
kubectl run load-test --rm -it \
  --image=busybox:1.36 -- sh -c '
  while true; do
    for i in $(seq 1 10); do
      wget -q -O- \
        http://api-service:8080/ &
    done
    sleep 0.5
  done'

# 4. Observer le scaling
kubectl get hpa api-filrouge-hpa -w
kubectl get pods -l app=api-filrouge -w

# 5. Arrêter la charge (Ctrl+C)
# et observer le scale down progressif
```

Les probes de readiness sur le Deployment sont essentielles
pour l'autoscaling : elles garantissent que les nouveaux pods ne
reçoivent du trafic qu'une fois réellement prêts, évitant ainsi
des erreurs pendant le scale up.

## Conclusion de la partie

L'autoscaling est la pièce finale du puzzle pour des déploiements
Kubernetes prêts pour la production. Le metrics-server fournit
les données, le HPA ajuste le nombre de pods en fonction de la
charge, et le VPA optimise les ressources allouées à chaque pod.
En combinant l'autoscaling avec des probes bien configurées et une
stratégie de déploiement adaptée, vous disposez d'une application
capable de s'adapter automatiquement aux variations de trafic tout
en maintenant une qualité de service constante.
