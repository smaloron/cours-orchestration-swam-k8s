# Kubernetes : workloads et déploiements avancés

## Introduction

Jusqu'à présent, vous avez déployé des applications sur Kubernetes
en utilisant principalement des Deployments et des Pods. C'est un
excellent point de départ, mais dans la réalité professionnelle, les
besoins sont bien plus variés. Certaines applications doivent
tourner sur chaque nœud du cluster, d'autres nécessitent une
identité réseau stable et un stockage persistant ordonné, d'autres
encore ne doivent s'exécuter qu'une seule fois ou à intervalles
réguliers. Comment répondre à toute cette diversité avec un seul
type de ressource ?

Imaginez un hôpital. Tous les professionnels de santé portent une
blouse blanche, mais leurs rôles sont radicalement différents :
le médecin urgentiste intervient ponctuellement sur des cas
critiques, l'infirmier de nuit assure une présence continue sur
chaque étage, le radiologue traite des examens un par un dans un
ordre précis, et le laborantin lance des analyses programmées
chaque matin à heure fixe. De la même manière, Kubernetes propose
des types de workloads spécialisés — DaemonSet, StatefulSet, Job,
CronJob — chacun conçu pour un schéma d'exécution particulier.

Mais déployer la bonne ressource ne suffit pas. Il faut aussi
maîtriser la façon dont les nouvelles versions arrivent en
production. Un déploiement mal contrôlé peut provoquer une
interruption de service, exposer des bugs à tous les utilisateurs
d'un coup, ou rendre un rollback impossible. Les stratégies de
déploiement — rolling update, blue/green, canary — sont les filets
de sécurité qui vous permettent de livrer en confiance.

Enfin, deux problématiques transversales complètent le tableau :
comment Kubernetes sait-il qu'un conteneur est réellement prêt à
recevoir du trafic, et pas simplement démarré ? C'est le rôle des
probes. Et comment adapter automatiquement le nombre de réplicas
à la charge réelle ? C'est la promesse de l'autoscaling.

Dans un contexte professionnel de Concepteur Développeur
d'Applications, ces compétences sont incontournables. Lors d'un
entretien technique ou d'une mise en situation, on attend de vous
que vous sachiez choisir le bon type de workload, configurer une
stratégie de déploiement adaptée et mettre en place des probes
pertinentes. Ce module vous donne toutes les clés pour y parvenir.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Choisir le type de workload Kubernetes adapté à chaque besoin
  applicatif (DaemonSet, StatefulSet, Job, CronJob)
- Configurer et comparer les stratégies de déploiement (rolling
  update, recreate, blue/green, canary)
- Implémenter les trois types de probes (liveness, readiness,
  startup) pour garantir la fiabilité des services
- Mettre en place un HorizontalPodAutoscaler pour adapter
  automatiquement le nombre de réplicas à la charge
- Combiner ces mécanismes dans un déploiement réaliste de
  l'application fil rouge
