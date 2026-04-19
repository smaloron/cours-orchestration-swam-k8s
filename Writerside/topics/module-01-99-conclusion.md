# Conclusion

Ce premier module vous a permis de poser les fondations théoriques
de l'orchestration de conteneurs. Vous êtes parti d'un constat
simple — un seul serveur ne suffit pas en production — pour
découvrir tout un écosystème d'outils et de concepts qui répondent
aux exigences de scalabilité, de haute disponibilité et de
tolérance aux pannes.

Dans la première partie, vous avez identifié les limites du
déploiement mono-hôte et compris les quatre responsabilités
fondamentales d'un orchestrateur : scheduling, scaling,
self-healing et service discovery (objectifs 1 et 2 du module).
Vous maîtrisez le vocabulaire essentiel — noeud, cluster, service,
tâche, réplica, état déclaratif — que vous utiliserez
quotidiennement dans les modules suivants (objectif 4).

Dans la deuxième partie, vous avez comparé Docker Swarm et
Kubernetes, en passant par Nomad, ECS et OpenShift, et vous avez
acquis une grille de critères pour recommander le bon outil selon
le contexte projet (objectifs 3 et 5).

Dans la troisième partie, vous avez pris connaissance de l'approche
pédagogique, du projet fil rouge qui structure la formation, et des
conventions de travail à respecter.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle est la principale limite d'un déploiement
mono-hôte en production ?

A. L'impossibilité d'utiliser Docker Compose
B. L'absence de scalabilité horizontale, de haute disponibilité
et de tolérance aux pannes
C. Le coût élevé du serveur
D. L'impossibilité d'utiliser des volumes

**Question 2** : Parmi les responsabilités suivantes, laquelle
permet à un orchestrateur de relancer automatiquement un conteneur
qui a planté ?

A. Le scheduling
B. Le scaling
C. Le service discovery
D. Le self-healing

**Question 3** : Docker Swarm est particulièrement adapté dans quel
contexte ?

A. Applications d'entreprise avec plus de 50 micro-services
B. Petits projets avec une équipe réduite et sans DevOps dédié
C. Déploiements multi-cloud nécessitant du RBAC avancé
D. Plateformes nécessitant de l'autoscaling automatique

**Question 4** : Quel composant du control plane Kubernetes stocke
l'état du cluster de manière distribuée ?

A. kube-scheduler
B. kubelet
C. etcd
D. kube-proxy

**Question 5** : Quelle affirmation distingue correctement l'état
déclaratif de l'état impératif ?

A. L'état déclaratif est plus rapide que l'état impératif
B. L'état impératif décrit le résultat souhaité, l'état déclaratif
les étapes pour y parvenir
C. L'état déclaratif décrit le résultat souhaité et laisse
l'orchestrateur déterminer les actions nécessaires
D. L'état déclaratif ne fonctionne qu'avec Kubernetes

### Questions ouvertes

**Question 1** : Expliquez en quelques phrases la différence entre
scaling vertical et scaling horizontal, et pourquoi le scaling
horizontal nécessite un orchestrateur.

**Question 2** : Un client vous demande de choisir entre Docker
Swarm et Kubernetes pour une application de 3 services déployée
sur 2 serveurs par une équipe de 4 développeurs. Quelle serait
votre recommandation et pourquoi ?

**Question 3** : Décrivez le rôle du service discovery dans un
cluster orchestré et expliquez pourquoi il serait problématique
d'utiliser des adresses IP fixes pour la communication entre
services.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

Le déploiement mono-hôte crée un point de défaillance unique (pas
de haute disponibilité), ne permet pas de répartir la charge sur
plusieurs machines (pas de scalabilité horizontale), et ne peut pas
relancer automatiquement un service en panne sur un autre serveur
(pas de tolérance aux pannes). Les options A et D sont fausses car
Docker Compose et les volumes fonctionnent en mono-hôte.

#### Réponse 2 : **D**

Le self-healing est la capacité de l'orchestrateur à détecter la
panne d'un conteneur et à en relancer un automatiquement pour
maintenir l'état désiré. Le scheduling concerne le placement
initial des conteneurs, le scaling l'ajustement du nombre de
réplicas, et le service discovery la localisation des services.

#### Réponse 3 : **B**

Docker Swarm est conçu pour la simplicité : installation en une
commande, pas de composant externe, courbe d'apprentissage douce.
Il est idéal pour les petites équipes et les projets de taille
modeste. Les options A, C et D décrivent des besoins qui
correspondent davantage à Kubernetes.

#### Réponse 4 : **C**

etcd est la base de données clé-valeur distribuée qui stocke
l'intégralité de l'état du cluster Kubernetes (configurations,
secrets, état des déploiements). Le kube-scheduler s'occupe du
placement des pods, kubelet est l'agent sur chaque worker, et
kube-proxy gère les règles réseau.

#### Réponse 5 : **C**

L'approche déclarative consiste à décrire l'état final souhaité
(par exemple "je veux 3 réplicas de mon API") et à laisser
l'orchestrateur déterminer les actions nécessaires pour atteindre
cet état. L'approche impérative, à l'inverse, consiste à donner
des ordres séquentiels ("lance un conteneur ici, un autre là").
L'option B inverse les deux définitions.

### Réponses aux questions ouvertes

#### Réponse 1

Le scaling vertical consiste à augmenter les ressources (CPU, RAM)
d'une machine existante : on rend le serveur plus puissant. Le
scaling horizontal consiste à ajouter des machines supplémentaires
au parc et à répartir la charge entre elles.

Le scaling horizontal nécessite un orchestrateur car il faut un
mécanisme pour distribuer les conteneurs sur plusieurs machines,
équilibrer le trafic entre les réplicas, et gérer la défaillance
d'un noeud. Sans orchestrateur, il faudrait gérer manuellement le
placement, la surveillance et le remplacement de chaque conteneur
sur chaque machine.

#### Réponse 2

Pour une application de 3 services sur 2 serveurs avec 4
développeurs, Docker Swarm est recommandé. La taille du projet est
modeste (bien en dessous de la dizaine de services où Kubernetes
commence à se justifier), l'équipe est petite et probablement sans
compétences DevOps dédiées, et l'infrastructure est limitée à
2 serveurs — ce qui ne justifie pas le surcoût d'un control plane
Kubernetes.

Swarm permettra de bénéficier de la réplication, du self-healing
et du rolling update avec un apprentissage de quelques heures
seulement, contre plusieurs semaines pour Kubernetes.

#### Réponse 3

Le service discovery permet aux conteneurs de localiser les autres
services du cluster par leur nom plutôt que par adresse IP. Quand
l'API a besoin de contacter PostgreSQL, elle utilise le nom
`filrouge-db` et l'orchestrateur résout ce nom vers l'adresse IP
du conteneur concerné.

Utiliser des adresses IP fixes serait problématique car les
conteneurs sont éphémères : ils peuvent être recréés, déplacés
sur un autre noeud, ou répliqués. À chaque recréation, le conteneur
peut recevoir une nouvelle adresse IP. Si les services utilisent
des IP codées en dur, chaque changement casse la communication.
Le service discovery abstrait cette complexité en offrant un nom
stable qui pointe toujours vers le bon conteneur.

## Conclusion du module

### Ce que vous avez appris

Au cours de ce module, vous avez acquis les bases théoriques
indispensables pour aborder l'orchestration de conteneurs. Vous
comprenez pourquoi le déploiement mono-hôte est insuffisant en
production et quels problèmes l'orchestration résout. Vous savez
définir les quatre piliers d'un orchestrateur (scheduling, scaling,
self-healing, service discovery) et utiliser le vocabulaire standard
du domaine.

Vous avez comparé Docker Swarm et Kubernetes sur des critères
concrets et vous êtes capable de recommander l'un ou l'autre en
fonction du contexte d'un projet. Vous connaissez l'existence
d'alternatives comme Nomad, ECS et OpenShift, et vous savez les
positionner dans le paysage.

Enfin, vous avez pris connaissance de l'organisation de la
formation, du projet fil rouge qui vous accompagnera pendant 10
jours, et des conventions de travail à respecter.

### Aller plus loin

Pour approfondir les concepts abordés dans ce module, vous pouvez
consulter les ressources suivantes : la documentation officielle de
Docker Swarm sur docs.docker.com, la documentation Kubernetes sur
kubernetes.io, et le rapport annuel de la CNCF sur l'adoption des
technologies cloud-native. Le site Killercoda propose des exercices
interactifs pour pratiquer Kubernetes dans un environnement en
ligne, sans installation.

### Conseils pour la pratique professionnelle

Ne tombez pas dans le piège du "tout Kubernetes". En entreprise, le
bon outil est celui qui correspond au besoin, pas celui qui est le
plus populaire. Pour de nombreux projets, Docker Compose ou Swarm
sont largement suffisants et bien moins coûteux à maintenir.
Apprenez les deux approches, comprenez leurs forces et leurs
limites, et vous serez en mesure de faire des recommandations
éclairées à votre équipe.

### Ressources complémentaires

- Documentation Docker Swarm :
  https://docs.docker.com/engine/swarm/
- Documentation Kubernetes :
  https://kubernetes.io/docs/home/
- CNCF Cloud Native Landscape :
  https://landscape.cncf.io/
- Exercices interactifs Killercoda :
  https://killercoda.com/playgrounds
- Kubernetes The Hard Way (Kelsey Hightower) :
  https://github.com/kelseyhightower/kubernetes-the-hard-way

### Mot de fin

Vous venez de poser les fondations sur lesquelles tout le reste de
la formation va se construire. Les concepts que vous avez assimilés
aujourd'hui — orchestration, état déclaratif, cluster, réplicas —
reviendront dans chaque module. Dès la prochaine session, vous
passerez à la pratique en installant Multipass et en préparant votre
environnement multi-noeuds. La théorie, c'est fait. Place à
l'action.
