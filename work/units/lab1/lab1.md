# lab1 [done]

> OpenStack-Ansible test cluster on Proxmox with 8 VMs. The primary cluster for this project.

## Scope

- Goal: Deploy and maintain a functional OpenStack cluster (controller + compute) with OVN networking, provider VLAN support, NAT gateway, NFS storage, MAAS, LDAP, and full monitoring.
- Non-goals: Multi-region, production hardening, auto-scaling.
- Owner: —

## Design Summary

The cluster is deployed on Proxmox VE with 8 VMs connected via 6 VLAN networks. OpenStack services run in LXC containers managed by OSA on the controller node. Networking uses OVN with a single provider bridge (`br-vlan` → `physnet2`). Monitoring uses Prometheus + Grafana + Loki with Docker-based exporters deployed via Ansible.

### Key Design Decisions
- See `lab1/architecture/decisions.md` for the full record.
- One physnet per OVS bridge (physnet2:br-vlan).
- Dual-network monitoring: Ansible deploys via mgmt, Prometheus scrapes via monlog.
- Secrets via environment variables, never hardcoded.

## Implementation Summary

1. Proxmox VMs provisioned per `lab1/inventory/vm.md`.
2. Networks configured per `lab1/inventory/networks.md`.
3. OSA bootstrap and OpenStack deploy per official OSA docs (release 32.1.1).
4. Provider network configured per `lab1/services/openstack-ansible/ovn-provider-network.yml`.
5. NAT gateway configured per `lab1/services/gateway/gateway-nat-setup.md`.
6. Monitoring deployed via shared Ansible playbooks in `monitor/playbooks/` with lab1-specific `vars.yml` and inventory.

## Key Inventory Files

| File | Purpose |
|---|---|
| `lab1/inventory/vm.md` | VM specs, IPs per network interface |
| `lab1/inventory/networks.md` | VLAN IDs, bridge names, subnets |
| `lab1/inventory/ips.md` | IP pool reservations and VIPs |
| `lab1/inventory/versions.md` | Component version tracking |
| `lab1/architecture/topology.md` | High-level network topology |
| `lab1/architecture/decisions.md` | Key architectural decisions |
| `lab1/architecture/openstack-ansible.md` | OSA architecture summary |

## Acceptance Criteria

- [x] OSA bootstrap successful (controller + compute).
- [x] Provider network functional (VMs get IPs, reach gateway).
- [x] NAT gateway forwards traffic to external network.
- [x] Prometheus scrapes all exporters (node, haproxy, mysql, openstack).
- [x] Grafana dashboards display service status.
- [x] Grafana Alloy ships logs to Loki from all hosts.
- [x] Problem patterns documented for all major incidents.

## Handoff Notes

- New VMs: add to `lab1/inventory/vm.md` first, then any dependent configs.
- New services: add service doc to `lab1/services/`, then playbook if needed.
- OSA version change: update `lab1/inventory/versions.md`, then `osa/README.md`.
- IP changes: update `lab1/inventory/ips.md` + `vm.md`, then ripple to `monitor/playbooks/` and `network/`.
