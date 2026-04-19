# TP : Construire et administrer un cluster Docker Swarm

## Introduction

### Contexte du TP

Vous venez d'être recruté comme développeur dans la société
**CloudDeploy**, une startup spécialisée dans l'hébergement
d'applications web pour des PME. L'équipe technique utilise Docker
pour conteneuriser les applications de ses clients, mais tout tourne
sur un seul serveur. Le directeur technique vous confie la mission
de mettre en place un cluster Docker Swarm pour améliorer la
fiabilité et la disponibilité des services.

Votre mission se déroule en 4 étapes : provisionner les machines
virtuelles, initialiser le cluster, organiser les nœuds et valider
la résilience du cluster face aux pannes.

### Objectifs du TP

- Provisionner un environnement multi-nœuds avec Multipass et
  cloud-init
- Initialiser un cluster Swarm et y ajouter des nœuds
- Manipuler les rôles, les labels et le drain des nœuds
- Vérifier le comportement du cluster face à une panne simulée

### Durée estimée

2 heures

### Prérequis techniques

- Multipass installé et fonctionnel (cf. module 2)
- Fichier cloud-init Docker prêt (cf. annexe A du plan de
  formation)
- Accès à un terminal avec droits d'administration
- Au minimum 8 Go de RAM disponibles et 20 Go d'espace disque

## Étape 1 : Provisionner l'infrastructure

### 1.1 Préparer le fichier cloud-init

Créez un fichier `cloud-init-docker.yaml` avec le contenu suivant
pour pré-installer Docker sur chaque VM :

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

### 1.2 Lancer les machines virtuelles

Créez 4 machines virtuelles avec les spécifications suivantes :

| VM       | CPU | RAM  | Disque | Rôle prévu        |
|----------|-----|------|--------|-------------------|
| manager1 | 2   | 2 Go | 10 Go  | Manager (leader)  |
| manager2 | 2   | 2 Go | 10 Go  | Manager           |
| worker1  | 2   | 2 Go | 10 Go  | Worker            |
| worker2  | 2   | 2 Go | 10 Go  | Worker            |

Utilisez une boucle ou des commandes individuelles pour créer
ces VMs avec le cloud-init.

### 1.3 Vérifier la connectivité

Pour chaque VM :
1. Connectez-vous avec `multipass shell`
2. Vérifiez que Docker est installé : `docker --version`
3. Vérifiez que l'utilisateur `ubuntu` peut utiliser Docker sans
   `sudo` : `docker ps`
4. Notez l'adresse IP : `ip addr show enp0s2 | grep "inet "`

Vérifiez ensuite que chaque VM peut joindre les autres par ping.

## Étape 2 : Initialiser le cluster Swarm

### 2.1 Créer le Swarm

Depuis `manager1` :
1. Initialisez le Swarm avec `docker swarm init` en spécifiant
   l'adresse IP de `manager1` comme `--advertise-addr`
2. Notez les commandes de jonction affichées
3. Récupérez également le token manager avec
   `docker swarm join-token manager`

### 2.2 Ajouter le second manager

Depuis `manager2` :
1. Exécutez la commande de jonction **manager** (pas worker)
2. Vérifiez depuis `manager1` que les deux managers sont visibles
   avec `docker node ls`

### 2.3 Ajouter les workers

Depuis `worker1` puis `worker2` :
1. Exécutez la commande de jonction worker
2. Vérifiez depuis un manager que le cluster compte bien 4 nœuds

### 2.4 Documenter le cluster

Créez un tableau récapitulatif de votre cluster avec les
informations suivantes pour chaque nœud : hostname, adresse IP,
rôle, manager status.

## Étape 3 : Organiser et administrer le cluster

### 3.1 Labelliser les nœuds

Appliquez les labels suivants pour organiser votre infrastructure :

| Nœud     | Labels                               |
|----------|--------------------------------------|
| manager1 | `zone=eu-west-1`, `type=infra`       |
| manager2 | `zone=eu-west-2`, `type=infra`       |
| worker1  | `zone=eu-west-1`, `env=production`   |
| worker2  | `zone=eu-west-2`, `env=production`   |

Vérifiez les labels de chaque nœud avec une commande `inspect`
formatée.

### 3.2 Tester le drain

1. Créez un service de test : `docker service create --name
   tp-drain --replicas 8 nginx`
2. Observez la répartition des tâches sur les 4 nœuds
3. Drainez `worker2`
4. Observez la redistribution des tâches
5. Réactivez `worker2`
6. Forcez une redistribution avec `docker service update --force
   tp-drain`
7. Vérifiez la nouvelle répartition
8. Supprimez le service de test

### 3.3 Tester la promotion et la rétrogradation

1. Rétrogradez `manager2` en worker
2. Vérifiez le cluster : combien de managers reste-t-il ? Le
   quorum est-il maintenu ?
3. Re-promouvez `manager2` en manager
4. Vérifiez que tout est revenu à l'état initial

## Étape 4 : Valider la résilience

### 4.1 Simuler une panne de worker

1. Créez un service `resilience-test` avec 6 réplicas
2. Notez la répartition initiale
3. Arrêtez brutalement `worker2` avec `multipass stop worker2`
4. Observez depuis un manager : que se passe-t-il avec les tâches
   qui étaient sur `worker2` ?
5. Combien de temps Swarm met-il à détecter la panne et à
   redistribuer les tâches ?
6. Redémarrez `worker2` avec `multipass start worker2`
7. Vérifiez que le nœud revient dans le cluster

### 4.2 Simuler une panne de manager

1. Depuis `manager1`, vérifiez quel manager est le leader
2. Si `manager1` est le leader, arrêtez-le avec `multipass stop
   manager1`
3. Connectez-vous à `manager2` et observez :
   - Une élection de leader a-t-elle eu lieu ?
   - Le cluster est-il toujours fonctionnel ?
   - Pouvez-vous créer un nouveau service ?
4. Redémarrez `manager1` avec `multipass start manager1`
5. Quel est maintenant le leader ? Est-ce `manager1` ?

### 4.3 Rédiger un rapport de résilience

Rédigez un court rapport (10-15 lignes) résumant vos observations :
- Temps de détection des pannes
- Comportement du self-healing pour les tâches
- Impact de la perte d'un manager sur le cluster
- Recommandations pour une mise en production réelle

## Correction du TP {collapsible="true"}

### Étape 1 : Provisionner l'infrastructure

```bash
# Création des VMs
for node in manager1 manager2 worker1 worker2; do
  multipass launch --name $node \
    --cpus 2 --memory 2G --disk 10G \
    --cloud-init cloud-init-docker.yaml
done

# Vérification (exemple pour manager1)
multipass shell manager1
docker --version
# Docker version 24.x.x
docker ps
# Fonctionne sans sudo

ip addr show enp0s2 | grep "inet "
# 192.168.64.2/24 (exemple)
exit

# Vérification de la connectivité
multipass shell manager1
ping -c 2 192.168.64.3
# Succès
ping -c 2 192.168.64.4
# Succès
ping -c 2 192.168.64.5
# Succès
```

### Étape 2 : Initialiser le cluster

```bash
# 2.1 - Sur manager1
multipass shell manager1
docker swarm init \
  --advertise-addr 192.168.64.2

# Récupérer le token manager
docker swarm join-token manager

# 2.2 - Sur manager2
multipass shell manager2
docker swarm join \
  --token SWMTKN-1-<token-manager>... \
  192.168.64.2:2377

# 2.3 - Sur worker1
multipass shell worker1
docker swarm join \
  --token SWMTKN-1-<token-worker>... \
  192.168.64.2:2377

# Sur worker2
multipass shell worker2
docker swarm join \
  --token SWMTKN-1-<token-worker>... \
  192.168.64.2:2377

# 2.4 - Vérification depuis manager1
docker node ls
```

Tableau récapitulatif attendu :

| Hostname | IP            | Rôle    | Manager Status |
|----------|---------------|---------|----------------|
| manager1 | 192.168.64.2  | Manager | Leader         |
| manager2 | 192.168.64.3  | Manager | Reachable      |
| worker1  | 192.168.64.4  | Worker  |                |
| worker2  | 192.168.64.5  | Worker  |                |

### Étape 3 : Organiser et administrer

```bash
# 3.1 - Labels
docker node update \
  --label-add zone=eu-west-1 \
  --label-add type=infra manager1

docker node update \
  --label-add zone=eu-west-2 \
  --label-add type=infra manager2

docker node update \
  --label-add zone=eu-west-1 \
  --label-add env=production worker1

docker node update \
  --label-add zone=eu-west-2 \
  --label-add env=production worker2

# Vérification
for node in manager1 manager2 worker1 worker2
do
  echo "--- $node ---"
  docker node inspect $node \
    --format '{{.Spec.Labels}}'
done

# 3.2 - Drain
docker service create --name tp-drain \
  --replicas 8 nginx

docker service ps tp-drain
# ~2 tâches par nœud

docker node update \
  --availability drain worker2

docker service ps tp-drain \
  --filter "desired-state=running"
# Plus aucune tâche sur worker2

docker node update \
  --availability active worker2

docker service update --force tp-drain

docker service ps tp-drain \
  --filter "desired-state=running"
# worker2 reçoit à nouveau des tâches

docker service rm tp-drain

# 3.3 - Promotion/rétrogradation
docker node demote manager2
docker node ls
# 1 seul manager (Leader), quorum = 1

docker node promote manager2
docker node ls
# 2 managers à nouveau
```

### Étape 4 : Valider la résilience

```bash
# 4.1 - Panne worker
docker service create --name resilience-test \
  --replicas 6 nginx
docker service ps resilience-test

# Dans un autre terminal
multipass stop worker2

# Retour sur manager1 (après ~30 secondes)
docker service ps resilience-test
# Les tâches de worker2 sont redistribuées
# sur les nœuds restants.
# worker2 apparaît comme "Down"
docker node ls

multipass start worker2
# Après ~30s, worker2 revient "Ready"

# 4.2 - Panne manager
docker node ls
# Si manager1 est Leader...
# Dans un autre terminal :
multipass stop manager1

# Sur manager2
multipass shell manager2
docker node ls
# manager2 est maintenant Leader !
# Le cluster est fonctionnel.

docker service create --name test-election \
  --replicas 2 nginx
# Succès : le cluster accepte les commandes

docker service rm test-election

multipass start manager1
# Après redémarrage, manager1 revient
# comme Reachable (pas Leader)
docker node ls
# manager2 reste Leader
```

**Rapport de résilience type** :

> Le cluster Swarm détecte la perte d'un worker en environ 30
> secondes. Les tâches du nœud défaillant sont automatiquement
> redistribuées sur les nœuds restants grâce au mécanisme de
> self-healing. La perte d'un manager déclenche une élection de
> leader en quelques secondes, sans interruption de service. Le
> manager qui revient en ligne ne reprend pas le rôle de leader.
>
> Recommandations pour la production :
> - Maintenir 3 managers minimum (nous en avions 2, ce qui est
>   le strict minimum pour tolérer 0 panne manager — un cluster
>   à 3 managers tolère 1 panne)
> - Placer les managers dans des zones de disponibilité
>   différentes
> - Mettre en place un monitoring pour être alerté dès qu'un
>   nœud tombe
> - Planifier les maintenances avec drain préalable pour
>   éviter les interruptions
