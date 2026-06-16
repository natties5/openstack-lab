# lab1 Review

## User Intent

Deploy a functional, observable OpenStack test cluster on Proxmox using OpenStack-Ansible with provider network support, NAT internet access, and comprehensive monitoring.

## Constraints

- **Hardware**: Proxmox host with enough CPU/RAM for 8 VMs (controller: 8 CPU/32GB, compute: 8 CPU/32GB, rest: 2 CPU/4GB each).
- **OS**: Ubuntu 24.04 (Noble) for all VMs.
- **OpenStack**: Release 32.1.1 via OSA.
- **Network**: 6 VLANs on Proxmox + 1 provider bridge. Single physnet per OVS bridge (lesson learned).
- **Security**: Lab environment — `verify: false` on TLS, no production hardening.
- **Secrets**: Environment variables only, never in tracked files.

## Evidence Sources

| Source | Signal | Notes |
|---|---|---|
| `docs.openstack.org/openstack-ansible/latest` | Must | Official deployment guide for OSA 2024.1 (DALMATIAN) |
| `opendev.org/openstack/openstack-ansible` stable/2024.1 | Must | OSA source and inventory structure |
| `pve.proxmox.com/wiki/Network_Configuration` | Must | Proxmox VLAN-aware bridge setup |
| `docs.ovn.org/en/latest/tutorials/ovn-openstack.html` | Should | OVN integration with OpenStack |
| `lab1/services/openstack-ansible/ovn-provider-network.yml` | Must | Proven working config for this cluster |
| Real lab1 experiments | Must | Confirmed one-physnet-per-bridge rule, trunk vs access VLAN |

## Alternatives Considered

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| OVN provider network (chosen) | Direct external access, no floating IP overhead | Complex VLAN/underlay coordination | Chosen for lab1 |
| Floating IPs via OVN | Simpler no VLAN config needed | Requires router, SNAT, less direct | Useful for internal-only services |
| Multiple physnets on one bridge | Shorter config | Breaks OVN port binding (`Value not unique`) | Rejected — proven broken |
| Kolla-Ansible instead of OSA | Containerized services | OSA is standard for this lab | OSA chosen for LXC model |

## Requirements

| Priority | Requirement | Reason |
|---|---|---|
| Must | OSA deploy succeeds on controller + compute | Baseline |
| Must | OVN provider network with external VLAN access | Primary use case |
| Must | Prometheus scrapes all core exporters | Observability |
| Must | Secrets via env vars, not tracked files | Security |
| Should | NAT gateway for internet access from VMs | Development convenience |
| Should | Grafana dashboards for service status | Operator visibility |
| Should | Loki log aggregation | Debugging |
| Could | MAAS for bare-metal provisioning | Future expansion |
| Could | LDAP for identity | Future integration |

## Pitfalls

- OVN port binding fails with multiple physnets on one bridge (learned, documented in `osa/problem/`).
- Proxmox VLAN trunk vs access mode on VM NICs — wrong mode breaks provider network (learned, documented in `network/problem/`).
- OSA playbooks overwrite direct file edits — must use `user_variables.yml` extras (learned, documented in `osa/problem/`).
- Container images may be ARM-only — verify architecture before deploying (learned, documented in `monitor/problem/`).
- Galera IP changes after controller rebuild — documented in `lab1/problem/2026-05-26-galera-ip-changed.md`.

## Open Questions

- None — cluster is in a stable `[done]` state.
