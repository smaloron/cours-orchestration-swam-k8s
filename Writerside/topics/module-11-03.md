# Stockage persistant

## Introduction

Vous avez déployé PostgreSQL sur votre cluster Kubernetes. Tout
fonctionne, les données sont insérées, les requêtes répondent.
Puis un pod redémarre — mise à jour d'image, crash, rescheduling
sur un autre nœud — et toutes vos données ont disparu.
Catastrophe.

Ce scénario, tout développeur l'a vécu au moins une fois avec
les conteneurs. C'est comme écrire un document important sur un
tableau blanc dans une salle de réunion : dès que quelqu'un efface
le tableau pour sa propre réunion, votre travail est perdu. Ce
qu'il vous faut, c'est un classeur avec des dossiers étiquetés,
rangé dans une armoire qui ne bouge pas même si la salle change
d'affectation. Dans Kubernetes, ce classeur s'appelle un
PersistentVolume.

Cette partie vous apprend à découpler le stockage du cycle de vie
des pods pour garantir la persistance des données en toutes
circonstances.

### PersistentVolume et PersistentVolumeClaim

Comment Kubernetes sépare-t-il la notion de "stockage disponible"
et de "stockage demandé par une application" ? À travers deux
objets complémentaires qui fonctionnent comme un système
d'offre et de demande.

Imaginez un parking d'entreprise. L'administrateur du bâtiment
met à disposition un certain nombre de places (les
PersistentVolumes). Les employés font une demande de place de
parking en précisant leurs besoins : taille du véhicule, besoin
d'une borne de recharge (les PersistentVolumeClaims). Le système
attribue automatiquement une place compatible.

**Le PersistentVolume (PV)** représente une ressource de stockage
physique dans le cluster. Il est créé par l'administrateur ou
provisionné dynamiquement. Il a une capacité, un mode d'accès et
un type de stockage.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs-postgres
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  nfs:
    server: 192.168.64.10
    path: /srv/nfs/postgres
```

**Le PersistentVolumeClaim (PVC)** est la demande de stockage
faite par un pod. Kubernetes cherche un PV compatible et les lie
ensemble (binding).

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

Le cycle de vie suit quatre étapes :

```mermaid
graph LR
    A["Provisioning<br/>Création du PV"] --> B["Binding<br/>Liaison PV ↔ PVC"]
    B --> C["Using<br/>Montage dans le pod"]
    C --> D["Reclaiming<br/>Libération du PV"]
```

Les **modes d'accès** définissent comment le volume peut être
monté :

- `ReadWriteOnce` (RWO) : lecture/écriture par un seul nœud à la
  fois. Le plus courant pour les bases de données.
- `ReadOnlyMany` (ROX) : lecture seule par plusieurs nœuds
  simultanément. Idéal pour des fichiers de configuration partagés.
- `ReadWriteMany` (RWX) : lecture/écriture par plusieurs nœuds.
  Nécessite un système de fichiers distribué comme NFS.

La **politique de réclamation** (`persistentVolumeReclaimPolicy`)
détermine ce qui arrive au PV quand le PVC est supprimé :

- `Retain` : le PV est conservé avec ses données, mais n'est plus
  disponible pour un nouveau PVC. L'administrateur doit
  intervenir manuellement.
- `Delete` : le PV et ses données sont supprimés automatiquement.
- `Recycle` (déprécié) : le contenu est effacé et le PV redevient
  disponible.

#### Exemple pratique {id="exemple-pratique-pv-pvc"}

Mettons en place un PV et un PVC pour PostgreSQL dans le fil
rouge, puis montons le volume dans le pod.

Créez le PV et le PVC :

```bash
kubectl apply -f pv-postgres.yaml
kubectl apply -f pvc-postgres.yaml
```

Vérifiez le binding :

```bash
kubectl get pv
```

```
NAME              CAPACITY   ACCESS   RECLAIM   STATUS   CLAIM
pv-nfs-postgres   5Gi        RWO      Retain    Bound    production/postgres-data
```

```bash
kubectl get pvc -n production
```

```
NAME            STATUS   VOLUME            CAPACITY   ACCESS
postgres-data   Bound    pv-nfs-postgres   5Gi        RWO
```

Le statut `Bound` confirme que le PVC a trouvé un PV compatible et
qu'ils sont liés.

Utilisez le PVC dans un Deployment PostgreSQL :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: pg-storage
              mountPath: /var/lib/postgresql/data
              subPath: pgdata
          env:
            - name: POSTGRES_PASSWORD
              value: "temporaire"
      volumes:
        - name: pg-storage
          persistentVolumeClaim:
            claimName: postgres-data
```

> **Le `subPath`** est important pour PostgreSQL : sans lui,
> le répertoire de données contiendrait les fichiers cachés du
> point de montage NFS, ce qui provoquerait une erreur
> d'initialisation de PostgreSQL.

#### Exercice 1

Rédigez un PersistentVolume de 2 Gi en NFS (serveur
`192.168.64.10`, chemin `/srv/nfs/redis`) avec un mode d'accès
`ReadWriteOnce` et une politique `Retain`. Puis rédigez le PVC
correspondant nommé `redis-data` dans le namespace `production`.

##### Correction exercice 1 {collapsible="true"}

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs-redis
spec:
  capacity:
    storage: 2Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  nfs:
    server: 192.168.64.10
    path: /srv/nfs/redis
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-data
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

Le PVC demande 2 Gi en `ReadWriteOnce`. Kubernetes trouvera le PV
`pv-nfs-redis` comme match compatible et les liera
automatiquement. Si le PVC demandait 3 Gi, le binding échouerait
car le PV n'offre que 2 Gi.

### StorageClass et provisionnement dynamique

Créer manuellement un PV pour chaque PVC est fastidieux et ne
passe pas à l'échelle. Que se passe-t-il quand vous avez 50
microservices, chacun ayant besoin de stockage ? Vous n'allez pas
écrire 50 manifestes PV à la main.

C'est là qu'intervient la StorageClass. Pensez-y comme un catalogue
de types de stockage disponibles. Au lieu de réserver une place de
parking spécifique, vous dites simplement "je veux une place
standard" et le système en attribue une automatiquement.

Une StorageClass définit :
- Un provisioner : le plugin qui sait créer le stockage
- Des paramètres : spécifiques au provisioner
- Une politique de réclamation par défaut

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-storage
provisioner: nfs.csi.k8s.io
parameters:
  server: 192.168.64.10
  share: /srv/nfs
reclaimPolicy: Retain
volumeBindingMode: Immediate
```

Avec une StorageClass configurée, le PVC peut demander du stockage
dynamiquement sans qu'un PV existe au préalable :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data-dynamic
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: nfs-storage
  resources:
    requests:
      storage: 5Gi
```

Le champ `storageClassName` fait référence à la StorageClass. Quand
ce PVC est créé, Kubernetes demande au provisioner de créer
automatiquement un PV de 5 Gi, puis lie les deux.

```mermaid
graph TB
    PVC["PersistentVolumeClaim<br/>storageClassName: nfs-storage<br/>5Gi"]
    SC["StorageClass<br/>nfs-storage<br/>provisioner: nfs.csi.k8s.io"]
    PR["Provisioner NFS"]
    PV["PersistentVolume<br/>5Gi (créé automatiquement)"]
    ST["Stockage NFS<br/>/srv/nfs/..."]

    PVC -->|"1. Référence"| SC
    SC -->|"2. Déclenche"| PR
    PR -->|"3. Crée"| PV
    PR -->|"3. Provisionne"| ST
    PV -->|"4. Binding"| PVC
```

> **En pratique sur Multipass** : le provisionnement dynamique NFS
> nécessite l'installation d'un driver CSI NFS
> (`nfs.csi.k8s.io`). L'installation se fait via Helm et sera
> vue dans le module 12.

### Mise en place de NFS sur Multipass

Comment partager du stockage entre les nœuds de votre cluster
Multipass ? NFS (Network File System) est la solution la plus
simple et la plus utilisée en formation.

**Configuration du serveur NFS** (sur le nœud `control-plane`) :

```bash
# Installation du serveur NFS
sudo apt-get update
sudo apt-get install -y nfs-kernel-server

# Création des répertoires de partage
sudo mkdir -p /srv/nfs/postgres
sudo mkdir -p /srv/nfs/redis
sudo chown -R nobody:nogroup /srv/nfs
sudo chmod -R 777 /srv/nfs

# Configuration des exports
echo "/srv/nfs *(rw,sync,no_subtree_check,\
no_root_squash)" | sudo tee -a /etc/exports

# Application de la configuration
sudo exportfs -rav
sudo systemctl restart nfs-kernel-server
```

**Configuration des clients NFS** (sur chaque worker) :

```bash
sudo apt-get update
sudo apt-get install -y nfs-common
```

**Vérification** :

```bash
# Depuis un worker, tester le montage
sudo mount 192.168.64.10:/srv/nfs /mnt
ls /mnt
sudo umount /mnt
```

#### Exercice 2

Vous devez déployer une application qui stocke des fichiers
uploadés par les utilisateurs. Ces fichiers doivent être
accessibles par 3 réplicas du pod `file-server`. Quel mode d'accès
devez-vous utiliser pour le PVC ? Rédigez le PV (NFS, 10 Gi,
serveur `192.168.64.10`, chemin `/srv/nfs/uploads`) et le PVC
correspondant.

##### Correction exercice 2 {collapsible="true"}

Puisque 3 réplicas du même pod doivent accéder simultanément au
même volume en lecture et écriture, et que ces réplicas peuvent
être répartis sur différents nœuds, il faut utiliser le mode
`ReadWriteMany` (RWX). NFS supporte ce mode nativement.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs-uploads
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  nfs:
    server: 192.168.64.10
    path: /srv/nfs/uploads
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: uploads-data
  namespace: production
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
```

Si vous aviez choisi `ReadWriteOnce`, seul le pod sur le premier
nœud à monter le volume aurait pu y accéder. Les autres réplicas,
potentiellement sur d'autres nœuds, auraient échoué au montage.

## Exercice final

Votre application fil rouge nécessite du stockage persistant pour
deux composants : PostgreSQL (données de la base) et un service de
stockage de fichiers (documents uploadés par les utilisateurs).

Voici les contraintes :

- PostgreSQL : 5 Gi, accès en lecture/écriture par un seul pod,
  les données doivent être conservées même si le PVC est supprimé
- Service de fichiers : 10 Gi, accès en lecture/écriture par
  3 réplicas simultanément, les données peuvent être supprimées
  si le PVC est supprimé (reconstructibles depuis un backup)
- Serveur NFS : `192.168.64.10`
- Chemins NFS : `/srv/nfs/postgres` et `/srv/nfs/files`
- Namespace : `production`

Rédigez les manifestes PV, PVC et intégrez les volumes dans les
Deployments correspondants (vous pouvez écrire un squelette de
Deployment centré sur la section `volumes`/`volumeMounts`).

### Correction exercice final {collapsible="true"}

**PV et PVC pour PostgreSQL** :

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-postgres
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  nfs:
    server: 192.168.64.10
    path: /srv/nfs/postgres
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

**PV et PVC pour le service de fichiers** :

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-files
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Delete
  nfs:
    server: 192.168.64.10
    path: /srv/nfs/files
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: files-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
```

**Intégration dans les Deployments** :

```yaml
# Deployment PostgreSQL (extrait)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16
          volumeMounts:
            - name: pg-data
              mountPath: /var/lib/postgresql/data
              subPath: pgdata
      volumes:
        - name: pg-data
          persistentVolumeClaim:
            claimName: postgres-pvc
---
# Deployment file-server (extrait)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: file-server
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: file-server
  template:
    metadata:
      labels:
        app: file-server
    spec:
      containers:
        - name: file-server
          image: nginx:alpine
          volumeMounts:
            - name: uploads
              mountPath: /usr/share/nginx/html/uploads
      volumes:
        - name: uploads
          persistentVolumeClaim:
            claimName: files-pvc
```

Points de vigilance :

1. PostgreSQL utilise `Retain` pour ne jamais perdre les données
   de production, même en cas de suppression accidentelle du PVC.
2. Le service de fichiers utilise `Delete` car les données sont
   reconstructibles depuis un backup (choix d'architecture).
3. Le `subPath: pgdata` pour PostgreSQL évite les conflits avec
   les fichiers cachés du point de montage NFS.
4. Le service de fichiers utilise `ReadWriteMany` car les 3
   réplicas doivent accéder simultanément aux mêmes fichiers.

## Conclusion de la partie

Le stockage persistant dans Kubernetes repose sur la séparation
entre l'offre (PersistentVolume) et la demande (PersistentVolumeClaim).
Cette abstraction permet aux développeurs de demander du stockage
sans connaître les détails de l'infrastructure sous-jacente. En
production, le provisionnement dynamique via StorageClass
automatise entièrement ce processus. Sur votre cluster Multipass,
NFS offre une solution simple pour expérimenter avec le stockage
partagé multi-nœuds.
