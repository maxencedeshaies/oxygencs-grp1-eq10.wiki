Le projet est fourni avec un Dockerfile afin de créer une image Docker. Afin de l'utiliser, il y a un exemple de commande, qui contient les arguments nécessaires afin de créer l'image (les variables d'environnement). Voici un exemple.

```
docker build \                 
-t eq110/oxygencs-h24-grp1-eq10 . \
--build-arg HOST=http://host \                             
--build-arg TOKEN=xxx \      
--build-arg T_MAX=22 \                             
--build-arg T_MIN=19 \        
--build-arg DATABASE_URL=postgresql://db 
```

De plus, une image de notre version est disponible sur [Docker Hub](https://hub.docker.com/r/eq110/oxygencs-h24-gr1-eq10). 