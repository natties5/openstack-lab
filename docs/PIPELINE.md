# Pipeline

> Reusable workflow for taking a work unit from requirement to verified deliverable. Adapted for OpenStack OSA deployments on Proxmox.

## Phase 0: Intake And Pre-Flight

Read before asking:

| Question | Source |
|---|---|
| Does this unit already exist? | `work/_catalog.md`, `work/units/{unit}/` |
| What cluster resources are available? | `lab1/inventory/vm.md`, `lab1/inventory/networks.md`, `lab1/inventory/ips.md` |
| What versions are deployed? | `lab1/inventory/versions.md` |
| What architecture decisions exist? | `lab1/architecture/decisions.md` |
| Is research complete? | `{unit}-review.md` |
| Is execution guide ready? | `{unit}.md` status tag |
| What docs must change together? | `docs/DEPENDENCIES.md` |
| Are there known similar problems? | `problem/generic/`, domain `*/problem/` |
| Is this a service-specific question? | `agents/specialists/` — consider summoning |

## Phase 1: Research

Lulu (Researcher) clarifies intent and writes `{unit}-review.md`.

### OpenStack-Specific Research Steps
1. Check `lab1/inventory/versions.md` for the exact OpenStack, OSA, Ubuntu, kernel versions.
2. Cross-reference with official OpenStack release notes for compatibility.
3. Check `lab1/architecture/decisions.md` for any relevant past decisions.
4. For OSA questions: search `opendev.org/openstack/openstack-ansible` for the exact release branch.
5. For Proxmox questions: search `pve.proxmox.com/wiki` for the installed version.
6. For container images: verify architecture compatibility (amd64 vs arm64).

### Required Sections
- User intent and constraints (reference lab1 inventory).
- Evidence sources (with links, dates, and relevance to lab1).
- Alternatives and tradeoffs.
- Known pitfalls (check `problem/generic/` and domain `*/problem/`).
- Requirements by priority (Must/Should/Could).
- Open questions.

## Phase 2: Design

Auron (Architect) reads the review and writes `{unit}.md` plus source/config files.

### OpenStack-Specific Design Steps
1. Read `docs/references/components.md` for proven patterns.
2. Check `lab1/architecture/decisions.md` — do not contradict past decisions without explicit justification.
3. If touching provider networks, VLANs, or bridges: summon Neutron specialist.
4. If designing an OSA config change: check `osa/README.md` for conventions.
5. If designing monitoring: check `monitor/playbooks/` for existing playbook structure.
6. Never design around direct file edits of OSA-managed configs (`/etc/haproxy/haproxy.cfg`, etc.).

### Required Guide Sections
- Design summary (how it fits into the existing lab1 stack).
- Component choices and reasons (cite evidence from review).
- Step-by-step implementation guide (executable commands, machine/container to run on).
- Acceptance criteria (verifiable by Wakka).
- Rollback or failure notes if applicable.
- Status tag `[ready]` when another agent can execute.

## Phase 3: Execute And Verify

Wakka (Executor) follows the guide exactly.

### OpenStack-Specific Execution Rules
- Before any change: check running state (`lxc-ls -f`, `docker ps`, `ovs-vsctl show`).
- After any network change: verify OVN bridge mappings, OVS state, provider connectivity.
- After any OSA config change: verify the affected service is running and healthy.
- After any monitoring change: verify Prometheus targets are healthy (`curl /api/v1/targets`).
- If something fails, write `{unit}-errors.md` immediately — do not silently improvise.
- If the failure is domain-specific, summon the relevant specialist.
- If a guide bug is confirmed, fix the guide/source and record the root cause.
- Write or update `{unit}-post-check.md` with real verification steps and results.

### Verification Patterns (Quick Reference)
| Domain | Quick Check |
|---|---|
| OVN | `ovs-vsctl get open . external_ids:ovn-bridge-mappings` |
| Provider net | `openstack network show <name>`, `tcpdump -i <tap> -c5 -nne vlan` |
| HAProxy | `echo "show stat" \| socat /var/run/haproxy.stat stdio` |
| MySQL/Galera | `mysql -h 172.90.2.183 -u <user> -p -e "SHOW STATUS LIKE 'wsrep%'"` |
| Prometheus | `curl -s http://<monitor>:9090/api/v1/targets \| jq '.data.activeTargets[].health'` |

Full patterns at `docs/references/verification-patterns.md`.

## Phase 4: Close Loop

Yuna (Curator) updates everything.

### OpenStack-Specific Close-Loop Steps
1. Update `work/_catalog.md` status and next action.
2. Update unit status tag.
3. Update manifest if work completed.
4. Cross-domain consistency check:
   - Do `lab1/inventory/vm.md` IPs match `monitor/playbooks/` targets?
   - Do `lab1/inventory/networks.md` bridges match `osa/` provider configs?
   - Do `network/` problem patterns reference correct `lab1/` inventory?
5. Backfill reusable lessons into `problem/generic/`.
6. If a specialist was involved, update their known pitfalls if new ones were found.
7. Dependency map updated if new relationships discovered.
8. README or overview docs updated if public status changed.
9. Temp files removed and no secrets tracked.

## Phase 5: Manual

Tidus (Manual Writer) creates `manual.md` when a user/operator needs handoff docs.

### Manual Must Include
- Overview (where this fits in the lab1 stack).
- Access or usage instructions (IPs, ports, credentials source).
- Common commands or operations (with expected results).
- Configuration points (env vars, user_variables.yml, etc.).
- Troubleshooting (symptom → cause → fix, referencing problem/ patterns).
- Backup/restore or recovery if relevant.
- Version/source notes from manifest.

## Bug Classification

| Type | Example from This Project | Default Action |
|---|---|---|
| Requirement bug | Missing constraint on OSA version | Return to Lulu (Researcher). |
| Design bug | physnet1 + physnet2 on same bridge | Auron (Architect) fixes design, summons Neutron specialist. |
| Guide bug | Command references wrong container | Wakka (Executor) logs, Auron fixes guide. |
| Verification bug | Post-check misses key step | Wakka fixes post-check. |
| Domain bug | OVN port binding failure | Wakka summons Neutron specialist. |
| Cross-domain bug | lab1 IP changed, monitor targets stale | Yuna (Curator) updates all affected files. |
| Documentation bug | User cannot follow manual | Tidus (Manual Writer) or Yuna fixes docs. |
