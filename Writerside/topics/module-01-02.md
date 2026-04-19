# Panorama des orchestrateurs

## Introduction

Maintenant que vous savez pourquoi l'orchestration est nécessaire,
une question se pose : quel outil choisir ? C'est un peu comme
acheter une voiture : il existe des citadines pour la ville, des
berlines pour la route, et des utilitaires pour les chantiers.
Chaque orchestrateur a ses forces, ses faiblesses et ses cas
d'usage privilégiés.

Dans cette partie, vous allez découvrir les principaux orchestrateurs
du marché, comprendre ce qui les distingue, et surtout développer
les critères de jugement qui vous permettront, en tant que
Concepteur Développeur d'Applications, de recommander le bon outil
pour le bon projet.

### Docker Swarm

Connaissez-vous l'expression "batteries included" ? C'est exactement
la philosophie de Docker Swarm. Si vous savez utiliser Docker, vous
savez déjà utiliser 80 % de Swarm, car il est directement intégré
au moteur Docker que vous utilisez au quotidien.

Docker Swarm est le mode orchestration natif de Docker. Il
transforme un ensemble de machines Docker en un cluster capable de
déployer et gérer des services répliqués. Son principal atout est sa
simplicité : pas d'installation supplémentaire, pas de composant
externe, pas de courbe d'apprentissage abrupte. Vous activez le
mode Swarm avec une seule commande (`docker swarm init`) et vous
utilisez les commandes Docker que vous connaissez déjà.

L'architecture de Swarm repose sur deux rôles : les **managers**
qui prennent les décisions (ordonnancement, état du cluster,
consensus via l'algorithme Raft) et les **workers** qui exécutent
les conteneurs. Un noeud peut être manager et worker à la fois.

Swarm excelle dans plusieurs situations. Les petites et moyennes
infrastructures (moins de 50 noeuds), le prototypage rapide d'une
architecture micro-services, les pipelines de CI/CD internes, et
les équipes qui ne disposent pas d'un ingénieur DevOps dédié y
trouvent un outil efficace et peu coûteux en apprentissage.

En revanche, Swarm présente des limites. Son écosystème est
restreint par rapport à Kubernetes : moins de plugins, moins
d'intégrations cloud, moins de documentation communautaire. Les
fonctionnalités avancées comme l'autoscaling automatique,
l'ingress HTTP avec routage par chemin, ou le contrôle d'accès fin
(RBAC) sont absentes ou rudimentaires.

```mermaid
graph TB
    subgraph "Cluster Docker Swarm"
        M1[Manager 1<br/>Leader]
        M2[Manager 2]
        M3[Manager 3]
        W1[Worker 1]
        W2[Worker 2]

        M1 <-->|Consensus Raft| M2
        M1 <-->|Consensus Raft| M3
        M2 <-->|Consensus Raft| M3

        M1 -->|Assignation tâches| W1
        M1 -->|Assignation tâches| W2
    end

    style M1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style M2 fill:#27ae60,stroke:#1e8449,color:#fff
    style M3 fill:#27ae60,stroke:#1e8449,color:#fff
    style W1 fill:#3498db,stroke:#2980b9,color:#fff
    style W2 fill:#3498db,stroke:#2980b9,color:#fff
```

#### Exemple pratique {id="exemple-pratique-swarm"}

Voici à quel point il est simple d'activer Swarm et de déployer un
premier service :

```bash
# Initialiser le mode Swarm sur la machine courante
docker swarm init

# Déployer un service avec 3 réplicas
docker service create \
  --name mon-api \
  --replicas 3 \
  --publish 3000:3000 \
  mon-api:v1

# Vérifier l'état du service
docker service ls

# Voir la répartition des tâches
docker service ps mon-api
```

Notez que les commandes sont de la famille `docker` — pas d'outil
tiers à installer, pas de fichier de configuration complexe.

### Kubernetes

Avez-vous déjà entendu parler du projet Borg chez Google ? Pendant
plus de quinze ans, Google a géré ses propres conteneurs (bien avant
Docker) avec un système interne appelé Borg. En 2014, Google a
décidé de créer une version open source de ces idées : Kubernetes
est né. Aujourd'hui, Kubernetes est le standard de facto de
l'orchestration de conteneurs, soutenu par la Cloud Native Computing
Foundation (CNCF) et adopté par tous les grands fournisseurs cloud.

Kubernetes (souvent abrégé K8s — le "8" représentant les huit
lettres entre le "K" et le "s") propose une architecture plus riche
que Swarm. Son **control plane** comprend plusieurs composants
spécialisés : un serveur API (kube-apiserver), une base de données
distribuée (etcd), un ordonnanceur (kube-scheduler) et des
contrôleurs. Chaque noeud worker exécute un agent (kubelet) et un
proxy réseau (kube-proxy).

Cette architecture modulaire est à la fois la force et la complexité
de Kubernetes. Elle permet un écosystème extraordinairement riche :
des dizaines de plugins réseau (CNI), de stockage (CSI),
d'observabilité, de sécurité, et des milliers de ressources
communautaires. Mais elle impose aussi une courbe d'apprentissage
nettement plus raide que Swarm.

Kubernetes est le choix naturel pour les applications d'entreprise
à grande échelle, les architectures micro-services complexes, les
déploiements multi-cloud, et les équipes qui disposent de
compétences DevOps. Il offre des fonctionnalités avancées absentes
de Swarm : autoscaling automatique (HPA/VPA), ingress avec routage
HTTP fin, RBAC pour le contrôle d'accès, NetworkPolicies pour
l'isolation réseau, et un modèle d'extension via les Custom
Resource Definitions (CRD).

```mermaid
graph TB
    subgraph "Control Plane"
        API[kube-apiserver]
        ETCD[etcd]
        SCHED[kube-scheduler]
        CM[controller-manager]

        API <--> ETCD
        API <--> SCHED
        API <--> CM
    end

    subgraph "Worker Node 1"
        KL1[kubelet]
        KP1[kube-proxy]
        P1[Pod A]
        P2[Pod B]
        KL1 --> P1
        KL1 --> P2
    end

    subgraph "Worker Node 2"
        KL2[kubelet]
        KP2[kube-proxy]
        P3[Pod C]
        P4[Pod D]
        KL2 --> P3
        KL2 --> P4
    end

    API --> KL1
    API --> KL2

    style API fill:#326ce5,stroke:#2457b5,color:#fff
    style ETCD fill:#419eda,stroke:#2980b9,color:#fff
    style SCHED fill:#326ce5,stroke:#2457b5,color:#fff
    style CM fill:#326ce5,stroke:#2457b5,color:#fff
```

#### Exemple pratique {id="exemple-pratique-kubernetes"}

Avec Kubernetes, le déploiement passe par des manifestes YAML qui
décrivent l'état souhaité :

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mon-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mon-api
  template:
    metadata:
      labels:
        app: mon-api
    spec:
      containers:
        - name: api
          image: mon-api:v1
          ports:
            - containerPort: 3000
```

```bash
# Appliquer le manifeste
kubectl apply -f deployment.yaml

# Vérifier le déploiement
kubectl get deployments

# Voir les pods créés
kubectl get pods
```

La syntaxe est plus verbeuse que Swarm, mais elle offre un contrôle
beaucoup plus fin sur chaque aspect du déploiement.

### Autres orchestrateurs

Le marché de l'orchestration ne se limite pas à Swarm et Kubernetes.
D'autres acteurs méritent d'être mentionnés pour compléter votre
vision d'ensemble.

**HashiCorp Nomad** est un orchestrateur polyvalent qui peut gérer
des conteneurs, mais aussi des applications classiques, des machines
virtuelles et des tâches batch. Son point fort est sa simplicité
d'installation (un seul binaire) et son intégration avec
l'écosystème HashiCorp (Consul, Vault). Il séduit les équipes qui
ne veulent pas de la complexité de Kubernetes mais qui ont besoin de
plus de flexibilité que Swarm.

**Amazon ECS** (Elastic Container Service) est le service
d'orchestration propriétaire d'AWS. Il est profondément intégré à
l'écosystème AWS (IAM, ALB, CloudWatch) et constitue une
alternative à Kubernetes pour les équipes déjà engagées sur AWS.
Notez qu'AWS propose aussi EKS (Elastic Kubernetes Service) pour
ceux qui préfèrent Kubernetes.

**Red Hat OpenShift** n'est pas un orchestrateur alternatif, mais une
distribution Kubernetes enrichie. OpenShift ajoute des couches
d'outillage, de sécurité et d'interface graphique au-dessus de
Kubernetes. Il est populaire dans les grandes entreprises qui
souhaitent un support commercial.

```mermaid
graph LR
    subgraph "Simplicité"
        S[Docker Swarm]
        N[Nomad]
    end

    subgraph "Ecosystème riche"
        K[Kubernetes]
        O[OpenShift<br/>sur K8s]
    end

    subgraph "Cloud spécifique"
        E[AWS ECS]
    end

    S -.->|"Plus de<br/>fonctionnalités"| K
    N -.->|"Plus de<br/>fonctionnalités"| K
    K -.->|"Support<br/>entreprise"| O

    style S fill:#2496ed,stroke:#1a7cc0,color:#fff
    style K fill:#326ce5,stroke:#2457b5,color:#fff
    style N fill:#00bc7f,stroke:#009966,color:#fff
    style O fill:#ee0000,stroke:#cc0000,color:#fff
    style E fill:#ff9900,stroke:#cc7a00,color:#fff
```

#### Exercice 1

Votre collègue vous dit : "Kubernetes est meilleur que Swarm, il
faut toujours utiliser Kubernetes." Rédigez une réponse argumentée
en trois ou quatre phrases expliquant pourquoi cette affirmation
est trop simpliste.

##### Correction exercice 1 {collapsible="true"}

Voici une réponse possible :

Dire que Kubernetes est "meilleur" que Swarm, c'est comme dire qu'un
camion est "meilleur" qu'une voiture : tout dépend du contexte.
Swarm est plus simple à mettre en place et à maintenir, ce qui en
fait un choix pertinent pour les petits projets, le prototypage ou
les équipes sans compétences DevOps dédiées. Kubernetes offre un
écosystème plus riche et une scalabilité supérieure, mais impose
une complexité d'apprentissage et de maintenance significative. Le
bon choix dépend de la taille du projet, des compétences de
l'équipe, du budget et des besoins en fonctionnalités avancées.

### Critères de choix pour un CDA

Comment choisir le bon orchestrateur pour votre prochain projet ?
Il n'existe pas de réponse universelle, mais quelques critères
concrets vous aideront à prendre une décision éclairée. En tant que
Concepteur Développeur d'Applications, vous serez souvent amené à
participer à ce type de décision technique, voire à la porter.

Voici les quatre critères principaux à évaluer, illustrés par des
scénarios concrets.

**La complexité du projet.** Un site vitrine avec une API simple
et une base de données n'a pas les mêmes besoins qu'une plateforme
SaaS avec vingt micro-services, de l'autoscaling et du déploiement
canary. Plus le projet est complexe, plus Kubernetes se justifie.
Pour les projets simples, Swarm fait le travail avec beaucoup moins
de friction.

**Les compétences de l'équipe.** Une équipe de trois développeurs
full-stack sans expérience DevOps sera plus productive avec Swarm
en quelques heures qu'avec Kubernetes en quelques semaines. Si
l'équipe dispose d'un ingénieur infrastructure ou si l'entreprise
investit dans la formation, Kubernetes devient accessible.

**Le budget.** Kubernetes en auto-hébergé demande plus de ressources
(RAM, CPU) pour le control plane et plus de temps de maintenance.
Les services managés (GKE, EKS, AKS) réduisent cette charge mais
ont un coût mensuel. Swarm, intégré à Docker, n'a pas de surcoût
d'infrastructure.

**Le cloud cible.** Si vous déployez sur AWS, GCP ou Azure, les
services Kubernetes managés sont matures et bien documentés.
Kubernetes facilite aussi la portabilité multi-cloud. Si vous
restez sur des serveurs on-premise ou un VPS simple, Swarm peut
être plus adapté.

| Critère | Swarm favorable | Kubernetes favorable |
|---------|-----------------|----------------------|
| Taille du projet | < 10 services | > 10 services |
| Equipe | Petite, peu de DevOps | DevOps dédié |
| Délai | Mise en prod rapide | Investissement long terme |
| Budget infra | Limité | Flexible |
| Cloud | On-premise, VPS | Cloud public managé |
| Fonctionnalités | Basiques suffisantes | Autoscaling, RBAC, Ingress |

#### Exercice 2

Vous êtes consulté par trois entreprises différentes. Pour chacune,
recommandez Swarm ou Kubernetes en justifiant votre choix en une ou
deux phrases :

1. Une agence web de 5 personnes qui déploie des sites WordPress
   pour ses clients sur un serveur dédié OVH.
2. Une fintech de 40 développeurs qui construit une plateforme de
   paiement multi-services sur AWS.
3. Une association qui veut héberger un outil de gestion interne
   (front + API + BDD) sur un vieux serveur donné.

##### Correction exercice 2 {collapsible="true"}

1. **Agence web → Docker Swarm.** L'infrastructure est simple
   (sites WordPress), l'équipe est petite et sans DevOps dédié, et
   le serveur dédié unique ne justifie pas la complexité de
   Kubernetes. Swarm permettra de bénéficier de la réplication et
   du self-healing avec un investissement minimal.

2. **Fintech → Kubernetes.** Une plateforme de paiement impose des
   exigences fortes en matière de sécurité (RBAC, NetworkPolicies),
   de scalabilité (autoscaling sous charge) et de fiabilité. Avec
   40 développeurs et un déploiement AWS, EKS (Kubernetes managé)
   est le choix naturel.

3. **Association → Docker Swarm (voire Docker Compose).** Les
   ressources sont très limitées (vieux serveur, pas de budget),
   l'application est simple, et personne ne maintiendra un cluster
   Kubernetes. Swarm ou même Docker Compose suffiront largement.

## Exercice final

Votre responsable technique vous demande de préparer un document
de synthèse pour aider l'équipe à choisir entre Docker Swarm et
Kubernetes pour le prochain projet de l'entreprise. Le projet
consiste en une application de gestion de stock pour une chaîne de
magasins (15 boutiques) avec un front web, une API, une base de
données, un système de notifications, et un module de reporting.
L'équipe est composée de 8 développeurs dont 1 avec de l'expérience
Kubernetes. Le déploiement se fera sur un cluster de 5 serveurs
on-premise.

Rédigez un tableau comparatif appliqué à ce contexte précis (pas un
tableau générique) et concluez par une recommandation argumentée.

### Correction exercice final {collapsible="true"}

**Tableau comparatif pour le projet Gestion de Stock**

| Critère | Docker Swarm | Kubernetes |
|---------|-------------|------------|
| Nombre de services (5) | Adapté, bien dans la zone de confort | Adapté mais surdimensionné |
| Equipe (8 dev, 1 K8s) | 7 développeurs opérationnels rapidement | Formation nécessaire pour 7 personnes |
| Infrastructure (5 serveurs on-premise) | Installation en quelques minutes | Installation complexe (kubeadm) + maintenance control plane |
| Scalabilité (15 boutiques) | Suffisante pour la charge prévisible | HPA utile si forte croissance future |
| Sécurité | Secrets intégrés, suffisant pour le besoin | RBAC et NetworkPolicies plus fines |
| Maintenance | Faible, intégrée à Docker | Mises à jour du control plane à planifier |
| Evolution future | Migration vers K8s possible si nécessaire | Prêt pour la croissance |

**Recommandation** : Pour ce projet, Docker Swarm est le choix le
plus pragmatique. L'application compte 5 services (bien en dessous
du seuil où Kubernetes se justifie), l'infrastructure est modeste
(5 serveurs on-premise), et 7 développeurs sur 8 n'ont pas
d'expérience Kubernetes. Le coût d'apprentissage et de maintenance
de Kubernetes serait disproportionné par rapport aux bénéfices.

Cependant, il est recommandé de concevoir l'application de manière
portable (images Docker standardisées, configuration externalisée)
pour faciliter une éventuelle migration vers Kubernetes si
l'entreprise grandit significativement.

## Conclusion de la partie

Vous disposez maintenant d'une vue d'ensemble des orchestrateurs
disponibles sur le marché. Vous savez que Docker Swarm mise sur la
simplicité et l'intégration native avec Docker, que Kubernetes offre
un écosystème riche au prix d'une complexité plus élevée, et que
d'autres acteurs comme Nomad, ECS et OpenShift occupent des niches
spécifiques. Surtout, vous avez acquis une grille de critères
concrets — complexité du projet, compétences de l'équipe, budget et
cloud cible — pour recommander le bon outil dans un contexte
professionnel. Dans la partie suivante, nous verrons comment cette
formation est organisée pour vous rendre opérationnel sur les deux
orchestrateurs principaux.
