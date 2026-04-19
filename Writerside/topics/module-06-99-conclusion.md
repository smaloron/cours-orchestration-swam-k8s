# Conclusion

Ce module a couvert les trois dimensions essentielles de
l'exploitation d'un cluster Docker Swarm en conditions
proches de la production : le monitoring, la haute
disponibilité et la maintenance.

Dans la première partie, vous avez construit une stack
d'observabilité progressive, en partant du Swarm Visualizer
pour une vue d'ensemble graphique, en passant par Portainer
pour la gestion quotidienne, jusqu'à la combinaison
cAdvisor + Prometheus + Grafana pour les métriques détaillées
avec historique et dashboards.

Dans la deuxième partie, vous avez exploré les mécanismes
de résilience de Swarm en simulant trois scénarios de panne :
la perte d'un worker (gérée automatiquement par le
re-scheduling), la perte du manager leader (gérée par
l'élection Raft), et la perte de quorum (nécessitant une
intervention manuelle avec `--force-new-cluster`).

Dans la troisième partie, vous avez maîtrisé les procédures
de maintenance opérationnelle : mise à jour d'un noeud sans
interruption de service via le workflow drain/update/activate,
nettoyage des ressources inutilisées, et sauvegarde de l'état
du cluster.

Enfin, le projet fil rouge vous a permis de mettre en
pratique l'ensemble des compétences Swarm acquises depuis le
module 3 : déploiement d'une application micro-services avec
réseau overlay chiffré, stockage persistant NFS, secrets,
healthchecks, rolling updates, contraintes de placement,
limites de ressources et monitoring complet.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel outil de la stack de monitoring expose
les métriques des conteneurs au format Prometheus ?

A. Grafana
B. Portainer
C. cAdvisor
D. Swarm Visualizer

**Question 2** : Dans un cluster Swarm à 5 managers, combien
de pannes de managers le cluster peut-il tolérer tout en
conservant le quorum ?

A. 1
B. 2
C. 3
D. 4

**Question 3** : Quelle est la première étape à effectuer
avant de mettre à jour Docker Engine sur un noeud de
production ?

A. Arrêter Docker avec `systemctl stop docker`
B. Supprimer tous les conteneurs du noeud
C. Drainer le noeud avec `docker node update --availability drain`
D. Sauvegarder les images Docker locales

**Question 4** : Après la perte du manager leader et
l'élection d'un nouveau leader via Raft, que se passe-t-il
quand l'ancien leader revient en ligne ?

A. Il redevient automatiquement leader
B. Il redevient follower
C. Il est exclu du cluster
D. Une nouvelle élection est déclenchée

**Question 5** : Quel répertoire faut-il sauvegarder pour
conserver l'état complet d'un cluster Swarm ?

A. `/var/lib/docker/containers`
B. `/etc/docker`
C. `/var/lib/docker/swarm`
D. `/var/lib/docker/volumes`

### Questions ouvertes

**Question 1** : Expliquez la différence entre le plan de
contrôle et le plan de données dans un cluster Swarm, et
précisez l'impact de cette séparation lors d'une perte de
quorum.

**Question 2** : Décrivez les avantages et les limites de
la commande `docker system prune -a` dans un contexte de
production. Dans quels cas cette commande pourrait-elle
poser problème ?

**Question 3** : Un collègue propose de configurer un
cluster Swarm de production avec 2 managers et 3 workers.
Expliquez-lui pourquoi cette configuration est problématique
et proposez une alternative plus robuste.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**
cAdvisor (Container Advisor) est le composant qui tourne sur
chaque noeud et collecte les métriques des conteneurs (CPU,
mémoire, réseau, I/O). Il expose ces métriques sur un
endpoint `/metrics` au format Prometheus. Grafana est l'outil
de visualisation, pas de collecte.

#### Réponse 2 : **B**
Avec 5 managers, le quorum nécessite une majorité de 3
managers disponibles. Le cluster peut donc tolérer la perte
de 2 managers (5 - 3 = 2). Avec seulement 2 managers
restants sur 5, le quorum est perdu.

#### Réponse 3 : **C**
Le drain est la première étape indispensable. Il retire le
noeud du pool de tâches actives et Swarm redistribue les
conteneurs vers les autres noeuds. Arrêter Docker directement
sans drainer causerait une interruption des services hébergés
sur ce noeud.

#### Réponse 4 : **B**
L'ancien leader redevient follower quand il rejoint le cluster.
L'élection Raft n'est déclenchée que lorsque le leader actuel
est indisponible. Le retour d'un ancien leader ne provoque pas
de nouvelle élection.

#### Réponse 5 : **C**
Le répertoire `/var/lib/docker/swarm` contient le Raft log
(l'état de toutes les décisions du cluster), les certificats
TLS et les tokens d'accès. C'est le seul répertoire nécessaire
pour restaurer l'état complet d'un cluster Swarm.

### Réponses aux questions ouvertes

#### Réponse 1

Le plan de contrôle (control plane) désigne les composants
de gestion du cluster : les managers, le consensus Raft, le
scheduler et l'API Swarm. Il est responsable de la prise de
décision : où placer les tâches, combien de réplicas
maintenir, comment router le trafic.

Le plan de données (data plane) désigne les conteneurs en
cours d'exécution et les réseaux overlay qui les relient.
Ce sont les workloads applicatifs effectifs.

Lors d'une perte de quorum, le plan de contrôle est bloqué :
aucune opération de gestion n'est possible (pas de création
de service, pas de scaling, pas de mise à jour). En revanche,
le plan de données continue de fonctionner : les conteneurs
déjà en cours d'exécution restent actifs et le routage
réseau fonctionne normalement. Cette séparation permet de
limiter l'impact d'une panne de gestion sur les utilisateurs
finaux.

#### Réponse 2

La commande `docker system prune -a` supprime tous les
conteneurs arrêtés, les réseaux non utilisés, toutes les
images non référencées par un conteneur actif, et le cache
de build.

Ses avantages sont la récupération significative d'espace
disque et le nettoyage complet des ressources obsolètes en
une seule commande.

Ses limites en production sont importantes. Premièrement,
elle supprime les images "de secours" qui ne sont pas
utilisées par un conteneur actif mais qui pourraient être
nécessaires pour un rollback rapide. Après un `prune -a`,
un rollback nécessitera de retélécharger l'image précédente,
ce qui prend du temps. Deuxièmement, elle ne distingue pas
les images intentionnellement conservées des images vraiment
obsolètes. Il est préférable d'utiliser `docker system prune`
(sans `-a`) en production, ou de cibler spécifiquement les
ressources à nettoyer.

#### Réponse 3

Un cluster à 2 managers est problématique car le quorum
nécessite la majorité, soit 2 managers sur 2. Si un seul
manager tombe en panne, le quorum est perdu et le cluster
ne peut plus prendre de décisions de gestion. Autrement dit,
2 managers ne tolèrent aucune panne, ce qui est pire qu'un
seul manager (qui tolère aussi 0 panne mais avec moins de
complexité).

La configuration recommandée pour la production est 3
managers et 2 workers, soit 5 noeuds au total. Avec 3
managers, le quorum est de 2, ce qui permet de tolérer la
perte d'un manager. Si le budget est contraint, 3 noeuds
(3 managers, tous acceptant des tâches applicatives) est un
compromis acceptable. L'essentiel est de toujours avoir un
nombre impair de managers.

## Conclusion du module

### Ce que vous avez appris

Au terme de ce module, vous maîtrisez les compétences
opérationnelles indispensables pour exploiter un cluster
Docker Swarm en production :

- Déploiement et configuration d'une stack de monitoring
  complète (Visualizer, Portainer, cAdvisor, Prometheus,
  Grafana) pour observer en temps réel l'état du cluster
  et des applications
- Compréhension des mécanismes de haute disponibilité de
  Swarm : self-healing des tâches, consensus Raft pour
  l'élection du leader, et gestion de la perte de quorum
- Maîtrise des procédures de maintenance sans interruption :
  drain/update/activate pour les mises à jour de noeuds,
  nettoyage des ressources avec `docker system prune`,
  sauvegarde et restauration de l'état du cluster
- Déploiement d'une application micro-services complète
  avec toutes les bonnes pratiques : réseau overlay chiffré,
  stockage persistant, secrets, healthchecks, rolling
  updates, contraintes de placement et monitoring

Ces compétences correspondent directement aux attendus du
référentiel CDA pour le déploiement et la maintenance
d'applications en environnement de production.

### Aller plus loin

Pour approfondir vos connaissances sur le monitoring et la
maintenance, vous pouvez explorer les alertes Prometheus avec
AlertManager pour être notifié automatiquement en cas de
problème. La centralisation des logs avec la stack ELK
(Elasticsearch, Logstash, Kibana) ou son alternative plus
légère EFK (Elasticsearch, Fluent Bit, Kibana) est également
un sujet pertinent. Enfin, les outils d'Infrastructure as
Code comme Ansible ou Terraform permettent d'automatiser
entièrement le provisionnement et la configuration de vos
clusters.

### Conseils pour la pratique professionnelle

Documentez systématiquement vos procédures de maintenance
et de récupération de panne. Un run-book (cahier de
procédures) à jour est votre meilleur allié en situation de
crise. Testez régulièrement vos sauvegardes : une sauvegarde
que vous n'avez jamais restaurée n'est pas une sauvegarde
fiable. Enfin, automatisez tout ce qui peut l'être : les
tâches manuelles répétitives sont source d'erreurs humaines.
Un script de maintenance bien écrit est plus fiable qu'une
checklist manuelle.

### Ressources complémentaires

- Documentation officielle Docker Swarm :
  https://docs.docker.com/engine/swarm/
- Documentation Prometheus :
  https://prometheus.io/docs/
- Documentation Grafana :
  https://grafana.com/docs/
- Documentation Portainer :
  https://docs.portainer.io/
- Tutoriel "Monitoring Docker Swarm with Prometheus" sur
  le blog Prometheus
- Cours "Docker Swarm Mastery" par Bret Fisher (Udemy)

### Mot de fin

Vous avez parcouru un chemin considérable depuis le premier
conteneur Docker. Vous savez désormais non seulement déployer
des applications orchestrées, mais aussi les surveiller, les
maintenir et les protéger contre les pannes. Ces compétences
font de vous un développeur capable de porter ses applications
jusqu'en production, une qualité de plus en plus recherchée
dans l'industrie. Le prochain module vous ouvrira les portes
de Kubernetes : vous y retrouverez beaucoup de concepts
familiers, mais dans un écosystème plus vaste et plus puissant.
