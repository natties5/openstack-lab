# Contributing Workflow

> How to contribute to the openstack-lab project through the Project Operating System.

## Before Starting

1. Read `docs/AGENTS.md` — especially the OpenStack-Lab specific rules.
2. Read `docs/AGENT-SPEC.md` — understand agent roles and handoffs.
3. Check `work/_catalog.md` — what's the current state? Does the unit already exist?
4. Check whether the unit folder already exists under `work/units/`.
5. Check `docs/DEPENDENCIES.md` — what files might be affected by your change?
6. Check `lab1/inventory/` — is the truth you need already documented?

## Which Agent Should You Act As?

| Situation | Agent |
|---|---|
| New task, no research exists | Lulu (Researcher) |
| Research done, needs design/guide | Auron (Architect) |
| Guide ready, needs execution | Wakka (Executor) |
| Work complete, needs doc sync | Yuna (Curator) |
| User needs a manual | Tidus (Manual Writer) |
| Deep domain question (OVN, Heat, etc.) | Summon the Specialist |

## During Work

- Keep changes small and aligned with your agent role.
- Read your agent's spec file in `agents/core/` before starting.
- Read `docs/PIPELINE.md` for the phase you're in.
- If you hit a domain question (Neutron, OVN, provider networks), summon the specialist at `agents/specialists/neutron.md`.
- Update error logs (`{unit}-errors.md`) immediately when AI instructions fail — don't wait.
- Update dependency-related files as soon as a new cross-domain relationship is discovered.
- Do not store secrets or temporary runtime data in tracked files.
- Never edit OSA-managed config files directly — use override variables in `user_variables.yml`.

## OpenStack-Specific Rules

- **Read inventory first**: `lab1/inventory/vm.md`, `lab1/inventory/networks.md`, `lab1/inventory/versions.md` before diagnosing any issue.
- **One bridge, one physnet**: Always. See `docs/references/components.md`.
- **Architecture matters**: Verify container image architecture before deploying (lab1 is x86_64).
- **Secrets via env vars**: Use `lookup('env', ...)` with `no_log: true` in Ansible.
- **Cross-domain consistency**: lab1 IPs must match monitor targets. OSA configs must match network bridges.

## Before Closing

- [ ] Unit status tag matches actual state.
- [ ] `work/_catalog.md` is updated.
- [ ] Error log (`{unit}-errors.md`) is updated if anything failed.
- [ ] Manifest (`{unit}-manifest.md`) exists for completed units when useful.
- [ ] `docs/DEPENDENCIES.md` was checked — any new cross-domain dependency documented.
- [ ] Cross-domain consistency verified (lab1 ↔ monitor ↔ network ↔ osa).
- [ ] If a reusable pattern was discovered, it's in `problem/generic/`.
- [ ] If a specialist was involved, their spec was updated with new knowledge.
- [ ] No secrets or temp files are tracked.
- [ ] If the change affects user operations, Tidus (Manual Writer) has been summoned.

## Self-Upgrade

Agents may update their owned knowledge files only after real work proves a lesson:

| Agent | Upgrades | Only When |
|---|---|---|
| Lulu | `docs/references/research-sources.md` | Real research proves a new source or query pattern |
| Auron | `docs/references/components.md` | Real design uses/changes/rejects a component pattern |
| Wakka | `docs/references/verification-patterns.md` | Real execution reveals a reusable check |
| Yuna | `docs/DEPENDENCIES.md` | Real work discovers a missing file dependency |
| Tidus | `agents/core/tidus.md` | Real manual reveals a reusable section pattern |
| Specialist | `agents/specialists/{name}.md` | Real incident reveals a new pitfall or verification in their domain |

## Adding a New Specialist

1. Copy `agents/specialists/_template.md` → `agents/specialists/{service}.md`.
2. Fill in: Domain, Triggers, Summoned By, Knowledge, Verification Patterns, Known Pitfalls.
3. Add the specialist to the roster in `docs/AGENT-SPEC.md` and `agents/README.md`.
4. Yuna updates `docs/DEPENDENCIES.md` if the specialist references cross-domain files.

## Adding a New Work Unit

1. Copy `work/units/_template/` → `work/units/{unit}/`.
2. Fill in `{unit}.md`, `{unit}-review.md`, and `{unit}-errors.md`.
3. Add the unit row to `work/_catalog.md`.
4. Yuna updates `docs/DEPENDENCIES.md` for new cross-domain relationships.
