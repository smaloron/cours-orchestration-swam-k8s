# Conclusion

Ce module vous a guidé à travers les trois piliers indispensables
pour passer d'un déploiement Kubernetes fonctionnel à un
déploiement prêt pour la production : le réseau avancé avec
Ingress et NetworkPolicies, le stockage persistant avec PV, PVC
et StorageClass, et la gestion externalisée de la configuration
avec ConfigMaps et Secrets.

Dans la partie réseau avancé, vous avez appris à exposer vos
applications derrière un point d'entrée HTTP unifié grâce à
l'Ingress Controller NGINX, en routant le trafic par chemin ou
par nom d'hôte. Vous maîtrisez les différents types de Services
(ClusterIP, NodePort, LoadBalancer, ExternalName) et savez choisir
le bon selon le contexte.

La partie NetworkPolicies vous a permis de sécuriser les
communications inter-pods en appliquant le principe du moindre
privilège : bloquer tout par défaut, puis ouvrir chirurgicalement
chaque flux légitime. C'est une compétence directement évaluée
lors des audits de sécurité.

Avec le stockage persistant, vous savez garantir la survie des
données au-delà du cycle de vie des pods grâce au couple PV/PVC
et au provisionnement dynamique via StorageClass. L'installation
de NFS sur votre cluster Multipass vous a donné une base concrète
pour expérimenter.

Enfin, la partie ConfigMaps et Secrets vous a enseigné à
externaliser toute la configuration applicative, séparant
clairement les données non sensibles des données confidentielles,
conformément aux bonnes pratiques cloud-native.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel type de Service Kubernetes est accessible
uniquement depuis l'intérieur du cluster ?

A. NodePort
B. LoadBalancer
C. ClusterIP
D. ExternalName

**Question 2** : Que se passe-t-il quand on applique une
NetworkPolicy avec un `podSelector` vide (`{}`) et uniquement
`policyTypes: [Ingress]` dans un namespace ?

A. Tout le trafic entrant et sortant est bloqué
B. Tout le trafic entrant est bloqué pour tous les pods du
   namespace
C. Rien ne change, la politique est invalide
D. Seul le trafic sortant est bloqué

**Question 3** : Quel mode d'accès PersistentVolume permet à
plusieurs nœuds de lire et écrire simultanément ?

A. ReadWriteOnce
B. ReadOnlyMany
C. ReadWriteMany
D. ReadWriteSingle

**Question 4** : Quelle est la différence fondamentale entre un
ConfigMap et un Secret dans Kubernetes ?

A. Les Secrets sont chiffrés par défaut, pas les ConfigMaps
B. Les Secrets sont montés en tmpfs et peuvent être soumis à des
   politiques RBAC distinctes
C. Les ConfigMaps ne peuvent contenir que des paires clé-valeur
D. Les Secrets sont stockés dans des PersistentVolumes dédiés

**Question 5** : Dans un manifeste Ingress, à quoi sert
l'annotation `nginx.ingress.kubernetes.io/rewrite-target: /` ?

A. Elle redirige tout le trafic vers la racine du cluster
B. Elle réécrit l'URL avant de la transmettre au service backend
C. Elle force l'utilisation de HTTPS
D. Elle définit le chemin par défaut pour les erreurs 404

### Questions ouvertes

**Question 1** : Expliquez pourquoi il est nécessaire d'autoriser
le trafic DNS (port 53) dans une politique "deny all" Egress, et
décrivez les conséquences si cette autorisation est oubliée.

**Question 2** : Un développeur stocke le mot de passe de la base
de données directement dans le manifeste YAML du Deployment, en
tant que variable d'environnement en clair. Quels risques cela
pose-t-il et quelle solution recommanderiez-vous ?

**Question 3** : Vous devez déployer une application avec 5
réplicas qui partagent un même répertoire de fichiers uploadés.
Expliquez quel type de stockage et quel mode d'accès vous
choisiriez, et pourquoi.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

ClusterIP est le type de Service par défaut. Il attribue une
adresse IP virtuelle accessible uniquement depuis l'intérieur du
cluster. NodePort et LoadBalancer exposent le service à
l'extérieur. ExternalName crée un alias DNS vers un service
externe.

#### Réponse 2 : **B**

Un `podSelector` vide cible tous les pods du namespace. Avec
uniquement `Ingress` dans `policyTypes`, seul le trafic entrant
est affecté : il est bloqué par défaut puisqu'aucune règle
`ingress` n'est définie. Le trafic sortant n'est pas impacté car
`Egress` n'est pas listé dans `policyTypes`.

#### Réponse 3 : **C**

ReadWriteMany (RWX) permet à plusieurs nœuds de monter le volume
en lecture/écriture simultanément. ReadWriteOnce limite l'accès à
un seul nœud. ReadOnlyMany permet la lecture depuis plusieurs
nœuds mais pas l'écriture. ReadWriteSingle n'existe pas.

#### Réponse 4 : **B**

Les Secrets ne sont pas chiffrés par défaut (ils sont encodés en
base64, ce qui n'est pas du chiffrement). Leur avantage réside
dans le montage en mémoire (tmpfs), la possibilité de politiques
RBAC distinctes, et la compatibilité avec les outils de chiffrement
de l'écosystème. Les ConfigMaps peuvent aussi contenir des fichiers
entiers, pas uniquement des paires clé-valeur.

#### Réponse 5 : **B**

L'annotation `rewrite-target` modifie l'URL de la requête avant
de la transmettre au service backend. Par exemple, une requête
vers `/api/users` sera réécrite en `/users` avant d'atteindre le
service API. Sans cette annotation, le service backend recevrait
le chemin complet `/api/users`, ce qui pourrait ne pas correspondre
à ses routes.

### Réponses aux questions ouvertes

#### Réponse 1

Sans autorisation DNS, les pods ne peuvent plus résoudre les noms
de services en adresses IP. Or, dans Kubernetes, la communication
inter-services repose sur la résolution DNS interne : quand un pod
veut contacter le service `postgres`, il interroge CoreDNS pour
obtenir l'adresse IP du ClusterIP correspondant. Si le trafic
sortant vers le port 53 est bloqué, cette résolution échoue et
toutes les communications utilisant des noms de services cessent
de fonctionner, même si les NetworkPolicies autorisent
explicitement le trafic entre les pods concernés. Il faut autoriser
le port 53 en UDP et TCP vers tous les namespaces, car CoreDNS
se trouve dans le namespace `kube-system`.

#### Réponse 2

Stocker un mot de passe en clair dans un manifeste YAML présente
plusieurs risques. Si le manifeste est versionné dans Git, le mot
de passe est accessible à toute personne ayant accès au dépôt,
même si le dépôt est privé. Le mot de passe apparaît en clair dans
l'historique Git, ce qui rend sa rotation inefficace. Toute
personne pouvant lire les Deployments du cluster voit le mot de
passe via `kubectl describe`.

La solution recommandée est d'utiliser un Secret Kubernetes
référencé via `secretKeyRef` ou `secretRef` dans le Deployment.
Pour un environnement de production, l'utilisation de Sealed
Secrets ou d'un External Secrets Operator connecté à un
gestionnaire de secrets externe (Vault, AWS Secrets Manager)
ajoute une couche de protection supplémentaire.

#### Réponse 3

Pour 5 réplicas partageant un répertoire de fichiers, il faut un
stockage avec le mode d'accès ReadWriteMany (RWX), car les 5 pods
peuvent se trouver sur des nœuds différents et doivent tous
pouvoir lire et écrire dans le même répertoire. Un système de
fichiers réseau comme NFS est le choix le plus courant pour ce cas
d'usage. ReadWriteOnce ne conviendrait pas car il limite l'accès
en écriture à un seul nœud, ce qui bloquerait les réplicas
déployés sur d'autres nœuds.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-uploads
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
  storageClassName: nfs-storage
```

## Conclusion du module

### Ce que vous avez appris

Au fil de ce module, vous avez acquis les compétences essentielles
pour déployer des applications Kubernetes en conditions proches de
la production. Vous savez configurer le réseau avancé avec Ingress
pour exposer vos applications via des URLs lisibles et des règles
de routage HTTP. Vous maîtrisez les NetworkPolicies pour sécuriser
les communications entre vos pods selon le principe du moindre
privilège. Vous êtes capable de mettre en place du stockage
persistant avec PV, PVC et NFS pour garantir la survie des données.
Et vous savez externaliser la configuration applicative dans des
ConfigMaps et Secrets pour séparer le code de sa configuration.

Ces quatre compétences répondent directement aux objectifs
annoncés en début de module. La partie réseau avancé vous a donné
les outils pour l'exposition HTTP via Ingress (objectif 1). Les
NetworkPolicies ont couvert l'isolation et la sécurisation réseau
(objectif 2). Le stockage persistant avec PV/PVC et StorageClass
garantit la survie des données (objectif 3). Et les ConfigMaps
et Secrets complètent le tableau avec l'externalisation de la
configuration (objectif 4).

### Aller plus loin

Pour approfondir ces sujets, explorez le chiffrement TLS avec
cert-manager pour sécuriser vos Ingress en HTTPS. Intéressez-vous
aux Service Mesh comme Istio ou Linkerd pour une gestion avancée
du trafic inter-services. Côté stockage, les CSI drivers
spécifiques à chaque cloud provider offrent des fonctionnalités
avancées (snapshots, resize). Pour les Secrets, l'intégration avec
HashiCorp Vault via l'External Secrets Operator représente l'état
de l'art en entreprise.

### Conseils pour la pratique professionnelle

En entreprise, adoptez systématiquement l'approche "deny all" pour
les NetworkPolicies dès la conception de votre architecture.
N'attendez pas un audit de sécurité pour les mettre en place.
Pour les Secrets, établissez une convention d'équipe dès le premier
jour : jamais de credentials dans Git, utilisation systématique de
Sealed Secrets ou d'un gestionnaire externe. Documentez vos
StorageClass et vos conventions de nommage pour les PV/PVC afin
que toute l'équipe suive les mêmes pratiques.

### Ressources complémentaires

- Documentation officielle Kubernetes sur les
  [Services et le réseau](https://kubernetes.io/docs/concepts/services-networking/)
- Documentation officielle sur les
  [NetworkPolicies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- Documentation officielle sur le
  [stockage persistant](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- Documentation officielle sur les
  [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
  et [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- Projet [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)
  de Bitnami
- Éditeur de NetworkPolicies interactif :
  [editor.networkpolicy.io](https://editor.networkpolicy.io)

### Mot de fin

Vous disposez maintenant de toutes les briques pour déployer une
application Kubernetes sécurisée, persistante et correctement
configurée. Ces compétences sont parmi les plus recherchées sur le
marché et constituent un socle solide pour aborder le module
suivant sur l'observabilité, la sécurité avancée et Helm.
Continuez à pratiquer sur votre cluster Multipass : c'est en
manipulant ces objets au quotidien qu'ils deviendront des
réflexes.
