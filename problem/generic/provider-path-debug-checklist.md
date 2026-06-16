# Provider Network Path Debug Checklist

| Domain | network, osa, lab1 |
| Date | 2026-06 |
| Status | solved / reusable-pattern |

## Overview

Systematic 5-step checklist for debugging provider network connectivity from OpenStack VMs through OVN → OVS → VLAN underlay → gateway. Use when VMs are ACTIVE but unreachable from external network.

## Checklist

### Step 1: OVN Logical Switch → Localnet

**Machine:** Controller (any)
```bash
ovn-nbctl show | grep localnet
```
**Expected:** Localnet port exists and maps to the correct physnet (e.g. `physnet2`).

**Failure:** Neutron provider network config is wrong or OVN NB not synced.
→ `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md`

### Step 2: OVS Bridge Mapping

**Machine:** Compute
```bash
ovs-vsctl get open . external_ids:ovn-bridge-mappings
```
**Expected:** Single mapping: `physnet2:br-vlan` (no commas).

**Failure:** Duplicate physnet or wrong bridge name.
→ `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md`

### Step 3: VLAN Trunk / Interface

**Machine:** Compute (host)
```bash
ip -d link show <provider-iface>
tcpdump -i <tap-iface> -c5 -nne vlan
```
**Expected:** Provider NIC has no VLAN tag (trunk mode). tcpdump shows VLAN-tagged packets from VM.

**Failure:** VLAN tags missing or wrong → Proxmox bridge stripping tags.
→ `network/problem/provider-vlan-underlay-proxmox.md`

### Step 4: Underlay Reachability

**Machine:** Gateway VM
```bash
tcpdump -i <provider-iface> -c5 arp
```
**Expected:** ARP requests from VM IPs visible on gateway provider interface.

**Failure:** No ARP seen → VLAN trunk broken between compute and gateway.
**Failure:** ARP seen but no reply → Gateway VLAN mode wrong (access vs trunk).

### Step 5: Gateway / NAT Rules

**Machine:** Gateway VM
```bash
sysctl net.ipv4.ip_forward
iptables -t nat -L POSTROUTING -n -v
```
**Expected:** `ip_forward = 1`. MASQUERADE rule on external interface with packet count > 0.

**Failure:** Missing `ip_forward` or wrong MASQUERADE rule.
→ `lab1/services/gateway/gateway-nat-setup.md`

## Domains Using This Pattern

- `network/problem/provider-vlan-underlay-proxmox.md` — Full incident report
- `network/problem/provider-path-debug-checklist.md` — Domain-specific version
- `lab1/services/gateway/gateway-nat-setup.md` — Gateway NAT fix
- `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md` — OVN config fix

## Verification

How to confirm the entire path works end-to-end:

1. Boot a test VM on the provider network.
2. `openstack server show <uuid>` — must show ACTIVE + IP.
3. From VM: `ping <gateway-ip>` — must succeed.
4. From VM: `ping 1.1.1.1` — must succeed via NAT.
5. tcpdump on gateway external interface: must see ICMP from NAT'd VM IP.
