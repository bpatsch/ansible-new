# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common Commands

```bash
make run                          # Apply site.yml to prod (all hosts)
make run HOST=saturn              # Apply to one host
make run ENV=test                 # Apply to test inventory
make first-run HOST=<name>        # Bootstrap fresh host (connects as root)
make stacks HOST=<name>           # Redeploy compose stacks only (skips common/docker/caddy)
make <stack> HOST=<name>          # Run playbooks/<stack>.yml or site.yml --tags <stack>
make check                        # Dry-run with --check --diff
make ping                         # Connectivity test
make lint                         # ansible-lint
make syntax                       # --syntax-check on site.yml
make requirements                 # Install pinned Galaxy collections/roles
make scaffold-hosts HOST=<name>   # Generate inventory stubs for a new host
make vault-edit FILE=<path>       # Edit an encrypted vault file
```

Vault passwords come from environment variables read by `scripts/vault-secret-client.sh`:
```bash
export VAULT_PASS_PROD="..."
export VAULT_PASS_TEST="..."
```

## Architecture

### Inventory layout

Two inventories: `inventories/prod/` and `inventories/test/`. The default (`ansible.cfg`) points to prod.

Host groups:
- `docker_hosts` — run Docker Compose stacks behind Caddy (saturn, p-docker01, bp-testdeployment)
- `plain_hosts` — no Docker (fileserver, hetzner01)
- `dnsmasq_hosts` — run dnsmasq (pi)
- `prod` / `test` — environment membership

Per-host config lives in `inventories/<env>/host_vars/<host>/`:
- `vars.yml` — steady-state connection profile (ansible_user, ansible_port, ansible_host, stacks list, autorestic_config, etc.)
- `bootstrap.yml` — initial root connection profile; used only by `make first-run`
- `vault.yml` — host-specific secrets (ansible-vault encrypted)

Fleet-wide defaults are in `group_vars/all/vars.yml`. Vault secrets aliased there reference `vault_*` variables from `group_vars/all/vault.yml`.

### Playbook flow

`playbooks/site.yml` imports in order:
1. `common.yml` — applies `roles/common` to **all** hosts
2. `docker_hosts.yml` — applies `roles/docker` + `roles/caddy` + compose stacks to `docker_hosts`
3. `dnsmasq.yml` — applies `roles/dnsmasq` to `dnsmasq_hosts`

`playbooks/bootstrap.yml` — runs only the `bootstrap`-tagged tasks (users, ssh, firewall) connecting as root.

### roles/common task tags

`roles/common/tasks/main.yml` uses `import_tasks` (not `include_tasks`) so tags work correctly. Tag reference:

| File | Tags |
|---|---|
| packages.yml | common, bootstrap, packages |
| users.yml | common, bootstrap, users |
| ssh.yml | common, bootstrap, ssh |
| firewall.yml | common, bootstrap, firewall |
| updates.yml | common, updates |
| auto_security.yml | common, auto_security |
| msmtp.yml | common, msmtp |
| backup.yml | common, backup |
| host_security.yml | common, host_security |
| scripts.yml | common, scripts |

Run a single sub-task across the fleet: `make backup GROUP=docker_hosts`

### compose_stack role

`roles/compose_stack/tasks/main.yml` is the engine for all Docker stacks. For each `stack_name` in the host's `stacks:` list it:
1. Creates `/var/data/config/<stack>/` and `/var/data/containers/<stack>/`
2. Renders `stacks/<stack>/docker-compose.yml.j2` → `/var/data/config/<stack>/docker-compose.yml`
3. Renders `stacks/<stack>/env.j2` → `/var/data/config/<stack>/.env` (mode 0600)
4. Renders `stacks/<stack>/caddy.j2` → `/etc/caddy/sites/<stack>.caddy`
5. Runs `stacks/<stack>/tasks.yml` if it exists (stack-specific extras)
6. Brings the stack up with `community.docker.docker_compose_v2`

### stacks/

Each stack directory holds exactly: `docker-compose.yml.j2`, `env.j2`, `caddy.j2`, and optionally `tasks.yml`. Templates have access to all host/group vars and vault secrets.

### Adding a new stack

1. Create `stacks/<stack>/{docker-compose.yml.j2,env.j2,caddy.j2}`
2. Add `<stack>` to `stacks:` in the target host's `host_vars/<host>/vars.yml`
3. Add secrets to that host's `vault.yml`; alias them in `vars.yml`
4. Deploy: `make <stack> HOST=<host>`

### Adding a new host

1. `make scaffold-hosts HOST=<name> ENV=prod`
2. Fill in `inventories/prod/host_vars/<name>/vars.yml` (ansible_host, ansible_user, ansible_port, ssh_port)
3. Add to `inventories/prod/hosts.yml` under the right group(s)
4. `make first-run HOST=<name>` → `make run HOST=<name>`

### Vault identity

`ansible.cfg` declares two vault IDs: `prod` and `test`, both backed by `scripts/vault-secret-client.sh`. Encrypt files with `--encrypt-vault-id prod` or `--encrypt-vault-id test`. Vault files are excluded from ansible-lint.

### Galaxy dependencies

Pinned in `requirements.yml`: `community.docker`, `ansible.posix`, `community.general`, `dbrennand.autorestic`, `chriswayg.msmtp-mailer`. Galaxy roles land in `roles/` and are excluded from lint.
