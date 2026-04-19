# Du conteneur isolé au cluster

## Introduction

Vous maîtrisez Docker : vous savez créer des images, lancer des
conteneurs, persister des données avec des volumes et connecter
des services grâce à Compose. C'est un peu comme savoir conduire
une voiture. Mais gérer une flotte de taxis dans une grande ville,
c'est un tout autre métier : il faut répartir les véhicules,
remplacer ceux qui tombent en panne, adapter le nombre de taxis à
la demande, et s'assurer qu'aucun quartier ne reste sans couverture.
Cette partie vous fait passer du conducteur isolé au gestionnaire
de flotte — autrement dit, du conteneur unique au cluster orchestré.

Pourquoi cette transition est-elle essentielle ? Parce que dans la
réalité professionnelle, aucune application sérieuse ne tourne sur
un seul serveur. Comprendre les limites du mono-hôte, c'est
comprendre pourquoi l'orchestration existe.

### Le cycle de vie d'un conteneur Docker

Avant de parler d'orchestration, avez-vous déjà réfléchi à ce qui
se passe réellement quand vous tapez `docker run` ? Derrière cette
commande simple se cache un cycle de vie complet que vous connaissez
bien, mais qu'il est utile de formaliser.

Un conteneur Docker passe par plusieurs états successifs : il est
d'abord créé à partir d'une image, puis il démarre et exécute son
processus principal. Il peut être mis en pause, arrêté, puis
redémarré. Quand son processus principal se termine (ou plante), le
conteneur s'arrête. Et s'il n'est pas relancé, il reste là, inerte,
jusqu'à ce que quelqu'un le supprime.

Sur un poste de développement, vous gérez ce cycle manuellement :
vous lancez vos conteneurs, vous les arrêtez quand vous n'en avez
plus besoin, vous les recréez quand quelque chose ne va pas. C'est
parfaitement adapté au développement. Mais en production, personne
n'est là à 3 heures du matin pour relancer un conteneur qui a
planté.

```mermaid
stateDiagram-v2
    [*] --> Cree : docker create
    Cree --> Demarre : docker start
    Demarre --> EnCours : processus actif
    EnCours --> Pause : docker pause
    Pause --> EnCours : docker unpause
    EnCours --> Arrete : docker stop / crash
    Arrete --> Demarre : docker start
    Arrete --> Supprime : docker rm
    Supprime --> [*]
```

#### Exemple pratique {id="exemple-pratique-cycle-vie"}

Observons le cycle de vie d'un conteneur Nginx sur votre poste :

```bash
# Création sans démarrage
docker create --name mon-nginx nginx:alpine

# Démarrage
docker start mon-nginx

# Vérification de l'état
docker ps

# Arrêt propre (SIGTERM puis SIGKILL)
docker stop mon-nginx

# Le conteneur existe toujours, mais arrêté
docker ps -a

# Suppression définitive
docker rm mon-nginx
```

Sur votre machine, vous contrôlez chaque étape. En production, il
faudrait un mécanisme automatisé pour surveiller, relancer et
répartir ces conteneurs.

### Les limites du déploiement mono-hôte

Avez-vous déjà essayé de faire tourner une dizaine de services sur
un seul ordinateur portable ? Au bout d'un moment, le ventilateur
s'emballe, la mémoire sature, et tout ralentit. C'est le mur du
mono-hôte — et en production, ce mur arrive bien plus vite qu'on ne
le croit.

Le déploiement mono-hôte consiste à exécuter tous vos conteneurs sur
une seule machine. Cette approche présente trois limites majeures qui
la rendent inadaptée à la production.

**La scalabilité est plafonnée.** Une machine a une quantité finie de
CPU, de mémoire et de bande passante. Quand la charge augmente, vous
ne pouvez pas ajouter indéfiniment des ressources à un seul serveur
(scaling vertical). À un moment, il faut répartir la charge sur
plusieurs machines (scaling horizontal) — et c'est impossible sans
orchestration.

**La haute disponibilité est inexistante.** Si votre unique serveur
redémarre pour une mise à jour noyau, ou si son disque dur lâche,
tous vos services tombent simultanément. Il n'y a pas de plan B.

**La tolérance aux pannes est nulle.** Quand un conteneur plante sur
un hôte unique, il faut une intervention manuelle pour le relancer.
La nuit, le week-end, pendant les vacances — si personne ne surveille,
le service reste indisponible.

```mermaid
graph TB
    subgraph "Déploiement mono-hôte"
        H[Serveur unique]
        H --> C1[Front]
        H --> C2[API]
        H --> C3[Base de données]
        H --> C4[Cache]
    end

    X((Panne serveur)) -.->|"Tout tombe"| H

    style X fill:#ff6b6b,stroke:#c0392b,color:#fff
    style H fill:#3498db,stroke:#2980b9,color:#fff
```

#### Exercice 1

En vous basant sur votre expérience avec Docker, listez trois
situations concrètes de votre vie de développeur où le déploiement
mono-hôte a posé (ou poserait) problème. Pour chaque situation,
identifiez laquelle des trois limites (scalabilité, haute
disponibilité, tolérance aux pannes) est en cause.

##### Correction exercice 1 {collapsible="true"}

Voici des exemples de situations courantes :

1. **Démonstration client interrompue** — Vous faites une démo de
   votre application à un client. Docker Desktop décide de se mettre
   à jour et redémarre. Tous vos conteneurs s'arrêtent. C'est un
   problème de **haute disponibilité** : un seul point de défaillance
   fait tomber l'ensemble du service.

2. **API saturée lors d'un test de charge** — Votre équipe lance un
   test de performance. L'API reçoit 500 requêtes par seconde, le CPU
   monte à 100 %, les temps de réponse explosent. Vous ne pouvez pas
   ajouter un deuxième serveur rapidement. C'est un problème de
   **scalabilité** : la machine unique est le goulot d'étranglement.

3. **Conteneur qui plante le week-end** — Votre conteneur PostgreSQL
   s'arrête suite à un manque de mémoire samedi soir. Personne ne le
   voit avant lundi matin. C'est un problème de **tolérance aux
   pannes** : sans surveillance automatisée, le service reste
   indisponible.

### L'orchestration de conteneurs

Qu'est-ce qui différencie un orchestre symphonique d'un groupe de
musiciens qui jouent chacun de leur côté ? Le chef d'orchestre. Il
décide qui joue quoi, à quel moment, coordonne les entrées et les
sorties, et s'adapte en temps réel si un musicien rate une note. Un
orchestrateur de conteneurs joue exactement ce rôle pour vos
applications déployées sur un cluster de machines.

L'orchestration de conteneurs désigne l'ensemble des mécanismes
automatisés qui permettent de déployer, gérer et maintenir des
conteneurs sur un groupe de machines (appelé cluster). Un
orchestrateur prend en charge quatre responsabilités fondamentales.

Le **scheduling** (ordonnancement) consiste à décider sur quelle
machine du cluster un conteneur doit être placé. L'orchestrateur
analyse les ressources disponibles sur chaque noeud et choisit le
plus adapté, un peu comme un dispatcher de taxis choisit le
véhicule le plus proche du client.

Le **scaling** (mise à l'échelle) permet d'augmenter ou de diminuer
le nombre de réplicas d'un service en fonction de la charge. Quand
le trafic augmente, l'orchestrateur crée de nouveaux conteneurs ;
quand il diminue, il en supprime.

Le **self-healing** (auto-réparation) garantit que si un conteneur
tombe en panne, l'orchestrateur le détecte et en lance un nouveau
automatiquement, sans intervention humaine. C'est la fin des appels
à 3 heures du matin.

Le **service discovery** (découverte de services) permet aux
conteneurs de se trouver les uns les autres dans le cluster. Quand
votre API a besoin de contacter la base de données, elle utilise un
nom de service plutôt qu'une adresse IP fixe — l'orchestrateur se
charge de la résolution.

```mermaid
graph TB
    subgraph "Cluster orchestré"
        O[Orchestrateur]
        subgraph "Noeud 1"
            C1[Front v1]
            C2[API v1]
        end
        subgraph "Noeud 2"
            C3[API v1]
            C4[Cache]
        end
        subgraph "Noeud 3"
            C5[API v1]
            C6[Base de données]
        end
    end

    O -->|Scheduling| C1
    O -->|Scaling| C3
    O -->|Self-healing| C5
    O -->|Discovery| C6

    style O fill:#2ecc71,stroke:#27ae60,color:#fff
```

#### Exemple pratique {id="exemple-pratique-orchestration"}

Comparons un déploiement manuel et un déploiement orchestré pour
la même application composée d'un front, d'une API et d'une base
de données :

**Sans orchestration** — Approche manuelle sur 3 serveurs :

```bash
# Sur le serveur 1
ssh serveur1
docker run -d --name front -p 80:80 mon-front:v1

# Sur le serveur 2
ssh serveur2
docker run -d --name api -p 3000:3000 mon-api:v1

# Sur le serveur 3
ssh serveur3
docker run -d --name db -p 5432:5432 mon-postgres:v1

# Si l'API plante sur serveur2...
# ...il faut s'en rendre compte
# ...se connecter manuellement
# ...relancer le conteneur
ssh serveur2
docker start api
```

**Avec orchestration** — Approche déclarative :

```yaml
# On décrit l'état désiré, l'orchestrateur s'occupe du reste
services:
  front:
    image: mon-front:v1
    replicas: 2
  api:
    image: mon-api:v1
    replicas: 3
  db:
    image: mon-postgres:v1
    replicas: 1
```

Avec un orchestrateur, vous déclarez "je veux 3 réplicas de l'API"
et il se débrouille pour les placer sur les noeuds disponibles, les
surveiller, et les relancer en cas de panne.

### Le vocabulaire de l'orchestration

Pour la suite de cette formation, vous allez rencontrer des termes
spécifiques qu'il est important de maîtriser dès maintenant. Voici
les définitions essentielles.

Un **noeud** (node) est une machine — physique ou virtuelle — qui
fait partie du cluster. Chaque noeud peut héberger un ou plusieurs
conteneurs.

Un **cluster** est un ensemble de noeuds qui travaillent ensemble
et sont gérés comme une seule unité par l'orchestrateur.

Un **service** est la définition abstraite de ce que vous voulez
exécuter : quelle image utiliser, combien de réplicas, quels ports
exposer. C'est votre intention déclarée.

Une **tâche** (task) est l'unité de travail assignée par
l'orchestrateur à un noeud pour concrétiser un service. Chaque tâche
correspond à un conteneur en cours d'exécution.

Un **réplica** est une instance d'un service. Si vous demandez
3 réplicas de votre API, l'orchestrateur crée 3 tâches qui lancent
chacune un conteneur de l'API.

L'**état déclaratif** signifie que vous décrivez le résultat souhaité
("je veux 3 réplicas de l'API") plutôt que les étapes pour y parvenir
("lance un conteneur sur le noeud 1, un autre sur le noeud 2...").
C'est l'opposé de l'approche **impérative** où vous donnez des ordres
séquentiels.

<deflist>
    <def title="Noeud (Node)">
        Machine physique ou virtuelle membre du cluster.
    </def>
    <def title="Cluster">
        Ensemble de noeuds gérés par un orchestrateur.
    </def>
    <def title="Service">
        Définition déclarative d'une application à exécuter
        (image, réplicas, ports, etc.).
    </def>
    <def title="Tâche (Task)">
        Unité de travail assignée à un noeud pour exécuter un
        conteneur dans le cadre d'un service.
    </def>
    <def title="Réplica">
        Instance individuelle d'un service. Trois réplicas
        signifient trois conteneurs identiques.
    </def>
    <def title="État déclaratif">
        Approche où l'on décrit le résultat souhaité plutôt que
        les étapes pour y parvenir.
    </def>
</deflist>

#### Exercice 2

Vous travaillez sur une application e-commerce composée de quatre
services : un front-end React, une API de catalogue, une API de
paiement et une base de données PostgreSQL. Le jour du Black Friday,
le trafic est multiplié par 10. En utilisant le vocabulaire appris,
décrivez en quelques phrases comment un orchestrateur gérerait
cette situation.

##### Correction exercice 2 {collapsible="true"}

Voici comment un orchestrateur gèrerait le Black Friday :

Le **cluster** est composé de plusieurs **noeuds** (par exemple 5
machines). Avant le Black Friday, l'administrateur met à jour
l'**état déclaratif** du **service** API de catalogue en passant de
3 à 10 **réplicas**, et celui de l'API de paiement de 2 à 8 réplicas.

L'orchestrateur effectue le **scheduling** : il analyse les
ressources disponibles sur chaque **noeud** et distribue les
nouvelles **tâches** sur les machines ayant suffisamment de CPU et
de mémoire.

Pendant l'événement, le **self-healing** entre en jeu : si un
conteneur plante sous la charge, l'orchestrateur le détecte et crée
une nouvelle **tâche** sur un noeud disponible pour maintenir le
nombre de **réplicas** désiré.

Le **service discovery** permet au front-end de contacter les APIs
par leur nom de service, sans se soucier de savoir sur quel noeud
chaque réplica s'exécute.

Après le Black Friday, on réduit le nombre de réplicas (**scaling**)
pour libérer les ressources.

## Exercice final

Vous êtes développeur dans une startup qui édite une application
SaaS de gestion de projets. L'application est actuellement déployée
sur un seul serveur avec Docker Compose. Elle est composée de :
un front-end Angular, une API REST en Node.js, une base de données
MongoDB, et un service de notifications en temps réel (WebSocket).

Le CEO vous annonce que l'entreprise vient de signer un contrat avec
un grand groupe qui va tripler le nombre d'utilisateurs d'ici un
mois. Votre mission : rédiger une note technique d'une page maximum
expliquant pourquoi le déploiement actuel ne tiendra pas, et quels
bénéfices concrets l'orchestration apporterait. Utilisez le
vocabulaire vu dans cette partie et structurez votre argumentation
autour des quatre responsabilités de l'orchestrateur.

### Correction exercice final {collapsible="true"}

Voici un exemple de note technique structurée :

**Objet : Nécessité de migrer vers un déploiement orchestré**

**Constat actuel**

Notre application tourne sur un serveur unique avec Docker Compose.
Ce déploiement mono-hôte présente trois faiblesses critiques face
au triplement prévu de la charge :

- **Scalabilité plafonnée** : notre serveur actuel utilise déjà
  70 % de sa RAM. Avec trois fois plus d'utilisateurs, l'API
  Node.js et le service WebSocket seront saturés sans possibilité
  d'étendre horizontalement.
- **Haute disponibilité inexistante** : toute maintenance serveur
  (mise à jour, reboot) entraîne une coupure totale du service.
  Pour un client grand groupe, c'est inacceptable.
- **Tolérance aux pannes nulle** : si le conteneur MongoDB plante
  la nuit, personne ne le relance avant le lendemain.

**Solution proposée : orchestration de conteneurs**

La migration vers un cluster orchestré apportera :

1. **Scheduling intelligent** : l'orchestrateur répartit les
   conteneurs sur un cluster de 3 à 5 noeuds en fonction des
   ressources disponibles.
2. **Scaling horizontal** : nous pourrons passer de 1 à 5 réplicas
   de l'API et du service WebSocket en une commande, puis adapter
   automatiquement via l'autoscaling.
3. **Self-healing** : si un conteneur plante, l'orchestrateur en
   relance un automatiquement en quelques secondes, y compris la
   nuit.
4. **Service discovery** : le front-end accèdera aux APIs par nom
   de service, quel que soit le noeud sur lequel elles s'exécutent.

## Conclusion de la partie

Dans cette partie, vous avez franchi une étape conceptuelle
essentielle : comprendre pourquoi un seul serveur ne suffit pas en
production. Vous avez identifié les trois limites du déploiement
mono-hôte — scalabilité, haute disponibilité et tolérance aux
pannes — et découvert les quatre responsabilités fondamentales d'un
orchestrateur : scheduling, scaling, self-healing et service
discovery. Vous maîtrisez désormais le vocabulaire de base
(noeud, cluster, service, tâche, réplica, état déclaratif) qui sera
utilisé tout au long de cette formation. La prochaine étape :
découvrir les orchestrateurs concrets qui mettent ces concepts en
pratique.
