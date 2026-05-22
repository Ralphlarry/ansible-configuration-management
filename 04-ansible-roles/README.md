# Ansible Roles — Reusable Configuration Components

## Overview

Roles are the standard way to organise Ansible automation for reuse. Each role handles one concern: `common` (system baseline), `nginx` (web server), `epicbook` (application). The playbook composes them — a host gets all three by listing all three roles. Individual roles can be reused in other playbooks without modification.

## Role Structure

```
04-ansible-roles/
├── site.yml                  — top-level playbook
├── inventory.ini
└── roles/
    ├── common/
    │   ├── tasks/main.yml    — system update, baseline packages
    │   ├── handlers/main.yml
    │   └── vars/main.yml
    ├── nginx/
    │   ├── tasks/main.yml    — install, configure, enable Nginx
    │   ├── handlers/main.yml — reload nginx handler
    │   ├── templates/
    │   │   └── nginx.conf.j2
    │   └── vars/main.yml
    └── epicbook/
        ├── tasks/main.yml    — clone, npm install, systemd unit
        ├── handlers/main.yml
        ├── templates/
        │   ├── env.j2
        │   └── epicbook.service.j2
        └── vars/main.yml
```

## Top-Level Playbook

```yaml
# site.yml
---
- name: Configure all web servers
  hosts: web
  become: true
  roles:
    - common
    - nginx
    - epicbook
```

## Run

```bash
# Full deployment
ansible-playbook -i inventory.ini site.yml

# Run only the nginx role
ansible-playbook -i inventory.ini site.yml --tags nginx

# Run only common role on a single host
ansible-playbook -i inventory.ini site.yml --limit web1 --tags common
```

---

## Role: common

```yaml
# roles/common/tasks/main.yml
---
- name: Update all packages
  apt:
    upgrade: dist
    update_cache: yes
  when: ansible_os_family == "Debian"

- name: Install baseline packages
  apt:
    name:
      - curl
      - git
      - htop
      - unzip
      - python3-pip
    state: present
  when: ansible_os_family == "Debian"

- name: Set timezone to UTC
  timezone:
    name: UTC
```

## Role: nginx

```yaml
# roles/nginx/tasks/main.yml
---
- name: Install Nginx
  apt:
    name: nginx
    state: present

- name: Deploy Nginx configuration
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/epicbook.conf
    mode: '0644'
  notify: Reload nginx

- name: Remove default site
  file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  notify: Reload nginx

- name: Validate Nginx config
  command: nginx -t
  changed_when: false

- name: Enable and start Nginx
  service:
    name: nginx
    state: started
    enabled: yes
```

```yaml
# roles/nginx/handlers/main.yml
---
- name: Reload nginx
  service:
    name: nginx
    state: reloaded
```

## Role: epicbook

```yaml
# roles/epicbook/tasks/main.yml
---
- name: Clone application repository
  git:
    repo: "{{ epicbook_repo }}"
    dest: "{{ epicbook_dir }}"
    version: main
    force: yes

- name: Install npm dependencies
  npm:
    path: "{{ epicbook_dir }}"
    state: present

- name: Deploy .env file
  template:
    src: env.j2
    dest: "{{ epicbook_dir }}/.env"
    mode: '0600'
    owner: www-data
  notify: Restart epicbook

- name: Deploy systemd unit
  template:
    src: epicbook.service.j2
    dest: /etc/systemd/system/epicbook.service
    mode: '0644'
  notify:
    - Reload systemd
    - Restart epicbook

- name: Enable and start epicbook service
  service:
    name: epicbook
    state: started
    enabled: yes
```

```yaml
# roles/epicbook/handlers/main.yml
---
- name: Reload systemd
  systemd:
    daemon_reload: yes

- name: Restart epicbook
  service:
    name: epicbook
    state: restarted
```

```ini
# roles/epicbook/templates/epicbook.service.j2
[Unit]
Description=EpicBook Node.js Application
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory={{ epicbook_dir }}
ExecStart=/usr/bin/node server.js
Restart=on-failure
RestartSec=5
EnvironmentFile={{ epicbook_dir }}/.env

[Install]
WantedBy=multi-user.target
```

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| Starting app with `node server.js &` in a task | Systemd unit (`epicbook.service.j2`) managed by the `service` module | Background processes started with `&` do not survive reboots and are invisible to `systemctl`. A systemd unit gives you `systemctl status epicbook`, automatic restart on failure, and boot persistence. |
| `ansible_user` inline per host in inventory | `[web:vars]` group variable block | As corrected in `01-adhoc-commands` — group vars is the correct place for variables that apply to all hosts in a group. |

---

## Key Learnings

- Roles enforce the single-responsibility principle — one role, one concern. This makes them testable and reusable.
- `notify` across roles works: the `epicbook` role can notify `Reload nginx` if the handler is defined in the `nginx` role and included in the same play
- Systemd units are the production-standard way to manage long-running Node.js processes — not `nohup`, not `&`, not PM2 alone (PM2 can generate a systemd unit, which is acceptable too)
- `--tags` let you run specific roles without re-running the entire playbook — essential for large-scale configuration management
- Variables in `roles/*/vars/main.yml` are high-priority — they override group vars and host vars. Use `defaults/main.yml` for overridable defaults, `vars/main.yml` for role-internal constants.
