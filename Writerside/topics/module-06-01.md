# Monitoring du cluster Swarm

## Introduction

Comment savoir, à un instant donné, combien de conteneurs tournent
sur chaque noeud de votre cluster, combien de mémoire ils consomment,
ou si un service a redémarré cinq fois en dix minutes ? Sans outil
de monitoring, vous naviguez à l'aveugle.

Pensez à un tableau de bord de voiture : vitesse, niveau d'essence,
température moteur. Sans ces indicateurs, vous rouleriez sans savoir
que le moteur surchauffe ou que le réservoir est presque vide. Le
monitoring d'un cluster fonctionne de la même manière : il vous
donne une vision en temps réel de la santé de votre infrastructure
et de vos applications.

Dans cette partie, vous allez progressivement construire une stack
d'observabilité complète. Vous commencerez par des outils visuels
simples comme le Swarm Visualizer et Portainer, puis vous passerez
à une stack de métriques plus avancée avec cAdvisor, Prometheus et
Grafana.

### Swarm Visualizer : une vue d'ensemble rapide

Quand vous débutez avec un cluster Swarm, la première chose que
vous voulez voir, c'est "où tournent mes conteneurs ?". La commande
`docker service ps` donne cette information, mais sous forme de
texte brut. Et si vous pouviez voir, d'un coup d'oeil, un schéma
de votre cluster avec chaque noeud et ses conteneurs ?

C'est exactement ce que propose le Swarm Visualizer, un outil
open source créé par Docker. Il s'agit d'une application web
légère qui interroge l'API Docker Swarm et affiche une
représentation graphique de la répartition des tâches sur les
noeuds.

Le Visualizer se déploie comme n'importe quel service Swarm.
Cependant, il a besoin d'accéder au socket Docker du manager pour
interroger l'API. Il doit donc être contraint à tourner sur un
noeud manager.

```bash
docker service create \
  --name visualizer \
  --publish 8080:8080 \
  --constraint node.role==manager \
  --mount type=bind,src=/var/run/docker.sock,\
dst=/var/run/docker.sock \
  dockersamples/visualizer:latest
```

Après quelques secondes, accédez à `http://<ip-manager>:8080`.
Vous verrez un schéma avec vos noeuds en colonnes et les tâches
réparties visuellement.

Le Visualizer est utile pour les démonstrations et
l'apprentissage, mais il reste limité : pas de métriques, pas
d'alertes, pas de gestion. Pour un usage plus complet, vous
aurez besoin de Portainer.

#### Exemple pratique {id="exemple-pratique-visualizer"}

Déployons le Visualizer sur notre cluster de 3 noeuds et
observons la répartition d'un service Nginx avec 6 réplicas :

```bash
# Depuis le manager, déployer le Visualizer
docker service create \
  --name visualizer \
  --publish 8080:8080 \
  --constraint node.role==manager \
  --mount type=bind,\
src=/var/run/docker.sock,\
dst=/var/run/docker.sock \
  dockersamples/visualizer:latest

# Déployer un service Nginx avec 6 réplicas
docker service create \
  --name web-test \
  --replicas 6 \
  --publish 80:80 \
  nginx:alpine

# Vérifier la répartition en ligne de commande
docker service ps web-test
```

Ouvrez votre navigateur sur `http://<ip-manager>:8080`. Vous
devriez voir les 6 réplicas répartis sur les 3 noeuds (environ
2 par noeud). Essayez de scaler le service à 9 réplicas avec
`docker service scale web-test=9` et observez le Visualizer se
mettre à jour automatiquement.

#### Exercice 1

Déployez le Swarm Visualizer sur votre cluster. Ensuite, créez
un service basé sur l'image `httpd:alpine` avec 4 réplicas.
Observez la répartition dans le Visualizer, puis drainez un
noeud worker avec `docker node update --availability drain`.
Observez comment les tâches sont redistribuées dans le
Visualizer.

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Déployer le Visualizer (si pas déjà fait)
docker service create \
  --name visualizer \
  --publish 8080:8080 \
  --constraint node.role==manager \
  --mount type=bind,\
src=/var/run/docker.sock,\
dst=/var/run/docker.sock \
  dockersamples/visualizer:latest

# 2. Créer le service httpd avec 4 réplicas
docker service create \
  --name mon-apache \
  --replicas 4 \
  --publish 8081:80 \
  httpd:alpine

# 3. Vérifier la répartition
docker service ps mon-apache

# 4. Drainer un worker
docker node update --availability drain worker1

# 5. Observer la redistribution
docker service ps mon-apache
```

En drainant `worker1`, Swarm déplace automatiquement les tâches
qui y tournaient vers les noeuds restants. Dans le Visualizer,
vous verrez le noeud drainé se vider et les tâches apparaître
sur les autres noeuds. Le noeud drainé reste dans le cluster
mais n'accepte plus de tâches.

N'oubliez pas de réactiver le noeud après l'exercice :

```bash
docker node update --availability active worker1
```

### Portainer : une interface de gestion complète

Le Visualizer montre où tournent les conteneurs, mais il ne
permet pas de les gérer. Que faire si vous voulez inspecter les
logs d'un conteneur, modifier le nombre de réplicas d'un service,
ou consulter la configuration de votre réseau overlay, le tout
depuis une interface graphique ?

Portainer est une plateforme de gestion de conteneurs open source
qui offre une interface web complète pour administrer vos
environnements Docker et Swarm. Contrairement au Visualizer,
Portainer permet de voir mais aussi d'agir : créer des services,
gérer les volumes, inspecter les réseaux, consulter les logs,
et bien plus.

Portainer se déploie idéalement en tant que stack Swarm. Voici
un fichier Compose adapté :

```yaml
# portainer-stack.yml
version: "3.8"

services:
  agent:
    image: portainer/agent:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /var/lib/docker/volumes:/var/lib/docker/volumes
    networks:
      - agent-network
    deploy:
      mode: global
      placement:
        constraints:
          - node.platform.os == linux

  portainer:
    image: portainer/portainer-ce:latest
    command: -H tcp://tasks.agent:9001 --tlsskipverify
    ports:
      - "9443:9443"
      - "9000:9000"
    volumes:
      - portainer-data:/data
    networks:
      - agent-network
    deploy:
      mode: replicated
      replicas: 1
      placement:
        constraints:
          - node.role == manager

networks:
  agent-network:
    driver: overlay
    attachable: true

volumes:
  portainer-data:
```

L'agent Portainer est déployé en mode `global` (un par noeud)
pour collecter les informations de chaque machine. Le serveur
Portainer lui-même tourne sur le manager et agrège les données
de tous les agents.

```bash
docker stack deploy -c portainer-stack.yml portainer
```

Accédez ensuite à `https://<ip-manager>:9443` pour créer votre
compte administrateur et découvrir l'interface.

```plantuml
@startuml
!theme plain
skinparam backgroundColor transparent
skinparam componentStyle rectangle

node "Manager" {
  [Portainer Server] as PS
  [Agent] as AM
}

node "Worker 1" {
  [Agent] as AW1
}

node "Worker 2" {
  [Agent] as AW2
}

cloud "Navigateur" as Browser

Browser --> PS : HTTPS :9443
PS --> AM : tcp :9001
PS --> AW1 : tcp :9001
PS --> AW2 : tcp :9001

note right of PS
  Collecte les données
  de tous les agents
end note
@enduml
```

#### Exemple pratique {id="exemple-pratique-portainer"}

Une fois Portainer déployé, connectez-vous et explorez les
fonctionnalités principales :

1. Dans le menu latéral, cliquez sur "Stacks" pour voir les
   stacks déployées
2. Cliquez sur "Services" pour lister tous les services Swarm
3. Sélectionnez un service et consultez ses logs, ses tâches,
   et ses détails de configuration
4. Dans "Swarm", visualisez les noeuds du cluster avec leur
   statut et leurs ressources

Portainer permet aussi de déployer de nouvelles stacks
directement depuis l'interface, en collant un fichier Compose
ou en pointant vers un dépôt Git.

#### Exercice 2

Déployez la stack Portainer sur votre cluster en utilisant le
fichier Compose fourni ci-dessus. Connectez-vous à l'interface,
puis utilisez Portainer pour scaler le service `web-test`
(créé précédemment) de 6 à 3 réplicas, directement depuis
l'interface graphique. Vérifiez le résultat en ligne de
commande avec `docker service ls`.

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Créer le fichier portainer-stack.yml
#    (copier le contenu fourni dans la partie)

# 2. Déployer la stack
docker stack deploy \
  -c portainer-stack.yml portainer

# 3. Vérifier le déploiement
docker stack services portainer
```

Après le déploiement, accédez à `https://<ip-manager>:9443`.
Lors de la première connexion, créez un utilisateur admin avec
un mot de passe sécurisé.

Pour scaler le service depuis Portainer :

1. Cliquez sur "Services" dans le menu latéral
2. Trouvez le service `web-test` dans la liste
3. Cliquez dessus pour ouvrir ses détails
4. Modifiez le champ "Replicas" de 6 à 3
5. Cliquez sur "Update the service"

Vérification en ligne de commande :

```bash
docker service ls
# Le service web-test doit afficher 3/3 réplicas
```

### Prometheus et Grafana : les métriques en profondeur

Le Visualizer et Portainer vous donnent une vue d'ensemble,
mais ils ne répondent pas à des questions comme : "Quelle est
la consommation CPU moyenne de mon API sur les dernières
24 heures ?" ou "À quel moment la mémoire a-t-elle commencé
à augmenter ?". Pour cela, vous avez besoin d'un système de
métriques avec historique.

Avez-vous déjà consulté un relevé bancaire ? Vous ne regardez
pas seulement votre solde actuel : vous analysez l'évolution
de vos dépenses dans le temps pour repérer des tendances. Le
monitoring par métriques fonctionne de la même manière. Il
collecte des mesures à intervalles réguliers et vous permet
de les visualiser sous forme de graphiques temporels.

La stack de monitoring standard dans l'écosystème Docker et
Kubernetes repose sur trois composants complémentaires :

**cAdvisor** (Container Advisor) tourne sur chaque noeud et
collecte les métriques des conteneurs : CPU, mémoire, réseau,
entrées/sorties disque. Il expose ces métriques au format
Prometheus.

**Prometheus** est un système de collecte et de stockage de
métriques. Il fonctionne en mode "pull" : à intervalles
réguliers, il interroge les sources de métriques (comme
cAdvisor) et stocke les valeurs dans sa base de données
temporelle. Prometheus dispose aussi d'un langage de requête
puissant appelé PromQL.

**Grafana** est un outil de visualisation qui se connecte à
Prometheus (et à d'autres sources) pour afficher les métriques
sous forme de dashboards interactifs avec des graphiques, des
jauges et des alertes.

```plantuml
@startuml
!theme plain
skinparam backgroundColor transparent

rectangle "Chaque noeud" {
  component "cAdvisor" as CA
  component "Conteneurs\napplicatifs" as APP
  CA -down-> APP : collecte\nmétriques
}

database "Prometheus" as PROM {
}

component "Grafana" as GRAF

CA -right-> PROM : exposition\n/metrics
PROM -right-> GRAF : source\nde données

actor "Développeur" as DEV
DEV -down-> GRAF : consulte\ndashboards

note bottom of PROM
  Stockage temporel
  Langage PromQL
  Scrape toutes les 15s
end note
@enduml
```

Voici un fichier Compose pour déployer cette stack de monitoring
sur votre cluster Swarm :

```yaml
# monitoring-stack.yml
version: "3.8"

services:
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    networks:
      - monitoring
    deploy:
      mode: global

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - prometheus-data:/prometheus
    configs:
      - source: prometheus-config
        target: /etc/prometheus/prometheus.yml
    networks:
      - monitoring
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    networks:
      - monitoring
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

networks:
  monitoring:
    driver: overlay

volumes:
  prometheus-data:
  grafana-data:

configs:
  prometheus-config:
    file: ./prometheus.yml
```

Le fichier de configuration Prometheus associé :

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "cadvisor"
    dns_sd_configs:
      - names:
          - "tasks.cadvisor"
        type: "A"
        port: 8080
```

La directive `dns_sd_configs` exploite la résolution DNS
interne de Swarm. Le nom `tasks.cadvisor` résout vers toutes
les tâches du service `cadvisor`, ce qui permet à Prometheus
de découvrir automatiquement chaque instance de cAdvisor
déployée sur les noeuds.

#### Exemple pratique {id="exemple-pratique-prometheus"}

Déployons la stack de monitoring et vérifions que les métriques
remontent correctement :

```bash
# 1. Créer le fichier prometheus.yml
cat > prometheus.yml << 'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "cadvisor"
    dns_sd_configs:
      - names:
          - "tasks.cadvisor"
        type: "A"
        port: 8080
EOF

# 2. Déployer la stack
docker stack deploy \
  -c monitoring-stack.yml monitoring

# 3. Vérifier que tous les services démarrent
docker stack services monitoring

# 4. Attendre 30 secondes, puis vérifier
#    les cibles dans Prometheus
# Ouvrir http://<ip-manager>:9090/targets
```

Dans Prometheus (port 9090), allez dans "Status > Targets".
Vous devriez voir les cibles cAdvisor listées avec le statut
"UP" pour chaque noeud du cluster.

Pour Grafana (port 3000), connectez-vous avec admin/admin123
puis ajoutez Prometheus comme source de données :

1. Allez dans Configuration > Data Sources > Add data source
2. Sélectionnez Prometheus
3. URL : `http://prometheus:9090`
4. Cliquez sur "Save & Test"

Importez ensuite un dashboard préconfiguré pour Docker :

1. Allez dans Dashboards > Import
2. Entrez l'ID `193` (Docker monitoring)
3. Sélectionnez votre source Prometheus
4. Cliquez sur Import

Vous verrez apparaître des graphiques de CPU, mémoire et
réseau pour tous vos conteneurs.

#### Exercice 3

Déployez la stack de monitoring complète (cAdvisor + Prometheus
+ Grafana) sur votre cluster. Configurez Grafana pour afficher
un dashboard Docker. Ensuite, lancez un service qui génère de
la charge CPU (par exemple avec l'image `progrium/stress`) et
observez l'impact dans les graphiques Grafana.

##### Correction exercice 3 {collapsible="true"}

```bash
# 1. Préparer les fichiers
#    (prometheus.yml et monitoring-stack.yml
#    comme indiqué dans la partie)

# 2. Déployer la stack
docker stack deploy \
  -c monitoring-stack.yml monitoring

# 3. Attendre que tout soit opérationnel
watch docker stack services monitoring

# 4. Configurer Grafana
# Accéder à http://<ip-manager>:3000
# Login : admin / admin123
# Ajouter la source Prometheus : http://prometheus:9090
# Importer le dashboard ID 193

# 5. Générer de la charge CPU
docker service create \
  --name stress-test \
  --replicas 1 \
  --constraint node.role==worker \
  progrium/stress \
  --cpu 2 --timeout 120s

# 6. Observer dans Grafana pendant 2 minutes
# Les graphiques CPU du worker concerné
# doivent montrer une augmentation

# 7. Nettoyer
docker service rm stress-test
```

Dans Grafana, vous devriez voir une augmentation nette de la
consommation CPU sur le noeud worker où le conteneur de stress
a été placé. Après la suppression du service, la consommation
redescend à son niveau normal. Ce type d'observation est
exactement ce qui rend le monitoring indispensable : sans
Grafana, vous n'auriez pas vu cette charge excessive.

## Exercice final

Vous êtes responsable DevOps d'une startup qui vient de déployer
son application sur un cluster Swarm de 3 noeuds. Le CTO vous
demande de mettre en place une solution de monitoring complète
pour le cluster. Les exigences sont les suivantes :

- Portainer pour la gestion quotidienne du cluster
- La stack Prometheus + Grafana pour les métriques et les
  graphiques
- Le Swarm Visualizer pour les démonstrations aux développeurs
- Tous les outils doivent être accessibles depuis la machine
  hôte
- Les données Prometheus et Grafana doivent être persistantes
  (volumes nommés)

Rédigez un unique fichier Compose qui déploie l'ensemble de
cette stack de monitoring. Déployez-le sur votre cluster et
vérifiez que tous les outils sont opérationnels.

### Correction exercice final {collapsible="true"}

```yaml
# monitoring-complet-stack.yml
version: "3.8"

services:
  visualizer:
    image: dockersamples/visualizer:latest
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

  portainer-agent:
    image: portainer/agent:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /var/lib/docker/volumes:/var/lib/docker/volumes
    networks:
      - monitoring
    deploy:
      mode: global

  portainer:
    image: portainer/portainer-ce:latest
    command: >
      -H tcp://tasks.portainer-agent:9001
      --tlsskipverify
    ports:
      - "9443:9443"
      - "9000:9000"
    volumes:
      - portainer-data:/data
    networks:
      - monitoring
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    networks:
      - monitoring
    deploy:
      mode: global

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - prometheus-data:/prometheus
    configs:
      - source: prometheus-config
        target: /etc/prometheus/prometheus.yml
    networks:
      - monitoring
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    networks:
      - monitoring
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

networks:
  monitoring:
    driver: overlay

volumes:
  portainer-data:
  prometheus-data:
  grafana-data:

configs:
  prometheus-config:
    file: ./prometheus.yml
```

Déploiement et vérification :

```bash
# Créer le fichier prometheus.yml
cat > prometheus.yml << 'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "cadvisor"
    dns_sd_configs:
      - names:
          - "tasks.cadvisor"
        type: "A"
        port: 8080
EOF

# Déployer la stack complète
docker stack deploy \
  -c monitoring-complet-stack.yml monitoring

# Vérifier que tous les services sont opérationnels
docker stack services monitoring
```

Vérification de chaque outil :

- Visualizer : `http://<ip-manager>:8080`
- Portainer : `https://<ip-manager>:9443`
- Prometheus : `http://<ip-manager>:9090/targets`
- Grafana : `http://<ip-manager>:3000`

Les volumes nommés `portainer-data`, `prometheus-data` et
`grafana-data` garantissent que les données sont conservées
même si les conteneurs sont redéployés. Attention cependant :
ces volumes sont locaux au noeud manager. En production, il
faudrait envisager un volume distribué (NFS par exemple) pour
une véritable persistance.

## Conclusion de la partie

Dans cette partie, vous avez construit progressivement une
stack d'observabilité complète pour votre cluster Swarm. Le
Swarm Visualizer offre une vue graphique simple de la répartition
des tâches. Portainer ajoute une interface de gestion complète
avec logs, services et configuration. Enfin, la combinaison
cAdvisor + Prometheus + Grafana vous donne accès à des métriques
détaillées avec un historique et des dashboards personnalisables.

Ces outils ne sont pas un luxe : ils sont indispensables dès que
vous déployez une application en production. Ils vous permettent
de détecter les problèmes avant vos utilisateurs, de comprendre
les tendances de consommation de ressources, et de prendre des
décisions éclairées pour le dimensionnement de votre infrastructure.
