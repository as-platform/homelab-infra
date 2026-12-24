# homelab-infra

[English version](README.md)

Ansible-код домашнего K3s-кластера as-platform. Одним плейбуком превращает чистые узлы в рабочий кластер.

## Быстрый старт

Нужны Ansible и пароль vault в `~/.ansible-vault-pass`.

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml
```

## Возможности

- **Узлы:** ставит пакеты и настраивает систему.
- **Кластер:** ставит K3s и Helm.
- **Registry:** даёт узлам доступ к Zot.
- **Доступ:** добавляет контекст кластера в kubeconfig.
- **Удалённый доступ:** делает control plane узел subnet router в Tailscale. Для первого входа auth key берётся из `TS_AUTHKEY`.

## Использование

Адреса узлов задайте в `ansible/inventory/hosts.yml`. Значения по умолчанию ролей — в `ansible/roles/*/defaults/main.yml`.

## Структура

```text
ansible/
├── ansible.cfg
├── site.yml              # основной плейбук
├── requirements.yml      # коллекции Ansible
├── inventory/
│   ├── hosts.yml         # группы k3s_server / k3s_agent
│   └── group_vars/all.yml
└── roles/
    ├── common/           # базовая подготовка узла
    ├── k3s/              # установка и настройка K3s
    ├── helm/             # установка Helm
    ├── registries/       # доступ узла к реестру Zot
    └── tailscale/        # subnet router в Tailscale
```

## Лицензия

[MIT](LICENSE)
