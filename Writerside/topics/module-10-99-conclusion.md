# Conclusion

Ce module vous a fait passer du déploiement basique à une maîtrise
des mécanismes avancés de Kubernetes. Vous avez exploré les quatre
types de workloads — DaemonSet pour les agents présents sur chaque
nœud, StatefulSet pour les applications avec état et identité
stable, Job pour les tâches ponctuelles et CronJob pour les tâches
planifiées. Vous avez ensuite découvert et comparé les stratégies
de déploiement — RollingUpdate, Recreate, Blue/Green et Canary —
chacune adaptée à des contraintes différentes. Les probes de santé
(liveness, readiness, startup) vous permettent désormais de
construire des applications auto-réparatrices. Enfin, le
HorizontalPodAutoscaler et l'introduction au VPA vous donnent les
outils pour adapter automatiquement la capacité à la demande réelle.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel type de workload garantit qu'un pod
s'exécute sur chaque nœud du cluster ?

A. StatefulSet
B. ReplicaSet
C. DaemonSet
D. CronJob

**Question 2** : Que se passe-t-il quand une readiness probe
échoue ?

A. Le conteneur est redémarré
B. Le pod est supprimé définitivement
C. Le pod est retiré des endpoints du Service
D. Le nœud est mis en état Drain

**Question 3** : Dans un déploiement canary natif Kubernetes, comment
le trafic est-il réparti entre les versions ?

A. Par des règles de routage dans l'Ingress
B. Par le ratio du nombre de pods entre les Deployments
C. Par un pourcentage configuré dans le Service
D. Par un label spécial `traffic-weight` sur les pods

**Question 4** : Quelle est la formule utilisée par le HPA pour
calculer le nombre de réplicas désiré ?

A. réplicas = min(actuels + 1, max)
B. réplicas = ceil(actuels x (métrique actuelle / cible))
C. réplicas = floor(actuels x (cible / métrique actuelle))
D. réplicas = max(actuels, ceil(métrique actuelle / cible))

**Question 5** : Quel est le rôle principal de la startup probe ?

A. Vérifier que le conteneur est prêt à recevoir du trafic
B. Redémarrer automatiquement les conteneurs lents
C. Désactiver les liveness et readiness probes pendant le
   démarrage du conteneur
D. Mesurer le temps de démarrage pour le metrics-server

### Questions ouvertes

**Question 1** : Expliquez la différence entre un Deployment et un
StatefulSet. Donnez un cas d'usage concret pour chacun dans le
contexte d'une application micro-services.

**Question 2** : Vous déployez une API critique qui reçoit un trafic
très variable (entre 100 et 10 000 requêtes par minute selon les
heures). Décrivez la configuration d'autoscaling que vous mettriez
en place, en justifiant vos choix de paramètres (min/max réplicas,
cible CPU, politiques de scaling).

**Question 3** : Un collègue a configuré uniquement une liveness
probe sur son Deployment, sans readiness probe ni startup probe.
Quels problèmes risque-t-il de rencontrer ? Proposez une
configuration complète avec les trois probes et expliquez le rôle
de chacune.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

Le DaemonSet garantit qu'une copie d'un pod s'exécute sur chaque
nœud du cluster (ou un sous-ensemble défini par un nodeSelector).
Le StatefulSet maintient un nombre fixe de réplicas avec identité
stable, le ReplicaSet maintient un nombre désiré de pods sans
garantie de distribution par nœud, et le CronJob planifie des
tâches périodiques.

#### Réponse 2 : **C**

Quand une readiness probe échoue, Kubernetes retire le pod des
endpoints du Service — il ne reçoit plus de trafic. Le pod n'est
pas redémarré (c'est le rôle de la liveness probe) ni supprimé.
Dès que la readiness probe réussit à nouveau, le pod est
réintégré dans les endpoints.

#### Réponse 3 : **B**

Dans un déploiement canary natif Kubernetes, le Service sélectionne
les pods des deux Deployments via un label commun. Le trafic est
réparti proportionnellement au nombre de pods. Par exemple, 9
pods stable et 1 pod canary donnent environ 10 % de trafic au
canary. Pour un contrôle plus fin, un service mesh est nécessaire.

#### Réponse 4 : **B**

La formule du HPA est :
`réplicas = ceil(actuels × (métrique actuelle / cible))`.
Par exemple, avec 4 réplicas et 80 % de CPU pour une cible de
50 % : `ceil(4 × (80/50)) = ceil(6.4) = 7`.

#### Réponse 5 : **C**

La startup probe protège la phase de démarrage du conteneur en
désactivant les liveness et readiness probes tant qu'elle n'a pas
réussi. Cela permet de configurer une liveness probe réactive
(seuil bas, fréquence élevée) sans risquer un redémarrage
prématuré pendant un démarrage long.

### Réponses aux questions ouvertes

#### Réponse 1

Le Deployment traite les pods comme interchangeables : ils
reçoivent des noms aléatoires, peuvent être créés ou supprimés
dans n'importe quel ordre, et partagent potentiellement le même
stockage. Il convient aux applications stateless comme une API
REST, un frontend ou un microservice de calcul.

Le StatefulSet attribue à chaque pod une identité stable et
ordonnée (nom prévisible comme `db-0`, `db-1`), un DNS individuel
via un Service headless, et un volume persistant dédié via les
volumeClaimTemplates. Les pods sont créés dans l'ordre et
supprimés dans l'ordre inverse. Il convient aux bases de données
(PostgreSQL, MongoDB), aux caches distribués (Redis en cluster)
ou à tout service nécessitant un état persistant lié à chaque
instance.

Dans une application micro-services typique, le frontend React
et l'API Node.js seraient déployés en Deployment, tandis que
PostgreSQL et Redis (si en mode cluster) utiliseraient un
StatefulSet.

#### Réponse 2

Pour une API avec un trafic variant de 100 à 10 000 requêtes
par minute, voici la configuration recommandée :

```yaml
minReplicas: 3
maxReplicas: 20
metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
behavior:
  scaleUp:
    stabilizationWindowSeconds: 30
    policies:
      - type: Percent
        value: 100
        periodSeconds: 60
  scaleDown:
    stabilizationWindowSeconds: 600
    policies:
      - type: Pods
        value: 2
        periodSeconds: 120
```

Le `minReplicas: 3` garantit la haute disponibilité en période
creuse. Le `maxReplicas: 20` limite la consommation de ressources
du cluster. La cible CPU de 50 % laisse une marge pour absorber
les variations entre deux cycles du HPA. Le scale up permet de
doubler les pods par minute pour réagir aux pics soudains. Le
scale down est très conservateur (10 minutes de stabilisation,
2 pods maximum par 2 minutes) pour éviter les oscillations.

#### Réponse 3

Sans readiness probe, Kubernetes envoie du trafic aux pods dès
qu'ils sont en état `Running`, même si l'application n'a pas
fini de s'initialiser. Pendant un rolling update, les nouveaux
pods reçoivent des requêtes avant d'être prêts, ce qui provoque
des erreurs HTTP.

Sans startup probe, si l'application a un temps de démarrage
long, la liveness probe devra avoir un `initialDelaySeconds`
élevé, ce qui retarde la détection de vrais blocages. Ou si le
délai est trop court, le conteneur sera redémarré en boucle.

Configuration recommandée :

```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 5
  failureThreshold: 30
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
  failureThreshold: 3
  successThreshold: 2
```

La startup probe protège les 2,5 premières minutes de démarrage.
La liveness probe détecte ensuite les blocages et redémarre le
conteneur après 30 secondes d'échec. La readiness probe retire
le pod du trafic s'il devient temporairement non fonctionnel
sans pour autant le redémarrer.

## Conclusion du module

### Ce que vous avez appris

Ce module vous a permis de maîtriser les mécanismes avancés de
Kubernetes pour le déploiement et la gestion d'applications en
production. Vous savez désormais choisir le bon type de workload
selon les besoins de chaque composant, configurer des stratégies
de déploiement adaptées au niveau de risque acceptable, mettre en
place des probes pour construire des applications résilientes, et
activer l'autoscaling pour optimiser l'utilisation des ressources.

En reprenant les objectifs du module :

- **Choisir le type de workload adapté** : la partie 1 vous a
  présenté DaemonSet, StatefulSet, Job et CronJob avec des
  critères de choix clairs pour chacun.
- **Configurer les stratégies de déploiement** : la partie 2 vous
  a permis de comparer RollingUpdate, Recreate, Blue/Green et
  Canary, avec des manifestes YAML prêts à l'emploi.
- **Implémenter les probes** : la partie 3 vous a donné les clés
  pour configurer liveness, readiness et startup probes de
  manière cohérente et efficace.
- **Mettre en place l'autoscaling** : la partie 4 vous a guidé
  dans l'installation du metrics-server et la configuration du
  HPA avec des politiques de scaling adaptées.

### Aller plus loin

Pour approfondir les sujets abordés dans ce module, explorez le
GitOps avec ArgoCD ou Flux pour automatiser les déploiements
depuis Git. Les opérateurs Kubernetes permettent de gérer le cycle
de vie complet d'applications complexes (bases de données,
systèmes de messaging). Un service mesh comme Istio ou Linkerd
offre un contrôle fin du routage du trafic pour des canary
avancés. Enfin, le KEDA (Kubernetes Event-Driven Autoscaling)
permet de scaler sur des métriques personnalisées (longueur d'une
file de messages, nombre de requêtes HTTP).

### Conseils pour la pratique professionnelle

Commencez toujours par le plus simple : un Deployment avec
RollingUpdate et des probes basiques. Ajoutez de la complexité
uniquement quand le besoin est avéré. Documentez vos choix de
stratégie de déploiement dans le README du projet — un futur
collègue doit comprendre pourquoi vous avez choisi un canary
plutôt qu'un rolling update. Testez vos probes en environnement
de développement avant la production : un endpoint `/healthz` qui
ne répond pas correctement peut provoquer des redémarrages en
boucle. Enfin, surveillez les métriques du HPA en production avec
Grafana pour ajuster les seuils après quelques jours d'observation.

### Ressources complémentaires

- Documentation officielle Kubernetes — Workloads :
  https://kubernetes.io/docs/concepts/workloads/
- Documentation HorizontalPodAutoscaler :
  https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
- Guide des probes Kubernetes :
  https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- Article « Kubernetes deployment strategies » (Container Solutions) :
  https://blog.container-solutions.com/kubernetes-deployment-strategies
- Exercices interactifs Killercoda — Kubernetes :
  https://killercoda.com/kubernetes

### Mot de fin

Vous venez de franchir une étape importante dans votre maîtrise
de Kubernetes. Les workloads avancés, les stratégies de
déploiement, les probes et l'autoscaling sont les outils qui
transforment un prototype en application de production fiable.
Dans le module suivant, vous approfondirez le réseau, le stockage
et la configuration — des fondations tout aussi essentielles pour
une architecture solide. Continuez à pratiquer, expérimentez sur
votre cluster, et n'hésitez pas à casser des choses : c'est en
simulant les pannes qu'on apprend à les prévenir.
