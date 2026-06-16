# network Errors

> Failed actions and root causes discovered during network debugging.

## 2026-06-01 — Provider VM ACTIVE but Cannot Ping Gateway

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute / verify |
| Command/Action | VM booted on provider network — ACTIVE but no external reachability |
| Error | `ping 10.10.20.254` from VM: 100% packet loss |
| Root Cause | Two issues found during systematic debugging: (1) Proxmox compute NIC was set to access VLAN mode instead of trunk — OVN/OVS already tags packets, so they were double-tagged or stripped. (2) Gateway VM's default route pointed back to itself instead of the external gateway. |
| Fix | (1) Set compute provider NIC to VLAN-unaware/trunk mode on Proxmox bridge. (2) Fixed default route on gateway VM. Permanent NAT config documented in `lab1/services/gateway/gateway-nat-setup.md`. |
| Verification | `ping 10.10.20.254` succeeds from VM with <1ms latency. `ping 1.1.1.1` succeeds via NAT. |
| Specialist | Neutron (consulted for OVN bridge mapping verification) |

## Lesson Learned

- The provider path debug checklist (`network/problem/provider-path-debug-checklist.md`) was created from this debugging session to make future diagnosis systematic.
- Always check all 5 layers: OVN logical → OVS bridge → VLAN trunk → underlay reachability → gateway NAT.
- Gateway NAT misconfigurations are the most common root cause after bridge/VLAN issues.

---

## — — Placeholder for future errors — —
