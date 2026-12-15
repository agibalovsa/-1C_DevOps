# PostgreSQL

[**PostgreSQL**](https://www.postgresql.org/) - свободная объектно-реляционная СУБД, развиваемая сообществом PostgreSQL Global Development Group под лицензией PostgreSQL. **Postgres Pro** - российская коммерческая сборка PostgreSQL от компании Postgres Professional с дополнительными возможностями, включая версию для 1С:Предприятие.

## Сборка образа

Аргументы сборки перечислены в файле [.arg.tmpl](build/.arg.tmpl).

> [!NOTE]
> Тег собираемого образа `PG_TAG` формируется автоматически при сборке (`1c/postgres:<версия>`).

### Значимые аргументы сборки

- `PG_MAJOR_VERSION` - мажорная версия PostgreSQL (например, `17`).
- `PG_VERSION`       - полная версия пакета (например, `17.8` для Postgres Pro или `17.8-1.pgdg12+1` для PostgreSQL).
- `PG_MANUFACTURER`  - производитель: `Postgres pro` или `Postgres`.
- `PG_PATH`          - путь к каталогу данных.
- `PG_BIN_PATH`      - путь к исполняемым файлам PostgreSQL.
- `PG_SHARE_PATH`    - путь к разделяемым файлам PostgreSQL.
- `PG_RU`            - признак русскоязычной сборки (`1` - Postgres Pro, `0` - PostgreSQL).

## Создание контейнера

Все переменные перечислены в файле [.env.tmpl](compose/.env.tmpl).

### Значимые переменные среды

- `POSTGRES_TAG`       - тег локально собранного образа PostgreSQL (см. [«Сборка образа»](#сборка-образа)).
- `POSTGRES_USER`      - имя пользователя PostgreSQL.
- `POSTGRES_PASSWORD`  - пароль пользователя PostgreSQL.
- `POSTGRES_DATA_PATH` - путь к каталогу данных внутри контейнера (`/var/lib/postgresql/data` для PostgreSQL, `/var/lib/pgpro/1c-${PG_MAJOR_VERSION}/data` для Postgres Pro).

Порты:

- `POSTGRES_PORT` - порт хоста для связи с PostgreSQL (по умолчанию `5432`).
