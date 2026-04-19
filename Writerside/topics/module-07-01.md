# Pourquoi Kubernetes

## Introduction

Avant de plonger dans les détails techniques de Kubernetes, prenons
un moment pour comprendre d'où il vient et pourquoi il existe.
Chaque technologie naît pour résoudre un problème concret. Pour
Kubernetes, ce problème est né dans les couloirs de Google, où des
milliers d'ingénieurs devaient déployer et gérer des milliards de
conteneurs chaque semaine.

Imaginez une entreprise de livraison qui commence avec trois
camionnettes. Le gérant connaît chaque véhicule, chaque chauffeur,
chaque tournée. Tout se gère "à la main". Mais quand la flotte
passe à trois mille véhicules répartis dans vingt villes, il faut
un système de gestion centralisé, des règles automatiques
d'affectation et une supervision en temps réel. Kubernetes est ce
système de gestion pour vos conteneurs.

Comprendre cette histoire et ce positionnement vous aidera à faire
des choix technologiques éclairés dans votre carrière de
développeur.

### De Borg à Kubernetes : une histoire d'échelle

Comment Google a-t-il réussi à faire tourner des services utilisés
par des milliards de personnes — Gmail, YouTube, Google Search —
avec une fiabilité remarquable ? La réponse tient en un mot : Borg.

Borg est le système interne de gestion de clusters que Google
utilise depuis le début des années 2000. Il orchestre des centaines
de milliers de jobs sur des dizaines de milliers de machines.
Pendant plus d'une décennie, Borg est resté un secret industriel,
un avantage compétitif majeur.

En 2014, Google décide de partager les leçons apprises avec Borg en
créant un projet open source : Kubernetes (du grec "pilote" ou
"timonier", celui qui dirige le navire). L'idée n'est pas de
reproduire Borg à l'identique, mais de repenser l'orchestration de
conteneurs pour la rendre accessible à tous, en intégrant les
meilleures pratiques accumulées pendant quinze ans.

En 2015, Google fait don de Kubernetes à la Cloud Native Computing
Foundation (CNCF), une fondation sous l'égide de la Linux
Foundation. Ce geste stratégique transforme Kubernetes en un projet
communautaire neutre, auquel contribuent des centaines d'entreprises
: Red Hat, Microsoft, VMware, Amazon, et bien d'autres.

```mermaid
timeline
    title De Borg à Kubernetes
    2003 : Borg en production chez Google
    2013 : Omega (successeur interne de Borg)
    2014 : Création de Kubernetes (open source)
    2015 : Kubernetes v1.0 - Don à la CNCF
    2017 : Adoption massive - tous les clouds proposent K8s
    2018 : Kubernetes devient le standard de facto
    2020+ : Écosystème cloud-native mature
```

Aujourd'hui, Kubernetes (souvent abrégé "K8s" — le "8" représentant
les huit lettres entre le "K" et le "s") est le projet open source
le plus actif après Linux, avec des milliers de contributeurs dans
le monde.

#### Exemple pratique {id="exemple-histoire-k8s"}

Pour mesurer l'ampleur de l'écosystème, considérez les offres
Kubernetes managées proposées par chaque grand fournisseur cloud :

| Fournisseur | Service managé | Année de lancement |
|-------------|---------------|--------------------|
| Google      | GKE           | 2015               |
| Amazon      | EKS           | 2018               |
| Microsoft   | AKS           | 2018               |
| OVHcloud    | OVH Kubernetes| 2019               |
| DigitalOcean| DOKS          | 2018               |

Chaque fournisseur a investi massivement pour proposer sa propre
version managée de Kubernetes. Cette convergence est un signal fort
: quelle que soit votre cible de déploiement, Kubernetes sera
disponible.

### Ce que Kubernetes fait et ne fait pas

Une erreur fréquente chez les développeurs qui découvrent Kubernetes
est de le considérer comme une solution miracle qui fait tout. En
réalité, Kubernetes a un périmètre bien défini. Comprendre ses
limites est aussi important que comprendre ses capacités.

Kubernetes prend en charge l'orchestration des conteneurs au sens
strict : il décide où placer les conteneurs, combien en exécuter,
comment les rendre accessibles sur le réseau, comment les redémarrer
en cas de panne et comment les mettre à jour progressivement.

En revanche, Kubernetes ne fournit pas nativement de pipeline
CI/CD. Il ne construit pas vos images Docker. Il ne propose pas de
registre d'images intégré. Il ne gère pas votre code source. Il ne
fournit pas de solution de logging ou de monitoring clé en main
(même s'il s'intègre parfaitement avec des outils comme Prometheus,
Grafana ou Fluentd).

```mermaid
graph LR
    subgraph "Ce que Kubernetes FAIT"
        A["Orchestration<br/>des conteneurs"]
        B["Scaling<br/>automatique"]
        C["Self-healing<br/>(redémarrage)"]
        D["Service discovery<br/>et load balancing"]
        E["Rolling updates<br/>et rollbacks"]
        F["Gestion du<br/>stockage"]
        G["Gestion de la<br/>configuration"]
    end

    subgraph "Ce que Kubernetes NE FAIT PAS"
        H["Build d'images<br/>Docker"]
        I["CI/CD intégré"]
        J["Registry<br/>d'images"]
        K["Logging/Monitoring<br/>natif"]
        L["Gestion du<br/>code source"]
    end
```

Cette distinction est fondamentale. Kubernetes est une brique — la
brique centrale — d'un écosystème plus large appelé "cloud-native".
C'est vous, en tant que développeur, qui assemblez les outils
complémentaires autour de Kubernetes selon les besoins de votre
projet.

#### Exercice 1

En vous basant sur vos connaissances de Docker Swarm acquises dans
les modules précédents, listez trois fonctionnalités que Swarm
intègre nativement et que Kubernetes délègue à des outils externes.
Pour chaque fonctionnalité, proposez un outil de l'écosystème
Kubernetes qui pourrait la remplacer.

##### Correction exercice 1 {collapsible="true"}

Voici trois fonctionnalités intégrées à Swarm mais déléguées dans
Kubernetes :

1. **Réseau overlay prêt à l'emploi** : Swarm crée automatiquement
   un réseau overlay avec le routage mesh intégré. Kubernetes
   délègue la couche réseau à un plugin CNI (Container Network
   Interface) comme Calico, Flannel ou Cilium. Vous devez
   l'installer séparément après l'initialisation du cluster.

2. **Secrets avec chiffrement TLS automatique** : Swarm chiffre les
   secrets en transit et au repos via le TLS mutuel automatique
   entre les nœuds. Kubernetes stocke les secrets en base64
   (encodés, pas chiffrés) par défaut dans etcd. Pour un
   chiffrement réel, il faut configurer le chiffrement au repos
   d'etcd ou utiliser des outils comme Sealed Secrets ou HashiCorp
   Vault.

3. **Monitoring visuel intégré** : Swarm propose le Visualizer
   (`dockersamples/visualizer`) qui donne une vue immédiate de la
   répartition des tâches. Kubernetes n'a pas d'outil visuel natif ;
   on utilise des solutions comme le Dashboard Kubernetes, Lens, ou
   la stack Prometheus + Grafana.

### Kubernetes face à Swarm : positionnement

Vous connaissez maintenant Docker Swarm en profondeur. Comment se
positionne Kubernetes par rapport à ce que vous avez appris ?

La différence fondamentale tient à la philosophie. Swarm fait le
choix de la simplicité : il est intégré à Docker, s'initialise en
une commande et réutilise les fichiers Compose que vous connaissez
déjà. Kubernetes fait le choix de la flexibilité : chaque composant
est modulaire, remplaçable et extensible.

Cette flexibilité a un coût. La courbe d'apprentissage de
Kubernetes est nettement plus raide que celle de Swarm. Là où Swarm
vous demande de comprendre quelques concepts (manager, worker,
service, stack), Kubernetes introduit une dizaine d'objets
fondamentaux dès le départ, chacun avec son rôle précis.

Mais cette complexité initiale se rentabilise à mesure que les
projets grandissent. Kubernetes offre un contrôle granulaire sur le
réseau (NetworkPolicies), le stockage (StorageClasses, CSI), la
sécurité (RBAC, Pod Security Standards), le scaling (HPA, VPA) et
le déploiement (stratégies canary, blue/green) que Swarm ne propose
tout simplement pas.

Pour un CDA, la question n'est pas "Swarm ou Kubernetes ?" mais
"Quand utiliser l'un ou l'autre ?". La réponse dépend du contexte.

| Critère             | Swarm                  | Kubernetes             |
|---------------------|------------------------|------------------------|
| Équipe              | Petite (1-5 devs)      | Moyenne à grande       |
| Complexité projet   | Modérée                | Élevée                 |
| Temps de mise en place | Quelques minutes    | Quelques heures        |
| Budget ops          | Limité                 | Dédié                  |
| Cloud cible         | On-premise, petit cloud| Multi-cloud, hybride   |
| Besoin de scaling   | Modéré                 | Intensif               |

#### Exercice 2

Vous êtes CDA dans une ESN (Entreprise de Services du Numérique) et
on vous demande de recommander un orchestrateur pour deux projets
distincts. Pour chacun, justifiez votre choix en deux ou trois
phrases.

**Projet A** : Une application interne de gestion de tickets pour
une PME de 30 personnes. Stack : React + Express + MongoDB. Équipe
de 2 développeurs. Hébergement sur un serveur dédié.

**Projet B** : Une plateforme e-commerce multi-tenant pour un
groupe de distribution. Stack : micro-services (12 services), déployée
sur AWS et Azure pour la redondance géographique. Équipe de 15
développeurs, dont 2 DevOps.

##### Correction exercice 2 {collapsible="true"}

**Projet A — Docker Swarm recommandé**

Pour une application interne simple avec une petite équipe et un
seul serveur dédié, Swarm est le choix le plus pertinent. La mise
en place est rapide (quelques minutes), la courbe d'apprentissage
est compatible avec une équipe de 2 développeurs sans profil DevOps
dédié, et les fonctionnalités de Swarm (services, rolling updates,
secrets) couvrent largement les besoins d'une application de
gestion de tickets.

**Projet B — Kubernetes recommandé**

Une plateforme e-commerce multi-tenant avec 12 micro-services
déployée en multi-cloud nécessite Kubernetes. Le multi-cloud
(AWS + Azure) est géré nativement par les services managés EKS et
AKS. L'écosystème Kubernetes (RBAC pour la gestion multi-tenant,
HPA pour le scaling des pics de charge, NetworkPolicies pour
l'isolation entre tenants, Helm pour standardiser les déploiements)
répond précisément aux besoins de ce type de projet. L'équipe de 15
personnes avec 2 DevOps dédiés a la capacité d'absorber la
complexité de Kubernetes.

## Conclusion de la partie

Kubernetes n'est pas apparu par hasard. Il est le fruit de quinze
ans d'expérience de Google dans la gestion de conteneurs à très
grande échelle. Porté par la CNCF et adopté par l'ensemble de
l'industrie, il est devenu le standard incontournable de
l'orchestration.

Vous avez compris ce que Kubernetes fait (orchestration, scaling,
self-healing, service discovery) et ce qu'il ne fait pas (CI/CD,
build d'images, monitoring natif). Vous savez aussi le situer par
rapport à Docker Swarm : plus complexe, mais bien plus puissant et
flexible pour les projets d'envergure.

Dans la partie suivante, nous allons ouvrir le capot et examiner
l'architecture interne d'un cluster Kubernetes, composant par
composant.
