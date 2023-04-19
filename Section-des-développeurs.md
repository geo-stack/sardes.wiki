# Configurer Codecov dans Azure Pipeline

1. Il faut ajouter la clé du projet Codecov comme variable secrète dans le pipeline. Voir la section [Set secret variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch#secret-variables) dans la documentation d'Azure Pipelines.
2. Il faut ensuite explicitement définir la variable d'environnement `CODECOV_TOKEN` dans le bloc script servant à téléverser le rapport de couverture à Codecov. Voir la section [Set secret variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch#secret-variables) dans la documentation d'Azure Pipelines.

![image](https://user-images.githubusercontent.com/10170372/233134808-368ac3f6-0874-43ae-b6a9-d916647a598e.png)
