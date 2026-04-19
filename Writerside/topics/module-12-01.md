# Observabilité dans Kubernetes

## Introduction

Avez-vous déjà essayé de diagnostiquer un problème sur une
application sans aucun indicateur ? C'est comme chercher une fuite
d'eau dans un immeuble sans pouvoir ouvrir les compteurs
individuels : vous savez qu'il y a un problème, mais impossible de
le localiser. L'observabilité, c'est l'ensemble des outils et
pratiques qui vous permettent de « voir » ce qui se passe à
l'intérieur de votre cluster et de vos applications.

Dans cette partie, nous allons mettre en place les trois piliers de
l'observabilité : les **logs** pour comprendre ce qui s'est passé,
les **métriques** pour mesurer comment le système se comporte, et les
**dashboards** pour visualiser le tout. Nous utiliserons la stack
Prometheus/Grafana, devenue le standard de facto dans l'écosystème
Kubernetes.

### Les logs dans Kubernetes

Comment savoir pourquoi un pod a redémarré trois fois cette nuit ?
Imaginez un journal de bord sur un navire : chaque événement est
consigné avec sa date, son contexte et son détail. Les logs
Kubernetes fonctionnent exactement de la même manière, à ceci près
qu'ils sont répartis sur plusieurs nœuds et qu'ils disparaissent
lorsqu'un pod est supprimé.

#### kubectl logs : la base

La commande `kubectl logs` est votre point de départ pour consulter
les logs d'un conteneur. Elle lit la sortie standard (stdout) et la
sortie d'erreur (stderr) du processus principal du conteneur.

```bash
# Logs du pod en cours
kubectl logs mon-pod

# Logs d'un conteneur spécifique dans un pod
# multi-conteneurs
kubectl logs mon-pod -c mon-conteneur

# Suivre les logs en temps réel (comme tail -f)
kubectl logs -f mon-pod

# Logs des 30 dernières minutes
kubectl logs --since=30m mon-pod

# Logs du conteneur précédent (après un crash)
kubectl logs --previous mon-pod

# Logs de tous les pods d'un déploiement
kubectl logs deployment/mon-api --all-containers
```

Ces commandes sont indispensables au quotidien, mais elles ont une
limite importante : les logs ne sont conservés que tant que le pod
existe. Dès qu'un pod est supprimé ou remplacé lors d'un rolling
update, ses logs disparaissent.

#### Agrégation de logs avec Fluent Bit

Pour résoudre ce problème de persistance, la solution standard
consiste à déployer un **agent de collecte de logs** sur chaque nœud
du cluster via un DaemonSet. Cet agent lit les fichiers de logs des
conteneurs sur le nœud et les transfère vers un système centralisé.

Fluent Bit est l'agent le plus léger et le plus utilisé dans
l'écosystème Kubernetes. Son fonctionnement repose sur un pipeline
simple :

```mermaid
flowchart TD
    A[Conteneurs sur le noeud] -->|stdout/stderr| B[Fichiers de logs]
    B -->|Lecture| C[Fluent Bit - DaemonSet]
    C -->|Enrichissement| D[Ajout des métadonnées K8s]
    D -->|Transfert| E[Destination]
    E --> F[Elasticsearch]
    E --> G[Loki]
    E --> H[CloudWatch / Stackdriver]

    style C fill:#f0f0f0,stroke:#333
    style D fill:#f0f0f0,stroke:#333
```

Fluent Bit enrichit chaque ligne de log avec les métadonnées
Kubernetes : nom du pod, namespace, labels, nom du nœud. Cela permet
ensuite de filtrer et rechercher efficacement dans un système
centralisé.

Dans le cadre de cette formation, nous resterons sur une approche
allégée : Fluent Bit déployé en DaemonSet avec sortie vers la
console (stdout), ce qui permet de comprendre le mécanisme sans
nécessiter un cluster Elasticsearch complet.

Voici un extrait de la configuration d'un DaemonSet Fluent Bit :

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: logging
  labels:
    app: fluent-bit
spec:
  selector:
    matchLabels:
      app: fluent-bit
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      serviceAccountName: fluent-bit
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:latest
          volumeMounts:
            - name: varlog
              mountPath: /var/log
            - name: containers-log
              mountPath: /var/lib/docker/containers
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
        - name: containers-log
          hostPath:
            path: /var/lib/docker/containers
```

**Points clés** : le DaemonSet garantit qu'un pod Fluent Bit tourne
sur chaque nœud. Les volumes `hostPath` donnent accès aux fichiers de
logs du nœud. Le `readOnly: true` applique le principe du moindre
privilège.

#### Exemple pratique {id="exemple-pratique-logs"}

Consultons les logs de différents composants du cluster pour
comprendre leur utilité :

```bash
# Logs du serveur API Kubernetes
kubectl logs -n kube-system \
  -l component=kube-apiserver

# Logs du scheduler (décisions de placement)
kubectl logs -n kube-system \
  -l component=kube-scheduler

# Logs de CoreDNS (résolution DNS interne)
kubectl logs -n kube-system \
  -l k8s-app=kube-dns

# Logs d'un pod applicatif avec contexte
kubectl logs -n dev deployment/api \
  --since=1h --timestamps
```

Chaque commande cible un composant précis grâce aux labels. Les
timestamps permettent de corréler les événements entre différents
composants.

#### Exercice 1

Vous constatez que votre API renvoie des erreurs 500 par
intermittence. En utilisant uniquement `kubectl logs`, identifiez
les commandes que vous exécuteriez pour :

1. Voir les logs actuels de l'API
2. Voir les logs du conteneur précédent (en cas de redémarrage)
3. Suivre les logs en temps réel pour capturer la prochaine erreur
4. Consulter les logs de tous les pods du déploiement API

##### Correction exercice 1 {collapsible="true"}

Voici les commandes à utiliser, dans l'ordre logique d'investigation :

```bash
# 1. Logs actuels de l'API
kubectl logs -n dev deployment/api

# 2. Logs du conteneur précédent (crash)
kubectl logs -n dev deployment/api --previous

# 3. Suivi en temps réel
kubectl logs -n dev deployment/api -f

# 4. Logs de tous les pods du déploiement
kubectl logs -n dev deployment/api \
  --all-containers --prefix
```

**Explication** : on commence par les logs actuels pour avoir une vue
d'ensemble. Si le pod a redémarré, `--previous` permet de voir les
logs du conteneur précédent, souvent essentiels pour comprendre la
cause du crash. Le suivi en temps réel (`-f`) est utile pour les
erreurs intermittentes. Enfin, `--prefix` ajoute le nom du pod
devant chaque ligne, ce qui est indispensable quand plusieurs
réplicas tournent en parallèle.

---

### Les métriques avec Prometheus

Connaissez-vous la différence entre un thermomètre et un
thermostat ? Le thermomètre vous dit la température (métrique), le
thermostat agit en fonction de cette information (alerte +
action). Prometheus joue le rôle du thermomètre dans votre cluster,
tandis qu'AlertManager fait office de thermostat.

#### Le modèle de collecte pull

Contrairement à beaucoup de systèmes de monitoring qui reçoivent
des données poussées par les applications (modèle push), Prometheus
fonctionne en **pull** : il interroge régulièrement les cibles pour
récupérer leurs métriques. Ce modèle présente plusieurs avantages
dans un environnement Kubernetes où les pods apparaissent et
disparaissent constamment.

```mermaid
flowchart TD
    P[Prometheus Server] -->|scrape /metrics| A[API - Pod 1]
    P -->|scrape /metrics| B[API - Pod 2]
    P -->|scrape /metrics| C[Node Exporter]
    P -->|scrape /metrics| D[kube-state-metrics]
    P -->|stockage| E[(Base TSDB)]
    P -->|règles d alertes| F[AlertManager]
    F -->|notifications| G[Email / Slack]
    E -->|requêtes PromQL| H[Grafana]

    style P fill:#f0f0f0,stroke:#333
    style E fill:#f0f0f0,stroke:#333
```

Le schéma fait apparaître les composants clés :

- **Prometheus Server** : collecte et stocke les métriques dans sa
  base de données de séries temporelles (TSDB)
- **Node Exporter** : expose les métriques système de chaque nœud
  (CPU, mémoire, disque, réseau)
- **kube-state-metrics** : expose l'état des objets Kubernetes
  (nombre de pods, état des déploiements, PVC)
- **AlertManager** : reçoit les alertes de Prometheus et les
  distribue via les canaux configurés
- **Grafana** : visualise les métriques via des dashboards

#### La stack kube-prometheus-stack

Installer chaque composant individuellement serait fastidieux. La
communauté maintient un chart Helm appelé
**kube-prometheus-stack** qui déploie l'ensemble en une seule
commande : Prometheus, Grafana, AlertManager, Node Exporter,
kube-state-metrics et des dashboards préconfigurés.

```bash
# Ajout du dépôt Helm
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
helm repo update

# Installation de la stack complète
helm install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.adminPassword=monMotDePasse
```

Après l'installation, vérifiez que tous les pods sont opérationnels :

```bash
kubectl get pods -n monitoring
```

Vous devriez voir des pods pour Prometheus, Grafana, AlertManager,
Node Exporter (un par nœud) et kube-state-metrics.

#### Accéder à Grafana

Pour accéder à l'interface Grafana depuis votre machine hôte :

```bash
# Port-forward vers Grafana
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80
```

Ouvrez ensuite `http://localhost:3000` dans votre navigateur.
Identifiants par défaut : `admin` / `monMotDePasse` (ou `prom-operator`
si vous n'avez pas personnalisé le mot de passe).

La stack inclut des dashboards préconfigurés pour :

- la vue d'ensemble du cluster (CPU, mémoire, réseau par nœud)
- les détails par namespace
- les métriques des pods et conteneurs
- les composants Kubernetes (API server, etcd, scheduler)

#### Exemple pratique {id="exemple-pratique-metriques"}

Explorons quelques requêtes PromQL utiles directement dans
l'interface Prometheus (accessible via port-forward sur le port
9090) :

```promql
# Utilisation CPU par pod (en pourcentage)
sum(rate(
  container_cpu_usage_seconds_total{
    namespace="dev"
  }[5m]
)) by (pod) * 100

# Mémoire utilisée par namespace (en Mo)
sum(
  container_memory_working_set_bytes{
    namespace="dev"
  }
) by (namespace) / 1024 / 1024

# Nombre de redémarrages par pod
kube_pod_container_status_restarts_total{
  namespace="dev"
}

# Taux de requêtes HTTP 5xx (si l'API expose
# des métriques)
rate(
  http_requests_total{
    status=~"5..",
    namespace="dev"
  }[5m]
)
```

Ces requêtes illustrent la puissance de PromQL pour extraire des
informations précises du cluster.

#### Exercice 2

La stack kube-prometheus-stack vient d'être installée sur votre
cluster. Écrivez les commandes pour :

1. Vérifier que tous les pods du namespace `monitoring` sont en
   état `Running`
2. Accéder à Grafana via port-forward
3. Accéder à Prometheus via port-forward
4. Lister les services disponibles dans le namespace `monitoring`

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Vérifier les pods
kubectl get pods -n monitoring -o wide

# 2. Port-forward Grafana (port 80 du service)
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80

# 3. Port-forward Prometheus (port 9090)
kubectl port-forward -n monitoring \
  svc/monitoring-kube-prometheus-prometheus \
  9090:9090

# 4. Lister les services
kubectl get svc -n monitoring
```

**Explication** : l'option `-o wide` sur la commande `get pods`
affiche des informations supplémentaires comme le nœud sur lequel
chaque pod tourne et son adresse IP. Le port-forward crée un tunnel
entre votre machine locale et le service dans le cluster, ce qui
permet d'accéder à Grafana et Prometheus sans avoir besoin d'un
Ingress ou d'un LoadBalancer.

---

### Principes d'alerting avec AlertManager

Avoir des métriques, c'est bien. Être prévenu quand quelque chose
ne va pas, c'est mieux. Imaginez un détecteur de fumée : il ne se
contente pas de mesurer la densité de particules dans l'air, il
déclenche une alarme quand le seuil est dépassé. AlertManager
fonctionne exactement sur ce principe.

#### Architecture de l'alerting

Le processus d'alerting suit un flux en trois étapes :

1. **Prometheus évalue des règles** : des expressions PromQL avec
   des seuils sont vérifiées à intervalles réguliers
2. **AlertManager reçoit les alertes** : il les regroupe, les
   déduplique et applique des politiques de silence ou d'inhibition
3. **Les notifications sont envoyées** : email, Slack, PagerDuty
   ou tout autre canal configuré

Voici un exemple de règle d'alerte définie dans Prometheus :

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: api-alerts
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: api.rules
      rules:
        - alert: HighMemoryUsage
          expr: |
            sum(container_memory_working_set_bytes{
              namespace="dev",
              container="api"
            }) / sum(kube_pod_container_resource_limits{
              namespace="dev",
              container="api",
              resource="memory"
            }) > 0.9
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: >-
              Utilisation mémoire élevée
              sur l'API
            description: >-
              L'API utilise plus de 90%
              de sa limite mémoire
              depuis 5 minutes.
```

**Points clés** : le champ `for: 5m` signifie que la condition doit
être vraie pendant 5 minutes consécutives avant de déclencher
l'alerte, évitant ainsi les faux positifs. Les labels permettent de
catégoriser l'alerte par sévérité.

Dans cette formation, nous nous concentrerons sur la compréhension
du mécanisme. La configuration complète d'AlertManager avec des
canaux de notification dépasse le cadre de ce module mais constitue
une excellente piste d'approfondissement.

## Exercice final

Vous êtes chargé de mettre en place l'observabilité sur le cluster
de votre projet fil rouge. Réalisez les actions suivantes :

1. Installez kube-prometheus-stack via Helm dans le namespace
   `monitoring` avec un mot de passe Grafana personnalisé
2. Vérifiez que tous les composants sont opérationnels
3. Accédez à Grafana et explorez le dashboard « Kubernetes /
   Compute Resources / Namespace (Pods) » pour le namespace `dev`
4. Dans Prometheus, exécutez une requête PromQL qui affiche
   l'utilisation CPU de vos pods applicatifs
5. Identifiez dans Grafana le dashboard qui montre l'état des nœuds
   du cluster et notez les métriques principales affichées

### Correction exercice final {collapsible="true"}

**Étape 1 : Installation de la stack**

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/\
helm-charts
helm repo update

helm install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.adminPassword=FilRouge2024
```

**Étape 2 : Vérification**

```bash
kubectl get pods -n monitoring
# Tous les pods doivent être Running ou Completed
kubectl get svc -n monitoring
# Vérifier la présence des services
```

**Étape 3 : Accès à Grafana**

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80
```

Dans Grafana (`http://localhost:3000`), naviguez vers Dashboards →
Browse → choisissez « Kubernetes / Compute Resources / Namespace
(Pods) ». Sélectionnez le namespace `dev` dans le menu déroulant.

**Étape 4 : Requête PromQL**

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-kube-prometheus-prometheus \
  9090:9090
```

Dans Prometheus (`http://localhost:9090`), exécutez :

```promql
sum(rate(
  container_cpu_usage_seconds_total{
    namespace="dev",
    container!=""
  }[5m]
)) by (pod)
```

**Étape 5 : Dashboard des nœuds**

Le dashboard « Kubernetes / Compute Resources / Node (Pods) »
affiche les métriques principales par nœud : utilisation CPU
(requests vs limits vs usage), utilisation mémoire, bande passante
réseau et IOPS disque.

## Conclusion de la partie

Dans cette partie, nous avons couvert les trois piliers de
l'observabilité Kubernetes. Les logs avec `kubectl logs` et les
agents comme Fluent Bit permettent de comprendre ce qui s'est passé.
Les métriques avec Prometheus et ses exporters mesurent en continu
l'état du cluster et des applications. Grafana fournit la couche de
visualisation qui rend ces données exploitables. Enfin, AlertManager
complète le dispositif en transformant les métriques en
notifications actionnables. Cette stack d'observabilité est un
prérequis incontournable avant tout passage en production.
