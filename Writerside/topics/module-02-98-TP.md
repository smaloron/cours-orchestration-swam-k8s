# TP : Provisionnement d'un laboratoire multi-noeuds

## Introduction

### Contexte du TP

Vous venez d'intégrer une équipe DevOps dans une entreprise qui
développe une application e-commerce en microservices. L'équipe
utilise Docker Swarm pour l'orchestration de ses conteneurs en
production. Votre responsable vous demande de mettre en place un
environnement de laboratoire local qui reproduit l'architecture
de production : un noeud manager et deux noeuds workers, tous
équipés de Docker.

Cet environnement servira à toute l'équipe pour tester les
déploiements avant de les pousser en production. Il doit donc être
reproductible (n'importe quel membre de l'équipe doit pouvoir le
recréer à l'identique) et documenté.

### Objectifs du TP

- Rédiger des fichiers cloud-init professionnels et réutilisables
- Automatiser le provisionnement complet d'un environnement
  multi-noeuds
- Valider la connectivité réseau et le bon fonctionnement des
  outils installés
- Documenter l'environnement pour le reste de l'équipe
- Simuler un cas d'usage réel de communication entre services

### Durée estimée

1 heure 30 minutes

### Prérequis techniques

- Multipass installé et fonctionnel sur votre machine
- Au moins 8 Go de RAM disponibles sur votre machine hôte
  (6 Go seront alloués aux VM)
- 40 Go d'espace disque disponible
- Connexion internet pour le téléchargement de Docker

## Étape 1 : Préparation des fichiers cloud-init

### 1.1 Fichier cloud-init pour les noeuds Docker

Créez un fichier `cloud-init-node.yaml` qui prépare une VM à
rejoindre un cluster Docker Swarm. Ce fichier doit :

- Mettre à jour les paquets système
- Installer Docker CE via le script officiel
- Installer les utilitaires suivants : `curl`, `wget`, `jq`,
  `net-tools`, `htop`
- Ajouter l'utilisateur `ubuntu` au groupe `docker`
- Créer un répertoire `/opt/app` avec les bonnes permissions
  (propriétaire : `ubuntu`)
- Créer un fichier `/etc/environment.d/lab.conf` contenant la
  variable `LAB_ENV=development`

### 1.2 Fichier cloud-init spécialisé pour le manager

Créez un second fichier `cloud-init-manager.yaml` qui étend la
configuration précédente en ajoutant :

- L'installation de `docker-compose-plugin` (via le script Docker)
- Un fichier `/home/ubuntu/ROLE` contenant le texte `manager`

<tip>
Vous pouvez dupliquer le fichier node et ajouter les éléments
spécifiques au manager. Cloud-init ne supporte pas l'héritage de
fichiers, donc chaque fichier doit être autonome.
</tip>

## Étape 2 : Script de provisionnement automatisé

### 2.1 Rédaction du script principal

Créez un script `provision-lab.sh` qui automatise la création de
l'environnement complet. Le script doit :

- Vérifier que Multipass est installé (afficher un message d'erreur
  et quitter sinon)
- Vérifier que les fichiers cloud-init existent
- Supprimer les VM existantes portant les mêmes noms (si elles
  existent) pour garantir un environnement propre
- Créer les VM suivantes :

| Nom | CPU | RAM | Disque | Cloud-init |
|-----|-----|-----|--------|------------|
| swarm-mgr | 2 | 2G | 15G | cloud-init-manager.yaml |
| swarm-w1 | 2 | 2G | 10G | cloud-init-node.yaml |
| swarm-w2 | 2 | 2G | 10G | cloud-init-node.yaml |

- Attendre la fin de cloud-init sur chaque VM
- Afficher la progression à l'utilisateur

### 2.2 Ajout de la vérification automatique

Complétez le script pour qu'après la création, il effectue
automatiquement :

- La vérification de Docker sur chaque VM (`docker --version`)
- La vérification de la présence de `jq` sur chaque VM
- Le test de connectivité (ping) entre toutes les paires de VM
- L'affichage d'un tableau récapitulatif au format :

```text
============================================
LABORATOIRE SWARM - RECAPITULATIF
============================================
NOM          IP              DOCKER    ROLE
--------------------------------------------
swarm-mgr    192.168.64.2    27.x.x    manager
swarm-w1     192.168.64.3    27.x.x    worker
swarm-w2     192.168.64.4    27.x.x    worker
============================================
Connectivite : 6/6 tests reussis
============================================
```

## Étape 3 : Validation fonctionnelle

### 3.1 Test de communication inter-VM avec Docker

Une fois l'environnement provisionné, validez la communication en
déployant un mini-service de test :

1. Sur `swarm-mgr`, lancez un conteneur nginx exposé sur le
   port 8080
2. Depuis `swarm-w1`, utilisez `curl` pour accéder au nginx de
   `swarm-mgr`
3. Depuis `swarm-w2`, faites la même vérification
4. Depuis votre machine hôte, accédez au nginx via le navigateur

### 3.2 Test de transfert de fichiers

1. Créez un fichier `app-config.json` sur votre machine hôte avec
   le contenu suivant :

```json
{
  "app_name": "e-commerce-lab",
  "version": "1.0.0",
  "database": {
    "host": "swarm-mgr",
    "port": 5432
  },
  "cache": {
    "host": "swarm-w1",
    "port": 6379
  }
}
```

2. Transférez ce fichier vers le répertoire `/opt/app/` de chaque
   VM
3. Vérifiez que le fichier est bien présent et lisible sur chaque
   VM

## Étape 4 : Documentation et script de nettoyage

### 4.1 Script de nettoyage

Créez un script `teardown-lab.sh` qui :

- Arrête toutes les VM du laboratoire
- Les supprime proprement (delete + purge)
- Affiche un message de confirmation

### 4.2 Fichier README

Créez un fichier `README.md` qui documente votre environnement de
laboratoire. Ce fichier doit contenir :

- La description de l'environnement
- Les prérequis pour l'utiliser
- Les commandes pour le provisionnement et le nettoyage
- La liste des VM avec leurs caractéristiques
- Les éventuelles limitations ou points d'attention connus

## Correction du TP {collapsible="true"}

### Fichier `cloud-init-node.yaml`

```yaml
#cloud-config
package_update: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - wget
  - gnupg
  - lsb-release
  - jq
  - net-tools
  - htop
runcmd:
  - curl -fsSL https://get.docker.com | sh
  - usermod -aG docker ubuntu
  - mkdir -p /opt/app
  - chown ubuntu:ubuntu /opt/app
  - mkdir -p /etc/environment.d
write_files:
  - path: /etc/environment.d/lab.conf
    content: |
      LAB_ENV=development
    permissions: "0644"
  - path: /home/ubuntu/ROLE
    content: |
      worker
    owner: ubuntu:ubuntu
    permissions: "0644"
```

### Fichier `cloud-init-manager.yaml`

```yaml
#cloud-config
package_update: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - wget
  - gnupg
  - lsb-release
  - jq
  - net-tools
  - htop
runcmd:
  - curl -fsSL https://get.docker.com | sh
  - usermod -aG docker ubuntu
  - mkdir -p /opt/app
  - chown ubuntu:ubuntu /opt/app
  - mkdir -p /etc/environment.d
write_files:
  - path: /etc/environment.d/lab.conf
    content: |
      LAB_ENV=development
    permissions: "0644"
  - path: /home/ubuntu/ROLE
    content: |
      manager
    owner: ubuntu:ubuntu
    permissions: "0644"
```

### Script `provision-lab.sh`

```bash
#!/bin/bash
# provision-lab.sh
# Provisionnement du laboratoire Swarm

set -e

# Configuration
CI_MANAGER="cloud-init-manager.yaml"
CI_NODE="cloud-init-node.yaml"

declare -A VM_CONFIG
VM_CONFIG=(
  ["swarm-mgr"]="2:2G:15G:${CI_MANAGER}"
  ["swarm-w1"]="2:2G:10G:${CI_NODE}"
  ["swarm-w2"]="2:2G:10G:${CI_NODE}"
)

NODES="swarm-mgr swarm-w1 swarm-w2"

# Fonctions utilitaires
check_prereqs() {
  echo "=== Verification des prerequis ==="

  if ! command -v multipass &> /dev/null; then
    echo "ERREUR : Multipass non installe."
    echo "Installez-le depuis https://multipass.run"
    exit 1
  fi
  echo "  [OK] Multipass installe"

  for CI_FILE in "${CI_MANAGER}" "${CI_NODE}"; do
    if [ ! -f "${CI_FILE}" ]; then
      echo "ERREUR : ${CI_FILE} introuvable."
      exit 1
    fi
    echo "  [OK] ${CI_FILE} present"
  done
  echo ""
}

cleanup_existing() {
  echo "=== Nettoyage des VM existantes ==="
  for NODE in ${NODES}; do
    STATE=$(multipass info "${NODE}" \
      2>/dev/null | grep State \
      | awk '{print $2}' || true)
    if [ -n "${STATE}" ]; then
      echo "  Suppression de ${NODE}..."
      multipass delete "${NODE}" 2>/dev/null \
        || true
    fi
  done
  multipass purge 2>/dev/null || true
  echo "  Nettoyage termine"
  echo ""
}

create_vms() {
  echo "=== Creation des VM ==="
  for NODE in ${NODES}; do
    IFS=':' read -r CPUS MEM DISK CI \
      <<< "${VM_CONFIG[${NODE}]}"

    echo "  Creation de ${NODE}"\
      "(${CPUS} CPU, ${MEM} RAM, ${DISK})..."
    multipass launch \
      --name "${NODE}" \
      --cpus "${CPUS}" \
      --memory "${MEM}" \
      --disk "${DISK}" \
      --cloud-init "${CI}"
    echo "  ${NODE} cree"
  done
  echo ""
}

wait_cloud_init() {
  echo "=== Attente de cloud-init ==="
  for NODE in ${NODES}; do
    echo -n "  ${NODE} : en cours..."
    multipass exec "${NODE}" -- \
      cloud-init status --wait \
      > /dev/null 2>&1
    echo " OK"
  done
  echo ""
}

verify_docker() {
  echo "=== Verification de Docker ==="
  local all_ok=true
  for NODE in ${NODES}; do
    VER=$(multipass exec "${NODE}" -- \
      docker --version 2>/dev/null || true)
    if [ -n "${VER}" ]; then
      echo "  [OK] ${NODE}: ${VER}"
    else
      echo "  [ECHEC] ${NODE}: Docker absent"
      all_ok=false
    fi
  done
  echo ""
  ${all_ok}
}

verify_tools() {
  echo "=== Verification des outils ==="
  for NODE in ${NODES}; do
    JQ=$(multipass exec "${NODE}" -- \
      jq --version 2>/dev/null || true)
    if [ -n "${JQ}" ]; then
      echo "  [OK] ${NODE}: jq ${JQ}"
    else
      echo "  [ECHEC] ${NODE}: jq absent"
    fi
  done
  echo ""
}

test_connectivity() {
  echo "=== Test de connectivite ==="
  local total=0
  local success=0

  for SRC in ${NODES}; do
    for DST in ${NODES}; do
      if [ "${SRC}" != "${DST}" ]; then
        total=$((total + 1))
        DST_IP=$(multipass info "${DST}" \
          | grep IPv4 | awk '{print $2}')
        RESULT=$(multipass exec "${SRC}" -- \
          ping -c 1 -W 2 "${DST_IP}" \
          2>/dev/null \
          | grep "1 received" || true)
        if [ -n "${RESULT}" ]; then
          echo "  [OK] ${SRC} -> ${DST}"
          success=$((success + 1))
        else
          echo "  [ECHEC] ${SRC} -> ${DST}"
        fi
      fi
    done
  done
  echo ""
  echo "  Resultat : ${success}/${total}"
  echo ""
}

print_summary() {
  echo "========================================"
  echo "LABORATOIRE SWARM - RECAPITULATIF"
  echo "========================================"
  printf "%-12s %-16s %-10s %s\n" \
    "NOM" "IP" "DOCKER" "ROLE"
  echo "----------------------------------------"

  for NODE in ${NODES}; do
    IP=$(multipass info "${NODE}" \
      | grep IPv4 | awk '{print $2}')
    VER=$(multipass exec "${NODE}" -- \
      docker --version 2>/dev/null \
      | grep -oP '\d+\.\d+\.\d+' || echo "N/A")
    ROLE=$(multipass exec "${NODE}" -- \
      cat /home/ubuntu/ROLE 2>/dev/null \
      | tr -d '\n' || echo "N/A")
    printf "%-12s %-16s %-10s %s\n" \
      "${NODE}" "${IP}" "${VER}" "${ROLE}"
  done
  echo "========================================"
}

# Exécution principale
check_prereqs
cleanup_existing
create_vms
wait_cloud_init
verify_docker
verify_tools
test_connectivity
print_summary

echo ""
echo "Laboratoire operationnel !"
echo "Vous pouvez commencer le module 3."
```

### Étape 3 : Validation fonctionnelle

```bash
# 3.1 Test de communication inter-VM

# Lancer nginx sur swarm-mgr
multipass exec swarm-mgr -- \
  docker run -d -p 8080:80 --name test-web nginx

# Récupérer l'IP du manager
MGR_IP=$(multipass info swarm-mgr \
  | grep IPv4 | awk '{print $2}')

# Test depuis swarm-w1
multipass exec swarm-w1 -- \
  curl -s http://${MGR_IP}:8080 | head -5
# Résultat : code HTML de nginx

# Test depuis swarm-w2
multipass exec swarm-w2 -- \
  curl -s http://${MGR_IP}:8080 | head -5

# Test depuis l'hôte
curl -s http://${MGR_IP}:8080 | head -5

# Nettoyage du conteneur de test
multipass exec swarm-mgr -- \
  docker rm -f test-web

# 3.2 Transfert de fichiers

# Créer le fichier de config
cat <<'EOF' > app-config.json
{
  "app_name": "e-commerce-lab",
  "version": "1.0.0",
  "database": {
    "host": "swarm-mgr",
    "port": 5432
  },
  "cache": {
    "host": "swarm-w1",
    "port": 6379
  }
}
EOF

# Transférer vers chaque VM
for NODE in swarm-mgr swarm-w1 swarm-w2; do
  multipass transfer app-config.json \
    ${NODE}:/opt/app/
done

# Vérifier sur chaque VM
for NODE in swarm-mgr swarm-w1 swarm-w2; do
  echo "=== ${NODE} ==="
  multipass exec ${NODE} -- \
    cat /opt/app/app-config.json | jq .
done
```

### Script `teardown-lab.sh`

```bash
#!/bin/bash
# teardown-lab.sh
# Nettoyage du laboratoire Swarm

NODES="swarm-mgr swarm-w1 swarm-w2"

echo "=== Arret des VM ==="
for NODE in ${NODES}; do
  echo "  Arret de ${NODE}..."
  multipass stop "${NODE}" 2>/dev/null || true
done

echo ""
echo "=== Suppression des VM ==="
for NODE in ${NODES}; do
  echo "  Suppression de ${NODE}..."
  multipass delete "${NODE}" 2>/dev/null || true
done

echo ""
echo "=== Purge ==="
multipass purge

echo ""
echo "Laboratoire supprime."
multipass list
```

### Fichier `README.md`

```markdown
# Laboratoire Docker Swarm

## Description

Environnement de laboratoire local simulant une
infrastructure Docker Swarm à 3 noeuds. Concu pour
tester les deploiements avant la mise en production.

## Prerequis

- Multipass installe (https://multipass.run)
- 8 Go de RAM disponibles minimum
- 40 Go d'espace disque
- Connexion internet

## Utilisation

### Provisionnement

    chmod +x provision-lab.sh
    ./provision-lab.sh

### Nettoyage

    chmod +x teardown-lab.sh
    ./teardown-lab.sh

## Machines virtuelles

| Nom | Role | CPU | RAM | Disque |
|-----|------|-----|-----|--------|
| swarm-mgr | Manager | 2 | 2G | 15G |
| swarm-w1 | Worker | 2 | 2G | 10G |
| swarm-w2 | Worker | 2 | 2G | 10G |

## Limitations

- Les adresses IP changent a chaque
  reprovisionnement
- Les VM partagent les ressources de la machine
  hôte (prevoir 8 Go de RAM minimum)
- Le réseau bridge Multipass peut nécessiter des
  ajustements sur Windows avec Hyper-V
```
