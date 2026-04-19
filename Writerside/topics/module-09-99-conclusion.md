# Conclusion

Dans ce module, vous avez construit un cluster Kubernetes
multi-noeuds complet à partir de zéro. Vous avez traversé toutes
les étapes du processus, depuis la préparation des machines
virtuelles jusqu'à la validation du cluster en passant par
l'initialisation du control plane, l'installation du plugin
réseau et la jonction des workers.

Reprenons les objectifs annoncés en début de module et voyons
comment chaque partie y a répondu. Le premier objectif était de
provisionner des VM avec cloud-init : la partie 1 vous a guidé
dans la création d'un fichier cloud-init couvrant tous les
prérequis Kubernetes (swap, modules noyau, containerd, kubeadm).
Le deuxième objectif concernait l'initialisation du control
plane : la partie 2 vous a fait exécuter `kubeadm init` et
comprendre le rôle des certificats et du kubeconfig. Le troisième
objectif portait sur le plugin CNI : la partie 3 vous a permis
d'installer Calico et de comprendre pourquoi il est indispensable.
Le quatrième objectif visait la jonction des workers : la partie 4
vous a fait maîtriser le mécanisme de token et la commande
`kubeadm join`. Enfin, le cinquième objectif sur la bascule entre
contextes a été traité dans la partie 5, où vous avez appris à
utiliser `kubectl config use-context` pour naviguer entre Docker
Desktop et votre cluster Multipass.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel paramètre de `kubeadm init` définit la
plage d'adresses IP des pods ?

A. `--service-cidr`
B. `--pod-network-cidr`
C. `--cluster-cidr`
D. `--node-cidr`

**Question 2** : Pourquoi kubelet refuse-t-il de démarrer si le
swap est activé ?

A. Le swap ralentit les conteneurs
B. Le swap est incompatible avec containerd
C. Le swap rend imprévisibles les garanties de mémoire des pods
D. Le swap empêche la communication réseau entre les noeuds

**Question 3** : Quel composant est responsable de la
communication pod-à-pod entre les noeuds ?

A. kube-proxy
B. CoreDNS
C. Le plugin CNI (ex: Calico)
D. kubelet

**Question 4** : Que se passe-t-il si vous tentez de joindre un
worker au cluster 48 heures après l'initialisation sans générer
de nouveau token ?

A. La jonction réussit normalement
B. La jonction échoue car le token a expiré
C. La jonction réussit mais le worker reste NotReady
D. La jonction échoue car les certificats ont expiré

**Question 5** : Quel est le rôle du taint
`node-role.kubernetes.io/control-plane:NoSchedule` ?

A. Empêcher les utilisateurs de se connecter au control plane
B. Empêcher les pods applicatifs d'être planifiés sur le
   control plane
C. Empêcher les workers de communiquer avec le control plane
D. Empêcher la suppression accidentelle du control plane

### Questions ouvertes

**Question 1** : Décrivez les étapes qu'effectue `kubeadm init`
en interne et expliquez pourquoi chacune est nécessaire au
fonctionnement du cluster.

**Question 2** : Comparez Calico et Flannel en tant que plugins
CNI. Dans quelles situations recommanderiez-vous l'un plutôt que
l'autre, et pourquoi ?

**Question 3** : Un développeur de votre équipe utilise
exclusivement Docker Desktop pour Kubernetes et ne voit pas
l'intérêt d'un cluster multi-noeuds. Quels arguments avanceriez-
vous pour le convaincre de tester régulièrement sur un cluster
multi-noeuds avant de déployer en production ?

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

Le paramètre `--pod-network-cidr` définit le réseau utilisé pour
attribuer des adresses IP aux pods. Ce CIDR doit correspondre à
la configuration du plugin CNI choisi (par exemple
`192.168.0.0/16` pour Calico). Le paramètre `--service-cidr`
concerne les adresses des Services Kubernetes, pas des pods.

#### Réponse 2 : **C**

Kubernetes gère la mémoire des pods via les `requests` et
`limits`. Si le système utilise du swap, un pod pourrait
consommer plus de mémoire que sa `limit` en utilisant le swap,
ce qui fausserait les décisions du scheduler et pourrait provoquer
des comportements imprévisibles sur les autres pods du noeud.

#### Réponse 3 : **C**

Le plugin CNI est responsable de la création du réseau virtuel
permettant aux pods de communiquer entre eux, y compris entre
des noeuds différents. `kube-proxy` gère les règles pour les
Services (pas la communication directe pod-à-pod). CoreDNS gère
la résolution de noms DNS.

#### Réponse 4 : **B**

Les tokens générés par `kubeadm init` expirent par défaut après
24 heures. Après 48 heures, le token est invalide et la jonction
échoue. Il faut générer un nouveau token avec
`kubeadm token create --print-join-command` sur le control plane.

#### Réponse 5 : **B**

Le taint `NoSchedule` sur le control plane empêche le scheduler
de placer des pods applicatifs sur ce noeud. Seuls les pods qui
tolèrent explicitement ce taint (comme les composants système)
peuvent y être planifiés. C'est une mesure de protection pour
garantir que les ressources du control plane restent disponibles
pour les composants critiques.

### Réponses aux questions ouvertes

#### Réponse 1

`kubeadm init` exécute une séquence ordonnée d'opérations. Il
commence par vérifier les prérequis système (version du noyau,
swap, ports, runtime) pour s'assurer que le noeud est apte à
héberger un control plane. Puis il génère l'ensemble des
certificats TLS (CA, apiserver, etcd, kubelet) qui sécurisent
toutes les communications internes. Il crée ensuite les fichiers
de configuration (kubeconfig) pour chaque composant. Il déploie
les composants du control plane (apiserver, controller-manager,
scheduler, etcd) sous forme de pods statiques. Enfin, il génère
les tokens de jonction qui permettront aux workers de rejoindre
le cluster de manière sécurisée.

#### Réponse 2

Flannel est un plugin CNI minimaliste qui crée un réseau overlay
VXLAN. Il est simple à installer et à comprendre, ce qui en fait
un bon choix pour les environnements de formation ou les petits
clusters sans besoins de sécurité réseau avancés. En revanche,
il ne supporte pas les NetworkPolicies nativement.

Calico est plus complet : il supporte les NetworkPolicies, offre
de meilleures performances grâce au routage BGP (en plus du mode
VXLAN), et dispose d'outils de diagnostic réseau avancés. Il est
recommandé pour les environnements de production ou tout projet
nécessitant un contrôle fin du trafic réseau entre les pods.

On recommandera Flannel pour un PoC rapide ou un cluster de
développement simple, et Calico dès que la sécurité réseau ou
les NetworkPolicies sont un besoin, ce qui est le cas dans la
grande majorité des projets professionnels.

#### Réponse 3

Un cluster mono-noeud ne permet pas de tester plusieurs
comportements critiques en production. Le scheduling est trivial
(un seul noeud disponible), donc les contraintes de placement,
l'affinité et l'anti-affinité ne sont pas validées. La tolérance
aux pannes est inexistante : impossible de vérifier que les pods
sont correctement replanifiés lorsqu'un noeud tombe. Les
NetworkPolicies ne sont pas pleinement testables sans un CNI
comme Calico. Le trafic réseau inter-noeuds, qui peut révéler
des problèmes de latence ou de connectivité, est absent. Enfin,
le comportement du HPA (autoscaling) peut différer car la
répartition de charge n'est pas réaliste sur un seul noeud.
Tester sur un cluster multi-noeuds avant la production réduit
considérablement le risque de découvrir ces problèmes en
situation critique.

## Conclusion du module

### Ce que vous avez appris

Au cours de ce module, vous avez acquis les compétences suivantes.
Vous savez préparer des machines virtuelles pour Kubernetes en
automatisant l'installation de tous les prérequis avec cloud-init.
Vous comprenez les quatre catégories de prérequis (runtime,
outils kubeadm, swap, configuration noyau) et leur raison d'être.
Vous maîtrisez le processus d'initialisation d'un control plane
avec `kubeadm init`, incluant le choix du CIDR et la récupération
du kubeconfig. Vous savez installer et vérifier un plugin réseau
CNI (Calico) et vous comprenez son rôle fondamental dans
l'architecture réseau de Kubernetes. Vous êtes capable de joindre
des workers au cluster, de vérifier leur intégration et de
diagnostiquer les problèmes courants. Enfin, vous savez configurer
kubectl pour piloter plusieurs clusters et basculer entre eux
selon vos besoins.

Ces compétences correspondent aux exigences du référentiel CDA
en matière de déploiement et d'administration d'infrastructures
conteneurisées.

### Aller plus loin

Pour approfondir vos connaissances sur la construction de
clusters Kubernetes, explorez le projet "Kubernetes the Hard Way"
de Kelsey Hightower, qui vous guide dans la construction d'un
cluster sans aucun outil d'automatisation. Intéressez-vous
également à la mise en haute disponibilité du control plane
(multiple control planes avec etcd distribué) et aux outils
alternatifs comme k3s (Kubernetes allégé) ou kind (Kubernetes
dans Docker) pour d'autres contextes d'utilisation.

### Conseils pour la pratique professionnelle

En entreprise, vous utiliserez rarement `kubeadm` pour créer des
clusters de production : les fournisseurs cloud proposent des
services managés (EKS, GKE, AKS) qui automatisent cette étape.
Cependant, comprendre le processus de bootstrap est essentiel
pour diagnostiquer les problèmes, comprendre les logs et dialoguer
avec les équipes d'infrastructure. Conservez vos scripts de
provisionnement dans un dépôt Git versionné et documentez chaque
étape pour faciliter la reproduction par vos collègues.

### Ressources complémentaires

- Documentation officielle kubeadm :
  https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/
- Documentation Calico :
  https://docs.tigera.io/calico/latest/about/
- Kubernetes the Hard Way :
  https://github.com/kelseyhightower/kubernetes-the-hard-way
- Exercices interactifs Killercoda :
  https://killercoda.com/kubernetes

### Mot de fin

Vous venez de construire un cluster Kubernetes de vos propres
mains. Ce n'est pas anodin : vous comprenez maintenant ce qui se
passe derrière les interfaces simplifiées des cloud providers.
Cette compréhension en profondeur est ce qui distingue un
développeur capable de déployer sur Kubernetes d'un développeur
capable de le maîtriser. Dans le module suivant, vous exploiterez
ce cluster pour découvrir les workloads avancés et les stratégies
de déploiement qui font la puissance de Kubernetes en production.
