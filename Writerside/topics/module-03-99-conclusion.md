# Conclusion

Ce module vous a fait passer de la théorie à la pratique sur Docker
Swarm. Vous avez découvert l'architecture manager/worker qui
structure un cluster, compris le rôle du consensus Raft dans la
cohérence et la tolérance aux pannes, puis construit votre propre
cluster multi-nœuds sur des machines virtuelles Multipass.

Vous avez ensuite appris à administrer dynamiquement ce cluster :
promouvoir et rétrograder des nœuds, drainer un nœud pour la
maintenance sans perte de service, et organiser vos ressources
avec des labels. Enfin, le modèle déclaratif vous a montré un
changement fondamental d'approche : décrire l'état souhaité plutôt
que gérer chaque conteneur individuellement, et laisser Swarm
assurer la réconciliation permanente.

Les objectifs du module ont été couverts de la manière suivante :

- **Décrire l'architecture manager/worker** : la partie 3.1 a
  détaillé les rôles, les responsabilités et les composants internes
  de chaque type de nœud.
- **Initialiser un cluster Swarm multi-nœuds** : la partie 3.2
  vous a guidé pas à pas dans l'initialisation et la jonction
  des nœuds.
- **Gérer les nœuds** (promotion, drain, labels) : la partie 3.3
  a couvert toutes les opérations d'administration courantes.
- **Comprendre le consensus Raft** : la partie 3.1 a expliqué le
  quorum, le leader et la tolérance aux pannes.
- **Distinguer impératif et déclaratif** : la partie 3.4 a comparé
  les deux approches et démontré le self-healing.
- **Manipuler les commandes fondamentales** : chaque partie a
  introduit les commandes associées avec des exemples pratiques.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel est le quorum d'un cluster Swarm comportant
5 managers ?

A. 2
B. 5
C. 3
D. 4

**Question 2** : Que se passe-t-il quand vous drainez un nœud
Swarm ?

A. Le nœud est supprimé du cluster
B. Les tâches sont arrêtées et redistribuées, le nœud n'accepte
   plus de nouvelles tâches
C. Le nœud continue de fonctionner normalement mais ne reçoit
   plus de nouvelles tâches
D. Tous les conteneurs du cluster sont redémarrés

**Question 3** : Quelle commande permet de rejoindre un cluster
Swarm en tant que worker ?

A. `docker swarm init --role worker`
B. `docker node add --type worker`
C. `docker cluster join --worker`
D. `docker swarm join --token <TOKEN> <IP>:2377`

**Question 4** : Après avoir réactivé un nœud drainé, les tâches
qui avaient été déplacées reviennent-elles automatiquement sur ce
nœud ?

A. Oui, Swarm redistribue équitablement les tâches
B. Oui, mais uniquement après un délai de 5 minutes
C. Non, les tâches existantes restent sur leurs nœuds actuels
D. Oui, si le nœud a le label `auto-rebalance=true`

**Question 5** : Dans le modèle déclaratif de Swarm, quelle est
la hiérarchie correcte des objets, du plus abstrait au plus
concret ?

A. Conteneur → Tâche → Service
B. Tâche → Service → Conteneur
C. Service → Conteneur → Tâche
D. Service → Tâche → Conteneur

### Questions ouvertes

**Question 1** : Expliquez pourquoi il est recommandé d'utiliser un
nombre impair de managers dans un cluster Swarm. Illustrez votre
réponse avec un exemple comparant 2 managers et 3 managers.

**Question 2** : Décrivez le mécanisme de réconciliation de Docker
Swarm. Que se passe-t-il exactement quand un conteneur géré par
Swarm tombe en panne ?

**Question 3** : Votre entreprise vous demande de planifier la
maintenance d'un serveur faisant partie d'un cluster Swarm de
production. Décrivez les étapes que vous suivriez pour retirer
temporairement ce serveur sans impacter les utilisateurs.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

Le quorum se calcule avec la formule `(N / 2) + 1`. Pour 5
managers : `(5 / 2) + 1 = 3,5`, arrondi à 3. Il faut donc 3
managers d'accord pour valider une modification. Cette
configuration tolère la perte de 2 managers.

#### Réponse 2 : **B**

Le drain arrête toutes les tâches en cours sur le nœud et les
redistribue sur les nœuds restants. Le nœud est ensuite marqué
comme indisponible. La réponse C décrit le mode `Pause`, qui est
différent du drain.

#### Réponse 3 : **D**

La commande `docker swarm join` avec le token worker et l'adresse
du manager est la seule manière de rejoindre un cluster en tant que
worker. Le token est généré lors de l'initialisation du cluster ou
récupérable avec `docker swarm join-token worker`.

#### Réponse 4 : **C**

Swarm ne déplace pas les tâches qui fonctionnent correctement.
Les conteneurs redistribués restent sur leurs nouveaux nœuds. Le
nœud réactivé recevra des tâches lors de futurs événements
(nouveau service, scaling, mise à jour). On peut forcer une
redistribution avec `docker service update --force`.

#### Réponse 5 : **D**

La hiérarchie est : Service (état désiré) → Tâche (unité de
travail assignée à un nœud) → Conteneur (instance concrète).
Le service définit l'intention, la tâche est l'assignation et
le conteneur est l'exécution réelle.

### Réponses aux questions ouvertes

#### Réponse 1

Le consensus Raft nécessite un quorum, soit une majorité de
managers, pour valider les modifications du cluster. Avec un
nombre pair de managers, on n'améliore pas la tolérance aux pannes
par rapport au nombre impair immédiatement inférieur.

Avec 2 managers, le quorum est de 2. Si un seul tombe, le quorum
est perdu : aucune modification n'est possible. Avec 3 managers,
le quorum est de 2. Si un tombe, il en reste 2, le quorum est
maintenu. On passe donc de zéro panne tolérée à une panne tolérée
simplement en ajoutant un manager.

Utiliser un nombre impair optimise le rapport entre le nombre de
managers déployés et la tolérance aux pannes obtenue.

#### Réponse 2

La réconciliation est le processus continu par lequel Swarm compare
l'état désiré (défini par les services) avec l'état réel du cluster.

Quand un conteneur tombe en panne, le nœud worker signale l'échec
au manager. L'orchestrateur du manager détecte que l'état réel
(N-1 réplicas) diffère de l'état désiré (N réplicas). Il crée une
nouvelle tâche pour combler l'écart. Le scheduler assigne cette
tâche à un nœud disponible ayant les ressources nécessaires. Le
worker ciblé télécharge l'image si nécessaire et démarre un nouveau
conteneur. L'ancienne tâche est conservée dans l'historique avec
le statut `Failed`.

#### Réponse 3

La procédure de maintenance sécurisée comporte plusieurs étapes.

D'abord, vérifier que le cluster dispose de suffisamment de
capacité pour absorber les tâches du nœud à retirer. Ensuite,
drainer le nœud avec `docker node update --availability drain
<nœud>`. Cette commande redistribue gracieusement les tâches vers
les autres nœuds. Puis vérifier avec `docker service ps` que toutes
les tâches ont bien été redistribuées et sont en état `Running`.

Effectuer la maintenance (mise à jour système, remplacement
matériel, etc.). Après la maintenance, réactiver le nœud avec
`docker node update --availability active <nœud>`. Optionnellement,
forcer une redistribution avec `docker service update --force` sur
les services concernés pour rééquilibrer la charge.

Si le nœud est un manager, il faut vérifier que le quorum sera
maintenu pendant la maintenance.

## Conclusion du module

### Ce que vous avez appris

Ce module vous a donné les fondations de Docker Swarm. Vous
maîtrisez désormais l'architecture à deux rôles (manager et worker)
et comprenez comment le protocole Raft assure la cohérence du
cluster. Vous êtes capable de construire un cluster multi-nœuds
depuis zéro, de le configurer avec des labels et de le gérer
dynamiquement avec les opérations de promotion, rétrogradation et
drain. Le modèle déclaratif et le mécanisme de réconciliation
n'ont plus de secret pour vous.

Ces compétences correspondent aux attentes du référentiel CDA en
matière de déploiement et d'administration d'infrastructures
conteneurisées. Vous savez maintenant expliquer pourquoi
l'orchestration est nécessaire et comment Swarm y répond.

### Aller plus loin

Pour approfondir les concepts vus dans ce module, vous pouvez
explorer la documentation officielle de Docker Swarm, notamment les
sections sur les stratégies de placement avancées et la gestion des
certificats TLS. Le projet open-source Swarmpit offre une interface
web pour visualiser et administrer un cluster Swarm. Vous pouvez
également vous entraîner avec les labs interactifs disponibles sur
Play with Docker (labs.play-with-docker.com).

### Conseils pour la pratique professionnelle

En situation réelle, documentez systématiquement l'architecture de
vos clusters : adresses IP, rôles, labels, tokens (stockés de
manière sécurisée). Adoptez une convention de nommage cohérente dès
le début du projet. Automatisez la création du cluster avec des
scripts cloud-init et des scripts shell versionnés dans Git.
Testez régulièrement la résilience de votre cluster en simulant
des pannes, avant qu'elles ne surviennent réellement en production.

### Ressources complémentaires

- Documentation officielle Docker Swarm :
  https://docs.docker.com/engine/swarm/
- Tutoriel interactif Play with Docker :
  https://labs.play-with-docker.com/
- Article de référence sur l'algorithme Raft :
  https://raft.github.io/
- Visualisation interactive du consensus Raft :
  https://thesecretlivesofdata.com/raft/
- Swarmpit, interface web pour Swarm :
  https://swarmpit.io/

### Mot de fin

Vous avez posé les fondations de l'orchestration avec Docker Swarm.
Le cluster que vous avez construit dans ce module est la base sur
laquelle vous allez déployer de véritables services dans le module
suivant. Vous y découvrirez la création de services, le scaling, les
rolling updates et les stacks Compose. Chaque module s'appuie sur
le précédent, et vous progressez à grands pas vers la maîtrise
complète de l'orchestration de conteneurs.
