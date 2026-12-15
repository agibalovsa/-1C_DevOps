# OpenSearch

[**OpenSearch**](https://docs.opensearch.org/latest/) - открытая поисковая и аналитическая система, форк Elasticsearch 7.10, развиваемый Amazon Web Services (AWS) под лицензией Apache 2.0. Поддерживает полнотекстовый поиск, агрегации, кластеризацию и визуализацию через OpenSearch Dashboards.

Используются образы с [**Docker Hub**](https://hub.docker.com/u/opensearchproject): `opensearchproject/opensearch`, `opensearchproject/opensearch-dashboards`.

## Создание контейнера

Все переменные перечислены в файле [.env.tmpl](compose/.env.tmpl).

### Значимые переменные среды OpenSearch

> [!NOTE]
> Значения и правила определения переменных для кластера описаны в [документации](https://docs.opensearch.org/latest/tuning-your-cluster/).

- `OPENSEARCH_TAG`            - тег образа OpenSearch (по умолчанию *opensearchproject/opensearch:latest*).
- `OPENSEARCH_NODE_NAME`      - (обязательный) имя ноды OpenSearch.
- `OPENSEARCH_TYPE`           - (обязательный для одиночной ноды) значение `single-node`; для кластера оставить пустым.
- `OPENSEARCH_NODE_ROLE`      - (для кластера) роль, которую выполняет нода OpenSearch.
- `OPENSEARCH_CLUSTER_NAME`   - (для кластера) имя кластера.
- `OPENSEARCH_MANAGER_NODES`  - (для кластера) начальный массив имён нод кластера.
- `OPENSEARCH_SEED_HOSTS`     - (для кластера) массив IP-адресов или доменных имён нод кластера.
- `OPENSEARCH_JAVA_OPTS`      - параметры JVM (размер heap и др.).
- `OPENSEARCH_INITIAL_ADMIN_PASSWORD` - (обязательный) начальный пароль администратора.

> [!WARNING]
> Пароль администратора должен соответствовать [правилам безопасности](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/docker/#password-requirements).

Порты:

- `OPENSEARCH_API_PORT`     - порт хоста для связи с приложением по HTTP (по умолчанию `9200`).
- `OPENSEARCH_PERFMON_PORT` - порт сбора информации о производительности (по умолчанию `9600`).

### Значимые переменные среды OpenSearch Dashboards

- `OPENSEARCH_DASHBOARD_TAG`   - тег образа OpenSearch Dashboards (по умолчанию *opensearchproject/opensearch-dashboards:latest*).
- `OPENSEARCH_DASHBOARD_HOSTS` - массив IP-адресов или доменных имён нод, подключаемых к Dashboards.
- `SERVER_REWRITEBASEPATH`     - используется совместно с `SERVER_BASEPATH`: `true`, если путь переопределён.
- `SERVER_BASEPATH`            - дополнительный путь в составе URL-адреса сервиса. Например, `/dashboard` для <http://test.ru/dashboard>.

Порты:

- `OPENSEARCH_DASHBOARD_PORT` - порт хоста для связи с Dashboards по HTTP (по умолчанию `5601`).

### Пример .env для режима single-node

```yml
OPENSEARCH_TAG="opensearchproject/opensearch:latest"
OPENSEARCH_HOSTNAME="opensearch"
OPENSEARCH_NAME="opensearch"
OPENSEARCH_DASHBOARD_TAG="opensearchproject/opensearch-dashboards:latest"
OPENSEARCH_DASHBOARD_HOSTNAME="opensearch-dashboards"
OPENSEARCH_DASHBOARD_NAME="opensearch-dashboards"
OPENSEARCH_NODE_NAME="opensearch-node"
OPENSEARCH_TYPE="single-node"
OPENSEARCH_INITIAL_ADMIN_PASSWORD="ThzhO3Bvhjt5mTXWR8entRV1IMQp_v"
OPENSEARCH_NODE_ROLE=""
OPENSEARCH_CLUSTER_NAME=""
OPENSEARCH_MANAGER_NODES=""
OPENSEARCH_SEED_HOSTS=""
OPENSEARCH_DASHBOARD_HOSTS='[ "https://opensearch:9200" ]'
OPENSEARCH_LOG_SIZE="100M"
OPENSEARCH_API_PORT="9200"
OPENSEARCH_PERFMON_PORT="9600"
OPENSEARCH_DATA_VOL="opensearch-data"
OPENSEARCH_CONFIG_VOL="opensearch-config"
OPENSEARCH_DASHBOARD_PORT="5601"
```

> [!NOTE]
> Примеры compose-файлов для запуска OpenSearch в режиме кластера можно посмотреть в [документации](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/docker/).
