# Dependency Map

> When file A changes, which file B must be checked or updated? Based on real cross-domain relationships in the openstack-lab project.

## Forward Dependency Matrix

| If You Change | Then Check/Update | Why | Priority |
|---|---|---|---|
| `lab1/inventory/vm.md` | `lab1/playbooks/monitoring/vars.yml` | IPs for monitoring targets must match. | High |
| `lab1/inventory/vm.md` | `lab1/playbooks/monitoring/inventory/monitoring-hosts.yml` | Host groups and ansible_host must match IPs. | High |
| `lab1/inventory/vm.md` | `monitor/setup/*.md` | Service location docs reference IPs. | Medium |
| `lab1/inventory/networks.md` | `lab1/services/openstack-ansible/ovn-provider-network.yml` | Bridge name, VLAN ID, physnet must match. | High |
| `lab1/inventory/networks.md` | `network/problem/provider-vlan-underlay-proxmox.md` | VLAN trunk definitions must match. | Medium |
| `lab1/inventory/networks.md` | `network/problem/provider-path-debug-checklist.md` | Bridge/VLAN references must be current. | Medium |
| `lab1/inventory/networks.md` | `lab1/services/gateway/gateway-nat-setup.md` | Gateway IP, provider subnet must match. | High |
| `lab1/inventory/versions.md` | `osa/README.md` | Version references must stay current. | Medium |
| `lab1/inventory/versions.md` | `monitor/playbooks/` (any) | Docker images, package versions may need update. | Low |
| `lab1/inventory/ips.md` | `lab1/inventory/vm.md` | IP pool reservations and VM allocations must align. | High |
| `lab1/architecture/decisions.md` | All domain READMEs | New decisions may override domain patterns. | High |
| `lab1/services/gateway/gateway-nat-setup.md` | `network/problem/provider-vlan-underlay-proxmox.md` | NAT setup is the fix for provider reachability. | Medium |
| `monitor/playbooks/site.yml` | `monitor/playbooks/teardown.yml` | New playbooks must have teardown steps. | Medium |
| `monitor/playbooks/vars.yml` | `lab1/playbooks/monitoring/vars.yml` | Template variables must be overridable per cluster. | Medium |
| `monitor/problem/` (any) | `problem/generic/` | Repeated pattern should become reusable. | Medium |
| `network/problem/` (any) | `problem/generic/` | Repeated pattern should become reusable. | Medium |
| `osa/problem/` (any) | `problem/generic/` | Repeated pattern should become reusable. | Medium |
| `work/_catalog.md` | `README.md` or project overview | Public status may be stale. | High |
| `work/units/{unit}/{unit}-review.md` | `work/_catalog.md` | Status may become `[reviewed]`. | Medium |
| `work/units/{unit}/{unit}.md` | `{unit}-post-check.md` | Verification may need to change. | High |
| `work/units/{unit}/{unit}.md` | `work/_catalog.md` | Status/next action may change. | High |
| Unit source/config files | `{unit}.md` | Guide must match real source. | High |
| `{unit}-errors.md` | `{unit}-review.md` | Lessons learned may need backfill. | Medium |
| `{unit}-errors.md` | `problem/generic/` | Repeated issue should become reusable. | Medium |
| `{unit}-errors.md` | `agents/specialists/{name}.md` | New pitfall discovered for a specialist domain. | Medium |
| `{unit}-manifest.md` | `work/_catalog.md` | Catalog should link to manifest. | Medium |
| `manual.md` | `work/_catalog.md` | Manual availability may be tracked. | Low |
| `docs/references/components.md` | `agents/core/auron.md` | Design rules may need update. | Medium |
| `docs/references/research-sources.md` | `agents/core/lulu.md` | Research method may need update. | Medium |
| `docs/references/verification-patterns.md` | `agents/core/wakka.md` | Execution rules may need update. | Medium |
| `docs/PIPELINE.md` | `docs/DEPENDENCIES.md` | Workflow changes often affect dependency mapping. | High |
| `agents/specialists/{name}.md` | `docs/AGENT-SPEC.md` | Specialist roster may need update. | Low |
| Folder structure changes | `docs/ARCHITECTURE.md` | Folder tree and ownership must match. | High |
| `agents/specialists/neutron.md` | `osa/problem/ovn-port-binding-*.md` | Specialist must reflect latest known fixes. | Medium |
| `agents/specialists/neutron.md` | `network/problem/provider-vlan-*.md` | Specialist must reflect latest underlay patterns. | Medium |

## Reverse Dependency

| File | Used By | Purpose |
|---|---|---|
| `docs/AGENTS.md` | All agents | Common operating rules. |
| `docs/AGENT-SPEC.md` | All agents | Role overview and handoffs. |
| `docs/PIPELINE.md` | Wakka, Yuna | Execution workflow and bug routing. |
| `docs/DEPENDENCIES.md` | Yuna, all editors | Change ripple map. |
| `docs/references/components.md` | Auron | Component and pattern selection. |
| `docs/references/research-sources.md` | Lulu | Research methods and source quality. |
| `docs/references/verification-patterns.md` | Wakka | Verification checks. |
| `work/_catalog.md` | All agents | Status source of truth. |
| `work/units/{unit}/{unit}.md` | Auron, Wakka, Yuna | Main guide/source of truth. |
| `work/units/{unit}/{unit}-review.md` | Lulu, Auron, Yuna | Requirements and evidence. |
| `work/units/{unit}/{unit}-errors.md` | Wakka, Yuna | Failure learning log. |
| `work/units/{unit}/manual.md` | Tidus, users | User/operator guide. |
| `agents/specialists/{name}.md` | Core agents | Domain expertise when summoned. |
| `lab1/inventory/vm.md` | All agents | VM list, IPs, specs — truth for all domains. |
| `lab1/inventory/networks.md` | All agents | VLANs, bridges, subnets — truth for network domain. |
| `lab1/inventory/versions.md` | All agents | Component versions — truth for OSA domain. |
| `lab1/architecture/decisions.md` | All agents | Past design decisions. |

## Pre-Close Checklist

- [ ] Catalog status matches reality.
- [ ] Unit status tag matches reality.
- [ ] Error log includes failed AI actions.
- [ ] Manifest contains non-secret version/history if completed.
- [ ] Dependency matrix checked for affected files.
- [ ] Cross-domain consistency verified (lab1 IPs ↔ monitor targets ↔ network bridges ↔ OSA configs).
- [ ] Generic problem documented if pattern repeated.
- [ ] Specialist updated if new domain knowledge found.
- [ ] No temp files or secrets are tracked.
- [ ] Internal links still make sense.
