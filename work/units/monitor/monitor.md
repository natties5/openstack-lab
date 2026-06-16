# monitor [done]

> Monitoring stack for the openstack-lab project: Prometheus, Grafana, Loki, and exporters deployed via reusable Ansible playbooks.

## Scope

- Goal: Deploy and maintain full observability for the lab1 OpenStack cluster: host metrics, OpenStack service status, log aggregation.
- Non-goals: Alerting rules (future), Grafana alerting (future), production-grade retention.
- Owner: —

## Design Summary

All monitoring components run as Docker containers with `--net=host` for direct Prometheus scrape access. Ansible playbooks are shared (`monitor/playbooks/`) and parameterized per cluster via `vars.yml` and `inventory/monitoring-hosts.yml`. The monitor VM connects only via `monlog` and `vfw` networks — Ansible deploys via `mgmt` IPs, but Prometheus scrapes via `monlog` IPs.

### Components

| Component | Port | Location |
|---|---|---|
| Prometheus | 9090 | monitor VM |
| Grafana | 3000 | monitor VM |
| Loki | 3100 | monitor VM |
| Grafana Alloy | — | controller, compute (ships logs to Loki) |
| node_exporter | 9100 | all hosts |
| haproxy_exporter | 9101 | controller only |
| mysqld_exporter | 9104 | controller only |
| openstack_exporter | 9180 | compute only |

## Implementation Steps

1. Set environment variables per `lab1/.env.example`.
2. Configure `lab1/playbooks/monitoring/vars.yml` with cluster-specific IPs.
3. Configure `lab1/playbooks/monitoring/inventory/monitoring-hosts.yml` with host groups.
4. Run `ansible-playbook -i inventory/monitoring-hosts.yml site.yml` from `lab1/playbooks/monitoring/`.
5. Verify Prometheus targets: `curl http://<monitor>:9090/api/v1/targets`.
6. Import Grafana dashboards from `monitor/dashboards/`.

## Key Files

| File | Purpose |
|---|---|
| `monitor/playbooks/site.yml` | Master playbook (imports 01-07) |
| `monitor/playbooks/01-docker.yml` | Docker installation |
| `monitor/playbooks/02-node-exporter.yml` | node_exporter deploy |
| `monitor/playbooks/03-grafana-alloy.yml` | Grafana Alloy log collector |
| `monitor/playbooks/04-haproxy-exporter.yml` | HAProxy stats exporter |
| `monitor/playbooks/05-mysqld-exporter.yml` | MySQL/Galera exporter |
| `monitor/playbooks/06-openstack-exporter.yml` | OpenStack API exporter |
| `monitor/playbooks/07-prometheus-config.yml` | Dynamic Prometheus config |
| `monitor/playbooks/teardown.yml` | Cleanup playbook |
| `lab1/playbooks/monitoring/vars.yml` | lab1-specific variables |
| `lab1/playbooks/monitoring/inventory/monitoring-hosts.yml` | lab1 host groups |
| `monitor/setup/monitor-basics.md` | OSA service placement and log paths |
| `monitor/setup/monitoring-guide.md` | Full monitoring guide |

## Acceptance Criteria

- [x] All exporters running as Docker containers on correct hosts.
- [x] Prometheus scrapes all targets with `health: up`.
- [x] Grafana accessible and dashboards display data.
- [x] Grafana Alloy ships logs to Loki.
- [x] 14 problem patterns documented for common failures.
- [x] Teardown playbook tested and working.

## Handoff Notes

- New cluster: copy `lab1/playbooks/monitoring/` structure, update `vars.yml` and inventory.
- New exporter: add playbook in `monitor/playbooks/`, update `site.yml` and `teardown.yml`.
- IP changes in lab1: update `lab1/playbooks/monitoring/vars.yml` and inventory simultaneously.
- Credentials: always use `lookup('env', ...)` with `no_log: true`.
