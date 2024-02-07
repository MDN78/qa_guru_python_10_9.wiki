## Установка Allure - Windows
Осуществляется установкой двух пакетов - клиент на windows + библиотека в проекте через IDE
### Установить Scoop
Typical Installation
Run this command from a non-admin PowerShell to install scoop with default configuration, 

scoop will be install to ```C:\Users\<YOUR USERNAME>\scoop```.

```irm get.scoop.sh | iex```

### PowerShell
Открыть PowerShell (не как администратор) и командой установить allure - так установиться последняя версия

```scoop install allure```

### установка пакета через IDE 

- пакет `allure-pytest`

После запуска тестов, для формирования отчетов - команда `allure serve allure_results` или с указанием пути где эта папка

Можно прописать в файле `pytest.ini` как опцию запуска:

```
[pytest]
addopts =
    --alluredir=allure_results
    --clean-alluredir
```

где команда `--clean-alluredir` очищает папку с результатами предыдущих запусков тестов

Так же можно задать конкретную папку для генерации отчетов в том же параметре доп опций, пример:

`--alluredir=directory_name/allure_results`

### Документация Allure
[docs](https://allurereport.org/docs/#_installing_a_commandline)