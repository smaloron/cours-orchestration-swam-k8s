# Kubernetes local avec Docker Desktop

## Introduction

Vous avez passé plusieurs jours à orchestrer des conteneurs avec
Docker Swarm. Vous avez découvert la puissance d'un cluster, le
plaisir de voir vos services se redistribuer automatiquement après
une panne, et la satisfaction de déployer une application complète
en une seule commande. Mais vous avez aussi ressenti les limites :
un écosystème restreint, des options de configuration parfois
frustrantes, et une communauté qui se tourne massivement vers un
autre outil. Cet outil, c'est Kubernetes.

Kubernetes — souvent abrégé **K8s** (le "8" remplace les huit
lettres entre le "K" et le "s") — est devenu le standard de facto
de l'orchestration de conteneurs. Né chez Google, inspiré de leur
système interne Borg qui gère des milliards de conteneurs chaque
semaine, Kubernetes a été offert à la communauté open source en
2014 via la Cloud Native Computing Foundation (CNCF). Depuis, il
est adopté par toutes les grandes entreprises du cloud : AWS (EKS),
Google Cloud (GKE), Azure (AKS), OVH, Scaleway... La question
n'est plus "faut-il apprendre Kubernetes ?" mais "par où
commencer ?".

Et c'est justement là que réside le défi. Kubernetes a la
réputation d'être complexe. Son architecture distribuée, ses
dizaines de types d'objets, ses fichiers YAML parfois verbeux
peuvent intimider. Mais rassurez-vous : comme pour tout outil
puissant, la clé est de commencer simplement et de progresser
étape par étape.

### Une analogie pour comprendre la transition

Imaginez que vous avez appris à piloter un petit avion de
tourisme — c'est Docker Swarm. Les commandes sont intuitives,
le tableau de bord est épuré, et vous pouvez décoller rapidement.
Maintenant, vous passez aux commandes d'un avion de ligne — c'est
Kubernetes. Le cockpit est impressionnant : des dizaines de cadrans,
des systèmes redondants, des procédures plus strictes. Mais une
fois que vous comprenez la logique, vous réalisez que chaque bouton
a sa raison d'être, et que cette complexité vous offre une
puissance et une sécurité incomparables.

Dans ce module, nous allons commencer par le plus simple : un
cluster Kubernetes local, directement intégré à Docker Desktop.
Pas de VM à créer, pas de réseau à configurer, pas de certificats
à gérer. Un simple clic et votre cluster est prêt. C'est
l'équivalent du simulateur de vol avant de prendre les commandes
du vrai avion.

### Contexte professionnel

En tant que Concepteur Développeur d'Applications, vous serez
amené à travailler avec Kubernetes dans la majorité des entreprises
qui adoptent une architecture microservices. Même si vous ne gérez
pas l'infrastructure en production (c'est souvent le rôle des
DevOps ou SRE), vous devez comprendre comment vos applications
sont déployées, comment elles communiquent, et comment elles
sont exposées aux utilisateurs. Le cluster local Docker Desktop
est votre terrain d'entraînement quotidien : c'est là que vous
testerez vos manifestes avant de les pousser vers un environnement
de staging ou de production.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Activer et vérifier le cluster Kubernetes intégré à Docker
  Desktop, et naviguer entre les contextes kubectl
- Écrire un manifeste YAML pour déployer un Pod, l'inspecter,
  consulter ses logs et y accéder via le port-forwarding
- Créer un Deployment avec plusieurs réplicas, effectuer un
  rolling update d'image et un rollback en cas de problème
- Exposer vos applications via des Services de type ClusterIP
  et NodePort, et comprendre le DNS interne du cluster
- Organiser vos ressources dans des Namespaces et appliquer des
  quotas de ressources pour contrôler la consommation
