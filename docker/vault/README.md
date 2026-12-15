# Vault

[**HashiCorp Vault**](https://developer.hashicorp.com/vault) — продукт компании HashiCorp для централизованного управления секретами, шифрования, выдачи сертификатов PKI и динамических учётных данных. В репозитории используется режим Vault Agent с файловым хранилищем и опциональным TLS.

## Сборка образа

Аргументы сборки перечислены в файле [.arg.tmpl](build/.arg.tmpl).

- `VAULT_VERSION` - версия образа Vault.
- `VAULT_TAG` - тег собираемого образа.

Конфигурация Vault находится в шаблоне `vault-config.hcl.tmpl`, конфигурация агента — в `agent-bootstrap.hcl`.

## Создание контейнера

Все переменные перечислены в файле [.env.tmpl](compose/.env.tmpl).

- `VAULT_TAG` - тег образа Vault.
- `VAULT_CACERT` - путь к корневому сертификату внутри контейнера (по умолчанию `/vault/certs/root_ca.crt`).
- `VAULT_TLS_ENABLED` - включить TLS (`true`/`false`, по умолчанию `false`).
- `VAULT_PORT` - порт Vault (по умолчанию `8200`).
- `VAULT_CLUSTER_PORT` - порт кластера (по умолчанию `8201`).
