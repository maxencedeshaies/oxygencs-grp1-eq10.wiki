# Pre-commit git hook
Pour éviter au maximum les échecs de pipelines sur GitHub ainsi que d'améliorer la qualité du code à la source, nous avons ajouter un hook pre-commit qui exécute plusieurs étapes de tests, analyse de code statique, linting ainsi que formattage du code de OxygenCS.

## Technologie utilisé pour le pre-commit
Le framework que nous utilisons est [pre-commit](https://pre-commit.com/). Il permet d'exécuter des commandes avant chaque commit. Si une de ces commandes échouent, le commit est annulé. Il faut régler les problèmes rencontrés par le pre-commit pour pouvoir être en mesure de commit le code.

## Étape de tests
Nous utilisons pytest pour tester OxygenCS. La commande `pytest` est exécutée lors de cette étape, ce qui exécute tous les tests de l'application. Si un test échoue, le commit sera annulé.

## Étape de formattage
Nous utilisons black pour formatter le code. Il enforce un format de code spécifique sans que nous devons intervenir pour améliorer la qualité du code à la source. Si le formattage échoue, le commit sera annulé.

## Étape de linting
Nous utilisons pylint pour lint le code. Il enforce un standard de code pour améliorer la qualité du code à la source. Nous avons désactivé certaines règles pylint dans certains fichiers, car il n'était pas simple à résoudre, voir même impossible à résoudre dans notre cas. Si le linting échoue, le commit sera annulé et le développeur doit régler manuellement les problèmes avant de commit ses changements.

## Étape d'analyse statique de code
Puisque Python n'est pas un langage qui enforce le typage des variables, ce qui peut compliquer énormément la vie des développeurs dans un code source complexe. Nous avons décidé d'utiliser mypy pour enforcer le typage des variables, ce qui améliore la qualité du code à la source. Nous avons ignoré une règle avec l'argument --ignore-missing-imports, car mypy semblait ne pas être en mesure de trouver certains imports de pipenv. Si les règles de typage ne sont pas respectées, le commit sera annulé.