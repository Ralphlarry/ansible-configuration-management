# EpicBook Full Deployment Playbook

## Overview

A five-play Ansible playbook that provisions a complete EpicBook Node.js application on Ubuntu: system packages, Node.js runtime, application clone and dependencies, Nginx reverse proxy, and a live health check verification.

## Files

```
03-epicbook-playbook/
├── epicbook-deploy.yml   — 5-play deployment playbook
├── inventory.ini         — target hosts
├── group_vars/
│   └── web.yml           — group variables (db host, app config)
└── templates/
    └── env.j2            — .env file template
```

## Configure Variables

Create `group_vars/web.yml`:

```yaml
db_host: your-rds-endpoint.rds.amazonaws.com
db_name: epicbook
db_user: admin
db_password: "{{ vault_db_password }}"   # use Ansible Vault for secrets
```

Create an Ansible Vault for secrets:

```bash
ansible-vault create group_vars/vault.yml
# Inside, add:
# vault_db_password: YourStrongPassword123!
```

## Run the Playbook

```bash
# Dry run
ansible-playbook -i inventory.ini epicbook-deploy.yml --check

# Apply (with vault password prompt)
ansible-playbook -i inventory.ini epicbook-deploy.yml --ask-vault-pass
```

---

## Key Learnings

- `template` module renders Jinja2 (`.j2`) files with variable substitution before copying — use it for config files that vary by environment
- Ansible Vault encrypts sensitive variables — `{{ vault_db_password }}` in `group_vars/web.yml` is resolved from the encrypted vault file
- `retries: 5` and `delay: 5` on the health check give the app time to start before asserting success
- `git` module with `force: yes` ensures the repo is always at the specified version — useful for idempotent re-deployments
