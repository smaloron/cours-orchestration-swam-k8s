# Conclusion

Ce module vous a permis de transformer votre poste de travail en un
véritable laboratoire d'orchestration. Partant d'un simple outil de
virtualisation, vous avez construit un environnement multi-noeuds
complet, automatisé et reproductible — exactement ce dont vous avez
besoin pour aborder sereinement les modules Docker Swarm et
Kubernetes.

Vous avez découvert Multipass et sa capacité à créer des VM Ubuntu
en quelques secondes grâce à l'hyperviseur natif de votre système.
Vous avez appris à personnaliser les ressources de chaque VM, à
transférer des fichiers entre l'hôte et les VM, et surtout à
automatiser le provisionnement grâce à cloud-init. Enfin, vous avez
vérifié que vos machines communiquent correctement entre elles — le
fondement de tout système distribué.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel est le rôle du commentaire `#cloud-config` en
première ligne d'un fichier cloud-init ?

A. C'est un commentaire optionnel pour documenter le fichier
B. Il indique à cloud-init que le fichier est un fichier de
   configuration à traiter
C. Il active le mode cloud dans Multipass
D. Il force la mise à jour des paquets au démarrage

**Question 2** : Quelle commande permet de récupérer une VM
supprimée par `multipass delete` avant qu'un `purge` ne soit
effectué ?

A. `multipass restore`
B. `multipass undo`
C. `multipass recover`
D. `multipass undelete`

**Question 3** : Vous lancez une VM avec `multipass launch --cloud-init config.yaml`. La commande rend la main, mais quand vous
vous connectez, Docker n'est pas encore installé. Quelle est
l'explication la plus probable ?

A. Le fichier cloud-init contient une erreur de syntaxe
B. Les commandes `runcmd` s'exécutent en arrière-plan et ne sont
   pas encore terminées
C. Multipass ne supporte pas l'installation de Docker
D. L'option `--cloud-init` a été ignorée

**Question 4** : Dans quel ordre cloud-init exécute-t-il les
sections `packages`, `write_files` et `runcmd` ?

A. `runcmd` → `packages` → `write_files`
B. `packages` → `runcmd` → `write_files`
C. `write_files` → `packages` → `runcmd`
D. `packages` → `write_files` → `runcmd`

**Question 5** : Vous devez créer une VM avec 4 CPU, 4 Go de RAM
et 30 Go de disque nommée `db-server`. Quelle commande est
correcte ?

A. `multipass launch --name db-server --cpu 4 --ram 4G --hdd 30G`
B. `multipass create db-server --cpus 4 --memory 4G --disk 30G`
C. `multipass launch --name db-server --cpus 4 --memory 4G --disk 30G`
D. `multipass launch db-server -c 4 -m 4G -d 30G`

### Questions ouvertes

**Question 1** : Expliquez la différence entre `multipass delete` et
`multipass purge`. Pourquoi cette distinction existe-t-elle ?

**Question 2** : Vous devez provisionner un environnement de 5 VM
identiques pour tester un déploiement Kubernetes. Décrivez la
stratégie que vous adopteriez en utilisant cloud-init et un script
shell. Quels éléments incluriez-vous dans le fichier cloud-init ?

**Question 3** : Un collègue signale qu'il ne peut pas accéder
depuis son navigateur à un service web qui tourne dans une VM
Multipass, alors que le service répond correctement quand il est
testé depuis l'intérieur de la VM avec `curl localhost`. Quelles
pistes de diagnostic proposeriez-vous ?

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

Le commentaire `#cloud-config` est obligatoire et doit figurer sur
la toute première ligne du fichier. Il sert de marqueur pour
indiquer à cloud-init qu'il s'agit d'un fichier de configuration
valide. Sans ce marqueur, cloud-init ignore le fichier et la VM
démarre sans appliquer la configuration.

#### Réponse 2 : **C**

La commande `multipass recover` permet de restaurer une VM qui a été
marquée pour suppression avec `multipass delete`, tant que la
commande `multipass purge` n'a pas été exécutée. C'est un filet de
sécurité contre les suppressions accidentelles.

#### Réponse 3 : **B**

La commande `multipass launch` rend la main dès que la VM est
démarrée, mais les commandes `runcmd` de cloud-init continuent de
s'exécuter en arrière-plan. L'installation de Docker (téléchargement
et installation de paquets) prend généralement 1 à 3 minutes
supplémentaires. La commande `cloud-init status --wait` permet
d'attendre la fin du traitement.

#### Réponse 4 : **D**

Cloud-init applique les sections dans l'ordre suivant : d'abord
`packages` (installation des paquets via apt), puis `write_files`
(création des fichiers), et enfin `runcmd` (exécution des commandes
shell). Cet ordre est important car il garantit que les fichiers
créés par `write_files` sont disponibles quand `runcmd` s'exécute.

#### Réponse 5 : **C**

La syntaxe correcte utilise les paramètres `--name`, `--cpus`,
`--memory` et `--disk`. L'option A utilise des noms de paramètres
incorrects (`--cpu`, `--ram`, `--hdd`). L'option B utilise la
sous-commande `create` qui n'existe pas. L'option D ne sépare pas
le nom avec `--name`.

### Réponses aux questions ouvertes

#### Réponse 1

La commande `multipass delete` marque une VM pour suppression : elle
l'arrête et la place dans un état "Deleted", mais ne libère pas
l'espace disque. La VM peut encore être récupérée avec
`multipass recover`. La commande `multipass purge` supprime
définitivement toutes les VM en état "Deleted" et libère l'espace
disque associé.

Cette distinction existe pour éviter les suppressions accidentelles.
C'est comparable à la corbeille d'un système d'exploitation : quand
vous supprimez un fichier, il passe d'abord par la corbeille avant
d'être effacé définitivement. Dans un contexte de formation où les
VM prennent du temps à recréer (cloud-init, téléchargement Docker),
ce filet de sécurité est particulièrement appréciable.

#### Réponse 2

La stratégie se décompose en deux éléments :

Le fichier cloud-init contiendrait : la mise à jour des paquets
(`package_update: true`), l'installation des prérequis système,
l'installation de containerd et des outils Kubernetes (kubeadm,
kubelet, kubectl), la désactivation du swap (obligatoire pour
Kubernetes), la configuration des modules noyau nécessaires
(`overlay`, `br_netfilter`) et les paramètres sysctl requis.

Le script shell utiliserait une boucle pour créer les 5 VM avec le
même fichier cloud-init, en attribuant des noms distincts
(`k8s-cp`, `k8s-w1` à `k8s-w4`). Il attendrait la fin de
cloud-init sur chaque VM, puis vérifierait l'installation des outils
et la connectivité réseau. L'utilisation de variables et de boucles
garantit la reproductibilité et facilite l'ajustement du nombre de
noeuds.

#### Réponse 3

Plusieurs pistes de diagnostic à explorer dans l'ordre :

Premièrement, vérifier l'adresse IP de la VM avec
`multipass info nom-vm` et s'assurer que le navigateur utilise bien
cette adresse et non `localhost`.

Deuxièmement, vérifier que le service écoute sur toutes les
interfaces (0.0.0.0) et pas uniquement sur localhost (127.0.0.1) en
exécutant `ss -tlnp` dans la VM. Si le service n'écoute que sur
127.0.0.1, il est inaccessible depuis l'extérieur.

Troisièmement, si le service tourne dans un conteneur Docker,
vérifier que le port est correctement publié avec `docker ps` — la
colonne PORTS doit afficher `0.0.0.0:port->port`.

Quatrièmement, vérifier le pare-feu de la machine hôte, qui peut
bloquer le trafic vers le sous-réseau des VM Multipass, et ajouter
une exception si nécessaire.

## Conclusion du module

### Ce que vous avez appris

Au cours de ce module, vous avez acquis les compétences suivantes :

- L'installation et la configuration de Multipass sur votre système
  d'exploitation, avec une compréhension de l'architecture
  sous-jacente (hyperviseur natif, démon multipassd)
- La manipulation complète du cycle de vie des VM : création avec
  personnalisation des ressources, inspection, connexion, transfert
  de fichiers, arrêt, suppression et purge
- La rédaction de fichiers cloud-init pour automatiser
  l'installation de logiciels et la configuration des VM au premier
  démarrage
- L'écriture de scripts shell de provisionnement pour créer des
  environnements multi-noeuds reproductibles
- La vérification et le diagnostic de la connectivité réseau entre
  VM et depuis la machine hôte

En reprenant les objectifs du module : vous savez installer
Multipass (partie 2.1 et 2.2), créer et gérer des VM (partie 2.2),
personnaliser les ressources (partie 2.2), rédiger des fichiers
cloud-init (partie 2.3), provisionner un environnement multi-noeuds
(partie 2.3 et TP) et diagnostiquer la connectivité réseau
(partie 2.4).

### Aller plus loin

Pour approfondir les sujets abordés dans ce module, vous pouvez
explorer les pistes suivantes : la création de blueprints Multipass
(modèles de VM réutilisables), l'utilisation avancée de cloud-init
avec des modules comme `users`, `ssh_authorized_keys` ou `bootcmd`,
et l'intégration de Multipass dans des pipelines CI/CD pour créer
des environnements de test éphémères.

### Conseils pour la pratique professionnelle

Adoptez dès maintenant le réflexe d'automatiser la création de vos
environnements. Un fichier cloud-init versionné dans Git vaut mieux
qu'une page de documentation décrivant des étapes manuelles. Quand
un collègue vous demande "comment tu as configuré ta VM ?", la
réponse devrait être un fichier YAML et un script, pas une liste de
commandes à recopier. Ce principe d'Infrastructure as Code vous
suivra tout au long de votre carrière, que ce soit avec cloud-init,
Terraform, Ansible ou tout autre outil de provisionnement.

### Ressources complémentaires

- Documentation officielle Multipass :
  https://multipass.run/docs
- Documentation cloud-init :
  https://cloudinit.readthedocs.io
- Exemples cloud-init de Canonical :
  https://cloudinit.readthedocs.io/en/latest/reference/examples.html
- Tutoriel Multipass de Canonical :
  https://ubuntu.com/tutorials/create-a-development-environment

### Mot de fin

Vous disposez maintenant d'un laboratoire portable et reproductible.
Ce sont les fondations sur lesquelles vous allez construire vos
clusters Docker Swarm dès le module suivant. La compétence que vous
venez d'acquérir — automatiser la création d'environnements — est
l'une des plus recherchées dans le métier de développeur
d'applications. Chaque minute investie ici vous en fera gagner des
dizaines dans les modules à venir.
