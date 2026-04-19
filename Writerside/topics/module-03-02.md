# Initialisation du cluster Swarm

## Introduction

Vous connaissez maintenant l'architecture théorique d'un cluster
Swarm. Il est temps de passer à la pratique et de construire votre
propre cluster. Pensez à cette étape comme au montage d'une scène
de concert : avant que les musiciens puissent jouer ensemble, il
faut installer la scène, brancher la sono et faire les balances.
L'initialisation du cluster est cette phase de mise en place : on
crée le premier manager, on génère les tokens d'accès et on invite
les autres machines à rejoindre l'orchestre.

Dans cette partie, vous allez transformer trois machines virtuelles
Multipass indépendantes en un cluster Swarm opérationnel, prêt à
recevoir vos premiers services.

### Initialisation avec `docker swarm init`

Avez-vous déjà créé un groupe WhatsApp ? La première personne crée
le groupe et devient automatiquement administratrice. Ensuite, elle
partage un lien d'invitation pour que les autres rejoignent le
groupe. Docker Swarm fonctionne de la même manière : un premier
nœud initialise le cluster et devient le **leader**, puis il fournit
des tokens d'invitation aux autres nœuds.

La commande `docker swarm init` transforme une machine Docker
ordinaire en manager Swarm. Cette unique commande déclenche
plusieurs actions en coulisse : elle génère les certificats TLS pour
sécuriser les communications, elle crée le store Raft, elle active
le réseau `ingress` pour le routage et elle produit les tokens
d'accès.

```bash
# Initialisation du Swarm sur le manager
docker swarm init --advertise-addr <IP_DU_MANAGER>
```

L'option `--advertise-addr` indique l'adresse IP que les autres
nœuds utiliseront pour communiquer avec ce manager. Sur Multipass,
chaque VM a une adresse IP attribuée par le réseau bridge. Il est
important de la spécifier explicitement pour éviter toute ambiguïté
si la machine possède plusieurs interfaces réseau.

La sortie de la commande ressemble à ceci :

```
Swarm initialized: current node (abc123) is now
a manager.

To add a worker to this swarm, run the following
command:

    docker swarm join --token SWMTKN-1-xyz... \
      192.168.64.2:2377

To add a manager to this swarm, run
'docker swarm join-token manager' and follow
the instructions.
```

Le port **2377** est le port de gestion du cluster Swarm. Il est
distinct du port 2376 utilisé par l'API Docker standard.

#### Exemple pratique : initialiser le Swarm sur Multipass {id="exemple-pratique-init"}

Voici la procédure complète pour initialiser le cluster sur vos
machines virtuelles créées au module 2 :

<procedure>
<step>
Ouvrez un terminal et connectez-vous au manager :

```bash
multipass shell manager1
```
</step>
<step>
Récupérez l'adresse IP de la VM :

```bash
ip addr show enp0s2 | grep "inet "
```

Notez l'adresse (par exemple `192.168.64.2`).
</step>
<step>
Initialisez le Swarm :

```bash
docker swarm init \
  --advertise-addr 192.168.64.2
```
</step>
<step>
Vérifiez que le nœud est bien un manager :

```bash
docker node ls
```

Vous devez voir une seule ligne avec `Leader` dans la colonne
`MANAGER STATUS`.
</step>
</procedure>

#### Exercice 1

Vous disposez de la VM `manager1` créée au module précédent.
Connectez-vous à cette VM et initialisez un cluster Swarm. Vérifiez
que le nœud apparaît bien comme leader avec la commande
`docker node ls`. Notez la commande `docker swarm join` affichée
dans la sortie, vous en aurez besoin pour la suite.

##### Correction exercice 1 {collapsible="true"}

Voici les commandes attendues :

```bash
# 1. Connexion à la VM
multipass shell manager1

# 2. Récupération de l'IP
ip addr show enp0s2 | grep "inet "
# Résultat : 192.168.64.2/24 (exemple)

# 3. Initialisation
docker swarm init \
  --advertise-addr 192.168.64.2

# 4. Vérification
docker node ls
```

La sortie de `docker node ls` doit montrer :

```
ID           HOSTNAME   STATUS  AVAILABILITY  MANAGER STATUS
abc123 *     manager1   Ready   Active        Leader
```

**Point important** : si vous avez oublié de noter la commande
`docker swarm join`, vous pouvez la récupérer à tout moment avec :

```bash
docker swarm join-token worker
```

### Tokens et jonction des nœuds

Maintenant que votre manager est initialisé, comment les autres
machines rejoignent-elles le cluster ? C'est le rôle des **tokens**.
Docker Swarm utilise deux types de tokens : un pour les workers et
un pour les managers.

Le **token worker** permet à une machine de rejoindre le cluster
en tant que worker. Le **token manager** permet à une machine de
rejoindre en tant que manager. Ces tokens sont des chaînes longues
et uniques qui servent à la fois d'authentification et de clé de
chiffrement.

```bash
# Afficher le token worker
docker swarm join-token worker

# Afficher le token manager
docker swarm join-token manager

# Régénérer un token (en cas de compromission)
docker swarm join-token --rotate worker
```

La commande de jonction s'exécute sur la machine qui souhaite
rejoindre le cluster :

```bash
# Sur le worker à ajouter
docker swarm join \
  --token SWMTKN-1-xyz... \
  192.168.64.2:2377
```

```mermaid
sequenceDiagram
    participant M as manager1
    participant W1 as worker1
    participant W2 as worker2

    Note over M: docker swarm init
    M->>M: Génère tokens + certificats

    Note over W1: docker swarm join
    W1->>M: Token worker + demande de jonction
    M->>W1: Certificat TLS + configuration
    M-->>W1: Bienvenue dans le cluster

    Note over W2: docker swarm join
    W2->>M: Token worker + demande de jonction
    M->>W2: Certificat TLS + configuration
    M-->>W2: Bienvenue dans le cluster

    Note over M,W2: Cluster opérationnel (3 nœuds)
```

#### Exemple pratique : ajouter les workers {id="exemple-pratique-join"}

<procedure>
<step>
Sur `manager1`, récupérez la commande de jonction :

```bash
docker swarm join-token worker
```

Copiez la commande affichée.
</step>
<step>
Dans un nouveau terminal, connectez-vous à `worker1` :

```bash
multipass shell worker1
```
</step>
<step>
Collez et exécutez la commande de jonction :

```bash
docker swarm join \
  --token SWMTKN-1-xyz... \
  192.168.64.2:2377
```

Le message `This node joined a swarm as a worker.` confirme la
jonction.
</step>
<step>
Répétez les étapes 2 et 3 pour `worker2`.
</step>
<step>
Revenez sur `manager1` et vérifiez le cluster :

```bash
docker node ls
```

Vous devez voir 3 nœuds : 1 manager (`Leader`) et 2 workers.
</step>
</procedure>

#### Exercice 2

Ajoutez `worker1` et `worker2` au cluster Swarm. Vérifiez ensuite
avec `docker node ls` que les trois nœuds sont bien présents et
dans l'état `Ready`. Essayez ensuite d'exécuter `docker node ls`
depuis `worker1`. Que se passe-t-il et pourquoi ?

##### Correction exercice 2 {collapsible="true"}

Les commandes de jonction sur chaque worker :

```bash
# Sur worker1
multipass shell worker1
docker swarm join \
  --token SWMTKN-1-xyz... \
  192.168.64.2:2377

# Sur worker2
multipass shell worker2
docker swarm join \
  --token SWMTKN-1-xyz... \
  192.168.64.2:2377
```

Vérification sur `manager1` :

```bash
docker node ls
```

```
ID           HOSTNAME   STATUS  AVAILABILITY  MANAGER STATUS
abc123 *     manager1   Ready   Active        Leader
def456       worker1    Ready   Active
ghi789       worker2    Ready   Active
```

Quand on exécute `docker node ls` depuis `worker1`, on obtient
une erreur :

```
Error response from daemon: This node is not
a swarm manager.
```

**Explication** : les commandes de gestion du cluster ne peuvent
être exécutées que depuis un nœud manager. Les workers n'ont pas
accès à l'état global du cluster. C'est une conséquence directe
de l'architecture que nous avons étudiée dans la partie précédente.

### Inspection et diagnostic du cluster

Une fois le cluster créé, vous aurez besoin de commandes pour
examiner l'état de vos nœuds et diagnostiquer d'éventuels
problèmes. Docker fournit plusieurs commandes d'inspection qui
révèlent des informations détaillées sur chaque nœud.

La commande `docker node inspect` affiche toutes les métadonnées
d'un nœud au format JSON : son rôle, son adresse IP, sa version
de Docker, ses labels et ses ressources.

```bash
# Inspecter un nœud spécifique
docker node inspect worker1 --pretty

# Informations clés affichées :
# - Hostname, IP
# - Rôle (manager ou worker)
# - Disponibilité (Active, Pause, Drain)
# - Version de Docker Engine
# - Ressources (CPUs, mémoire)
# - Labels personnalisés
```

L'option `--pretty` formate la sortie de manière lisible. Sans
cette option, le résultat est en JSON brut, utile pour le scripting.

```bash
# Format JSON pour le scripting
docker node inspect worker1 \
  --format '{{.Status.Addr}}'
```

#### Exemple pratique : diagnostic rapide {id="exemple-pratique-diag"}

Voici une série de commandes utiles pour diagnostiquer l'état de
votre cluster :

```bash
# Liste des nœuds avec statut
docker node ls

# Détails d'un nœud
docker node inspect --pretty manager1

# Vérifier l'adresse IP d'un nœud
docker node inspect worker1 \
  --format '{{.Status.Addr}}'

# Voir les labels d'un nœud
docker node inspect worker1 \
  --format '{{.Spec.Labels}}'

# Informations sur le Swarm lui-même
docker info | grep -A 20 "Swarm:"
```

La commande `docker info` dans la section `Swarm` indique
notamment si le nœud est un manager, le nombre total de nœuds et
de managers dans le cluster, et l'adresse du leader.

## Exercice final

Vous venez de rejoindre une équipe qui a un cluster Swarm en
production. Le cluster semble dysfonctionner. Votre responsable
vous demande un rapport de diagnostic. Voici les étapes à suivre :

1. Listez tous les nœuds du cluster et identifiez leurs rôles
   et leurs états.
2. Inspectez chaque nœud pour relever son adresse IP et sa version
   de Docker.
3. Vérifiez les informations globales du Swarm avec `docker info`.
4. Rédigez un court rapport (5-10 lignes) résumant l'état du
   cluster : nombre de nœuds, rôles, leader, éventuels problèmes
   visibles.

### Correction exercice final {collapsible="true"}

Voici les commandes à exécuter sur le manager :

```bash
# 1. Liste des nœuds
docker node ls

# 2. Inspection de chaque nœud
docker node inspect --pretty manager1
docker node inspect --pretty worker1
docker node inspect --pretty worker2

# 3. Informations globales
docker info | grep -A 20 "Swarm:"
```

Un rapport type pourrait ressembler à ceci :

> **Rapport de diagnostic du cluster Swarm**
>
> Le cluster est composé de 3 nœuds :
> - `manager1` (192.168.64.2) : Manager, Leader,
>   Docker 24.0.7, état Active
> - `worker1` (192.168.64.3) : Worker,
>   Docker 24.0.7, état Active
> - `worker2` (192.168.64.4) : Worker,
>   Docker 24.0.7, état Active
>
> Tous les nœuds sont en état `Ready` et
> `Active`. Le quorum est atteint (1/1 manager).
> Aucun problème détecté. Recommandation : ajouter
> 2 managers supplémentaires pour la tolérance
> aux pannes.

**Point clé du rapport** : identifier le fait qu'un seul manager
représente un point de défaillance unique (SPOF) est exactement le
type d'analyse attendue d'un CDA en contexte professionnel.

## Conclusion de la partie

Vous avez franchi une étape importante : votre cluster Swarm est
opérationnel. Vous savez initialiser un Swarm avec `docker swarm
init`, récupérer les tokens d'accès et ajouter des nœuds avec
`docker swarm join`. Vous maîtrisez les commandes d'inspection
qui vous permettent de diagnostiquer l'état de votre cluster à
tout moment.

Votre cluster est pour l'instant statique : les nœuds ont des rôles
figés. Dans la partie suivante, vous allez apprendre à modifier
dynamiquement la composition du cluster en promouvant des workers
en managers, en drainant des nœuds pour la maintenance et en
utilisant les labels pour organiser vos ressources.
