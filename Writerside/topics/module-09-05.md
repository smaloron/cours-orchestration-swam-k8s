# Comparaison Docker Desktop vs cluster kubeadm

## Introduction

Vous disposez maintenant de deux clusters Kubernetes fonctionnels :
celui intégré à Docker Desktop (mono-noeud, activé en un clic) et
celui construit avec kubeadm sur Multipass (multi-noeuds, assemblé
manuellement). C'est un peu comme posséder à la fois un vélo et
une voiture : les deux vous emmènent à destination, mais chacun
est adapté à un usage différent. Le vélo est rapide à sortir pour
un trajet court en ville ; la voiture est indispensable pour un
long voyage avec des passagers. Comprendre quand utiliser l'un ou
l'autre est une compétence clé pour un développeur travaillant
avec Kubernetes au quotidien.

### Ce qui change entre mono-noeud et multi-noeuds

Avez-vous déjà joué à un jeu de société seul, en tenant toutes
les mains de cartes vous-même ? Vous pouvez tester les règles et
comprendre la mécanique, mais certaines dynamiques n'apparaissent
qu'avec plusieurs joueurs : les alliances, les stratégies de
blocage, la compétition pour les ressources. De la même manière,
un cluster mono-noeud vous permet de comprendre les concepts de
Kubernetes, mais certains comportements fondamentaux ne se
manifestent que sur un cluster multi-noeuds.

**Le scheduling** est la première différence majeure. Sur Docker
Desktop, le scheduler n'a pas de choix : tous les pods atterrissent
sur le même et unique noeud. Sur votre cluster Multipass, le
scheduler répartit les pods selon des critères de ressources
disponibles, de contraintes de placement et d'affinité.

```bash
# Sur Docker Desktop : tous les pods
# sur le même noeud
kubectl get pods -o wide
# NODE = docker-desktop pour tous les pods

# Sur Multipass : répartition entre workers
kubectl get pods -o wide
# NODE = worker-1 ou worker-2
```

**L'affinité et l'anti-affinité** ne prennent sens que sur un
cluster multi-noeuds. Vous pouvez demander que deux pods tournent
toujours sur le même noeud (affinité) ou qu'ils soient toujours
sur des noeuds différents (anti-affinité). Sur Docker Desktop,
ces règles sont ignorées puisqu'il n'y a qu'un seul noeud.

**La tolérance aux pannes** est la différence la plus critique.
Sur un cluster mono-noeud, la perte du noeud signifie la perte
de tout le cluster. Sur un cluster multi-noeuds, si un worker
tombe, le scheduler redéploie automatiquement les pods sur les
workers restants.

```mermaid
flowchart LR
    subgraph DD["Docker Desktop (mono-noeud)"]
        N1["Noeud unique"]
        N1 --> P1["Pod A"]
        N1 --> P2["Pod B"]
        N1 --> P3["Pod C"]
    end

    subgraph MP["Multipass (multi-noeuds)"]
        CP["Control Plane"]
        W1["Worker 1"]
        W2["Worker 2"]

        CP -.->|schedule| W1
        CP -.->|schedule| W2
        W1 --> P4["Pod A"]
        W1 --> P5["Pod B"]
        W2 --> P6["Pod C"]
    end

    style DD fill:#fff3cd,stroke:#ffc107
    style MP fill:#d4edda,stroke:#28a745
```

**Les taints et tolerations** sont également invisibles sur
Docker Desktop. Sur votre cluster Multipass, le control plane
porte un taint `NoSchedule` qui empêche les pods applicatifs
d'y être planifiés. Ce mécanisme est fondamental en production
pour protéger les composants critiques.

**Le réseau inter-noeuds** est la dernière différence notable.
Sur Docker Desktop, tout le trafic réseau reste local. Sur un
cluster multi-noeuds, le plugin CNI (Calico) crée des tunnels
réseau entre les noeuds pour acheminer le trafic pod-à-pod.
Cela introduit une latence réseau réaliste et des problématiques
de connectivité que vous ne rencontrerez jamais sur un cluster
mono-noeud.

### Quand utiliser chaque cluster

Le choix entre Docker Desktop et un cluster kubeadm dépend de
votre activité du moment. Voici un guide pratique pour vous aider
à décider :

**Utilisez Docker Desktop** pour le développement quotidien de
vos manifestes YAML et de vos charts Helm. Le cluster démarre
instantanément, consomme peu de ressources et vous permet
d'itérer rapidement. C'est également le bon choix pour tester
rapidement une image Docker dans un contexte Kubernetes ou pour
suivre un tutoriel.

**Utilisez le cluster Multipass** lorsque vous devez tester la
répartition des pods, la tolérance aux pannes, les
NetworkPolicies (qui nécessitent un CNI comme Calico), les
stratégies de déploiement canary ou blue/green impliquant
plusieurs noeuds, ou le scaling horizontal avec HPA. C'est
également le bon choix pour préparer une démonstration client
ou valider une architecture avant le passage en production.

| Activité | Docker Desktop | Multipass |
|----------|:-:|:-:|
| Écriture de manifestes YAML | Recommandé | Possible |
| Test rapide d'une image | Recommandé | Surdimensionné |
| Test de scaling/répartition | Limité | Recommandé |
| Simulation de panne | Impossible | Recommandé |
| NetworkPolicies | Limité | Recommandé |
| Démo client | Limité | Recommandé |
| CI/CD local | Recommandé | Possible |
| Préparation CKA/CKAD | Insuffisant | Recommandé |

### Basculer entre les contextes

La commande `kubectl config use-context` est votre outil pour
passer d'un cluster à l'autre sans effort. Un contexte associe
un cluster, un utilisateur et un namespace par défaut.

```bash
# Lister tous les contextes disponibles
kubectl config get-contexts

# Exemple de sortie :
# CURRENT  NAME                          CLUSTER
# *        kubernetes-admin@kubernetes   kubernetes
#          docker-desktop                docker-desktop

# Basculer vers Docker Desktop
kubectl config use-context docker-desktop

# Vérifier
kubectl get nodes
# NAME             STATUS   ROLES
# docker-desktop   Ready    control-plane

# Revenir au cluster Multipass
kubectl config use-context \
  kubernetes-admin@kubernetes

# Vérifier
kubectl get nodes
# NAME            STATUS   ROLES
# control-plane   Ready    control-plane
# worker-1        Ready    worker
# worker-2        Ready    worker
```

Pour simplifier ces bascules fréquentes, l'outil `kubectx` est
très pratique :

```bash
# Avec kubectx (si installé)
kubectx docker-desktop
kubectx kubernetes-admin@kubernetes

# Lister les contextes
kubectx
```

```mermaid
flowchart TD
    DEV["Développeur"]
    KC["kubectl config<br/>use-context"]

    DEV --> KC
    KC -->|docker-desktop| DD["Cluster Docker Desktop<br/>Mono-noeud, rapide"]
    KC -->|kubernetes-admin@kubernetes| MP["Cluster Multipass<br/>Multi-noeuds, réaliste"]

    DD -->|Développement| CODE["Itération rapide<br/>sur les manifestes"]
    MP -->|Validation| TEST["Tests de scaling,<br/>pannes, réseau"]

    style DD fill:#fff3cd,stroke:#ffc107
    style MP fill:#d4edda,stroke:#28a745
```

<tip>
Attention à ne pas déployer des ressources sur le mauvais
cluster par inadvertance. Vérifiez toujours votre contexte actif
avec <code>kubectl config current-context</code> avant
d'exécuter des commandes destructives comme
<code>kubectl delete</code>.
</tip>

#### Exercice 1

Vous travaillez sur un projet qui utilise une base de données
PostgreSQL avec un PersistentVolumeClaim. Vous développez les
manifestes sur Docker Desktop le matin, puis vous les testez sur
le cluster Multipass l'après-midi. Identifiez au moins deux
différences de comportement que vous pourriez observer entre les
deux clusters pour ce cas d'usage.

##### Correction exercice 1 {collapsible="true"}

Voici les principales différences de comportement :

**Différence 1 : le provisionnement des volumes.** Sur Docker
Desktop, un StorageClass par défaut (`hostpath`) provisionne
automatiquement les PersistentVolumes sur le disque local. Sur
le cluster Multipass, il n'y a pas de StorageClass par défaut
configuré : vous devez soit créer manuellement les PV, soit
installer un provisioner (comme NFS). Si vous appliquez le même
PVC sur les deux clusters, il sera automatiquement satisfait sur
Docker Desktop mais restera en `Pending` sur Multipass sans
configuration supplémentaire.

**Différence 2 : la persistance en cas de panne.** Sur Docker
Desktop, si le pod PostgreSQL est redémarré, il sera toujours
replanifié sur le même noeud et retrouvera ses données (stockées
localement). Sur Multipass, si le worker hébergeant PostgreSQL
tombe en panne, le pod sera replanifié sur un autre worker mais
les données resteront sur le volume du premier worker. Sans
stockage distribué (NFS, Ceph), les données seront perdues pour
le pod replanifié.

**Différence 3 : les performances réseau.** Sur Docker Desktop,
la communication entre l'API et PostgreSQL passe par le réseau
local (loopback). Sur Multipass, si les deux pods sont sur des
noeuds différents, le trafic traverse le réseau overlay de
Calico, avec une latence réseau plus réaliste.

## Exercice final

Rédigez un tableau comparatif détaillé entre Docker Desktop et
un cluster kubeadm à destination de votre équipe de
développement. Le tableau doit couvrir au moins huit critères
pertinents pour un développeur (temps de mise en place,
ressources consommées, fonctionnalités réseau, stockage,
tolérance aux pannes, facilité de mise à jour, cas d'usage
recommandés, limites). Accompagnez le tableau d'un script qui
affiche automatiquement le contexte Kubernetes actif dans le
prompt de votre terminal (bash ou zsh) pour éviter les erreurs
de déploiement sur le mauvais cluster.

### Correction exercice final {collapsible="true"}

Voici le tableau comparatif :

| Critère | Docker Desktop | kubeadm + Multipass |
|---------|---------------|---------------------|
| Temps de mise en place | 2 minutes | 30-45 minutes |
| RAM consommée | ~1 Go | ~6 Go (3 VM x 2 Go) |
| Nombre de noeuds | 1 | 3+ (configurable) |
| CNI | Réseau interne | Calico/Flannel |
| NetworkPolicies | Partiel | Complet (Calico) |
| StorageClass | hostpath auto | Manuel ou NFS |
| Tolérance aux pannes | Aucune | Oui |
| Scheduling réaliste | Non | Oui |
| Mise à jour K8s | Via Docker Desktop | kubeadm upgrade |
| Cas d'usage | Dev quotidien | Validation, test |
| Limite principale | Mono-noeud | Ressources hôte |

Voici le script pour afficher le contexte dans le prompt :

```bash
# Ajouter dans ~/.bashrc ou ~/.zshrc

# Fonction pour afficher le contexte K8s
kube_context() {
  local ctx
  ctx=$(kubectl config current-context \
    2>/dev/null)
  if [ -n "$ctx" ]; then
    # Raccourcir le nom du contexte
    case "$ctx" in
      docker-desktop)
        echo "[k8s:desktop]"
        ;;
      kubernetes-admin@kubernetes)
        echo "[k8s:multipass]"
        ;;
      *)
        echo "[k8s:$ctx]"
        ;;
    esac
  fi
}

# Pour bash
export PS1='\[\e[36m\]$(kube_context)\[\e[0m\] \
\u@\h:\w\$ '

# Pour zsh (décommenter si applicable)
# PROMPT='%F{cyan}$(kube_context)%f %n@%m:%~%# '
```

Après avoir ajouté ce script et rechargé votre terminal
(`source ~/.bashrc`), votre prompt affichera en permanence le
cluster Kubernetes actif, par exemple :
`[k8s:multipass] user@machine:~$`. Cela réduit considérablement
le risque de déployer accidentellement des ressources sur le
mauvais cluster.

## Conclusion de la partie

Vous savez maintenant distinguer les cas d'usage respectifs de
Docker Desktop et d'un cluster kubeadm multi-noeuds. Le premier
est votre compagnon de développement quotidien, rapide et léger.
Le second est votre environnement de validation, réaliste et
complet. La maîtrise de la bascule entre contextes via
`kubectl config use-context` vous permet de tirer parti des deux
environnements de manière fluide et sans risque de confusion.
