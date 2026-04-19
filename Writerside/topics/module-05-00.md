# Docker Swarm : réseau, volumes et sécurité

## Introduction

Vous avez appris à créer un cluster Swarm, à déployer des services et à les orchestrer avec des stacks Compose. Vos conteneurs tournent, vos réplicas se répartissent sur les nœuds, les rolling updates fonctionnent. Tout semble en ordre. Mais posez-vous cette question : que se passe-t-il quand votre service frontend doit communiquer avec votre API, alors que les deux tournent sur des nœuds différents ? Où sont stockées les données de votre base PostgreSQL quand le conteneur qui l'héberge est détruit puis recréé sur un autre nœud ? Et comment protégez-vous le mot de passe de cette base de données pour qu'il ne traîne pas en clair dans un fichier Compose versionné sur Git ?

Ces trois questions — le réseau, le stockage et la sécurité des données sensibles — sont les piliers qui séparent un déploiement de démonstration d'un déploiement prêt pour la production. Sans eux, votre cluster Swarm reste une belle mécanique qui tourne à vide.

Prenons une analogie simple. Imaginez que vous gérez une chaîne de restaurants. L'orchestration (module précédent) vous a permis d'ouvrir plusieurs établissements et de répartir le personnel. Mais il vous manque encore trois choses essentielles. Premièrement, un **système de communication interne** pour que la cuisine d'un restaurant puisse passer commande au fournisseur central sans connaître son adresse physique exacte — c'est le réseau overlay. Deuxièmement, un **entrepôt partagé** où stocker les ingrédients de manière pérenne, même si un restaurant ferme temporairement pour travaux — ce sont les volumes persistants. Troisièmement, un **coffre-fort** pour les recettes secrètes et les codes d'accès aux fournisseurs, accessible uniquement par le personnel autorisé — ce sont les secrets Docker.

Dans le monde professionnel, ces problématiques sont omniprésentes. Un Concepteur Développeur d'Applications qui déploie une architecture micro-services doit garantir que les services communiquent de manière fiable et sécurisée, que les données persistent au-delà du cycle de vie des conteneurs, et que les informations sensibles ne sont jamais exposées. Ce module vous donne les outils concrets pour répondre à ces exigences avec Docker Swarm.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Créer et configurer des réseaux overlay pour permettre la communication sécurisée entre services répartis sur plusieurs nœuds
- Expliquer le fonctionnement du routage mesh (ingress) et configurer la publication de ports dans un cluster Swarm
- Mettre en place un stockage persistant partagé avec NFS pour garantir la survie des données au-delà du cycle de vie des conteneurs
- Gérer les données sensibles (mots de passe, clés API, certificats) avec les secrets Docker
- Externaliser la configuration applicative avec les configs Docker
- Déployer une application micro-services complète intégrant réseau dédié, stockage persistant et secrets
