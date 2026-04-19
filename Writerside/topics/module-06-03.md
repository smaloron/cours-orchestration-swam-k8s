# Mise à jour du cluster et maintenance

## Introduction

Un cluster en production n'est pas un système figé. Les images
applicatives évoluent, des correctifs de sécurité doivent être
appliqués, et les ressources inutilisées s'accumulent avec le
temps. La maintenance est une activité continue qui, si elle est
négligée, peut transformer un cluster performant en un système
fragile et imprévisible.

Pensez à l'entretien d'un immeuble. Même si tout fonctionne
parfaitement à la livraison, il faut régulièrement vérifier la
plomberie, repeindre les façades, nettoyer les parties communes
et mettre aux normes les installations électriques. Un immeuble
mal entretenu finit par poser des problèmes bien plus coûteux
que la maintenance régulière aurait pu prévenir. Un cluster
Docker Swarm suit la même logique : la maintenance proactive
évite les incidents majeurs.

Dans cette partie, vous apprendrez les procédures de maintenance
essentielles : mise à jour de Docker Engine sur un noeud sans
interruption de service, déploiement de nouvelles versions
applicatives en rolling update, nettoyage des ressources
obsolètes, et sauvegarde de l'état du cluster.

### Mise à jour d'un noeud sans interruption

Comment mettre à jour Docker Engine sur un noeud de production
sans interrompre les services ? Si vous redémarrez brutalement
un serveur pour appliquer une mise à jour, tous les conteneurs
qui y tournent seront arrêtés. Les utilisateurs subiront une
coupure, même brève.

La procédure recommandée repose sur trois étapes que vous avez
déjà croisées individuellement dans les modules précédents. Ici,
vous les combinez dans un workflow cohérent :

1. **Drain** : retirer le noeud du pool de tâches actives. Swarm
   redistribue les conteneurs du noeud vers les autres noeuds.
2. **Mise à jour** : appliquer les mises à jour système et Docker
   sur le noeud vidé, en toute sécurité.
3. **Réactivation** : remettre le noeud en service. Swarm peut
   à nouveau lui confier des tâches.

```plantuml
@startuml
!theme plain
skinparam backgroundColor transparent

title Procédure de mise à jour d'un noeud

|Manager|
start
:Drain du noeud cible;
note right
  docker node update
  --availability drain <noeud>
end note

|Noeud cible|
:Attendre la redistribution\ndes tâches;
:Appliquer les mises à jour\nsystème et Docker;
:Redémarrer si nécessaire;

|Manager|
:Réactiver le noeud;
note right
  docker node update
  --availability active <noeud>
end note
:Rééquilibrer les services\n(optionnel);
note right
  docker service update
  --force <service>
end note
stop
@enduml
```

Voici la séquence complète de commandes :

```bash
# Étape 1 : Drain du noeud
docker node update --availability drain worker1

# Vérifier que les tâches ont été redistribuées
docker node ps worker1
# Toutes les tâches doivent être "Shutdown"

# Étape 2 : Mise à jour sur le noeud
# (se connecter au noeud)
multipass shell worker1

# Mettre à jour le système
sudo apt-get update && sudo apt-get upgrade -y

# Mettre à jour Docker
sudo apt-get install --only-upgrade docker-ce \
  docker-ce-cli containerd.io -y

# Vérifier la version
docker --version

# Redémarrer Docker si nécessaire
sudo systemctl restart docker

# Étape 3 : Réactivation
# (depuis le manager)
docker node update --availability active worker1

# Vérifier le statut
docker node ls
# worker1 doit être "Ready" et "Active"

# Rééquilibrer si nécessaire
docker service update --force web-test
```

Un point de vigilance : après le drain, attendez que toutes les
tâches soient effectivement redistribuées avant de lancer la
mise à jour. Vous pouvez vérifier avec
`docker service ps <service> --filter desired-state=running`
que toutes les tâches actives tournent sur d'autres noeuds.

#### Exemple pratique {id="exemple-pratique-maj-noeud"}

Procédons à une mise à jour simulée de `worker2`. L'objectif
est de vérifier que le service reste disponible à chaque étape :

```bash
# Préparer un service de test
docker service create \
  --name maint-test \
  --replicas 6 \
  --publish 8083:80 \
  nginx:alpine

# Vérifier la répartition
docker service ps maint-test \
  --filter desired-state=running

# Drain de worker2
docker node update --availability drain worker2

# Attendre la redistribution (10-15 secondes)
sleep 15

# Vérifier : aucune tâche active sur worker2
docker node ps worker2

# Tester que le service répond toujours
curl http://<ip-manager>:8083
# Le service doit répondre normalement

# Simuler la mise à jour
multipass shell worker2
sudo apt-get update
# (pas de vraie mise à jour nécessaire ici)
exit

# Réactiver worker2
docker node update --availability active worker2

# Forcer le rééquilibrage
docker service update --force maint-test

# Vérifier la répartition finale
docker service ps maint-test \
  --filter desired-state=running
```

L'essentiel est de constater que le `curl` fonctionne pendant
toute la procédure : le service n'a subi aucune interruption.

#### Exercice 1

Rédigez un script bash `maintenance-noeud.sh` qui automatise la
procédure de maintenance d'un noeud. Le script doit prendre en
paramètre le nom du noeud, le drainer, attendre 15 secondes,
afficher la liste des tâches actives sur le noeud (pour vérifier
qu'il est vide), puis demander confirmation avant de réactiver
le noeud.

##### Correction exercice 1 {collapsible="true"}

```bash
#!/bin/bash
# maintenance-noeud.sh
# Usage : ./maintenance-noeud.sh <nom-du-noeud>

NOEUD=$1

if [ -z "$NOEUD" ]; then
  echo "Usage : $0 <nom-du-noeud>"
  exit 1
fi

echo "=== Maintenance du noeud : $NOEUD ==="

# Étape 1 : Drain
echo "[1/4] Drain du noeud..."
docker node update --availability drain "$NOEUD"

# Étape 2 : Attendre la redistribution
echo "[2/4] Attente de la redistribution" \
  "(15 secondes)..."
sleep 15

# Étape 3 : Vérifier que le noeud est vide
echo "[3/4] Tâches restantes sur $NOEUD :"
docker node ps "$NOEUD" \
  --filter desired-state=running 2>/dev/null

TASKS=$(docker node ps "$NOEUD" \
  --filter desired-state=running \
  --format "{{.ID}}" 2>/dev/null | wc -l)

if [ "$TASKS" -gt 0 ]; then
  echo "ATTENTION : $TASKS tâches encore actives"
  echo "Attente supplémentaire recommandée"
fi

echo ""
echo "Le noeud est prêt pour la maintenance."
echo "Effectuez vos opérations sur le noeud."
echo ""

# Étape 4 : Réactivation
read -p "Réactiver le noeud ? (o/n) : " REPONSE
if [ "$REPONSE" = "o" ]; then
  docker node update \
    --availability active "$NOEUD"
  echo "Noeud $NOEUD réactivé."
  echo "Pensez à rééquilibrer vos services :"
  echo "  docker service update --force <service>"
else
  echo "Le noeud reste en drain."
  echo "Réactivez-le manuellement avec :"
  echo "  docker node update" \
    "--availability active $NOEUD"
fi
```

Le script vérifie qu'un argument est fourni, draine le noeud,
attend la redistribution, vérifie l'état du noeud et demande
confirmation avant la réactivation. En production, vous pourriez
ajouter des vérifications supplémentaires : tester la
connectivité réseau du noeud, vérifier l'espace disque, ou
envoyer une notification à l'équipe.

### Nettoyage des ressources

Avec le temps, un cluster Docker accumule des ressources
inutilisées : images orphelines téléchargées lors de mises à
jour précédentes, conteneurs arrêtés, volumes non rattachés,
réseaux abandonnés. Ce "bruit" consomme de l'espace disque et
peut créer de la confusion lors du diagnostic de problèmes.

Avez-vous déjà fait le ménage dans un garage après des années
d'accumulation ? Des outils rouillés, des cartons jamais
ouverts, des pièces détachées pour une voiture que vous ne
possédez plus. Le nettoyage d'un cluster Docker suit le même
principe : identifier ce qui n'est plus utile et le supprimer.

Docker fournit la commande `docker system prune` qui nettoie
en une seule opération les conteneurs arrêtés, les réseaux non
utilisés, les images orphelines et le cache de build.

```bash
# Nettoyage standard (interactif)
docker system prune

# Nettoyage complet (inclut les images
# non référencées par un conteneur)
docker system prune -a

# Nettoyage sans confirmation
docker system prune -f

# Voir l'espace utilisé avant nettoyage
docker system df
```

La commande `docker system df` est particulièrement utile pour
évaluer l'espace disque consommé avant de décider quoi
nettoyer :

```bash
docker system df
# TYPE          TOTAL   ACTIVE   SIZE     RECLAIMABLE
# Images        15      4        3.2GB    2.1GB (65%)
# Containers    8       3        120MB    85MB (70%)
# Local Volumes 6       2        1.5GB    900MB (60%)
# Build Cache   0       0        0B       0B
```

Dans un cluster Swarm, le nettoyage doit être effectué sur
**chaque noeud individuellement**. Il n'existe pas de commande
centralisée pour nettoyer tout le cluster d'un coup. Vous
pouvez automatiser cela avec un script qui se connecte
successivement à chaque noeud.

En production, planifiez un nettoyage régulier (hebdomadaire
ou mensuel) via un CronJob ou un script de maintenance.
Attention cependant à ne pas utiliser `prune -a` aveuglément :
cette commande supprime toutes les images non utilisées par un
conteneur actif, ce qui inclut les images "de secours" que
vous pourriez vouloir garder pour un rollback rapide.

#### Exercice 2

Connectez-vous successivement à chaque noeud de votre cluster
et exécutez `docker system df` pour évaluer l'espace utilisé.
Notez les résultats dans un tableau comparatif. Ensuite,
effectuez un nettoyage standard (`docker system prune -f`) sur
chaque noeud et comparez l'espace récupéré.

##### Correction exercice 2 {collapsible="true"}

```bash
# Pour chaque noeud du cluster
for NODE in manager1 worker1 worker2; do
  echo "=== $NODE ==="
  multipass exec $NODE -- docker system df
  echo ""
done
```

Exemple de tableau comparatif avant nettoyage :

| Noeud | Images | Conteneurs | Volumes | Récupérable |
|-------|--------|------------|---------|-------------|
| manager1 | 2.1 GB | 80 MB | 500 MB | 1.2 GB |
| worker1 | 1.8 GB | 45 MB | 200 MB | 950 MB |
| worker2 | 1.5 GB | 30 MB | 150 MB | 800 MB |

Nettoyage :

```bash
for NODE in manager1 worker1 worker2; do
  echo "=== Nettoyage $NODE ==="
  multipass exec $NODE -- docker system prune -f
  echo ""
done
```

Après nettoyage, relancez `docker system df` sur chaque noeud
pour constater l'espace récupéré. Les valeurs "Reclaimable"
doivent avoir diminué significativement.

### Sauvegardes du cluster Swarm

La perte de données de configuration d'un cluster peut être
catastrophique. Imaginez que tous vos managers tombent
simultanément et que le disque dur du dernier est corrompu.
Sans sauvegarde, vous perdez la définition de tous vos
services, réseaux, secrets et configurations.

L'état du cluster Swarm (le Raft log) est stocké dans le
répertoire `/var/lib/docker/swarm` sur chaque manager. Ce
répertoire contient les certificats TLS, les tokens d'accès,
et surtout le journal Raft qui enregistre toutes les décisions
du cluster.

Pour sauvegarder cet état, il faut :

1. Arrêter Docker sur le manager (pour garantir la cohérence)
2. Copier le répertoire `/var/lib/docker/swarm`
3. Redémarrer Docker

```bash
# Sur un noeud manager (PAS le leader
# si possible, pour ne pas déclencher
# d'élection inutile)

# 1. Arrêter Docker
sudo systemctl stop docker

# 2. Sauvegarder le répertoire Swarm
sudo tar czf /tmp/swarm-backup-$(date +%Y%m%d).tar.gz \
  /var/lib/docker/swarm

# 3. Redémarrer Docker
sudo systemctl start docker

# 4. Copier la sauvegarde vers la machine hôte
# (depuis la machine hôte)
multipass transfer manager1:/tmp/swarm-backup-*.tar.gz .
```

En production, automatisez cette sauvegarde avec un cron job
et stockez les archives sur un support externe (NFS, S3, etc.).
Testez régulièrement la restauration pour vous assurer que vos
sauvegardes sont exploitables.

La restauration se fait en restaurant le répertoire
`/var/lib/docker/swarm` sur un manager et en réinitialisant le
cluster avec `docker swarm init --force-new-cluster`.

```bash
# Sur un manager frais (Docker installé)

# 1. Arrêter Docker
sudo systemctl stop docker

# 2. Restaurer la sauvegarde
sudo tar xzf swarm-backup-20240115.tar.gz -C /

# 3. Redémarrer Docker
sudo systemctl start docker

# 4. Réinitialiser le cluster
docker swarm init --force-new-cluster \
  --advertise-addr <ip-du-manager>
```

#### Exemple pratique {id="exemple-pratique-sauvegarde"}

Effectuons une sauvegarde complète de l'état du cluster,
puis vérifions que l'archive est exploitable :

```bash
# Se connecter au manager
multipass shell manager1

# Vérifier l'état actuel du cluster
docker service ls
docker node ls

# Arrêter Docker pour une sauvegarde cohérente
sudo systemctl stop docker

# Créer l'archive
sudo tar czf \
  /tmp/swarm-backup-$(date +%Y%m%d).tar.gz \
  /var/lib/docker/swarm

# Redémarrer Docker
sudo systemctl start docker

# Vérifier que le cluster est intact
docker node ls
docker service ls

# Vérifier le contenu de l'archive
tar tzf /tmp/swarm-backup-*.tar.gz | head -20

# Copier vers la machine hôte
exit
multipass transfer \
  manager1:/tmp/swarm-backup-*.tar.gz ./
```

L'archive contient les fichiers de configuration du Raft log,
les certificats et les tokens. Ne la laissez jamais sur un
support non sécurisé : elle contient des informations sensibles
qui permettraient de prendre le contrôle du cluster.

#### Exercice 3

Écrivez un script `sauvegarde-swarm.sh` qui automatise la
sauvegarde de l'état Swarm. Le script doit vérifier que
l'utilisateur est bien root, arrêter Docker, créer une archive
datée dans `/opt/backups/`, redémarrer Docker, et afficher la
taille de l'archive créée.

##### Correction exercice 3 {collapsible="true"}

```bash
#!/bin/bash
# sauvegarde-swarm.sh
# Usage : sudo ./sauvegarde-swarm.sh

# Vérifier les droits root
if [ "$EUID" -ne 0 ]; then
  echo "Erreur : ce script doit être" \
    "exécuté en root"
  echo "Usage : sudo $0"
  exit 1
fi

# Variables
BACKUP_DIR="/opt/backups"
DATE=$(date +%Y%m%d-%H%M%S)
BACKUP_FILE="$BACKUP_DIR/swarm-backup-$DATE.tar.gz"
SWARM_DIR="/var/lib/docker/swarm"

# Créer le répertoire de sauvegarde
mkdir -p "$BACKUP_DIR"

# Vérifier que le répertoire Swarm existe
if [ ! -d "$SWARM_DIR" ]; then
  echo "Erreur : répertoire $SWARM_DIR introuvable"
  echo "Ce noeud n'est peut-être pas un manager"
  exit 1
fi

echo "=== Sauvegarde Swarm - $DATE ==="

# Arrêter Docker
echo "[1/4] Arrêt de Docker..."
systemctl stop docker

# Créer l'archive
echo "[2/4] Création de l'archive..."
tar czf "$BACKUP_FILE" "$SWARM_DIR"

# Redémarrer Docker
echo "[3/4] Redémarrage de Docker..."
systemctl start docker

# Afficher le résultat
echo "[4/4] Sauvegarde terminée :"
ls -lh "$BACKUP_FILE"

# Nettoyage : garder les 7 dernières sauvegardes
echo ""
echo "Nettoyage des anciennes sauvegardes..."
ls -t "$BACKUP_DIR"/swarm-backup-*.tar.gz \
  | tail -n +8 | xargs rm -f 2>/dev/null

echo "Sauvegardes disponibles :"
ls -lh "$BACKUP_DIR"/swarm-backup-*.tar.gz
```

Le script inclut une rotation automatique qui conserve les
7 dernières sauvegardes. C'est une bonne pratique pour éviter
que les archives ne saturent le disque. En production, vous
pourriez ajouter l'envoi de l'archive vers un stockage distant
(NFS, S3) et une notification par email ou Slack en cas d'échec.

## Exercice final

Vous êtes chargé de la maintenance mensuelle d'un cluster Swarm
de production (1 manager, 2 workers). La procédure complète
comprend les étapes suivantes, à exécuter dans l'ordre :

1. Effectuer une sauvegarde de l'état Swarm
2. Nettoyer les ressources inutilisées sur chaque noeud
3. Mettre à jour le premier worker (drain, mise à jour simulée,
   réactivation)
4. Vérifier que les services sont intacts
5. Mettre à jour le second worker de la même manière
6. Vérifier une dernière fois l'état global du cluster

Exécutez cette procédure complète sur votre cluster. À chaque
étape, notez la commande utilisée et la sortie obtenue. Rédigez
un compte-rendu de maintenance qui pourrait être transmis à
votre responsable.

### Correction exercice final {collapsible="true"}

```bash
# === COMPTE-RENDU DE MAINTENANCE ===
# Date : [date du jour]
# Cluster : 1 manager + 2 workers
# Opérateur : [votre nom]

# --- Étape 1 : Sauvegarde ---
multipass shell manager1
sudo systemctl stop docker
sudo tar czf \
  /tmp/swarm-backup-$(date +%Y%m%d).tar.gz \
  /var/lib/docker/swarm
sudo systemctl start docker

# Vérification post-sauvegarde
docker node ls
docker service ls
# Résultat : cluster opérationnel,
# sauvegarde créée

# --- Étape 2 : Nettoyage ---
# Sur chaque noeud
for NODE in manager1 worker1 worker2; do
  echo "=== Nettoyage $NODE ==="
  multipass exec $NODE -- docker system df
  multipass exec $NODE -- docker system prune -f
  multipass exec $NODE -- docker system df
done
# Résultat : X MB récupérés au total

# --- Étape 3 : Mise à jour worker1 ---
# Drain
docker node update --availability drain worker1
sleep 15
docker node ps worker1
# Vérification : aucune tâche active

# Mise à jour simulée
multipass shell worker1
sudo apt-get update
# (appliquer les mises à jour nécessaires)
exit

# Réactivation
docker node update --availability active worker1
docker service update --force maint-test
# Résultat : worker1 mis à jour et réactivé

# --- Étape 4 : Vérification intermédiaire ---
docker node ls
docker service ls
docker service ps maint-test \
  --filter desired-state=running
# Résultat : tous les noeuds Ready,
# services intacts

# --- Étape 5 : Mise à jour worker2 ---
docker node update --availability drain worker2
sleep 15
docker node ps worker2

multipass shell worker2
sudo apt-get update
exit

docker node update --availability active worker2
docker service update --force maint-test

# --- Étape 6 : Vérification finale ---
docker node ls
# Tous les noeuds : Ready, Active

docker service ls
# Tous les services : réplicas complets

docker service ps maint-test \
  --filter desired-state=running
# Tâches réparties sur les 3 noeuds

echo "=== Maintenance terminée ==="
echo "Tous les noeuds sont à jour"
echo "Tous les services sont opérationnels"
```

Ce compte-rendu suit une structure professionnelle : chaque
étape est documentée avec les commandes et les résultats
attendus. En production, conservez ces compte-rendus dans un
wiki ou un système de tickets (Jira, GitLab Issues) pour
assurer la traçabilité des opérations de maintenance.

## Conclusion de la partie

Vous maîtrisez désormais les trois piliers de la maintenance
d'un cluster Swarm : la mise à jour sans interruption grâce à
la procédure drain/update/activate, le nettoyage régulier des
ressources avec `docker system prune`, et la sauvegarde de
l'état du cluster via l'archivage du répertoire Swarm.

Ces procédures peuvent sembler simples individuellement, mais
c'est leur application régulière et disciplinée qui fait la
différence entre un cluster fiable et un cluster fragile. En
tant que développeur, documenter et automatiser ces procédures
fait partie intégrante de votre responsabilité opérationnelle,
surtout dans une équipe réduite où vous portez aussi la casquette
DevOps.
