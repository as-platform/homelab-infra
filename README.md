# homelab-infra

[Русская версия](README_RUS.md)

Ansible code for the home K3s cluster of as-platform. It turns bare nodes into a working cluster with one playbook.

## Quickstart

You need Ansible and the vault password in `~/.ansible-vault-pass`.

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml
```

## Features

- **Nodes:** installs packages and tunes the system.
- **Cluster:** installs K3s and Helm.
- **Registry:** gives the nodes access to Zot.
- **Access:** adds the cluster context to your kubeconfig.
- **Remote access:** makes the control plane node a Tailscale subnet router. The first login takes the auth key from `TS_AUTHKEY`.

## Usage

Set node addresses in `ansible/inventory/hosts.yml`. Role defaults are in `ansible/roles/*/defaults/main.yml`.

## Structure

```text
ansible/
├── ansible.cfg
├── site.yml              # main playbook
├── requirements.yml      # Ansible collections
├── inventory/
│   ├── hosts.yml         # k3s_server / k3s_agent groups
│   └── group_vars/all.yml
└── roles/
    ├── common/           # basic node preparation
    ├── k3s/              # K3s installation and configuration
    ├── helm/             # Helm installation
    ├── registries/       # access of the node to the Zot registry
    └── tailscale/        # Tailscale subnet router
```

## License

[MIT](LICENSE)
