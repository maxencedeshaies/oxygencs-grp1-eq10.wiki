# Ajout de la connexion à la base de données PostgreSQL
Afin que Grafana puisse avoir accès à nos métriques qui se trouvent dans la base de données PostgreSQL, nous avons dû ajouter une connexion à la base de données à Grafana.

 Pour accomplir cela, il suffit d'accéder à Grafana, et dans le menu à situé à gauche, sous la section _Connections_, en cliquant sur _Data sources_ une page s'ouvre et affiche toutes les sources de données existantes:

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/20d61174-844a-433f-a66e-9896708b76d4)

 Une fois dans cette page, il suffit de cliquer sur le bouton bleu _Add new data source_ situé en haut à droite:

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/de6f1e80-54da-40ed-a44f-9d96cf4aebd6)

Ensuite, il faut choisir une source de données PostgreSQL. Cela mène à une autre page où il faut donner les informations qui permettront à Grafana de se connecter à une base de données PostgreSQL. Dans notre cas, les informations ressemblaient à ceci:

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/58c3c351-f20a-4cf8-acc8-858eec06f227)

Cette source de données donne directement accès aux tables de cette base de données à partir de Grafana. À partir de cette source de données, il faut ensuite créer des _dashboards_, composés de _vizualisations_.

# Ajout d'une visualisation
Pour afficher des données dans Grafana, il faut ajouter des _Dashboards_. Ces dashboards sont composés de composants appelés _Vizualisation_ . Ces composants vont chercher des données à partir d'un query SQL et transforment ces données afin de les afficher sous forme d'un graphique, d'une table ou simplement sous la forme d'une statistique.

Par exemple, notre dashboard des métriques de processus contient une visualisation pour afficher le nombre de tâches qui ont été terminées au cours d'une période déterminée. Cette visualisation ressemble à ceci:

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/a97846ee-da61-4804-96a4-2fc59b243652)

Pour aller chercher le nombre de tâches terminées pour une période donnée, nous avons une requête SQL qui selectionne des données contenues dans la table 
_KanbanClosedIssues_ de notre base de données PostgreSQL. Cette requête ressemble à ceci: 

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/e3f1c85b-90e8-4b62-a82c-3f468075288f)

Cette requête retourne une seule colonne qui contient le nombre de tâches terminées durant la période située entre `$__timeFrom()` et `$__timeTo`, dont les valeurs sont fournies par Grafana. L'unique ligne de cette colonne est ensuite affichée par Grafana sous la forme d'une statistique, qui est un type de visualisation qui permet d'afficher des valeurs statistiques.

L'ajout de plusieurs visualisation à un dashboard Grafana permet d'obtenir un ensemble de métriques pour une période donnée. Notre dashboard pour nos métriques de processus ressemble donc à ceci: 

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/83ceb4e2-d784-4dee-8d2e-456e45696820)

Ces données sont celles pour les 90 derniers jours. Si on diminue cette période au 30 dernier jours, à l'aide du filtre situé en haut à droite, on obtient ces données à la place:

![image](https://github.com/maxencedeshaies/oxygencs-grp1-eq10/assets/58046701/f60076be-11ac-479e-9ef4-5e39141e83d4)

