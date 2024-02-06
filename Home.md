## Установка Allure - Windows

### Установить Scoop
Typical Installation
Run this command from a non-admin PowerShell to install scoop with default configuration, 

scoop will be install to ```C:\Users\<YOUR USERNAME>\scoop```.

```irm get.scoop.sh | iex```

### PowerShell
Открыть PowerShell (не как администратор) и командой установить allure - так установиться последняя версия

```scoop install allure```

После запуска тестов, для формирования отчетов - команда `allure serve allure_results` или с указанием пути где эта папка

### Документация Allure
[docs](https://allurereport.org/docs/#_installing_a_commandline)