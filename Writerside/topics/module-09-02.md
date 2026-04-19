# Initialisation du control plane

## Introduction

Vous disposez maintenant de trois VM correctement préparées.
L'étape suivante est sans doute la plus impressionnante du
processus : donner naissance au cluster en initialisant le control
plane. Pensez à la fondation d'une ville : avant que les habitants
puissent s'installer et que les commerces puissent ouvrir, il faut
construire la mairie, le réseau électrique et le central
téléphonique. Le control plane joue exactement ces rôles dans
Kubernetes : il héberge l'API server (la mairie où tout le monde
s'adresse), etcd (les archives de la ville), le scheduler (le
bureau d'attribution des logements) et le controller manager (le
service de maintenance qui s'assure que tout fonctionne).

### La commande kubeadm init

Avez-vous déjà assemblé un meuble avec une notice de montage ?
La première étape est toujours la plus critique : si vous posez
mal la structure de base, tout le reste sera bancal. `kubeadm init`
est cette première étape pour votre cluster Kubernetes. Cette
commande effectue une dizaine d'opérations en séquence, chacune
essentielle au bon fonctionnement du cluster.

Voici ce que `kubeadm init` réalise concrètement. D'abord, il
vérifie que tous les prérequis sont satisfaits : version du
noyau, swap désactivé, ports disponibles, runtime de conteneurs
fonctionnel. Ensuite, il génère les certificats TLS qui
sécuriseront toutes les communications au sein du cluster. Puis
il crée les fichiers de configuration pour chaque composant du
control plane. Il déploie les composants du control plane sous
forme de pods statiques dans le namespace `kube-system`. Il
configure etcd, la base de données distribuée qui stocke l'état
complet du cluster. Enfin, il génère les tokens et les commandes
nécessaires pour que les workers puissent rejoindre le cluster.

Le paramètre `--pod-network-cidr` mérite une attention
particulière. Il définit la plage d'adresses IP qui sera
attribuée aux pods. Ce CIDR ne doit pas chevaucher le réseau de
vos VM ni celui de votre machine hôte. La valeur
`192.168.0.0/16` est le choix standard lorsque vous utilisez
Calico comme plugin réseau. Si vous choisissez Flannel, la
convention est `10.244.0.0/16`. Ce choix doit être fait
maintenant, car il est très difficile à modifier par la suite.

```mermaid
sequenceDiagram
    participant Admin as Administrateur
    participant KA as kubeadm
    participant SYS as Système
    participant CP as Control Plane

    Admin->>KA: kubeadm init --pod-network-cidr
    KA->>SYS: Vérification des prérequis
    SYS-->>KA: OK
    KA->>SYS: Génération des certificats TLS
    KA->>SYS: Création des manifestes statiques
    KA->>CP: Démarrage de kube-apiserver
    KA->>CP: Démarrage de etcd
    KA->>CP: Démarrage de kube-scheduler
    KA->>CP: Démarrage de kube-controller-manager
    KA->>SYS: Génération du kubeconfig admin
    KA->>SYS: Génération du token de jonction
    KA-->>Admin: Cluster initialisé avec succès
```

#### Exemple pratique {id="exemple-kubeadm-init"}

Connectez-vous au noeud `control-plane` et lancez
l'initialisation. Notez l'adresse IP de votre VM (celle obtenue
avec `multipass list`) et utilisez-la comme `--advertise-addr` :

```bash
# Se connecter au control plane
multipass shell control-plane

# Initialiser le cluster
# Remplacez l'IP par celle de votre VM
sudo kubeadm init \
  --advertise-addr=192.168.64.2 \
  --pod-network-cidr=192.168.0.0/16
```

L'exécution prend généralement une à deux minutes. À la fin,
`kubeadm` affiche un message de succès accompagné de deux
informations cruciales que vous devez impérativement conserver.

La première est la série de commandes pour configurer `kubectl` :

```bash
# Configurer kubectl pour l'utilisateur courant
mkdir -p $HOME/.kube
sudo cp -i \
  /etc/kubernetes/admin.conf \
  $HOME/.kube/config
sudo chown $(id -u):$(id -g) \
  $HOME/.kube/config
```

La seconde est la commande `kubeadm join` avec le token et le
hash du certificat CA. Cette commande sera utilisée par les
workers pour rejoindre le cluster. Elle ressemble à ceci :

```bash
# Exemple de commande de jonction
# (votre token et hash seront différents)
kubeadm join 192.168.64.2:6443 \
  --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash \
  sha256:1234567890abcdef...
```

Copiez cette commande dans un fichier texte ou un bloc-notes :
vous en aurez besoin dans la partie 9.4 pour joindre les workers.

### Le fichier kubeconfig

Le fichier kubeconfig est votre passeport pour accéder au cluster.
Sans lui, `kubectl` ne sait pas à quel API server s'adresser,
ni comment s'authentifier. Pensez-y comme à un badge d'accès
qui contient votre identité, l'adresse du bâtiment et le code
de la porte.

Le fichier se trouve par défaut dans `~/.kube/config`. Il
contient trois sections principales : les **clusters** (les
adresses des API servers), les **users** (les certificats
d'authentification) et les **contexts** (les associations
cluster + user + namespace par défaut).

```bash
# Afficher la configuration actuelle
kubectl config view

# Vérifier le contexte actif
kubectl config current-context
```

À ce stade, vous n'avez qu'un seul contexte, nommé
`kubernetes-admin@kubernetes`. Plus tard, lorsque vous aurez
également le cluster Docker Desktop, vous aurez plusieurs
contextes et pourrez basculer de l'un à l'autre.

### Examen des composants du control plane

Maintenant que le cluster est initialisé, explorons ce qui tourne
sur le control plane. Tous les composants sont déployés sous forme
de pods statiques dans le namespace `kube-system` :

```bash
# Lister les pods du control plane
kubectl get pods -n kube-system
```

Vous devriez voir quelque chose comme :

```
NAME                            READY   STATUS
coredns-5dd5756b68-4xmr2        0/1     Pending
coredns-5dd5756b68-7kwzp        0/1     Pending
etcd-control-plane              1/1     Running
kube-apiserver-control-plane    1/1     Running
kube-controller-manager-...     1/1     Running
kube-proxy-abcde                1/1     Running
kube-scheduler-control-plane    1/1     Running
```

Remarquez que les pods CoreDNS sont en état `Pending`. C'est
normal : ils attendent l'installation d'un plugin réseau (CNI)
pour pouvoir démarrer. C'est exactement ce que nous ferons dans
la partie suivante.

```mermaid
flowchart TD
    subgraph CP["Control Plane (control-plane)"]
        API[kube-apiserver]
        ETCD[etcd]
        SCHED[kube-scheduler]
        CM[kube-controller-manager]
        PROXY[kube-proxy]
        DNS["CoreDNS (Pending)"]
    end

    API <--> ETCD
    API <--> SCHED
    API <--> CM
    API --> PROXY
    API -.->|Attend le CNI| DNS

    style DNS fill:#fff3cd,stroke:#ffc107
    style CP fill:#f8f9fa,stroke:#333
```

### Les certificats générés par kubeadm

`kubeadm` génère un ensemble complet de certificats TLS stockés
dans `/etc/kubernetes/pki/`. Ces certificats sécurisent toutes
les communications internes du cluster. Chaque composant dispose
de son propre certificat client, et l'API server dispose d'un
certificat serveur.

```bash
# Lister les certificats générés
sudo ls /etc/kubernetes/pki/
```

Vous y trouverez notamment `ca.crt` et `ca.key` (l'autorité de
certification du cluster), `apiserver.crt` (le certificat du
serveur API), et les certificats pour etcd. En production, ces
fichiers sont extrêmement sensibles : quiconque possède `ca.key`
peut générer des certificats donnant un accès administrateur
complet au cluster.

Pour vérifier la date d'expiration des certificats :

```bash
sudo kubeadm certs check-expiration
```

Par défaut, les certificats expirent après un an. La commande
`kubeadm certs renew all` permet de les renouveler. C'est une
tâche de maintenance à ne pas oublier en production.

#### Exercice 1

Après avoir initialisé votre cluster, vous constatez que la
commande `kubectl get nodes` retourne l'erreur
`The connection to the server localhost:8080 was refused`.
Expliquez la cause de cette erreur et indiquez les commandes à
exécuter pour la résoudre.

##### Correction exercice 1 {collapsible="true"}

Cette erreur survient lorsque `kubectl` ne trouve pas de fichier
kubeconfig valide. Par défaut, il tente de se connecter à
`localhost:8080`, qui n'est pas l'adresse de l'API server.

La cause est que les commandes de configuration post-init n'ont
pas été exécutées. Voici la solution :

```bash
# Créer le répertoire de configuration
mkdir -p $HOME/.kube

# Copier le fichier admin.conf
sudo cp -i \
  /etc/kubernetes/admin.conf \
  $HOME/.kube/config

# Attribuer les bonnes permissions
sudo chown $(id -u):$(id -g) \
  $HOME/.kube/config

# Vérifier que kubectl fonctionne
kubectl get nodes
```

Le fichier `/etc/kubernetes/admin.conf` est généré par
`kubeadm init`. Il contient l'adresse de l'API server, le
certificat CA du cluster et les credentials d'administration.
Sans ce fichier dans `~/.kube/config`, `kubectl` ne peut pas
s'authentifier auprès du cluster.

#### Exercice 2

Vous avez oublié de noter la commande `kubeadm join` affichée
à la fin de l'initialisation. Comment pouvez-vous la récupérer ?
Proposez deux méthodes différentes.

##### Correction exercice 2 {collapsible="true"}

Il existe plusieurs façons de récupérer la commande de jonction.

**Méthode 1** : Générer un nouveau token et afficher la commande
complète.

```bash
# Sur le control plane
kubeadm token create --print-join-command
```

Cette commande crée un nouveau token (les tokens expirent après
24 heures par défaut) et affiche la commande `kubeadm join`
complète avec le hash du certificat CA.

**Méthode 2** : Récupérer les informations séparément.

```bash
# Lister les tokens existants
kubeadm token list

# Récupérer le hash du certificat CA
openssl x509 -pubkey \
  -in /etc/kubernetes/pki/ca.crt \
  | openssl rsa -pubin -outform der 2>/dev/null \
  | openssl dgst -sha256 -hex \
  | sed 's/^.* //'
```

La première méthode est plus simple et directe. La seconde est
utile pour comprendre la mécanique sous-jacente : le token sert
à l'authentification initiale du worker, tandis que le hash du
certificat CA permet au worker de vérifier qu'il se connecte bien
au bon cluster et non à un imposteur.

## Exercice final

Vous êtes en charge de documenter la procédure d'initialisation
du cluster pour votre équipe. Un collègue junior doit pouvoir
reproduire l'opération en autonomie. Rédigez un guide
pas-à-pas qui inclut les commandes à exécuter, les vérifications
à effectuer après chaque étape et les erreurs courantes à
anticiper. Le guide doit couvrir l'initialisation du control
plane, la configuration de kubectl et la vérification des
composants. Incluez une section "Dépannage" avec au moins trois
problèmes fréquents et leurs solutions.

### Correction exercice final {collapsible="true"}

Voici un exemple de guide structuré :

**Étape 1 : Vérification pré-initialisation**

```bash
# Vérifier les prérequis
sudo kubeadm init --dry-run \
  --pod-network-cidr=192.168.0.0/16

# Si des erreurs apparaissent, les corriger
# avant de lancer l'init réelle
```

L'option `--dry-run` permet de valider tous les prérequis sans
effectuer l'initialisation. C'est une bonne pratique à adopter
systématiquement.

**Étape 2 : Initialisation**

```bash
# Récupérer l'IP de la VM
IP=$(hostname -I | awk '{print $1}')

# Lancer l'initialisation
sudo kubeadm init \
  --advertise-addr=$IP \
  --pod-network-cidr=192.168.0.0/16

# IMPORTANT : copier la commande kubeadm join
# affichée à la fin
```

**Étape 3 : Configuration de kubectl**

```bash
mkdir -p $HOME/.kube
sudo cp -i \
  /etc/kubernetes/admin.conf \
  $HOME/.kube/config
sudo chown $(id -u):$(id -g) \
  $HOME/.kube/config

# Vérification
kubectl cluster-info
kubectl get nodes
# Le noeud doit apparaître avec le statut NotReady
# (normal : pas encore de CNI)
```

**Étape 4 : Vérification des composants**

```bash
kubectl get pods -n kube-system
# etcd, apiserver, scheduler, controller-manager
# doivent être Running
# CoreDNS sera Pending (normal sans CNI)
```

**Section Dépannage :**

Problème 1 : `kubeadm init` échoue avec
"port 6443 already in use". Solution : un ancien cluster n'a pas
été nettoyé. Exécutez `sudo kubeadm reset` puis relancez
l'initialisation.

Problème 2 : `kubectl get nodes` affiche
"connection refused". Solution : le fichier kubeconfig n'est pas
configuré. Exécutez les commandes `mkdir/cp/chown` décrites à
l'étape 3.

Problème 3 : le noeud reste `NotReady` indéfiniment. Solution :
c'est probablement normal si le plugin réseau CNI n'est pas
encore installé. Installez Calico (partie suivante) et le noeud
passera en `Ready`.

## Conclusion de la partie

Vous avez initialisé votre premier control plane Kubernetes avec
`kubeadm init`. Vous comprenez maintenant le rôle du paramètre
`--pod-network-cidr`, la structure du fichier kubeconfig et
l'importance des certificats TLS. Vous avez également appris à
examiner les composants du control plane et à identifier l'état
normal du cluster à ce stade (CoreDNS en Pending). La prochaine
étape est l'installation du plugin réseau CNI pour permettre la
communication entre les pods.
