# Docker Swarm : déploiement et services

## Introduction

Vous avez un cluster Swarm opérationnel avec trois nœuds qui communiquent entre eux. Félicitations, l'infrastructure est prête. Mais un cluster vide, aussi bien configuré soit-il, ne rend aucun service à personne. C'est un peu comme avoir construit un réseau de voies ferrées sans y faire circuler de trains : l'infrastructure est impressionnante, mais personne ne va nulle part.

Dans le monde réel, la valeur d'un système distribué se mesure à sa capacité à exécuter des applications de manière fiable, à les mettre à jour sans interruption et à les adapter à la demande. C'est exactement ce que nous allons apprendre dans ce module : transformer votre cluster Swarm en une plateforme de déploiement capable de gérer des applications en production.

Pensez à la façon dont fonctionne un service de livraison de colis. Quand vous commandez un article en ligne, vous ne vous souciez pas de savoir quel livreur précis apportera votre colis, ni depuis quel entrepôt il partira. Vous définissez ce que vous voulez (un colis livré à telle adresse) et le service s'organise en interne pour honorer cette demande. Si un livreur tombe malade, un autre prend le relais. Si la demande explose avant Noël, l'entreprise recrute des intérimaires. Et quand il faut changer de fournisseur pour un produit, la transition se fait progressivement, sans interrompre les livraisons en cours.

Docker Swarm fonctionne exactement selon ce modèle. Vous déclarez l'état souhaité de votre application (quel service, combien de réplicas, quelles ressources) et l'orchestrateur se charge de concrétiser cette vision. Il distribue les tâches sur les nœuds disponibles, remplace automatiquement les conteneurs défaillants, et vous permet de mettre à jour vos applications progressivement sans temps d'arrêt.

En tant que Concepteur Développeur d'Application, vous serez amené à déployer vos applications dans des environnements de production où la disponibilité est critique. Maîtriser les services Swarm, le scaling, les mises à jour progressives et les stacks multi-services est indispensable pour garantir des déploiements fiables et professionnels. Ce module vous donnera les outils concrets pour y parvenir.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Créer, inspecter et supprimer des services Docker Swarm en ligne de commande
- Mettre à l'échelle un service en ajustant dynamiquement le nombre de réplicas
- Configurer et exécuter des mises à jour progressives (rolling updates) et des rollbacks
- Distinguer et utiliser les modes de déploiement replicated et global selon le cas d'usage
- Appliquer des contraintes et des préférences de placement pour contrôler la distribution des tâches sur les nœuds
- Déployer une application multi-services complète à l'aide d'un fichier Compose et de la commande `docker stack deploy`
