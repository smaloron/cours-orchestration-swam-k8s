# Kubernetes : concepts et architecture

## Introduction

Vous avez passé les modules précédents à découvrir Docker Swarm, à
déployer des services, à gérer des réseaux overlay et à orchestrer
une application micro-services complète. Vous avez pu constater la
puissance de l'orchestration : quelques commandes suffisent pour
distribuer des conteneurs sur plusieurs machines, les redémarrer
automatiquement en cas de panne et les mettre à jour sans
interruption de service.

Mais Swarm, malgré sa simplicité, atteint ses limites dès que les
projets grandissent. Que se passe-t-il quand votre application
passe de cinq conteneurs à cinquante, puis à cinq cents ? Quand
vous devez gérer finement les droits d'accès entre équipes ? Quand
votre infrastructure s'étend sur plusieurs clouds ? Quand vous avez
besoin d'un écosystème d'outils standardisés pour le monitoring, le
déploiement continu et la sécurité ?

C'est exactement le terrain de jeu de Kubernetes.

Imaginez que vous gérez un aéroport. Docker Swarm, c'est un petit
aérodrome régional : une tour de contrôle, quelques pistes, un
fonctionnement simple et efficace pour un trafic modéré. Kubernetes,
c'est un hub international comme Roissy-Charles-de-Gaulle : des
dizaines de terminaux, des systèmes de gestion du trafic aérien
sophistiqués, des protocoles de sécurité multicouches, une capacité
à absorber des milliers de vols par jour. Plus complexe à opérer,
certes, mais conçu pour une échelle et une fiabilité bien
supérieures.

Kubernetes est aujourd'hui le standard incontournable de
l'orchestration de conteneurs. Né chez Google, porté par la Cloud
Native Computing Foundation (CNCF), il est adopté par toutes les
grandes entreprises et tous les fournisseurs cloud. Pour un
Concepteur Développeur d'Applications, comprendre Kubernetes n'est
plus une option : c'est une compétence attendue sur le marché du
travail. Que vous déployiez chez AWS, Azure, Google Cloud ou
on-premise, Kubernetes sera très probablement au coeur de
l'infrastructure.

Ce module pose les fondations. Avant de taper la moindre commande
`kubectl`, vous devez comprendre comment Kubernetes pense, comment
il est structuré et quels sont les objets avec lesquels vous allez
interagir au quotidien. Cette compréhension architecturale est la
clé pour ne pas se perdre dans la suite de la formation.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Expliquer les raisons qui ont conduit à la création de Kubernetes
  et son positionnement par rapport à Docker Swarm
- Décrire l'architecture d'un cluster Kubernetes en distinguant le
  control plane et le data plane
- Identifier le rôle de chaque composant du cluster (kube-apiserver,
  etcd, kube-scheduler, kubelet, kube-proxy)
- Définir les objets fondamentaux de Kubernetes (Pod, ReplicaSet,
  Deployment, Service, Namespace)
- Lire et écrire un manifeste YAML Kubernetes simple
- Utiliser les commandes de base de `kubectl` pour interagir avec
  un cluster
