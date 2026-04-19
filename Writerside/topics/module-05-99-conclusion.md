# Conclusion

Ce module vous a fait franchir un cap décisif : passer d'un cluster Swarm fonctionnel à un cluster prêt pour des conditions proches de la production. Vous avez abordé les trois piliers qui manquaient à vos déploiements — le réseau, le stockage et la sécurité des données — et vous savez désormais les mettre en œuvre concrètement.

Dans la première partie, vous avez découvert les réseaux overlay qui permettent à vos conteneurs de communiquer de manière transparente à travers les nœuds du cluster. Vous avez appris à exploiter le service discovery DNS intégré pour résoudre les noms de services en adresses IP virtuelles, et à segmenter vos communications en créant des réseaux overlay dédiés par couche applicative.

La deuxième partie vous a montré le fonctionnement du routage mesh, ce mécanisme qui rend chaque nœud du cluster capable de recevoir et router le trafic vers les bons conteneurs. Vous maîtrisez la différence entre le mode ingress et le mode host, et vous savez quand utiliser chacun.

La troisième partie a traité le problème critique de la persistance des données. Vous avez compris pourquoi les volumes locaux sont insuffisants dans un cluster, et vous avez mis en place un stockage NFS partagé pour garantir la survie des données au-delà du cycle de vie des conteneurs.

Enfin, la quatrième partie vous a donné les outils pour protéger vos données sensibles avec les secrets Docker (chiffrés, montés en mémoire) et externaliser vos configurations avec les configs Docker. Plus aucun mot de passe ne traîne en clair dans vos fichiers Compose.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel est le rôle principal d'un réseau overlay dans Docker Swarm ?

A. Remplacer le driver bridge pour de meilleures performances sur un seul hôte
B. Permettre la communication entre conteneurs répartis sur différents nœuds du cluster
C. Chiffrer automatiquement tout le trafic réseau du cluster
D. Fournir un accès direct à Internet pour chaque conteneur

**Question 2** : Que se passe-t-il quand un utilisateur envoie une requête HTTP sur le port 80 d'un nœud qui n'héberge aucun réplica du service publié sur ce port ?

A. La requête est refusée avec une erreur "Connection refused"
B. La requête est mise en file d'attente jusqu'à ce qu'un réplica soit disponible localement
C. Le routing mesh redirige automatiquement la requête vers un nœud qui héberge un réplica
D. Le nœud crée automatiquement un nouveau réplica pour répondre à la requête

**Question 3** : Pourquoi un volume Docker local pose-t-il problème dans un cluster Swarm multi-nœuds ?

A. Les volumes locaux ne sont pas supportés en mode Swarm
B. Les volumes locaux consomment trop de ressources disque
C. Si le conteneur est replanifié sur un autre nœud, il ne retrouve pas les données du volume
D. Les volumes locaux ne peuvent pas être montés dans des conteneurs

**Question 4** : Comment Docker Swarm stocke-t-il les secrets au repos ?

A. En clair dans le fichier docker-compose.yml
B. En base64 dans les variables d'environnement des conteneurs
C. De manière chiffrée dans le store Raft des managers
D. Dans un fichier texte sur le disque de chaque worker

**Question 5** : Quelle est la différence principale entre un secret et une config Docker ?

A. Un secret est limité à 100 Ko, une config à 500 Ko
B. Un secret est chiffré et monté en mémoire (tmpfs), une config n'est pas chiffrée et montée sur disque
C. Un secret ne peut être utilisé que par un seul service, une config par plusieurs
D. Un secret expire automatiquement après 24 heures, une config est permanente

### Questions ouvertes

**Question 1** : Vous devez déployer une application avec un frontend, une API et une base de données. Décrivez l'architecture réseau overlay que vous mettriez en place pour segmenter les communications, en expliquant quels services sont connectés à quels réseaux et pourquoi.

**Question 2** : Un collègue propose de stocker le mot de passe de la base de données dans une variable d'environnement classique (`POSTGRES_PASSWORD=motdepasse`) dans le fichier Compose. Expliquez-lui les risques de cette approche et la solution que vous préconisez avec Docker Swarm.

**Question 3** : Votre service PostgreSQL utilise un volume local et est contraint à un nœud spécifique. Ce nœud tombe en panne matérielle et ne redémarrera pas avant plusieurs jours. Décrivez le problème que cela pose et la solution que vous auriez dû mettre en place pour l'éviter.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

Le réseau overlay crée un réseau virtuel distribué qui permet à des conteneurs exécutés sur des nœuds différents de communiquer comme s'ils étaient sur le même réseau local. Le chiffrement n'est pas activé par défaut (il faut l'option `--opt encrypted`), et le driver bridge reste utilisé pour la communication locale sur un seul hôte.

#### Réponse 2 : **C**

C'est le principe fondamental du routing mesh (ingress). Grâce au load balancer IPVS intégré, tout nœud du cluster peut recevoir du trafic sur un port publié et le rediriger automatiquement vers un conteneur hébergeant le service, même si aucun réplica ne tourne localement sur ce nœud.

#### Réponse 3 : **C**

Un volume local stocke ses données dans `/var/lib/docker/volumes/` sur le disque du nœud hôte. Si Swarm replanifie le conteneur sur un autre nœud (panne, drain, scaling), le nouveau conteneur crée un volume vide car les données sont restées sur l'ancien nœud. La solution est d'utiliser un volume partagé (NFS, GlusterFS) ou un plugin de volume distribué.

#### Réponse 4 : **C**

Les secrets sont stockés de manière chiffrée (AES-256) dans le store Raft distribué entre les managers du cluster. Ils ne sont transmis qu'aux nœuds workers qui exécutent un service ayant déclaré avoir besoin du secret, et ils sont montés en mémoire (tmpfs) dans le conteneur, jamais écrits sur le disque du worker.

#### Réponse 5 : **B**

Un secret est chiffré au repos dans le store Raft et monté dans le conteneur en tmpfs (mémoire vive), ce qui le protège d'une lecture sur disque. Sa valeur ne peut pas être lue via `docker secret inspect`. Une config n'est pas chiffrée, est montée comme un fichier classique sur le disque du conteneur, et sa valeur est visible via `docker config inspect`. Les deux ont la même limite de taille (500 Ko).

### Réponses aux questions ouvertes

#### Réponse 1

Pour segmenter les communications, il faut créer deux réseaux overlay. Un premier réseau `frontend-net` connecte le frontend et l'API, permettant au frontend de joindre l'API par son nom DNS interne. Un second réseau `backend-net` (idéalement chiffré avec `--opt encrypted`) connecte l'API et la base de données. L'API est le seul service connecté aux deux réseaux, servant de pont contrôlé. Cette architecture garantit que le frontend ne peut jamais communiquer directement avec la base de données, car il n'est pas connecté au réseau `backend-net`. Seul l'API, qui fait partie des deux réseaux, peut joindre la base de données. C'est le principe du moindre privilège appliqué au réseau.

#### Réponse 2

Stocker un mot de passe en variable d'environnement classique pose plusieurs risques. Le mot de passe est visible en clair dans le fichier Compose, potentiellement versionné sur Git et accessible à toute personne ayant accès au dépôt. De plus, il est visible via `docker inspect` sur le conteneur, et dans les logs de déploiement. La solution avec Docker Swarm consiste à utiliser les secrets Docker : le mot de passe est créé via `docker secret create` et stocké chiffré dans le store Raft. Le service PostgreSQL utilise la convention `_FILE` (`POSTGRES_PASSWORD_FILE=/run/secrets/pg_password`) pour lire le mot de passe depuis un fichier monté en mémoire. Le fichier Compose ne contient plus que la référence au secret (`external: true`), jamais sa valeur.

#### Réponse 3

Avec un volume local et une contrainte de nœud, les données PostgreSQL sont physiquement stockées sur le disque de ce nœud. Si le nœud tombe en panne matérielle, Swarm ne peut pas replanifier le service sur un autre nœud (la contrainte l'en empêche), et même sans contrainte, les données ne seraient pas accessibles depuis un autre nœud. Le service est donc indisponible tant que le nœud ne redémarre pas. La solution préventive est d'utiliser un volume partagé NFS : les données sont stockées sur un serveur NFS accessible depuis tous les nœuds. Si un nœud tombe, Swarm peut replanifier le conteneur sur un autre nœud qui monte le même volume NFS et retrouve les données intactes. Pour une résilience accrue, le serveur NFS lui-même peut être répliqué avec GlusterFS ou un plugin de volume distribué comme Portworx.

## Conclusion du module

### Ce que vous avez appris

Au cours de ce module, vous avez acquis les compétences essentielles pour sécuriser et fiabiliser un déploiement Docker Swarm en conditions proches de la production.

Vous maîtrisez la création et la gestion des réseaux overlay, qui constituent la colonne vertébrale de la communication inter-services dans un cluster multi-nœuds. Vous savez exploiter le service discovery DNS intégré pour permettre à vos services de se joindre par leur nom, sans jamais manipuler d'adresses IP. Vous comprenez le routage mesh et savez configurer la publication de ports en mode ingress ou host selon vos besoins.

Vous savez mettre en place un stockage persistant partagé avec NFS pour garantir la survie des données au-delà du cycle de vie des conteneurs et au-delà des limites d'un seul nœud. Vous connaissez les alternatives (GlusterFS, Portworx) pour des besoins plus exigeants.

Vous protégez vos données sensibles avec les secrets Docker, stockés chiffrés dans le store Raft et montés en mémoire dans les conteneurs. Vous externalisez vos configurations applicatives avec les configs Docker. Vous savez faire tourner ces deux types d'objets sans interruption de service.

Ces compétences répondent directement aux exigences du référentiel CDA en matière de déploiement d'applications sécurisées dans un environnement conteneurisé.

### Aller plus loin

Pour approfondir les sujets de ce module, vous pouvez explorer Traefik comme reverse proxy intelligent pour Swarm (routage niveau 7, terminaison SSL automatique avec Let's Encrypt). Côté stockage, GlusterFS offre une alternative résiliente à NFS avec de la réplication intégrée. Pour la gestion avancée des secrets, des outils comme HashiCorp Vault s'intègrent avec Docker pour offrir rotation automatique, audit trail et gestion centralisée multi-cluster.

### Conseils pour la pratique professionnelle

En environnement professionnel, ne déployez jamais de données sensibles en clair dans vos fichiers Compose — même en développement. Prenez l'habitude d'utiliser les secrets dès le début du projet : c'est un réflexe qui évite les fuites accidentelles. Documentez votre architecture réseau avec des schémas clairs indiquant quels services communiquent sur quels réseaux. Testez systématiquement la persistance de vos données en simulant des pannes (suppression de conteneur, arrêt de nœud) avant de passer en production.

### Ressources complémentaires

- Documentation officielle Docker : "Manage sensitive data with Docker secrets" — guide complet sur la gestion des secrets
- Documentation officielle Docker : "Use overlay networks" — référence technique sur les réseaux overlay
- Documentation officielle Docker : "Store configuration data using Docker Configs" — guide des configs Docker
- Article NFS sur le wiki Ubuntu : installation et configuration détaillée d'un serveur NFS
- Documentation Traefik : intégration avec Docker Swarm en tant que reverse proxy et load balancer niveau 7

### Mot de fin

Vous disposez maintenant de tous les éléments pour déployer une application réelle sur Docker Swarm avec un niveau de sécurité et de résilience professionnel. Le module suivant mettra ces compétences à l'épreuve avec le monitoring du cluster et le projet fil rouge complet. Vous verrez comment surveiller l'état de votre infrastructure et comment réagir face aux pannes — parce qu'en production, la question n'est pas de savoir *si* une panne arrivera, mais *quand*.
