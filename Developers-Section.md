# How to configure Codecov in Azure Pipeline

1. You need to add the Codecov project key as a secret variable your Azure pipeline. See section [Set secret variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch#secret-variables) in the Azure Pipelines documentation.
2. You then must explicitly define the `CODECOV_TOKEN` environment variable in the script block used to upload the coverage report to Codecov. See section [Set secret variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch#secret-variables) in the Azure Pipelines documentation.

![image](https://user-images.githubusercontent.com/10170372/233134808-368ac3f6-0874-43ae-b6a9-d916647a598e.png)

# How to Update Translation
1. Run [create_sardes_pot.bat](https://github.com/cgq-qgc/sardes/blob/master/scripts/create_sardes_pot.bat) locally to update the main [sardes.pot](https://github.com/cgq-qgc/sardes/blob/master/sardes/locale/sardes.pot) file.
2. Open the `sardes.pot` file in `Notepad`, replace the line `"Content-Type: text/plain; charset=cp1252\n"` by `"Content-Type: text/plain; charset=UTF-8\n"` and `Save As..` the file with the `Encoding` set to `UTF-8` instead of `ANSI`.

![image](https://user-images.githubusercontent.com/10170372/233680456-6640e2e7-810e-4202-9aa7-e59e1148f0f5.png)

3. For each supported language in the folder [locale](https://github.com/cgq-qgc/sardes/tree/master/sardes/locale), open the associated `sardes.pot` file in [poedit](https://poedit.net/) and update it with `Translation > Update from POT file...` by selecting the main [sardes.pot](https://github.com/cgq-qgc/sardes/blob/master/sardes/locale/sardes.pot) file.

![image](https://user-images.githubusercontent.com/10170372/233681291-d34278d5-50ba-47e2-85ff-c8ec01d53101.png)

4. Update the translation in `Poedit` and commit the changes in git.

