# Conclusion

Ce module vous a permis d'aborder les trois piliers qui transforment
un cluster Kubernetes fonctionnel en un environnement prêt pour la
production : l'observabilité, la sécurité et le packaging avec Helm.

Dans la partie consacrée à **l'observabilité**, vous avez appris à
utiliser `kubectl logs` pour consulter les logs des pods, compris
le rôle des agents de collecte comme Fluent Bit déployés en
DaemonSet, et mis en place la stack Prometheus/Grafana via
kube-prometheus-stack. Vous savez désormais écrire des requêtes
PromQL pour extraire des métriques précises et naviguer dans les
dashboards Grafana préconfigurés.

La partie sur la **sécurité** vous a présenté le système RBAC avec
ses quatre objets (Role, ClusterRole, RoleBinding,
ClusterRoleBinding), les ServiceAccounts qui donnent une identité
aux pods, les SecurityContexts qui verrouillent le comportement des
conteneurs et les Pod Security Standards qui garantissent un niveau
de sécurité minimal par namespace.

Enfin, la partie sur **Helm** vous a fait découvrir le gestionnaire
de packages de Kubernetes : l'utilisation de charts existants, la
création de vos propres charts avec des templates Go et la gestion
de configurations par environnement via les fichiers de valeurs.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel composant de la stack Prometheus est chargé
de collecter les métriques système (CPU, mémoire, disque) sur
chaque noeud du cluster ?

A. kube-state-metrics
B. Grafana
C. Node Exporter
D. AlertManager

**Question 2** : Dans le système RBAC de Kubernetes, quel objet
permet d'associer un Role à un ServiceAccount dans un namespace
spécifique ?

A. ClusterRoleBinding
B. RoleBinding
C. ServiceAccountBinding
D. RoleRef

**Question 3** : Quelle directive du SecurityContext empêche un
processus dans le conteneur d'acquérir plus de privilèges que son
processus parent ?

A. runAsNonRoot
B. readOnlyRootFilesystem
C. allowPrivilegeEscalation: false
D. capabilities.drop: ALL

**Question 4** : Dans un chart Helm, comment accède-t-on à la
valeur `replicaCount` définie dans le fichier `values.yaml` depuis
un template ?

A. `${replicaCount}`
B. `{{ .Values.replicaCount }}`
C. `{{ .Chart.replicaCount }}`
D. `{{ values.replicaCount }}`

**Question 5** : Quelle commande Helm permet de générer les
manifestes YAML à partir d'un chart sans les installer sur le
cluster ?

A. `helm lint`
B. `helm dry-run`
C. `helm template`
D. `helm render`

### Questions ouvertes

**Question 1** : Expliquez la différence entre le modèle pull de
Prometheus et un modèle push pour la collecte de métriques. Quels
sont les avantages du modèle pull dans un environnement Kubernetes ?

**Question 2** : Un collègue vous demande pourquoi il devrait créer
un ServiceAccount dédié pour chaque application au lieu d'utiliser
le ServiceAccount `default`. Quels arguments lui donneriez-vous ?

**Question 3** : Décrivez le processus complet pour créer un chart
Helm permettant de déployer la même application en environnement
dev et production avec des configurations différentes.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

Node Exporter est un composant de Prometheus qui s'exécute sur
chaque noeud du cluster (généralement via un DaemonSet) et expose
les métriques système : utilisation CPU, mémoire, espace disque,
trafic réseau. Il ne faut pas le confondre avec kube-state-metrics
qui expose l'état des objets Kubernetes (nombre de pods,
déploiements, PVC).

#### Réponse 2 : **B**

Le RoleBinding associe un Role (qui définit les permissions) à un
ou plusieurs sujets (utilisateur, groupe ou ServiceAccount) dans
un namespace spécifique. Le ClusterRoleBinding fait la même chose
mais à l'échelle du cluster entier. RoleRef est un champ du
RoleBinding, pas un objet à part entière.

#### Réponse 3 : **C**

`allowPrivilegeEscalation: false` empêche un processus d'acquérir
des privilèges supérieurs à ceux de son parent, bloquant par exemple
l'utilisation de `setuid` ou `setgid`. `runAsNonRoot` interdit
l'exécution en tant que root mais n'empêche pas l'escalade.
`readOnlyRootFilesystem` protège le système de fichiers mais pas
les privilèges d'exécution.

#### Réponse 4 : **B**

Dans les templates Helm (basés sur Go), les valeurs du fichier
`values.yaml` sont accessibles via l'objet `.Values`. La syntaxe
`{{ .Values.replicaCount }}` injecte la valeur correspondante dans
le manifeste généré. `.Chart` contient les métadonnées du fichier
`Chart.yaml`, pas les valeurs utilisateur.

#### Réponse 5 : **C**

`helm template` génère les manifestes YAML finaux en appliquant les
valeurs aux templates, sans installer quoi que ce soit sur le
cluster. C'est un outil essentiel pendant le développement d'un
chart pour vérifier visuellement le résultat. `helm lint` vérifie
la syntaxe du chart mais n'affiche pas les manifestes générés.

### Réponses aux questions ouvertes

#### Réponse 1

En mode **pull**, Prometheus interroge activement chaque cible à
intervalles réguliers pour récupérer ses métriques via un endpoint
HTTP (typiquement `/metrics`). En mode **push**, ce sont les
applications qui envoient leurs métriques vers un collecteur
central.

Dans un environnement Kubernetes, le modèle pull présente plusieurs
avantages. Prometheus détecte automatiquement les nouvelles cibles
grâce au service discovery de Kubernetes. Si une cible disparaît,
Prometheus le sait immédiatement (pas de scrape réussi). Le modèle
pull simplifie aussi le débogage : on peut accéder directement à
l'endpoint `/metrics` d'un pod pour vérifier ce qu'il expose. Enfin,
il évite la surcharge du collecteur central en cas de pic, car c'est
Prometheus qui contrôle la fréquence de collecte.

#### Réponse 2

Utiliser le ServiceAccount `default` pour toutes les applications
pose plusieurs problèmes de sécurité. Premièrement, toutes les
applications partagent les mêmes permissions : si vous accordez un
accès aux Secrets au ServiceAccount `default` pour une application,
toutes les autres en bénéficient aussi. Deuxièmement, en cas de
compromission d'un pod, l'attaquant dispose des permissions
cumulées de toutes les applications du namespace. Troisièmement, il
est impossible de tracer quelle application a effectué quelle
action dans les logs d'audit.

Un ServiceAccount dédié par application permet d'appliquer le
principe du moindre privilège : chaque pod n'a accès qu'aux
ressources dont il a besoin. On peut aussi désactiver le montage
automatique du token pour les applications qui n'ont pas besoin de
contacter l'API server.

#### Réponse 3

Le processus se déroule en quatre étapes. D'abord, on crée la
structure du chart avec `helm create nom-app`, ce qui génère
l'arborescence standard avec les répertoires `templates/` et
`charts/` et les fichiers `Chart.yaml` et `values.yaml`.

Ensuite, on rédige le fichier `values.yaml` avec toutes les valeurs
par défaut de l'application : images, réplicas, ports, ressources,
configuration Ingress. Ces valeurs doivent couvrir tous les
paramètres susceptibles de varier entre les environnements.

On crée ensuite les templates dans le répertoire `templates/` en
utilisant la syntaxe Go pour référencer les valeurs :
`{{ .Values.api.replicaCount }}`, `{{ toYaml .Values.resources }}`,
etc.

Enfin, on crée des fichiers de valeurs par environnement
(`values-dev.yaml`, `values-prod.yaml`) qui ne contiennent que les
valeurs différentes des valeurs par défaut. Le déploiement se fait
avec `helm install -f values-dev.yaml` ou
`helm install -f values-prod.yaml` selon l'environnement cible.

## Conclusion du module

### Ce que vous avez appris

Ce module vous a permis d'acquérir les compétences essentielles pour
préparer un cluster Kubernetes à la production. Vous savez désormais
mettre en place une stack d'observabilité complète avec
Prometheus et Grafana, et vous comprenez comment les logs, les
métriques et les alertes s'articulent pour fournir une vision claire
de l'état du cluster.

Vous maîtrisez les mécanismes de sécurité fondamentaux de
Kubernetes : le RBAC pour contrôler les accès, les ServiceAccounts
pour donner une identité aux pods, les SecurityContexts pour
verrouiller les conteneurs et les Pod Security Standards pour
garantir un niveau de sécurité par namespace.

Vous savez utiliser Helm pour installer et gérer des applications
complexes, et vous êtes capable de créer vos propres charts pour
packager vos applications avec des configurations par environnement.

En reprenant les objectifs du module :

- **Déployer une stack d'observabilité** : couvert dans la partie
  12.1 avec l'installation de kube-prometheus-stack
- **Consulter et agréger les logs** : couvert dans la partie 12.1
  avec kubectl logs et Fluent Bit
- **Appliquer les bonnes pratiques de sécurité** : couvert dans la
  partie 12.2 avec RBAC, ServiceAccount, SecurityContext et PSS
- **Créer des rôles et liaisons RBAC** : couvert dans la partie
  12.2 avec les exercices pratiques
- **Utiliser Helm avec des charts existants** : couvert dans la
  partie 12.3 avec l'installation de Redis et PostgreSQL
- **Créer un chart Helm personnalisé** : couvert dans la partie
  12.3 avec le packaging du fil rouge

### Aller plus loin

L'observabilité peut être approfondie avec des outils comme Loki
(agrégation de logs par Grafana Labs), Jaeger ou Tempo (tracing
distribué) et OpenTelemetry (standard unifié de télémétrie).
Côté sécurité, explorez Sealed Secrets ou External Secrets Operator
pour la gestion sécurisée des secrets, OPA/Gatekeeper pour les
politiques d'admission avancées et Falco pour la détection
d'intrusions en temps réel. Pour Helm, la prochaine étape naturelle
est le GitOps avec ArgoCD ou Flux, qui automatise le déploiement
des charts depuis un dépôt Git.

### Conseils pour la pratique professionnelle

En entreprise, ne déployez jamais une application en production
sans observabilité. Un cluster sans monitoring est un cluster que
vous ne maîtrisez pas. Appliquez systématiquement le principe du
moindre privilège : ServiceAccounts dédiés, SecurityContexts
restrictifs, RBAC bien défini. Utilisez Helm pour tous vos
déploiements, même les plus simples : le surcoût initial est
largement compensé par la reproductibilité et la facilité de
rollback. Enfin, versionnez vos charts et vos fichiers de valeurs
dans Git aux côtés du code applicatif.

### Ressources complémentaires

- Documentation officielle Prometheus :
  `https://prometheus.io/docs/`
- Documentation Grafana :
  `https://grafana.com/docs/grafana/latest/`
- Documentation Kubernetes RBAC :
  `https://kubernetes.io/docs/reference/access-authn-authz/rbac/`
- Documentation Helm :
  `https://helm.sh/docs/`
- Artifact Hub (catalogue de charts Helm) :
  `https://artifacthub.io/`
- Cours interactif Kubernetes (Killercoda) :
  `https://killercoda.com/`
- kube-prometheus-stack (chart GitHub) :
  `https://github.com/prometheus-community/helm-charts`

### Mot de fin

Vous disposez maintenant de toutes les briques pour déployer,
surveiller, sécuriser et packager une application sur Kubernetes.
Ces compétences sont parmi les plus recherchées sur le marché et
vous distingueront dans votre parcours de CDA. Le module suivant
sera l'occasion de mettre tout cela en pratique dans le projet fil
rouge final et de comparer objectivement Swarm et Kubernetes.
Continuez à expérimenter, à casser des choses dans votre cluster de
test et à les réparer : c'est la meilleure façon d'apprendre.
