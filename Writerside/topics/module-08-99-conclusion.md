# Conclusion

Au fil de ce module, vous avez parcouru un chemin considérable :
d'un cluster Kubernetes activé en un clic dans Docker Desktop
jusqu'au déploiement d'une architecture multi-services complète,
avec gestion des mises à jour, communication inter-services par
DNS et contrôle des ressources par namespace.

Vous avez d'abord activé le cluster intégré à Docker Desktop et
installé les outils qui rendent le travail quotidien avec kubectl
plus fluide (partie 8.1). Vous avez ensuite déployé vos premiers
Pods, appris à les inspecter et à les diagnostiquer avec `get`,
`describe`, `logs` et `exec` (partie 8.2). Les Deployments vous
ont apporté la réplication, les rolling updates et les rollbacks
(partie 8.3). Les Services ont résolu le problème de l'exposition
et de la communication entre microservices grâce au DNS interne
(partie 8.4). Enfin, les Namespaces et les quotas vous ont montré
comment organiser et contrôler un cluster partagé (partie 8.5).

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande permet de vérifier les
composants système du cluster Kubernetes ?

A. `kubectl get pods`
B. `kubectl get pods -n kube-system`
C. `kubectl get system`
D. `kubectl cluster-status`

**Question 2** : Lors d'un rolling update, quel paramètre
garantit qu'aucun Pod ne sera indisponible pendant la mise à
jour ?

A. `maxSurge: 0`
B. `maxUnavailable: 1`
C. `maxUnavailable: 0`
D. `strategy: Recreate`

**Question 3** : Comment un Pod du namespace `app` peut-il
joindre un Service nommé `database` dans le namespace `data` ?

A. `database`
B. `database.data`
C. `database.data.svc.cluster.local`
D. Les réponses B et C sont correctes

**Question 4** : Que se passe-t-il quand un ResourceQuota est
actif dans un namespace et qu'un Pod est créé sans spécifier de
requests/limits ?

A. Le Pod est créé avec des valeurs par défaut de 100m CPU
B. Le Pod est rejeté, sauf si un LimitRange fournit des defaults
C. Le Pod est créé sans limites de ressources
D. Le ResourceQuota est automatiquement désactivé

**Question 5** : Quel type de Service permet d'accéder à une
application depuis l'extérieur du cluster sur Docker Desktop ?

A. ClusterIP
B. ExternalName
C. NodePort
D. InternalLB

### Questions ouvertes

**Question 1** : Expliquez la différence entre un Pod et un
Deployment. Pourquoi ne déploie-t-on presque jamais un Pod seul
en production ?

**Question 2** : Décrivez le mécanisme du rolling update dans
Kubernetes. Que se passe-t-il si la nouvelle version d'une image
ne démarre pas correctement ?

**Question 3** : Un collègue déploie toutes ses applications
dans le namespace `default` sans quotas ni LimitRange. Quels
risques cela pose-t-il, et quelles recommandations lui
feriez-vous ?

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

Les composants système de Kubernetes (API server, etcd,
scheduler, CoreDNS, kube-proxy) tournent dans le namespace
`kube-system`. La commande `kubectl get pods` sans flag `-n`
ne montre que le namespace `default`. Il faut donc utiliser
`kubectl get pods -n kube-system` pour voir les pods système.

#### Réponse 2 : **C**

Le paramètre `maxUnavailable: 0` indique à Kubernetes de ne
jamais réduire le nombre de Pods disponibles en dessous du
nombre de réplicas désiré. Combiné avec un `maxSurge` d'au
moins 1, cela garantit que les nouveaux Pods sont prêts avant
que les anciens ne soient supprimés.

#### Réponse 3 : **D**

Les deux formes fonctionnent. Le nom court
`database.data` est un raccourci pour le FQDN complet
`database.data.svc.cluster.local`. Le raccourci simple
`database` (sans namespace) ne fonctionnerait que si le Pod
appelant se trouvait dans le même namespace `data`.

#### Réponse 4 : **B**

Quand un ResourceQuota avec des contraintes CPU/mémoire est
actif, Kubernetes exige que chaque Pod spécifie ses requests
et limits. Si un LimitRange avec des valeurs `default` et
`defaultRequest` est configuré dans le même namespace, ces
valeurs sont injectées automatiquement dans les Pods qui n'en
spécifient pas. Sans LimitRange, le Pod est rejeté.

#### Réponse 5 : **C**

Le Service de type NodePort ouvre un port (plage 30000-32767)
sur chaque nœud du cluster. Sur Docker Desktop, le nœud unique
est accessible via `localhost`, donc un Service NodePort est
accessible depuis le navigateur de la machine hôte. Le
ClusterIP n'est accessible que depuis l'intérieur du cluster.

### Réponses aux questions ouvertes

#### Réponse 1

Un Pod est la plus petite unité déployable dans Kubernetes : il
contient un ou plusieurs conteneurs qui partagent la même
adresse IP et les mêmes volumes. Un Deployment est un objet de
niveau supérieur qui gère un ReplicaSet, lequel gère des Pods.

On ne déploie pas un Pod seul en production car il n'offre
aucune garantie de disponibilité. Si le Pod tombe (crash du
conteneur, panne du nœud), rien ne le remplace. Le Deployment
résout ce problème en maintenant en permanence le nombre désiré
de réplicas, en gérant les mises à jour progressives et en
offrant un mécanisme de rollback.

#### Réponse 2

Lors d'un rolling update, Kubernetes crée un nouveau ReplicaSet
avec la nouvelle version de l'image. Il augmente progressivement
le nombre de Pods dans le nouveau ReplicaSet tout en réduisant
celui de l'ancien, en respectant les paramètres `maxSurge` et
`maxUnavailable`.

Si la nouvelle version ne démarre pas (image inexistante, crash
au lancement), les nouveaux Pods restent en état d'erreur
(`ImagePullBackOff`, `CrashLoopBackOff`). Kubernetes ne
supprime pas les anciens Pods fonctionnels tant que les nouveaux
ne sont pas prêts. Le déploiement reste bloqué dans un état
intermédiaire. L'opérateur peut alors effectuer un rollback
avec `kubectl rollout undo` pour restaurer la version
précédente.

#### Réponse 3

Déployer tout dans le namespace `default` sans quotas ni
LimitRange pose plusieurs risques. Premièrement, l'absence
d'isolation : toutes les ressources se mélangent, rendant la
gestion et la visibilité difficiles. Deuxièmement, un
Deployment mal configuré pourrait consommer toutes les
ressources CPU et mémoire du cluster, affectant les autres
applications. Troisièmement, la suppression accidentelle est
plus risquée car toutes les ressources sont au même endroit.

Les recommandations seraient de créer des namespaces par
environnement (`dev`, `staging`, `production`) ou par projet,
d'appliquer des ResourceQuotas pour plafonner la consommation
de chaque namespace, et de définir des LimitRanges pour
garantir que chaque Pod a des limites par défaut même si le
développeur oublie de les spécifier.

## Conclusion du module

### Ce que vous avez appris

Au cours de ce module, vous avez acquis les compétences
fondamentales pour travailler avec Kubernetes au quotidien.
Vous savez activer et configurer un cluster local, écrire des
manifestes YAML pour différents types d'objets, et maîtriser
le cycle de vie complet d'un déploiement.

Reprenons les objectifs du module :

- **Activer le cluster Kubernetes Docker Desktop** : vous savez
  l'activer, vérifier son état, et naviguer entre les contextes
  kubectl (partie 8.1).
- **Déployer et inspecter des Pods** : vous maîtrisez l'écriture
  de manifestes, les commandes `get`, `describe`, `logs`, `exec`
  et le port-forwarding (partie 8.2).
- **Gérer les Deployments** : vous savez créer des Deployments
  avec réplicas, effectuer des rolling updates et des rollbacks
  (partie 8.3).
- **Exposer les applications via les Services** : vous comprenez
  ClusterIP, NodePort et le DNS interne du cluster (partie 8.4).
- **Organiser avec les Namespaces** : vous savez créer des
  namespaces, appliquer des quotas et des LimitRanges
  (partie 8.5).

### Aller plus loin

Ce module vous a donné les bases sur un cluster mono-nœud. Dans
le module suivant, vous construirez un vrai cluster multi-nœuds
avec kubeadm sur Multipass, ce qui vous exposera aux enjeux de
la communication inter-nœuds, du scheduling et de la tolérance
aux pannes. Par la suite, vous découvrirez les workloads avancés
(DaemonSet, StatefulSet, Jobs), les Ingress, le stockage
persistant et la sécurité.

### Conseils pour la pratique professionnelle

Gardez l'habitude de toujours spécifier des `resources`
(requests et limits) dans vos manifestes, même en développement.
Cela vous évitera des surprises en production. Utilisez des
namespaces dès le début de vos projets : la discipline
d'organisation est plus facile à adopter tôt qu'à imposer
rétroactivement. Versionnez vos manifestes YAML dans Git aux
côtés de votre code applicatif — c'est la première étape vers
le GitOps.

### Ressources complémentaires

- Documentation officielle Kubernetes :
  https://kubernetes.io/docs/home/
- Tutoriel interactif Kubernetes :
  https://kubernetes.io/docs/tutorials/
- Exercices pratiques en ligne : https://killercoda.com/
- Kubectl Cheat Sheet :
  https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- Docker Desktop Kubernetes documentation :
  https://docs.docker.com/desktop/kubernetes/

### Mot de fin

Vous venez de franchir une étape importante : vous savez
déployer, exposer et gérer des applications sur Kubernetes.
Le chemin est encore long — Kubernetes est un outil vaste —
mais les fondations sont solides. Chaque concept que vous avez
appris dans ce module sera utilisé et approfondi dans les
modules suivants. Continuez à pratiquer, à expérimenter, et
surtout à casser des choses dans votre cluster local : c'est
en comprenant les pannes qu'on apprend le mieux à les éviter.
