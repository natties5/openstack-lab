# osa Review

## User Intent

Maintain a knowledge base of OpenStack-Ansible configuration patterns, conventions, and failure modes specific to the lab1 cluster — so that future OSA issues can be diagnosed with known patterns rather than from scratch.

## Constraints

- **OSA Release**: 2024.1 (DALMATIAN), OpenStack 32.1.1.
- **Deployment model**: LXC containers on controller, bare-metal on compute.
- **Key config files**: `user_variables.yml`, `openstack_user_config.yml`.
- **OVN**: provider networks with VLAN, single physnet per bridge.
- **Rule**: Never edit OSA-managed configs directly. Use override variables or accept OSA will overwrite.

## Evidence Sources

| Source | Signal | Notes |
|---|---|---|
| `opendev.org/openstack/openstack-ansible` stable/2024.1 | Must | OSA source, playbooks, variable definitions |
| `docs.openstack.org/openstack-ansible/latest` | Must | Official deployment and config reference |
| `lab1/services/openstack-ansible/ovn-provider-network.yml` | Must | Proven working config for lab1 |
| `lab1/inventory/versions.md` | Must | Exact component versions |
| Real OSA failures on lab1 | Must | HAProxy overwrite, OVN binding failure |

## Alternatives Considered

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| OSA override variables (chosen) | Preserved across runs, documented | Must find the right variable name | Chosen |
| Direct file edits | Faster for one-off | Lost on next playbook run | Rejected — proven unreliable |
| OSA overrides via conf.d/ | More flexible | OSA doesn't always support this pattern | Use where available |

## Requirements

| Priority | Requirement | Reason |
|---|---|---|
| Must | Document that direct config edits are overwritten by OSA | Prevent repeated mistakes |
| Must | Document `haproxy_extra_global_options` pattern | HAProxy stats socket needed for monitoring |
| Must | Document one-physnet-per-bridge rule | OVN port binding breaks otherwise |
| Should | Document typical OSA variable names for common overrides | Speed up future config changes |
| Should | Document OSA playbook order for targeted changes | Avoid running full deploy for minor changes |

## Pitfalls

- OSA `setup-infrastructure.yml` regenerates HAProxy config from templates — any manual edits are lost.
- OVN bridge mappings with duplicate physnets cause `Value not unique` error.
- Changing `user_variables.yml` requires re-running the relevant OSA playbook — not all changes are picked up automatically.
- OSA version changes between releases can change variable names and defaults.

## Open Questions

- None — OSA domain is in a stable `[done]` state.
