# Réseau entre VM Multipass

## Introduction

Vos VM sont créées, Docker est installé, tout semble prêt. Mais il
reste une question fondamentale : ces machines peuvent-elles se
parler entre elles ? Un cluster — qu'il soit Swarm ou Kubernetes —
est par essence un ensemble de machines qui communiquent en
permanence. Si le réseau ne fonctionne pas, rien ne fonctionne.

Imaginez trois musiciens d'un orchestre installés dans trois pièces
séparées. Chacun est talentueux individuellement, mais pour jouer
ensemble, ils doivent pouvoir s'entendre. Le réseau entre vos VM,
c'est le système de sonorisation qui permet à vos nœuds de se
coordonner. Avant de former un orchestre (le cluster), vérifions que
le son passe correctement.

### Réseau bridge par défaut

Comment Multipass connecte-t-il les VM entre elles et avec la
machine hôte ? La réponse tient en un mot : bridge.

Par défaut, Multipass crée un réseau bridge virtuel sur votre
machine hôte. Toutes les VM lancées sont automatiquement connectées
à ce réseau et reçoivent une adresse IP dans le même sous-réseau.
Ce mécanisme est transparent : vous n'avez rien à configurer.

```mermaid
graph TB
    subgraph "Machine hôte"
        H[Interface réseau hôte]
        B[Bridge Multipass<br/>192.168.64.0/24]
    end

    subgraph "Machines virtuelles"
        M1[manager1<br/>192.168.64.2]
        W1[worker1<br/>192.168.64.3]
        W2[worker2<br/>192.168.64.4]
    end

    H --- B
    B --- M1
    B --- W1
    B --- W2

    style B fill:#fff3cd,stroke:#333
    style M1 fill:#d4edda,stroke:#333
    style W1 fill:#d4edda,stroke:#333
    style W2 fill:#d4edda,stroke:#333
```

Le sous-réseau exact dépend de votre système d'exploitation et de
l'hyperviseur utilisé :

| OS | Hyperviseur | Sous-réseau typique |
|----|------------|-------------------|
| macOS | HyperKit | 192.168.64.0/24 |
| macOS | QEMU | 192.168.64.0/24 |
| Windows | Hyper-V | 172.x.x.0/24 |
| Linux | QEMU/KVM | 10.x.x.0/24 |

Les adresses IP sont attribuées dynamiquement par un serveur DHCP
intégré à Multipass. Elles peuvent changer si vous supprimez et
recréez une VM. Pour connaître l'adresse IP d'une VM à tout moment :

```bash
# Adresse IP d'une VM spécifique
multipass info manager1 | grep IPv4

# Adresses de toutes les VM
multipass list
```

La sortie de `multipass list` affiche un tableau avec le nom, l'état
et l'adresse IP de chaque VM :

```text
Name       State    IPv4             Image
manager1   Running  192.168.64.2     Ubuntu 24.04 LTS
worker1    Running  192.168.64.3     Ubuntu 24.04 LTS
worker2    Running  192.168.64.4     Ubuntu 24.04 LTS
```

### Communication inter-VM

La première vérification à effectuer dans tout environnement multi-
nœuds est la connectivité réseau. Chaque machine doit pouvoir
joindre toutes les autres. C'est le fondement sur lequel repose
l'ensemble de l'orchestration.

#### Test de connectivité avec ping

Le test le plus basique utilise la commande `ping` :

```bash
# Depuis manager1, pinger worker1
multipass exec manager1 -- \
  ping -c 3 192.168.64.3

# Depuis manager1, pinger worker2
multipass exec manager1 -- \
  ping -c 3 192.168.64.4

# Depuis worker1, pinger manager1
multipass exec worker1 -- \
  ping -c 3 192.168.64.2
```

Un résultat correct ressemble à ceci :

```text
PING 192.168.64.3 (192.168.64.3) 56(84) bytes
64 bytes from 192.168.64.3: icmp_seq=1 ttl=64 time=0.5ms
64 bytes from 192.168.64.3: icmp_seq=2 ttl=64 time=0.4ms
64 bytes from 192.168.64.3: icmp_seq=3 ttl=64 time=0.3ms

--- 192.168.64.3 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

L'information clé est `0% packet loss` — aucun paquet perdu signifie
que la connexion réseau est fiable.

#### Connexion SSH croisée

Au-delà du ping, vérifions que les VM peuvent établir des connexions
SSH entre elles. C'est important car Docker Swarm et Kubernetes
utilisent des protocoles réseau plus complexes que le simple ICMP :

```bash
# Depuis manager1, se connecter en SSH
# à worker1
multipass exec manager1 -- \
  ssh ubuntu@192.168.64.3 hostname
```

<note>
Par défaut, les VM Multipass n'ont pas de clé SSH configurée pour
la communication inter-VM. Pour le SSH croisé, vous pouvez soit
générer et distribuer des clés, soit utiliser cette approche dans
les scripts de provisionnement cloud-init. Pour les besoins de
notre formation, la connectivité IP (testée par ping) est
suffisante — les outils d'orchestration gèrent leur propre
authentification.
</note>

#### Script de vérification complète

Pour automatiser la vérification de connectivité, voici un script
qui teste toutes les combinaisons :

```bash
#!/bin/bash
# check-connectivity.sh
# Vérifie la connectivité entre toutes les VM

# Récupérer les noms et IP des VM
NODES=$(multipass list \
  --format csv \
  | tail -n +2 \
  | grep Running)

echo "=== Test de connectivite ==="
echo ""

# Pour chaque VM source
while IFS=',' read -r NAME STATE IPV4 REST; do
  # Nettoyer l'adresse IP
  IP=$(echo "${IPV4}" | tr -d ' ')

  # Pour chaque autre VM
  while IFS=',' read -r TNAME TSTATE TIPV4 TREST; do
    TIP=$(echo "${TIPV4}" | tr -d ' ')
    if [ "${NAME}" != "${TNAME}" ]; then
      RESULT=$(multipass exec "${NAME}" -- \
        ping -c 1 -W 2 "${TIP}" \
        2>/dev/null | grep "1 received")
      if [ -n "${RESULT}" ]; then
        echo "[OK] ${NAME} -> ${TNAME} (${TIP})"
      else
        echo "[ECHEC] ${NAME} -> ${TNAME} (${TIP})"
      fi
    fi
  done <<< "${NODES}"
done <<< "${NODES}"
```

Ce script parcourt toutes les VM en cours d'exécution et teste la
connectivité entre chaque paire. Un résultat entièrement vert
(`[OK]`) confirme que votre réseau est opérationnel pour la suite
de la formation.

#### Exercice 1

En supposant que vos trois VM (manager1, worker1, worker2) sont en
cours d'exécution, effectuez les tests de connectivité suivants :

1. Depuis chaque VM, envoyez 3 pings vers les deux autres
2. Depuis la machine hôte, envoyez un ping vers chaque VM
3. Notez les temps de réponse moyens (colonne `time`) — sont-ils
   inférieurs à 1 ms ?

##### Correction exercice 1 {collapsible="true"}

```bash
# Tests depuis manager1
multipass exec manager1 -- \
  ping -c 3 $(multipass info worker1 \
    | grep IPv4 | awk '{print $2}')

multipass exec manager1 -- \
  ping -c 3 $(multipass info worker2 \
    | grep IPv4 | awk '{print $2}')

# Tests depuis worker1
multipass exec worker1 -- \
  ping -c 3 $(multipass info manager1 \
    | grep IPv4 | awk '{print $2}')

multipass exec worker1 -- \
  ping -c 3 $(multipass info worker2 \
    | grep IPv4 | awk '{print $2}')

# Tests depuis worker2
multipass exec worker2 -- \
  ping -c 3 $(multipass info manager1 \
    | grep IPv4 | awk '{print $2}')

multipass exec worker2 -- \
  ping -c 3 $(multipass info worker1 \
    | grep IPv4 | awk '{print $2}')

# Tests depuis l'hôte
ping -c 3 $(multipass info manager1 \
  | grep IPv4 | awk '{print $2}')
ping -c 3 $(multipass info worker1 \
  | grep IPv4 | awk '{print $2}')
ping -c 3 $(multipass info worker2 \
  | grep IPv4 | awk '{print $2}')
```

Les temps de réponse entre VM Multipass sur la même machine
physique sont typiquement inférieurs à **1 ms** (souvent autour
de 0.3 à 0.5 ms). C'est un réseau local virtuel, donc la latence
est minimale. Si vous observez des temps supérieurs à 5 ms ou des
pertes de paquets, vérifiez que votre pare-feu local ne bloque pas
le trafic entre VM.

### Accès aux services depuis la machine hôte

Un aspect pratique important : comment accéder à un service web
tournant dans une VM depuis votre navigateur sur la machine hôte ?

Bonne nouvelle : grâce au réseau bridge, les services exposés dans
une VM sont directement accessibles depuis l'hôte via l'adresse IP
de la VM. Aucune configuration de port-forwarding n'est nécessaire
dans la plupart des cas.

#### Exemple pratique {id="exemple-acces-service"}

Démonstration avec un serveur web nginx dans la VM `manager1` :

```bash
# Lancer nginx dans un conteneur Docker
# sur manager1
multipass exec manager1 -- \
  docker run -d -p 80:80 --name web nginx

# Récupérer l'IP de manager1
multipass info manager1 | grep IPv4
# Résultat : 192.168.64.2 (exemple)

# Depuis l'hôte, accéder au service
curl http://192.168.64.2
# Résultat : page HTML de nginx
```

Vous pouvez aussi ouvrir `http://192.168.64.2` dans votre
navigateur pour voir la page de bienvenue de nginx.

```mermaid
sequenceDiagram
    participant Nav as Navigateur (hôte)
    participant Bridge as Bridge Multipass
    participant VM as manager1 (192.168.64.2)
    participant Nginx as Conteneur nginx (:80)

    Nav->>Bridge: GET http://192.168.64.2
    Bridge->>VM: Routage vers la VM
    VM->>Nginx: Port 80 → conteneur
    Nginx-->>VM: Réponse HTML
    VM-->>Bridge: Réponse
    Bridge-->>Nav: Page nginx affichée
```

<warning>
Sur certaines configurations Windows avec Hyper-V, l'accès direct
aux VM depuis l'hôte peut nécessiter une configuration réseau
supplémentaire (switch externe). Si vous rencontrez des difficultés,
consultez la documentation Multipass pour votre version de Windows.
</warning>

### Diagnostic réseau

Que faire si la connectivité ne fonctionne pas ? Voici une liste
de vérifications à effectuer, classées par ordre de probabilité :

1. **Vérifier que les VM sont en Running** :
   `multipass list` — une VM arrêtée ne répond pas au ping

2. **Vérifier le pare-feu de l'hôte** : sur macOS et Windows, le
   pare-feu système peut bloquer le trafic vers les VM. Ajoutez
   une exception si nécessaire.

3. **Vérifier le pare-feu dans les VM** : Ubuntu n'active pas
   `ufw` par défaut dans les images cloud, mais vérifiez :

```bash
multipass exec manager1 -- sudo ufw status
# Résultat attendu : Status: inactive
```

4. **Vérifier les interfaces réseau** :

```bash
multipass exec manager1 -- ip addr show
# Cherchez l'interface avec l'IP attendue
# (généralement ens3 ou eth0)
```

5. **Redémarrer les VM** : parfois, un simple
   `multipass stop && multipass start` résout le problème.

#### Exercice 2

Un collègue vous signale qu'il ne parvient pas à accéder à un
serveur web lancé dans sa VM `app-server`. Décrivez la procédure de
diagnostic que vous suivriez, en listant les commandes à exécuter
dans l'ordre.

##### Correction exercice 2 {collapsible="true"}

Procédure de diagnostic réseau, du plus simple au plus complexe :

```bash
# 1. La VM est-elle en cours d'exécution ?
multipass list
# Vérifier que app-server est en Running

# 2. Quelle est l'adresse IP de la VM ?
multipass info app-server | grep IPv4

# 3. L'hôte peut-il joindre la VM ?
ping -c 3 <IP_DE_LA_VM>
# Si échec : problème réseau bridge/pare-feu

# 4. Le service web tourne-t-il dans la VM ?
multipass exec app-server -- \
  curl -s http://localhost
# Si échec : le serveur web n'est pas démarré

# 5. Le port est-il en écoute ?
multipass exec app-server -- \
  ss -tlnp | grep :80
# Si rien : le service n'écoute pas sur le
# bon port

# 6. Le pare-feu bloque-t-il le trafic ?
multipass exec app-server -- \
  sudo ufw status
# Si actif : vérifier les règles

# 7. Si Docker est utilisé, le port est-il
#    publié ?
multipass exec app-server -- docker ps
# Vérifier la colonne PORTS :
# 0.0.0.0:80->80/tcp attendu

# 8. Tester depuis une autre VM
multipass exec manager1 -- \
  curl -s http://<IP_APP_SERVER>
# Si ça fonctionne depuis une VM mais pas
# depuis l'hôte : problème de routage hôte
```

**Méthodologie** : on procède toujours du plus simple (la VM
est-elle allumée ?) vers le plus complexe (configuration réseau
détaillée). Cette approche systématique évite de perdre du temps
sur des pistes complexes alors que le problème est parfois trivial.

## Exercice final

Mettez en place l'environnement complet de travail pour les modules
suivants. Cet exercice combine tout ce que vous avez appris dans ce
module :

1. Rédigez un fichier `cloud-init-docker.yaml` qui installe Docker
   CE sur une VM Ubuntu
2. Écrivez un script `setup-lab.sh` qui :
   - Crée trois VM nommées `manager1`, `worker1`, `worker2` avec
     2 CPU, 2 Go de RAM et 10 Go de disque chacune
   - Utilise le fichier cloud-init pour pré-installer Docker
   - Attend la fin de cloud-init sur chaque VM
   - Teste la connectivité entre toutes les paires de VM
   - Vérifie que Docker est fonctionnel sur chaque VM
   - Affiche un récapitulatif final avec le nom et l'IP de chaque VM
3. Exécutez le script et vérifiez que l'environnement est
   opérationnel
4. Depuis votre machine hôte, lancez un conteneur nginx sur
   `manager1` et accédez-y via le navigateur

### Correction exercice final {collapsible="true"}

**Fichier `cloud-init-docker.yaml`** :

```yaml
#cloud-config
package_update: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release
runcmd:
  - curl -fsSL https://get.docker.com | sh
  - usermod -aG docker ubuntu
```

**Script `setup-lab.sh`** :

```bash
#!/bin/bash
# setup-lab.sh
# Mise en place de l'environnement complet

set -e

CLOUD_INIT="cloud-init-docker.yaml"
NODES="manager1 worker1 worker2"

# Vérifier que le fichier cloud-init existe
if [ ! -f "${CLOUD_INIT}" ]; then
  echo "Erreur : ${CLOUD_INIT} introuvable"
  exit 1
fi

echo "=== Creation des VM ==="
for NODE in ${NODES}; do
  echo "  Creation de ${NODE}..."
  multipass launch \
    --name "${NODE}" \
    --cpus 2 \
    --memory 2G \
    --disk 10G \
    --cloud-init "${CLOUD_INIT}"
done

echo ""
echo "=== Attente de cloud-init ==="
for NODE in ${NODES}; do
  echo "  Attente sur ${NODE}..."
  multipass exec "${NODE}" -- \
    cloud-init status --wait
  echo "  ${NODE} : OK"
done

echo ""
echo "=== Verification Docker ==="
ALL_OK=true
for NODE in ${NODES}; do
  VERSION=$(multipass exec "${NODE}" -- \
    docker --version 2>/dev/null || true)
  if [ -n "${VERSION}" ]; then
    echo "  [OK] ${NODE}: ${VERSION}"
  else
    echo "  [ECHEC] ${NODE}: Docker absent"
    ALL_OK=false
  fi
done

echo ""
echo "=== Test de connectivite ==="
for SRC in ${NODES}; do
  for DST in ${NODES}; do
    if [ "${SRC}" != "${DST}" ]; then
      DST_IP=$(multipass info "${DST}" \
        | grep IPv4 | awk '{print $2}')
      PING=$(multipass exec "${SRC}" -- \
        ping -c 1 -W 2 "${DST_IP}" \
        2>/dev/null \
        | grep "1 received" || true)
      if [ -n "${PING}" ]; then
        echo "  [OK] ${SRC} -> ${DST}"
      else
        echo "  [ECHEC] ${SRC} -> ${DST}"
        ALL_OK=false
      fi
    fi
  done
done

echo ""
echo "=== Recapitulatif ==="
echo "----------------------------"
printf "%-12s %s\n" "NOM" "IP"
echo "----------------------------"
for NODE in ${NODES}; do
  IP=$(multipass info "${NODE}" \
    | grep IPv4 | awk '{print $2}')
  printf "%-12s %s\n" "${NODE}" "${IP}"
done
echo "----------------------------"

if [ "${ALL_OK}" = true ]; then
  echo ""
  echo "Environnement operationnel !"
  echo "Vous etes pret pour le module 3."
else
  echo ""
  echo "Attention : des erreurs ont ete"
  echo "detectees. Verifiez les lignes"
  echo "[ECHEC] ci-dessus."
fi
```

**Test du serveur web** :

```bash
# Lancer le script
chmod +x setup-lab.sh
./setup-lab.sh

# Lancer nginx sur manager1
multipass exec manager1 -- \
  docker run -d -p 80:80 --name web nginx

# Récupérer l'IP
IP=$(multipass info manager1 \
  | grep IPv4 | awk '{print $2}')

# Tester depuis l'hôte
curl http://${IP}
# Ou ouvrir http://${IP} dans le navigateur

# Nettoyage du conteneur de test
multipass exec manager1 -- \
  docker rm -f web
```

**Résultat attendu** : le script affiche un récapitulatif complet
avec toutes les vérifications au vert. Le serveur nginx est
accessible depuis le navigateur de la machine hôte. Votre
environnement est prêt pour le module 3 sur Docker Swarm.

## Conclusion de la partie

La connectivité réseau entre vos VM est le socle invisible mais
indispensable de tout ce qui suit. Grâce au réseau bridge de
Multipass, vos machines virtuelles communiquent entre elles et
avec votre machine hôte sans configuration supplémentaire. Vous
savez désormais diagnostiquer les problèmes de connectivité et
vérifier que votre environnement est opérationnel. Avec trois VM
Docker prêtes à l'emploi et un réseau fonctionnel, vous disposez
de toutes les briques nécessaires pour construire votre premier
cluster Docker Swarm dans le module suivant.
