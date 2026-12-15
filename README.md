# netbox

Self-hosted NetBird. `netbird_component=server` ставит на хост compose (traefik, server, dashboard, reverse-proxy) и пакет `netbird`. `tenant` приводит аккаунт к спискам групп, политик, маршрутов, DNS и сервисов. Этих списков в роли нет.

ansible-core 2.17. Коллекция в Galaxy не опубликована:

```
ansible-galaxy collection install -r requirements.yml
```

Для сервера ещё `community.docker` и `yc` на контроллере. Токен API берётся из `NETBIRD_API_TOKEN`. Адрес — `https://<netbird_domain>`, если не задан `NETBIRD_API_URL`.

Плей запускай на хосте, в чьих `host_vars` лежит конфигурация.

```yaml
- hosts: netbird
  tasks:
    - ansible.builtin.include_role:
        name: netbox
      vars:
        netbird_component: server
```

Тенант — тот же фрагмент с `netbird_component: tenant`.

Снаружи обязателен `netbird_domain`. Серверу ещё нужны `netbird_lockbox_name` и имена сертификатов в Certificate Manager (`netbird_server_cert_name`, `netbird_proxy_cert_name`; пустая строка — не качать). Сервисам тенанта нужен `netbird_proxy_target_id`. Образы, каталог `/opt/netbird`, сеть и `netbird_lockbox_keys` — в `defaults/main.yml`. Ключ агента из Lockbox попадает в fact `netbird_agent_setup_key`.

Группа без поля `peers` не меняется. `request_timeout` модуль не умеет: если поле задано, роль дописывает его PUT-ом, иначе новый таргет получает `1m0s`. Секрет setup key API показывает только при создании, роль кладёт его в `setup-keys.local.yml` (`0600`) рядом с плейбуком. Уже существующий сертификат не перезаписывается, для этого `-e netbird_refresh_certificates=true`. В правиле политики ставь `enabled: true`, у API дефолт `false`. Прокси без ACME и с одним файлом сертификата, `NB_PROXY_WILDCARD_CERT_DIR` на него не влияет.
