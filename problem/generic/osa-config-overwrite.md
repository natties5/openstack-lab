# OSA Config Overwrite Pattern

| Domain | osa, monitor |
| Date | 2026-05 |
| Status | solved / reusable-pattern |

## Overview

OSA playbooks (especially `setup-infrastructure.yml` and `setup-openstack.yml`) regenerate service configuration files from templates. Any manual edits to files like `/etc/haproxy/haproxy.cfg`, `/etc/mysql/mariadb.conf.d/*.cnf`, or `/etc/<service>/*.conf` will be lost on the next OSA playbook run.

## The Pattern

| Symptom | Root Cause | Fix |
|---|---|---|
| Config change disappears after OSA playbook run | Direct edit to OSA-managed file | Use `*_extra_*` or `*_overrides` variables in `user_variables.yml` |
| Service behaves differently after OSA reconfigure | Template regenerated from defaults, overwriting manual change | Same as above |
| Monitoring tool breaks after OSA run (e.g. exporter loses socket/config) | OSA overwrote the config the exporter depends on | Add exporter dependency to `user_variables.yml` extras |

## How to Find the Right Override Variable

1. Search OSA source for the service variable pattern:
   ```
   git grep "_extra_" -- "*" | grep <service>
   ```
2. Common patterns:
   - HAProxy: `haproxy_extra_global_options`, `haproxy_extra_defaults_options`
   - MySQL/MariaDB: `*_overrides` in `user_variables.yml`
   - Other services: check `inventory/group_vars/all.yml` in OSA source

3. Apply in `user_variables.yml`:
   ```yaml
   haproxy_extra_global_options: |
     stats socket /var/run/haproxy.stat mode 0666 level admin
   ```

4. Run the relevant OSA playbook to apply:
   ```bash
   openstack-ansible setup-infrastructure.yml --tags haproxy_server-install
   ```

## Verified Incident

- **HAProxy stats socket**: Added manually, lost after `setup-infrastructure.yml`. Fixed with `haproxy_extra_global_options`.
  → `osa/problem/haproxy-stats-socket-overwritten.md`

## Known Affected Files

| File | Service | Override Variable |
|---|---|---|
| `/etc/haproxy/haproxy.cfg` | HAProxy | `haproxy_extra_*` |
| `/etc/mysql/mariadb.conf.d/*.cnf` | MariaDB/Galera | `galera_*_overrides` |
| `/etc/openstack_deploy/user_variables.yml` | All | This IS the override file itself |

## Prevention

- Always ask: "Will OSA overwrite this?" before editing any config file on controller or compute.
- If yes: find the `*_extra_*` or `*_overrides` variable in OSA source.
- If no such variable exists: consider an OSA override template file or accept the limitation.
