# Portainer

[**Portainer**](https://docs.portainer.io/) - платформа управления контейнерами Docker, Docker Swarm и Kubernetes от компании Portainer.io. Предоставляет веб-интерфейс для развёртывания стеков, просмотра логов, образов и томов; включает агент для подключения удалённых узлов.

## Создание контейнера

Все переменные перечислены в файле [.env.tmpl](compose/.env.tmpl).

### Значимые переменные среды

- `PORTAINER_TAG`       - тег образа [**Portainer**](https://hub.docker.com/r/portainer/portainer-ce/tags) (по умолчанию *portainer/portainer-ce:lts*).
- `PORTAINER_AGENT_TAG` - тег образа агента (по умолчанию *portainer/agent:lts*).

Порты:

- `PORTAINER_AGENT_PORT`    - порт хоста для связи с агентом (по умолчанию `9001`).
- `PORTAINER_HTTPS_PORT`    - порт хоста для связи с приложением по HTTPS (по умолчанию `9443`).
- `PORTAINER_HTTP_PORT`     - порт хоста для связи с приложением по HTTP (по умолчанию `9000`).
- `PORTAINER_KUBERNET_PORT` - порт хоста для интеграции с **Kubernetes** (по умолчанию `8000`).
