Pour visualiser nos métriques à l'aide de Grafana, nous utilisons deux dashboards, un pour les métriques de processus et un pour les données du système HVAC de _oxygencs_.

# Dashboard métriques de processus
Notre dashboard pour les métriques de processus est composé de 7 visualisations.

## Métriques d'intégration continue
Il y a 3 visualisation en lien avec les métriques des builds CI, soit les builds qui ont été exécutés pour rouler les tests, vérifier la qualité du code et pour déployer les nouvelles images sur Docker. Plus de détails sur ces métriques sont disponibles dans [cette section](https://github.com/maxencedeshaies/metrics-h24-grp1-eq10/wiki/M%C3%A9triques-d'int%C3%A9gration-continue) du wiki. Ces 3 visualisations sont de type _Stat_, qui permet d'afficher une seule statistique sous forme de texte.

### Temps d'exécution moyen
Cette visualisation affiche le temps d'exécution moyen pour tous les builds au cours d'une période donnée. Nous croyons qu'il est important d'afficher cette métrique car un temps élevé pour une période pourrait indiquer des problèmes liés à notre processus de build.

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/77e00529-4e2f-4625-8bed-70e86d82f07e)

### Nombre de builds
Cette visualisation affiche simplement le nombre de builds qui ont été effectués au cours d'une période donnée. Nous croyons qu'il est important de d'afficher cette métrique car elle donne une idée générale de la quantité de changements qui ont été déployés en production.

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/3ba84ac8-61b5-4eff-a175-aa925d8214d4)


### Pourcentage de succès d'exécution
Cette visualisation affiche le pourcentage des builds qui ont été exécutés avec succès, c'est-à-dire, qui ont été déployés en production. Cette métrique nous permet de voir si le script de déploiement fonctionne bien. Si le pourcentage est bas, cela pourrait indiquer que le script de déploiement ne fonctionne pas correctement.

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/9b37a306-91f3-48fc-b114-4a66a369d251)


## Métriques de pull requests
Il y a 2 visualisations en lien avec nos métriques sur nos pull request. Ces métriques nous permettent de rapidement savoir si les membres de l'équipe sont réactifs face aux pull request et si ces pull request sont complétées rapidement. Plus de détails sur ces métriques sont disponibles dans [ cette section](https://github.com/maxencedeshaies/metrics-h24-grp1-eq10/wiki/M%C3%A9triques-des-pull-requests) du wiki.

### Temps moyen avant première réponse
Cette visualisation affiche le temps moyen requis avant qu'un membre réponde à une nouvelle pull request, en y ajoutant un commentaire ou une approbation.

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/11ec5303-14ba-4deb-8bc9-265a50154e10)

### Temps moyen avant première réponse
Cette visualisation permet de savoir l'intervalle moyen entre l'ouverture et la fermeture d'une pull request. Plus cet intervalle est long, plus le lead time est long.

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/a1bf06c3-c255-4144-8e44-9ca49f4911e3)

## Métriques de tâches
Nous avons mis en place 2 visualisations en lien avec les tâches. Ces visualisations nous donnent une idée générale de la quantité de travail qui à été accompli durant une période donnée. Ces visualisations sont utiles pour comparer les performances de l'équipe à travers les sprints.

### Nombre de tâches terminées
Cette visualisation affiche simplement le nombre de tâche terminées durant la période définie.

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/f23ab4dc-c063-4c53-ad0c-086bfbff8b0d)

### Lead time moyen des tâches terminées
Cette visualisation donne le lead time moyen des tâches complétées durant la période définie. Cette métrique est très utile pour évaluer la performance de l'équipe lors d'un sprint.

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/a9bb4eb5-23d1-498f-a7e7-2a3bbc81c89f)

# Dashboard HVAC
Ce dashboard affiche les données de la température et des événements enregistrés par l'application _oxygencs_. L'avantage de ce dashboard est qu'il peut être configuré pour se rafraîchir automatiquement toutes les 5 secondes, ce qui permet de visualiser les données en temps réél. Ce dashboard est composé de deux visualisation. Tout comme le dashboard précédent, il est aussi possible d'afficher les données pour une période spécifique.

## Actions HVAC
Cette visualisation est un tableau qui affiche les événements HVAC qui ont été déclenchés pour manipuler la pièce de la température. Ce tableau affiche le temps de l'événement, le nom de l'action, la température au moment de l'événement, ainsi que la température visée par l'évenement.

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/8659d9a7-bbef-4e2d-b257-280d615673ad)

## Température
Cette visualsation affiche la variation de la température de la pièce au fil du temps, ainsi que la valeur de la dernière température enregistrée.

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/75ceacb2-a07a-4352-9501-a6d6982e7503)




