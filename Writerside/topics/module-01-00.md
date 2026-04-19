# Fondamentaux de l'orchestration

## Introduction

Vous savez construire une image Docker, lancer un conteneur, monter
un volume et relier plusieurs services avec Docker Compose. Sur votre
poste de développement, tout fonctionne parfaitement. Mais que se
passe-t-il le jour où votre application doit servir des milliers
d'utilisateurs simultanés, rester disponible 24 heures sur 24, et
continuer à fonctionner même lorsqu'un serveur tombe en panne ?

Imaginez un restaurant qui ne dispose que d'un seul cuisinier.
Tant que le nombre de clients est faible, tout va bien : les plats
sortent à temps, le service est fluide. Mais un soir de forte
affluence, le cuisinier est débordé. Si en plus il tombe malade,
le restaurant ferme. La solution ? Recruter plusieurs cuisiniers,
les répartir entre différents postes (entrées, plats, desserts),
prévoir des remplaçants, et nommer un chef qui coordonne l'ensemble.
C'est exactement ce que fait un orchestrateur de conteneurs : il
coordonne des dizaines, voire des centaines de conteneurs répartis
sur plusieurs machines, s'assure que chacun fait son travail, et
remplace automatiquement ceux qui tombent en panne.

Dans le monde professionnel, le déploiement mono-hôte — un seul
serveur qui fait tourner tous vos conteneurs — atteint très vite
ses limites. Les entreprises ont besoin de scalabilité (absorber
la montée en charge), de haute disponibilité (ne jamais interrompre
le service) et de tolérance aux pannes (survivre à la perte d'un
serveur). L'orchestration de conteneurs répond à ces trois exigences
fondamentales, et c'est une compétence incontournable pour tout
Concepteur Développeur d'Applications qui ambitionne de travailler
sur des projets de production.

Ce premier module pose les bases théoriques indispensables avant de
passer à la pratique. Vous y découvrirez ce qu'est l'orchestration,
pourquoi elle existe, quels problèmes elle résout, et comment se
positionnent les deux outils que vous allez maîtriser au cours de
cette formation : Docker Swarm et Kubernetes.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Expliquer pourquoi le déploiement mono-hôte est insuffisant en
  production et identifier les problèmes qu'il pose
- Définir les quatre responsabilités fondamentales d'un orchestrateur
  (scheduling, scaling, self-healing, service discovery)
- Distinguer Docker Swarm et Kubernetes en termes de complexité, de
  cas d'usage et d'écosystème
- Utiliser le vocabulaire standard de l'orchestration (noeud, cluster,
  service, tâche, réplica, état déclaratif)
- Choisir l'orchestrateur adapté à un contexte projet donné en
  argumentant votre décision
