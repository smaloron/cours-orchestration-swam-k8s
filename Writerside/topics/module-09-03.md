# Installation du plugin réseau (CNI)

## Introduction

Votre control plane est initialisé, mais les pods CoreDNS restent
bloqués en état `Pending`. Pourquoi ? Parce que Kubernetes, par
conception, ne fournit pas de solution réseau intégrée. Il définit
un modèle réseau (chaque pod a une IP, chaque pod peut
communiquer avec n'importe quel autre pod sans NAT) mais délègue
l'implémentation à un plugin externe. C'est un peu comme si une
ville avait dessiné le plan de ses routes mais attendait qu'une
entreprise de travaux publics vienne les construire. Le plugin
réseau, appelé CNI (Container Network Interface), est cette
entreprise de travaux publics.

### Le rôle du CNI dans Kubernetes

Avez-vous déjà essayé de téléphoner à quelqu'un dans un immeuble
où le câblage téléphonique n'a pas encore été installé ? Vous
pouvez avoir le meilleur téléphone du monde, il ne servira à rien
sans le réseau. Le CNI est exactement ce câblage : il crée le
réseau virtuel qui permet aux pods de communiquer entre eux, y
compris lorsqu'ils se trouvent sur des noeuds différents.

Le modèle réseau de Kubernetes repose sur trois règles
fondamentales. Premièrement, chaque pod reçoit sa propre adresse
IP unique au sein du cluster. Deuxièmement, tout pod peut
communiquer avec n'importe quel autre pod sans traduction
d'adresse (NAT). Troisièmement, les agents tournant sur un noeud
(comme kubelet) peuvent communiquer avec tous les pods de ce
noeud.

Sans un plugin CNI installé, aucune de ces règles ne peut être
respectée. Les pods ne peuvent pas obtenir d'adresse IP, et donc
ne peuvent ni démarrer ni communiquer. C'est pour cette raison
que CoreDNS reste en `Pending` : le scheduler sait qu'il ne peut
pas placer ces pods tant que le réseau n'est pas opérationnel.

```mermaid
flowchart LR
    subgraph N1["Noeud 1"]
        P1["Pod A<br/>10.244.1.2"]
        P2["Pod B<br/>10.244.1.3"]
    end

    subgraph N2["Noeud 2"]
        P3["Pod C<br/>10.244.2.2"]
        P4["Pod D<br/>10.244.2.3"]
    end

    subgraph CNI["Plugin CNI"]
        VXLAN["Tunnel VXLAN / BGP"]
    end

    P1 <-->|Même noeud| P2
    P1 <-->|Via CNI| P3
    P2 <-->|Via CNI| P4

    N1 --- CNI --- N2

    style CNI fill:#d4edda,stroke:#28a745
```

### Calico vs Flannel : faire le bon choix

Deux plugins CNI dominent le paysage pour les clusters de
formation et de production : Calico et Flannel. Comment choisir
entre les deux ? La réponse dépend de vos besoins en matière de
fonctionnalités réseau avancées.

**Flannel** est le plugin le plus simple. Il crée un réseau
overlay basé sur VXLAN qui permet la communication pod-à-pod
entre les noeuds. Son installation se fait en une seule commande
et il fonctionne de manière transparente. En revanche, il ne
propose pas de fonctionnalités avancées comme les
NetworkPolicies (les règles de pare-feu au niveau pod). Si vous
avez besoin d'isoler le trafic réseau entre vos services (par
exemple, empêcher le frontend d'accéder directement à la base de
données), Flannel ne vous le permet pas nativement.

**Calico** est plus complet. Il supporte deux modes de
fonctionnement : overlay (VXLAN, similaire à Flannel) et routage
BGP (protocole utilisé par les routeurs Internet). Surtout,
Calico implémente nativement les NetworkPolicies de Kubernetes,
ce qui vous permet de définir des règles de pare-feu granulaires
au niveau des pods. C'est un avantage majeur pour la sécurité
et c'est la raison pour laquelle nous l'utiliserons dans cette
formation : vous en aurez besoin dans le module 11 lorsque vous
travaillerez sur les NetworkPolicies.

| Critère | Flannel | Calico |
|---------|---------|--------|
| Complexité | Très simple | Modérée |
| NetworkPolicies | Non | Oui |
| Performance | Bonne | Très bonne |
| Mode réseau | VXLAN | VXLAN ou BGP |
| CIDR par défaut | 10.244.0.0/16 | 192.168.0.0/16 |
| Cas d'usage | Formation, petits clusters | Production, sécurité |

### Installation de Calico

L'installation de Calico se fait en appliquant un manifeste YAML
depuis le control plane. Ce manifeste déploie plusieurs
composants : le `calico-node` DaemonSet (un agent réseau sur
chaque noeud), le `calico-kube-controllers` Deployment (qui
synchronise les politiques réseau avec l'API Kubernetes), et les
CustomResourceDefinitions (CRD) qui étendent l'API Kubernetes
avec les ressources spécifiques à Calico.

Avant d'installer Calico, vérifiez que le CIDR que vous avez
spécifié lors de `kubeadm init` correspond à celui attendu par
Calico. Si vous avez utilisé `--pod-network-cidr=192.168.0.0/16`,
vous êtes aligné avec la configuration par défaut de Calico.

```bash
# Sur le control plane
# Télécharger et appliquer le manifeste Calico
kubectl apply -f \
  https://raw.githubusercontent.com/projectcalico/\
calico/v3.28.0/manifests/calico.yaml
```

L'installation prend quelques minutes. Calico télécharge ses
images Docker et déploie ses composants sur le cluster.

#### Exemple pratique {id="exemple-verification-calico"}

Après l'installation, suivez cette procédure de vérification
en trois étapes pour vous assurer que Calico est opérationnel :

```bash
# Étape 1 : Vérifier les pods Calico
kubectl get pods -n kube-system -l k8s-app=calico-node
# Chaque noeud doit avoir un pod calico-node
# en état Running

# Étape 2 : Vérifier le contrôleur Calico
kubectl get pods -n kube-system \
  -l k8s-app=calico-kube-controllers
# Doit être Running

# Étape 3 : Vérifier que CoreDNS est passé
# en Running
kubectl get pods -n kube-system -l k8s-app=kube-dns
# Les deux pods CoreDNS doivent être Running
```

Si CoreDNS est passé de `Pending` à `Running`, le plugin réseau
fonctionne correctement. C'est le meilleur indicateur de
succès.

Vérifiez également l'état du noeud control plane :

```bash
kubectl get nodes
```

Le noeud doit maintenant afficher le statut `Ready` au lieu de
`NotReady`. C'est la preuve que le réseau des pods est
opérationnel et que le cluster peut commencer à accueillir des
charges de travail.

```mermaid
flowchart TD
    A["Installation de Calico"]
    A --> B["DaemonSet calico-node<br/>déployé sur chaque noeud"]
    A --> C["Deployment<br/>calico-kube-controllers"]
    A --> D["CRDs Calico installées"]

    B --> E{"CoreDNS passe<br/>en Running ?"}
    E -->|Oui| F["CNI opérationnel"]
    E -->|Non| G["Vérifier les logs :<br/>kubectl logs -n kube-system<br/>calico-node-xxxxx"]

    F --> H["Noeud passe<br/>en Ready"]

    style F fill:#d4edda,stroke:#28a745
    style G fill:#f8d7da,stroke:#dc3545
```

### Dépannage courant de l'installation CNI

Si les pods Calico ne démarrent pas, les causes les plus
fréquentes sont un problème de CIDR incompatible ou un problème
de connectivité réseau entre les noeuds.

Pour diagnostiquer, consultez les logs du pod `calico-node` :

```bash
# Identifier le pod calico-node
kubectl get pods -n kube-system \
  -l k8s-app=calico-node

# Consulter les logs
kubectl logs -n kube-system \
  calico-node-xxxxx -c calico-node
```

Si vous voyez des messages liés au CIDR, vérifiez que la variable
`CALICO_IPV4POOL_CIDR` dans le manifeste correspond au
`--pod-network-cidr` utilisé lors de `kubeadm init`. Si les
valeurs diffèrent, vous devrez soit réinitialiser le cluster avec
le bon CIDR, soit modifier le manifeste Calico avant de
l'appliquer.

#### Exercice 1

Votre collègue a initialisé un cluster avec
`--pod-network-cidr=10.244.0.0/16` (le CIDR de Flannel) mais
souhaite maintenant utiliser Calico. Expliquez le problème
potentiel et proposez deux solutions.

##### Correction exercice 1 {collapsible="true"}

Le problème est que Calico utilise par défaut le CIDR
`192.168.0.0/16`. Si le cluster a été initialisé avec
`10.244.0.0/16`, il y a un désalignement entre le CIDR configuré
dans le control plane et celui que Calico va tenter d'utiliser.

**Solution 1** : Modifier le manifeste Calico avant de
l'appliquer.

```bash
# Télécharger le manifeste
curl -O https://raw.githubusercontent.com/\
projectcalico/calico/v3.28.0/manifests/calico.yaml

# Modifier le CIDR dans le fichier
# Chercher CALICO_IPV4POOL_CIDR et remplacer
# la valeur par 10.244.0.0/16
sed -i \
  's|192.168.0.0/16|10.244.0.0/16|g' \
  calico.yaml

# Appliquer le manifeste modifié
kubectl apply -f calico.yaml
```

**Solution 2** : Réinitialiser le cluster avec le bon CIDR.

```bash
# Sur le control plane
sudo kubeadm reset
sudo kubeadm init \
  --advertise-addr=<IP> \
  --pod-network-cidr=192.168.0.0/16
```

La solution 1 est préférable si le cluster contient déjà des
données ou des configurations importantes. La solution 2 est plus
propre si le cluster vient d'être créé et ne contient rien
d'autre que les composants système.

## Exercice final

Vous devez préparer une documentation comparative des plugins
CNI pour aider votre équipe à choisir le bon plugin selon le
contexte du projet. Installez Calico sur votre cluster, vérifiez
son bon fonctionnement, puis rédigez un test de validation
complet sous forme de script bash qui vérifie automatiquement
que le CNI est opérationnel (état des pods Calico, état de
CoreDNS, état des noeuds, et un test de résolution DNS en
créant un pod temporaire).

### Correction exercice final {collapsible="true"}

Voici le script de validation :

```bash
#!/bin/bash
# validate-cni.sh
# Script de validation du plugin CNI

echo "=== Validation du CNI ==="
ERRORS=0

# Test 1 : Pods calico-node
echo ""
echo "--- Test 1 : Pods calico-node ---"
CALICO_RUNNING=$(kubectl get pods \
  -n kube-system \
  -l k8s-app=calico-node \
  --field-selector=status.phase=Running \
  --no-headers 2>/dev/null | wc -l)
CALICO_TOTAL=$(kubectl get pods \
  -n kube-system \
  -l k8s-app=calico-node \
  --no-headers 2>/dev/null | wc -l)

if [ "$CALICO_RUNNING" -eq "$CALICO_TOTAL" ] \
  && [ "$CALICO_TOTAL" -gt 0 ]; then
  echo "[OK] $CALICO_RUNNING/$CALICO_TOTAL"
  echo "     calico-node Running"
else
  echo "[KO] $CALICO_RUNNING/$CALICO_TOTAL"
  echo "     calico-node Running"
  ERRORS=$((ERRORS + 1))
fi

# Test 2 : CoreDNS
echo ""
echo "--- Test 2 : Pods CoreDNS ---"
DNS_RUNNING=$(kubectl get pods \
  -n kube-system \
  -l k8s-app=kube-dns \
  --field-selector=status.phase=Running \
  --no-headers 2>/dev/null | wc -l)

if [ "$DNS_RUNNING" -ge 2 ]; then
  echo "[OK] $DNS_RUNNING pods CoreDNS Running"
else
  echo "[KO] $DNS_RUNNING pods CoreDNS Running"
  echo "     (minimum attendu : 2)"
  ERRORS=$((ERRORS + 1))
fi

# Test 3 : Noeuds Ready
echo ""
echo "--- Test 3 : État des noeuds ---"
NOT_READY=$(kubectl get nodes \
  --no-headers 2>/dev/null \
  | grep -c "NotReady")

if [ "$NOT_READY" -eq 0 ]; then
  echo "[OK] Tous les noeuds sont Ready"
else
  echo "[KO] $NOT_READY noeud(s) NotReady"
  ERRORS=$((ERRORS + 1))
fi

# Test 4 : Résolution DNS
echo ""
echo "--- Test 4 : Résolution DNS ---"
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -i --wait \
  -- nslookup kubernetes.default \
  > /tmp/dns-test.log 2>&1

if grep -q "Address" /tmp/dns-test.log; then
  echo "[OK] Résolution DNS fonctionnelle"
else
  echo "[KO] Résolution DNS échouée"
  cat /tmp/dns-test.log
  ERRORS=$((ERRORS + 1))
fi

# Résumé
echo ""
echo "=== Résumé ==="
if [ $ERRORS -eq 0 ]; then
  echo "CNI opérationnel : tous les tests OK"
else
  echo "$ERRORS test(s) en échec"
fi
```

Ce script effectue quatre vérifications complémentaires. Le
test DNS est particulièrement important : il crée un pod
temporaire qui tente de résoudre le nom `kubernetes.default`,
ce qui valide la chaîne complète (CNI fonctionnel, CoreDNS
fonctionnel, communication pod-to-service fonctionnelle).

## Conclusion de la partie

Vous avez installé Calico comme plugin CNI et compris son rôle
fondamental dans l'architecture réseau de Kubernetes. Vous savez
maintenant pourquoi les pods CoreDNS restaient en `Pending` et
comment vérifier que le réseau est opérationnel. Vous connaissez
également les différences entre Calico et Flannel, et les
critères de choix pour un projet. Votre control plane est
maintenant pleinement fonctionnel et prêt à accueillir des
workers.
