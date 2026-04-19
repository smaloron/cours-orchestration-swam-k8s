# Architecture du cluster Kubernetes

## Introduction

Quand vous envoyez une commande à Kubernetes — "déploie 3 réplicas
de mon API" — que se passe-t-il en coulisses ? Qui reçoit la
demande ? Qui décide sur quelle machine placer chaque conteneur ?
Qui surveille que tout fonctionne correctement ?

Pensez à un orchestre symphonique. Le chef d'orchestre (le control
plane) ne joue d'aucun instrument, mais il coordonne tout : il
donne le tempo, indique les entrées, ajuste les nuances. Les
musiciens (les workers) exécutent la musique. Si un musicien
s'arrête de jouer, le chef le remarque et réagit. Chacun a un rôle
précis et l'ensemble fonctionne grâce à une communication constante
entre le chef et ses musiciens.

Cette partie vous donne une vision complète de l'architecture d'un
cluster Kubernetes, composant par composant. Maîtriser cette
architecture est indispensable pour diagnostiquer les problèmes que
vous rencontrerez inévitablement en production.

### Le control plane : le cerveau du cluster

Avez-vous déjà visité une tour de contrôle aérien ? Les
contrôleurs ne pilotent aucun avion, mais sans eux aucun avion ne
décolle ni n'atterrit. Le control plane de Kubernetes fonctionne de
la même manière : il ne fait tourner aucun conteneur applicatif,
mais il prend toutes les décisions qui déterminent où, quand et
comment vos conteneurs s'exécutent.

Le control plane est composé de plusieurs processus qui,
généralement, tournent sur un ou plusieurs nœuds dédiés appelés
"nœuds control plane" (anciennement "masters"). Examinons chaque
composant.

#### kube-apiserver : la porte d'entrée unique

Le kube-apiserver est le composant central de Kubernetes. Toute
communication dans le cluster passe par lui. Quand vous tapez
`kubectl get pods`, votre commande est envoyée au kube-apiserver.
Quand le scheduler décide de placer un pod sur un nœud, il
communique avec le kube-apiserver. Quand le kubelet d'un worker
signale qu'un pod est en cours d'exécution, il le fait via le
kube-apiserver.

Ce composant expose une API REST sur le port 6443 (par défaut),
sécurisée par TLS et protégée par un système d'authentification et
d'autorisation (RBAC). Toutes les interactions — qu'elles viennent
d'un utilisateur, d'un autre composant du cluster ou d'un outil
externe — passent par cette API.

Le kube-apiserver est le seul composant qui communique directement
avec etcd (la base de données du cluster). Cette conception en
étoile simplifie la sécurisation : il suffit de protéger un seul
point d'accès à l'état du cluster.

#### etcd : la mémoire du cluster

Si le kube-apiserver est la porte d'entrée, etcd est le coffre-fort
qui conserve tout l'état du cluster. C'est une base de données
clé-valeur distribuée, conçue pour être hautement disponible et
cohérente.

Qu'y a-t-il dans etcd ? Tout. La liste des nœuds, la définition de
chaque pod, le nombre de réplicas souhaité pour chaque déploiement,
les secrets, les configurations réseau, les règles RBAC — tout
l'état déclaratif du cluster est stocké dans etcd.

etcd utilise l'algorithme de consensus Raft (le même que Docker
Swarm pour ses managers) pour garantir la cohérence des données
entre ses réplicas. En production, on déploie généralement 3 ou 5
instances d'etcd pour assurer la haute disponibilité.

> **Rappel Swarm** : Dans Docker Swarm, vous avez vu que les
> managers utilisent Raft pour maintenir l'état du cluster. Le
> principe est identique ici, mais la responsabilité est isolée
> dans etcd, un composant dédié et indépendant.

#### kube-scheduler : le répartiteur de charge

Quand un nouveau pod doit être créé et qu'aucun nœud ne lui a
encore été assigné, c'est le kube-scheduler qui entre en jeu. Son
rôle : choisir le nœud le plus approprié pour héberger ce pod.

Le scheduler prend sa décision en évaluant plusieurs critères :
les ressources disponibles sur chaque nœud (CPU, mémoire), les
contraintes d'affinité ou d'anti-affinité définies dans le
manifeste du pod, les labels des nœuds, les taints et tolerations,
et les limites de ressources.

Le processus se déroule en deux phases. D'abord le filtrage : le
scheduler élimine tous les nœuds qui ne répondent pas aux
contraintes (pas assez de mémoire, label manquant, taint
incompatible). Ensuite le scoring : parmi les nœuds restants, il
attribue un score à chacun et choisit celui qui obtient le meilleur
résultat.

#### kube-controller-manager : le gardien de l'état désiré

Le kube-controller-manager regroupe plusieurs boucles de contrôle
(controllers) qui surveillent en permanence l'état du cluster et
agissent pour que l'état réel converge vers l'état désiré.

Chaque controller est responsable d'un type d'objet. Le Deployment
controller s'assure que le bon nombre de ReplicaSets existe. Le
ReplicaSet controller vérifie que le bon nombre de pods tourne. Le
Node controller surveille l'état des nœuds et réagit quand l'un
d'eux devient injoignable. Le Job controller gère les tâches
ponctuelles.

Ce mécanisme de réconciliation permanente est au coeur de
Kubernetes. Vous déclarez "je veux 3 réplicas de mon API", et les
controllers se chargent d'atteindre et de maintenir cet état, quoi
qu'il arrive.

#### cloud-controller-manager : le pont vers le cloud

Ce composant optionnel n'est présent que dans les clusters hébergés
chez un fournisseur cloud (AWS, Azure, GCP). Il fait le lien entre
les concepts Kubernetes et les ressources cloud : quand vous créez
un Service de type LoadBalancer, c'est le cloud-controller-manager
qui provisionne un load balancer chez votre fournisseur.

Dans un cluster on-premise (comme celui que vous allez construire
avec Multipass), ce composant n'est pas utilisé.

```mermaid
graph TB
    subgraph "Control Plane"
        API["kube-apiserver<br/>(API REST - port 6443)"]
        ETCD["etcd<br/>(base clé-valeur)"]
        SCHED["kube-scheduler<br/>(placement des pods)"]
        CTRL["kube-controller-manager<br/>(boucles de contrôle)"]
        CLOUD["cloud-controller-manager<br/>(optionnel - cloud)"]
    end

    API <--> ETCD
    SCHED --> API
    CTRL --> API
    CLOUD --> API

    USER["kubectl / API client"] --> API
```

#### Exemple pratique {id="exemple-control-plane"}

Pour mieux comprendre l'interaction entre ces composants, suivons
le parcours d'une demande simple : vous tapez
`kubectl scale deployment api --replicas=5`.

1. `kubectl` envoie la requête HTTP au **kube-apiserver**
2. Le kube-apiserver **valide** la requête (authentification, RBAC)
3. Le kube-apiserver **met à jour** la définition du Deployment
   dans **etcd** : le champ `replicas` passe à 5
4. Le **Deployment controller** (dans le kube-controller-manager)
   détecte que l'état désiré a changé et met à jour le ReplicaSet
5. Le **ReplicaSet controller** constate qu'il manque des pods et
   crée les définitions des nouveaux pods (sans nœud assigné)
6. Le **kube-scheduler** repère les pods non assignés et choisit
   un nœud pour chacun
7. Les **kubelets** des nœuds choisis récupèrent les specs des pods
   via l'API et lancent les conteneurs

```mermaid
sequenceDiagram
    participant U as kubectl
    participant A as kube-apiserver
    participant E as etcd
    participant C as controller-manager
    participant S as kube-scheduler
    participant K as kubelet (worker)

    U->>A: PATCH /apis/.../deployments/api<br/>(replicas: 5)
    A->>E: Écriture état désiré
    E-->>A: OK
    A-->>U: 200 OK
    C->>A: Watch : Deployment modifié
    C->>A: Mise à jour ReplicaSet
    C->>A: Création pods manquants
    S->>A: Watch : pods non assignés
    S->>A: Assignation nœud pour chaque pod
    K->>A: Watch : nouveau pod assigné
    K->>K: Démarrage du conteneur
    K->>A: Statut : pod Running
```

### Le data plane : la force de travail

Si le control plane est le cerveau, le data plane est le corps. Ce
sont les nœuds workers qui exécutent réellement vos conteneurs
applicatifs. Chaque nœud worker fait tourner deux composants
essentiels et un runtime de conteneurs.

#### kubelet : l'agent local

Le kubelet est un agent qui s'exécute sur chaque nœud du cluster
(y compris les nœuds control plane dans la plupart des
configurations). Son rôle est de s'assurer que les conteneurs
décrits dans les spécifications des pods sont en cours d'exécution
et en bonne santé.

Le kubelet "surveille" le kube-apiserver via un mécanisme de watch.
Dès qu'un pod lui est assigné, il demande au runtime de conteneurs
de le démarrer. Il exécute ensuite les probes de santé (liveness,
readiness) et rapporte l'état du pod à l'API.

Si un conteneur plante, c'est le kubelet qui le redémarre
localement (selon la politique de redémarrage configurée). C'est
l'équivalent du mécanisme de self-healing que vous avez vu dans
Swarm, mais au niveau du nœud.

#### kube-proxy : le routeur réseau

Le kube-proxy s'exécute sur chaque nœud et gère les règles réseau
qui permettent la communication avec les pods. Quand vous créez un
Service Kubernetes, c'est kube-proxy qui met en place les règles de
routage pour que le trafic destiné au Service soit correctement
réparti entre les pods cibles.

kube-proxy peut fonctionner dans plusieurs modes : iptables (par
défaut), IPVS (pour de meilleures performances à grande échelle) ou
userspace (ancien mode, peu utilisé).

> **Parallèle Swarm** : Le kube-proxy joue un rôle comparable au
> routing mesh de Swarm, mais avec plus de flexibilité dans les
> modes de fonctionnement et le contrôle du routage.

#### Container runtime : le moteur d'exécution

Kubernetes ne lance pas les conteneurs directement. Il délègue cette
tâche à un runtime de conteneurs compatible avec la Container
Runtime Interface (CRI). Le runtime standard est containerd,
également utilisé par Docker sous le capot.

Depuis Kubernetes 1.24, le support direct de Docker (via
dockershim) a été supprimé. Kubernetes utilise désormais containerd
ou CRI-O directement. Cela ne change rien pour vos images : les
images Docker standards fonctionnent parfaitement, car elles
respectent le format OCI (Open Container Initiative).

```mermaid
graph TB
    subgraph "Nœud Worker"
        KL["kubelet<br/>(agent local)"]
        KP["kube-proxy<br/>(règles réseau)"]
        CR["containerd<br/>(runtime conteneurs)"]
        
        subgraph "Pods en exécution"
            P1["Pod A"]
            P2["Pod B"]
            P3["Pod C"]
        end

        KL --> CR
        CR --> P1
        CR --> P2
        CR --> P3
    end

    API2["kube-apiserver"] <--> KL
    API2 <--> KP
```

### Vue d'ensemble de l'architecture

Maintenant que vous connaissez chaque composant, assemblons le
puzzle complet. Un cluster Kubernetes typique se compose d'un ou
plusieurs nœuds control plane et d'un ou plusieurs nœuds workers.
Toute communication passe par le kube-apiserver, sécurisée par des
certificats TLS.

```mermaid
graph TB
    subgraph "Control Plane (nœud cp)"
        API["kube-apiserver"]
        ETCD["etcd"]
        SCHED["kube-scheduler"]
        CCM["controller-manager"]
        API <--> ETCD
        SCHED --> API
        CCM --> API
    end

    subgraph "Worker 1"
        K1["kubelet"]
        KP1["kube-proxy"]
        CR1["containerd"]
        PA["Pod App"]
        PB["Pod API"]
    end

    subgraph "Worker 2"
        K2["kubelet"]
        KP2["kube-proxy"]
        CR2["containerd"]
        PC["Pod API"]
        PD["Pod BDD"]
    end

    K1 <--> API
    K2 <--> API
    KP1 <--> API
    KP2 <--> API

    CLIENT["Utilisateur / kubectl"] --> API
```

La communication entre le kubelet et l'apiserver est bidirectionnelle
et sécurisée par TLS mutuel. Le fichier kubeconfig, que vous
configurerez dans les prochains modules, contient les certificats
et l'adresse du cluster nécessaires pour que `kubectl` se connecte
à l'apiserver.

#### Exercice 1

Un collègue vous dit : "Mon pod est bloqué en status `Pending`
depuis 10 minutes." En vous basant sur l'architecture que vous
venez d'étudier, identifiez les deux composants les plus
probablement impliqués dans ce problème et proposez une hypothèse
pour chacun.

##### Correction exercice 1 {collapsible="true"}

Un pod en status `Pending` signifie qu'il a été accepté par le
cluster mais n'a pas encore été assigné à un nœud ou ne peut pas
démarrer sur le nœud assigné. Les deux composants clés à examiner
sont :

1. **kube-scheduler** : Si aucun nœud n'a été assigné au pod (le
   champ `nodeName` est vide dans la description du pod), c'est
   probablement un problème de scheduling. Le scheduler n'a trouvé
   aucun nœud répondant aux contraintes du pod. Hypothèse :
   ressources insuffisantes (pas assez de CPU ou de mémoire
   disponible sur les nœuds) ou contrainte de placement
   impossible à satisfaire (label de nœud manquant, taint sans
   toleration correspondante).

2. **kubelet** : Si un nœud a été assigné mais le pod reste
   `Pending`, le kubelet du nœud cible rencontre peut-être un
   problème pour démarrer le conteneur. Hypothèse : l'image Docker
   ne peut pas être tirée (erreur de registry, image inexistante,
   secret d'authentification manquant) ou un volume demandé ne peut
   pas être monté.

Pour diagnostiquer, la commande `kubectl describe pod <nom>` est
votre meilleur allié : la section `Events` en bas de la sortie
indiquera précisément l'étape qui bloque.

#### Exercice 2

Dessinez de mémoire (sur papier ou dans un outil de diagramme)
l'architecture d'un cluster Kubernetes avec 1 nœud control plane et
2 workers. Placez chaque composant au bon endroit et indiquez les
flux de communication principaux. Comparez ensuite avec le schéma
du cours.

##### Correction exercice 2 {collapsible="true"}

Votre diagramme devrait contenir les éléments suivants :

**Sur le nœud control plane :**
- kube-apiserver (au centre, point de communication principal)
- etcd (connecté uniquement au kube-apiserver)
- kube-scheduler (connecté au kube-apiserver)
- kube-controller-manager (connecté au kube-apiserver)

**Sur chaque nœud worker :**
- kubelet (connecté au kube-apiserver)
- kube-proxy (connecté au kube-apiserver)
- containerd (runtime, géré par le kubelet)
- Les pods applicatifs (gérés par containerd)

**Flux de communication principaux :**
- Tous les composants communiquent exclusivement avec le
  kube-apiserver (architecture en étoile)
- Le kube-apiserver est le seul à communiquer avec etcd
- Les connexions sont bidirectionnelles et sécurisées par TLS
- kubectl (depuis l'extérieur) se connecte au kube-apiserver

Le point clé à retenir : etcd n'est jamais contacté directement
par un autre composant que le kube-apiserver. C'est un choix
architectural fondamental pour la sécurité et la simplicité.

## Exercice final

Vous venez de rejoindre une équipe qui gère un cluster Kubernetes
en production. Un incident se produit : plusieurs pods sont
redémarrés en boucle sur le worker-2, tandis que le worker-1
fonctionne parfaitement. Le control plane semble opérationnel
(vous pouvez exécuter `kubectl get nodes` sans problème).

Rédigez un plan de diagnostic en 4 étapes, en indiquant pour chaque
étape : le composant que vous vérifiez, la commande ou l'action que
vous effectuez, et ce que vous cherchez à identifier.

### Correction exercice final {collapsible="true"}

Voici un plan de diagnostic structuré pour cet incident :

**Étape 1 — Vérifier l'état des pods sur worker-2**

Composant visé : les pods eux-mêmes.

```bash
# Lister les pods sur worker-2 spécifiquement
kubectl get pods --all-namespaces \
  --field-selector spec.nodeName=worker-2
# Examiner les événements d'un pod en CrashLoopBackOff
kubectl describe pod <nom-du-pod> -n <namespace>
```

On cherche à identifier si les redémarrages sont liés à un
problème applicatif (code qui plante) ou à un problème
d'infrastructure (ressources, volumes).

**Étape 2 — Vérifier l'état du nœud worker-2**

Composant visé : le kubelet.

```bash
# État du nœud et ses conditions
kubectl describe node worker-2
# Vérifier les logs du kubelet sur le nœud
# (en SSH sur worker-2)
journalctl -u kubelet --since "1 hour ago"
```

On cherche des conditions anormales : `MemoryPressure`,
`DiskPressure`, `PIDPressure`, ou `NotReady`. Les logs du kubelet
peuvent révéler des problèmes de communication avec l'apiserver
ou des erreurs du runtime containerd.

**Étape 3 — Vérifier le runtime de conteneurs**

Composant visé : containerd sur worker-2.

```bash
# En SSH sur worker-2
systemctl status containerd
crictl ps -a
crictl logs <container-id>
```

On cherche des erreurs du runtime : impossibilité de créer des
conteneurs, problèmes de système de fichiers, ou manque d'espace
disque.

**Étape 4 — Vérifier les ressources système**

Composant visé : le système d'exploitation du nœud.

```bash
# En SSH sur worker-2
df -h          # Espace disque
free -h        # Mémoire disponible
top            # Charge CPU et processus
dmesg | tail   # Messages noyau récents
```

On cherche un épuisement des ressources système (disque plein,
mémoire saturée, OOM killer actif) qui expliquerait pourquoi les
conteneurs redémarrent spécifiquement sur ce nœud.

Ce plan suit une logique descendante : des symptômes visibles
(pods) vers la cause racine (infrastructure). Chaque étape
permet d'affiner le diagnostic et d'orienter la suivante.

## Conclusion de la partie

Vous connaissez maintenant chaque rouage du cluster Kubernetes. Le
control plane (kube-apiserver, etcd, kube-scheduler,
kube-controller-manager) prend les décisions, tandis que le data
plane (kubelet, kube-proxy, containerd) les exécute. Toute
communication transite par le kube-apiserver, le point central de
l'architecture.

Cette compréhension architecturale n'est pas un luxe théorique.
Elle est la base de tout diagnostic en production : quand un pod ne
démarre pas, quand un service n'est pas joignable, quand un nœud
disparaît, savoir quel composant est responsable de quoi vous fait
gagner un temps précieux.

Dans la prochaine partie, nous allons découvrir les objets
fondamentaux avec lesquels vous interagirez au quotidien : Pod,
ReplicaSet, Deployment, Service et Namespace.
