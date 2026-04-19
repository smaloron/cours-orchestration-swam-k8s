# Présentation de Multipass

## Introduction

Avant de plonger dans les commandes, prenons un moment pour
comprendre ce qu'est réellement Multipass et pourquoi il s'impose
comme l'outil idéal dans notre contexte de formation.

Imaginez que vous soyez chef cuisinier et que vous deviez tester une
nouvelle recette. Vous n'allez pas louer un restaurant entier pour
cela — vous utilisez votre cuisine personnelle, avec juste le
matériel nécessaire. Multipass fonctionne sur le même principe :
il vous donne accès à des machines virtuelles Ubuntu minimales, prêtes
en quelques secondes, sans le poids ni la complexité d'une
infrastructure de virtualisation complète. C'est votre cuisine
d'essai pour l'orchestration de conteneurs.

### Qu'est-ce que Multipass ?

Avez-vous déjà été frustré par le temps nécessaire pour installer une
VM avec VirtualBox ? Télécharger l'ISO, créer la machine, suivre
l'assistant d'installation, configurer le réseau... Multipass élimine
toute cette friction.

Multipass est un outil développé par Canonical (l'éditeur d'Ubuntu)
qui permet de créer des machines virtuelles Ubuntu en une seule
commande. Chaque VM est une instance légère d'Ubuntu Server, lancée
à partir d'images cloud optimisées. Le terme "multipass" fait
référence à l'idée d'un laissez-passer universel : une commande, et
vous accédez instantanément à un environnement Ubuntu complet.

Concrètement, quand vous tapez `multipass launch`, voici ce qui se
passe en coulisses :

1. Multipass télécharge (ou réutilise depuis le cache) une image
   cloud Ubuntu
2. Il crée une VM via l'hyperviseur natif de votre système
3. Il configure automatiquement le réseau, le SSH et un utilisateur
   `ubuntu`
4. En moins de 30 secondes, votre VM est prête

```text
Poste de développeur
┌──────────────────────────────────────────┐
│                                          │
│   multipass launch --name manager1       │
│              │                           │
│              ▼                           │
│   ┌─────────────────────┐               │
│   │    Image Ubuntu      │               │
│   │    (cache local)     │               │
│   └─────────┬───────────┘               │
│             │                            │
│             ▼                            │
│   ┌─────────────────────┐               │
│   │   Hyperviseur natif  │               │
│   │  (Hyper-V / QEMU /   │               │
│   │   HyperKit)          │               │
│   └─────────┬───────────┘               │
│             │                            │
│             ▼                            │
│   ┌─────────────────────┐               │
│   │   VM "manager1"      │               │
│   │   Ubuntu Server      │               │
│   │   IP: 192.168.x.x    │               │
│   │   User: ubuntu        │               │
│   └─────────────────────┘               │
│                                          │
└──────────────────────────────────────────┘
```

Les caractéristiques principales de Multipass sont les suivantes :

- **Instantanéité** : une VM se crée en 20 à 40 secondes selon
  votre machine
- **Légèreté** : chaque instance consomme un minimum de ressources
  grâce aux images cloud optimisées
- **Simplicité** : une seule commande pour la plupart des opérations
- **Intégration native** : Multipass utilise l'hyperviseur déjà
  présent sur votre OS, sans couche supplémentaire
- **Automatisation** : support de cloud-init pour préconfigurer
  les VM au lancement

### Multipass vs VirtualBox vs Vagrant

Pourquoi ne pas simplement utiliser VirtualBox ou Vagrant, des outils
que vous connaissez peut-être déjà ? La réponse tient en un mot :
efficacité.

Comparons les trois approches pour créer une VM Ubuntu avec Docker
pré-installé :

| Critère | VirtualBox | Vagrant | Multipass |
|---------|-----------|---------|-----------|
| Temps de création | 15-30 min | 5-10 min | 30-60 sec |
| Configuration requise | Manuelle | Vagrantfile | cloud-init (optionnel) |
| Poids de l'image | 2-4 Go (ISO) | 500 Mo-1 Go (box) | 300-500 Mo (cloud image) |
| Hyperviseur | VirtualBox | VirtualBox/autres | Natif (Hyper-V, QEMU, HyperKit) |
| Complexité réseau | Moyenne | Moyenne | Faible |
| OS supportés | Tous | Tous | Ubuntu uniquement |

La limitation de Multipass est claire : il ne propose que des images
Ubuntu. Mais dans notre formation, c'est exactement ce dont nous
avons besoin. Docker, Kubernetes et la majorité des outils
cloud-native fonctionnent parfaitement sous Ubuntu. Cette
spécialisation est donc un avantage : moins de choix signifie moins
de configuration et moins de problèmes potentiels.

### Architecture technique

Multipass s'appuie sur l'hyperviseur natif de chaque système
d'exploitation pour offrir les meilleures performances possibles
sans installer de logiciel de virtualisation supplémentaire :

- **macOS** : HyperKit (basé sur le framework Hypervisor d'Apple)
  ou QEMU
- **Windows** : Hyper-V (intégré à Windows 10/11 Pro) ou
  VirtualBox en fallback
- **Linux** : QEMU/KVM (virtualisation matérielle via le noyau)

```mermaid
graph TB
    A[Commande multipass] --> B[Démon multipassd]
    B --> C{Système d'exploitation}
    C -->|macOS| D[HyperKit / QEMU]
    C -->|Windows| E[Hyper-V]
    C -->|Linux| F[QEMU / KVM]
    D --> G[VM Ubuntu]
    E --> H[VM Ubuntu]
    F --> I[VM Ubuntu]

    style A fill:#f0f0f0,stroke:#333
    style B fill:#e8e8e8,stroke:#333
    style G fill:#d4edda,stroke:#333
    style H fill:#d4edda,stroke:#333
    style I fill:#d4edda,stroke:#333
```

Cette architecture en deux couches — un démon `multipassd` qui
communique avec l'hyperviseur — explique pourquoi Multipass est si
rapide. Il n'y a pas de couche d'abstraction intermédiaire : les
appels sont directs vers l'hyperviseur du système.

#### Exercice 1

Répondez aux questions suivantes sans consulter le cours :

1. Quel hyperviseur Multipass utilise-t-il sur votre système
   d'exploitation ?
2. Combien de temps faut-il environ pour créer une VM Multipass ?
3. Citez deux avantages de Multipass par rapport à VirtualBox pour
   notre contexte de formation.

##### Correction exercice 1 {collapsible="true"}

1. La réponse dépend de votre OS :
   - **macOS** : HyperKit ou QEMU
   - **Windows** : Hyper-V (Windows Pro requis) ou VirtualBox
   - **Linux** : QEMU/KVM

2. Une VM Multipass se crée en **20 à 60 secondes** environ, selon
   la puissance de la machine et la présence de l'image en cache.

3. Parmi les avantages possibles :
   - **Rapidité de création** : 30 secondes contre 15-30 minutes
   - **Utilisation de l'hyperviseur natif** : pas d'installation
     supplémentaire
   - **Simplicité** : une seule commande suffit
   - **Légèreté** : images cloud optimisées de 300-500 Mo
   - **Support de cloud-init** : automatisation dès la création

## Conclusion de la partie

Multipass est un outil de création de machines virtuelles Ubuntu
conçu pour la rapidité et la simplicité. En s'appuyant sur
l'hyperviseur natif de votre système, il élimine la complexité
habituellement associée à la virtualisation. Dans les parties
suivantes, vous allez passer à la pratique : installation,
manipulation des VM, automatisation avec cloud-init et configuration
réseau. Chaque compétence acquise ici vous servira directement dans
les modules Swarm et Kubernetes qui suivent.
