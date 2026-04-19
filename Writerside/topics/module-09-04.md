# Jonction des workers au cluster

## Introduction

Votre control plane est initialisé, le réseau est opérationnel
grâce à Calico, et CoreDNS fonctionne. Il est temps de peupler
votre cluster en y ajoutant des noeuds workers. Pensez à
l'ouverture d'un nouveau restaurant : le chef cuisinier (le
control plane) est en place, la cuisine est équipée, les menus
sont prêts. Maintenant, il faut recruter les serveurs (les
workers) qui vont exécuter les commandes et servir les plats
aux clients. C'est exactement ce que fait `kubeadm join` : il
permet à une machine de se présenter au control plane, de prouver
son identité et de commencer à recevoir des charges de travail.

### La commande kubeadm join

Comment un worker sait-il qu'il peut faire confiance au control
plane auquel il se connecte ? Et comment le control plane
vérifie-t-il que le worker est légitime ? C'est le rôle du
mécanisme de token et de hash de certificat. Lorsque vous avez
exécuté `kubeadm init`, le système a généré un token
d'authentification et un hash SHA256 du certificat de l'autorité
de certification (CA) du cluster.

Le token est un mot de passe temporaire (valide 24 heures par
défaut) qui permet au worker de s'authentifier auprès de l'API
server pour la première fois. Le hash du certificat CA permet au
worker de vérifier qu'il se connecte bien au bon cluster et non
à un serveur malveillant qui tenterait de se faire passer pour
le control plane. Ce mécanisme est appelé "TLS bootstrapping".

```mermaid
sequenceDiagram
    participant W as Worker
    participant API as API Server
    participant CA as Certificat CA

    W->>API: kubeadm join (token + hash CA)
    API->>API: Vérification du token
    API-->>W: Token valide

    W->>CA: Vérification du hash CA
    CA-->>W: Certificat CA authentique

    W->>API: Demande de certificat client
    API-->>W: Certificat TLS émis

    W->>W: Démarrage de kubelet
    W->>API: Enregistrement du noeud
    API-->>W: Noeud accepté

    Note over W,API: Le worker est prêt
```

#### Exemple pratique {id="exemple-join-workers"}

Récupérez la commande de jonction depuis le control plane si
vous ne l'avez plus :

```bash
# Sur le control plane
kubeadm token create --print-join-command
```

Puis connectez-vous à chaque worker et exécutez la commande :

```bash
# Se connecter au worker-1
multipass shell worker-1

# Exécuter la commande de jonction
# (remplacez par votre commande réelle)
sudo kubeadm join 192.168.64.2:6443 \
  --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash \
  sha256:1234567890abcdef...
```

La jonction prend environ 30 secondes. Vous verrez un message
confirmant que le noeud a rejoint le cluster avec succès.
Répétez l'opération sur `worker-2`.

Après avoir joint les deux workers, vérifiez l'état du cluster
depuis le control plane :

```bash
# Sur le control plane
kubectl get nodes
```

Vous devriez voir trois noeuds, tous avec le statut `Ready` :

```
NAME            STATUS   ROLES           AGE   VERSION
control-plane   Ready    control-plane   15m   v1.31.0
worker-1        Ready    <none>          2m    v1.31.0
worker-2        Ready    <none>          1m    v1.31.0
```

Remarquez que les workers n'ont pas de rôle affiché (`<none>`).
C'est normal : par défaut, `kubeadm` n'attribue pas de label de
rôle aux workers. Vous pouvez en ajouter un pour plus de clarté :

```bash
# Ajouter le label de rôle worker
kubectl label node worker-1 \
  node-role.kubernetes.io/worker=
kubectl label node worker-2 \
  node-role.kubernetes.io/worker=

# Vérifier le résultat
kubectl get nodes
```

Les noeuds afficheront maintenant le rôle `worker` dans la
colonne ROLES.

### Vérification approfondie du cluster

La commande `kubectl get nodes` donne une vue d'ensemble, mais
elle ne suffit pas pour confirmer que tout fonctionne
correctement. Effectuez les vérifications complémentaires
suivantes :

```bash
# Vérifier que Calico est déployé sur tous
# les noeuds (3 pods attendus)
kubectl get pods -n kube-system \
  -l k8s-app=calico-node -o wide
```

La colonne NODE doit montrer que chaque noeud héberge un pod
`calico-node`. Si un noeud n'a pas de pod Calico, le réseau
ne fonctionnera pas pour les pods déployés sur ce noeud.

```bash
# Vérifier les ressources disponibles
kubectl describe node worker-1 \
  | grep -A 5 "Allocated resources"

# Vérifier que kube-proxy est présent partout
kubectl get pods -n kube-system \
  -l k8s-app=kube-proxy -o wide
```

Le DaemonSet `kube-proxy` doit également avoir un pod sur chaque
noeud. `kube-proxy` gère les règles iptables qui permettent aux
Services Kubernetes de fonctionner.

### Déploiement d'un test de validation

La meilleure façon de valider que votre cluster multi-noeuds
fonctionne est de déployer une application de test et de
vérifier qu'elle se répartit sur les différents noeuds :

```bash
# Déployer nginx avec 6 réplicas
kubectl create deployment nginx-test \
  --image=nginx:alpine --replicas=6

# Observer la répartition sur les noeuds
kubectl get pods -o wide
```

Vous devriez voir les 6 pods répartis entre `worker-1` et
`worker-2`. Le control plane n'héberge pas de pods applicatifs
par défaut, car il possède un "taint" qui repousse les pods
ordinaires. C'est une mesure de protection pour garantir que les
composants critiques du control plane ne soient pas perturbés par
les charges de travail applicatives.

```bash
# Vérifier le taint du control plane
kubectl describe node control-plane \
  | grep Taint

# Résultat attendu :
# Taints: node-role.kubernetes.io/
#         control-plane:NoSchedule
```

Nettoyez le déploiement de test une fois la vérification
terminée :

```bash
kubectl delete deployment nginx-test
```

### Configuration de kubectl sur la machine hôte

Jusqu'ici, vous avez utilisé `kubectl` depuis le control plane
via `multipass shell`. C'est fonctionnel, mais peu pratique au
quotidien. L'idéal est de configurer `kubectl` sur votre machine
hôte pour piloter le cluster sans avoir à vous connecter en SSH.

Pour cela, vous devez récupérer le fichier kubeconfig du control
plane et l'installer sur votre machine :

```bash
# Depuis la machine hôte
# Créer le répertoire .kube s'il n'existe pas
mkdir -p ~/.kube

# Copier le kubeconfig depuis le control plane
multipass transfer \
  control-plane:/home/ubuntu/.kube/config \
  ~/.kube/config-multipass
```

Si vous avez déjà un fichier kubeconfig (par exemple pour Docker
Desktop), ne le remplacez pas. Fusionnez-le plutôt en utilisant
la variable d'environnement `KUBECONFIG` :

```bash
# Fusionner les configurations
export KUBECONFIG=~/.kube/config:\
~/.kube/config-multipass

# Sauvegarder la configuration fusionnée
kubectl config view --flatten \
  > ~/.kube/config-merged
mv ~/.kube/config-merged ~/.kube/config

# Lister les contextes disponibles
kubectl config get-contexts
```

Vous devriez voir deux contextes : `docker-desktop` et
`kubernetes-admin@kubernetes` (votre cluster Multipass).

```bash
# Basculer vers le cluster Multipass
kubectl config use-context \
  kubernetes-admin@kubernetes

# Vérifier
kubectl get nodes
```

#### Exercice 1

Un worker refuse de rejoindre le cluster avec l'erreur
`token has expired`. Expliquez pourquoi cette erreur survient
et proposez la procédure pour résoudre le problème.

##### Correction exercice 1 {collapsible="true"}

Les tokens générés par `kubeadm init` expirent après 24 heures
par défaut. Si vous tentez de joindre un worker plus de 24 heures
après l'initialisation du cluster, le token n'est plus valide.

Pour résoudre le problème, générez un nouveau token sur le
control plane :

```bash
# Sur le control plane
# Créer un nouveau token et afficher
# la commande de jonction complète
kubeadm token create --print-join-command
```

Cette commande génère un nouveau token (valide 24 heures) et
affiche la commande `kubeadm join` complète avec le hash CA
correct. Utilisez cette nouvelle commande sur le worker.

Si vous souhaitez créer un token avec une durée de validité
personnalisée :

```bash
# Token valide 48 heures
kubeadm token create --print-join-command \
  --ttl 48h

# Token sans expiration (déconseillé
# en production)
kubeadm token create --print-join-command \
  --ttl 0
```

En production, évitez les tokens sans expiration : un token
compromis permettrait à n'importe quelle machine de rejoindre
votre cluster.

#### Exercice 2

Vous avez joint un worker au cluster, mais `kubectl get nodes`
montre qu'il reste en statut `NotReady` après plusieurs minutes.
Décrivez la démarche de diagnostic que vous suivriez.

##### Correction exercice 2 {collapsible="true"}

La démarche de diagnostic suit un ordre logique, du plus probable
au moins probable :

```bash
# Étape 1 : Vérifier les détails du noeud
kubectl describe node worker-1
# Chercher la section "Conditions"
# et les éventuels messages d'erreur

# Étape 2 : Vérifier que kubelet tourne
# Sur le worker concerné :
multipass exec worker-1 -- \
  sudo systemctl status kubelet
# Doit être active (running)

# Étape 3 : Consulter les logs kubelet
multipass exec worker-1 -- \
  sudo journalctl -u kubelet --no-pager -n 50
# Chercher les messages d'erreur

# Étape 4 : Vérifier le pod calico-node
kubectl get pods -n kube-system \
  -l k8s-app=calico-node -o wide
# Le worker doit avoir un pod calico-node
# en Running
```

Les causes les plus fréquentes d'un statut `NotReady` sont : le
pod `calico-node` n'est pas en `Running` sur ce noeud (problème
CNI), `kubelet` ne démarre pas (problème de configuration ou de
swap réactivé), ou un problème de connectivité réseau entre le
worker et le control plane.

## Exercice final

Votre cluster de trois noeuds est opérationnel. Pour simuler un
environnement de pré-production, vous devez maintenant ajouter
un troisième worker (`worker-3`) au cluster. Créez la VM avec
Multipass et cloud-init, joignez-la au cluster, puis écrivez un
script de validation qui déploie un Deployment de 9 réplicas
nginx et vérifie que les pods sont répartis sur les trois workers
(au moins un pod par worker). Le script doit afficher la
répartition des pods par noeud et nettoyer le déploiement de test
à la fin.

### Correction exercice final {collapsible="true"}

**Étape 1** : Création de la VM.

```bash
# Depuis la machine hôte
multipass launch --name worker-3 \
  --cpus 2 --memory 2G --disk 20G \
  --cloud-init cloud-init-k8s.yaml

# Attendre la fin de cloud-init
multipass exec worker-3 -- \
  cloud-init status --wait
```

**Étape 2** : Jonction au cluster.

```bash
# Sur le control plane, générer la commande
kubeadm token create --print-join-command

# Sur worker-3
multipass shell worker-3
sudo kubeadm join 192.168.64.2:6443 \
  --token <nouveau-token> \
  --discovery-token-ca-cert-hash \
  sha256:<hash>

# Ajouter le label de rôle
# (depuis le control plane)
kubectl label node worker-3 \
  node-role.kubernetes.io/worker=
```

**Étape 3** : Script de validation.

```bash
#!/bin/bash
# validate-distribution.sh

echo "=== Validation multi-noeuds ==="

# Vérifier que le noeud est Ready
echo ""
echo "--- État des noeuds ---"
kubectl get nodes

# Déployer 9 réplicas
echo ""
echo "--- Déploiement de test ---"
kubectl create deployment dist-test \
  --image=nginx:alpine --replicas=9

# Attendre que tous les pods soient Ready
echo "Attente du démarrage des pods..."
kubectl rollout status \
  deployment/dist-test --timeout=60s

# Afficher la répartition
echo ""
echo "--- Répartition par noeud ---"
kubectl get pods -l app=dist-test -o wide \
  --no-headers \
  | awk '{print $7}' \
  | sort | uniq -c | sort -rn

# Vérifier qu'il y a au moins 1 pod
# par worker
WORKERS_WITH_PODS=$(kubectl get pods \
  -l app=dist-test -o wide --no-headers \
  | awk '{print $7}' | sort -u | wc -l)

if [ "$WORKERS_WITH_PODS" -ge 3 ]; then
  echo ""
  echo "[OK] Pods répartis sur"
  echo "     $WORKERS_WITH_PODS noeuds"
else
  echo ""
  echo "[ATTENTION] Pods sur"
  echo "     $WORKERS_WITH_PODS noeuds"
  echo "     (3 attendus minimum)"
fi

# Nettoyage
echo ""
echo "--- Nettoyage ---"
kubectl delete deployment dist-test
echo "Déploiement de test supprimé."
```

Ce script déploie 9 réplicas (un multiple de 3) pour maximiser
les chances d'une répartition équitable entre les trois workers.
Le scheduler Kubernetes ne garantit pas une répartition
parfaitement égale, mais avec 9 réplicas, chaque worker devrait
héberger au moins un pod.

## Conclusion de la partie

Vous avez joint des workers à votre cluster, vérifié leur bon
fonctionnement et configuré `kubectl` sur votre machine hôte pour
piloter le cluster à distance. Vous maîtrisez maintenant le
mécanisme de token et de certificat qui sécurise le processus de
jonction. Votre cluster multi-noeuds est pleinement opérationnel
et prêt pour les déploiements applicatifs. Dans la partie
suivante, vous comparerez ce cluster avec celui de Docker Desktop
pour comprendre quand utiliser l'un ou l'autre.
