# Docker Registry

[**Docker Registry**](https://distribution.github.io/distribution/) - открытая система хранения и распространения образов контейнеров Docker. Проект Distribution развивается сообществом и изначально создан компанией Docker, Inc.; поддерживает аутентификацию, TLS и работу в качестве локального реестра образов.

## Создание контейнера

Все переменные перечислены в файле [.env.tmpl](compose/.env.tmpl).

### Значимые переменные среды

- `DOCKER_REGISTRY_TAG`  - тег образа (по умолчанию *registry:latest*).
- `REGISTRY_HTTP_SECRET` - ключ для безопасного шифрования и подписи состояния загрузок (HTTP chunked uploads).
- `OTEL_TRACES_EXPORTER` - стандартный параметр [OpenTelemetry (OTel)](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/), определяющий получателя данных трассировки. Значение `none` отключает телеметрию.

Порты:

- `DOCKER_REGISTRY_PORT` - порт хоста для связи с HTTP-портом приложения (по умолчанию `5000`).
