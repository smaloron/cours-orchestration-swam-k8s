# Préparation des machines virtuelles

## Introduction

Avant de construire un immeuble, il faut préparer le terrain :
niveler le sol, couler les fondations, s'assurer que les
raccordements en eau et électricité sont prêts. Construire un
cluster Kubernetes multi-noeuds suit exactement la même logique.
Chaque machine virtuelle doit disposer de tous les outils et
configurations nécessaires avant de pouvoir accueillir les
composants Kubernetes. Dans cette partie, vous allez préparer
trois VM Ubuntu avec Multipass en automatisant l'installation
de tous les prérequis grâce à cloud-init.

Si vous avez suivi le module 2 sur Multipass, vous savez déjà
créer et gérer des VM. Ici, nous allons aller plus loin en
préparant un fichier cloud-init spécifiquement conçu pour
Kubernetes, qui automatise toutes les étapes fastidieuses de
configuration système.

### Les prérequis système de Kubernetes

Pourquoi Kubernetes impose-t-il autant de prérequis avant même
de pouvoir s'installer ? Pensez à un orchestre symphonique : avant
le concert, chaque musicien doit avoir son instrument accordé,
sa partition, et connaître le tempo. Si un seul violon est
désaccordé, toute la symphonie en souffre. De la même manière,
Kubernetes a besoin que chaque noeud soit configuré de façon
précise pour garantir le bon fonctionnement du cluster.

Les prérequis se répartissent en quatre catégories principales.
Premièrement, le **runtime de conteneurs**. Kubernetes ne
construit ni n'exécute directement les conteneurs. Il délègue
cette responsabilité à un runtime compatible avec la norme CRI
(Container Runtime Interface). Le runtime le plus courant est
`containerd`, qui est d'ailleurs installé avec Docker. C'est
lui qui se charge de télécharger les images, de créer les
conteneurs et de les superviser au niveau système.

Deuxièmement, les **outils kubeadm, kubelet et kubectl**.
`kubeadm` est l'outil d'amorçage du cluster : il initialise le
control plane et génère les tokens permettant aux workers de
rejoindre le cluster. `kubelet` est l'agent qui tourne sur chaque
noeud et qui reçoit les instructions du control plane pour lancer
ou arrêter des pods. `kubectl` est le client en ligne de commande
qui vous permet de dialoguer avec l'API server.

Troisièmement, la **désactivation du swap**. C'est une exigence
stricte de `kubelet` : si le swap est activé, `kubelet` refuse de
démarrer. La raison est technique : Kubernetes gère finement la
mémoire allouée à chaque pod via les `requests` et `limits`. Si
le système d'exploitation utilise du swap, les garanties de
mémoire deviennent imprévisibles et le scheduler ne peut plus
prendre de décisions fiables.

Quatrièmement, les **modules noyau et paramètres sysctl**.
Kubernetes a besoin que le noyau Linux charge les modules `overlay`
(pour le système de fichiers en couches des conteneurs) et
`br_netfilter` (pour que le trafic réseau passant par les bridges
Linux soit traité par iptables). Les paramètres sysctl
`net.bridge.bridge-nf-call-iptables` et `net.ipv4.ip_forward`
doivent être activés pour que le réseau des pods fonctionne
correctement entre les noeuds.

```mermaid
flowchart TD
    A[VM Ubuntu vierge] --> B[Mise à jour des paquets]
    B --> C[Désactivation du swap]
    C --> D[Modules noyau : overlay, br_netfilter]
    D --> E[Paramètres sysctl réseau]
    E --> F[Installation de containerd]
    F --> G[Installation de kubeadm, kubelet, kubectl]
    G --> H[VM prête pour Kubernetes]

    style A fill:#f9f9f9,stroke:#333
    style H fill:#d4edda,stroke:#28a745
```

#### Exemple pratique {id="exemple-cloud-init-k8s"}

Voici le fichier cloud-init complet qui automatise toute la
préparation d'une VM pour Kubernetes. Prenez le temps de lire
chaque section : vous comprendrez ainsi exactement ce qui se
passe sur vos machines.

```yaml
#cloud-config
package_update: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg

runcmd:
  # Désactivation du swap
  - swapoff -a
  - sed -i '/ swap / s/^/#/' /etc/fstab

  # Chargement des modules noyau
  - modprobe overlay
  - modprobe br_netfilter

  # Persistance des modules au redémarrage
  - |
    cat <<EOF | tee /etc/modules-load.d/k8s.conf
    overlay
    br_netfilter
    EOF

  # Paramètres sysctl pour le réseau Kubernetes
  - |
    cat <<EOF | tee /etc/sysctl.d/k8s.conf
    net.bridge.bridge-nf-call-iptables = 1
    net.bridge.bridge-nf-call-ip6tables = 1
    net.ipv4.ip_forward = 1
    EOF
  - sysctl --system

  # Installation de containerd via Docker
  - curl -fsSL https://get.docker.com | sh
  - usermod -aG docker ubuntu

  # Configuration de containerd pour utiliser
  # systemd comme cgroup driver
  - mkdir -p /etc/containerd
  - containerd config default
    | tee /etc/containerd/config.toml
  - sed -i
    's/SystemdCgroup = false/SystemdCgroup = true/'
    /etc/containerd/config.toml
  - systemctl restart containerd

  # Ajout du dépôt Kubernetes
  - curl -fsSL
    https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key
    | gpg --dearmor
    -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
  - echo
    "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg]
    https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /"
    | tee /etc/apt/sources.list.d/kubernetes.list

  # Installation et verrouillage des versions
  - apt-get update
  - apt-get install -y kubelet kubeadm kubectl
  - apt-mark hold kubelet kubeadm kubectl
```

Quelques points importants à noter dans ce fichier. La commande
`apt-mark hold` verrouille les versions de kubeadm, kubelet et
kubectl pour éviter qu'une mise à jour automatique du système ne
casse la compatibilité entre les composants. La configuration de
containerd avec `SystemdCgroup = true` est essentielle : sans
elle, kubelet et containerd utiliseraient des gestionnaires de
cgroups différents, ce qui provoquerait des instabilités.

### Lancement des trois VM

Maintenant que le fichier cloud-init est prêt, vous allez créer
les trois machines virtuelles qui composeront votre cluster.
Pourquoi trois ? Un cluster Kubernetes minimal en production
comporte au moins un noeud control plane et deux workers. Avec
deux workers, vous pouvez observer la répartition des pods, tester
la tolérance aux pannes et simuler des scénarios réalistes.

Enregistrez votre fichier cloud-init sous le nom
`cloud-init-k8s.yaml`, puis lancez les trois VM :

```bash
# Création du noeud control plane
multipass launch --name control-plane \
  --cpus 2 --memory 2G --disk 20G \
  --cloud-init cloud-init-k8s.yaml

# Création du premier worker
multipass launch --name worker-1 \
  --cpus 2 --memory 2G --disk 20G \
  --cloud-init cloud-init-k8s.yaml

# Création du second worker
multipass launch --name worker-2 \
  --cpus 2 --memory 2G --disk 20G \
  --cloud-init cloud-init-k8s.yaml
```

Le control plane nécessite au minimum 2 CPU : c'est une exigence
de `kubeadm init` qui vérifiera ce prérequis. Avec 2 Go de RAM
et 20 Go de disque, chaque VM dispose de ressources suffisantes
pour les exercices de cette formation. Gardez à l'esprit que ces
trois VM tourneront simultanément : assurez-vous que votre machine
hôte dispose d'au moins 8 Go de RAM et 4 coeurs.

Le provisionnement peut prendre plusieurs minutes, car cloud-init
exécute toutes les commandes d'installation en arrière-plan. Vous
pouvez suivre la progression avec :

```bash
# Vérifier l'état des VM
multipass list

# Suivre les logs cloud-init sur une VM
multipass exec control-plane -- \
  tail -f /var/log/cloud-init-output.log
```

### Vérification des prérequis

Une fois les VM créées, il est indispensable de vérifier que
cloud-init a correctement installé tous les composants. Ne passez
jamais à l'étape suivante sans cette vérification : un prérequis
manquant causerait des erreurs difficiles à diagnostiquer lors de
l'initialisation du cluster.

```bash
# Se connecter au control plane
multipass shell control-plane

# Vérifier que le swap est désactivé
free -h
# La ligne Swap doit afficher 0

# Vérifier les modules noyau
lsmod | grep br_netfilter
lsmod | grep overlay

# Vérifier les paramètres sysctl
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.ipv4.ip_forward
# Les deux doivent retourner 1

# Vérifier containerd
systemctl status containerd
# Doit être active (running)

# Vérifier kubeadm, kubelet, kubectl
kubeadm version
kubelet --version
kubectl version --client
```

Répétez ces vérifications sur `worker-1` et `worker-2`. Toutes
les VM doivent présenter exactement le même état.

#### Exercice 1

Vous êtes chargé de provisionner un cluster de test pour votre
équipe. Un collègue vous signale que sur l'une des VM, la
commande `kubeadm init` échoue avec l'erreur
`running with swap on is not supported`. Identifiez la cause
probable et proposez les commandes pour corriger le problème
manuellement sur la VM concernée.

##### Correction exercice 1 {collapsible="true"}

L'erreur indique que le swap est encore actif sur la VM. Cela
peut arriver si cloud-init n'a pas terminé son exécution ou si
la commande de désactivation a échoué (par exemple si le fichier
`/etc/fstab` ne contient pas de ligne swap à commenter).

Pour corriger manuellement :

```bash
# Désactiver le swap immédiatement
sudo swapoff -a

# Vérifier que le swap est bien désactivé
free -h

# Empêcher la réactivation au prochain redémarrage
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Vérifier que la ligne swap est bien commentée
cat /etc/fstab | grep swap
```

La première commande désactive le swap en mémoire. La seconde
modifie `/etc/fstab` pour que le swap ne soit pas réactivé au
prochain redémarrage de la VM. Sans cette seconde commande, un
simple `reboot` remettrait le swap en service et `kubelet`
refuserait de démarrer.

### Récapitulatif des adresses IP

Avant de passer à l'initialisation du cluster, notez les adresses
IP de vos trois VM. Vous en aurez besoin pour la commande
`kubeadm init` et pour configurer `kubectl` depuis votre machine
hôte.

```bash
# Depuis la machine hôte
multipass list
```

Vous obtiendrez un tableau similaire à celui-ci :

```
Name          State    IPv4            Image
control-plane Running  192.168.64.2    Ubuntu 24.04 LTS
worker-1      Running  192.168.64.3    Ubuntu 24.04 LTS
worker-2      Running  192.168.64.4    Ubuntu 24.04 LTS
```

Notez l'adresse IP du control plane : elle sera utilisée comme
`--advertise-addr` lors de l'initialisation du cluster dans la
partie suivante.

## Exercice final

Votre chef de projet vous demande de préparer un environnement
Kubernetes pour une démonstration client dans deux jours.
L'environnement doit comporter un control plane et trois workers
(au lieu de deux). Le client souhaite également que les VM
disposent de 4 Go de RAM et 30 Go de disque pour simuler des
conditions proches de la production.

Rédigez le script complet de provisionnement (fichier cloud-init
et commandes Multipass) et écrivez un script de vérification qui
teste automatiquement tous les prérequis sur chaque VM (swap,
modules noyau, containerd, outils Kubernetes). Le script de
vérification doit afficher un résumé clair indiquant si chaque
VM est prête ou non.

### Correction exercice final {collapsible="true"}

Le fichier cloud-init reste identique à celui présenté plus haut.
Seules les commandes de lancement changent pour ajouter un worker
supplémentaire et augmenter les ressources :

```bash
#!/bin/bash
# provision-cluster.sh

CLOUD_INIT="cloud-init-k8s.yaml"
CPUS=2
MEMORY="4G"
DISK="30G"

# Tableau des noeuds
NODES=(
  "control-plane"
  "worker-1"
  "worker-2"
  "worker-3"
)

# Provisionnement
for node in "${NODES[@]}"; do
  echo "Création de $node..."
  multipass launch --name "$node" \
    --cpus $CPUS \
    --memory $MEMORY \
    --disk $DISK \
    --cloud-init "$CLOUD_INIT"
done

echo "Attente de la fin de cloud-init..."
for node in "${NODES[@]}"; do
  multipass exec "$node" -- \
    cloud-init status --wait
done

echo "Provisionnement terminé."
multipass list
```

Voici le script de vérification :

```bash
#!/bin/bash
# verify-prerequisites.sh

NODES=(
  "control-plane"
  "worker-1"
  "worker-2"
  "worker-3"
)

for node in "${NODES[@]}"; do
  echo "=== Vérification de $node ==="
  ERRORS=0

  # Vérification du swap
  SWAP=$(multipass exec "$node" -- \
    free -h | grep Swap | awk '{print $2}')
  if [ "$SWAP" = "0B" ]; then
    echo "  [OK] Swap désactivé"
  else
    echo "  [KO] Swap actif : $SWAP"
    ERRORS=$((ERRORS + 1))
  fi

  # Vérification br_netfilter
  BR=$(multipass exec "$node" -- \
    lsmod | grep -c br_netfilter)
  if [ "$BR" -gt 0 ]; then
    echo "  [OK] Module br_netfilter chargé"
  else
    echo "  [KO] Module br_netfilter absent"
    ERRORS=$((ERRORS + 1))
  fi

  # Vérification containerd
  CTD=$(multipass exec "$node" -- \
    systemctl is-active containerd)
  if [ "$CTD" = "active" ]; then
    echo "  [OK] containerd actif"
  else
    echo "  [KO] containerd inactif"
    ERRORS=$((ERRORS + 1))
  fi

  # Vérification kubeadm
  multipass exec "$node" -- \
    kubeadm version > /dev/null 2>&1
  if [ $? -eq 0 ]; then
    echo "  [OK] kubeadm installé"
  else
    echo "  [KO] kubeadm absent"
    ERRORS=$((ERRORS + 1))
  fi

  # Résumé
  if [ $ERRORS -eq 0 ]; then
    echo "  >>> $node est PRET"
  else
    echo "  >>> $node : $ERRORS erreur(s)"
  fi
  echo ""
done
```

Ce script parcourt chaque VM, vérifie les quatre prérequis
essentiels et affiche un résumé lisible. En contexte
professionnel, ce type de script de validation est indispensable
pour gagner du temps et éviter les erreurs humaines.

## Conclusion de la partie

Dans cette partie, vous avez découvert les quatre catégories de
prérequis nécessaires à Kubernetes : le runtime de conteneurs,
les outils kubeadm/kubelet/kubectl, la désactivation du swap et
la configuration réseau du noyau. Vous avez construit un fichier
cloud-init complet qui automatise l'ensemble de ces étapes, puis
vous avez provisionné trois VM prêtes à accueillir un cluster.
La prochaine étape consiste à initialiser le control plane sur
la première VM.
