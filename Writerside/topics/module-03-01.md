# Architecture Swarm en détail

## Introduction

Avant de lancer la moindre commande, il est essentiel de comprendre
comment Docker Swarm organise les machines qui composent votre
cluster. Pensez à une entreprise : il y a des responsables qui
prennent les décisions stratégiques et des collaborateurs qui
exécutent le travail opérationnel. Chacun a un rôle précis, et la
communication entre eux suit des règles bien définies. C'est
exactement ce modèle que Swarm reproduit avec ses **managers** et
ses **workers**.

Comprendre cette architecture vous permettra de dimensionner
correctement vos clusters, de prévoir les scénarios de panne et de
prendre les bonnes décisions lorsque vous concevrez vos déploiements.

### Les deux rôles : manager et worker

Avez-vous déjà travaillé sur un projet en équipe où personne ne
coordonnait le travail ? Chacun faisait ce qu'il voulait, des tâches
étaient dupliquées, d'autres oubliées. C'est exactement ce qui se
passerait si on connectait des machines Docker sans aucune hiérarchie.
Docker Swarm résout ce problème en attribuant deux rôles distincts
aux nœuds du cluster.

#### Le nœud manager

Le manager est le cerveau du cluster. Il a plusieurs responsabilités
critiques.

L'**ordonnancement** (scheduling) consiste à décider sur quel nœud
chaque conteneur doit tourner. Le manager prend en compte les
ressources disponibles, les contraintes de placement et les
préférences définies par l'administrateur.

La **gestion de l'état du cluster** signifie que le manager maintient
en permanence une base de données interne qui décrit l'état désiré
de tous les services. Cette base repose sur le protocole **Raft**,
un algorithme de consensus distribué.

L'**exposition de l'API** permet aux administrateurs d'interagir
avec le cluster via les commandes `docker`. Toutes les commandes de
gestion passent par le manager.

Enfin, le manager est aussi un worker par défaut : il peut exécuter
des conteneurs, sauf si on le configure autrement.

```bash
# Vérifier le rôle d'un nœud
docker node ls
```

La sortie affiche chaque nœud avec sa colonne `MANAGER STATUS`. Le
leader est marqué `Leader`, les autres managers `Reachable`.

#### Le nœud worker

Le worker est le bras du cluster. Son rôle est simple mais essentiel :
il exécute les conteneurs (appelés **tâches** dans le vocabulaire
Swarm) que le manager lui assigne. Le worker ne prend aucune décision
d'ordonnancement. Il reçoit ses instructions du manager, lance les
conteneurs demandés et rapporte leur état.

Un worker ne peut pas gérer le cluster. Il ne peut ni créer de
services, ni consulter l'état global. Pour administrer le cluster,
il faut impérativement se connecter à un manager.

```mermaid
graph TB
    subgraph Cluster Swarm
        M1[Manager - Leader]
        M2[Manager - Reachable]
        M3[Manager - Reachable]
        W1[Worker 1]
        W2[Worker 2]
        W3[Worker 3]

        M1 <-->|Raft consensus| M2
        M1 <-->|Raft consensus| M3
        M2 <-->|Raft consensus| M3

        M1 -->|Assigne des tâches| W1
        M1 -->|Assigne des tâches| W2
        M1 -->|Assigne des tâches| W3
    end

    Admin[Administrateur] -->|Commandes Docker| M1
```

#### Exemple pratique : identifier les rôles {id="exemple-pratique-roles"}

Lorsque vous exécutez `docker node ls` sur un manager, vous obtenez
un tableau semblable à celui-ci :

```bash
docker node ls
```

```
ID              HOSTNAME   STATUS   AVAILABILITY   MANAGER STATUS
abc123 *        manager1   Ready    Active         Leader
def456          worker1    Ready    Active
ghi789          worker2    Ready    Active
```

La colonne `MANAGER STATUS` est vide pour les workers. L'astérisque
(`*`) indique le nœud sur lequel vous êtes connecté. La colonne
`AVAILABILITY` peut valoir `Active`, `Pause` ou `Drain`.

#### Exercice 1

Vous disposez d'un cluster Swarm de 5 nœuds. Parmi eux, 3 sont des
managers et 2 sont des workers. Le leader du cluster est `manager1`.
Dessinez un schéma (sur papier ou en Mermaid) représentant
l'architecture du cluster. Indiquez les liens de consensus Raft
entre managers et les liens d'assignation de tâches vers les workers.

##### Correction exercice 1 {collapsible="true"}

Voici le diagramme attendu :

```mermaid
graph TB
    subgraph Cluster Swarm
        M1[manager1 - Leader]
        M2[manager2 - Reachable]
        M3[manager3 - Reachable]
        W1[worker1]
        W2[worker2]

        M1 <-->|Raft| M2
        M1 <-->|Raft| M3
        M2 <-->|Raft| M3

        M1 -->|Tâches| W1
        M1 -->|Tâches| W2
        M2 -->|Tâches| W1
        M2 -->|Tâches| W2
    end
```

**Points importants** :

1. Les trois managers forment un groupe de consensus Raft. Chaque
   manager communique avec les deux autres pour maintenir l'état
   cohérent du cluster.
2. Le leader est le manager qui coordonne les écritures. Les autres
   managers sont en standby (`Reachable`) et prêts à prendre le
   relais.
3. Les workers reçoivent leurs tâches des managers mais ne
   participent pas au consensus.

### Le consensus Raft et la tolérance aux pannes

Comment un groupe de managers se met-il d'accord sur l'état du
cluster ? Et surtout, comment le cluster survit-il à la perte d'un
manager ? La réponse tient en un mot : **Raft**.

Raft est un algorithme de consensus distribué. Son principe est
simple : parmi les managers, un **leader** est élu. Toutes les
modifications de l'état du cluster (création de service, scaling,
mise à jour) passent par le leader, qui les réplique vers les autres
managers (appelés **followers**). Une modification n'est confirmée
que lorsqu'une majorité de managers l'a enregistrée.

Cette majorité s'appelle le **quorum**. Le quorum est calculé ainsi :
`(N / 2) + 1`, où N est le nombre total de managers. C'est pourquoi
on utilise toujours un nombre **impair** de managers.

| Managers | Quorum | Pannes tolérées |
|----------|--------|-----------------|
| 1        | 1      | 0               |
| 2        | 2      | 0               |
| 3        | 2      | 1               |
| 5        | 3      | 2               |
| 7        | 4      | 3               |

Remarquez qu'avec 2 managers, le quorum est de 2 : on ne tolère
aucune panne, exactement comme avec 1 seul manager. Avoir 2 managers
est donc **pire** qu'en avoir 1 ou 3, car on ajoute de la complexité
sans gagner en résilience.

```mermaid
sequenceDiagram
    participant Client
    participant Leader
    participant Follower1
    participant Follower2

    Client->>Leader: Créer service web (3 réplicas)
    Leader->>Follower1: Répliquer l'entrée
    Leader->>Follower2: Répliquer l'entrée
    Follower1-->>Leader: Confirmation
    Follower2-->>Leader: Confirmation
    Note over Leader: Quorum atteint (3/3)
    Leader-->>Client: Service créé avec succès
    Leader->>Leader: Ordonnancer les tâches
```

#### Exemple pratique : comprendre le quorum {id="exemple-pratique-quorum"}

Prenons un cluster avec 3 managers. Le quorum est de 2. Scénario :

1. `manager1` (leader) reçoit une demande de scaling.
2. Il propage la modification à `manager2` et `manager3`.
3. `manager2` confirme. Le quorum est atteint (2 confirmations sur
   3). La modification est appliquée.
4. Même si `manager3` ne répond pas (panne réseau), le cluster
   continue de fonctionner.

En revanche, si `manager1` et `manager3` tombent en même temps, il
ne reste que `manager2`. Le quorum (2) n'est plus atteignable. Le
cluster passe en mode **lecture seule** : les services existants
continuent de tourner, mais aucune modification n'est possible.

```bash
# Vérifier la santé du cluster Raft
docker node ls --format \
  "{{.Hostname}} {{.ManagerStatus}}"
```

#### Exercice 2

Votre entreprise héberge une application critique sur un cluster
Swarm. Vous devez garantir que le cluster reste opérationnel même
si 2 managers tombent simultanément. Combien de managers devez-vous
déployer au minimum ? Justifiez votre réponse en calculant le quorum.

##### Correction exercice 2 {collapsible="true"}

Pour tolérer la perte de 2 managers, il faut que le quorum reste
atteint avec les managers restants.

La formule de tolérance aux pannes est :
`pannes tolérées = (N - 1) / 2`

Pour tolérer 2 pannes :
`2 = (N - 1) / 2` → `N - 1 = 4` → `N = 5`

**Il faut 5 managers.** Avec 5 managers, le quorum est de 3. Si 2
tombent, il en reste 3, ce qui satisfait le quorum.

Vérification avec le tableau :

| Managers | Quorum | Restants après 2 pannes | Quorum atteint ? |
|----------|--------|-------------------------|------------------|
| 3        | 2      | 1                       | Non              |
| 5        | 3      | 3                       | Oui              |
| 7        | 4      | 5                       | Oui              |

La réponse minimale est donc **5 managers**.

**Attention** : Docker recommande un maximum de 7 managers. Au-delà,
les performances du consensus Raft se dégradent car chaque écriture
doit être répliquée sur davantage de nœuds.

### Les composants internes d'un nœud manager

Que se passe-t-il à l'intérieur d'un manager quand vous tapez une
commande `docker service create` ? Plusieurs composants interviennent
en chaîne. Comprendre ce mécanisme vous aidera à diagnostiquer les
problèmes lorsque quelque chose ne se passe pas comme prévu.

Le **Dispatcher** reçoit les commandes de l'API Docker et les
traduit en tâches internes. L'**Orchestrateur** compare en permanence
l'état désiré (ce que vous avez demandé) avec l'état réel du cluster.
S'il détecte une différence, il crée ou supprime des tâches pour
atteindre l'état désiré. L'**Allocateur** attribue les ressources
réseau (adresses IP, ports) aux tâches. Le **Scheduler** décide sur
quel nœud chaque tâche doit s'exécuter, en tenant compte des
ressources disponibles et des contraintes de placement.

```mermaid
graph LR
    API[API Docker] --> D[Dispatcher]
    D --> O[Orchestrateur]
    O --> A[Allocateur]
    A --> S[Scheduler]
    S --> W1[Worker 1]
    S --> W2[Worker 2]

    subgraph Store Raft
        ETCD[(État du cluster)]
    end

    O <--> ETCD
```

#### Exemple pratique : le chemin d'une commande {id="exemple-pratique-chemin"}

Voici ce qui se passe quand vous exécutez :

```bash
docker service create --name web \
  --replicas 3 -p 80:80 nginx
```

<procedure>
<step>
L'API Docker reçoit la requête sur le manager leader.
</step>
<step>
Le Dispatcher enregistre le service dans le store Raft.
</step>
<step>
L'Orchestrateur constate que l'état désiré (3 réplicas) diffère de
l'état courant (0 réplica). Il crée 3 tâches.
</step>
<step>
L'Allocateur attribue une adresse IP virtuelle au service et des IP
à chaque tâche.
</step>
<step>
Le Scheduler examine les ressources de chaque nœud et assigne
chaque tâche à un nœud.
</step>
<step>
Les workers reçoivent les tâches et démarrent les conteneurs nginx.
</step>
</procedure>

## Exercice final

Vous êtes consultant DevOps pour une startup qui lance son premier
produit en production. L'équipe a 6 serveurs à disposition et
souhaite mettre en place un cluster Swarm. L'application est
composée d'une API backend, d'un frontend et d'une base de données.

Rédigez une proposition d'architecture en répondant aux questions
suivantes :

1. Combien de managers et de workers recommandez-vous ? Justifiez.
2. Quel est le quorum de votre configuration ?
3. Combien de pannes de managers votre cluster peut-il tolérer ?
4. Expliquez en 3-4 phrases ce qui se passe dans le cluster quand
   un administrateur crée un service avec 5 réplicas.

### Correction exercice final {collapsible="true"}

**1. Répartition des nœuds**

Avec 6 serveurs, la configuration recommandée est **3 managers et
3 workers**. Trois managers offrent la tolérance aux pannes tout en
restant performants. Trois workers fournissent suffisamment de
capacité pour les conteneurs applicatifs.

On ne recommande pas 5 managers et 1 worker : cela gaspillerait les
ressources en consensus Raft et ne laisserait qu'un seul nœud pour
l'exécution des conteneurs (même si les managers peuvent aussi
exécuter des tâches).

**2. Quorum**

Avec 3 managers : quorum = `(3 / 2) + 1 = 2`. Deux managers sur
trois doivent être d'accord pour valider une modification.

**3. Tolérance aux pannes**

Le cluster tolère la perte de **1 manager**. Si 2 managers tombent,
le quorum (2) n'est plus atteignable et le cluster passe en mode
lecture seule.

**4. Création d'un service avec 5 réplicas**

L'administrateur envoie la commande au manager leader via l'API
Docker. Le leader enregistre le service dans le store Raft et
réplique cette information aux deux autres managers. L'orchestrateur
crée 5 tâches et le scheduler les répartit sur les nœuds disponibles
en fonction des ressources. Chaque worker ciblé reçoit ses tâches
et démarre les conteneurs correspondants.

## Conclusion de la partie

Dans cette partie, vous avez découvert les fondations de
l'architecture Docker Swarm. Vous savez maintenant que le cluster
repose sur deux types de nœuds aux rôles bien distincts : les
managers qui coordonnent et les workers qui exécutent. Vous avez
compris le rôle central du protocole Raft dans la cohérence du
cluster et pourquoi le nombre impair de managers est une règle d'or.
Enfin, vous avez vu comment une commande traverse les composants
internes du manager avant de devenir un conteneur en cours
d'exécution sur un worker.

Ces concepts théoriques vont prendre vie dans la partie suivante,
où vous allez initialiser votre propre cluster Swarm sur des machines
virtuelles Multipass.
