# osa Errors

> Failed actions and root causes discovered during OSA configuration and deployment.

## 2026-05-25 — OVN Port Binding Fails with Duplicate Bridge Mapping

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute / verify |
| Command/Action | OpenStack VM created on provider network |
| Error | `Value br-vlan not unique` in Nova/Neutron logs. VM stuck in `binding:vif_type: binding_failed`. |
| Root Cause | `user_variables.yml` had `physnet1:br-vlan,physnet2:br-vlan` — two physnets mapped to the same OVS bridge. OVN rejects this. |
| Fix | Changed to single mapping: `physnet2:br-vlan`. Applied via OSA playbook. Documented in `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md`. |
| Verification | `ovs-vsctl get open . external_ids:ovn-bridge-mappings` returns `"physnet2:br-vlan"`. VM successfully binds and gets IP. |
| Specialist | Neutron (consulted for OVN bridge mapping rules) |

## Lesson Learned
- One physnet per OVS bridge is a hard rule enforced by OVN schema.
- The error message (`Value ... not unique`) is the diagnostic signal.
- The fix lives in `user_variables.yml` under `neutron_ovn_bridge_mappings`.

---

## 2026-05-26 — HAProxy Stats Socket Overwritten by OSA

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute / verify |
| Command/Action | Manually added `stats socket` line to `/etc/haproxy/haproxy.cfg` |
| Error | After running `setup-infrastructure.yml`, the stats socket line was gone. haproxy_exporter failed with `socket not found`. |
| Root Cause | OSA regenerates `haproxy.cfg` from templates. Any direct edit is lost on the next playbook run. |
| Fix | Added `haproxy_extra_global_options` to `user_variables.yml` with the stats socket directive. Documented in `osa/problem/haproxy-stats-socket-overwritten.md`. |
| Verification | Ran `setup-infrastructure.yml`, confirmed `echo "show stat" | socat /var/run/haproxy.stat stdio` works after OSA reconfigure. |

## Lesson Learned
- Never edit OSA-managed files directly. Find the `*_extra_*` or `*_overrides` variable.
- This pattern applies to all OSA-managed services, not just HAProxy.
- Monitoring tools (haproxy_exporter) must survive OSA playbook runs — use override variables.

---

## — — Placeholder for future errors — —
