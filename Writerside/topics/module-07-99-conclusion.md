# Conclusion

Ce module vous a fait passer de l'autre côté du miroir : après
avoir maîtrisé Docker Swarm, vous avez découvert Kubernetes, son
histoire, son architecture et ses concepts fondamentaux.

Vous avez commencé par comprendre pourquoi Kubernetes existe : né
de l'expérience de Google avec Borg, il est devenu le standard
universel de l'orchestration de conteneurs grâce à son écosystème
ouvert et sa flexibilité. Vous savez maintenant le positionner par
rapport à Swarm et choisir l'un ou l'autre selon le contexte de
votre projet.

Vous avez ensuite exploré l'architecture du cluster, en
distinguant le control plane (kube-apiserver, etcd,
kube-scheduler, kube-controller-manager) du data plane (kubelet,
kube-proxy, containerd). Vous comprenez le rôle de chaque
composant et la manière dont ils interagissent via l'API centrale.

Vous avez découvert les objets fondamentaux — Pod, ReplicaSet,
Deployment, Service, Namespace — et le mécanisme de labels et
selectors qui les relie. Enfin, vous avez pris en main le modèle
déclaratif avec les manifestes YAML et les commandes essentielles
de `kubectl`.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel composant du control plane est responsable
du choix du nœud sur lequel un nouveau Pod sera exécuté ?

A. kube-controller-manager
B. kubelet
C. kube-scheduler
D. etcd

**Question 2** : Dans un manifeste Kubernetes, quelle section
contient le nom et les labels d'un objet ?

A. spec
B. apiVersion
C. kind
D. metadata

**Question 3** : Quel type de Service Kubernetes permet d'exposer
une application sur un port fixe accessible depuis l'extérieur du
cluster ?

A. ClusterIP
B. ExternalName
C. NodePort
D. InternalPort

**Question 4** : Quelle est la différence principale entre
`kubectl apply` et `kubectl create` ?

A. `apply` ne fonctionne qu'avec des fichiers YAML, `create`
   fonctionne aussi en ligne de commande
B. `apply` est idempotent (crée ou met à jour), `create` échoue
   si l'objet existe déjà
C. `create` est plus rapide car il ne vérifie pas l'état existant
D. Il n'y a aucune différence, ce sont des alias

**Question 5** : Quel composant est le seul à communiquer
directement avec etcd dans un cluster Kubernetes ?

A. kubelet
B. kube-scheduler
C. kube-controller-manager
D. kube-apiserver

### Questions ouvertes

**Question 1** : Expliquez en quoi le mécanisme de labels et
selectors est fondamental dans l'architecture de Kubernetes.
Donnez un exemple concret illustrant comment un Service utilise
ce mécanisme.

**Question 2** : Un développeur junior vous dit : "Kubernetes
c'est juste Docker Swarm en plus compliqué, ça ne sert à rien
d'apprendre les deux." Que lui répondez-vous ?

**Question 3** : Décrivez le parcours complet d'une requête
`kubectl scale deployment api --replicas=5` à travers les
différents composants du cluster, de la commande initiale jusqu'au
démarrage effectif des nouveaux conteneurs.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

Le kube-scheduler est le composant responsable du placement des
Pods sur les nœuds. Il évalue les ressources disponibles, les
contraintes de placement et les affinités pour choisir le nœud
optimal. Le kube-controller-manager gère les boucles de contrôle,
le kubelet exécute les Pods localement, et etcd stocke l'état.

#### Réponse 2 : **D**

La section `metadata` contient les informations d'identification
de l'objet : son `name` (obligatoire), son `namespace`, ses
`labels` et ses `annotations`. La section `spec` contient la
définition technique, `apiVersion` indique la version de l'API,
et `kind` indique le type d'objet.

#### Réponse 3 : **C**

Le Service de type NodePort expose l'application sur un port fixe
(entre 30000 et 32767 par défaut) sur chaque nœud du cluster. Le
trafic arrivant sur `<IP-du-noeud>:<nodePort>` est routé vers les
Pods cibles. ClusterIP est interne uniquement, ExternalName crée
un alias DNS, et InternalPort n'existe pas dans Kubernetes.

#### Réponse 4 : **B**

`kubectl apply` est idempotent : si l'objet n'existe pas, il le
crée ; s'il existe, il le met à jour. C'est la commande
déclarative par excellence. `kubectl create` échoue avec une
erreur si l'objet existe déjà, ce qui la rend moins adaptée à un
workflow déclaratif. En pratique, préférez toujours `apply`.

#### Réponse 5 : **D**

Le kube-apiserver est le seul composant qui communique directement
avec etcd. Tous les autres composants (scheduler, controller-manager,
kubelet) passent par l'API server pour lire ou modifier l'état du
cluster. Cette architecture en étoile simplifie la sécurisation :
un seul composant a accès à la base de données.

### Réponses aux questions ouvertes

#### Réponse 1

Les labels et selectors sont le mécanisme de couplage souple de
Kubernetes. Contrairement à un système où les objets se réfèrent
les uns aux autres par leur nom (couplage fort), Kubernetes utilise
des paires clé-valeur pour créer des associations dynamiques.

Un Service ne connaît pas ses Pods cibles par leur nom. Il définit
un selector (par exemple `app: api`) et cible automatiquement tous
les Pods qui portent ce label, quel que soit leur nombre, leur nom
ou le nœud sur lequel ils s'exécutent. Si un nouveau Pod avec le
label `app: api` est créé, il est immédiatement inclus dans le
Service sans aucune modification de celui-ci.

Exemple concret : un Service avec le selector `app: api` route le
trafic vers trois Pods portant le label `app: api`. Si un scaling
ajoute deux Pods supplémentaires avec ce même label, le Service
les intègre automatiquement dans sa répartition de charge.

#### Réponse 2

Swarm et Kubernetes répondent à des besoins différents et se
complètent dans la boîte à outils d'un développeur. Swarm excelle
dans la simplicité : initialisation en une commande, réutilisation
des fichiers Compose, courbe d'apprentissage douce. C'est l'outil
idéal pour les petits projets, le prototypage rapide et les
équipes réduites sans profil DevOps dédié.

Kubernetes, plus complexe à mettre en place, offre des capacités
que Swarm ne possède pas : RBAC pour la gestion fine des droits,
NetworkPolicies pour l'isolation réseau, autoscaling avancé (HPA,
VPA), stratégies de déploiement canary/blue-green, un écosystème
de plugins (CNI, CSI) et une portabilité multi-cloud native.

Connaître les deux permet de choisir le bon outil selon le contexte,
ce qui est une compétence clé pour un développeur professionnel. De
plus, les concepts de Swarm (état déclaratif, réplication,
self-healing) facilitent l'apprentissage de Kubernetes.

#### Réponse 3

Le parcours complet de `kubectl scale deployment api --replicas=5`
traverse les composants suivants :

Premièrement, `kubectl` envoie une requête HTTP PATCH au
kube-apiserver pour modifier le champ `replicas` du Deployment
`api`. Le kube-apiserver authentifie la requête (certificats TLS),
vérifie les autorisations (RBAC), valide la modification, puis
l'enregistre dans etcd.

Deuxièmement, le Deployment controller (dans le
kube-controller-manager), qui surveille les Deployments via un
mécanisme de watch, détecte la modification et met à jour le
ReplicaSet associé.

Troisièmement, le ReplicaSet controller constate qu'il y a moins
de Pods que souhaité et crée les définitions des Pods manquants
(sans nœud assigné).

Quatrièmement, le kube-scheduler détecte les Pods sans nœud
assigné, évalue les nœuds disponibles et assigne chaque Pod à un
nœud optimal.

Cinquièmement, les kubelets des nœuds ciblés récupèrent les specs
des nouveaux Pods via l'API, demandent à containerd de télécharger
l'image et de démarrer les conteneurs, puis rapportent le statut
`Running` au kube-apiserver.

## Conclusion du module

### Ce que vous avez appris

Au cours de ce module, vous avez acquis les fondations théoriques
nécessaires pour travailler avec Kubernetes :

- L'histoire et le positionnement de Kubernetes dans l'écosystème
  cloud-native, de Borg à la CNCF
- L'architecture complète d'un cluster avec la distinction entre
  control plane et data plane
- Le rôle précis de chaque composant : kube-apiserver (porte
  d'entrée unique), etcd (état du cluster), kube-scheduler
  (placement), kube-controller-manager (réconciliation), kubelet
  (agent local), kube-proxy (routage réseau)
- Les objets fondamentaux : Pod, ReplicaSet, Deployment, Service,
  Namespace et le mécanisme de labels/selectors
- Le modèle déclaratif avec les manifestes YAML et leur structure
  commune
- Les commandes essentielles de `kubectl` pour le déploiement, le
  diagnostic et la gestion quotidienne

Ces connaissances correspondent aux objectifs du référentiel CDA
liés à la compréhension des architectures distribuées et au
déploiement d'applications conteneurisées.

### Aller plus loin

Pour approfondir votre compréhension de l'architecture Kubernetes,
plusieurs pistes s'offrent à vous. Le projet "Kubernetes the Hard
Way" de Kelsey Hightower vous guide pas à pas dans la construction
manuelle d'un cluster, sans outil d'automatisation. La
documentation officielle de Kubernetes
(kubernetes.io/docs/concepts) détaille chaque concept abordé ici.
Enfin, les exercices interactifs de Killercoda vous permettent de
pratiquer dans un environnement en ligne sans rien installer.

### Conseils pour la pratique professionnelle

En tant que CDA, vous n'aurez probablement pas à administrer un
cluster Kubernetes en production — c'est le rôle des équipes
DevOps ou SRE. En revanche, vous devez savoir écrire des
manifestes YAML corrects, diagnostiquer vos déploiements et
comprendre les messages d'erreur du cluster. Investissez du temps
dans la maîtrise de `kubectl` : c'est un outil que vous utiliserez
au quotidien.

Prenez l'habitude de versionner vos manifestes Kubernetes dans Git,
au même titre que votre code applicatif. Cette pratique, appelée
"Infrastructure as Code", vous permettra de reproduire vos
déploiements et de collaborer efficacement avec votre équipe.

### Ressources complémentaires

- Documentation officielle Kubernetes :
  https://kubernetes.io/docs/concepts/
- Kubernetes the Hard Way (Kelsey Hightower) :
  https://github.com/kelseyhightower/kubernetes-the-hard-way
- Exercices interactifs Killercoda :
  https://killercoda.com/playgrounds/scenario/kubernetes
- Référence API kubectl :
  https://kubernetes.io/docs/reference/kubectl/
- CNCF Landscape (écosystème cloud-native) :
  https://landscape.cncf.io/

### Mot de fin

Vous avez posé les fondations. Les concepts que vous avez assimilés
dans ce module — l'architecture, les objets, le modèle déclaratif
— sont la grammaire de Kubernetes. Comme toute grammaire, elle
prend tout son sens quand on la met en pratique. C'est exactement
ce que vous allez faire dès le prochain module en activant
Kubernetes sur Docker Desktop et en déployant vos premiers objets
sur un vrai cluster.
