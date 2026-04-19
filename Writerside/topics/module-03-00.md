# Docker Swarm : concepts et architecture

## Introduction

Jusqu'ici, vous avez appris à construire des images Docker, à lancer
des conteneurs, à orchestrer plusieurs services avec Docker Compose
sur une seule machine. Et cela fonctionne très bien... tant que cette
machine reste en vie. Mais que se passe-t-il le jour où votre serveur
tombe en panne un vendredi soir ? Que se passe-t-il quand votre
application connaît un pic de trafic et qu'un seul serveur ne suffit
plus à absorber la charge ? Comment déployer une nouvelle version de
votre application sans interrompre le service ?

Ces questions sont au cœur de ce que l'on appelle **l'orchestration
de conteneurs**, et Docker Swarm est la réponse intégrée à Docker
pour y faire face.

### Une analogie pour comprendre

Imaginez un restaurant. Au départ, vous avez un seul cuisinier qui
prépare tous les plats. Ça marche bien quand il y a peu de clients.
Mais un soir de forte affluence, le cuisinier est débordé. Et s'il
tombe malade, le restaurant ferme. La solution ? Embaucher une
brigade de cuisine. Vous avez maintenant un chef de cuisine qui
coordonne le travail (le **manager**) et plusieurs commis qui
exécutent les recettes (les **workers**). Si un commis est absent,
le chef redistribue ses tâches aux autres. Si la demande augmente,
on peut ajouter un commis supplémentaire.

Docker Swarm fonctionne exactement comme cette brigade de cuisine.
Il transforme un ensemble de machines Docker indépendantes en un
**cluster** coordonné, capable de répartir le travail, de résister
aux pannes et de s'adapter à la charge.

### Contexte professionnel

En tant que futur Concepteur Développeur d'Applications, vous serez
amené à déployer vos applications dans des environnements où la
disponibilité et la fiabilité sont essentielles. Docker Swarm
représente une porte d'entrée accessible vers l'orchestration : il
s'active en une seule commande, utilise les mêmes fichiers Compose
que vous connaissez déjà et ne nécessite aucun outil supplémentaire.
De nombreuses équipes l'utilisent pour des projets de taille modérée,
du prototypage rapide ou des environnements d'intégration continue.

Comprendre Swarm, c'est aussi poser les bases conceptuelles qui vous
serviront lorsque vous aborderez Kubernetes dans les modules suivants.
Les notions de cluster, de nœuds, de réplicas et d'état déclaratif
sont communes aux deux orchestrateurs.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Décrire l'architecture manager/worker de Docker Swarm et expliquer
  le rôle de chaque type de nœud
- Initialiser un cluster Swarm multi-nœuds à partir de machines
  virtuelles Multipass
- Ajouter, promouvoir, rétrograder et drainer des nœuds dans un
  cluster
- Expliquer le mécanisme de consensus Raft et son impact sur la
  tolérance aux pannes
- Distinguer le modèle impératif (`docker run`) du modèle déclaratif
  (services Swarm)
- Manipuler les commandes fondamentales de gestion du cluster :
  `swarm init`, `swarm join`, `node ls`, `node update`
