Afin que le projet ne soit pas limité à fonctionner avec un seul système de ventilation sans avoir à faire de changements au niveau du code, nous avons ajoutés des variables d'environnement au projet. Celles-ci sont: 
- HOST: Le lien http pour atteindre le serveur hébergant le système de climatisation ;
- TOKEN: Le token afin de pouvoir interagir avec le système de climatisation ;
- T_MAX: La température maximale définie pour le système de climatisation ; 
- T_MIN: La température minimale définie pour le système de climatisation ; 
- DATABASE_URL: L'URL de la base de donnée vers laquelle nous allons sauvegarder les logs de températures et les actions du système ;

Nous avons un fichier .env-sample qui peut-être utilisé comme guide afin de configurer le fichier .env. De plus, il faudra aussi spécifier ces variables lors de la construction d'image Docker. Le tout est spécifié dans la page du Wiki appropriée.