# TP : Construction d'un cluster Kubernetes multi-noeuds de A à Z

## Introduction

### Contexte du TP

Vous venez d'intégrer une startup spécialisée dans le e-commerce.
L'équipe technique travaille actuellement avec Docker Desktop pour
le développement, mais le CTO souhaite mettre en place un
environnement de pré-production plus réaliste pour valider les
déploiements avant de passer sur le cloud. Votre mission est de
construire un cluster Kubernetes multi-noeuds complet, de le
valider avec des tests automatisés, puis de déployer une
application de démonstration pour prouver que l'environnement est
opérationnel. Vous devez également configurer l'accès distant
depuis votre machine hôte et documenter la bascule entre le
cluster Docker Desktop et le nouveau cluster.

### Objectifs du TP

- Provisionner trois VM avec Multipass et un fichier cloud-init
  complet pour Kubernetes
- Initialiser le control plane et installer le plugin réseau
  Calico
- Joindre deux workers au cluster et valider leur intégration
- Déployer une application multi-conteneurs de test (nginx +
  backend simple) et vérifier la répartition des pods
- Configurer kubectl sur la machine hôte et maîtriser la bascule
  entre contextes

### Durée estimée

2 à 3 heures

### Prérequis techniques

- Multipass installé et fonctionnel (module 2)
- Docker Desktop avec Kubernetes activé (module 8)
- kubectl installé sur la machine hôte
- Machine hôte disposant d'au moins 8 Go de RAM libre et 4 coeurs
- Fichier cloud-init Kubernetes prêt (module 9, partie 1)

---

## Étape 1 : Provisionnement de l'infrastructure

### 1.1 Création du fichier cloud-init

Créez un fichier `cloud-init-k8s.yaml` contenant toute la
configuration nécessaire pour préparer une VM Ubuntu pour
Kubernetes. Le fichier doit inclure la désactivation du swap, le
chargement des modules noyau, les paramètres sysctl, l'installation
de containerd avec la configuration du cgroup driver en systemd,
et l'installation de kubeadm, kubelet et kubectl en version 1.31.

Ajoutez également l'installation de `bash-completion` pour le
confort d'utilisation de kubectl dans les VM.

### 1.2 Lancement des VM

Créez un script `provision.sh` qui lance les trois VM avec les
spécifications suivantes : 2 CPU, 2 Go de RAM et 20 Go de disque
pour chaque VM. Les noms des VM doivent être `k8s-cp` (control
plane), `k8s-w1` (worker 1) et `k8s-w2` (worker 2). Le script
doit attendre la fin de l'exécution de cloud-init sur chaque VM
avant de passer à la suivante.

### 1.3 Validation des prérequis

Écrivez un script `check-prereqs.sh` qui se connecte à chaque VM
et vérifie les cinq prérequis suivants : swap désactivé, module
`br_netfilter` chargé, module `overlay` chargé, containerd actif,
kubeadm disponible. Le script doit afficher un résumé avec le
statut de chaque VM (PRET ou NON PRET).

---

## Étape 2 : Construction du cluster

### 2.1 Initialisation du control plane

Connectez-vous à `k8s-cp` et initialisez le cluster avec
`kubeadm init`. Utilisez le CIDR `192.168.0.0/16` pour les pods
(compatible Calico). Configurez kubectl pour l'utilisateur
`ubuntu`. Notez soigneusement la commande `kubeadm join` dans un
fichier texte.

Vérifiez les composants du control plane avec
`kubectl get pods -n kube-system`. Identifiez quels pods sont en
`Running` et lesquels sont en `Pending`, et expliquez pourquoi.

### 2.2 Installation de Calico

Installez Calico en appliquant le manifeste officiel. Attendez
que tous les pods Calico soient en état `Running`. Vérifiez que
CoreDNS passe de `Pending` à `Running`. Vérifiez que le noeud
control plane passe de `NotReady` à `Ready`.

### 2.3 Jonction des workers

Joignez `k8s-w1` et `k8s-w2` au cluster avec la commande
`kubeadm join`. Ajoutez le label de rôle `worker` à chaque noeud.
Vérifiez que les trois noeuds sont `Ready` et que les DaemonSets
`calico-node` et `kube-proxy` ont un pod sur chaque noeud.

---

## Étape 3 : Validation du cluster

### 3.1 Test de répartition des pods

Déployez un Deployment `web-test` avec l'image `nginx:alpine` et
8 réplicas. Vérifiez que les pods sont répartis entre les deux
workers. Aucun pod ne doit tourner sur le control plane.

Exposez le déploiement en tant que Service de type NodePort sur
le port 30080. Vérifiez que l'application est accessible depuis
votre machine hôte via l'IP de n'importe lequel des trois noeuds
(control plane inclus, grâce à kube-proxy) sur le port 30080.

### 3.2 Test de tolérance aux pannes

Simulez la panne du worker 2 en arrêtant la VM avec
`multipass stop k8s-w2`. Observez le comportement du cluster :
après environ 5 minutes (délai par défaut avant expulsion des
pods), les pods du worker 2 doivent être replanifiés sur le
worker 1. Vérifiez que l'application reste accessible.

Relancez le worker 2 avec `multipass start k8s-w2` et vérifiez
qu'il rejoint automatiquement le cluster avec le statut `Ready`.

### 3.3 Test de résolution DNS

Créez un pod temporaire avec l'image `busybox` et vérifiez que la
résolution DNS interne fonctionne en résolvant le nom du service
`web-test` créé à l'étape précédente.

---

## Étape 4 : Configuration de l'accès distant et bascule de contextes

### 4.1 Configuration de kubectl sur la machine hôte

Récupérez le fichier kubeconfig du control plane avec
`multipass transfer`. Fusionnez-le avec votre configuration
existante (Docker Desktop) pour disposer de deux contextes.

### 4.2 Script de bascule

Écrivez un script `switch-context.sh` qui accepte un argument
(`desktop` ou `multipass`) et bascule automatiquement vers le
bon contexte kubectl. Le script doit afficher les noeuds du
cluster cible après la bascule pour confirmer visuellement le
changement.

### 4.3 Nettoyage

Supprimez les ressources de test (Deployment et Service). Gardez
le cluster opérationnel pour les modules suivants.

---

## Correction du TP {collapsible="true"}

### Étape 1 : Provisionnement

**Fichier cloud-init-k8s.yaml :**

```yaml
#cloud-config
package_update: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - bash-completion

runcmd:
  # Désactivation du swap
  - swapoff -a
  - sed -i '/ swap / s/^/#/' /etc/fstab

  # Modules noyau
  - modprobe overlay
  - modprobe br_netfilter
  - |
    cat <<EOF | tee /etc/modules-load.d/k8s.conf
    overlay
    br_netfilter
    EOF

  # Paramètres sysctl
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

  # Configuration containerd
  - mkdir -p /etc/containerd
  - containerd config default
    | tee /etc/containerd/config.toml
  - sed -i
    's/SystemdCgroup = false/SystemdCgroup = true/'
    /etc/containerd/config.toml
  - systemctl restart containerd

  # Installation de kubeadm, kubelet, kubectl
  - curl -fsSL
    https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key
    | gpg --dearmor
    -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
  - echo
    "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg]
    https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /"
    | tee /etc/apt/sources.list.d/kubernetes.list
  - apt-get update
  - apt-get install -y kubelet kubeadm kubectl
  - apt-mark hold kubelet kubeadm kubectl

  # Autocomplétion kubectl
  - kubectl completion bash
    | tee /etc/bash_completion.d/kubectl
```

**Script provision.sh :**

```bash
#!/bin/bash
# provision.sh

CLOUD_INIT="cloud-init-k8s.yaml"
NODES=("k8s-cp" "k8s-w1" "k8s-w2")

for node in "${NODES[@]}"; do
  echo "=== Création de $node ==="
  multipass launch --name "$node" \
    --cpus 2 --memory 2G --disk 20G \
    --cloud-init "$CLOUD_INIT"

  echo "Attente de cloud-init sur $node..."
  multipass exec "$node" -- \
    cloud-init status --wait
  echo "$node prêt."
  echo ""
done

echo "=== Toutes les VM sont prêtes ==="
multipass list
```

**Script check-prereqs.sh :**

```bash
#!/bin/bash
# check-prereqs.sh

NODES=("k8s-cp" "k8s-w1" "k8s-w2")

for node in "${NODES[@]}"; do
  echo "=== $node ==="
  ERRORS=0

  # Swap
  SWAP=$(multipass exec "$node" -- \
    free -m | grep Swap | awk '{print $2}')
  if [ "$SWAP" -eq 0 ] 2>/dev/null; then
    echo "  [OK] Swap désactivé"
  else
    echo "  [KO] Swap actif"
    ERRORS=$((ERRORS + 1))
  fi

  # br_netfilter
  BRN=$(multipass exec "$node" -- \
    lsmod | grep -c br_netfilter)
  if [ "$BRN" -gt 0 ]; then
    echo "  [OK] br_netfilter"
  else
    echo "  [KO] br_netfilter"
    ERRORS=$((ERRORS + 1))
  fi

  # overlay
  OVL=$(multipass exec "$node" -- \
    lsmod | grep -c "^overlay")
  if [ "$OVL" -gt 0 ]; then
    echo "  [OK] overlay"
  else
    echo "  [KO] overlay"
    ERRORS=$((ERRORS + 1))
  fi

  # containerd
  CTD=$(multipass exec "$node" -- \
    systemctl is-active containerd)
  if [ "$CTD" = "active" ]; then
    echo "  [OK] containerd"
  else
    echo "  [KO] containerd"
    ERRORS=$((ERRORS + 1))
  fi

  # kubeadm
  multipass exec "$node" -- \
    kubeadm version > /dev/null 2>&1
  if [ $? -eq 0 ]; then
    echo "  [OK] kubeadm"
  else
    echo "  [KO] kubeadm"
    ERRORS=$((ERRORS + 1))
  fi

  if [ $ERRORS -eq 0 ]; then
    echo "  >>> PRET"
  else
    echo "  >>> NON PRET ($ERRORS erreur(s))"
  fi
  echo ""
done
```

### Étape 2 : Construction du cluster

**Initialisation du control plane :**

```bash
# Sur k8s-cp
multipass shell k8s-cp

# Récupérer l'IP
IP=$(hostname -I | awk '{print $1}')

# Initialiser
sudo kubeadm init \
  --advertise-addr=$IP \
  --pod-network-cidr=192.168.0.0/16

# Configurer kubectl
mkdir -p $HOME/.kube
sudo cp -i \
  /etc/kubernetes/admin.conf \
  $HOME/.kube/config
sudo chown $(id -u):$(id -g) \
  $HOME/.kube/config

# Vérifier les composants
kubectl get pods -n kube-system
# etcd, apiserver, scheduler, controller-manager
# : Running
# coredns : Pending (normal, pas de CNI)
```

Les pods CoreDNS sont en `Pending` car le scheduler ne peut pas
les placer tant qu'aucun plugin réseau n'est installé. Les pods
du control plane sont des pods statiques gérés directement par
kubelet, ils ne dépendent pas du CNI.

**Installation de Calico :**

```bash
# Toujours sur k8s-cp
kubectl apply -f \
  https://raw.githubusercontent.com/\
projectcalico/calico/v3.28.0/manifests/calico.yaml

# Attendre que tous les pods soient Running
watch kubectl get pods -n kube-system
# Patienter jusqu'à ce que calico-node
# et CoreDNS soient Running

# Vérifier l'état du noeud
kubectl get nodes
# k8s-cp doit être Ready
```

**Jonction des workers :**

```bash
# Récupérer la commande de jonction
kubeadm token create --print-join-command

# Sur k8s-w1
multipass shell k8s-w1
sudo kubeadm join <IP>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>

# Sur k8s-w2
multipass shell k8s-w2
sudo kubeadm join <IP>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>

# Depuis k8s-cp : labels et vérification
kubectl label node k8s-w1 \
  node-role.kubernetes.io/worker=
kubectl label node k8s-w2 \
  node-role.kubernetes.io/worker=

kubectl get nodes
# 3 noeuds Ready

# Vérifier les DaemonSets
kubectl get pods -n kube-system \
  -l k8s-app=calico-node -o wide
kubectl get pods -n kube-system \
  -l k8s-app=kube-proxy -o wide
# 3 pods chacun, un par noeud
```

### Étape 3 : Validation

**Test de répartition :**

```bash
# Déploiement
kubectl create deployment web-test \
  --image=nginx:alpine --replicas=8
kubectl rollout status deployment/web-test

# Vérifier la répartition
kubectl get pods -l app=web-test -o wide
# Les pods doivent être sur k8s-w1 et k8s-w2
# Aucun sur k8s-cp

# Exposition en NodePort
kubectl expose deployment web-test \
  --type=NodePort --port=80 \
  --target-port=80 \
  --name=web-test-svc \
  --overrides='{"spec":{"ports":[
    {"port":80,"targetPort":80,"nodePort":30080}
  ]}}'

# Test d'accès depuis l'hôte
# (remplacer les IP par celles de vos VM)
curl http://192.168.64.2:30080
curl http://192.168.64.3:30080
curl http://192.168.64.4:30080
# Les trois doivent retourner la page nginx
```

**Test de tolérance aux pannes :**

```bash
# Depuis l'hôte
multipass stop k8s-w2

# Observer les pods (sur k8s-cp)
# Les pods du worker-2 passent en Terminating
# après ~5 minutes
watch kubectl get pods -l app=web-test -o wide

# Vérifier que le service reste accessible
curl http://192.168.64.3:30080

# Relancer le worker
multipass start k8s-w2

# Vérifier le retour du noeud
kubectl get nodes
# k8s-w2 doit repasser en Ready
```

**Test DNS :**

```bash
kubectl run dns-check \
  --image=busybox:1.36 \
  --restart=Never --rm -i \
  -- nslookup web-test-svc.default.svc.cluster.local
# Doit résoudre vers l'IP du Service
```

### Étape 4 : Configuration hôte

**Configuration kubectl :**

```bash
# Depuis l'hôte
mkdir -p ~/.kube
multipass transfer \
  k8s-cp:/home/ubuntu/.kube/config \
  ~/.kube/config-multipass

# Fusionner
export KUBECONFIG=~/.kube/config:\
~/.kube/config-multipass
kubectl config view --flatten \
  > ~/.kube/config-merged
cp ~/.kube/config ~/.kube/config.bak
mv ~/.kube/config-merged ~/.kube/config
unset KUBECONFIG

# Vérifier les contextes
kubectl config get-contexts
```

**Script switch-context.sh :**

```bash
#!/bin/bash
# switch-context.sh

case "$1" in
  desktop)
    kubectl config use-context \
      docker-desktop
    echo "Contexte : Docker Desktop"
    echo ""
    kubectl get nodes
    ;;
  multipass)
    kubectl config use-context \
      kubernetes-admin@kubernetes
    echo "Contexte : Cluster Multipass"
    echo ""
    kubectl get nodes
    ;;
  *)
    echo "Usage : $0 {desktop|multipass}"
    echo ""
    echo "Contexte actuel :"
    kubectl config current-context
    exit 1
    ;;
esac
```

```bash
# Utilisation
chmod +x switch-context.sh
./switch-context.sh multipass
./switch-context.sh desktop
```

**Nettoyage :**

```bash
# Basculer vers Multipass
./switch-context.sh multipass

# Supprimer les ressources de test
kubectl delete deployment web-test
kubectl delete service web-test-svc
```
