# Activation du cluster Kubernetes local

## Introduction

Avant de pouvoir déployer quoi que ce soit sur Kubernetes, il faut
disposer d'un cluster fonctionnel. Dans un contexte professionnel,
ce cluster est hébergé dans le cloud ou sur des serveurs dédiés.
Mais pour apprendre, développer et tester, rien ne vaut un cluster
local.

Pensez à votre éditeur de code : vous n'écrivez pas directement
sur le serveur de production. Vous travaillez en local, vous testez,
puis vous déployez. Kubernetes local suit la même logique : c'est
votre bac à sable personnel, prêt en quelques clics grâce à Docker
Desktop.

Dans cette partie, nous allons activer le cluster Kubernetes intégré
à Docker Desktop, vérifier qu'il fonctionne, puis installer
quelques outils qui vous feront gagner un temps précieux au
quotidien.

### Activation de Kubernetes dans Docker Desktop

Vous utilisez déjà Docker Desktop pour construire et exécuter vos
conteneurs. Ce que vous ne savez peut-être pas, c'est qu'un cluster
Kubernetes complet sommeille à l'intérieur, prêt à être activé.

Comment passer de Docker seul à Docker + Kubernetes en un instant ?
Docker Desktop embarque tous les composants nécessaires : l'API
server, etcd, le scheduler, le controller manager, kubelet et
kube-proxy. Tout est préconfiguré pour fonctionner sur un seul
nœud.

Pour activer Kubernetes dans Docker Desktop, suivez cette
procédure :

<procedure>
<step>
Ouvrez Docker Desktop et accédez aux paramètres
(icône engrenage en haut à droite).
</step>
<step>
Dans le menu latéral, cliquez sur <strong>Kubernetes</strong>.
</step>
<step>
Cochez la case <strong>Enable Kubernetes</strong>.
</step>
<step>
Cliquez sur <strong>Apply & Restart</strong>. Docker Desktop va
télécharger les images système nécessaires et démarrer le cluster.
Cette opération peut prendre quelques minutes lors de la première
activation.
</step>
<step>
Attendez que l'indicateur Kubernetes passe au vert dans la barre
d'état de Docker Desktop (en bas à gauche).
</step>
</procedure>

Une fois activé, Docker Desktop crée automatiquement un contexte
kubectl nommé `docker-desktop` et le configure comme contexte
actif. Vous pouvez vérifier que tout fonctionne avec les commandes
suivantes :

```bash
# Vérifier les informations du cluster
kubectl cluster-info

# Résultat attendu :
# Kubernetes control plane is running at
#   https://127.0.0.1:6443
# CoreDNS is running at
#   https://127.0.0.1:6443/api/v1/namespaces/
#   kube-system/services/kube-dns:dns/proxy
```

```bash
# Lister les nœuds du cluster
kubectl get nodes

# Résultat attendu :
# NAME             STATUS   ROLES           AGE   VERSION
# docker-desktop   Ready    control-plane   1m    v1.31.x
```

Vous remarquerez qu'il n'y a qu'un seul nœud : `docker-desktop`.
Ce nœud joue à la fois le rôle de control plane et de worker.
C'est suffisant pour apprendre et développer, mais nous verrons
dans le module suivant comment construire un vrai cluster
multi-nœuds.

```mermaid
graph TB
    subgraph "Docker Desktop"
        subgraph "Control Plane"
            API["kube-apiserver"]
            ETCD["etcd"]
            SCHED["kube-scheduler"]
            CM["controller-manager"]
        end
        subgraph "Data Plane (même nœud)"
            KUBELET["kubelet"]
            PROXY["kube-proxy"]
            CR["containerd"]
        end
        API --> ETCD
        API --> SCHED
        API --> CM
        API --> KUBELET
        KUBELET --> CR
    end
    USER["kubectl (votre terminal)"] --> API
```

<tip>
Si l'activation échoue ou reste bloquée, essayez de réinitialiser
le cluster via Settings → Kubernetes → Reset Kubernetes Cluster.
Vous pouvez aussi consulter les logs de Docker Desktop pour
diagnostiquer le problème.
</tip>

#### Exemple pratique {id="exemple-verification-cluster"}

Vérifions que tous les composants système du cluster sont
opérationnels en inspectant les pods du namespace `kube-system` :

```bash
# Lister les pods système
kubectl get pods -n kube-system

# Résultat attendu (les noms exacts varient) :
# NAME                                 READY   STATUS
# coredns-xxxxx-xxxxx                  1/1     Running
# coredns-xxxxx-xxxxx                  1/1     Running
# etcd-docker-desktop                  1/1     Running
# kube-apiserver-docker-desktop        1/1     Running
# kube-controller-manager-docker-...   1/1     Running
# kube-proxy-xxxxx                     1/1     Running
# kube-scheduler-docker-desktop        1/1     Running
# vpnkit-controller                    1/1     Running
```

Tous les pods doivent être en état `Running`. Si certains sont en
`Pending` ou `CrashLoopBackOff`, patientez quelques minutes ou
redémarrez Docker Desktop.

### Exploration du contexte docker-desktop

Vous vous demandez peut-être : qu'est-ce qu'un "contexte" kubectl ?
Quand vous avez plusieurs clusters (local, staging, production),
comment kubectl sait-il auquel s'adresser ?

Le fichier `~/.kube/config` (appelé **kubeconfig**) contient la
liste de tous vos clusters, les identifiants pour s'y connecter,
et le contexte actif. Un contexte associe un cluster, un
utilisateur et un namespace par défaut.

```bash
# Voir le contexte actif
kubectl config current-context
# Résultat : docker-desktop

# Lister tous les contextes disponibles
kubectl config get-contexts

# Résultat :
# CURRENT   NAME             CLUSTER          AUTHINFO   NAMESPACE
# *         docker-desktop   docker-desktop   docker...
```

L'étoile (`*`) indique le contexte actuellement actif. Lorsque
vous aurez plusieurs clusters, vous basculerez de l'un à l'autre
avec :

```bash
# Changer de contexte
kubectl config use-context docker-desktop
```

<note>
Le fichier kubeconfig se trouve à l'emplacement
<code>~/.kube/config</code> sur macOS et Linux, et
<code>%USERPROFILE%\.kube\config</code> sur Windows. Docker Desktop
le crée et le met à jour automatiquement.
</note>

### Installation des compléments

Travailler avec kubectl au quotidien peut devenir fastidieux si
vous tapez les commandes complètes à chaque fois. Quelques outils
vous feront gagner un temps précieux.

Avez-vous déjà remarqué comme les développeurs expérimentés tapent
leurs commandes à une vitesse impressionnante ? Ce n'est pas qu'ils
tapent plus vite — c'est qu'ils utilisent des raccourcis et des
outils adaptés. Voyons lesquels installer pour Kubernetes.

#### L'autocomplétion kubectl

L'autocomplétion permet de compléter les commandes, les noms de
ressources et les options avec la touche Tab :

```bash
# Pour Bash (Linux / macOS avec Bash)
echo 'source <(kubectl completion bash)' \
  >> ~/.bashrc
source ~/.bashrc

# Pour Zsh (macOS par défaut)
echo 'source <(kubectl completion zsh)' \
  >> ~/.zshrc
source ~/.zshrc
```

Vous pouvez aussi créer un alias court pour kubectl :

```bash
# Alias k pour kubectl
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -o default -F __start_kubectl k' \
  >> ~/.bashrc
source ~/.bashrc

# Désormais : k get pods == kubectl get pods
```

#### kubectx et kubens

Ces deux utilitaires simplifient le changement de contexte et de
namespace :

```bash
# Installation sur macOS
brew install kubectx

# Installation sur Linux (via krew)
kubectl krew install ctx
kubectl krew install ns
```

Utilisation :

```bash
# Changer de contexte rapidement
kubectx docker-desktop

# Changer de namespace par défaut
kubens kube-system
# Désormais, kubectl get pods affiche
# les pods de kube-system

# Revenir au namespace default
kubens default
```

```mermaid
graph LR
    subgraph "Outils kubectl"
        KC["kubectx"]
        KN["kubens"]
        AUTO["autocomplétion"]
        ALIAS["alias k=kubectl"]
    end
    KC -->|"change de cluster"| CTX["Contexte actif"]
    KN -->|"change de namespace"| NS["Namespace actif"]
    AUTO -->|"complète avec Tab"| CMD["Commandes kubectl"]
    ALIAS -->|"raccourci"| CMD
```

#### Exercice 1

Activez Kubernetes dans Docker Desktop si ce n'est pas déjà fait,
puis répondez aux questions suivantes en utilisant kubectl :

1. Combien de nœuds composent votre cluster ?
2. Quelle version de Kubernetes est installée ?
3. Combien de pods tournent dans le namespace `kube-system` ?
4. Quel est le nom de votre contexte actif ?

Installez ensuite l'autocomplétion kubectl pour votre shell et
testez-la en tapant `kubectl get p` puis Tab.

##### Correction exercice 1 {collapsible="true"}

Voici les commandes et réponses attendues :

```bash
# 1. Nombre de nœuds
kubectl get nodes
# Réponse : 1 nœud (docker-desktop)

# 2. Version de Kubernetes
kubectl version --short
# La version s'affiche dans le champ
# Server Version (ex: v1.31.2)
# On peut aussi lire la colonne VERSION de
# kubectl get nodes

# 3. Pods dans kube-system
kubectl get pods -n kube-system
# Compter les lignes (typiquement 7-9 pods)
# Ou plus directement :
kubectl get pods -n kube-system --no-headers \
  | wc -l

# 4. Contexte actif
kubectl config current-context
# Réponse : docker-desktop
```

Pour l'autocomplétion, après avoir exécuté la commande
d'installation correspondant à votre shell, tapez
`kubectl get p` puis Tab : vous devriez voir apparaître les
suggestions `pods`, `persistentvolumes`,
`persistentvolumeclaims`, etc.

## Conclusion de la partie

Vous disposez maintenant d'un cluster Kubernetes local
pleinement fonctionnel, activé en quelques clics dans Docker
Desktop. Vous savez vérifier l'état du cluster, explorer les
composants système, et vous avez installé les outils qui
rendront votre travail quotidien avec kubectl bien plus fluide.
Le contexte `docker-desktop` est votre point d'entrée : c'est
à travers lui que toutes vos commandes kubectl atteindront le
cluster. Dans la prochaine partie, nous allons enfin déployer
notre premier objet Kubernetes : un Pod.
