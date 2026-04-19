# Haute disponibilité et tolérance aux pannes

## Introduction

Votre cluster Swarm est déployé, monitoré, et tout fonctionne.
Mais que se passe-t-il quand un serveur tombe en panne ? Quand
un câble réseau est débranché ? Quand une mise à jour système
redémarre une machine au mauvais moment ?

Imaginez un orchestre symphonique en plein concert. Si un
violoniste s'arrête soudainement de jouer, les autres musiciens
continuent et le public remarque à peine la différence. Mais si
le chef d'orchestre s'effondre, c'est une tout autre affaire :
il faut immédiatement qu'un assistant prenne la relève pour que
le concert continue. Docker Swarm fonctionne exactement selon
ce principe : la perte d'un worker est gérée automatiquement,
mais la perte du manager leader nécessite un processus
d'élection pour désigner un nouveau chef.

Dans cette partie, vous allez simuler des pannes réelles sur
votre cluster et observer les mécanismes de résilience de Swarm
en action. Vous comprendrez comment Swarm redistribue les tâches,
élit un nouveau leader, et gère les situations critiques comme
la perte de quorum.

### Perte d'un worker : le re-scheduling automatique

Que se passe-t-il lorsqu'un noeud worker devient indisponible ?
Docker Swarm applique un principe simple : l'état désiré doit
être maintenu. Si vous avez demandé 3 réplicas d'un service et
qu'un worker tombe, Swarm détecte que l'une des tâches n'est
plus en cours d'exécution et en planifie une nouvelle sur un
noeud disponible.

Ce mécanisme s'appelle le **self-healing** (auto-réparation).
Le scheduler de Swarm compare en permanence l'état désiré (ce
que vous avez déclaré) avec l'état courant (ce qui tourne
réellement). Dès qu'un écart est détecté, il agit pour
rétablir la situation.

La détection de la panne ne se fait pas instantanément. Swarm
utilise un mécanisme de heartbeat : chaque worker envoie
régulièrement un signal au manager pour indiquer qu'il est
actif. Si le manager ne reçoit plus de heartbeat pendant un
certain temps (environ 5 secondes par défaut), il marque le
noeud comme `Down` et lance le re-scheduling des tâches.

```plantuml
@startuml
!theme plain
skinparam backgroundColor transparent

title Scénario : perte d'un worker

state "État initial" as S1 {
  state "Manager" as M1
  state "Worker 1\n[api-1, front-1]" as W1
  state "Worker 2\n[api-2, front-2]" as W2
}

state "Worker 1 tombe" as S2 {
  state "Manager" as M2
  state "Worker 1\n[DOWN]" as W1D
  state "Worker 2\n[api-2, front-2]" as W2B
}

state "Self-healing" as S3 {
  state "Manager" as M3
  state "Worker 1\n[DOWN]" as W1E
  state "Worker 2\n[api-2, front-2\napi-1, front-1]" as W2C
}

S1 -down-> S2 : panne worker 1
S2 -down-> S3 : re-scheduling\n(quelques secondes)

note right of S3
  Swarm recrée les tâches
  perdues sur les noeuds
  disponibles
end note
@enduml
```

#### Exemple pratique {id="exemple-pratique-perte-worker"}

Simulons la perte d'un worker et observons la réaction de Swarm.
Assurez-vous d'avoir un service avec plusieurs réplicas déployé
sur le cluster :

```bash
# Vérifier les services et leur répartition
docker service ls
docker service ps web-test

# Noter sur quel noeud tournent les tâches
# Depuis la machine hôte, arrêter un worker
multipass stop worker1

# Attendre 10-15 secondes, puis vérifier
docker node ls
# worker1 apparaît comme "Down"

docker service ps web-test
# Les tâches de worker1 sont marquées "Shutdown"
# De nouvelles tâches sont créées sur worker2
# ou sur le manager

# Redémarrer le worker
multipass start worker1
# Après quelques secondes :
docker node ls
# worker1 repasse en "Ready"
```

Un point important : quand le worker revient en ligne, les
tâches ne sont pas automatiquement redistribuées dessus. Elles
restent sur les noeuds où elles ont été re-schedulées. Pour
rééquilibrer, vous pouvez forcer une mise à jour du service :

```bash
docker service update --force web-test
```

#### Exercice 1

Déployez un service `nginx:alpine` nommé `ha-test` avec 6
réplicas. Vérifiez que les réplicas sont répartis sur les 3
noeuds. Arrêtez un worker avec `multipass stop`, observez le
re-scheduling, puis redémarrez le worker et forcez un
rééquilibrage.

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Créer le service
docker service create \
  --name ha-test \
  --replicas 6 \
  --publish 8082:80 \
  nginx:alpine

# 2. Vérifier la répartition initiale
docker service ps ha-test
# Environ 2 réplicas par noeud

# 3. Arrêter worker2
multipass stop worker2

# 4. Attendre 10-15 secondes
sleep 15

# 5. Vérifier l'état des noeuds
docker node ls
# worker2 : Status = Down

# 6. Vérifier le re-scheduling
docker service ps ha-test
# Les tâches de worker2 sont "Shutdown"
# Nouvelles tâches créées sur manager et worker1

# 7. Redémarrer worker2
multipass start worker2

# 8. Vérifier le retour
docker node ls
# worker2 : Status = Ready

# 9. Les tâches ne reviennent pas
#    automatiquement sur worker2
docker service ps ha-test --filter desired-state=running
# Toutes les tâches sont sur manager et worker1

# 10. Forcer le rééquilibrage
docker service update --force ha-test

# 11. Vérifier la nouvelle répartition
docker service ps ha-test --filter desired-state=running
# Les réplicas sont redistribués sur les 3 noeuds
```

Le délai entre l'arrêt du worker et le re-scheduling dépend
du timeout de heartbeat. En environnement de test, cela prend
généralement entre 5 et 15 secondes. En production, ce délai
est configurable selon vos besoins de réactivité.

### Perte du manager leader : l'élection Raft

La perte d'un worker est relativement simple à gérer : Swarm
redistribue les tâches et la vie continue. Mais que se passe-t-il
quand c'est le manager leader qui tombe ?

Pour comprendre, il faut revenir sur le fonctionnement interne
de Swarm. Dans un cluster avec plusieurs managers, l'un d'entre
eux est élu "leader". C'est lui qui prend les décisions
d'ordonnancement et qui écrit les modifications dans la base de
données interne du cluster (le Raft log). Les autres managers
sont des "followers" : ils répliquent les données du leader et
sont prêts à prendre le relais.

Le protocole **Raft** est un algorithme de consensus distribué
qui garantit que tous les managers s'accordent sur l'état du
cluster. Quand le leader devient indisponible, les followers
détectent l'absence de heartbeat et déclenchent une élection.
Chaque follower peut se porter candidat, et le premier à
obtenir la majorité des votes devient le nouveau leader.

Pour que cette élection fonctionne, il faut un **quorum**, c'est-
à-dire une majorité de managers disponibles. Dans un cluster à
3 managers, le quorum est de 2. Dans un cluster à 5 managers,
le quorum est de 3.

| Nombre de managers | Quorum (majorité) | Pannes tolérées |
|--------------------|-------------------|-----------------|
| 1                  | 1                 | 0               |
| 2                  | 2                 | 0               |
| 3                  | 2                 | 1               |
| 5                  | 3                 | 2               |
| 7                  | 4                 | 3               |

Remarquez qu'un cluster à 2 managers ne tolère aucune panne
(le quorum est de 2, donc les deux doivent être disponibles).
C'est pourquoi on recommande toujours un **nombre impair** de
managers : 1 pour le développement, 3 pour la production
standard, 5 pour la haute disponibilité critique.

```plantuml
@startuml
!theme plain
skinparam backgroundColor transparent

title Élection Raft après perte du leader

participant "Manager 1\n(Leader)" as M1
participant "Manager 2\n(Follower)" as M2
participant "Manager 3\n(Follower)" as M3

M1 -> M2 : heartbeat
M1 -> M3 : heartbeat

note over M1 : PANNE

M2 -> M2 : timeout heartbeat\ndétecté
M3 -> M3 : timeout heartbeat\ndétecté

M2 -> M3 : vote request\n(candidature)
M3 -> M2 : vote accordé

note over M2 : Élu nouveau leader\n(2/3 = quorum atteint)

M2 -> M3 : heartbeat (nouveau leader)
@enduml
```

#### Exemple pratique {id="exemple-pratique-election"}

Pour observer une élection Raft, nous devons d'abord avoir
plusieurs managers. Promouvons un worker en manager, puis
simulons la perte du leader :

```bash
# Promouvoir worker1 en manager
docker node promote worker1

# Vérifier les rôles
docker node ls
# manager1 : Leader
# worker1  : Reachable (manager follower)
# worker2  : worker

# Identifier le leader actuel
docker node ls --format \
  "{{.Hostname}} {{.ManagerStatus}}"
# manager1 Leader
# worker1  Reachable

# Simuler la perte du leader
multipass stop manager1

# Attendre 15-20 secondes pour l'élection

# Se connecter à worker1 (devenu manager)
multipass shell worker1

# Vérifier le nouveau leader
docker node ls
# manager1 : Down / Unreachable
# worker1  : Leader (élu)
# worker2  : worker actif

# Les services continuent de tourner
docker service ls
```

Redémarrez ensuite le manager initial :

```bash
# Depuis la machine hôte
multipass start manager1

# Depuis worker1 (le nouveau leader)
docker node ls
# manager1 revient en "Reachable" (follower)
# worker1 reste le Leader
```

Le manager initial ne reprend pas automatiquement le rôle de
leader quand il revient. Il redevient follower. L'élection
n'est déclenchée que quand le leader est indisponible.

#### Exercice 2

Configurez votre cluster avec 2 managers et 1 worker (promouvez
`worker1` en manager si ce n'est pas déjà fait). Identifiez le
leader actuel, puis arrêtez-le avec `multipass stop`.
Connectez-vous au manager restant et vérifiez qu'une élection
a eu lieu. Listez les services pour confirmer que le cluster
est toujours opérationnel. Redémarrez le manager arrêté et
vérifiez son statut.

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Promouvoir worker1 si nécessaire
docker node promote worker1

# 2. Identifier le leader
docker node ls --format \
  "{{.Hostname}} {{.ManagerStatus}}"

# 3. Supposons que manager1 est le leader
multipass stop manager1

# 4. Attendre l'élection (15-20 secondes)
sleep 20

# 5. Se connecter au manager restant
multipass shell worker1

# 6. Vérifier l'élection
docker node ls
# worker1 devrait être marqué "Leader"
# manager1 marqué "Down" ou "Unreachable"

# 7. Vérifier que les services tournent
docker service ls

# 8. Redémarrer le manager arrêté
# (depuis un autre terminal sur la machine hôte)
multipass start manager1

# 9. Vérifier le retour
docker node ls
# manager1 revient en "Reachable" (follower)
```

L'élection prend généralement entre 5 et 20 secondes. Pendant
ce bref intervalle, les opérations de gestion du cluster
(création de services, scaling) ne sont pas disponibles, mais
les conteneurs déjà en cours d'exécution continuent de
fonctionner normalement. C'est une distinction importante :
le plan de données (les conteneurs) est séparé du plan de
contrôle (les managers).

### Perte de quorum et récupération

La perte d'un manager est gérable tant que le quorum est
maintenu. Mais que se passe-t-il quand vous perdez la majorité
de vos managers ? C'est le scénario le plus critique : la perte
de quorum.

Avez-vous déjà assisté à une réunion de copropriété ? Si moins
de la moitié des copropriétaires sont présents, le vote ne peut
pas avoir lieu : aucune décision ne peut être prise. Le quorum
dans Swarm fonctionne de la même manière : sans majorité de
managers, le cluster ne peut plus prendre de décisions de
gestion.

Quand le quorum est perdu, les conteneurs existants continuent
de tourner (le plan de données n'est pas affecté), mais aucune
opération de gestion n'est possible : pas de création de
services, pas de scaling, pas de mise à jour. Le cluster est
en mode "lecture seule" pour les opérations de management.

Pour récupérer d'une perte de quorum, Swarm propose la commande
`docker swarm init --force-new-cluster`. Cette commande
réinitialise le cluster à partir du Raft log du noeud courant,
en créant un nouveau cluster à un seul manager. Les services et
leur configuration sont préservés.

```bash
# Sur le manager survivant, forcer la création
# d'un nouveau cluster
docker swarm init --force-new-cluster \
  --advertise-addr <ip-du-manager>

# Vérifier que le cluster est fonctionnel
docker node ls
docker service ls

# Rejoindre les autres noeuds
docker swarm join-token worker
# Utiliser le nouveau token sur les workers
```

Cette procédure est un dernier recours. Elle doit être
documentée dans vos procédures opérationnelles, mais l'objectif
est de ne jamais avoir à l'utiliser grâce à un nombre suffisant
de managers et de bonnes pratiques de maintenance.

#### Exemple pratique {id="exemple-pratique-quorum"}

Simulons une perte de quorum sur un cluster à 3 managers
(manager1, worker1 promu manager, et worker2 promu manager) :

```bash
# Promouvoir tous les noeuds en managers
docker node promote worker1
docker node promote worker2

# Vérifier : 3 managers
docker node ls

# Arrêter 2 managers sur 3
multipass stop worker1
multipass stop worker2

# Depuis manager1 (le seul survivant)
docker node ls
# Erreur : le quorum n'est plus atteint

docker service ls
# Erreur similaire : opérations bloquées

# Les conteneurs sur manager1 tournent encore
docker ps
# Les conteneurs locaux sont toujours actifs

# Récupération forcée
docker swarm init --force-new-cluster \
  --advertise-addr $(hostname -I | awk '{print $1}')

# Le cluster est restauré avec 1 manager
docker node ls
docker service ls
# Les services sont de retour

# Redémarrer et rejoindre les autres noeuds
multipass start worker1
multipass start worker2

# Sur worker1 et worker2 : quitter l'ancien Swarm
docker swarm leave --force

# Récupérer le nouveau token et rejoindre
# (depuis manager1)
docker swarm join-token worker
```

#### Exercice 3

Documentez sous forme d'un tableau les trois scénarios de
panne que nous avons étudiés. Pour chaque scénario, indiquez
l'impact sur le cluster, la réaction automatique de Swarm, et
l'intervention manuelle éventuelle nécessaire. Ensuite, simulez
le scénario de votre choix sur votre cluster et observez le
comportement.

##### Correction exercice 3 {collapsible="true"}

Tableau récapitulatif des scénarios de panne :

| Scénario | Impact conteneurs | Impact gestion | Réaction auto | Intervention |
|----------|-------------------|----------------|---------------|--------------|
| Perte worker | Tâches du worker perdues | Aucun impact | Re-scheduling sur noeuds restants | Rééquilibrage optionnel (`--force`) |
| Perte manager (quorum ok) | Aucun impact | Bref blocage pendant l'élection | Élection Raft d'un nouveau leader | Aucune intervention nécessaire |
| Perte quorum | Conteneurs locaux actifs | Toute gestion bloquée | Aucune réaction automatique | `--force-new-cluster` + rejoin des noeuds |

Pour la simulation, voici le scénario de perte d'un worker
(le plus simple à tester et à rétablir) :

```bash
# Déployer un service de test
docker service create \
  --name panne-test \
  --replicas 4 \
  nginx:alpine

# Vérifier la répartition
docker service ps panne-test

# Arrêter un worker
multipass stop worker2
sleep 15

# Observer le re-scheduling
docker node ls
docker service ps panne-test

# Rétablir
multipass start worker2
docker service update --force panne-test
```

## Exercice final

Vous devez rédiger un **plan de résilience** pour un cluster
Swarm de production composé de 3 managers et 2 workers. Ce plan
doit couvrir les scénarios suivants :

1. Perte d'un seul worker : décrivez les étapes d'observation
   et de rétablissement
2. Perte du manager leader : décrivez ce qui se passe
   automatiquement et les vérifications à effectuer
3. Perte de 2 managers : décrivez la procédure de récupération
   complète

Pour chaque scénario, fournissez les commandes Docker
nécessaires. Ensuite, simulez le scénario 1 sur votre cluster
et fournissez les sorties de `docker node ls` et
`docker service ps` avant et après la panne.

### Correction exercice final {collapsible="true"}

**Plan de résilience - Cluster Swarm 3M/2W**

**Scénario 1 : Perte d'un worker**

```bash
# Détection : le noeud passe en "Down"
docker node ls

# Vérification du re-scheduling
docker service ps <service-name>
# Les tâches sont recréées sur d'autres noeuds

# Après rétablissement du worker
docker node ls
# Le noeud repasse en "Ready"

# Rééquilibrage (optionnel)
docker service update --force <service-name>
```

Impact : aucune interruption de service si suffisamment de
réplicas sur les autres noeuds.

**Scénario 2 : Perte du manager leader**

```bash
# L'élection Raft est automatique
# Attendre 5-20 secondes

# Se connecter à un autre manager
docker node ls
# Un nouveau leader est élu

# Vérification des services
docker service ls
docker service ps <service-name>

# Quand le manager revient
# Il redevient follower automatiquement
docker node ls
```

Impact : bref blocage des opérations de gestion (5-20 secondes).
Les conteneurs continuent de tourner.

**Scénario 3 : Perte de 2 managers (perte de quorum)**

```bash
# Sur le manager survivant
docker swarm init --force-new-cluster \
  --advertise-addr <ip-manager-survivant>

# Vérifier la restauration
docker node ls
docker service ls

# Les workers redémarrent et doivent rejoindre
docker swarm join-token worker
# Sur chaque worker :
docker swarm leave --force
docker swarm join --token <nouveau-token> \
  <ip-manager>:2377

# Les managers redémarrés doivent aussi rejoindre
docker swarm join-token manager
# Sur chaque manager récupéré :
docker swarm leave --force
docker swarm join --token <nouveau-token-manager> \
  <ip-manager>:2377
```

Impact : les conteneurs locaux au manager survivant continuent
de tourner. Les conteneurs sur les noeuds perdus sont arrêtés.
Après récupération, les services sont redéployés.

**Simulation du scénario 1 :**

```bash
# Avant la panne
docker node ls
# ID   HOSTNAME   STATUS  AVAILABILITY  MANAGER STATUS
# ...  manager1   Ready   Active        Leader
# ...  manager2   Ready   Active        Reachable
# ...  manager3   Ready   Active        Reachable
# ...  worker1    Ready   Active
# ...  worker2    Ready   Active

docker service create --name resilience-test \
  --replicas 4 nginx:alpine

docker service ps resilience-test
# Répartition sur workers et managers

# Panne de worker1
multipass stop worker1
sleep 15

# Après la panne
docker node ls
# ...  worker1    Down    Active

docker service ps resilience-test
# Tâches de worker1 : Shutdown
# Nouvelles tâches : Running sur autres noeuds
```

## Conclusion de la partie

Dans cette partie, vous avez exploré les mécanismes de résilience
de Docker Swarm à travers trois scénarios de panne progressivement
critiques. La perte d'un worker est gérée automatiquement par le
self-healing : Swarm redistribue les tâches en quelques secondes.
La perte du manager leader déclenche une élection Raft transparente,
avec un bref blocage du plan de contrôle. Enfin, la perte de quorum
est le scénario le plus grave, nécessitant une intervention manuelle
avec `--force-new-cluster`.

La leçon essentielle est que la haute disponibilité se prépare en
amont : nombre impair de managers, réplicas suffisants pour chaque
service, procédures documentées, et tests réguliers de résilience.
Un cluster que vous n'avez jamais testé en conditions de panne est
un cluster dont vous ne connaissez pas le comportement réel.
