# Nexus

[**Nexus Repository Manager**](https://help.sonatype.com/en/sonatype-nexus-repository.html) - менеджер репозиториев с открытым исходным кодом для хранения и управления артефактами (Maven, npm, Docker, PyPI и др.).

## Создание контейнера

Все переменные перечислены в файле [.env.tmpl](compose/.env.tmpl).

### Значимые переменные среды

- `NEXUS_TAG`               - тег [образа **Nexus**](https://hub.docker.com/r/sonatype/nexus3/tags) (по умолчанию *sonatype/nexus3:latest*).
- `NEXUS_CONTEXT`           - дополнительный путь в составе URL-адреса сервиса. Например, */nexus* для *<http://test.ru/nexus>*.
- `INSTALL4J_ADD_VM_PARAMS` - параметры JVM (размер heap, direct memory и пр.).

Порты:

- `NEXUS_HTTP_PORT`  - порт хоста для связи с приложением по HTTP-протоколу.
- `NEXUS_HTTPS_PORT` - порт хоста для связи с приложением по HTTPS-протоколу (по умолчанию HTTPS-коннектор Nexus не включён; требуется настроить `jetty-https.xml` в `configs/nexus.properties`).

## Конфигурация

Параметры Jetty настраиваются в файле [configs/nexus.properties](compose/configs/nexus.properties), он монтируется в `/nexus-data/etc/nexus.properties` через `nexus-config-compose.yml`.

> [!NOTE]
> Начальный пароль администратора генерируется при первом запуске и хранится в файле `/nexus-data/admin.password` внутри контейнера.
