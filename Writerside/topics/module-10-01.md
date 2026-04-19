# DaemonSet, StatefulSet, Job et CronJob

## Introduction

Vous savez créer un Deployment qui maintient un nombre donné de
réplicas sur le cluster. Mais que se passe-t-il quand votre besoin
ne correspond pas à ce modèle ? Avez-vous déjà eu besoin d'un agent
de monitoring présent sur chaque machine, d'une base de données dont
chaque instance a un nom stable, ou d'un script de nettoyage lancé
une fois par nuit ?

Pensez à une entreprise de nettoyage dans un immeuble de bureaux.
Certains employés sont affectés à un étage précis et y restent en
permanence — c'est le DaemonSet. Le concierge tient un registre
numéroté des résidents et leur attribue des casiers fixes — c'est
le StatefulSet. Un technicien vient réparer une panne puis s'en va
— c'est le Job. Et l'équipe de ménage passe chaque soir à 20 h —
c'est le CronJob. Kubernetes propose exactement ces quatre modèles
d'exécution pour couvrir l'ensemble des cas d'usage.

### Le DaemonSet : un pod par nœud

Avez-vous déjà remarqué que chaque serveur de production a besoin
de certains agents — collecte de logs, monitoring système, agent
de sécurité ? Installer manuellement ces agents sur chaque machine
est fastidieux et source d'oublis. C'est pour résoudre ce problème
que Kubernetes propose le DaemonSet.

Un DaemonSet garantit qu'une copie d'un pod s'exécute sur chaque
nœud du cluster (ou sur un sous-ensemble de nœuds sélectionnés
par un `nodeSelector`). Quand un nouveau nœud rejoint le cluster,
le DaemonSet y déploie automatiquement un pod. Quand un nœud est
retiré, le pod correspondant est supprimé. Le DaemonSet ne gère
pas de nombre de réplicas : c'est la topologie du cluster qui
détermine le nombre de pods.

Les cas d'usage typiques sont :

- la collecte de logs avec Fluentd ou Fluent Bit
- le monitoring avec un exporteur Prometheus (node-exporter)
- les agents réseau comme kube-proxy ou les composants CNI
- les agents de sécurité ou d'inventaire

Voici un manifeste DaemonSet pour déployer un collecteur de logs :

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentbit-logger
  namespace: monitoring
  labels:
    app: fluentbit
spec:
  selector:
    matchLabels:
      app: fluentbit
  template:
    metadata:
      labels:
        app: fluentbit
    spec:
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:3.1
          resources:
            limits:
              memory: "128Mi"
              cpu: "200m"
            requests:
              memory: "64Mi"
              cpu: "100m"
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

Observez les points importants : il n'y a pas de champ `replicas`
dans la spec. Le `selector` et les labels du template doivent
correspondre, comme pour un Deployment. Le volume `hostPath`
permet au collecteur d'accéder aux logs de la machine hôte.

Pour vérifier le déploiement :

```bash
# Lister les DaemonSets
kubectl get daemonsets -n monitoring

# Vérifier qu'un pod tourne sur chaque nœud
kubectl get pods -n monitoring -o wide

# Consulter les détails
kubectl describe daemonset fluentbit-logger \
  -n monitoring
```

```mermaid
graph TB
    subgraph Cluster Kubernetes
        subgraph control-plane
            DS[DaemonSet Controller]
        end
        subgraph worker-1
            P1[Pod fluent-bit]
            L1[/var/log/]
        end
        subgraph worker-2
            P2[Pod fluent-bit]
            L2[/var/log/]
        end
        subgraph worker-3
            P3[Pod fluent-bit]
            L3[/var/log/]
        end
    end
    DS -->|"crée et surveille"| P1
    DS -->|"crée et surveille"| P2
    DS -->|"crée et surveille"| P3
    P1 -->|"lit"| L1
    P2 -->|"lit"| L2
    P3 -->|"lit"| L3
```

Pour restreindre le DaemonSet à certains nœuds seulement, ajoutez
un `nodeSelector` dans le template :

```yaml
spec:
  template:
    spec:
      nodeSelector:
        role: monitoring
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:3.1
```

Seuls les nœuds portant le label `role=monitoring` recevront le pod.

#### Exemple pratique {id="exemple-pratique-daemonset"}

Déployons un DaemonSet qui exécute un simple serveur HTTP de
diagnostic sur chaque nœud :

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-diagnostic
spec:
  selector:
    matchLabels:
      app: diagnostic
  template:
    metadata:
      labels:
        app: diagnostic
    spec:
      containers:
        - name: diagnostic
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
              name: http
          resources:
            limits:
              memory: "64Mi"
              cpu: "100m"
```

Appliquez et vérifiez :

```bash
kubectl apply -f node-diagnostic.yaml
kubectl get pods -o wide -l app=diagnostic
```

Vous devriez voir un pod par nœud worker, chacun sur une IP
différente.

#### Exercice 1

Créez un DaemonSet nommé `log-agent` qui déploie un conteneur
basé sur l'image `busybox:1.36` sur tous les nœuds du cluster.
Le conteneur doit exécuter la commande
`sh -c "while true; do echo log collecté à $(date); sleep 30; done"`
et monter le répertoire `/var/log` du nœud hôte en lecture seule.
Vérifiez que le DaemonSet fonctionne en consultant les logs du pod
sur l'un des workers.

##### Correction exercice 1 {collapsible="true"}

Voici le manifeste du DaemonSet :

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-agent
spec:
  selector:
    matchLabels:
      app: log-agent
  template:
    metadata:
      labels:
        app: log-agent
    spec:
      containers:
        - name: agent
          image: busybox:1.36
          command:
            - sh
            - -c
            - >
              while true; do
                echo "log collecté à $(date)";
                sleep 30;
              done
          volumeMounts:
            - name: host-logs
              mountPath: /var/log
              readOnly: true
          resources:
            limits:
              memory: "32Mi"
              cpu: "50m"
      volumes:
        - name: host-logs
          hostPath:
            path: /var/log
```

Pour vérifier :

```bash
kubectl apply -f log-agent.yaml

# Vérifier la présence sur chaque nœud
kubectl get pods -l app=log-agent -o wide

# Consulter les logs d'un pod
kubectl logs -l app=log-agent --tail=5
```

**Point d'attention** : la commande utilise une syntaxe multiligne
YAML avec `>` pour rester lisible. Le `readOnly: true` est une
bonne pratique de sécurité pour un agent qui ne fait que lire.

### Le StatefulSet : identité stable et stockage ordonné

Avez-vous déjà essayé de déployer une base de données avec un
Deployment classique ? Si oui, vous avez probablement rencontré
des problèmes : les pods reçoivent des noms aléatoires, ils
n'ont pas d'identité réseau stable, et le stockage n'est pas
garanti de suivre le pod après un redémarrage. Comment déployer
des applications qui ont besoin de « se souvenir qui elles sont » ?

Le StatefulSet résout ces problèmes en offrant trois garanties
fondamentales que le Deployment ne fournit pas :

- **Identité réseau stable** : chaque pod reçoit un nom prévisible
  et ordonné (`mongo-0`, `mongo-1`, `mongo-2`) au lieu d'un
  suffixe aléatoire. Un Service headless associé crée des entrées
  DNS individuelles pour chaque pod.
- **Stockage persistant dédié** : chaque pod obtient son propre
  PersistentVolumeClaim via un `volumeClaimTemplate`. Si le pod
  est recréé, il retrouve son volume.
- **Déploiement et suppression ordonnés** : les pods sont créés
  dans l'ordre (0, 1, 2...) et supprimés dans l'ordre inverse
  (2, 1, 0). Chaque pod attend que le précédent soit prêt avant
  de démarrer.

```mermaid
graph TB
    subgraph StatefulSet mongo
        direction TB
        P0["mongo-0<br/>(primary)"]
        P1["mongo-1<br/>(secondary)"]
        P2["mongo-2<br/>(secondary)"]
    end
    subgraph PersistentVolumeClaims
        PVC0["pvc-mongo-0<br/>10Gi"]
        PVC1["pvc-mongo-1<br/>10Gi"]
        PVC2["pvc-mongo-2<br/>10Gi"]
    end
    subgraph Headless Service
        DNS["mongo-0.mongo-svc<br/>mongo-1.mongo-svc<br/>mongo-2.mongo-svc"]
    end
    P0 --- PVC0
    P1 --- PVC1
    P2 --- PVC2
    DNS -.->|"résolution DNS"| P0
    DNS -.->|"résolution DNS"| P1
    DNS -.->|"résolution DNS"| P2
```

Voici un exemple de StatefulSet pour PostgreSQL :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres-headless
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
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: pg-secret
                  key: password
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: pg-data
              mountPath: /var/lib/postgresql/data
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
  volumeClaimTemplates:
    - metadata:
        name: pg-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 5Gi
```

Le champ `serviceName` lie le StatefulSet au Service headless. Le
`volumeClaimTemplates` crée automatiquement un PVC par pod. Le nom
du pod sera `postgres-0`, accessible via le DNS interne à l'adresse
`postgres-0.postgres-headless.<namespace>.svc.cluster.local`.

#### Exemple pratique {id="exemple-pratique-statefulset"}

Créons le Secret nécessaire et déployons le StatefulSet :

```bash
# Créer le secret pour le mot de passe
kubectl create secret generic pg-secret \
  --from-literal=password=MonMotDePasse2024

# Appliquer le StatefulSet
kubectl apply -f postgres-statefulset.yaml

# Observer le déploiement ordonné
kubectl get pods -w -l app=postgres

# Vérifier le PVC créé automatiquement
kubectl get pvc
```

Pour tester la persistance, supprimez le pod et observez :

```bash
# Supprimer le pod
kubectl delete pod postgres-0

# Observer la recréation avec le même PVC
kubectl get pods -w -l app=postgres
kubectl get pvc
```

Le pod `postgres-0` est recréé avec le même nom et retrouve son
volume de données.

#### Exercice 2

Expliquez en quelques phrases les différences fondamentales entre
un Deployment et un StatefulSet. Donnez deux exemples d'applications
qui nécessitent un StatefulSet et deux qui fonctionnent très bien
avec un simple Deployment.

##### Correction exercice 2 {collapsible="true"}

**Différences fondamentales** :

Le Deployment traite les pods comme interchangeables : ils ont des
noms aléatoires, partagent potentiellement le même stockage, et
peuvent être créés ou supprimés dans n'importe quel ordre. Le
StatefulSet attribue à chaque pod une identité stable (nom
ordonné, DNS individuel) et un volume persistant dédié qui survit
aux redémarrages.

**Exemples nécessitant un StatefulSet** :

1. **PostgreSQL / MySQL en réplication** : le primary (`db-0`) et
   les secondaries (`db-1`, `db-2`) ont des rôles distincts et
   chacun a ses propres données
2. **Elasticsearch** : chaque nœud du cluster a une identité et
   des données de shards qui lui sont propres

**Exemples fonctionnant avec un Deployment** :

1. **API REST stateless** : chaque pod est identique et
   interchangeable, aucune donnée locale à conserver
2. **Frontend React/Vue** : servir des fichiers statiques ne
   nécessite ni identité stable ni stockage persistant

### Le Job : exécution ponctuelle

Toutes les tâches ne sont pas des services permanents. Parfois, vous
avez besoin d'exécuter un traitement une seule fois : une migration
de base de données, un export de données, un calcul batch. Lancer
un Deployment pour une tâche ponctuelle serait excessif — le pod
resterait actif indéfiniment après avoir terminé son travail.

Le Job crée un ou plusieurs pods et s'assure qu'ils s'exécutent
jusqu'à complétion avec succès. Une fois la tâche terminée, les
pods restent visibles (état `Completed`) pour consultation des
logs, mais ne consomment plus de ressources. Si un pod échoue,
le Job en relance un nouveau selon sa politique de reprise.

Les paramètres clés d'un Job sont :

- `completions` : nombre de succès requis (par défaut 1)
- `parallelism` : nombre de pods exécutés en parallèle
- `backoffLimit` : nombre de tentatives en cas d'échec
- `activeDeadlineSeconds` : durée maximale d'exécution
- `ttlSecondsAfterFinished` : nettoyage automatique

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  backoffLimit: 3
  activeDeadlineSeconds: 300
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: myapp/migrations:v2.1
          command: ["python", "manage.py", "migrate"]
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: url
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
```

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant API as kube-apiserver
    participant JC as Job Controller
    participant P as Pod migrate

    U->>API: kubectl apply -f job.yaml
    API->>JC: Nouveau Job détecté
    JC->>P: Crée le Pod
    P->>P: Exécute la migration
    alt Succès
        P-->>JC: Exit code 0
        JC-->>API: Job Completed
    else Échec
        P-->>JC: Exit code != 0
        JC->>P: Relance (backoffLimit)
    end
```

Notez que le `restartPolicy` doit être `Never` ou `OnFailure` pour
un Job — `Always` n'est pas autorisé car le pod ne doit pas
redémarrer indéfiniment après avoir terminé.

#### Exemple pratique {id="exemple-pratique-job"}

Créons un Job qui effectue un calcul simple et se termine :

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: compute-pi
spec:
  backoffLimit: 2
  ttlSecondsAfterFinished: 120
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: pi
          image: perl:5.40-slim
          command:
            - perl
            - -Mbignum=bpi
            - -wle
            - "print bpi(2000)"
          resources:
            limits:
              memory: "128Mi"
              cpu: "500m"
```

```bash
kubectl apply -f compute-pi.yaml

# Suivre l'exécution
kubectl get jobs -w

# Consulter le résultat
kubectl logs job/compute-pi

# Le Job sera nettoyé après 120 secondes
```

### Le CronJob : planification périodique

Si le Job est une tâche ponctuelle, le CronJob est son équivalent
planifié. Vous connaissez probablement les crontabs Linux : le
CronJob Kubernetes utilise exactement la même syntaxe pour
programmer des exécutions récurrentes.

Les cas d'usage courants sont les sauvegardes nocturnes, la
purge de données obsolètes, la génération de rapports
périodiques ou l'envoi de notifications programmées.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2
  startingDeadlineSeconds: 600
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: postgres:16-alpine
              command:
                - sh
                - -c
                - >
                  pg_dump -h postgres-headless
                  -U postgres
                  -d myapp
                  > /backups/backup-$(date +%F).sql
              env:
                - name: PGPASSWORD
                  valueFrom:
                    secretKeyRef:
                      name: pg-secret
                      key: password
              volumeMounts:
                - name: backup-volume
                  mountPath: /backups
              resources:
                limits:
                  memory: "256Mi"
                  cpu: "500m"
          volumes:
            - name: backup-volume
              persistentVolumeClaim:
                claimName: backup-pvc
```

Les paramètres spécifiques au CronJob méritent attention :

- `schedule` : syntaxe cron classique
  (`minute heure jour-mois mois jour-semaine`)
- `concurrencyPolicy` : `Allow` (par défaut), `Forbid` (pas de
  chevauchement) ou `Replace` (remplace le Job en cours)
- `successfulJobsHistoryLimit` : nombre de Jobs réussis conservés
- `failedJobsHistoryLimit` : nombre de Jobs échoués conservés
- `startingDeadlineSeconds` : délai au-delà duquel le Job est
  considéré comme manqué

```bash
# Lister les CronJobs
kubectl get cronjobs

# Déclencher manuellement un CronJob
kubectl create job --from=cronjob/db-backup \
  manual-backup

# Consulter l'historique des Jobs
kubectl get jobs -l job-name=db-backup
```

#### Exercice 3

Créez un CronJob nommé `cleanup-tmp` qui s'exécute toutes les 6
heures et exécute un conteneur `busybox:1.36` avec la commande
`echo "Nettoyage effectué à $(date)"`. Configurez-le pour interdire
les exécutions concurrentes et ne conserver que les 2 derniers
Jobs réussis.

##### Correction exercice 3 {collapsible="true"}

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: cleanup-tmp
spec:
  schedule: "0 */6 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 1
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: cleanup
              image: busybox:1.36
              command:
                - sh
                - -c
                - >
                  echo "Nettoyage effectué
                  à $(date)"
              resources:
                limits:
                  memory: "32Mi"
                  cpu: "50m"
```

**Explications** :

1. `schedule: "0 */6 * * *"` signifie « à la minute 0, toutes les
   6 heures » (0h, 6h, 12h, 18h)
2. `concurrencyPolicy: Forbid` empêche le lancement d'un nouveau
   Job si le précédent n'est pas terminé
3. `successfulJobsHistoryLimit: 2` ne garde que les 2 derniers
   Jobs réussis pour éviter l'accumulation

Pour tester sans attendre 6 heures :

```bash
kubectl apply -f cleanup-tmp.yaml

# Déclencher manuellement
kubectl create job --from=cronjob/cleanup-tmp \
  test-cleanup

# Vérifier les logs
kubectl logs job/test-cleanup
```

## Exercice final

Vous êtes chargé de mettre en place l'infrastructure de support
pour l'application fil rouge sur le cluster Kubernetes. L'équipe
a identifié trois besoins :

1. Un agent de diagnostic réseau doit tourner sur chaque nœud
   du cluster pour vérifier la connectivité. Utilisez l'image
   `busybox:1.36` avec la commande
   `sh -c "while true; do wget -q -O- http://api-service:8080/health || echo ERREUR; sleep 60; done"`.

2. La base de données PostgreSQL du fil rouge doit être déployée
   en StatefulSet avec un volume persistant de 2 Gi.

3. Une sauvegarde automatique de la base doit être planifiée
   chaque nuit à 3 h du matin, avec conservation des 5 dernières
   sauvegardes.

Rédigez les trois manifestes YAML et expliquez vos choix pour
chaque type de workload.

### Correction exercice final {collapsible="true"}

**1. DaemonSet de diagnostic réseau** :

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: network-diagnostic
  labels:
    app: net-diag
spec:
  selector:
    matchLabels:
      app: net-diag
  template:
    metadata:
      labels:
        app: net-diag
    spec:
      containers:
        - name: checker
          image: busybox:1.36
          command:
            - sh
            - -c
            - >
              while true; do
                wget -q -O-
                http://api-service:8080/health
                || echo "ERREUR connectivité";
                sleep 60;
              done
          resources:
            limits:
              memory: "32Mi"
              cpu: "50m"
```

Le DaemonSet est le choix naturel car l'agent doit être présent
sur chaque nœud pour tester la connectivité depuis chaque point
du cluster.

**2. StatefulSet PostgreSQL** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None
  selector:
    app: postgres-filrouge
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-filrouge
spec:
  serviceName: postgres-headless
  replicas: 1
  selector:
    matchLabels:
      app: postgres-filrouge
  template:
    metadata:
      labels:
        app: postgres-filrouge
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_DB
              value: filrouge
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: pg-secret
                  key: password
            - name: PGDATA
              value: >-
                /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: pg-data
              mountPath: >-
                /var/lib/postgresql/data
          resources:
            limits:
              memory: "256Mi"
              cpu: "500m"
  volumeClaimTemplates:
    - metadata:
        name: pg-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 2Gi
```

Le StatefulSet garantit que le pod `postgres-filrouge-0` retrouve
son volume de données après un redémarrage. Le Service headless
permet un accès DNS direct au pod.

**3. CronJob de sauvegarde** :

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: pg-backup-nightly
spec:
  schedule: "0 3 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 5
  failedJobsHistoryLimit: 2
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: postgres:16-alpine
              command:
                - sh
                - -c
                - >
                  pg_dump
                  -h postgres-headless
                  -U postgres
                  -d filrouge
                  > /backups/$(date +%F).sql
                  && echo "Sauvegarde OK"
              env:
                - name: PGPASSWORD
                  valueFrom:
                    secretKeyRef:
                      name: pg-secret
                      key: password
              resources:
                limits:
                  memory: "256Mi"
                  cpu: "500m"
```

Le CronJob est adapté car la sauvegarde est une tâche récurrente
planifiée. `concurrencyPolicy: Forbid` évite qu'une sauvegarde
longue ne chevauche la suivante. L'historique de 5 Jobs réussis
conserve une semaine ouvrable de sauvegardes consultables.

## Conclusion de la partie

Vous maîtrisez désormais les quatre types de workloads de
Kubernetes au-delà du Deployment classique. Le DaemonSet assure une
présence sur chaque nœud, le StatefulSet offre identité stable et
stockage ordonné pour les applications avec état, le Job exécute
des tâches ponctuelles et le CronJob les planifie. Choisir le bon
type de workload est une compétence fondamentale qui vous permettra
de modéliser correctement n'importe quelle architecture applicative
dans Kubernetes.
