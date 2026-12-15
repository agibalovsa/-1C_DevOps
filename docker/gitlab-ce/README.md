# GitLab

[**GitLab**](https://docs.gitlab.com/) - веб-платформа жизненного цикла DevOps от компании GitLab Inc. Объединяет систему управления репозиториями Git, вики, отслеживание ошибок, CI/CD, реестр пакетов и контейнеров, а также средства безопасности и мониторинга.

## Сборка образа

### GitLab Auto MR

Аргументы сборки перечислены в файле [.arg.tmpl](build/gitlab-auto-mr/.arg.tmpl).

> [!NOTE]
> Тег `GITLAB_MR_TAG` (по умолчанию `gitlab-mr`) - локальный тег собираемого образа.

#### Значимые аргументы сборки GitLab Auto MR

- `GITLAB_MR_TAG` - локальный тег собираемого образа (по умолчанию `gitlab-mr`).

## Создание контейнера

### Контейнер GitLab

Все переменные перечислены в файле [.env.tmpl](compose/gitlab/.env.tmpl).

#### Значимые переменные среды GitLab

- `GITLAB_TAG`          - тег образа GitLab CE (по умолчанию *gitlab/gitlab-ce:latest*).
- `GITLAB_EXTERNAL_URL` - внешний URL-адрес сервиса GitLab.
- `GITLAB_EMAIL`        - адрес электронной почты, с которого выполняется рассылка GitLab.

Порты:

- `GITLAB_HTTPS_PORT` - порт хоста для связи с приложением по HTTPS (по умолчанию `443`).
- `GITLAB_SSH_PORT`   - порт хоста для связи с приложением по SSH (по умолчанию `22155`).

### Контейнер GitLab Runner

Все переменные перечислены в файле [.env.tmpl](compose/gitlab-runner/.env.tmpl).

#### Значимые переменные среды GitLab Runner

- `GITLAB_RUNNER_TAG`     - тег образа runner (по умолчанию *gitlab/gitlab-runner:alpine*).
- `GITLAB_RUNNER_NETWORK` - имя сети runner (по умолчанию `gitlab_network`).
