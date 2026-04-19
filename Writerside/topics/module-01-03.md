# Méthodologie de la formation

## Introduction

Vous connaissez maintenant le "quoi" (l'orchestration) et le
"avec quoi" (Swarm et Kubernetes). Il est temps de parler du
"comment" — comment cette formation est organisée pour vous amener
de la théorie à la pratique, étape par étape.

Imaginez que vous appreniez à piloter un avion. On ne vous met pas
directement aux commandes d'un Boeing 747. D'abord, vous étudiez
les principes du vol (théorie courte), puis vous observez un
instructeur aux commandes (démonstration), et enfin vous prenez le
manche sous supervision (pratique). C'est exactement l'approche de
cette formation : chaque notion suit un cycle théorie, démo,
pratique qui vous permet de construire vos compétences
progressivement.

### L'approche pédagogique

Comment apprend-on le mieux une technologie ? Certainement pas en
lisant de la documentation pendant des heures. Les études sur
l'apprentissage montrent que la pratique espacée et la mise en
situation concrète sont les méthodes les plus efficaces pour ancrer
des compétences techniques.

Cette formation applique un cycle en trois temps pour chaque notion
abordée.

**Théorie courte (10-15 minutes).** Chaque concept est introduit
avec une explication concise accompagnée de schémas et de
diagrammes. L'objectif n'est pas l'exhaustivité mais la
compréhension du "pourquoi" et du "comment ça marche". Les
analogies du quotidien vous aident à ancrer les concepts abstraits
dans des situations concrètes.

**Démonstration (10-15 minutes).** Le formateur réalise la
manipulation devant vous, en commentant chaque étape. Vous observez
le flux de travail complet, les commandes utilisées, les résultats
attendus et les erreurs courantes à éviter. C'est le moment de
poser des questions.

**Pratique (30-45 minutes).** Vous reproduisez la manipulation,
puis vous l'adaptez à un cas légèrement différent via un exercice
guidé. C'est en faisant — et en se trompant — que les compétences
se construisent. Les exercices sont conçus pour être progressifs :
chaque TP reprend les acquis des précédents et ajoute un niveau
de difficulté.

```mermaid
graph LR
    T[Théorie courte<br/>10-15 min]
    D[Démonstration<br/>10-15 min]
    P[Pratique<br/>30-45 min]

    T -->|Comprendre| D
    D -->|Observer| P
    P -->|Ancrer| T

    style T fill:#9b59b6,stroke:#8e44ad,color:#fff
    style D fill:#e67e22,stroke:#d35400,color:#fff
    style P fill:#2ecc71,stroke:#27ae60,color:#fff
```

#### Exemple pratique {id="exemple-pratique-cycle"}

Voici comment le cycle s'applique concrètement pour une notion comme
"Créer un service Swarm répliqué" :

1. **Théorie** : explication du concept de service, de la différence
   entre mode répliqué et global, du rôle du scheduler.

2. **Démonstration** : le formateur crée un service Nginx avec
   3 réplicas, montre comment vérifier la répartition sur les
   noeuds, et explique ce qui se passe en arrière-plan.

3. **Pratique** : vous créez vous-même un service avec l'image de
   l'API du fil rouge, vous ajustez le nombre de réplicas, vous
   observez le comportement lors de la perte d'un noeud.

Ce cycle se répète pour chaque notion, et les TP de fin de module
combinent toutes les notions vues pour consolider les acquis.

### Le projet fil rouge

Avez-vous déjà suivi une formation où chaque exercice était
déconnecté des autres ? C'est frustrant, car on ne voit jamais le
résultat global. Pour éviter cela, toute cette formation est
construite autour d'un projet fil rouge — une application
micro-services que vous allez déployer, d'abord sur Swarm, puis
sur Kubernetes.

L'application fil rouge est composée de quatre services qui
représentent une architecture réaliste que vous pourriez rencontrer
en entreprise :

**Le front-end** (React ou Vue.js) est l'interface utilisateur. Il
communique avec l'API pour afficher et manipuler les données. C'est
un service stateless (sans état) qui peut être répliqué facilement.

**L'API** (Node.js ou Python) est le coeur métier de l'application.
Elle reçoit les requêtes du front-end, applique la logique métier,
et interagit avec la base de données et le cache. C'est le service
qui sera le plus sollicité et donc le premier candidat au scaling.

**PostgreSQL** est la base de données relationnelle. C'est un
service stateful (avec état) qui nécessite un stockage persistant —
un défi particulier en orchestration puisque les conteneurs sont
éphémères par nature.

**Redis** est le cache en mémoire. Il accélère les lectures
fréquentes en évitant de solliciter la base de données à chaque
requête. Son rôle est secondaire mais son déploiement illustre la
communication inter-services.

```mermaid
graph TB
    U[Utilisateur] -->|HTTP| F[Front-end<br/>React / Vue]
    F -->|API REST| A[API<br/>Node.js / Python]
    A -->|SQL| PG[PostgreSQL<br/>Données persistantes]
    A -->|Cache| R[Redis<br/>Cache mémoire]

    style U fill:#95a5a6,stroke:#7f8c8d,color:#fff
    style F fill:#3498db,stroke:#2980b9,color:#fff
    style A fill:#2ecc71,stroke:#27ae60,color:#fff
    style PG fill:#e74c3c,stroke:#c0392b,color:#fff
    style R fill:#e67e22,stroke:#d35400,color:#fff
```

Au fil de la formation, vous enrichirez progressivement le
déploiement de cette application : d'abord un simple
`docker service create`, puis un fichier Compose pour Swarm avec
réseaux overlay et secrets, et enfin un chart Helm pour Kubernetes
avec Ingress, PersistentVolumes, autoscaling et monitoring. Chaque
module ajoute une couche de complexité réaliste.

#### Exercice 1

En vous basant sur l'architecture du fil rouge, identifiez pour
chaque service (front, API, PostgreSQL, Redis) s'il est plutôt
stateless ou stateful, et combien de réplicas vous estimez
nécessaires pour un déploiement de production. Justifiez brièvement.

##### Correction exercice 1 {collapsible="true"}

| Service | Type | Réplicas | Justification |
|---------|------|----------|---------------|
| Front-end | Stateless | 2-3 | Pas de données en mémoire, chaque instance sert les mêmes fichiers statiques. Plusieurs réplicas pour la haute disponibilité et la répartition de charge. |
| API | Stateless | 3-5 | La logique métier ne stocke rien localement (l'état est dans PostgreSQL et Redis). C'est le service le plus sollicité, donc le plus répliqué. |
| PostgreSQL | Stateful | 1 (avec backup) | Les données doivent persister sur disque. En mode simple, un seul réplica avec un volume persistant et des sauvegardes régulières. En production avancée, un cluster PostgreSQL avec réplication. |
| Redis | Stateful (mais tolérant à la perte) | 1-2 | Redis stocke un cache en mémoire. La perte du cache est gênante (performances dégradées) mais pas critique (les données sont reconstruites depuis PostgreSQL). |

### Conventions et organisation du travail

Pour que la formation se déroule efficacement et que vos travaux
soient cohérents, quelques conventions sont à respecter tout au
long des modules.

**Nommage des ressources.** Adoptez une convention claire et
constante pour nommer vos conteneurs, services, volumes et réseaux.
Par exemple : `filrouge-api`, `filrouge-front`, `filrouge-db`,
`filrouge-redis`. Préfixer par le nom du projet évite les
collisions avec d'autres projets sur le même cluster.

**Dépôt Git partagé.** Tous vos fichiers de configuration
(docker-compose.yml, manifestes YAML, chart Helm, scripts
cloud-init) seront versionnés dans un dépôt Git. Chaque module
correspondra à une branche ou un répertoire. Cela vous permettra
de revenir en arrière facilement et de partager votre travail avec
le formateur et les autres apprenants.

**Consignes de rendu.** Les TP évalués devront être rendus sous
forme d'un dépôt Git contenant les fichiers de configuration,
accompagnés d'un fichier README.md décrivant l'architecture
déployée et les commandes pour reproduire le déploiement. Ce
format reproduit les pratiques professionnelles réelles.

```
filrouge/
  swarm/
    docker-compose.yml
    cloud-init/
      manager.yaml
      worker.yaml
    secrets/
      README.md
  kubernetes/
    manifests/
      deployment.yaml
      service.yaml
      ingress.yaml
    helm/
      filrouge/
        Chart.yaml
        values.yaml
        templates/
  README.md
```

#### Exercice 2

Créez l'arborescence de votre dépôt Git pour le fil rouge en
suivant la convention proposée. Initialisez le dépôt, créez les
répertoires nécessaires et ajoutez un fichier README.md à la racine
qui décrit brièvement le projet et liste les technologies utilisées
(Docker, Swarm, Kubernetes, Helm).

##### Correction exercice 2 {collapsible="true"}

Voici les commandes pour initialiser le dépôt :

```bash
# Créer et initialiser le dépôt
mkdir filrouge && cd filrouge
git init

# Créer l'arborescence
mkdir -p swarm/cloud-init swarm/secrets
mkdir -p kubernetes/manifests kubernetes/helm

# Créer le README principal
cat > README.md << 'EOF'
# Fil rouge - Orchestration de conteneurs

Application micro-services deployee avec
Docker Swarm puis Kubernetes.

## Architecture

- Front-end : React
- API : Node.js
- Base de donnees : PostgreSQL
- Cache : Redis

## Technologies

- Docker et Docker Compose
- Docker Swarm (modules 3-6)
- Kubernetes avec kubeadm (modules 7-13)
- Helm (module 12-13)

## Structure du depot

- swarm/ : configurations Docker Swarm
- kubernetes/ : manifestes et chart Helm
EOF

# Premier commit
git add .
git commit -m "feat: initialisation du projet fil rouge"
```

Le fichier `.gitignore` devra être ajouté ultérieurement pour
exclure les fichiers sensibles (secrets, clés privées) et les
fichiers temporaires.

## Exercice final

En combinant tout ce que vous avez appris dans cette partie,
rédigez un court document (10-15 lignes) à destination d'un
collègue qui rejoint la formation en cours de route. Ce document
doit lui expliquer l'approche pédagogique utilisée, présenter le
fil rouge en quelques mots, et résumer les conventions de nommage
et de rendu à suivre. Utilisez un ton professionnel mais
accessible.

### Correction exercice final {collapsible="true"}

Voici un exemple de document d'accueil :

**Bienvenue dans la formation Orchestration de conteneurs**

Cette formation suit une approche pratique en trois temps pour
chaque notion : une théorie courte (10-15 min) pour comprendre
le concept, une démonstration commentée par le formateur, puis
une mise en pratique guidée (30-45 min) où vous manipulez
vous-même.

Toutes les notions s'articulent autour d'un projet fil rouge :
une application micro-services composée d'un front React, d'une
API Node.js, d'une base PostgreSQL et d'un cache Redis. Vous
déploierez cette application d'abord sur Docker Swarm (modules
3-6), puis sur Kubernetes (modules 7-13), en ajoutant
progressivement des fonctionnalités (réplication, secrets,
monitoring, autoscaling).

Vos travaux sont à versionner dans un dépôt Git partagé, en
respectant les conventions de nommage (préfixe `filrouge-` pour
les ressources) et la structure de répertoires fournie en début
de formation. Les TP évalués sont à rendre sous forme d'un dépôt
Git avec un README décrivant l'architecture et les commandes de
déploiement.

## Conclusion de la partie

Vous savez maintenant comment cette formation est organisée : un
cycle théorie-démo-pratique pour chaque notion, un projet fil rouge
qui donne du sens à chaque apprentissage, et des conventions claires
pour travailler efficacement en groupe. Vous avez une vue d'ensemble
de l'application que vous allez déployer et de la progression que
vous allez suivre — de Swarm à Kubernetes, du simple au complexe.
Vous êtes prêt à passer à la pratique dès le prochain module avec
la mise en place de votre environnement Multipass.
