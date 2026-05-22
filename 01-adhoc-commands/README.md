# Ansible Ad-Hoc Commands

## Overview

Ad-hoc commands run a single Ansible module against a host or group without writing a playbook. They are the fastest way to execute immediate tasks: ping hosts, check uptime, install a package, copy a file, restart a service.

## Inventory File

Create `inventory.ini`:

```ini
[web]
web1 ansible_host=<EC2_PUBLIC_IP_1>
web2 ansible_host=<EC2_PUBLIC_IP_2>

[web:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=~/.ssh/your-key.pem
ansible_python_interpreter=/usr/bin/python3
```

> **Correct placement of `ansible_user`:** Variables that apply to all hosts in a group belong under `[web:vars]`, not inline on each host line. Inline variables on the host line override group vars — putting them in `[web:vars]` keeps the inventory DRY and consistent.

## Ad-Hoc Command Reference

### Connectivity check

```bash
ansible web -i inventory.ini -m ping
```

### Run a shell command

```bash
ansible web -i inventory.ini -m command -a "uptime"
```

### Install a package (Amazon Linux)

```bash
ansible web -i inventory.ini -m yum -a "name=nginx state=present" --become
```

### Install a package (Ubuntu)

```bash
ansible web -i inventory.ini -m apt -a "name=nginx state=present update_cache=yes" --become
```

### Start and enable a service

```bash
ansible web -i inventory.ini -m service -a "name=nginx state=started enabled=yes" --become
```

### Copy a file to all web hosts

```bash
ansible web -i inventory.ini -m copy \
  -a "src=./index.html dest=/usr/share/nginx/html/index.html mode=0644 owner=root group=root" \
  --become
```

### Gather facts about all hosts

```bash
ansible web -i inventory.ini -m setup
```

### Gather a specific fact

```bash
ansible web -i inventory.ini -m setup -a "filter=ansible_os_family"
```

### Check free memory

```bash
ansible web -i inventory.ini -m command -a "free -h"
```

### Reboot all hosts

```bash
ansible web -i inventory.ini -m reboot --become
```

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| `ansible_user=ec2-user` inline per host | Move to `[web:vars]` group variable block | Inline host variables override group vars and repeat across every line. Group vars are the correct place for variables that apply uniformly to all hosts in a group. |
| `ansible web -m shell -a "yum install nginx"` | `ansible web -m yum -a "name=nginx state=present"` | The `yum` module is idempotent — it checks if nginx is already installed before installing. `shell: yum install nginx` is not idempotent — it runs every time regardless of current state. |
| No `--become` on privileged tasks | `--become` required for package installs, service management, file writes to system paths | Ansible connects as a non-root user and must escalate privileges for system-level tasks. Without `--become`, package installs fail with "permission denied". |

---

## Key Learnings

- Ad-hoc commands are for immediate, one-off tasks. For anything repeatable, write a playbook.
- Use Ansible modules (`yum`, `apt`, `service`, `copy`) over `shell` and `command` — modules are idempotent; raw shell commands are not
- `--become` is `sudo` for Ansible — required for any task touching system paths or daemons
- `ansible -m ping` does not test ICMP ping — it tests SSH connectivity and Python availability on the target host
- `ansible -m setup` reveals all gathered facts — useful for writing conditionals in playbooks
