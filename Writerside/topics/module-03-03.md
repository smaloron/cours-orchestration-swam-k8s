# Gestion des nœuds

## Introduction

Un cluster n'est pas un objet figé. Au fil du temps, vous aurez
besoin d'ajouter des serveurs pour absorber la charge, de retirer
des machines pour maintenance, de réorganiser les rôles pour
renforcer la tolérance aux pannes. Pensez à un organigramme
d'entreprise : les collaborateurs changent de poste, certains sont
promus responsables, d'autres quittent temporairement l'équipe pour
une formation. Le cluster Swarm offre exactement cette flexibilité.

Dans cette partie, vous allez apprendre à promouvoir et rétrograder
des nœuds, à drainer un nœud en douceur et à organiser vos
ressources avec des labels personnalisés.

### Promotion et rétrogradation

Rappelez-vous : dans la partie 1, nous avons vu qu'un cluster Swarm
avec un seul manager représente un point de défaillance unique. Si
ce manager tombe, plus personne ne peut administrer le cluster. La
solution la plus rapide pour renforcer la résilience est de
**promouvoir** un worker existant en manager.

Pourquoi ne pas simplement ajouter un nouveau serveur comme manager ?
Vous le pouvez, mais la promotion est plus rapide : le nœud est
déjà dans le cluster, il a déjà ses certificats TLS et il connaît
déjà le réseau. La promotion ne prend que quelques secondes.

```bash
# Promouvoir un worker en manager
docker node promote worker1

# Équivalent à :
docker node update --role manager worker1
```

Après la promotion, `worker1` participe au consensus Raft et peut
recevoir des commandes de gestion. Il apparaît comme `Reachable`
dans la colonne `MANAGER STATUS` (le leader initial reste `Leader`).

L'opération inverse est la **rétrogradation** :

```bash
# Rétrograder un manager en worker
docker node demote worker1

# Équivalent à :
docker node update --role worker worker1
```

<warning>
Vous ne pouvez pas rétrograder le dernier manager du cluster. Il
faut toujours au moins un manager pour que le cluster fonctionne.
De même, rétrograder un manager quand cela ferait perdre le quorum
est dangereux et doit être évité.
</warning>

```mermaid
graph LR
    subgraph Avant promotion
        M1A[manager1 - Leader]
        W1A[worker1]
        W2A[worker2]
    end

    subgraph Après promotion
        M1B[manager1 - Leader]
        M2B[worker1 - Reachable]
        W2B[worker2]
    end

    Avant promotion -->|docker node promote worker1| Après promotion
```

#### Exemple pratique : renforcer la résilience {id="exemple-pratique-promotion"}

Partons de votre cluster actuel (1 manager, 2 workers) et
renforçons la tolérance aux pannes :

<procedure>
<step>
Vérifiez l'état actuel :

```bash
docker node ls
```

Vous avez 1 leader et 2 workers.
</step>
<step>
Promouvez `worker1` en manager :

```bash
docker node promote worker1
```

Message : `Node worker1 promoted to a manager
in the swarm.`
</step>
<step>
Vérifiez le nouveau rôle :

```bash
docker node ls
```

```
ID        HOSTNAME   STATUS  AVAILABILITY  MANAGER STATUS
abc123 *  manager1   Ready   Active        Leader
def456    worker1    Ready   Active        Reachable
ghi789    worker2    Ready   Active
```
</step>
<step>
Testez en exécutant une commande de gestion depuis `worker1` :

```bash
# Sur worker1 (maintenant manager)
multipass shell worker1
docker node ls
```

La commande fonctionne maintenant, car `worker1` est devenu
manager.
</step>
</procedure>

#### Exercice 1

Promouvez `worker1` en manager, puis vérifiez le cluster avec
`docker node ls`. Ensuite, rétrogradez-le de nouveau en worker et
vérifiez à nouveau. Observez les changements dans la colonne
`MANAGER STATUS` à chaque étape.

##### Correction exercice 1 {collapsible="true"}

```bash
# Promotion
docker node promote worker1
docker node ls
# worker1 apparaît avec "Reachable"

# Rétrogradation
docker node demote worker1
docker node ls
# worker1 n'a plus de MANAGER STATUS
```

**Observations** :

- Après la promotion, `worker1` passe de worker à manager avec le
  statut `Reachable`. Il ne devient pas `Leader` car le leader
  actuel (`manager1`) est toujours en fonctionnement.
- Après la rétrogradation, la colonne `MANAGER STATUS` redevient
  vide pour `worker1`. Il ne participe plus au consensus Raft.
- Ces opérations sont quasi-instantanées et ne perturbent pas les
  conteneurs en cours d'exécution sur le nœud.

### Drain d'un nœud

Comment retirer temporairement un nœud du cluster sans perdre les
services qui y tournent ? Par exemple, vous devez mettre à jour le
système d'exploitation d'un serveur, ou remplacer un disque dur
défaillant. Vous ne voulez pas que le cluster continue à lui
envoyer des tâches pendant l'opération.

C'est le rôle du **drain**. Quand vous drainez un nœud, Docker
Swarm fait deux choses : il arrête toutes les tâches en cours sur
ce nœud et les redistribue sur les nœuds restants, puis il marque
le nœud comme indisponible pour qu'aucune nouvelle tâche ne lui
soit assignée.

```bash
# Passer un nœud en mode drain
docker node update --availability drain worker2
```

Les trois états de disponibilité possibles sont :

- **Active** : le nœud accepte et exécute des tâches (état par
  défaut)
- **Pause** : le nœud conserve ses tâches actuelles mais n'en
  accepte plus de nouvelles
- **Drain** : le nœud arrête toutes ses tâches et n'en accepte
  plus

```mermaid
stateDiagram-v2
    [*] --> Active : Jonction au cluster
    Active --> Pause : --availability pause
    Active --> Drain : --availability drain
    Pause --> Active : --availability active
    Pause --> Drain : --availability drain
    Drain --> Active : --availability active
    Drain --> Pause : --availability pause
```

Après la maintenance, vous réactivez le nœud :

```bash
# Réactiver le nœud
docker node update --availability active worker2
```

<note>
Réactiver un nœud ne provoque pas automatiquement le retour des
tâches qui avaient été déplacées. Les tâches restent sur les nœuds
où elles ont été redistribuées. Le nœud réactivé recevra de
nouvelles tâches lors des prochains ordonnancments (scaling,
mises à jour, redéploiements).
</note>

#### Exemple pratique : maintenance d'un worker {id="exemple-pratique-drain"}

Simulons une opération de maintenance sur `worker2` :

<procedure>
<step>
Créez d'abord un service de test pour observer la redistribution :

```bash
docker service create --name test-drain \
  --replicas 6 nginx
```
</step>
<step>
Vérifiez la répartition des tâches :

```bash
docker service ps test-drain
```

Les 6 réplicas sont répartis sur les nœuds disponibles.
</step>
<step>
Drainez `worker2` :

```bash
docker node update \
  --availability drain worker2
```
</step>
<step>
Observez la redistribution :

```bash
docker service ps test-drain
```

Les tâches qui étaient sur `worker2` ont été arrêtées
(`Shutdown`) et de nouvelles tâches ont été créées sur les
nœuds restants.
</step>
<step>
Réactivez `worker2` :

```bash
docker node update \
  --availability active worker2
```
</step>
<step>
Nettoyez :

```bash
docker service rm test-drain
```
</step>
</procedure>

#### Exercice 2

Créez un service `web-test` avec 4 réplicas. Notez sur quels
nœuds les tâches sont réparties. Drainez `worker1`, observez la
redistribution, puis réactivez `worker1`. Les tâches sont-elles
revenues sur `worker1` ? Pourquoi ?

##### Correction exercice 2 {collapsible="true"}

```bash
# Création du service
docker service create --name web-test \
  --replicas 4 nginx

# Vérification de la répartition initiale
docker service ps web-test
# Exemple : 2 sur manager1, 1 sur worker1,
#           1 sur worker2

# Drain de worker1
docker node update \
  --availability drain worker1

# Observation
docker service ps web-test
# Les tâches de worker1 ont migré vers manager1
# et worker2. On voit les anciennes tâches
# en "Shutdown" et les nouvelles en "Running".

# Réactivation
docker node update \
  --availability active worker1

# Vérification
docker service ps web-test
# Les tâches NE reviennent PAS sur worker1
```

**Pourquoi les tâches ne reviennent pas ?** Docker Swarm ne
déplace pas des tâches qui fonctionnent correctement. Les
conteneurs redistribués tournent déjà sur d'autres nœuds, il
n'y a aucune raison de les déplacer à nouveau. `worker1`
recevra de nouvelles tâches lors de futures opérations (scaling,
mise à jour, nouveau service).

Pour forcer une redistribution, vous pouvez lancer une mise à
jour fictive :

```bash
docker service update --force web-test
```

Nettoyage :

```bash
docker service rm web-test
```

### Labels de nœuds

Jusqu'ici, tous les nœuds de votre cluster sont identiques aux
yeux du scheduler. Mais dans la réalité, vos serveurs ne sont pas
tous interchangeables. Certains ont des disques SSD rapides, d'autres
sont dans un datacenter en Europe, d'autres encore sont réservés
aux applications critiques. Les **labels** permettent de catégoriser
vos nœuds pour que le scheduler puisse prendre des décisions de
placement intelligentes.

Un label est une paire clé-valeur attachée à un nœud. Vous pouvez
en ajouter autant que nécessaire.

```bash
# Ajouter un label
docker node update \
  --label-add zone=europe worker1

# Ajouter plusieurs labels
docker node update \
  --label-add env=production \
  --label-add disk=ssd worker1

# Supprimer un label
docker node update \
  --label-rm zone worker1

# Consulter les labels
docker node inspect worker1 \
  --format '{{.Spec.Labels}}'
```

Les labels prennent tout leur sens avec les **contraintes de
placement** que vous utiliserez lors de la création de services
(module 4). Par exemple, vous pourrez dire : "ce service ne doit
tourner que sur les nœuds ayant le label `env=production`".

```mermaid
graph TB
    subgraph Cluster Swarm
        M1["manager1
        role=manager"]

        W1["worker1
        zone=europe
        env=production
        disk=ssd"]

        W2["worker2
        zone=us
        env=staging"]
    end

    Service_API["Service API
    contrainte: env=production"]
    Service_API -->|Déployé sur| W1
```

#### Exemple pratique : organiser le cluster {id="exemple-pratique-labels"}

Voici un scénario réaliste de labellisation :

```bash
# Marquer les nœuds par environnement
docker node update \
  --label-add env=production worker1
docker node update \
  --label-add env=staging worker2

# Marquer par type de charge
docker node update \
  --label-add type=app worker1
docker node update \
  --label-add type=app worker2
docker node update \
  --label-add type=infra manager1

# Vérifier les labels de chaque nœud
docker node inspect worker1 \
  --format '{{.Hostname}}: {{.Spec.Labels}}'
docker node inspect worker2 \
  --format '{{.Hostname}}: {{.Spec.Labels}}'
docker node inspect manager1 \
  --format '{{.Hostname}}: {{.Spec.Labels}}'
```

### Suppression d'un nœud

Pour retirer définitivement un nœud du cluster, il faut d'abord
le faire quitter le Swarm depuis le nœud lui-même, puis le
supprimer depuis un manager.

```bash
# Sur le nœud à retirer
docker swarm leave

# Si c'est un manager, il faut forcer
docker swarm leave --force

# Sur un manager, supprimer le nœud parti
docker node rm worker2
```

<warning>
Un manager qui quitte le cluster affecte le quorum. Ne faites
jamais quitter un manager sans avoir vérifié que le quorum sera
maintenu avec les managers restants.
</warning>

#### Exercice 3

Ajoutez les labels suivants à votre cluster :
- `worker1` : `env=production`, `disk=ssd`
- `worker2` : `env=staging`, `disk=hdd`
- `manager1` : `role=infra`

Vérifiez ensuite les labels de chaque nœud avec `docker node
inspect`. Enfin, supprimez le label `disk` de `worker2`.

##### Correction exercice 3 {collapsible="true"}

```bash
# Ajout des labels
docker node update \
  --label-add env=production \
  --label-add disk=ssd worker1

docker node update \
  --label-add env=staging \
  --label-add disk=hdd worker2

docker node update \
  --label-add role=infra manager1

# Vérification
docker node inspect worker1 \
  --format '{{.Hostname}}: {{.Spec.Labels}}'
# worker1: map[disk:ssd env:production]

docker node inspect worker2 \
  --format '{{.Hostname}}: {{.Spec.Labels}}'
# worker2: map[disk:hdd env:staging]

docker node inspect manager1 \
  --format '{{.Hostname}}: {{.Spec.Labels}}'
# manager1: map[role:infra]

# Suppression du label disk sur worker2
docker node update --label-rm disk worker2

# Vérification
docker node inspect worker2 \
  --format '{{.Hostname}}: {{.Spec.Labels}}'
# worker2: map[env:staging]
```

**Bonne pratique** : adoptez une convention de nommage cohérente
pour vos labels dès le début du projet. Par exemple, utilisez des
préfixes comme `env/`, `zone/`, `type/` pour organiser vos labels.
Documentez la signification de chaque label dans votre
documentation d'infrastructure.

## Exercice final

Votre équipe prépare le passage en production d'une application.
Le cluster actuel a 1 manager et 2 workers. Votre responsable vous
demande de réaliser les opérations suivantes, dans l'ordre :

1. Promouvoir `worker1` en manager pour améliorer la tolérance aux
   pannes.
2. Labelliser les nœuds : `manager1` avec `zone=eu-west`,
   `worker1` (maintenant manager) avec `zone=eu-east`, `worker2`
   avec `zone=eu-west`.
3. Drainer `worker2` pour une mise à jour système simulée.
4. Vérifier que le cluster fonctionne toujours (le quorum est-il
   maintenu ?).
5. Réactiver `worker2` après la "maintenance".
6. Rétrograder `worker1` en worker (retour à l'état initial).

Documentez chaque étape avec les commandes utilisées et les sorties
observées.

### Correction exercice final {collapsible="true"}

```bash
# 1. Promotion
docker node promote worker1
docker node ls
# manager1: Leader, worker1: Reachable

# 2. Labellisation
docker node update \
  --label-add zone=eu-west manager1
docker node update \
  --label-add zone=eu-east worker1
docker node update \
  --label-add zone=eu-west worker2

# Vérification des labels
for node in manager1 worker1 worker2; do
  docker node inspect $node \
    --format "{{.Hostname}}: {{.Spec.Labels}}"
done

# 3. Drain de worker2
docker node update \
  --availability drain worker2
docker node ls
# worker2: Drain

# 4. Vérification du quorum
# Avec 2 managers (manager1 + worker1),
# le quorum est 2. Les deux managers sont
# actifs, donc le quorum est maintenu.
# Le drain de worker2 n'affecte pas le quorum
# car worker2 est un worker.
docker node ls
# Tous les managers sont Ready et Reachable

# 5. Réactivation
docker node update \
  --availability active worker2
docker node ls
# worker2: Active

# 6. Rétrogradation
docker node demote worker1
docker node ls
# worker1 n'a plus de MANAGER STATUS
# Attention : on repasse à 1 seul manager
```

**Analyse** : après la rétrogradation de `worker1`, le cluster
revient à 1 seul manager. Le quorum est de 1, ce qui signifie
zéro tolérance aux pannes pour la gestion du cluster. En production
réelle, on conserverait 3 managers pour garantir la résilience.

## Conclusion de la partie

Vous maîtrisez maintenant la gestion dynamique de votre cluster
Swarm. Vous savez renforcer la résilience en promouvant des workers
en managers, préparer des opérations de maintenance en drainant des
nœuds sans perte de service, et organiser vos ressources avec des
labels qui permettront un placement intelligent des services.

Ces compétences de gestion de cluster sont fondamentales pour tout
CDA amené à administrer un environnement de production. Dans la
prochaine partie, nous allons explorer le modèle déclaratif de
Swarm, qui constitue un changement de paradigme par rapport à la
manière dont vous utilisiez Docker jusqu'à présent.
