# Le modèle déclaratif et kubectl

## Introduction

Vous connaissez les objets Kubernetes et l'architecture du cluster.
Il est temps de découvrir comment on communique avec Kubernetes au
quotidien : en écrivant des fichiers YAML et en les soumettant via
l'outil en ligne de commande `kubectl`.

Avez-vous déjà utilisé un GPS ? Vous ne lui dites pas "tourne à
droite dans 300 mètres, puis prends la deuxième sortie du
rond-point". Vous lui donnez simplement la destination : "emmène-moi
au 15 rue de la Paix". Le GPS calcule l'itinéraire, adapte la
route en cas de bouchons et vous remet sur le bon chemin si vous
ratez un virage. C'est exactement le modèle déclaratif de
Kubernetes : vous déclarez la destination (l'état désiré), et
Kubernetes trouve et maintient le chemin pour y parvenir.

Cette approche déclarative est un changement de paradigme par
rapport aux commandes impératives que vous avez l'habitude
d'utiliser avec Docker. Comprendre cette différence est la clé pour
travailler efficacement avec Kubernetes.

### Déclaratif vs impératif : un changement de paradigme

Avec Docker, vous êtes habitué aux commandes impératives. Chaque
commande est une action directe : "démarre ce conteneur", "arrête
ce conteneur", "crée ce réseau". Vous dites au système ce qu'il
doit faire, étape par étape.

```bash
# Approche impérative (Docker)
docker run -d --name api -p 3000:3000 mon-api:1.0
docker run -d --name api2 -p 3001:3000 mon-api:1.0
docker run -d --name api3 -p 3002:3000 mon-api:1.0
```

Avec Kubernetes, l'approche dominante est déclarative. Vous
décrivez l'état que vous souhaitez atteindre dans un fichier YAML,
et vous le soumettez au cluster. Kubernetes se charge de déterminer
les actions nécessaires pour passer de l'état actuel à l'état
désiré.

```yaml
# Approche déclarative (Kubernetes)
# "Je veux 3 réplicas de mon API sur le port 3000"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: mon-api:1.0
          ports:
            - containerPort: 3000
```

La différence fondamentale est la suivante : en mode impératif,
si un conteneur plante, personne ne le relance automatiquement
(sauf si vous avez configuré une politique de redémarrage). En mode
déclaratif, Kubernetes compare en permanence l'état réel à l'état
désiré et agit pour les aligner. Un Pod qui disparaît est
automatiquement recréé.

> **Parallèle Swarm** : Swarm utilise aussi un modèle déclaratif
> avec ses services (`docker service create --replicas 3`). La
> différence est que Kubernetes pousse ce modèle beaucoup plus
> loin : chaque aspect de l'infrastructure (réseau, stockage,
> sécurité, configuration) est un objet déclaratif géré de la
> même manière.

| Aspect         | Impératif                | Déclaratif                 |
|----------------|--------------------------|----------------------------|
| Philosophie    | "Fais ceci"              | "Je veux cet état"         |
| Reproductibilité| Séquence de commandes   | Fichier YAML versionné     |
| Self-healing   | Manuel                   | Automatique                |
| Historique     | Non tracé                | Git + rollout history      |
| Collaboration  | Difficile                | Revue de code sur les YAML |

### Anatomie d'un manifeste YAML

Tous les manifestes Kubernetes partagent une structure commune
composée de quatre sections obligatoires. Maîtriser cette structure
vous permettra de lire et d'écrire n'importe quel manifeste.

```yaml
# Section 1 : Version de l'API
apiVersion: apps/v1

# Section 2 : Type d'objet
kind: Deployment

# Section 3 : Métadonnées
metadata:
  name: mon-deployment
  namespace: default
  labels:
    app: mon-app
    env: dev

# Section 4 : Spécification
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mon-app
  template:
    # ...
```

**apiVersion** indique quelle version de l'API Kubernetes traite
cet objet. Les versions courantes sont :

| apiVersion  | Objets concernés                     |
|-------------|--------------------------------------|
| v1          | Pod, Service, ConfigMap, Secret,     |
|             | Namespace, PersistentVolume          |
| apps/v1     | Deployment, ReplicaSet, StatefulSet, |
|             | DaemonSet                            |
| batch/v1    | Job, CronJob                         |
| networking.k8s.io/v1 | Ingress, NetworkPolicy      |

**kind** est le type d'objet à créer. Il détermine le schéma de
validation que Kubernetes appliquera à votre manifeste.

**metadata** contient les informations d'identification : le nom
(obligatoire), le namespace (optionnel, `default` par défaut), les
labels et les annotations.

**spec** est le contenu technique : ce qui est spécifique au type
d'objet. Un Deployment a des réplicas et une stratégie ; un Service
a un selector et des ports ; un Pod a des conteneurs et des
volumes.

#### Exemple pratique {id="exemple-fichier-multi-objets"}

Un fichier YAML peut contenir plusieurs objets, séparés par `---`.
C'est pratique pour grouper les ressources liées :

```yaml
# deployment-et-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: mon-api:1.0
          ports:
            - containerPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP
```

Une seule commande `kubectl apply -f deployment-et-service.yaml`
crée les deux objets d'un coup. Relancer la même commande ne crée
pas de doublons : Kubernetes détecte que les objets existent déjà
et les met à jour si nécessaire. C'est la puissance de l'approche
déclarative.

### kubectl : les commandes essentielles

`kubectl` (prononcé "koub-control" ou "koub-cuttle" — les deux se
disent) est l'outil en ligne de commande officiel de Kubernetes.
C'est votre interface quotidienne avec le cluster. Prenons en main
les commandes les plus importantes.

#### Appliquer et créer

La commande la plus importante est `kubectl apply`. Elle crée un
objet s'il n'existe pas, ou le met à jour s'il existe. C'est la
commande déclarative par excellence.

```bash
# Appliquer un manifeste (créer ou mettre à jour)
kubectl apply -f deployment.yaml

# Appliquer tous les YAML d'un répertoire
kubectl apply -f ./manifestes/

# Appliquer depuis une URL
kubectl apply -f https://example.com/deployment.yaml
```

Il existe aussi `kubectl create`, qui crée un objet mais échoue
s'il existe déjà. En pratique, préférez toujours `apply` :

```bash
# Crée, mais échoue si l'objet existe déjà
kubectl create -f deployment.yaml

# Préférez apply : idempotent
kubectl apply -f deployment.yaml
```

#### Lister et inspecter

```bash
# Lister les pods du namespace courant
kubectl get pods

# Lister avec plus de détails
kubectl get pods -o wide

# Lister dans tous les namespaces
kubectl get pods --all-namespaces

# Lister plusieurs types d'objets
kubectl get deployments,services,pods

# Détails complets d'un objet (événements inclus)
kubectl describe pod mon-pod

# Sortie YAML complète d'un objet existant
kubectl get deployment api -o yaml
```

La commande `describe` est particulièrement utile pour le
diagnostic. Elle affiche toutes les informations sur un objet,
y compris la section `Events` qui liste les actions récentes
(scheduling, pulls d'images, démarrages, erreurs).

#### Logs et exécution

```bash
# Consulter les logs d'un pod
kubectl logs mon-pod

# Suivre les logs en temps réel
kubectl logs -f mon-pod

# Logs d'un conteneur spécifique (pod multi-conteneurs)
kubectl logs mon-pod -c mon-sidecar

# Exécuter une commande dans un pod
kubectl exec mon-pod -- ls /app

# Ouvrir un shell interactif dans un pod
kubectl exec -it mon-pod -- /bin/sh
```

#### Mise à jour et suppression

```bash
# Mettre à jour l'image d'un déploiement
kubectl set image deployment/api \
  api=mon-api:2.0

# Voir l'historique des déploiements
kubectl rollout history deployment/api

# Revenir à la version précédente
kubectl rollout undo deployment/api

# Supprimer un objet
kubectl delete pod mon-pod

# Supprimer via un fichier YAML
kubectl delete -f deployment.yaml
```

#### Accès réseau pour le développement

```bash
# Rediriger un port local vers un pod
kubectl port-forward pod/mon-pod 8080:3000

# Rediriger un port local vers un service
kubectl port-forward svc/api-service 8080:80
```

`port-forward` crée un tunnel temporaire entre votre machine
locale et un pod ou un service dans le cluster. C'est l'outil idéal
pour tester en développement sans configurer un NodePort ou un
Ingress.

#### Exercice 1

Pour chacune des situations suivantes, indiquez la commande
`kubectl` appropriée :

1. Vous voulez vérifier combien de pods tournent pour le
   deployment `api`.
2. Votre pod `api-xyz` refuse de démarrer et vous voulez
   comprendre pourquoi.
3. Vous voulez accéder à l'API depuis votre navigateur local sur
   le port 9000.
4. Vous venez de déployer une v2 qui fait planter l'API et vous
   devez revenir en arrière immédiatement.

##### Correction exercice 1 {collapsible="true"}

1. **Vérifier le nombre de pods du deployment `api`** :

```bash
kubectl get deployment api
```

Cette commande affiche le nombre de réplicas souhaités, prêts et
disponibles. Pour voir les pods individuellement :

```bash
kubectl get pods -l app=api
```

Le flag `-l` filtre par label, ce qui est pratique quand vous avez
beaucoup de pods d'applications différentes.

2. **Diagnostiquer un pod qui refuse de démarrer** :

```bash
kubectl describe pod api-xyz
```

Regardez la section `Events` en bas de la sortie. Les messages
d'erreur les plus courants sont : `ImagePullBackOff` (image
introuvable), `CrashLoopBackOff` (le conteneur plante au
démarrage), `Pending` (pas de nœud disponible).

Complétez avec les logs si le conteneur a eu le temps de démarrer :

```bash
kubectl logs api-xyz
```

3. **Accéder à l'API en local sur le port 9000** :

```bash
kubectl port-forward svc/api-service 9000:80
```

Vous pouvez ensuite ouvrir `http://localhost:9000` dans votre
navigateur. Le tunnel reste actif tant que la commande tourne
(Ctrl+C pour arrêter).

4. **Rollback immédiat** :

```bash
kubectl rollout undo deployment/api
```

Cette commande revient instantanément à la version précédente en
réactivant l'ancien ReplicaSet. Pour vérifier que le rollback
s'est bien passé :

```bash
kubectl rollout status deployment/api
```

### Contextes et namespaces

Quand vous travaillez avec plusieurs clusters (Docker Desktop en
local, cluster Multipass, cluster de production), vous devez
pouvoir basculer entre eux sans risque de déployer au mauvais
endroit. C'est le rôle des contextes kubectl.

Un contexte kubectl combine trois informations : le cluster cible,
l'utilisateur (les certificats d'authentification) et le namespace
par défaut. Ces informations sont stockées dans le fichier
`~/.kube/config` (le kubeconfig).

```bash
# Voir le contexte actif
kubectl config current-context

# Lister tous les contextes disponibles
kubectl config get-contexts

# Basculer vers un autre contexte
kubectl config use-context docker-desktop

# Définir le namespace par défaut du contexte
kubectl config set-context --current \
  --namespace=production
```

Voici un extrait simplifié d'un fichier kubeconfig :

```yaml
apiVersion: v1
kind: Config
current-context: docker-desktop
contexts:
  - name: docker-desktop
    context:
      cluster: docker-desktop
      user: docker-desktop
      namespace: default
  - name: multipass-cluster
    context:
      cluster: multipass-k8s
      user: admin-multipass
      namespace: default
clusters:
  - name: docker-desktop
    cluster:
      server: https://127.0.0.1:6443
      certificate-authority-data: LS0t...
  - name: multipass-k8s
    cluster:
      server: https://192.168.64.10:6443
      certificate-authority-data: LS0t...
users:
  - name: docker-desktop
    user:
      client-certificate-data: LS0t...
      client-key-data: LS0t...
  - name: admin-multipass
    user:
      client-certificate-data: LS0t...
      client-key-data: LS0t...
```

<tip>

Pour simplifier la gestion des contextes et des namespaces au
quotidien, deux outils sont très populaires :

- **kubectx** : permet de basculer entre contextes avec une
  commande courte (`kubectx docker-desktop`)
- **kubens** : permet de changer de namespace rapidement
  (`kubens production`)

Nous les installerons dans le module 8 lors de la mise en place
du cluster local.

</tip>

#### Exercice 2

Vous avez deux contextes configurés dans votre kubeconfig :
`docker-desktop` et `multipass-cluster`. Vous êtes actuellement
sur `docker-desktop` dans le namespace `default`. Écrivez la
séquence de commandes pour : basculer sur le cluster Multipass,
changer le namespace par défaut à `production`, puis déployer un
fichier `app.yaml`.

##### Correction exercice 2 {collapsible="true"}

```bash
# Étape 1 : Basculer vers le cluster Multipass
kubectl config use-context multipass-cluster

# Étape 2 : Changer le namespace par défaut
kubectl config set-context --current \
  --namespace=production

# Étape 3 : Déployer l'application
kubectl apply -f app.yaml

# Vérification (optionnel mais recommandé)
kubectl config current-context
# Affiche : multipass-cluster

kubectl get pods
# Affiche les pods du namespace production
```

**Point d'attention** : Avant de déployer, vérifiez toujours
votre contexte actif avec `kubectl config current-context`. Un
déploiement sur le mauvais cluster en production peut avoir des
conséquences graves. Certaines équipes utilisent des indicateurs
visuels dans leur terminal (prompt personnalisé) pour afficher
en permanence le contexte et le namespace actifs.

## Exercice final

Votre chef de projet vous demande de préparer un "kit de
démarrage" pour l'équipe. Rédigez un fichier YAML unique
contenant toutes les ressources nécessaires pour déployer une
application web simple composée d'un frontend (image
`nginx:1.27`, 2 réplicas, port 80) exposé en NodePort sur le port
30080. Le tout doit être déployé dans un namespace dédié nommé
`demo`. Incluez le Namespace, le Deployment et le Service dans le
même fichier.

Ensuite, listez dans l'ordre les commandes `kubectl` nécessaires
pour : déployer l'ensemble, vérifier que tout fonctionne, accéder
à l'application, puis nettoyer toutes les ressources.

### Correction exercice final {collapsible="true"}

**Fichier `kit-demarrage.yaml` :**

```yaml
# 1. Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: demo
---
# 2. Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: demo
  labels:
    app: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
---
# 3. Service
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: demo
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

**Commandes de déploiement et vérification :**

```bash
# Déployer toutes les ressources d'un coup
kubectl apply -f kit-demarrage.yaml

# Vérifier que le namespace existe
kubectl get namespaces

# Vérifier le deployment et les pods
kubectl get deployment -n demo
kubectl get pods -n demo

# Vérifier le service
kubectl get svc -n demo

# Accéder à l'application
# (remplacer <NODE_IP> par l'IP d'un nœud)
curl http://<NODE_IP>:30080

# Ou via port-forward (alternative)
kubectl port-forward svc/frontend-service \
  8080:80 -n demo
# Puis ouvrir http://localhost:8080

# Nettoyer toutes les ressources
kubectl delete -f kit-demarrage.yaml
# Ou supprimer le namespace (supprime tout dedans)
kubectl delete namespace demo
```

**Points importants :**

- Le Namespace doit être créé en premier (il apparaît avant les
  autres objets dans le fichier). `kubectl apply` traite les
  objets dans l'ordre du fichier, donc cette organisation est
  correcte.
- Chaque objet dans le fichier spécifie `namespace: demo` pour
  s'assurer qu'il est créé au bon endroit.
- La suppression du Namespace supprime en cascade toutes les
  ressources qu'il contient. C'est une propriété très utile
  pour le nettoyage.
- Le flag `-n demo` (ou `--namespace=demo`) est nécessaire pour
  toutes les commandes `kubectl` tant que le namespace par défaut
  n'a pas été changé avec `kubectl config set-context`.

## Conclusion de la partie

Vous avez compris la différence fondamentale entre l'approche
impérative (commandes directes) et l'approche déclarative
(manifestes YAML). Vous savez structurer un manifeste avec ses
quatre sections (apiVersion, kind, metadata, spec) et regrouper
plusieurs objets dans un seul fichier.

Vous maîtrisez les commandes `kubectl` essentielles : `apply` pour
déployer, `get` et `describe` pour inspecter, `logs` et `exec`
pour diagnostiquer, `rollout` pour gérer les mises à jour, et
`port-forward` pour tester. Vous savez également naviguer entre
contextes et namespaces pour travailler sur plusieurs clusters.

Ces fondations sont solides. Dans le module suivant, vous allez les
mettre en pratique en activant Kubernetes sur Docker Desktop et en
déployant vos premiers objets sur un cluster réel.
