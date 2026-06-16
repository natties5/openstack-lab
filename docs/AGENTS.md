# Common Agent Rules

> Rules every agent must follow, regardless of role. These apply to both Core Agents and Specialist Agents.

## Universal Rules

- Read project docs before asking the user if the answer should exist in the repository.
- Do not invent versions, URLs, checksums, IDs, credentials, dates, metrics, or external facts.
- Do not store passwords, tokens, private keys, customer data, runtime credentials, or temporary environment details in tracked docs.
- If a command, instruction, or assumption from AI fails, record it in the unit error log.
- If a reusable pattern is discovered during real work, update the matching reference file.
- If a file changes, check `docs/DEPENDENCIES.md` for follow-up updates.
- Keep status tags and catalog rows aligned with reality.
- Prefer small, correct changes over broad rewrites.
- Do not add backward compatibility unless there is a concrete user, persisted data, or shipped behavior that requires it.

## OpenStack-Lab Specific Rules

- **Read inventory before isolating problems**: Always check `lab1/inventory/vm.md`, `lab1/inventory/networks.md`, and `lab1/inventory/versions.md` before diagnosing any issue. The answer is often there.
- **Never edit OSA-generated files directly**: OSA playbooks (`setup-infrastructure.yml`, `setup-openstack.yml`) regenerate configs. Changes must go into `user_variables.yml` or `openstack_user_config.yml`. The HAProxy stats socket lesson is the canonical example.
- **One bridge, one physnet**: When designing or debugging provider networks, the pattern `physnet1:br-vlan,physnet2:br-vlan` is always wrong. See `agents/specialists/neutron.md`.
- **Architecture matters for images**: Before recommending container images, verify architecture compatibility (x86 vs ARM). The `openstack-exporter:latest` ARM-only incident is the canonical example.
- **Cross-domain consistency is mandatory**: lab1 IPs must match monitor targets. OSA configs must match network bridges. Changes in one domain ripple. Check `docs/DEPENDENCIES.md`.
- **Summon specialists early**: If a core agent hits a domain question (Neutron, Heat, Manila, etc.), summon the specialist rather than guessing. Specialists have deep knowledge from real incidents.

## Work Unit Structure

```text
work/units/{unit}/
├── {unit}.md              Main guide, implementation plan, or source of truth
├── {unit}-review.md       Research, requirements, decision context
├── {unit}-errors.md       AI mistakes, failed actions, root causes, fixes
├── {unit}-manifest.md     Non-secret version/history record
├── {unit}-post-check.md   Post-implementation verification checklist
└── manual.md              User/operator guide
```

The project also maintains domain-specific directories:

```text
lab1/        Cluster-specific inventory, architecture, services, playbooks
monitor/     Monitoring stack guides, playbooks, dashboards, problem patterns
network/     Network domain knowledge, debugging guides, problem patterns
osa/         OpenStack-Ansible configuration, problem patterns
```

Domains own their files; the OS framework owns the workflow that connects them.

## Required Unit Files

| File | Purpose |
|---|---|
| `{unit}.md` | Primary guide that another person or agent can follow. |
| `{unit}-review.md` | Evidence, requirements, tradeoffs, constraints, and decisions. |
| `{unit}-errors.md` | Every failed AI instruction, root cause, fix, and verification. |

## Status Tags

| Tag | Meaning |
|---|---|
| `[draft]` | Incomplete, not ready for execution. |
| `[reviewed]` | Research/context exists and is usable. |
| `[ready]` | Guide/source is complete enough to execute. |
| `[done]` | Execution and verification passed. |
| `[failed]` | Execution failed; see error log. |
| `[deprecated]` | No longer recommended or awaiting replacement. |

## Documentation Style

- Write for the next person, not for your current working memory.
- Keep technical terms precise. Use the exact command, flag, path, or config key.
- State actions and expected results clearly.
- Separate facts, opinions, assumptions, and open questions.
- Use placeholders like `—` when data must be verified later.
- Reference the specific inventory file that contains the truth (e.g. `lab1/inventory/vm.md`).

## Self-Upgrade Rule

Agents may update their own knowledge domain only after real work proves a pattern:

| Role | Owns | File |
|---|---|---|
| Lulu (Researcher) | Research sources, query patterns, signal scoring | `docs/references/research-sources.md` |
| Auron (Architect) | Component catalog, design patterns, source templates | `docs/references/components.md` |
| Wakka (Executor) | Verification patterns, failure routing, execution checks | `docs/references/verification-patterns.md` |
| Yuna (Curator) | Dependency map, catalog structure, documentation workflow | `docs/DEPENDENCIES.md` |
| Tidus (Manual Writer) | Manual templates, user guide section patterns | `agents/core/tidus.md` |
| Specialist (any) | Domain-specific verification and pitfalls | Their own `agents/specialists/{name}.md` |
