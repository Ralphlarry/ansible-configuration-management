# Ansible — Configuration Management

> Automate server configuration at scale: ad-hoc commands for immediate tasks, multi-play playbooks for structured deployments, and role-based organisation for reusable, production-quality automation.

Part of the **DMI Cohort 2** internship — [DevOps Micro Internship by Pravin Mishra](https://pravinmishra.com/dmi)

---

## Projects

| # | Project | Focus | Level |
|---|---------|-------|-------|
| [01](./01-adhoc-commands/) | Ad-Hoc Commands — Immediate Server Tasks | ansible CLI | Beginner |
| [02](./02-nginx-playbook/) | Nginx Playbook — Multi-Play Deployment | YAML playbook | Intermediate |
| [03](./03-epicbook-playbook/) | EpicBook Full Deployment Playbook | Multi-play, handlers, vars | Intermediate |
| [04](./04-ansible-roles/) | Role-Based Structure — common, nginx, epicbook | Ansible roles | Advanced |

---

## Tech Stack

- **Automation:** Ansible (agentless, SSH-based)
- **Inventory:** INI-format static inventory
- **Target hosts:** AWS EC2 (Amazon Linux), Azure VM (Ubuntu)

---

## Key Skills Demonstrated

- Ad-hoc module usage: `ping`, `command`, `shell`, `yum`, `apt`, `service`, `copy`
- Inventory design: group variables, host variables, `[web:vars]`
- Playbook structure: plays, tasks, handlers, variables, conditionals
- Idempotency: tasks that produce the same result on repeated runs
- Role structure: `tasks/`, `handlers/`, `vars/`, `defaults/`, `templates/`, `files/`
- Ansible Vault for secrets management
