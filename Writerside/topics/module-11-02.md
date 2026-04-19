# NetworkPolicies

## Introduction

Vous venez de configurer vos Services et votre Ingress. Le trafic
circule, tout fonctionne. Mais avez-vous remarqué un détail
inquiétant ? Par défaut, dans Kubernetes, n'importe quel pod peut
communiquer avec n'importe quel autre pod du cluster. Votre
frontend peut parler directement à la base de données. Un pod de
test oublié dans le namespace `default` peut accéder à vos services
de production.

C'est comme un immeuble de bureaux sans aucun contrôle d'accès :
tout le monde peut entrer dans n'importe quel bureau, accéder à
n'importe quel dossier. Inacceptable dans une entreprise sérieuse,
et tout aussi inacceptable dans un cluster Kubernetes de
production.

Les NetworkPolicies sont le pare-feu de Kubernetes au niveau pod.
Elles vous permettent de définir précisément qui peut parler à qui,
et ainsi d'appliquer le principe du moindre privilège à vos
communications réseau.

### Le comportement par défaut : tout est ouvert

Pourquoi Kubernetes laisse-t-il tout ouvert par défaut ? La raison
est pragmatique : faciliter la mise en route. Mais en production,
ce comportement est un risque de sécurité majeur.

Prenons un exemple concret. Votre application fil rouge comporte
quatre composants : le frontend, l'API, PostgreSQL et Redis. En
l'absence de NetworkPolicies, voici ce qui est possible :

```mermaid
graph TB
    F["Frontend"] <-->|"Autorisé"| A["API"]
    F <-->|"Autorisé !"| PG["PostgreSQL"]
    F <-->|"Autorisé !"| R["Redis"]
    A <-->|"Autorisé"| PG
    A <-->|"Autorisé"| R
    PG <-->|"Autorisé !"| R
    X["Pod quelconque<br/>autre namespace"] <-->|"Autorisé !"| PG

    style F fill:#4a9eff
    style A fill:#4a9eff
    style PG fill:#ff6b6b
    style R fill:#ff6b6b
    style X fill:#ff6b6b
```

Les flèches marquées d'un point d'exclamation représentent des
communications qui ne devraient pas exister. Le frontend n'a aucune
raison de parler directement à PostgreSQL. Un pod d'un autre
namespace ne devrait jamais pouvoir accéder à votre base de données.

Dès qu'une NetworkPolicy est appliquée à un pod (via son
`podSelector`), ce pod passe en mode "deny by default" pour le
trafic concerné (entrant, sortant, ou les deux). Seul le trafic
explicitement autorisé par la politique est alors accepté.

> **Prérequis** : les NetworkPolicies nécessitent un CNI qui les
> supporte. Calico les supporte nativement. Flannel seul ne les
> supporte pas (il faut Flannel + Calico, ou un autre CNI
> compatible).

### Anatomie d'une NetworkPolicy

Comment écrire une règle de pare-feu pour vos pods ? Examinons la
structure d'une NetworkPolicy en la construisant étape par étape.

Une NetworkPolicy s'applique à un ensemble de pods (défini par
`podSelector`) et contrôle le trafic entrant (`ingress`), sortant
(`egress`), ou les deux.

Voici la structure générale :

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: nom-de-la-politique
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: cible
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: source-autorisee
      ports:
        - port: 5432
          protocol: TCP
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: destination-autorisee
      ports:
        - port: 80
          protocol: TCP
```

Détaillons chaque section :

- `podSelector` : cible les pods auxquels s'applique la politique.
  Un sélecteur vide (`{}`) cible tous les pods du namespace.
- `policyTypes` : indique si la politique contrôle le trafic
  entrant (`Ingress`), sortant (`Egress`), ou les deux.
- `ingress.from` : définit les sources autorisées à envoyer du
  trafic vers les pods ciblés.
- `egress.to` : définit les destinations autorisées pour le trafic
  sortant des pods ciblés.
- `ports` : restreint les ports et protocoles autorisés.

Les sélecteurs dans `from` et `to` peuvent être de trois types, et
c'est une subtilité importante :

```yaml
# Sélectionner des pods dans le même namespace
- podSelector:
    matchLabels:
      app: api

# Sélectionner tous les pods d'un namespace
- namespaceSelector:
    matchLabels:
      env: production

# Sélectionner une plage IP externe
- ipBlock:
    cidr: 10.0.0.0/24
    except:
      - 10.0.0.5/32
```

> **Attention** : la combinaison de `podSelector` et
> `namespaceSelector` dans un même élément `from` crée un ET
> logique (pods correspondants ET dans le namespace correspondant).
> Placés dans des éléments séparés, c'est un OU logique.

#### Exemple pratique {id="exemple-pratique-deny-all"}

La première bonne pratique est de commencer par tout bloquer dans
un namespace, puis d'ouvrir uniquement ce qui est nécessaire.
Voici une politique "deny all" pour le trafic entrant :

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

Appliquons-la et vérifions :

```bash
kubectl apply -f deny-all-ingress.yaml

# Tester depuis un pod de test
kubectl run test-pod --rm -it \
  --image=busybox \
  --restart=Never \
  -- wget -qO- --timeout=3 \
  http://api.production.svc.cluster.local
```

Le `wget` devrait échouer avec un timeout, confirmant que tout le
trafic entrant est bloqué dans le namespace `production`.

#### Exercice 1

Écrivez une NetworkPolicy nommée `allow-api-to-postgres` qui
autorise uniquement les pods portant le label `app: api` à
communiquer avec les pods portant le label `app: postgres` sur le
port 5432. Cette politique doit s'appliquer dans le namespace
`production`.

##### Correction exercice 1 {collapsible="true"}

La politique cible les pods PostgreSQL (via `podSelector`) et
autorise le trafic entrant uniquement depuis les pods API.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-postgres
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - port: 5432
          protocol: TCP
```

Points clés de cette correction :

1. Le `podSelector` au niveau `spec` cible les pods PostgreSQL,
   c'est-à-dire les pods sur lesquels la règle s'applique.
2. Le `from.podSelector` dans `ingress` spécifie que seuls les pods
   avec `app: api` sont autorisés à envoyer du trafic entrant.
3. Le port 5432 est le seul port ouvert : même depuis l'API, aucun
   autre port de PostgreSQL n'est accessible.

### Stratégies de sécurisation réseau

Comment organiser ses NetworkPolicies de manière cohérente et
maintenable ? Voici une approche recommandée en trois étapes,
suivie dans la plupart des entreprises utilisant Kubernetes en
production.

**Étape 1 — Deny all par défaut**

Commencez par bloquer tout le trafic entrant et sortant dans votre
namespace applicatif :

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

**Étape 2 — Autoriser le DNS**

Sans accès DNS, vos pods ne peuvent plus résoudre les noms de
services. Autorisez le trafic sortant vers le DNS du cluster :

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector: {}
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
```

**Étape 3 — Ouvrir les flux légitimes**

Autorisez chaque communication nécessaire avec une politique
dédiée. Pour l'application fil rouge, cela donnerait :

```mermaid
graph TB
    IC["Ingress Controller"] -->|"port 80"| F["Frontend"]
    IC -->|"port 3000"| A["API"]
    A -->|"port 5432"| PG["PostgreSQL"]
    A -->|"port 6379"| R["Redis"]

    style IC fill:#ffd700
    style F fill:#4a9eff
    style A fill:#4a9eff
    style PG fill:#50c878
    style R fill:#50c878
```

Chaque flèche correspond à une NetworkPolicy spécifique qui
autorise ce flux et uniquement ce flux.

#### Exercice 2

En partant d'une politique "deny all" déjà en place dans le
namespace `production`, écrivez la NetworkPolicy qui autorise
l'API (`app: api`) à communiquer avec Redis (`app: redis`) sur le
port 6379 uniquement.

##### Correction exercice 2 {collapsible="true"}

Deux politiques sont nécessaires : une pour autoriser le trafic
entrant sur Redis depuis l'API, et une pour autoriser le trafic
sortant de l'API vers Redis (puisque le "deny all" bloque aussi
le trafic sortant).

```yaml
# Autoriser l'entrée sur Redis depuis l'API
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-redis-ingress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: redis
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - port: 6379
          protocol: TCP
---
# Autoriser la sortie de l'API vers Redis
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-redis-egress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: redis
      ports:
        - port: 6379
          protocol: TCP
```

Quand on a un "deny all" sur Ingress ET Egress, il faut bien
penser aux deux sens de la communication. C'est une erreur
fréquente d'oublier la politique Egress et de ne pas comprendre
pourquoi la connexion échoue malgré l'Ingress autorisé.

## Exercice final

Vous êtes responsable de la sécurité réseau du namespace
`production` qui contient l'application fil rouge : `front`,
`api`, `postgres` et `redis`. L'Ingress Controller se trouve dans
le namespace `ingress-nginx`.

Rédigez l'ensemble complet des NetworkPolicies pour sécuriser le
namespace en appliquant le principe du moindre privilège :

1. Bloquez tout le trafic par défaut (Ingress et Egress)
2. Autorisez la résolution DNS pour tous les pods
3. Autorisez l'Ingress Controller à accéder au frontend (port 80)
   et à l'API (port 3000)
4. Autorisez le frontend à envoyer des requêtes à l'API (port 3000)
5. Autorisez l'API à accéder à PostgreSQL (port 5432) et Redis
   (port 6379)
6. Aucune autre communication ne doit être possible

### Correction exercice final {collapsible="true"}

Cet exercice nécessite un ensemble cohérent de politiques qui
couvrent à la fois les flux Ingress et Egress pour chaque
communication légitime.

```yaml
# 1. Deny all par défaut
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# 2. Autoriser le DNS pour tous les pods
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector: {}
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
---
# 3a. Ingress Controller vers frontend
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-front
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: front
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - port: 80
          protocol: TCP
---
# 3b. Ingress Controller vers API
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-api
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
        - podSelector:
            matchLabels:
              app: front
      ports:
        - port: 3000
          protocol: TCP
---
# 4. Frontend vers API (egress du front)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-front-to-api
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: front
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - port: 3000
          protocol: TCP
---
# 5a. API vers PostgreSQL
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-postgres
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - port: 5432
          protocol: TCP
---
# 5b. API vers Redis
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-redis
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: redis
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - port: 6379
          protocol: TCP
---
# 5c. Egress de l'API vers BDD et cache
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-egress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - port: 5432
          protocol: TCP
    - to:
        - podSelector:
            matchLabels:
              app: redis
      ports:
        - port: 6379
          protocol: TCP
```

> **Point important** : le `namespaceSelector` avec le label
> `kubernetes.io/metadata.name` permet de cibler un namespace par
> son nom. Ce label est automatiquement ajouté par Kubernetes
> depuis la version 1.21.

Pour vérifier que tout fonctionne, testez les flux autorisés et
les flux bloqués :

```bash
# Doit fonctionner : depuis un pod API
kubectl exec -it deploy/api -n production \
  -- wget -qO- --timeout=3 postgres:5432

# Doit échouer : depuis le frontend
kubectl exec -it deploy/front -n production \
  -- wget -qO- --timeout=3 postgres:5432
```

## Conclusion de la partie

Les NetworkPolicies transforment votre cluster d'un réseau
"tout ouvert" en un environnement segmenté et sécurisé. La
stratégie recommandée est simple : bloquer tout par défaut, puis
ouvrir chirurgicalement chaque flux légitime. Cette approche, dite
du "moindre privilège", est exigée par les standards de sécurité
professionnels et constitue un point de contrôle systématique lors
des audits.
