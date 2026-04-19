# Docker Swarm : monitoring, maintenance et projet fil rouge

## Introduction

Vous avez construit votre cluster Swarm, déployé vos services,
configuré vos réseaux overlay et sécurisé vos secrets. Votre
application tourne, les conteneurs répondent, tout semble
fonctionner. Mais une question essentielle se pose : comment
savez-vous que tout va bien ? Et surtout, comment serez-vous
averti quand quelque chose ira mal ?

Imaginez que vous gérez un restaurant. Vous avez engagé des
cuisiniers, mis en place une carte, ouvert les portes aux clients.
Mais si personne ne surveille la salle, personne ne remarquera
que la chambre froide est tombée en panne, qu'un cuisinier est
absent, ou que les clients attendent trop longtemps. Dans un
restaurant bien géré, il y a un responsable de salle qui observe,
anticipe les problèmes et intervient avant que la situation ne
dégénère. Le monitoring d'un cluster joue exactement ce rôle :
il observe, alerte et vous donne les informations nécessaires
pour prendre les bonnes décisions.

En production, un cluster sans monitoring est un cluster aveugle.
Vous ne saurez pas si un service consomme trop de mémoire, si un
noeud est surchargé, ou si un conteneur redémarre en boucle.
Les incidents passeront inaperçus jusqu'à ce qu'un utilisateur
vous signale que l'application ne répond plus. À ce stade, il est
souvent trop tard pour réagir sereinement.

Ce module aborde trois dimensions complémentaires et
indispensables pour tout développeur qui déploie en production.
D'abord, le monitoring : vous apprendrez à déployer une stack
d'observabilité complète avec Portainer, Prometheus et Grafana
pour visualiser en temps réel l'état de votre cluster et de vos
applications. Ensuite, la haute disponibilité : vous simulerez
des pannes réelles (perte d'un worker, perte du manager leader)
et observerez comment Swarm réagit et se répare tout seul. Enfin,
la maintenance : vous maîtriserez les procédures pour mettre à
jour votre infrastructure sans interruption de service, nettoyer
les ressources inutilisées et sauvegarder l'état de votre cluster.

Ce module se conclut par le projet fil rouge Swarm, une mise en
situation complète où vous déploierez l'intégralité de votre
application micro-services en conditions proches de la production.
Ce projet constitue une évaluation formative qui vous permettra
de mesurer concrètement votre maîtrise de Docker Swarm avant
d'aborder Kubernetes dans la suite de la formation.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Déployer une stack de monitoring complète (Portainer, Prometheus,
  Grafana) sur un cluster Docker Swarm
- Visualiser les métriques du cluster et des conteneurs à travers
  des dashboards préconfigurés
- Simuler des scénarios de panne (perte de worker, perte de leader)
  et observer les mécanismes de self-healing de Swarm
- Appliquer les procédures de maintenance sans interruption de
  service (drain, mise à jour, nettoyage)
- Sauvegarder et restaurer l'état d'un cluster Swarm
- Déployer une application micro-services complète en production
  simulée avec toutes les bonnes pratiques vues dans les modules
  précédents
