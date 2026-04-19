# Le modèle déclaratif de Swarm

## Introduction

Jusqu'à présent, quand vous vouliez lancer un conteneur, vous
utilisiez `docker run`. Vous disiez à Docker **exactement quoi
faire** : "lance ce conteneur, avec ces options, maintenant".
C'est une approche **impérative**, comme donner des instructions
pas à pas à quelqu'un. Swarm introduit une approche radicalement
différente : le modèle **déclaratif**. Au lieu de dire "fais ceci",
vous dites "je veux que l'état du système soit celui-ci" et vous
laissez Swarm se débrouiller pour y arriver.

Imaginez la différence entre dire à un GPS "tourne à droite, puis
à gauche, puis tout droit pendant 3 km" (impératif) et lui dire
"emmène-moi au restaurant Le Bon Plat" (déclaratif). Dans le
second cas, le GPS calcule le meilleur chemin et s'adapte si vous
ratez un virage. C'est exactement ce que fait Swarm avec vos
services.

### Impératif vs déclaratif : deux philosophies

Pourquoi changer d'approche ? Après tout, `docker run` fonctionne
très bien. Le problème apparaît quand vous passez à l'échelle.
Avec un seul conteneur sur une machine, l'approche impérative
suffit. Mais avec 50 conteneurs répartis sur 10 machines, gérer
chaque conteneur individuellement devient un cauchemar.

L'approche impérative avec `docker run` vous oblige à gérer
vous-même chaque conteneur. Si un conteneur tombe, c'est à vous
de le relancer. Si vous voulez passer de 3 à 5 réplicas, c'est à
vous de lancer 2 conteneurs supplémentaires sur les bonnes
machines. Si une machine tombe, c'est à vous de déplacer les
conteneurs vers une autre machine.

L'approche déclarative avec les services Swarm inverse la
responsabilité. Vous décrivez l'**état désiré** : "je veux 5
réplicas de mon API, exposées sur le port 8080". Swarm prend en
charge tout le reste : il choisit les machines, lance les
conteneurs, surveille leur santé et les remplace automatiquement
en cas de problème.

```bash
# Approche impérative
docker run -d --name web1 -p 8080:80 nginx
docker run -d --name web2 -p 8081:80 nginx
docker run -d --name web3 -p 8082:80 nginx
# Si web2 tombe... c'est votre problème.

# Approche déclarative
docker service create --name web \
  --replicas 3 -p 8080:80 nginx
# Si un réplica tombe, Swarm le remplace
# automatiquement.
```

```mermaid
graph TB
    subgraph Impératif
        U1[Utilisateur] -->|docker run web1| C1[Conteneur 1]
        U1 -->|docker run web2| C2[Conteneur 2]
        U1 -->|docker run web3| C3[Conteneur 3]
        C2 -.->|Tombe| X1[Perdu]
        U1 -->|Doit relancer manuellement| C4[Nouveau conteneur]
    end

    subgraph Déclaratif
        U2[Utilisateur] -->|"service create (3 réplicas)"| SW[Swarm]
        SW -->|Gère| S1[Tâche 1]
        SW -->|Gère| S2[Tâche 2]
        SW -->|Gère| S3[Tâche 3]
        S2 -.->|Tombe| X2[Détecté]
        SW -->|Remplace automatiquement| S4[Nouvelle tâche]
    end
```

#### Exemple pratique : observer la réconciliation {id="exemple-pratique-reconciliation"}

La **réconciliation** est le mécanisme par lequel Swarm compare en
permanence l'état désiré avec l'état réel et agit pour les aligner.
Voici comment l'observer en action :

<procedure>
<step>
Créez un service avec 3 réplicas :

```bash
docker service create --name demo-reconcil \
  --replicas 3 nginx
```
</step>
<step>
Vérifiez que les 3 tâches tournent :

```bash
docker service ps demo-reconcil
```
</step>
<step>
Simulez une panne en supprimant directement un conteneur sur un
worker :

```bash
# Sur un worker, identifiez le conteneur
docker ps --filter \
  "name=demo-reconcil"

# Supprimez-le brutalement
docker rm -f <ID_CONTENEUR>
```
</step>
<step>
Revenez sur le manager et observez la réconciliation :

```bash
docker service ps demo-reconcil
```

Vous verrez l'ancienne tâche en `Failed` ou `Shutdown` et une
nouvelle tâche en `Running` qui l'a remplacée. Swarm a détecté
l'écart entre l'état désiré (3 réplicas) et l'état réel (2
réplicas) et a automatiquement créé une nouvelle tâche.
</step>
</procedure>

#### Exercice 1

Créez un service `self-heal` avec 4 réplicas utilisant l'image
`nginx`. Connectez-vous à l'un des workers et supprimez deux
conteneurs de ce service avec `docker rm -f`. Revenez sur le
manager et observez le résultat avec `docker service ps self-heal`.
Combien de tâches sont listées au total et pourquoi ?

##### Correction exercice 1 {collapsible="true"}

```bash
# Création du service
docker service create --name self-heal \
  --replicas 4 nginx

# Vérification initiale
docker service ps self-heal
# 4 tâches en Running

# Sur un worker
multipass shell worker1
docker ps --filter "name=self-heal"
# Identifiez 2 conteneurs
docker rm -f <ID1> <ID2>

# Retour sur le manager
# (multipass shell manager1)
docker service ps self-heal
```

Vous verrez **6 tâches** au total :
- 4 tâches en `Running` (dont 2 nouvelles créées par Swarm)
- 2 tâches en `Failed` ou `Shutdown` (les conteneurs supprimés)

**Explication** : Swarm conserve l'historique des tâches. Les
tâches échouées restent visibles pour le diagnostic. L'état
désiré (4 réplicas en cours d'exécution) est bien respecté.

Pour ne voir que les tâches actives :

```bash
docker service ps self-heal \
  --filter "desired-state=running"
```

Nettoyage :

```bash
docker service rm self-heal
```

### Les objets Swarm : service, tâche, conteneur

Le vocabulaire de Swarm introduit une hiérarchie à trois niveaux
qu'il est important de bien distinguer.

Le **service** est l'objet de plus haut niveau. C'est ce que vous
définissez : une image, un nombre de réplicas, des ports, des
contraintes. Le service représente votre intention, votre état
désiré.

La **tâche** (task) est l'unité de travail assignée par le
scheduler à un nœud. Chaque réplica d'un service correspond à
une tâche. La tâche est le lien entre le service (abstrait) et
le conteneur (concret).

Le **conteneur** est l'instance concrète qui tourne sur un nœud.
C'est le même conteneur Docker que vous connaissez, mais il est
géré par Swarm via la tâche qui le supervise.

```mermaid
graph TB
    S[Service web - 3 réplicas]
    S --> T1[Tâche web.1]
    S --> T2[Tâche web.2]
    S --> T3[Tâche web.3]
    T1 --> C1[Conteneur nginx - worker1]
    T2 --> C2[Conteneur nginx - worker2]
    T3 --> C3[Conteneur nginx - manager1]

    style S fill:#e1f5fe
    style T1 fill:#fff3e0
    style T2 fill:#fff3e0
    style T3 fill:#fff3e0
    style C1 fill:#e8f5e9
    style C2 fill:#e8f5e9
    style C3 fill:#e8f5e9
```

Une tâche a un cycle de vie bien défini. Elle passe par plusieurs
états :

```mermaid
stateDiagram-v2
    [*] --> New : Tâche créée
    New --> Pending : En attente de planification
    Pending --> Assigned : Nœud sélectionné
    Assigned --> Accepted : Nœud accepte la tâche
    Accepted --> Preparing : Téléchargement image
    Preparing --> Starting : Démarrage du conteneur
    Starting --> Running : Conteneur actif
    Running --> Complete : Fin normale
    Running --> Failed : Erreur
    Running --> Shutdown : Arrêt demandé
    Failed --> [*]
    Complete --> [*]
    Shutdown --> [*]
```

Une tâche est **immuable** : elle ne peut pas être modifiée une
fois créée. Si une mise à jour est nécessaire, Swarm crée une
nouvelle tâche et arrête l'ancienne. C'est pourquoi vous voyez
des tâches historiques dans la sortie de `docker service ps`.

#### Exemple pratique : explorer la hiérarchie {id="exemple-pratique-hierarchie"}

```bash
# Créer un service
docker service create --name hierarchy \
  --replicas 2 nginx

# Niveau service
docker service ls
# NAME       REPLICAS  IMAGE
# hierarchy  2/2       nginx:latest

# Niveau tâche
docker service ps hierarchy
# NAME          NODE      STATE
# hierarchy.1   worker1   Running
# hierarchy.2   worker2   Running

# Niveau conteneur (sur un worker)
docker ps --filter "name=hierarchy"
# CONTAINER ID   IMAGE   NAMES
# abc123         nginx   hierarchy.1.xyz...

# Nettoyage
docker service rm hierarchy
```

Remarquez la convention de nommage : le conteneur porte le nom
`<service>.<réplica>.<id-unique>`. Cette convention permet
d'identifier immédiatement à quel service et à quel réplica
appartient un conteneur.

#### Exercice 2

Créez un service `explore` avec 3 réplicas. En utilisant les
commandes `docker service ls`, `docker service ps` et `docker ps`
(sur un worker), identifiez les trois niveaux de la hiérarchie :
service, tâches et conteneurs. Pour chaque niveau, notez les
informations clés affichées. Supprimez le service à la fin.

##### Correction exercice 2 {collapsible="true"}

```bash
# Création
docker service create --name explore \
  --replicas 3 nginx

# Niveau service (sur le manager)
docker service ls
```

Informations du niveau **service** : nom, nombre de réplicas
(désiré/actuel), image, ports.

```bash
# Niveau tâche (sur le manager)
docker service ps explore
```

Informations du niveau **tâche** : identifiant de la tâche, nœud
d'exécution, état actuel, état désiré, horodatage.

```bash
# Niveau conteneur (sur un worker)
multipass shell worker1
docker ps --filter "name=explore"
```

Informations du niveau **conteneur** : identifiant du conteneur,
image, commande, état, ports, nom.

Le nom du conteneur suit le format
`explore.<numéro>.<id-unique>`, ce qui permet de remonter au
service et au numéro de réplica.

```bash
# Nettoyage (sur le manager)
docker service rm explore
```

**Synthèse** :

| Niveau    | Commande             | Informations clés               |
|-----------|----------------------|---------------------------------|
| Service   | `service ls`         | Réplicas, image, ports          |
| Tâche     | `service ps <nom>`   | Nœud, état, horodatage          |
| Conteneur | `docker ps` (worker) | ID conteneur, nom, état         |

## Exercice final

Mettez en pratique l'ensemble des concepts de cette partie dans un
scénario complet :

1. Créez un service `webapp` avec 6 réplicas utilisant l'image
   `nginx`.
2. Vérifiez la répartition des tâches sur les nœuds du cluster.
3. Connectez-vous à un worker et supprimez 3 conteneurs du service
   avec `docker rm -f`.
4. Revenez sur le manager et observez la réconciliation. Combien de
   tâches sont en `Running` ? Combien en `Shutdown` ou `Failed` ?
5. Listez uniquement les tâches actives avec l'option `--filter`.
6. Inspectez le service avec `docker service inspect --pretty
   webapp` et identifiez l'état désiré.
7. Supprimez le service.

### Correction exercice final {collapsible="true"}

```bash
# 1. Création
docker service create --name webapp \
  --replicas 6 nginx

# 2. Répartition
docker service ps webapp
# Les tâches sont réparties sur les 3 nœuds
# (environ 2 par nœud)

# 3. Suppression de conteneurs (sur un worker)
multipass shell worker1
docker ps --filter "name=webapp" -q
# Copier 3 IDs de conteneurs
docker rm -f <ID1> <ID2> <ID3>

# 4. Observation (sur le manager)
docker service ps webapp
# 6 tâches Running (dont 3 nouvelles)
# 3 tâches Failed/Shutdown (les supprimées)
# Total : 9 tâches listées

# 5. Filtre sur les tâches actives
docker service ps webapp \
  --filter "desired-state=running"
# 6 tâches affichées

# 6. Inspection du service
docker service inspect --pretty webapp
# Affiche notamment :
# Replicas: 6
# Image: nginx:latest
# UpdateConfig, RollbackConfig, etc.

# 7. Suppression
docker service rm webapp
```

**Points clés** :

- Même après la suppression brutale de 3 conteneurs, Swarm
  maintient 6 réplicas en cours d'exécution. C'est le
  **self-healing** en action.
- L'historique des tâches reste visible, ce qui est utile pour
  le diagnostic mais peut rendre la sortie de `docker service ps`
  chargée. L'option `--filter` est votre amie.
- `docker service inspect --pretty` montre l'état désiré tel que
  vous l'avez défini, indépendamment de ce qui s'est passé au
  niveau des conteneurs.

## Conclusion de la partie

Le modèle déclaratif est le changement de paradigme le plus
important apporté par l'orchestration. Au lieu de gérer
manuellement chaque conteneur, vous décrivez l'état souhaité et
vous laissez le système s'en occuper. La réconciliation permanente
garantit que votre application reste dans l'état désiré, même face
aux pannes. La hiérarchie service-tâche-conteneur vous donne
trois niveaux de granularité pour observer et diagnostiquer votre
déploiement.

Ce modèle déclaratif est fondamental non seulement pour Docker
Swarm mais aussi pour Kubernetes, que vous découvrirez plus tard.
Les principes sont les mêmes : état désiré, réconciliation,
self-healing. La maîtrise de ces concepts avec Swarm vous
facilitera grandement la transition vers Kubernetes.
