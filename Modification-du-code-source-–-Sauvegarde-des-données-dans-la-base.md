# Sauvegarde des températures reçues
Le code source de l'application HVAC Python à été modifié pour permettre de sauvegarder les températures reçues à toutes les 5 secondes. Ces températures sont sauvegardées dans la base de données, chacune accompagnée d'un _timestamp_. Ces températures sont sauvegardées dans la table _temperaturelog_ de la base de données PostgreSQL.

Voici des exemples de températures enregistrées:

![image](https://github.com/maxencedeshaies/metrics-h24-grp1-eq10/assets/58046701/54cd837c-d176-424c-ad05-5842ac53e0aa)


# Sauvegarde des événements HVAC
Le code source à également été modifié afin de sauvegarder automatiquement tout événement lié au système HVAC dans la base de données. Ces événements se produisent lorsque la température reçue se situe hors des bornes de températures désirées. Ces bornes sont définies par les valeurs des variables d'environnement `T_MAX` et `T_MIN`. Lorsque la température reçue dépasse la valeur de la température `T_MAX`, l'événement HVAC `TurnOnAC` est déclenché pour indiquer au système de mettre en marche le système de climatisation pour réduire la température de la pièce. Lorsque la température reçue se situe sous la valeur de `T_MIN`, l'événement HVAC `TurnOnHeater` est déclenché pour indiquer au système de mettre en marche le système de chauffage pour augmenter la température de la pièce. Ainsi, à chaque fois qu'un de ces événement est déclenché, une ligne est enregistrée dans la table `hvacactionlog` de la base de données PostgreSQL, contenant le _timestamp_ de l'événement, le nom de l'événement, la température reçue ainsi que la borne de température. 

Voici des exemples de lignes représentant des événements:

![image](https://github.com/maxencedeshaies/metrics-h24-grp1-eq10/assets/58046701/2a1b055d-83fc-4afa-b184-75bcdcdac664)
