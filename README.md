# Pytest + Test IT + GitHub Actions и Jenkins

Автотесты на pytest можно запускать из Test IT через GitHub Actions или Jenkins. В окне запуска выберите вебхук нужной CI-системы. Обе отправляют результаты и ссылку на свою сборку через [testit-adapter-pytest](https://github.com/testit-tms/adapters-python/tree/main/testit-adapter-pytest).

**Проект в Test IT:** [team-0tm5.testit.software/projects/42/autotests](https://team-0tm5.testit.software/projects/42/autotests)

## GitHub Actions

1. Test IT отправляет webhook в GitHub — событие `repository_dispatch` с типом `run-tests`.
2. Запускается workflow [.github/workflows/.github-ci.yml](.github/workflows/.github-ci.yml).
3. Тесты выполняются через `pytest --testit`, результаты загружаются в Test IT.
4. К прогону в Test IT прикрепляется ссылка на пайплайн GitHub Actions (`actions/runs/<run_id>`).

### Режимы запуска

Режим задаётся полем `adapter_mode` в webhook.

| `adapter_mode` | Что происходит | Имя прогона |
|---|---|---|
| `0` | Результаты пишутся в существующий прогон, `test_run_id` берётся из webhook. Sync-storage запускается в workflow. | `GitHub Actions (adapterMode=0)` |
| `2` | Адаптер сам создаёт новый прогон, `test_run_id` не передаётся. | `GitHub Actions (adapterMode=2)` |

### Данные из webhook

```json
{
  "event_type": "run-tests",
  "client_payload": {
    "adapter_mode": "0",
    "url": "https://team-0tm5.testit.software",
    "project_id": "<id проекта>",
    "configuration_id": ["<id конфигурации>"],
    "test_run_id": "<id прогона, только для adapter_mode=0>"
  }
}
```

### Секреты репозитория

| Секрет | Назначение |
|---|---|
| `TMS_PRIVATE_TOKEN` | Приватный токен пользователя Test IT |

## Подключение Jenkins

### 1. GitHub

Добавьте [Jenkinsfile](Jenkinsfile) в корень ветки `main` репозитория `truetechsup/pytest`. Jenkins будет читать эту ветку при запуске. Для закрытого репозитория выдайте Jenkins доступ на чтение, например через SSH deploy key с выключенным **Allow write access**. Событие запуска приходит из Test IT напрямую в Jenkins.

### 2. Jenkins

1. В **Manage Jenkins → Plugins** проверьте наличие **Pipeline**, **Git**, **Credentials Binding** и **Generic Webhook Trigger**. Последний принимает тот же JSON, который уже отправляет вебхук GitHub Actions. [Документация плагина](https://plugins.jenkins.io/generic-webhook-trigger/)
2. В **Manage Jenkins → Nodes → ваш Linux-агент → Configure → Labels** добавьте метку `linux`. Пайплайн рассчитан на Linux x86_64 с glibc (например, Debian), Git, Bash, `curl`, `tar` и `gzip`. При каждой сборке задача скачивает uv и Python 3.13 в каталог `.tools` своей рабочей директории и устанавливает зависимости в `.venv`. Этот же агент можно использовать для Java-проектов. Агенту нужен доступ к репозиторию, GitHub Releases, PyPI и серверу Test IT. На агенте должен быть свободен локальный TCP-порт `49152` для sync-storage. Сборки этой задачи Jenkins выполняет по очереди.
3. В **Manage Jenkins → Credentials** или в папке задачи создайте две записи **Secret text**. В поле **ID** укажите имена из таблицы.

   | ID | Что записать в Secret |
   |---|---|
   | `TMS_PRIVATE_TOKEN` | Приватный API-токен Test IT с доступом к проекту и записи результатов. Укажите исходное значение токена. |
   | `testit-jenkins-webhook` | Отдельная случайная секретная строка для этой задачи. Её же вы укажете в заголовках обоих вебхуков Jenkins в Test IT. |

4. В **Manage Jenkins → System → Jenkins Location → Jenkins URL** укажите адрес, по которому пользователи Test IT смогут открыть сборку. Адрес вебхука Jenkins также должен быть доступен с сервера Test IT.
5. Создайте **New Item → Pipeline**. В блоке **Pipeline** выберите **Definition → Pipeline script from SCM**, **SCM → Git**. Для HTTPS укажите `https://github.com/truetechsup/pytest.git`. Для SSH используйте `git@github.com:truetechsup/pytest.git` и выберите Jenkins credential типа **SSH Username with private key** с пользователем `git`. Задайте **Branch Specifier** `*/main` и **Script Path** `Jenkinsfile`.
6. Сохраните задачу и один раз нажмите **Build Now**. В консоли должно появиться `Webhook registered. Start the tests from Test IT.` Этот запуск регистрирует триггер. В дальнейшем тесты запускает запрос из Test IT. [Регистрация триггера из Pipeline](https://plugins.jenkins.io/generic-webhook-trigger/#plugin-content-pipeline)

### 3. Test IT

В проекте откройте **Вебхуки → Создать** дважды. Назовите новые вебхуки **Jenkins — выбранные тесты (0)** и **Jenkins — все тесты (2)**. Оба вызывают одну задачу Jenkins. Для каждого укажите общие настройки из таблицы и своё тело запроса ниже. [Настройка вебхуков Test IT](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/)

| Поле | Значение |
|---|---|
| Событие и состояние | **Запуск автотестов**, **Запущен** |
| Метод и URL | `POST https://<адрес-Jenkins>/generic-webhook-trigger/invoke`. Если Jenkins доступен под префиксом, включите его в адрес, например `https://ci.example.org/jenkins/generic-webhook-trigger/invoke`. |
| Заголовок `Content-Type` | `application/json` |
| Заголовок `Authorization` | `Bearer <значение секрета testit-jenkins-webhook>` |
| Тело HTTP | **Отправлять пользовательский контекст**. Включите **Заменить системные параметры**. Для **Экранировать параметры** используйте настройку рабочего вебхука GitHub Actions. |

В шаблонах ниже `$CONFIGURATION_IDS` обозначает массив конфигураций. Перенесите запись значения `configuration_id` из вашего рабочего вебхука GitHub Actions, включая кавычки и скобки, если они там есть. После подстановки должно получиться `"configuration_id": ["<GUID>"]`. Выбирайте одну конфигурацию за запуск, поскольку оба пайплайна используют первый ID. Значение `$SERVER_URL` должно совпадать с `trustedUrl` в Jenkinsfile. Для этого проекта это `https://team-0tm5.testit.software`. [Переменные вебхуков Test IT](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/webhook-for-autotests.html)

#### Jenkins — выбранные тесты (0)

Jenkins запускает sync-storage. Адаптер отбирает тесты по конфигурации и ID прогона, созданного в интерфейсе Test IT, и записывает результаты в этот прогон.

```text
{
  "event_type": "run-tests",
  "client_payload": {
    "adapter_mode": "0",
    "url": "$SERVER_URL",
    "project_id": "$PROJECT_ID",
    "configuration_id": $CONFIGURATION_IDS,
    "test_run_id": "$TEST_RUN_ID"
  }
}
```

#### Jenkins — все тесты (2)

Адаптер запускает весь набор, поднимает sync-storage и создаёт отдельный прогон `Jenkins (adapterMode=2)`.

```text
{
  "event_type": "run-tests",
  "client_payload": {
    "adapter_mode": "2",
    "url": "$SERVER_URL",
    "project_id": "$PROJECT_ID",
    "configuration_id": $CONFIGURATION_IDS
  }
}
```

### 4. Проверка запуска

В библиотеке автотестов выберите один успешный тест, например с External ID `external_id_decorator_success`, и нажмите **Запустить автотесты**. Укажите одну конфигурацию и выберите ровно один вебхук. [Запуск из интерфейса Test IT](https://docs.testit.software/user-guide/autotests/launch-autotests-from-ui.html)

| Выбранный вебхук | Что проверить после запуска |
|---|---|
| **Jenkins — выбранные тесты (0)** | В прогоне из интерфейса появился результат выбранного теста. Ссылка **Jenkins pipeline** открывает эту сборку. |
| **Jenkins — все тесты (2)** | В списке прогонов появился отдельный `Jenkins (adapterMode=2)` с результатами полного набора и ссылкой на сборку. |
| Существующий вебхук GitHub Actions | В разделе Actions репозитория запустился workflow `Pytest`. |

Если сборка не появилась, откройте **Журнал вебхуков** в Test IT и проверьте ответ Jenkins. Если сборка выполнилась, откройте её **Console Output** и артефакты `pytest.log` и, для режима `0`, `service.log`. В репозитории есть тесты с намеренным `assert False`, поэтому при полном запуске ожидается красная сборка. Jenkins сохраняет код возврата pytest и ожидает синхронизацию результатов до 900 секунд даже при падении теста.

## Структура проекта

* **.github/workflows/.github-ci.yml** – workflow запуска тестов по webhook из Test IT
* **Jenkinsfile** – пайплайн для запуска тех же тестов на Linux-агенте Jenkins
* **tests/** – тесты
    * **test_annotations.py** – примеры [аннотаций testit-adapter-pytest](https://github.com/testit-tms/adapters-python/tree/main/testit-adapter-pytest#decorators)
    * **test_dependency.py** – примеры с [pytest-dependency](https://pytest-dependency.readthedocs.io/en/stable/usage.html#using-pytest-dependency)
    * **test_methods.py** – примеры [методов testit-adapter-pytest](https://github.com/testit-tms/adapters-python/tree/main/testit-adapter-pytest#decorators)
    * **test_steps.py** – примеры [шагов testit-adapter-pytest](https://github.com/testit-tms/adapters-python/tree/main/testit-adapter-pytest#decorators)
