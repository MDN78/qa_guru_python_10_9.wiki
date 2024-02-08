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

### Установка Allure вручную

[Актуальная версия Allure](https://repo.maven.apache.org/maven2/io/qameta/allure/allure-commandline/)

1) качаем архив allure-commandline-2.20.1.zip

2) Разархивируем в корень проекта, получаем папку allure-2.20.1

3) Переименовываем для удобства папку allure-2.20.1 в allure

Аллюр по быстрому готов, теперь запускать отчет можно из корня проекта командой (если папка с результатами в allure-result и она в корне проекта):

Mac: `allure/bin/allure serve`

Win: `allure/bin/allure.bat serve`

### Вариант чуть сложнее, но один раз сделал, и будет работать всегда (начиная с п.3 примерно так делают установщики аллюра):


1) как п.1 в аллюр по быстрому

2) как п.2 в аллюр по быстрому

3) разархивируем куда тебе удобно

4) прописываем в переменную окружения PATH полный путь до папки allure/bin/ в которой лежат исполняемые файлы allure для Mac и allure.bat для Win

Например путь для Mac: `/Users/User_name/PythonProject/tests_demoqa/allure/bin`

Теперь запускать отчет можно из корня проекта командой (если папка с результатами в allure-result и она в корне проекта):

Mac: `allure serve`

Win: `allure.bat serve`
