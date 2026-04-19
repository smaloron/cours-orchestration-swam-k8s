# Création de services Swarm

## Introduction

Jusqu'à présent, vous avez probablement lancé des conteneurs avec `docker run`. Cette commande est parfaite pour du développement local, mais elle présente un défaut majeur en production : si le conteneur plante, personne ne le relance automatiquement. C'est comme embaucher un employé sans lui donner de contrat ni de responsable : s'il ne vient pas un matin, personne ne s'en aperçoit.

Les services Swarm changent radicalement cette approche. Au lieu de lancer un conteneur et d'espérer qu'il tourne indéfiniment, vous déclarez un objectif ("je veux 3 instances de mon API en permanence") et Swarm se charge de le maintenir. C'est le passage d'un modèle impératif ("lance ce conteneur") à un modèle déclaratif ("assure-toi que ce service tourne").

Dans cette partie, vous apprendrez à créer vos premiers services, à les inspecter et à comprendre le cycle de vie des tâches qui les composent.

### La commande `docker service create`

Avez-vous déjà commandé un plat dans un restaurant en disant simplement "je voudrais une pizza margherita" sans vous soucier de quel cuisinier la préparera ni dans quel four elle cuira ? C'est exactement ce que fait `docker service create` : vous décrivez ce que vous voulez, et Swarm s'occupe de l'exécution.

La commande `docker service create` est le point d'entrée principal pour déployer des applications sur un cluster Swarm. Contrairement à `docker run` qui lance un conteneur unique sur la machine locale, `docker service create` déclare un service que l'orchestrateur va distribuer et maintenir sur l'ensemble du cluster.

La syntaxe de base est la suivante :

```bash
docker service create \
  --name mon-service \
  --replicas 3 \
  --publish 8080:80 \
  nginx:alpine
```

Cette commande crée un service nommé `mon-service` avec trois réplicas, basé sur l'image `nginx:alpine`, et publie le port 80 du conteneur sur le port 8080 du cluster. Swarm va alors distribuer les trois tâches (réplicas) sur les nœuds disponibles du cluster en fonction de la charge et des contraintes.

Voici les options les plus courantes :

| Option | Description | Exemple |
|--------|-------------|---------|
| `--name` | Nom du service | `--name api` |
| `--replicas` | Nombre de réplicas | `--replicas 3` |
| `--publish` | Publication de port | `--publish 8080:80` |
| `--env` | Variable d'environnement | `--env NODE_ENV=production` |
| `--mount` | Montage de volume | `--mount type=volume,src=data,dst=/data` |
| `--network` | Réseau à rejoindre | `--network mon-overlay` |

Il est important de comprendre la hiérarchie des objets Swarm. Un **service** est la définition déclarative de ce que vous souhaitez exécuter. Chaque service génère une ou plusieurs **tâches** (tasks), et chaque tâche correspond à un **conteneur** qui s'exécute sur un nœud du cluster.

```mermaid
graph TD
    S[Service: api<br>replicas: 3] --> T1[Tâche api.1]
    S --> T2[Tâche api.2]
    S --> T3[Tâche api.3]
    T1 --> C1[Conteneur<br>sur worker-1]
    T2 --> C2[Conteneur<br>sur worker-2]
    T3 --> C3[Conteneur<br>sur manager-1]

    style S fill:#4a90d9,stroke:#2c5282,color:#fff
    style T1 fill:#48bb78,stroke:#276749,color:#fff
    style T2 fill:#48bb78,stroke:#276749,color:#fff
    style T3 fill:#48bb78,stroke:#276749,color:#fff
    style C1 fill:#ed8936,stroke:#c05621,color:#fff
    style C2 fill:#ed8936,stroke:#c05621,color:#fff
    style C3 fill:#ed8936,stroke:#c05621,color:#fff
```

#### Exemple pratique {id="exemple-pratique-creation"}

Créons un service Nginx accessible depuis l'extérieur du cluster. Connectez-vous à votre nœud manager et exécutez :

```bash
# Création du service avec 3 réplicas
docker service create \
  --name web \
  --replicas 3 \
  --publish 80:80 \
  nginx:alpine

# Vérification de la création
docker service ls
```

La sortie de `docker service ls` affiche l'état du service :

```
ID             NAME   MODE         REPLICAS   IMAGE          PORTS
k7x9j2m3p5q1   web   replicated   3/3        nginx:alpine   *:80->80/tcp
```

La colonne `REPLICAS` indique `3/3` : trois réplicas sont demandés et trois sont effectivement en cours d'exécution. Si vous voyez `2/3`, cela signifie qu'un réplica est encore en cours de démarrage ou a rencontré un problème.

#### Exercice 1

Créez un service nommé `hello` basé sur l'image `hashicorp/http-echo` avec 2 réplicas. Ce service doit écouter sur le port 5678 du conteneur, publié sur le port 8080 du cluster. L'image `http-echo` accepte un argument `-text` pour définir le message renvoyé : utilisez le message "Bonjour depuis Swarm".

Indice : les arguments se passent après le nom de l'image dans `docker service create`.

##### Correction exercice 1 {collapsible="true"}

Pour créer ce service, nous utilisons `docker service create` avec les options appropriées :

```bash
# Création du service hello
docker service create \
  --name hello \
  --replicas 2 \
  --publish 8080:5678 \
  hashicorp/http-echo \
  -text="Bonjour depuis Swarm"

# Vérification
docker service ls
docker service ps hello
```

Les arguments `-text="Bonjour depuis Swarm"` sont passés après le nom de l'image car ils constituent la commande du conteneur. Le port 5678 est le port interne sur lequel écoute `http-echo`, et nous le publions sur le port 8080 du cluster.

Vous pouvez tester depuis n'importe quel nœud du cluster :

```bash
curl http://localhost:8080
# Résultat : Bonjour depuis Swarm
```

### Inspection et suivi des services

Quand un médecin examine un patient, il ne se contente pas de demander "ça va ?". Il prend la tension, écoute le cœur, analyse les résultats sanguins. De la même manière, Docker Swarm offre plusieurs niveaux d'inspection pour comprendre l'état exact de vos services.

Trois commandes principales vous permettent de surveiller vos services :

**`docker service ls`** donne une vue d'ensemble de tous les services du cluster. C'est votre tableau de bord principal, celui que vous consultez en premier pour vérifier que tout va bien.

**`docker service ps <service>`** descend d'un niveau et montre les tâches individuelles du service : sur quel nœud chaque réplica tourne, depuis combien de temps, et si des tâches ont échoué par le passé.

```bash
# Liste des tâches du service web
docker service ps web
```

La sortie ressemble à :

```
ID           NAME    IMAGE         NODE      STATE     
a1b2c3d4e5   web.1   nginx:alpine  worker-1  Running   
f6g7h8i9j0   web.2   nginx:alpine  worker-2  Running   
k1l2m3n4o5   web.3   nginx:alpine  manager1  Running   
```

**`docker service inspect <service>`** fournit la description complète du service en JSON. Pour une version plus lisible, utilisez l'option `--pretty` :

```bash
# Inspection détaillée en format lisible
docker service inspect --pretty web
```

Cette commande révèle la configuration complète du service : image utilisée, ports publiés, contraintes de placement, politique de mise à jour, limites de ressources, et bien plus encore.

Enfin, **`docker service logs`** vous permet de consulter les journaux de tous les réplicas d'un service de manière centralisée :

```bash
# Logs de tous les réplicas
docker service logs web

# Logs en temps réel
docker service logs -f web

# Logs avec horodatage
docker service logs -t web
```

```mermaid
graph LR
    A["docker service ls"] -->|Vue globale| B["Tous les services"]
    C["docker service ps"] -->|Vue tâches| D["Tâches d'un service"]
    E["docker service inspect"] -->|Vue détaillée| F["Configuration complète"]
    G["docker service logs"] -->|Vue logs| H["Journaux centralisés"]

    style A fill:#4a90d9,stroke:#2c5282,color:#fff
    style C fill:#48bb78,stroke:#276749,color:#fff
    style E fill:#ed8936,stroke:#c05621,color:#fff
    style G fill:#9f7aea,stroke:#6b46c1,color:#fff
```

#### Exemple pratique {id="exemple-pratique-inspection"}

Inspectons le service `web` créé précédemment sous différents angles :

```bash
# 1. Vue globale
docker service ls

# 2. Détail des tâches
docker service ps web

# 3. Configuration complète
docker service inspect --pretty web

# 4. Logs des 10 dernières lignes
docker service logs --tail 10 web
```

Observez dans la sortie de `docker service ps` la colonne `NODE` : Swarm a réparti les réplicas sur différents nœuds pour assurer la haute disponibilité.

#### Exercice 2

Votre service `hello` créé dans l'exercice précédent tourne avec 2 réplicas. Sans regarder la correction, répondez à ces questions en utilisant uniquement les commandes d'inspection :

1. Sur quels nœuds tournent les réplicas du service `hello` ?
2. Quel est le mode de publication des ports du service ?
3. Depuis combien de temps les tâches tournent-elles ?

##### Correction exercice 2 {collapsible="true"}

Voici les commandes à utiliser pour répondre à chaque question :

```bash
# Question 1 : nœuds des réplicas
docker service ps hello
# La colonne NODE indique les nœuds

# Question 2 : mode de publication
docker service inspect --pretty hello
# Cherchez la section "Ports" qui indique
# PublishMode = ingress (routage mesh)

# Question 3 : durée d'exécution
docker service ps hello
# La colonne CURRENT STATE indique par exemple
# "Running 15 minutes ago"
```

Le mode de publication par défaut est `ingress`, ce qui signifie que le port est accessible via le routage mesh sur n'importe quel nœud du cluster, même ceux qui n'exécutent pas de réplica du service.

### Suppression de services

La suppression d'un service est une opération simple mais définitive. Contrairement à un `docker stop` qui met simplement en pause un conteneur, `docker service rm` supprime la définition du service et arrête tous les conteneurs associés.

```bash
# Suppression d'un service
docker service rm hello

# Suppression de plusieurs services
docker service rm web hello api

# Vérification
docker service ls
```

Il n'y a pas de confirmation demandée ni de corbeille : la suppression est immédiate. Tous les conteneurs associés au service sont arrêtés et supprimés. Si le service utilisait des volumes, ceux-ci ne sont pas supprimés automatiquement et restent disponibles sur les nœuds.

<warning>
La suppression d'un service est irréversible. Assurez-vous de ne pas supprimer un service de production par erreur. En environnement professionnel, utilisez des scripts de déploiement versionnés (fichiers Compose) plutôt que des commandes manuelles.
</warning>

## Exercice final

Vous travaillez sur le déploiement d'une application web simple composée de deux services :

1. Un service `frontend` basé sur `nginx:alpine` avec 2 réplicas, publié sur le port 80
2. Un service `backend` basé sur `hashicorp/http-echo` avec 3 réplicas, publié sur le port 8080, renvoyant le texte "API v1 opérationnelle"

Déployez ces deux services, puis effectuez les opérations suivantes :

- Vérifiez que les deux services tournent avec le bon nombre de réplicas
- Identifiez sur quels nœuds chaque réplica est déployé
- Consultez les logs du service `backend`
- Supprimez le service `frontend` uniquement et vérifiez que `backend` tourne toujours

### Correction exercice final {collapsible="true"}

Procédons étape par étape :

```bash
# Étape 1 : Création des services
docker service create \
  --name frontend \
  --replicas 2 \
  --publish 80:80 \
  nginx:alpine

docker service create \
  --name backend \
  --replicas 3 \
  --publish 8080:5678 \
  hashicorp/http-echo \
  -text="API v1 opérationnelle"

# Étape 2 : Vérification des réplicas
docker service ls
# Attendez que REPLICAS affiche 2/2 et 3/3

# Étape 3 : Identification des nœuds
docker service ps frontend
docker service ps backend

# Étape 4 : Consultation des logs
docker service logs backend

# Étape 5 : Suppression de frontend
docker service rm frontend

# Étape 6 : Vérification
docker service ls
# Seul backend doit apparaître avec 3/3 réplicas
```

Notez que la suppression du service `frontend` n'affecte en rien le service `backend`. Chaque service est indépendant, même s'ils publient des ports différents sur le même cluster. Vous pouvez vérifier que le backend répond toujours :

```bash
curl http://localhost:8080
# Résultat : API v1 opérationnelle
```

## Conclusion de la partie

Vous savez désormais créer des services Swarm avec `docker service create`, les inspecter sous différents angles avec `ls`, `ps`, `inspect` et `logs`, et les supprimer proprement. Le passage du modèle impératif (`docker run`) au modèle déclaratif (services) est une évolution fondamentale : vous ne gérez plus des conteneurs individuels, mais des objectifs que l'orchestrateur maintient pour vous. Dans la partie suivante, nous verrons comment ajuster dynamiquement le nombre de réplicas et mettre à jour vos services sans interruption.
