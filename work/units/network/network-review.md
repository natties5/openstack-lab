# network Review

## User Intent

Create a structured, reusable network debugging knowledge base for the lab1 cluster's provider network, VLAN underlay, and OVS bridge configuration — so that future network issues can be diagnosed systematically.

## Constraints

- **Underlay**: Proxmox VE with VLAN-aware Linux bridges.
- **Overlay/Provider**: OVN via OSA, single physnet per bridge (`physnet2:br-vlan`).
- **Gateway**: Linux NAT VM with two NICs (external + provider).
- **Network separation**: 6 VLANs (admin, vfw, mgmt, monlog, vxlan, storage) + provider bridge.

## Evidence Sources

| Source | Signal | Notes |
|---|---|---|
| `lab1/inventory/networks.md` | Must | VLAN IDs, bridge names, subnets — source of truth |
| `lab1/inventory/vm.md` | Must | Which VM has which NIC on which network |
| `pve.proxmox.com/wiki/Network_Configuration` | Must | VLAN-aware bridge config, trunk vs access |
| `docs.ovn.org` | Should | localnet, chassis, bridge mappings |
| `lab1/services/openstack-ansible/ovn-provider-network.yml` | Must | Proven working OSA config |
| Real debug sessions on lab1 | Must | tcpdump, OVS/OVN commands, Proxmox VM hardware config |

## Alternatives Considered

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| 5-step checklist (chosen) | Systematic, repeatable, covers every layer | Requires domain knowledge to interpret results | Chosen |
| Ad-hoc debugging | Fast for expert | Not repeatable, no knowledge transfer | Rejected |
| Automated network tests | Catches regressions | Overkill for lab, needs CI | Future consideration |

## Requirements

| Priority | Requirement | Reason |
|---|---|---|
| Must | Document the full provider network packet path | Systematic debugging |
| Must | Document trunk vs access VLAN on Proxmox for compute vs gateway | Most common pitfall |
| Must | Provide reusable debug commands for each layer | Repeatability |
| Should | Ownership boundaries between network/osa/lab1 | Clear responsibility |
| Should | Reference related OSA and gateway docs | Cross-domain debugging |

## Pitfalls

- Double VLAN tagging: compute NIC in access mode + OVN/OVS tags → packet has wrong or double tag.
- Gateway missing access VLAN: gateway VM sees tagged packets it cannot process.
- Missing `ip_forward` on gateway: traffic arrives but does not forward.
- Wrong MASQUERADE interface: NAT on wrong NIC → traffic leaves but no return path.
- Default route on gateway pointing to itself: traffic never reaches external gateway.

## Open Questions

- None — network domain is in a stable `[done]` state.
