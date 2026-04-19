# Scaling et mise à jour des services

## Introduction

Imaginez que vous gérez une boulangerie. En semaine, deux boulangers suffisent. Mais le samedi matin, la file d'attente déborde et vous devez appeler du renfort. Et quand vous décidez de changer la recette du pain de campagne, vous ne fermez pas la boutique : vous passez progressivement à la nouvelle recette, fournée après fournée, pour que les clients soient toujours servis.

Le scaling et les mises à jour dans Docker Swarm fonctionnent exactement selon ce principe. Vous pouvez ajuster le nombre de réplicas à la volée pour absorber la charge, et déployer de nouvelles versions de vos applications progressivement, sans aucune interruption de service. Ce sont deux compétences essentielles pour tout déploiement professionnel.

### Scaling manuel des services

Avez-vous déjà regardé un concert en plein air où les organisateurs ajoutent des buvettes au fur et à mesure que la foule grossit ? Ils ne ferment pas l'événement pour installer de nouveaux stands : ils les ajoutent à chaud. C'est exactement ce que permet le scaling dans Docker Swarm.

Le scaling consiste à modifier le nombre de réplicas d'un service en cours d'exécution. Swarm se charge de créer les nouveaux conteneurs (scale up) ou de supprimer les conteneurs excédentaires (scale down), en répartissant au mieux les tâches sur les nœuds disponibles.

La commande est d'une simplicité remarquable :

```bash
# Passer de 3 à 5 réplicas
docker service scale web=5

# Vérifier le scaling
docker service ls
docker service ps web
```

Vous pouvez même scaler plusieurs services simultanément :

```bash
# Scaler plusieurs services en une commande
docker service scale web=5 api=8 cache=3
```

Quand vous augmentez le nombre de réplicas, Swarm planifie les nouvelles tâches sur les nœuds ayant le plus de ressources disponibles. Quand vous le réduisez, Swarm arrête proprement les conteneurs excédentaires en respectant le délai d'arrêt gracieux (`stop-grace-period`).

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant M as Manager Swarm
    participant W1 as Worker 1
    participant W2 as Worker 2

    U->>M: docker service scale web=5
    M->>M: Calcul : 3 existants, 2 à créer
    M->>W1: Planifier tâche web.4
    M->>W2: Planifier tâche web.5
    W1->>W1: Pull image + démarrage
    W2->>W2: Pull image + démarrage
    W1-->>M: Tâche web.4 Running
    W2-->>M: Tâche web.5 Running
    M-->>U: Service web scaled to 5
```

#### Exemple pratique {id="exemple-pratique-scaling"}

Partons d'un service avec 2 réplicas et observons le scaling en direct :

```bash
# Création initiale
docker service create \
  --name demo-scale \
  --replicas 2 \
  --publish 9090:80 \
  nginx:alpine

# Vérification de l'état initial
docker service ps demo-scale

# Scale up : passage à 5 réplicas
docker service scale demo-scale=5

# Observer la création progressive
docker service ps demo-scale

# Scale down : retour à 2 réplicas
docker service scale demo-scale=2

# Observer la suppression
docker service ps demo-scale
```

Lors du scale down, vous remarquerez que `docker service ps` affiche les tâches supprimées avec l'état `Shutdown`. Swarm conserve un historique des tâches passées pour faciliter le diagnostic.

#### Exercice 1

Vous avez un service `api` avec 2 réplicas. L'équipe commerciale annonce un pic de trafic prévu pour les prochaines heures. Vous devez :

1. Augmenter le nombre de réplicas à 6
2. Vérifier que les 6 réplicas sont bien distribués sur les nœuds du cluster
3. Une fois le pic passé, réduire à 3 réplicas

Documentez chaque commande utilisée et la sortie observée.

##### Correction exercice 1 {collapsible="true"}

Voici la procédure complète :

```bash
# Situation initiale : 2 réplicas
docker service ls
# api  replicated  2/2

# Étape 1 : Scale up pour le pic de trafic
docker service scale api=6

# Étape 2 : Vérification de la distribution
docker service ps api
# Vous devriez voir 6 tâches réparties
# sur les nœuds disponibles :
# api.1  worker-1   Running
# api.2  worker-2   Running
# api.3  manager1   Running
# api.4  worker-1   Running
# api.5  worker-2   Running
# api.6  manager1   Running

# Étape 3 : Scale down après le pic
docker service scale api=3

# Vérification
docker service ps api
# 3 tâches Running, les autres en Shutdown
```

**Point d'attention** : lors du scale down, Swarm choisit quels réplicas arrêter. Il ne supprime pas nécessairement les derniers créés. L'algorithme privilégie une répartition équilibrée sur les nœuds.

### Rolling updates : mises à jour sans interruption

Comment une compagnie aérienne remplace-t-elle sa flotte d'avions ? Elle ne cloue pas tous ses appareils au sol un matin pour les remplacer d'un coup. Elle retire un ou deux avions à la fois, les remplace par les nouveaux modèles, vérifie que tout fonctionne, puis continue avec les suivants. Si un nouveau modèle présente un défaut, elle peut stopper le remplacement immédiatement.

Les rolling updates de Docker Swarm suivent exactement cette logique. Au lieu de remplacer tous les conteneurs simultanément (ce qui causerait une interruption de service), Swarm remplace les réplicas par lots, en s'assurant que chaque nouveau réplica est opérationnel avant de passer au suivant.

Trois paramètres contrôlent le comportement d'un rolling update :

| Paramètre | Description | Défaut |
|-----------|-------------|--------|
| `--update-parallelism` | Nombre de tâches mises à jour simultanément | 1 |
| `--update-delay` | Délai entre chaque lot | 0s |
| `--update-failure-action` | Action en cas d'échec : `pause`, `continue`, `rollback` | pause |

```bash
# Mise à jour de l'image d'un service
docker service update \
  --image nginx:1.25 \
  --update-parallelism 2 \
  --update-delay 10s \
  --update-failure-action rollback \
  web
```

Le processus se déroule ainsi :

```mermaid
sequenceDiagram
    participant M as Manager
    participant T1 as Tâche 1
    participant T2 as Tâche 2
    participant T3 as Tâche 3

    Note over M: Début du rolling update
    M->>T1: Arrêt tâche (ancienne image)
    M->>T1: Création tâche (nouvelle image)
    T1-->>M: Running ✓
    Note over M: Attente update-delay (10s)
    M->>T2: Arrêt tâche (ancienne image)
    M->>T2: Création tâche (nouvelle image)
    T2-->>M: Running ✓
    Note over M: Attente update-delay (10s)
    M->>T3: Arrêt tâche (ancienne image)
    M->>T3: Création tâche (nouvelle image)
    T3-->>M: Running ✓
    Note over M: Rolling update terminé
```

Pendant toute la durée de la mise à jour, le service reste disponible. Les réplicas non encore mis à jour continuent de servir le trafic, et les nouveaux réplicas prennent le relais au fur et à mesure.

#### Exemple pratique {id="exemple-pratique-rolling-update"}

Simulons une mise à jour progressive de Nginx version 1.24 vers 1.25 :

```bash
# Création du service en version 1.24
docker service create \
  --name web-update \
  --replicas 4 \
  --publish 8888:80 \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  nginx:1.24-alpine

# Vérification
docker service ps web-update

# Lancement du rolling update vers 1.25
docker service update \
  --image nginx:1.25-alpine \
  web-update

# Observer le rolling update en temps réel
watch docker service ps web-update
```

La commande `watch` vous permet de voir les tâches être remplacées une par une, avec le délai de 10 secondes entre chaque remplacement. Les anciennes tâches passent en état `Shutdown` tandis que les nouvelles apparaissent en `Running`.

### Rollback : revenir en arrière

Que faire si la nouvelle version de votre application contient un bug ? Docker Swarm conserve la configuration précédente du service et vous permet de revenir en arrière instantanément avec la commande `rollback` :

```bash
# Rollback vers la version précédente
docker service rollback web-update

# Vérification
docker service ps web-update
```

Le rollback utilise les mêmes mécanismes que le rolling update : les réplicas sont remplacés progressivement. Vous pouvez aussi configurer le comportement du rollback :

```bash
docker service update \
  --rollback-parallelism 2 \
  --rollback-delay 5s \
  --rollback-failure-action pause \
  web-update
```

<tip>
En production, configurez toujours `--update-failure-action rollback` pour que Swarm revienne automatiquement à la version précédente si la mise à jour échoue. C'est un filet de sécurité indispensable.
</tip>

#### Exercice 2

Vous avez un service `api-prod` en version 1.0 avec 4 réplicas. Effectuez les opérations suivantes :

1. Créez le service avec l'image `hashicorp/http-echo` et le texte "API v1.0"
2. Mettez à jour le service pour afficher "API v2.0" (nouvelle image avec argument différent)
3. Configurez la mise à jour pour procéder 2 réplicas à la fois avec 15 secondes de délai
4. Vérifiez que la mise à jour s'est bien déroulée
5. Effectuez un rollback et vérifiez le retour à la v1.0

##### Correction exercice 2 {collapsible="true"}

La mise à jour d'un argument de commande se fait via `docker service update` avec l'option `--args` :

```bash
# Étape 1 : Création du service v1.0
docker service create \
  --name api-prod \
  --replicas 4 \
  --publish 9000:5678 \
  hashicorp/http-echo \
  -text="API v1.0"

# Vérification
curl http://localhost:9000
# Résultat : API v1.0

# Étapes 2 et 3 : Mise à jour vers v2.0
docker service update \
  --args '-text=API v2.0' \
  --update-parallelism 2 \
  --update-delay 15s \
  --update-failure-action rollback \
  api-prod

# Étape 4 : Vérification
docker service ps api-prod
curl http://localhost:9000
# Résultat : API v2.0

# Étape 5 : Rollback
docker service rollback api-prod

# Vérification
curl http://localhost:9000
# Résultat : API v1.0
```

**Point important** : l'option `--args` remplace l'intégralité des arguments de la commande du conteneur. Si votre service avait plusieurs arguments, vous devez tous les respécifier.

### Suivi d'un rolling update

Pour suivre l'état d'une mise à jour en cours, utilisez :

```bash
# État de la dernière opération de rollout
docker service inspect --pretty api-prod
```

Dans la section `UpdateStatus`, vous verrez :

- `State: updating` — mise à jour en cours
- `State: completed` — mise à jour terminée
- `State: paused` — mise à jour en pause (échec détecté)
- `State: rollback_completed` — rollback terminé

Vous pouvez aussi observer les tâches pour voir l'historique complet des remplacements :

```bash
docker service ps --no-trunc api-prod
```

## Exercice final

Vous êtes responsable du déploiement d'une API de notifications. Voici le scénario complet à réaliser :

1. Déployez un service `notifications` avec 3 réplicas basé sur `nginx:1.24-alpine`, publié sur le port 7070, avec une politique de mise à jour configurée dès la création (parallélisme de 1, délai de 10s, rollback automatique en cas d'échec)

2. L'équipe produit demande de passer à 6 réplicas pour supporter un événement marketing. Effectuez le scaling.

3. L'équipe développement livre la version 1.25. Effectuez le rolling update vers `nginx:1.25-alpine`.

4. Un bug est détecté en production. Effectuez un rollback immédiat.

5. Le bug est corrigé et une version 1.25.1 est disponible. Relancez la mise à jour vers `nginx:1.25-alpine` (on simule la version corrigée).

6. L'événement marketing est terminé. Réduisez à 3 réplicas.

Documentez chaque étape avec les commandes utilisées et les vérifications effectuées.

### Correction exercice final {collapsible="true"}

Voici le déroulement complet :

```bash
# Étape 1 : Déploiement initial
docker service create \
  --name notifications \
  --replicas 3 \
  --publish 7070:80 \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  nginx:1.24-alpine

docker service ls
# notifications  replicated  3/3  nginx:1.24-alpine

# Étape 2 : Scale up pour l'événement
docker service scale notifications=6
docker service ps notifications
# 6 tâches Running sur les nœuds

# Étape 3 : Rolling update vers 1.25
docker service update \
  --image nginx:1.25-alpine \
  notifications

# Suivi en temps réel
watch docker service ps notifications
# Les tâches sont remplacées une par une

# Étape 4 : Rollback
docker service rollback notifications

# Vérification : retour à 1.24
docker service inspect --pretty notifications
# Image affichée : nginx:1.24-alpine

# Étape 5 : Nouvelle tentative de mise à jour
docker service update \
  --image nginx:1.25-alpine \
  notifications

docker service ps notifications
# Toutes les tâches sur nginx:1.25-alpine

# Étape 6 : Scale down
docker service scale notifications=3
docker service ps notifications
# 3 tâches Running, les autres Shutdown

# Nettoyage
docker service rm notifications
```

**Points clés à retenir** :

- La politique de mise à jour configurée à la création persiste pour toutes les mises à jour futures du service
- Le rollback revient à la configuration précédente, pas à la configuration initiale (il ne conserve qu'un seul niveau d'historique)
- Le scaling et les mises à jour sont des opérations indépendantes : scaler ne change pas l'image, mettre à jour ne change pas le nombre de réplicas

## Conclusion de la partie

Vous maîtrisez désormais les deux opérations les plus courantes en production : le scaling pour adapter la capacité de vos services à la demande, et les rolling updates pour déployer de nouvelles versions sans interruption. Le rollback vous offre un filet de sécurité essentiel en cas de problème. Ces mécanismes, combinés au modèle déclaratif de Swarm, vous permettent de gérer des déploiements avec une confiance accrue. La prochaine partie approfondira les modes de déploiement et les contraintes de placement pour un contrôle encore plus fin de la distribution de vos services.
