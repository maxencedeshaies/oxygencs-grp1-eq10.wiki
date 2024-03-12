# Déploiement automatique des changements

Un pipeline de déploiement à été mis en place à l'aide de GitHub Actions. Ce pipeline permet d'automatiser le déploiement du nouveau code qui est ajouté dans la branche `main`. Ce pipeline est déclenché automatiquent lorsque du code est poussé à n'importe quelle branche sauf pour la branche `main` et lorsque qu'une _pull request_ est merged dans la branche `main`. Ce pipeline est séparé en trois étapes. Cependant, la troisième étape a seulement lieu quand le pipeline est déclenché par un merge vers la branche `main`.

### Voici les trois étapes:

## 1. Linting du code Python

Cette étape fait appel à plusieurs _linters_ qui analysent la qualité du code source Python de façon statique. Ces derniers permettent de s'assurer que le code Python ne contient pas d'erreurs de formattage, de bogues, et de _code smells_.

Liste de _linters_ appellés:
* [pylint](https://pypi.org/project/pylint/) : Analyse le code façon statique pour vérifier la présence d'erreurs, vérifier l'application de standards de codage et propose même du refactoring possible pour améliorer la qualité du code.
* [black](https://pypi.org/project/black/) : Formatte automatiquement le code pour assurer une bonne indentation du code Python.
* [mypy](https://mypy-lang.org/) : Vérifie le typage du code Python.

## 2. Exécution des cas de test

Si l'étape précédente est réussie, la deuxième étape se lance automatiquement.

Cette étape fait tout simplement appel à [pytest](https://docs.pytest.org/en/8.0.x/) pour lancer notre suite de test et vérifier la fonctionnalité de notre code. Cette étape est réussie seulement lorsque tous les tests passent.

## 3. Création et publication de l'image Docker

Si les étapes 1 et 2 sont réussies, la dernière étape se lance également automatiquement.

La derniere étape s'occupe de créer une image Docker à partir du [Dockerfile](https://github.com/maxencedeshaies/metrics-h24-grp1-eq10/wiki/Construction-de-l'image-Docker) que nous avons mis en place. Une fois l'image créée, elle est publiée dans notre [repository Docker Hub](https://hub.docker.com/repository/docker/eq110/oxygencs-h24-gr1-eq10/general). L'image est taggée avec le tag _latest_ ainsi que le _id unique du run du workflow_ qui à créé l'image.
