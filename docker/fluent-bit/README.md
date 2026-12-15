# Fluent Bit

[**Fluent Bit**](https://fluentbit.io/) - лёгкий и быстрый агент сбора, обработки и маршрутизации логов с открытым исходным кодом. Проект был создан в Treasure Data и входит в число graduated-проектов CNCF; поддерживает входные плагины, фильтры и отправку в OpenSearch, Elasticsearch и другие хранилища.

## Создание контейнера

Все переменные перечислены в файле [.env.tmpl](compose/.env.tmpl).

### Значимые переменные среды

- `FLUENTBIT_TAG` - тег образа (по умолчанию `fluent/fluent-bit`).

### Сбор журналов технологического журнала 1С

Для сбора технологического журнала 1С и отправки его в OpenSearch используется дополнительный compose-файл `oc-techlog-compose.yml`. Переменные перечислены в файле [.env.tmpl](compose/oc-tech-journal/.env.tmpl).

#### Значимые переменные среды технологического журнала 1С

- `FLUENTBIT_STDOUT` - вывод в stdout: `on`/`off` (по умолчанию `off`).
- `OPENSEARCH_HOSTNAME` - hostname OpenSearch (по умолчанию `opensearch`).
- `OPENSEARCH_API_PORT`   - порт OpenSearch API (по умолчанию `9200`).
- `OPENSEARCH_LOGIN`, `OPENSEARCH_PASSWORD` - учётные данные OpenSearch.
