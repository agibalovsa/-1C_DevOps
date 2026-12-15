# Nginx

[**Nginx**](https://nginx.org/ru/) - высокопроизводительный веб-сервер и обратный прокси, созданный Игорем Сысоевым и развиваемый компанией Nginx, Inc. (F5). В стеке используется для TLS-терминации и публикации внутренних сервисов: GitLab, SonarQube, OpenSearch, Portainer, PlantUML и других.

## Сборка образа

Аргументы сборки перечислены в файле [.arg.tmpl](build/.arg.tmpl).

> [!NOTE]
> Итоговый образ собирается локально; тег `NGINX_TAG` задаётся при сборке. Базовый образ `NGINX_REPO:NGINX_VERSION` загружается из внешнего реестра.

### Значимые аргументы сборки

- `NGINX_REPO`    - репозиторий базового образа (по умолчанию `nginx`).
- `NGINX_VERSION` - версия базового образа (по умолчанию `latest`).
- `NGINX_TAG`     - локальный тег собираемого образа.

## Создание контейнера

Все переменные перечислены в файле [.env.tmpl](compose/.env.tmpl).

### Значимые переменные среды

- `NGINX_TAG`         - тег локально собранного образа Nginx (см. [«Сборка образа»](#сборка-образа)).
- `NGINX_SERVER_NAME` - имя сервера (`server_name`).
- `CA_*`, `APTLY_*`, `GITLAB_*`, `SONAR_*`, `OPENSEARCH_*`, `OPENSEARCH_DASHBOARD_*`, `PORTAINER_*`, `PLANTUML_*`, `DRAWIO_*`, `OC_*`, `OC_REPO_*`, `NEXTCLOUD_*` - параметры upstream-сервисов: `PROTOCOL`, `URL`, `PORT`, `LOCAL`.
- `DOCKER_REGISTRY_URL`, `DOCKER_REGISTRY_PORT` - адрес и порт Docker Registry.
