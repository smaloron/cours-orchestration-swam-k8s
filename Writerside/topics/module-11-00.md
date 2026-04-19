# Kubernetes : réseau, stockage et configuration

## Introduction

Vous avez déployé vos premiers workloads sur Kubernetes, configuré
des Deployments, mis en place de l'autoscaling et des probes de
santé. Vos applications tournent, vos pods communiquent... mais
avez-vous remarqué que tout repose encore sur des configurations
par défaut ? Le réseau est grand ouvert, les données disparaissent
quand un pod redémarre, et les mots de passe de base de données
traînent en dur dans vos manifestes YAML. En production, ce serait
une catastrophe.

Ce module aborde trois piliers fondamentaux que tout développeur
doit maîtriser avant de prétendre déployer une application
Kubernetes en conditions réelles : le réseau avancé, le stockage
persistant et la gestion externalisée de la configuration.

Imaginez un immeuble de bureaux. Jusqu'ici, vous avez appris à
installer des bureaux dans les étages (les pods) et à vous assurer
que les employés arrivent bien au travail (les Deployments). Mais
un immeuble fonctionnel, c'est bien plus que cela. Il faut un
système de badges pour contrôler qui accède à quels étages (les
NetworkPolicies), des armoires sécurisées pour stocker les dossiers
importants même si un bureau est rénové (le stockage persistant),
et un coffre-fort pour les documents confidentiels plutôt que de
les laisser sur les bureaux (les Secrets). C'est exactement ce que
nous allons mettre en place dans ce module.

Dans le monde professionnel, ces compétences ne sont pas
optionnelles. Un audit de sécurité rejettera toute application dont
la base de données est accessible par n'importe quel pod du
cluster. Un client n'acceptera jamais que ses données disparaissent
au moindre redéploiement. Et un DevOps expérimenté refusera de
valider des manifestes où les credentials sont codés en dur. Ce
module vous donne les clés pour répondre à ces exigences concrètes.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Configurer un Ingress Controller et rédiger des règles de routage
  HTTP pour exposer plusieurs services derrière un point d'entrée
  unique
- Écrire des NetworkPolicies pour isoler les communications entre
  pods et sécuriser l'accès aux bases de données
- Mettre en place un stockage persistant avec PersistentVolume,
  PersistentVolumeClaim et StorageClass pour garantir la survie des
  données au-delà du cycle de vie des pods
- Externaliser la configuration applicative dans des ConfigMaps et
  protéger les données sensibles avec des Secrets Kubernetes
