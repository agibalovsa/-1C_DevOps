# SonarQube

[**SonarQube**](https://docs.sonarsource.com/) - платформа непрерывного анализа качества кода от компании SonarSource (открытая Community Edition и коммерческие редакции). Проверяет код на ошибки, уязвимости и code smells; в образ дополнительно включены русская локализация и плагины для языка 1С:Предприятие и работы с ветками.

## Сборка образа

Аргументы сборки перечислены в файле [.arg.tmpl](build/.arg.tmpl).

> [!NOTE]
> Тег собираемого образа `SONAR_TAG` формируется автоматически при сборке (`sonarqube/bsl:<SONAR_VERSION>-<BSL_PLUGIN_VERSION>`).

### Значимые аргументы сборки

- `SONAR_REPO`           - имя репозитория образов **SonarQube** (по умолчанию *sonarqube*).
- `SONAR_VERSION`        - версия [базового образа **SonarQube**](https://hub.docker.com/_/sonarqube/tags?name=community).
- `RUSSIAN_PACK_VERSION` - версия [плагина русификации **SonarQube**](https://github.com/1c-syntax/sonar-l10n-ru).
- `BSL_PLUGIN_VERSION`   - версия [плагина поддержки языка 1С:Предприятие 8 для **SonarQube**](https://github.com/1c-syntax/sonar-bsl-plugin-community).
- `BRANCH_PLUGIN_VERSION` - версия [плагина работы с ветками для **SonarQube**](https://github.com/mc1arke/sonarqube-community-branch-plugin).
- `ROOT_CERTS` - ссылки на корневые и промежуточные сертификаты внешних сервисов для фиксации в образе.
  Используется для интеграции по протоколу **HTTPS**, например, с **GitLab**:
  - если внешний сервис использует сертификаты внутреннего **PKI**;
  - если сертификаты доверенных центров отсутствуют в базовом образе **Linux**.

  Сертификаты должны быть доступны по URL-ссылкам, разделённым пробелом. Например:

  ```ini
  ROOT_CERTS="http://secure.globalsign.com/cacert/gsgccr6alphasslca2023.crt http://secure.globalsign.com/cacert/root-r6.crt"
  ```

## Создание контейнера

Все переменные перечислены в файле [.env.tmpl](compose/.env.tmpl).

### Значимые переменные среды

- `SONAR_TAG`         - тег образа (по умолчанию *sonarqube:lts-community*; для локально собранного образа - тег из раздела [«Сборка образа»](#сборка-образа)).
- `SONAR_WEB_CONTEXT` - дополнительный путь в составе URL-адреса сервиса. Например, `/sonarqube` для <http://test.ru/sonarqube>.
- `SONAR_JDBC_URL`    - строка подключения к БД (по умолчанию `jdbc:postgresql://postgres:5432/sonar`).
- `SONAR_JDBC_USERNAME`, `SONAR_JDBC_PASSWORD` - учётные данные для подключения к БД.

Порты:

- `SONAR_HTTP_PORT` - порт хоста для связи с приложением по HTTP (по умолчанию `9000`).
