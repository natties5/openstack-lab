# Research Sources And Signal Scoring

> Lulu-owned reference for source quality, query patterns, and scoring rules. Built from real research in openstack-lab.

## Source Quality Questions

- Is this fact, opinion, marketing, or anecdote?
- Is the source current enough for this domain?
- Does the source match the lab1 scale and constraints (single cluster, Ubuntu 24.04, OSA, Proxmox)?
- Are there independent sources saying the same thing?
- Who disagrees, and why?

## Signal Levels

| Level | Meaning | Example from This Project |
|---|---|---|
| Must | Repeated by multiple reliable sources or required by official docs/constraints. | OVN `ovn-bridge-mappings` format from OVS schema docs. One physnet per bridge. |
| Should | Strong signal from more than one source or a high-impact risk. | Docker `--net=host` for Prometheus exporters. |
| Could | Useful but optional or only one source supports it. | Using `verify: false` in clouds.yaml for lab (acceptable risk for test env). |
| Optional | Nice-to-have, low confidence, or context-specific. | Alternative monitoring stack (Grafana Alloy vs Promtail). |

## Primary Sources (This Project)

| Source | URL | Used For | Quality |
|---|---|---|---|
| OpenStack Docs | `docs.openstack.org` | API references, service architecture, release notes | Official |
| OpenStack-Ansible | `opendev.org/openstack/openstack-ansible` | OSA playbooks, user_variables, deployment patterns | Official |
| OpenStack-Ansible Docs | `docs.openstack.org/openstack-ansible/latest` | Deployment guide, inventory structure, network config | Official |
| Proxmox VE Wiki | `pve.proxmox.com/wiki` | Network model, VLAN-aware bridges, VM config | Official |
| OVN/OVS Docs | `docs.ovn.org`, `docs.openvswitch.org` | Bridge mappings, localnet, chassis configuration | Official |
| Prometheus Docs | `prometheus.io/docs` | Scrape config, exporters, alerting rules | Official |
| Grafana Docs | `grafana.com/docs` | Dashboard JSON model, datasource config | Official |
| Docker Hub | `hub.docker.com` | Image tags, architectures, usage docs | Community |
| GitHub (exporters) | `github.com/prometheus/*`, `github.com/openstack-exporter/*` | Exporter flags, config, known issues | Official |
| Ubuntu Docs | `ubuntu.com/server/docs` | Netplan, systemd, package management | Official |
| OpenStack Community | `lists.openstack.org`, `ask.openstack.org` | Real-world pitfalls, OSA troubleshooting | Community |

## Query Patterns

### OSA Issues

```
Search: site:opendev.org/openstack/openstack-ansible <error message>
Search: site:docs.openstack.org/openstack-ansible/latest <component> <version>
Check: {release}/inventory/group_vars/all.yml for variable names
```

### OVN/Neutron Issues

```
Search: site:docs.ovn.org <bridge mapping or port binding error>
Search: site:docs.openstack.org/neutron/latest/admin/ovn <feature>
Check: ovs-vsctl, ovn-sbctl, ovn-nbctl man pages
```

### Proxmox Underlay

```
Search: site:pve.proxmox.com/wiki <VLAN or bridge or network>
Check: Proxmox host: ip -d link show <bridge> for VLAN awareness
```

### Monitoring Stack

```
Search: site:github.com/prometheus/<exporter> <flag or issue>
Check: Docker Hub image tags for architecture (linux/amd64 vs linux/arm64)
Check: exporter --help for CLI flags
```

### Container Images

```
Always verify: docker manifest inspect <image>:<tag> | jq '.manifests[].platform'
Lab1 is x86_64 (amd64) — never recommend ARM-only images.
```

## Self-Upgrade Log

Add research discoveries here after real work proves them:

| Date | Discovery | Source | Unit/Task |
|---|---|---|---|
| — | — | — | — |
