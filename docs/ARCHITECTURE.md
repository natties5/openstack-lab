# Architecture

> Folder responsibilities and data flow for the openstack-lab project operating system.

## Folder Purpose

| Folder | Purpose | Read By | Write By |
|---|---|---|---|
| `agents/core/` | Role specifications for core pipeline agents (FFX party). | All agents | Maintainers / agents when self-upgrading |
| `agents/specialists/` | Domain expertise for specific OpenStack services. | Core agents (summon) | Core agents / specialists (self-upgrade) |
| `docs/` | Central operating docs — rules, pipeline, dependencies. | All users and agents | Yuna (Curator) / maintainers |
| `docs/references/` | Reusable reference knowledge — components, sources, verification. | All agents | Domain owner agent |
| `work/_catalog.md` | Source of truth for work unit status. | All agents | Yuna (Curator) |
| `work/units/{unit}/` | Per-unit guide, research, errors, source, checks. | All agents | Lulu, Auron, Wakka, Yuna, Tidus |
| `problem/generic/` | Reusable troubleshooting patterns (consolidated from domains). | All agents | Wakka / Yuna |
| `scripts/` | Automation helpers and templates. | Users and agents | Maintainers |
| `lab1/` | Cluster-specific inventory, architecture, services, playbooks. | All agents | Domain maintainers |
| `monitor/` | Monitoring stack guides, playbooks, dashboards, problem patterns. | All agents | Domain maintainers |
| `network/` | Network domain knowledge, debugging guides. | All agents | Domain maintainers |
| `osa/` | OpenStack-Ansible configuration and problem patterns. | All agents | Domain maintainers |

## Data Flow

```text
Requirement
  ↓
Check inventory (lab1/inventory/*.md) for constraints
  ↓
Research evidence and constraints (Lulu)
  ↓                         ↓ (if service-specific)
  ↓               Summon Specialist for deep context
  ↓
Design guide and source (Auron)
  ↓                         ↓ (if domain design question)
  ↓               Summon Specialist for pattern verification
  ↓
Execute and verify (Wakka)
  ↓                         ↓ (if domain failure)
  ↓               Summon Specialist for deep diagnosis
  ↓
Record errors and manifest
  ↓
Update catalog and docs (Yuna)
  → Verify cross-domain consistency
  → lab1 IPs match monitor targets?
  → OSA configs match network bridges?
  ↓
Write user/operator manual if needed (Tidus)
```

## File Ownership

| File | Owner | Purpose |
|---|---|---|
| `docs/AGENTS.md` | All agents | Common rules + OpenStack-lab specific rules. |
| `docs/AGENT-SPEC.md` | All agents | Role, handoff, and specialist summoning overview. |
| `docs/PIPELINE.md` | Wakka + Yuna | Operational flow with OpenStack phases. |
| `docs/DEPENDENCIES.md` | Yuna | Cross-domain change ripple map. |
| `docs/references/components.md` | Auron | Reusable design components and patterns. |
| `docs/references/research-sources.md` | Lulu | Research methods and sources. |
| `docs/references/verification-patterns.md` | Wakka | Verification checks and failure routing. |
| `work/_catalog.md` | Yuna | Status and next action overview. |
| `problem/generic/` | Wakka + Yuna | Reusable incident patterns. |
| `agents/specialists/{name}.md` | Specialist | Domain knowledge, patterns, pitfalls. |
| `lab1/inventory/*.md` | Cluster maintainer | IPs, networks, versions — the source of truth. |
| `lab1/architecture/*.md` | Cluster maintainer | Design decisions and topology. |

## Temp And Secret Policy

- Put temporary runtime files in ignored temp folders only.
- Delete temp files after the workflow ends.
- Never record credentials, private keys, tokens, customer data, runtime passwords, or environment-specific secrets in tracked files.
- Use `lookup('env', ...)` with `no_log: true` in Ansible playbooks for secrets.
- `.env.example` files must have placeholders only.
- Manifest files store reproducible non-secret facts only.
