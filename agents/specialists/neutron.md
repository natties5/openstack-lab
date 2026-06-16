# Specialist: Neutron

| Summoned By | Auron, Wakka |
| Domain | OpenStack Neutron + OVN networking, provider networks, VLAN/bridge mapping |
| Status | active |

## Knowledge

- **OVN Architecture**: OVN northbound (logical) → OVN southbound (physical) → OVS bridges → VLAN trunks.
- **Provider Networks**: Flat or VLAN networks that map directly to physical infrastructure via `physnet` + bridge.
- **OSA Integration**: `user_variables.yml` defines `neutron_provider_networks`. `openstack_user_config.yml` defines `provider_networks` per node.
- **Critical Rule**: One physnet per OVS bridge. Multiple physnets on the same bridge breaks OVN port binding with `Value ... not unique`.
- **VLAN Trunking**: Compute node provider NIC → trunk (no access VLAN) because OVN/OVS tags packets. Gateway VM provider NIC → access VLAN so guest sees untagged traffic.

## Triggers

- VM on provider network becomes ACTIVE but cannot reach gateway.
- OVN port binding fails with `Value <bridge> not unique`.
- `openstack port list --server <uuid>` shows `binding:vif_type: binding_failed`.
- Network changes to `lab1/inventory/networks.md` or bridge mappings.
- Design question: should this be a flat or VLAN provider network?

## Verification Patterns

| Check | Command | Expected | Failure Means |
|---|---|---|---|
| OVN bridge mappings | `ovs-vsctl get open . external_ids:ovn-bridge-mappings` | One entry: `physnet2:br-vlan` | Duplicate or missing physnet |
| OVN localnet binding | `ovn-nbctl show \| grep localnet` | Correct physnet name | Wrong mapping in Neutron config |
| Compute provider NIC VLAN | `ip -d link show <iface>` on Proxmox host | No `vlan` tag on compute NIC | Packets double-tagged or stripped |
| Physical packet flow | `tcpdump -i <tap-iface> -c5 -nne vlan` on compute | VLAN tag present on egress | Provider network not forwarding |
| Gateway ARP | `tcpdump -i <provider-iface> -c5 arp` on gateway | ARP requests from VM IPs | Gateway VLAN mode wrong |
| Gateway NAT rules | `iptables -t nat -L -n -v` | MASQUERADE on external interface | Outbound traffic not NAT'd |

## Known Pitfalls

| Symptom | Root Cause | Fix | Verified In |
|---|---|---|---|
| Port binding: `Value br-vlan not unique` | `/etc/openstack_deploy/user_variables.yml` has `physnet1:br-vlan,physnet2:br-vlan` | Remove duplicate; use single physnet per bridge | `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md` |
| VM ACTIVE, no ping to gateway | Proxmox compute NIC tagged with access VLAN; OVN/OVS also tags → double VLAN | Set compute provider NIC to VLAN-unaware (trunk on Proxmox bridge) | `network/problem/provider-vlan-underlay-proxmox.md` |
| VM ACTIVE, gateway ARP seen but no reply | Gateway VM provider NIC missing access VLAN tag; VM receives tagged packets | Set gateway VM NIC access VLAN on Proxmox | `network/problem/provider-vlan-underlay-proxmox.md` |
| Traffic reaches gateway but dies there | Missing `ip_forward=1` or wrong iptables MASQUERADE rule | Follow `lab1/services/gateway/gateway-nat-setup.md` | `lab1/services/gateway/gateway-nat-setup.md` |
| Provider network disappears after OSA reconfigure | Neutron config overwritten by OSA playbook | Use `user_variables.yml`, not manual Neutron CLI | `osa/problem/haproxy-stats-socket-overwritten.md` (same pattern) |

## References

- `lab1/inventory/networks.md` — VLAN IDs, bridge names, subnet definitions
- `lab1/services/openstack-ansible/ovn-provider-network.yml` — Working OSA config snapshot
- `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md` — Full incident report
- `network/problem/provider-vlan-underlay-proxmox.md` — Underlay debugging guide
- `network/problem/provider-path-debug-checklist.md` — 5-step reusable checklist
- `docs.openstack.org/neutron/latest/admin/ovn/` — Official Neutron/OVN docs
