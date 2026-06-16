# Service IP Changed After Rebuild

| Domain | lab1, monitor |
| Date | 2026-05 |
| Status | solved / reusable-pattern |

## Overview

When a VM or LXC container is rebuilt (e.g., OSA controller redeploy, infrastructure VM recreation), the IP address assigned from the DHCP-managed network pools (`mgmt_2958`, `monlog_2959`, etc.) may change. Services that depend on hardcoded IPs (monitoring targets, database connections, HA configurations) break.

## Symptom

| Service | Symptom |
|---|---|
| mysqld_exporter | `mysql_up 0` — cannot connect to Galera |
| haproxy_exporter | Socket not found or connection refused |
| Prometheus targets | Target DOWN after host rebuild |
| Cross-service connections | Timeouts, connection refused |

## Root Cause

The lab1 networks (`mgmt_2958: 172.90.2.0/24`, `monlog_2959: 172.90.3.0/24`, etc.) use dynamic allocation (MAAS DHCP or manual assignment). After rebuild, the container or VM gets a different IP from the pool.

## Fix

### Step 1: Find the New IP

```bash
# For LXC containers on controller:
lxc-info -n <container-name> -i

# For VMs:
ssh <vm> ip addr show <interface>
```

### Step 2: Update All Dependencies

| Where | What to Update |
|---|---|
| `lab1/inventory/vm.md` | Updated IP address |
| `lab1/playbooks/monitoring/vars.yml` | Container IP for database/stats connections |
| `lab1/playbooks/monitoring/inventory/monitoring-hosts.yml` | `ansible_host` IP |
| `monitor/playbooks/` (any) | Any hardcoded IPs in playbook configs |
| `network/problem/` (any) | Updated IP references |

### Step 3: Re-deploy Affected Services

```bash
# Monitoring playbooks
ansible-playbook -i inventory/monitoring-hosts.yml site.yml
```

### Step 4: Verify

```bash
# Prometheus targets healthy
curl -s http://<monitor>:9090/api/v1/targets | jq '.data.activeTargets[].health'
# mysqld up
curl -s http://<controller>:9104/metrics | grep mysql_up
```

## Verified Incident

- **Controller rebuild → Galera IP changed**: mysqld_exporter broke. Updated `vars.yml` with new Galera container IP. 
  → `lab1/problem/2026-05-26-galera-ip-changed.md`
  → `monitor/problem/galera-ip-changed-after-rebuild.md`

## Prevention

- Use DNS or service discovery instead of hardcoded IPs where possible (not always feasible in a lab).
- After any VM/container rebuild, run the dependency check in `docs/DEPENDENCIES.md`.
- Document the ripple effect: update `lab1/inventory/vm.md` FIRST, then all dependent configs.
- Yuna (Curator) owns the cross-domain consistency check after any IP change.
