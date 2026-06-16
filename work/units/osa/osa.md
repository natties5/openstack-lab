# osa [done]

> OpenStack-Ansible domain knowledge base for the openstack-lab project. Covers OSA configuration patterns, deployment troubleshooting, and reusable problem patterns.

## Scope

- Goal: Document OSA-specific conventions, common config patterns, and known failure modes for the lab1 cluster.
- Non-goals: Replace official OSA documentation, cover all OSA features.
- Owner: —

## Design Summary

OSA deploys OpenStack services in LXC containers on the controller node and bare-metal services on the compute node. Configuration is managed through two key files: `user_variables.yml` (service overrides) and `openstack_user_config.yml` (infrastructure layout). The critical rule: never edit OSA-managed config files directly — always use override variables.

### Key Patterns

| Pattern | File | Rule |
|---|---|---|
| HAProxy extra config | `user_variables.yml` | `haproxy_extra_global_options` — never edit `/etc/haproxy/haproxy.cfg` |
| Provider network | `user_variables.yml` | `neutron_provider_networks` with single physnet |
| Bridge mappings | `user_variables.yml` | `neutron_ovn_bridge_mappings` — one physnet per bridge |
| Node layout | `openstack_user_config.yml` | `provider_networks` per node |

### Key Files

| File | Purpose |
|---|---|
| `osa/README.md` | Domain overview, ownership boundaries, workflow |
| `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md` | OVN duplicate physnet incident |
| `osa/problem/haproxy-stats-socket-overwritten.md` | HAProxy config overwrite by OSA |
| `lab1/services/openstack-ansible/ovn-provider-network.yml` | Working OSA provider config snapshot |

## Acceptance Criteria

- [x] OSA conventions documented (override variables, never direct edits).
- [x] OVN bridge mapping failure pattern documented with root cause and fix.
- [x] HAProxy overwrite pattern documented with `haproxy_extra_global_options` fix.
- [x] Ownership boundaries with network and lab1 domains defined.

## Handoff Notes

- New OSA issue: first check if it's a config overwrite (use extras). If not, check `osa/problem/` for similar patterns.
- OSA version change: update `lab1/inventory/versions.md`, then `osa/README.md`.
- Provider network changes: coordinate with `network/` domain for underlay verification.
