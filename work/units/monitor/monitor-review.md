# monitor Review

## User Intent

Deploy a full monitoring stack that provides host metrics, OpenStack service status, and log aggregation for the lab1 cluster — with reusable playbooks for future clusters.

## Constraints

- **Monitor VM**: Only `monlog` and `vfw` networks — no `mgmt` interface.
- **Exporters**: Docker containers with `--net=host` for Prometheus access.
- **Target hosts**: controller (14 LXC containers + host services), compute (bare-metal libvirt/OVS), plus NFS, MAAS, Ansible, LDAP VMs.
- **Secrets**: Environment variables only, `no_log: true` in Ansible.
- **Reusability**: Playbooks must work for any cluster with just `vars.yml` and inventory overrides.

## Evidence Sources

| Source | Signal | Notes |
|---|---|---|
| `prometheus.io/docs` | Must | Scrape config, exporter patterns |
| `grafana.com/docs` | Must | Dashboard JSON model, datasource config |
| `github.com/prometheus/node_exporter` | Must | Flag reference, `--path.rootfs` |
| `github.com/prometheus/haproxy_exporter` | Must | Unix socket flag |
| `github.com/prometheus/mysqld_exporter` | Must | `.my.cnf` credential pattern |
| `github.com/openstack-exporter/openstack-exporter` | Should | `clouds.yaml` config, architecture compatibility |
| `docker.com` / Docker Hub | Should | `--net=host`, `--restart` flags, image architectures |
| `lab1/inventory/vm.md` | Must | IPs for scrape targets and ansible_host |
| `monitor/setup/monitor-basics.md` | Must | OSA service placement for log paths |

## Alternatives Considered

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| Docker exporters (chosen) | Simple deploy, one container per exporter | Need Docker on all hosts | Chosen |
| Binary exporters | No Docker overhead | More complex install/upgrade | Not needed for lab |
| Prometheus Operator (K8s) | Cloud-native | No K8s in lab1 | Not applicable |
| Grafana Alloy (chosen) | Single agent for logs, flexible River config | Newer, less mature than Promtail | Chosen for lab |
| Promtail | Mature, simpler config | Separate component from Alloy | Could use either |

## Requirements

| Priority | Requirement | Reason |
|---|---|---|
| Must | Host metrics (CPU, RAM, disk, network) from all 7 targets | Basic observability |
| Must | OpenStack service status via HAProxy stats | Know if services are UP/DOWN |
| Must | MySQL/Galera health metrics | Cluster database health |
| Must | OpenStack resource metrics (hypervisors, instances) | Cloud resource tracking |
| Must | Reusable playbooks across clusters | Future expansion |
| Should | Log aggregation from all OpenStack services | Debugging |
| Should | Grafana dashboard with service status overview | Operator visibility |
| Should | Teardown playbook | Clean testing |

## Pitfalls

- ARM-only images break on x86 (openstack_exporter:latest). Always check architecture.
- OSA overwrites HAProxy config — use `haproxy_extra_global_options`.
- Galera IPs change after rebuild — update exporter configs.
- `.my.cnf` permissions (0644) and path must be correct for Docker bind mount.
- `clouds.yaml` auth URL must point to VIP internal, not host IP.
- Monitor VM's missing `mgmt` interface means Ansible uses `mgmt` IPs but Prometheus uses `monlog` IPs — must stay aligned.
- 14 documented problem patterns in `monitor/problem/` cover common failures.

## Open Questions

- None — monitoring stack is in a stable `[done]` state. Future: alerting rules.
