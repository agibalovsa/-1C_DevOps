# 1C-DevOps

## Описание

В данном репозитории находятся файлы настроек для создания Docker-образов и развёртывания Docker-контейнеров приложений, относящихся к разработке на платформах 1С:Предприятие, 1С:Элемент и 1С:Исполнитель, а также сопутствующих инфраструктурных сервисов. Каждый каталог приложения содержит собственный `README.md` с описанием, значимыми параметрами и ссылками на шаблоны.

## Структура репозитория

- build_deb - каталог, в котором находятся скрипты сборки deb-пакетов.
- choco - каталог, в котором находятся скрипты сборки choco-пакетов.
- doc - статьи с примерами использования скриптов репозитория.
- docker - каталог для работы с Docker.
  - `<application>` - каталоги приложений (`1c`, `1c-element`, `nginx`, `postgres` и др.), в каждом из которых размещён `README.md` с описанием.
    - build - файлы описания сборки Docker-образов:
      - dockerfile - основной файл описания сборки Docker-образа;
      - context - каталог со скриптами установки приложений, вызываемыми из dockerfile;
      - context/distr - каталог с установочными файлами на время сборки в режиме `install_from_file`;
      - .arg.tmpl - шаблон файла аргументов сборки образа;
      - docker-build.sh - шаблон скрипта запуска сборки Docker-образа;
      - entrypoint.sh - скрипт-точка-входа, описывающий поведение контейнера при запуске;
      - прочие скрипты и настройки, передаваемые в Docker-образ.
    - compose - файлы описания параметров развёртывания контейнера:
      - common-compose.yml - базовые настройки запуска контейнера в режимах *compose* или *stack* (Swarm);
      - docker-compose.yml - запуск контейнера в режиме *compose*;
      - docker-stack.yml - запуск контейнера в режиме *stack* (Swarm);
      - .env.tmpl - шаблон файла интерполирующих переменных запуска контейнера;
      - *config.tmpl - шаблоны файлов конфигурации для docker config;
      - *secret.tmpl - шаблоны файлов секретов для docker secret.
  - common_context - общие скрипты и настройки для `build` и `compose`.
  - init.sh - скрипт инициализации пользовательских проектов сборки и запуска контейнеров.
  - users - динамически создаваемый каталог с пользовательскими настройками сборки и запуска контейнеров.
- .gitignore - сюда помещены:
  - .env
  - .arg
  - users
- .gitmodules - подключен подмодуль для сборки контейнера aptly

## Системные настройки для работы репозитория

- Необходимо установить docker <https://docs.docker.com/engine/install/debian/#install-using-the-repository>.
- Необходимо установить расширенную программу envsubst.

> [!WARNING]
> Без этой программы будет не совсем корректно работать скрипт `init.sh` (см. [«Порядок работы с репозиторием»](#порядок-работы-с-репозиторием))
  
  ```bash
  curl -L https://github.com/a8m/envsubst/releases/download/v1.2.0/envsubst-`uname -s`-`uname -m` -o envsubst
  chmod +x envsubst
  mv envsubst /usr/local/bin
  envsubst
  ```

- Необходимо установить расширенную программу yq.

> [!WARNING]
> Без этой программы не будет работать скрипт dialog_lib.sh
  
  ```bash
  curl -L https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64 -o /usr/local/bin/yq
  chmod +x /usr/local/bin/yq
  yq -V
  ```

- Необходимо проверить, что установлено приложение dialog

- Необходимо настроить локализацию

  ```bash
  locale-gen ru_RU.UTF-8
  dpkg-reconfigure locales --frontend=noninteractive
  update-locale LANG=ru_RU.UTF-8
  ```

  При необходимости привязать параметры локализации к консоли

  ```bash
  echo 'export LC_ALL=ru_RU.UTF-8' >> ~/.bashrc
  ```

- Рекомендуемая версия curl не ниже 7.88.1

  ```bash
  curl -V
  ```

- Рекомендуемая версия dialog не ниже 1.3-20201126

  ```bash
  dialog --version
  ```

## Порядок работы с репозиторием

- **Инициализация**

  Для создания образа или запуска контейнера необходимо инициализировать каталог с пользовательскими настройками с помощью скрипта docker/init.sh.
  При запуске скрипта открывается окно, в котором необходимо:

  - Задать имя проекта.
  - Выбрать тип проекта (*проект выбирается нажатием пробела*):
    - `build` - сборка Docker-образа;
    - `compose` - запуск контейнеров через Docker Compose;
    - `stack` - развёртывание стека в Docker Swarm.
  - Выбрать приложение из списка доступных (*приложение выбирается нажатием пробела*).
  - Для проектов типа `compose` и `stack` для некоторых приложений выйдет окно дополнительных настроек для выбора дополнений функционала развёртываемого стека:
    - дополнительные файлы compose и сопутствующие им файлы настроек;
    - такие дополнения возможны для приложений `fluent-bit` и `sonarqube`.
  - После задания настроек проекта в каталоге `docker/users` (добавлен в `.gitignore`) создадутся:
    - скрипты сборки образа;
    - обобщённый файл аргументов со значениями для сборки;
    - скрипты развёртывания контейнера;
    - обобщённый файл переменных со значениями для настроек контейнера.

- **Сборка образа**

  Для создания образа необходимо задать переменные сборки. Для этого необходимо:

  - Задать значения переменных через файл `docker/users/builds/common_context/.arg`. Переменные не обязательны для заполнения.

    - `ROOT_CERTS` - URL ссылки к корневым сертификатам, которые необходимо прописать в образе. Задаются через пробел или перенос строки.

      > **Например**:
      >
      > ROOT_CERTS="http://demo_org.ru/public_certs/demo_org-ca.crt http://demo_org.ru/public_certs/demo_org-intermediate.crt"

    - `REGISTRY` - путь к репозиторию создаваемых docker образов (без http, "/" на конце). Если не используется, то нужно оставить пустым.

      > **Например**:
      >
      > REGISTRY="demo_org.ru:5000/"

    - `TZ` - текущий часовой пояс.

      > **Например**:
      >
      > TZ="Europe/Samara"

    - `APTLY_REPO_NAME` - имя apt репозитория.
    - `APTLY_REPO_LOGIN` - логин к apt репозиторию.
    - `APTLY_REPO_PASSWORD` - пароль к apt репозиторию.

      > **Например**:
      >
      > APTLY_REPO_NAME="https://demo_org.ru/repo/"
      >
      > APTLY_REPO_LOGIN="login"
      >
      > APTLY_REPO_PASSWORD="password"

  - Перейти в каталог `docker/users/builds/<project_name>`.
  - Задать значения переменных в файле `.arg` (в шаблоне `.arg.tmpl` даны подсказки по заполнению тегов).

    - `OS_TAG` - тег образа операционной системы, выбираемой за основу. Если тег не указать, берётся ОС из `dockerfile`.
      - Рекомендуется сначала собрать образ ОС с предустановленными приложениями и русским языком из шаблона "OS System" (docker/os/linux_deb/build/dockerfile), и передать в переменную `OS_TAG` имя этого образа.
    - `INSTALL_MODE` - Переменная режима установки. Можно задать 3 значения:
      - `install_from_file` - режим установки из файла.
        - `INSTALL_FILES` - имена устанавливаемых файлов, перечисленные через пробел или перенос строки. Файлы необходимо поместить в каталог `docker/users/builds/<project_name>/distr`.
          > **Например**:
          >
          > INSTALL_FILES="licenceserver-3.0.39-12400.amd64.deb licenceaddin-3.0.39-12400.amd64.deb"
      - `install_from_repo` - режим установки из реестра пакетов. Если в вашей инфраструктуре настроен apt-репозиторий, из которого можно получить нужные пакеты. Параметры аутентификации для apt-репозитория задаются в `docker/users/builds/common_context/.arg`.
        - `APTLY_REPO_COMPONENTS` - параметры публикации пакетов во внешнем репозитории, которые указываются в разделе `Components` в файле `/etc/apt/sources.list`.
        - `INSTALL_PACKS` - имена устанавливаемых пакетов с указанной версией, перечисленные через пробел или перенос строки.
          > **Например**:
          >
          > APTLY_REPO_COMPONENTS=
          > INSTALL_PACKS="licenceserver=3.0.39.12400 licenceaddin=3.0.39.12400"
      - `install_from_url`  - режим получения пакетов осуществляется по URL ссылке.
        - `INSTALL_URLS` - URL ссылки для получения пакетов, перечисленные через пробел или перенос строки.
          > **Например**:
          >
          > INSTALL_URLS="https://licencecenter.ru/downloads/licence/3.0/3.0.39.12400/licence-3.0.39.12400.deb.amd64.zip"
    - Прочие переменные.
    - `*_TAG` - переменная тега собираемого образа (например, `OC_TAG`, `OC_ANS_TAG`) в большинстве случаев генерируется автоматически в `.arg` по другим заданным переменным.

  - Запустить сборку с помощью скрипта `docker-build.sh`.
    > В случае режима `install_from_file` файлы из каталога `docker/users/builds/<project_name>/distr` на время сборки образа будут скопированы в каталог `context` соответствующего шаблона образа.

- **Развертывание контейнера в режиме compose**

  - Перейти в каталог `docker/users/compose/<project_name>`.
  - Задать значения переменных в файле `.env`.
  - Развернуть среду с помощью скрипта `docker-compose-up.sh`.
  - Проанализировать логи с помощью скрипта `docker-compose-logs.sh`.
  - Свернуть среду с помощью скрипта `docker-compose-down.sh`.

- **Развёртывание в режиме stack (Docker Swarm)**

  - Перейти в каталог `docker/users/stack/<project_name>`.
  - Задать значения переменных в файле `.env`.
  - Развернуть стек с помощью скрипта `docker-stack.sh`.
  - Свернуть стек с помощью скрипта `docker-stack-rm.sh`.

## Порядок работы с Portainer

- Запуск осуществляется через web-интерфейс платформы для управления контейнерами Portainer.
- В настройках запуска можно указать как один compose файл, так и несколько.
  - > При этом указание файла `common-compose.yml` **обязательно**, там находятся основные параметры сервиса
- Список параметров запуска приложения и значения переменных среды можно получить из файлов `.env.tmpl`.

> [!WARNING]
> В настройках переменных среды в диалоговом окне Portainer ОБЯЗАТЕЛЬНО убрать все кавычки, которые есть в `.env.tmpl`. Унификация этого вопроса исследуется.

## Особенности оформления dockerfile

### Монтирование скриптов

```dockerfile
RUN --mount=from=context,target=/context
```

Чтобы не передавать скрипты в образ с помощью секции `COPY` монтируется каталог со скриптами в секции `RUN` с помощью параметра `--mount`. Благодаря чему, уменьшается число слоев.

### Без лишних вопросов

```dockerfile
ARG DEBIAN_FRONTEND=noninteractive
```

Переменная среды `DEBIAN_FRONTEND` выставляется в неинтерактивный режим, чтобы избежать предупреждений вида:
*TERM is not set, so the dialog frontend is not usable.*

## Развитие репозитория

Репозиторий на текущем этапе развития не претендует на полноту описания. Его развитие будет идти по мере изучения новых механизмов и оптимизации изученных раннее. За любую помощь в дополнении или развития текущих файлов настроек автор репозитория будет очень благодарен.

## Содержание

- Платформы 1С
  - [1C:Enterprise](docker/1c/README.md)
  - [1C:ANS](docker/1c-ans/README.md)
  - [1C:Enterprise.Element](docker/1c-element/README.md)
  - [1C:Enterprise.Element Script](docker/1c-element-script/README.md)
- Разработка
  - [GitLab](docker/gitlab-ce/README.md)
  - [SonarQube](docker/sonarqube/README.md)
  - [Nexus Repository Manager](docker/nexus/README.md)
  - [OneScript](docker/oscript/README.md)
  - [Vanessa Automation](docker/vanessa-automation/README.md)
  - [Opencode proxy](docker/opencode/proxy/README.md)
- Инфраструктура
  - [Portainer](docker/portainer/README.md)
  - [Nginx](docker/nginx/README.md)
  - [Docker Registry](docker/docker-registry/README.md)
  - [Vault](docker/vault/README.md)
  - [Step CA CLI](docker/step-ca-cli/README.md)
  - [Базовые образы ОС](docker/os/README.md)
  - [Общие настройки](docker/common_context/README.md)
  - [Deb Builder](docker/deb-builder/README.md)
- Базы данных и поиск
  - [PostgreSQL](docker/postgres/README.md)
  - [MSSQL Server](docker/mssql/README.md)
  - [OpenSearch](docker/opensearch/README.md)
  - [Fluent Bit](docker/fluent-bit/README.md)
- Лицензирование
  - [HASP](docker/hasp/README.md)
  - [SLC](docker/slc/README.md)
- Сборка и утилиты
  - [JDK](docker/jdk/README.md)
  - [OpenSSL](docker/openssl/README.md)
  - [ImageMagick](docker/imagick/README.md)
  - [Diagrams](docker/diagrams/README.md)
