# Kubernetes : observabilité, sécurité et Helm

## Introduction

Vous avez désormais un cluster Kubernetes fonctionnel, capable de
déployer des applications, de les exposer au réseau et de persister
leurs données. Mais posez-vous cette question : si un pod consomme
toute la mémoire disponible à trois heures du matin, comment le
saurez-vous ? Si un conteneur compromis tente d'accéder à la base de
données, qui l'en empêchera ? Et lorsque votre application comporte
quinze manifestes YAML, comment les distribuer et les versionner
proprement ?

Ce module aborde trois piliers indispensables pour passer d'un
cluster « qui fonctionne » à un cluster « prêt pour la production » :
l'observabilité, la sécurité et la gestion de packages avec Helm.

**L'observabilité** consiste à comprendre ce qui se passe à
l'intérieur du cluster sans avoir à deviner. Imaginez un tableau de
bord de voiture : sans compteur de vitesse, sans jauge d'essence et
sans témoin moteur, vous conduiriez à l'aveugle. De la même manière,
un cluster sans métriques, sans logs agrégés et sans alertes est un
cluster que vous ne maîtrisez pas. Nous mettrons en place Prometheus
pour la collecte de métriques et Grafana pour leur visualisation, en
utilisant la stack kube-prometheus-stack déployée via Helm.

**La sécurité** en Kubernetes repose sur le principe du moindre
privilège. Par défaut, un pod peut faire beaucoup de choses : tourner
en tant que root, accéder au système de fichiers de l'hôte, contacter
n'importe quel autre pod. Nous apprendrons à verrouiller ces
comportements grâce au RBAC (contrôle d'accès basé sur les rôles),
aux ServiceAccounts, aux SecurityContexts et aux Pod Security
Standards.

**Helm**, enfin, est le gestionnaire de packages de Kubernetes.
Pensez-y comme à un `apt` ou un `npm` pour votre cluster : il vous
permet d'installer des applications complexes en une seule commande,
de les configurer via un fichier de valeurs et de les mettre à jour
ou de revenir en arrière facilement. En tant que développeur, Helm
transforme un ensemble de manifestes épars en un package versionné,
réutilisable et partageable.

Dans un contexte professionnel, ces trois compétences sont
systématiquement attendues dès qu'un projet dépasse le stade du
prototype. Un CDA qui sait déployer une application mais ne sait pas
la surveiller, la sécuriser ni la packager manquera de crédibilité
face à une équipe DevOps ou un client exigeant.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Déployer une stack d'observabilité complète (Prometheus + Grafana)
  sur un cluster Kubernetes à l'aide de Helm
- Consulter les logs des pods et comprendre les stratégies
  d'agrégation de logs avec Fluent Bit
- Appliquer les bonnes pratiques de sécurité Kubernetes : RBAC,
  ServiceAccount, SecurityContext et Pod Security Standards
- Créer des rôles et des liaisons de rôles pour restreindre les
  permissions d'un pod ou d'un utilisateur
- Installer, configurer et mettre à jour des applications via Helm
  en utilisant des charts existants
- Créer votre propre chart Helm pour packager l'application fil
  rouge avec des valeurs personnalisables
