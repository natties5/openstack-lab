# network [done]

> Network domain knowledge base for the openstack-lab project. Covers underlay, VLAN, OVS bridge, and provider network connectivity debugging.

## Scope

- Goal: Document network architecture, debugging workflows, and reusable problem patterns for the lab1 cluster.
- Non-goals: Replace `lab1/inventory/networks.md` as source of truth, configure physical switches.
- Owner: —

## Design Summary

The network domain provides a structured approach to network debugging with clear ownership boundaries (network owns VLAN/route/bridge, osa owns OpenStack config, lab1 owns VM/IP inventory). The centerpiece is the 5-step provider path debug checklist that goes from OVN logical switch down to physical gateway NAT rules.

### Key Files

| File | Purpose |
|---|---|
| `network/README.md` | Domain overview, ownership boundaries, workflow |
| `network/problem/provider-vlan-underlay-proxmox.md` | Full debugging guide for provider VLAN issues |
| `network/problem/provider-path-debug-checklist.md` | 5-step reusable checklist |

### Ownership Boundaries

| Question | Owned By |
|---|---|
| Is the VLAN trunked to the compute? | network |
| Is the OVS bridge mapping correct? | network + osa |
| Is the OVN localnet bound correctly? | osa |
| Is the gateway forwarding traffic? | network |
| Are the VM IPs correct? | lab1 |

## Implementation Steps

1. Read `lab1/inventory/networks.md` for VLAN IDs, bridges, subnets.
2. Use the `provider-path-debug-checklist.md` flow: logical → bridge → trunk → underlay → gateway.
3. Cross-reference with `osa/problem/` for OVN/Neutron-specific issues.
4. Cross-reference with `lab1/services/gateway/gateway-nat-setup.md` for gateway config.

## Acceptance Criteria

- [x] Provider VLAN debugging guide documents the full path.
- [x] 5-step checklist is reusable for any provider network issue.
- [x] Ownership boundaries documented and cross-referenced.
- [x] Real root causes captured (double VLAN tagging, missing ip_forward, wrong gateway route).

## Handoff Notes

- New VLAN: add to `lab1/inventory/networks.md`, then update checklist if needed.
- New network topology: update `network/README.md` ownership boundaries.
- Cross-domain: always check `osa/` for OVN issues and `lab1/` for inventory before deep network debugging.
