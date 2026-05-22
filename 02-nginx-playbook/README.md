# Nginx Deployment Playbook

## Overview

A four-play Ansible playbook that installs and configures Nginx on a group of servers, deploys a custom landing page, and verifies the deployment — all in a single `ansible-playbook` run.

## Run the Playbook

```bash
# Dry run — see what would change without making changes
ansible-playbook -i inventory.ini nginx-deploy.yml --check

# Apply
ansible-playbook -i inventory.ini nginx-deploy.yml

# Apply with verbose output
ansible-playbook -i inventory.ini nginx-deploy.yml -v
```

## Playbook Structure

| Play | Purpose |
|------|---------|
| 1 | System update — patch all packages |
| 2 | Install Nginx, enable on boot |
| 3 | Deploy `index.html`, trigger `Reload nginx` handler |
| 4 | Assert Nginx is active, HTTP health check |

## Key Features

- **Cross-distro:** conditionals on `ansible_os_family` handle both Amazon Linux (yum) and Ubuntu (apt)
- **Handlers:** `Reload nginx` only fires if content changed — prevents unnecessary restarts
- **Idempotent:** re-running the playbook produces no changes if the system is already in the desired state
- **Verification play:** the final play asserts success — playbook fails fast if the deployment is broken

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| `notify: restart nginx` | `notify: reload nginx` + `state: reloaded` | `restart` drops all active connections; `reload` (SIGHUP) applies config changes with zero downtime. For content-only changes, reload is always correct. |
| No `--check` before apply | Always run `--check` first | `--check` is a dry run that shows what would change without making changes. It catches mistakes before they affect production. |

---

## Key Learnings

- Handlers run once at the end of a play, even if notified multiple times — they de-duplicate restarts
- `assert` tasks turn Ansible into a deployment verifier, not just a configuration tool
- `uri` module with `delegate_to: localhost` performs HTTP checks from the control node — it validates the deployed service from outside the VM
- `changed_when: false` on read-only commands prevents them from marking the task as "changed" — keeps idempotency reporting clean
