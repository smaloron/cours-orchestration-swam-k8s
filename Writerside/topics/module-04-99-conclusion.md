# Conclusion

Ce module vous a fait passer du cluster vide à une plateforme de déploiement opérationnelle. Vous avez appris à créer des services Swarm, à les inspecter sous différents angles, à ajuster leur capacité à la volée, à les mettre à jour sans interruption et à les organiser en stacks multi-services déployées en une seule commande.

Le fil conducteur de ce module est le modèle déclaratif : au lieu de micro-gérer chaque conteneur, vous déclarez l'état souhaité de votre application et Swarm se charge de le maintenir. Cette approche est au cœur de l'orchestration moderne et se retrouvera de manière encore plus poussée lorsque nous aborderons Kubernetes.

En partie 4.1, vous avez découvert la commande `docker service create` et la hiérarchie service → tâche → conteneur. En partie 4.2, vous avez maîtrisé le scaling dynamique et les rolling updates avec leurs paramètres de contrôle. En partie 4.3, vous avez appris à influencer le placement des tâches avec les modes replicated/global, les contraintes et les limites de ressources. Enfin, en partie 4.4, vous avez rassemblé ces connaissances dans un fichier Compose pour déployer des stacks complètes de manière reproductible.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande permet de modifier le nombre de réplicas d'un service Swarm en cours d'exécution ?

A. `docker service replicas web=5`
B. `docker service update --replicas 5 web`
C. `docker service scale web=5`
D. `docker container scale web=5`

**Question 2** : Que se passe-t-il si vous configurez une contrainte de placement `node.labels.zone==eu-west` mais qu'aucun nœud ne possède ce label ?

A. Swarm ignore la contrainte et place les tâches sur n'importe quel nœud
B. Swarm affiche une erreur et refuse de créer le service
C. Les tâches restent en état `Pending` jusqu'à ce qu'un nœud correspondant soit disponible
D. Swarm crée automatiquement le label sur un nœud au hasard

**Question 3** : Quel paramètre de `docker service update` configure l'action à effectuer si une tâche mise à jour échoue au démarrage ?

A. `--update-on-error`
B. `--update-failure-action`
C. `--rollback-on-failure`
D. `--update-error-action`

**Question 4** : Dans un fichier Compose pour Swarm, quelle section contient les directives d'orchestration comme `replicas`, `placement` et `resources` ?

A. `orchestration`
B. `swarm`
C. `deploy`
D. `scheduling`

**Question 5** : Quelle est la différence principale entre le mode `replicated` et le mode `global` ?

A. Le mode global est plus rapide que le mode replicated
B. Le mode replicated crée un nombre fixe de réplicas, tandis que le mode global crée une tâche par nœud du cluster
C. Le mode global ne supporte pas les rolling updates
D. Le mode replicated ne peut pas utiliser de contraintes de placement

### Questions ouvertes

**Question 1** : Expliquez la différence entre une réservation de ressources et une limite de ressources dans Docker Swarm. Dans quel cas utiliseriez-vous l'une plutôt que l'autre ?

**Question 2** : Vous devez déployer une nouvelle version de votre API en production. Décrivez la stratégie que vous mettriez en place pour minimiser les risques, en précisant les paramètres de rolling update et de rollback que vous configureriez.

**Question 3** : Pourquoi est-il recommandé d'utiliser `docker stack deploy` avec un fichier Compose plutôt que des commandes `docker service create` individuelles en environnement professionnel ?

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

La commande `docker service scale web=5` est la syntaxe correcte pour modifier le nombre de réplicas. L'option B (`docker service update --replicas 5 web`) fonctionne également mais n'est pas la commande dédiée au scaling. La commande `scale` permet aussi de scaler plusieurs services simultanément : `docker service scale web=5 api=3`.

#### Réponse 2 : **C**

Swarm ne viole jamais une contrainte de placement. Si aucun nœud ne satisfait la contrainte, les tâches restent en état `Pending` indéfiniment, en attente qu'un nœud correspondant devienne disponible. C'est un comportement voulu pour garantir que les services tournent uniquement là où ils le doivent.

#### Réponse 3 : **B**

L'option `--update-failure-action` accepte trois valeurs : `pause` (arrête la mise à jour, valeur par défaut), `continue` (poursuit malgré l'échec) et `rollback` (revient automatiquement à la version précédente). En production, la valeur `rollback` est fortement recommandée.

#### Réponse 4 : **C**

La section `deploy` est la section standard du fichier Compose pour les directives d'orchestration Swarm. Elle contient les sous-sections `replicas`, `update_config`, `rollback_config`, `restart_policy`, `placement`, `resources` et `mode`. Cette section est ignorée par `docker compose up` (mode développement) et n'est prise en compte que par `docker stack deploy`.

#### Réponse 5 : **B**

Le mode `replicated` vous laisse choisir le nombre exact de réplicas, que Swarm distribue sur les nœuds disponibles. Le mode `global` crée automatiquement une tâche sur chaque nœud du cluster, et s'adapte quand des nœuds rejoignent ou quittent le cluster. Le mode global est typiquement utilisé pour les agents de monitoring ou de collecte de logs.

### Réponses aux questions ouvertes

#### Réponse 1

La **réservation** (`--reserve-cpu`, `--reserve-memory`) garantit qu'une quantité minimale de ressources est disponible sur le nœud avant que Swarm y planifie la tâche. Si un nœud n'a pas assez de ressources réservables, la tâche ne sera pas placée dessus. C'est un mécanisme de planification.

La **limite** (`--limit-cpu`, `--limit-memory`) plafonne la consommation maximale d'une tâche pendant son exécution. Un conteneur qui dépasse sa limite mémoire est tué (OOMKilled). Un conteneur qui dépasse sa limite CPU est ralenti (throttled).

On utilise les réservations pour les services critiques dont on veut garantir les performances (bases de données, API principales). On utilise les limites pour protéger le nœud contre des conteneurs gourmands qui pourraient affecter les autres services. En pratique, il est courant de combiner les deux.

#### Réponse 2

Pour minimiser les risques d'une mise à jour en production, voici la stratégie recommandée :

Configurer le rolling update avec `--update-parallelism 1` pour ne remplacer qu'un seul réplica à la fois. Définir un `--update-delay` suffisant (par exemple 30 secondes) pour laisser le temps au nouveau réplica de démarrer et de se stabiliser. Activer `--update-failure-action rollback` pour revenir automatiquement à la version précédente si un réplica échoue.

Avant la mise à jour, s'assurer que le service a suffisamment de réplicas pour absorber le trafic même avec un réplica en moins pendant le rolling update. Configurer des healthchecks pour que Swarm puisse détecter si un nouveau réplica fonctionne correctement. Enfin, tester d'abord sur un environnement de staging avant de déployer en production.

#### Réponse 3

L'utilisation de `docker stack deploy` avec un fichier Compose présente plusieurs avantages par rapport aux commandes individuelles. Le fichier Compose est versionnable dans Git, ce qui permet de tracer chaque modification et de revenir à un état antérieur. Il est reproductible : la même commande produit le même résultat sur n'importe quel cluster. Il documente l'architecture complète de l'application (services, réseaux, volumes, contraintes) en un seul fichier lisible.

De plus, `docker stack deploy` est idempotent : si on le relance sans modification, rien ne change. Les services non modifiés ne sont pas redémarrés. Cette propriété permet d'intégrer le déploiement dans une pipeline CI/CD automatisée. Enfin, les commandes manuelles sont sujettes aux erreurs humaines (oubli d'une option, faute de frappe) alors que le fichier Compose peut être relu et validé avant le déploiement.

## Conclusion du module

### Ce que vous avez appris

Ce module vous a permis de passer de la théorie de l'orchestration à la pratique du déploiement d'applications en production. Vous maîtrisez désormais la création et la gestion complète des services Docker Swarm, depuis la commande `docker service create` jusqu'aux stacks multi-services déployées via des fichiers Compose.

Vous savez adapter la capacité de vos services en temps réel grâce au scaling, déployer de nouvelles versions sans interruption avec les rolling updates et revenir en arrière rapidement en cas de problème avec le rollback. Vous contrôlez finement le placement des tâches sur les nœuds grâce aux modes replicated et global, aux contraintes, aux préférences et aux limites de ressources.

En reprenant les objectifs du module, vous êtes maintenant capable de créer et inspecter des services (partie 4.1), de scaler et mettre à jour vos services (partie 4.2), de maîtriser les modes de déploiement et les contraintes (partie 4.3), et de déployer des stacks complètes avec Compose (partie 4.4). Le TP fil rouge vous a permis de mettre en œuvre toutes ces compétences dans un scénario réaliste.

### Aller plus loin

Pour approfondir les sujets abordés dans ce module, explorez les healthchecks Docker qui permettent à Swarm de détecter les conteneurs non fonctionnels (au-delà du simple "le processus tourne"). Intéressez-vous aux contraintes de placement avancées avec les expressions régulières et les opérateurs de comparaison. Étudiez également les stratégies de déploiement blue/green et canary, que nous aborderons dans le contexte de Kubernetes.

### Conseils pour la pratique professionnelle

En environnement professionnel, adoptez systématiquement l'approche stack/Compose plutôt que les commandes manuelles. Versionnez vos fichiers Compose dans Git et documentez chaque modification significative. Testez toujours vos mises à jour sur un environnement de staging avant la production. Configurez des rolling updates avec rollback automatique pour tous vos services critiques. Enfin, prenez l'habitude de définir des limites de ressources pour éviter qu'un service défaillant ne monopolise les ressources du cluster.

### Ressources complémentaires

- Documentation officielle Docker Swarm — Services : https://docs.docker.com/engine/swarm/services/
- Documentation Docker — Compose deploy : https://docs.docker.com/compose/compose-file/deploy/
- Docker Swarm — Rolling updates : https://docs.docker.com/engine/swarm/swarm-tutorial/rolling-update/
- Play with Docker : environnement en ligne pour expérimenter sans installation : https://labs.play-with-docker.com/

### Mot de fin

Vous disposez désormais des compétences pour déployer des applications en production sur Docker Swarm. Le prochain module abordera les réseaux overlay, les volumes persistants et la gestion des secrets, trois piliers indispensables pour sécuriser et pérenniser vos déploiements. Continuez à pratiquer : chaque stack déployée renforce votre maîtrise de l'orchestration.
