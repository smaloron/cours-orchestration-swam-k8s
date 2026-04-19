# Cloud-init et automatisation

## Introduction

Vous savez créer des VM Multipass et les personnaliser en termes de
ressources. Mais imaginez devoir créer trois machines identiques,
chacune avec Docker installé, un utilisateur configuré et des
paquets spécifiques. Allez-vous vous connecter à chaque VM et taper
les mêmes commandes trois fois de suite ? Bien sûr que non.

C'est comme préparer un gâteau pour trente personnes : vous n'allez
pas mesurer les ingrédients trente fois. Vous écrivez la recette une
fois, et vous la suivez autant de fois que nécessaire. Cloud-init
est cette recette : un fichier de configuration qui décrit tout ce
que la VM doit installer et configurer à son premier démarrage. Vous
l'écrivez une fois, et chaque VM créée avec ce fichier sera
identique, sans intervention manuelle.

### Qu'est-ce que cloud-init ?

Avez-vous déjà loué une voiture et trouvé le siège, les rétroviseurs
et la radio déjà réglés à vos préférences ? Cloud-init fait la même
chose pour les machines virtuelles : il personnalise une VM générique
selon vos besoins dès son premier démarrage.

Cloud-init est un standard de l'industrie cloud, développé
initialement par Canonical et aujourd'hui utilisé par tous les grands
fournisseurs cloud (AWS, Azure, GCP). Il s'agit d'un service qui
s'exécute automatiquement au premier démarrage d'une VM et applique
une configuration décrite dans un fichier YAML.

Le principe est simple : vous décrivez l'état souhaité de votre
machine dans un fichier, et cloud-init se charge de l'atteindre.
C'est une forme d'Infrastructure as Code à l'échelle d'une machine.

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant M as Multipass
    participant V as VM Ubuntu
    participant C as Cloud-init

    U->>M: multipass launch --cloud-init config.yaml
    M->>V: Création de la VM
    V->>C: Premier démarrage
    C->>V: Lecture du fichier config.yaml
    C->>V: Mise à jour des paquets
    C->>V: Installation des logiciels
    C->>V: Exécution des commandes
    C->>V: Écriture des fichiers
    V-->>U: VM prête et configurée
```

Les avantages de cloud-init dans notre contexte sont considérables :

- **Reproductibilité** : chaque VM créée avec le même fichier sera
  identique
- **Rapidité** : plus besoin de se connecter et taper des commandes
  manuellement
- **Versionnement** : le fichier YAML peut être stocké dans Git
- **Documentation** : le fichier décrit l'infrastructure de manière
  lisible

### Structure d'un fichier cloud-init

Comment se présente un fichier cloud-init ? C'est un document YAML
qui commence obligatoirement par le commentaire `#cloud-config` sur
la première ligne. Ce marqueur indique à cloud-init qu'il s'agit
bien d'un fichier de configuration à traiter.

Voici la structure générale avec les sections les plus utilisées :

```yaml
#cloud-config

# Mise à jour des paquets au démarrage
package_update: true
package_upgrade: true

# Paquets à installer
packages:
  - curl
  - git
  - htop

# Commandes à exécuter
# (après l'installation des paquets)
runcmd:
  - echo "VM configurée !" > /home/ubuntu/status.txt
  - systemctl enable docker

# Fichiers à créer
write_files:
  - path: /home/ubuntu/config.txt
    content: |
      param1=valeur1
      param2=valeur2
    owner: ubuntu:ubuntu
    permissions: "0644"
```

Examinons chaque section en détail :

**`package_update` et `package_upgrade`** : ces deux booléens
contrôlent la mise à jour de la liste des paquets (`apt update`) et
la mise à niveau des paquets existants (`apt upgrade`). Mettre
`package_update: true` est fortement recommandé pour s'assurer que
les paquets installés ensuite seront les plus récents.

**`packages`** : une liste de noms de paquets à installer via le
gestionnaire du système (apt sous Ubuntu). Chaque entrée correspond
à un `apt install -y <paquet>`.

**`runcmd`** : une liste de commandes shell exécutées
séquentiellement après l'installation des paquets. Chaque entrée
est une commande complète. C'est ici que vous placerez les scripts
d'installation plus complexes qui ne se résument pas à un paquet.

**`write_files`** : permet de créer des fichiers avec un contenu
spécifique. Le symbole `|` après `content:` indique un bloc
multi-lignes en YAML. Vous pouvez spécifier le propriétaire et les
permissions du fichier.

<warning>

L'indentation YAML est cruciale. Utilisez des espaces (pas de
tabulations) et respectez l'alignement. Une erreur d'indentation
rendra le fichier cloud-init invalide, et la VM démarrera sans
appliquer la configuration — sans message d'erreur visible.
</warning>

#### Exemple pratique {id="exemple-cloud-init-docker"}

Créons un fichier cloud-init qui installe Docker CE sur une VM
Ubuntu. C'est exactement le fichier que nous utiliserons pour
préparer nos nœuds Swarm :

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

Ce fichier fait deux choses essentielles :

1. Il installe les prérequis nécessaires au script d'installation
   de Docker (certificats, curl, etc.)
2. Il exécute le script officiel d'installation de Docker
   (`get.docker.com`) puis ajoute l'utilisateur `ubuntu` au groupe
   `docker` pour pouvoir utiliser Docker sans `sudo`

Sauvegardez ce contenu dans un fichier nommé `cloud-init-docker.yaml`
sur votre machine hôte.

### Lancement d'une VM avec cloud-init

L'utilisation du fichier cloud-init se fait via l'option
`--cloud-init` de la commande `multipass launch` :

```bash
# Lancer une VM avec cloud-init
multipass launch \
  --name docker-test \
  --cpus 2 \
  --memory 2G \
  --disk 10G \
  --cloud-init cloud-init-docker.yaml
```

<note>

Le traitement cloud-init s'exécute en arrière-plan après le
démarrage de la VM. La commande `multipass launch` peut rendre la
main avant que toutes les commandes `runcmd` soient terminées.
Pour vérifier l'avancement, consultez le journal cloud-init
dans la VM.
</note>

Pour vérifier que cloud-init a terminé son travail :

```bash
# Se connecter à la VM
multipass shell docker-test

# Vérifier le statut de cloud-init
cloud-init status --wait
# Résultat attendu : status: done

# Vérifier que Docker est installé
docker --version
# Résultat : Docker version 2x.x.x

# Vérifier que l'utilisateur ubuntu
# est dans le groupe docker
groups ubuntu
# Résultat : ubuntu ... docker

# Tester Docker sans sudo
docker run hello-world
```

Si toutes ces commandes fonctionnent, votre fichier cloud-init est
correct et votre VM est prête à héberger des conteneurs.

En cas de problème, consultez les logs cloud-init :

```bash
# Journal complet de cloud-init
sudo cat /var/log/cloud-init-output.log

# Résumé des erreurs éventuelles
sudo cat /var/log/cloud-init.log | grep -i error
```

#### Exercice 1

Écrivez un fichier cloud-init nommé `cloud-init-web.yaml` qui :

1. Met à jour les paquets
2. Installe `nginx` et `curl`
3. Crée un fichier `/var/www/html/index.html` contenant
   `<h1>Serveur provisionné par cloud-init</h1>`
4. S'assure que nginx est démarré

Lancez une VM avec ce fichier et vérifiez que le serveur web
répond correctement.

##### Correction exercice 1 {collapsible="true"}

Voici le fichier `cloud-init-web.yaml` :

```yaml
#cloud-config
package_update: true
packages:
  - nginx
  - curl
write_files:
  - path: /var/www/html/index.html
    content: |
      <h1>Serveur provisionné par cloud-init</h1>
    owner: www-data:www-data
    permissions: "0644"
runcmd:
  - systemctl enable nginx
  - systemctl start nginx
```

Et les commandes pour tester :

```bash
# Lancer la VM
multipass launch \
  --name web-ci \
  --cpus 1 \
  --memory 1G \
  --disk 5G \
  --cloud-init cloud-init-web.yaml

# Attendre que cloud-init termine
multipass exec web-ci -- \
  cloud-init status --wait

# Tester le serveur web depuis la VM
multipass exec web-ci -- \
  curl -s http://localhost
# Résultat attendu :
# <h1>Serveur provisionné par cloud-init</h1>

# Récupérer l'IP de la VM
multipass info web-ci | grep IPv4

# Tester depuis l'hôte (avec l'IP obtenue)
curl http://192.168.x.x
# Résultat attendu : la même page HTML

# Nettoyage
multipass delete web-ci && multipass purge
```

**Points clés** :

- L'ordre des sections dans le YAML n'est pas anodin :
  `write_files` est exécuté avant `runcmd`, ce qui garantit que
  la page HTML est en place avant que nginx ne démarre.
- Le propriétaire `www-data:www-data` est l'utilisateur sous
  lequel tourne nginx — cela évite les problèmes de permissions.

### Provisionnement multi-nœuds

L'intérêt majeur de cloud-init se révèle quand vous devez créer
plusieurs machines identiques. Au lieu de répéter les mêmes étapes
manuellement, vous utilisez le même fichier cloud-init pour chaque
VM et vous automatisez le tout dans un script shell.

Voici le script qui provisionne notre environnement de travail pour
Docker Swarm — trois VM avec Docker pré-installé :

```bash
#!/bin/bash
# provision-swarm.sh
# Provisionne 3 VM pour un cluster Docker Swarm

CLOUD_INIT="cloud-init-docker.yaml"

# Création des VM
for NODE in manager1 worker1 worker2; do
  echo "Creation de ${NODE}..."
  multipass launch \
    --name "${NODE}" \
    --cpus 2 \
    --memory 2G \
    --disk 10G \
    --cloud-init "${CLOUD_INIT}"
done

# Attente de la fin de cloud-init
for NODE in manager1 worker1 worker2; do
  echo "Attente de cloud-init sur ${NODE}..."
  multipass exec "${NODE}" -- \
    cloud-init status --wait
done

# Vérification
echo ""
echo "=== Etat des VM ==="
multipass list

echo ""
echo "=== Verification Docker ==="
for NODE in manager1 worker1 worker2; do
  VERSION=$(multipass exec "${NODE}" -- \
    docker --version 2>/dev/null)
  echo "${NODE}: ${VERSION}"
done
```

```mermaid
graph TB
    A[Script provision-swarm.sh] --> B[cloud-init-docker.yaml]
    B --> C[manager1<br/>2 CPU / 2G RAM<br/>Docker installé]
    B --> D[worker1<br/>2 CPU / 2G RAM<br/>Docker installé]
    B --> E[worker2<br/>2 CPU / 2G RAM<br/>Docker installé]

    style A fill:#f0f0f0,stroke:#333
    style B fill:#fff3cd,stroke:#333
    style C fill:#d4edda,stroke:#333
    style D fill:#d4edda,stroke:#333
    style E fill:#d4edda,stroke:#333
```

Pour lancer le provisionnement :

```bash
# Rendre le script exécutable
chmod +x provision-swarm.sh

# Lancer le provisionnement
./provision-swarm.sh
```

Le script prend environ 2 à 5 minutes selon votre connexion
internet (téléchargement de Docker) et la puissance de votre
machine. À la fin, vous disposez de trois VM Ubuntu identiques,
chacune avec Docker installé et prêt à l'emploi.

#### Exercice 2

Modifiez le script `provision-swarm.sh` pour qu'il accepte un
paramètre optionnel indiquant le nombre de workers souhaité. Par
défaut, il crée 2 workers. Exemple d'utilisation :

```bash
# 2 workers (défaut)
./provision-swarm.sh

# 4 workers
./provision-swarm.sh 4
```

##### Correction exercice 2 {collapsible="true"}

```bash
#!/bin/bash
# provision-swarm.sh
# Provisionne un cluster Swarm avec N workers

CLOUD_INIT="cloud-init-docker.yaml"
NUM_WORKERS=${1:-2}

# Construction de la liste de nœuds
NODES="manager1"
for i in $(seq 1 "${NUM_WORKERS}"); do
  NODES="${NODES} worker${i}"
done

echo "Provisionnement : ${NODES}"
echo "Nombre de workers : ${NUM_WORKERS}"

# Création des VM
for NODE in ${NODES}; do
  echo "Creation de ${NODE}..."
  multipass launch \
    --name "${NODE}" \
    --cpus 2 \
    --memory 2G \
    --disk 10G \
    --cloud-init "${CLOUD_INIT}"
done

# Attente de cloud-init
for NODE in ${NODES}; do
  echo "Attente cloud-init ${NODE}..."
  multipass exec "${NODE}" -- \
    cloud-init status --wait
done

# Vérification
echo ""
echo "=== Etat des VM ==="
multipass list

echo ""
echo "=== Verification Docker ==="
for NODE in ${NODES}; do
  VERSION=$(multipass exec "${NODE}" -- \
    docker --version 2>/dev/null)
  echo "${NODE}: ${VERSION}"
done
```

La clé de cette solution est l'utilisation de `${1:-2}` qui
assigne la valeur du premier argument au script, ou `2` par
défaut si aucun argument n'est fourni. La boucle `seq 1 N` génère
ensuite la liste des noms de workers.

## Exercice final

Vous êtes chargé de préparer un environnement de développement
pour votre équipe. Chaque développeur a besoin d'une VM avec :

- Docker installé
- Git installé
- Un répertoire `/home/ubuntu/projets` créé
- Un fichier `/home/ubuntu/.bashrc.d/aliases.sh` contenant les
  alias suivants :
  - `alias dk='docker'`
  - `alias dkc='docker compose'`
  - `alias dkps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'`
- Un message de bienvenue affiché à la connexion :
  "Environnement de dev pret - Docker et Git installes"

Écrivez le fichier cloud-init correspondant, lancez une VM de test
et vérifiez que tout fonctionne correctement (Docker, Git, alias,
message).

### Correction exercice final {collapsible="true"}

Voici le fichier `cloud-init-dev.yaml` :

```yaml
#cloud-config
package_update: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release
  - git
runcmd:
  - curl -fsSL https://get.docker.com | sh
  - usermod -aG docker ubuntu
  - mkdir -p /home/ubuntu/projets
  - chown ubuntu:ubuntu /home/ubuntu/projets
  - mkdir -p /home/ubuntu/.bashrc.d
  - chown ubuntu:ubuntu /home/ubuntu/.bashrc.d
  - |
    grep -q '.bashrc.d' /home/ubuntu/.bashrc || \
    echo 'for f in ~/.bashrc.d/*.sh; do
      [ -r "$f" ] && . "$f"
    done' >> /home/ubuntu/.bashrc
write_files:
  - path: /home/ubuntu/.bashrc.d/aliases.sh
    content: |
      alias dk='docker'
      alias dkc='docker compose'
      alias dkps='docker ps --format \
        "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
    owner: ubuntu:ubuntu
    permissions: "0644"
  - path: /etc/motd
    content: |
      Environnement de dev pret -
      Docker et Git installes
    permissions: "0644"
```

Commandes de test :

```bash
# Lancer la VM
multipass launch \
  --name dev-test \
  --cpus 2 \
  --memory 2G \
  --disk 10G \
  --cloud-init cloud-init-dev.yaml

# Attendre cloud-init
multipass exec dev-test -- \
  cloud-init status --wait

# Vérifier Docker
multipass exec dev-test -- docker --version

# Vérifier Git
multipass exec dev-test -- git --version

# Vérifier le répertoire projets
multipass exec dev-test -- ls -la /home/ubuntu/projets

# Vérifier les alias
multipass exec dev-test -- \
  cat /home/ubuntu/.bashrc.d/aliases.sh

# Vérifier le message de bienvenue
multipass exec dev-test -- cat /etc/motd

# Tester un alias en shell interactif
multipass shell dev-test
# Vous devriez voir le message de bienvenue
dk --version
# Résultat : Docker version ...
exit

# Nettoyage
multipass delete dev-test && multipass purge
```

**Points d'attention** :

- Le fichier `/etc/motd` (Message of the Day) est affiché
  automatiquement à chaque connexion SSH ou `multipass shell`.
- Les alias sont placés dans un répertoire `.bashrc.d/` plutôt
  que directement dans `.bashrc` pour éviter de modifier un
  fichier existant — c'est une bonne pratique d'organisation.
- La section `runcmd` ajoute le chargement automatique des
  fichiers `.bashrc.d/*.sh` dans le `.bashrc` existant.
- L'ordre d'exécution cloud-init garantit que `write_files`
  s'exécute avant `runcmd`, donc le fichier d'alias existe
  quand le `.bashrc` est modifié.

## Conclusion de la partie

Cloud-init transforme la création de VM en une opération
reproductible et automatisée. En décrivant l'état souhaité de vos
machines dans un fichier YAML versionnable, vous adoptez une
approche d'Infrastructure as Code à l'échelle de votre
environnement de développement. Cette compétence est directement
transférable au monde professionnel, où cloud-init est utilisé par
tous les grands fournisseurs cloud. Dans la partie suivante, vous
allez explorer la dimension réseau de vos VM — un aspect crucial
pour la suite, car les clusters Swarm et Kubernetes reposent
entièrement sur la communication entre nœuds.
