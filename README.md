# Project Operating System — OpenStack-Lab

> AI agent workflow framework for the openstack-lab project. Five FFX-themed core agents collaborate through a defined pipeline, with specialist agents (Aeons) providing deep domain expertise on specific OpenStack services.

## Purpose

This folder is the brain of the openstack-lab project. It defines:
- **Who does what**: 5 core agents (Lulu, Auron, Wakka, Yuna, Tidus) + specialists
- **How work flows**: Research → Design → Execute → Verify → Close Loop
- **What depends on what**: Cross-domain dependency map
- **What we learned**: Reusable patterns from real incidents

## Core Ideas

- **1 work unit = 1 folder**: lab1, monitor, network, osa each have their own unit folder.
- **Research before design**: Every decision starts from inventory truth (`lab1/inventory/*.md`), official docs, and real lab1 experiments.
- **Design follows evidence**: Architecture chosen because it fits the need, not because it's familiar.
- **Execution is verified**: Wakka verifies every meaningful step with real commands (`ovs-vsctl`, `tcpdump`, `curl Prometheus`).
- **Errors become knowledge**: Failed commands, wrong assumptions, and root causes are written into error logs and generic problem patterns.
- **Status matches reality**: The work catalog (`work/_catalog.md`) must reflect actual state.
- **Every change ripples**: Changing a lab1 IP means updating monitor targets, network docs, and OSA configs.
- **Self-upgrade from real work only**: Agents upgrade their knowledge only when a real task proves the lesson.
- **Specialists are Aeons**: Core agents summon specialists (Neutron, Heat, Manila...) when they need deep domain expertise.

## Agent Roster (FFX Party)

| Agent | Role | FFX | Trigger |
|---|---|---|---|
| [Lulu](agents/core/lulu.md) | Researcher | Black Mage | New work unit, no review exists |
| [Auron](agents/core/auron.md) | Architect | Guardian | Review exists, guide needed |
| [Wakka](agents/core/wakka.md) | Executor | Guardian | Guide status is `[ready]` |
| [Yuna](agents/core/yuna.md) | Curator | Summoner | Execution done or failed |
| [Tidus](agents/core/tidus.md) | Manual Writer | Blitzer | User request + unit `[done]` |

### Specialist Agents (Aeons)

| Specialist | Domain | Spec |
|---|---|---|
| [Neutron](agents/specialists/neutron.md) | OVN, provider networks, VLAN/bridge mapping | Summoned by Auron, Wakka |

## Folder Structure

```text
project-operating-system/
├── agents/
│   ├── core/              ← Main party (pipeline roles)
│   │   ├── lulu.md        ← Researcher
│   │   ├── auron.md       ← Architect
│   │   ├── wakka.md       ← Executor
│   │   ├── yuna.md        ← Curator
│   │   └── tidus.md       ← Manual Writer
│   └── specialists/       ← Aeons (domain experts)
│       ├── _template.md
│       └── neutron.md     ← OVN/Neutron specialist
├── docs/
│   ├── AGENTS.md           ← Common rules + OpenStack-lab specifics
│   ├── AGENT-SPEC.md       ← Agent roles, handoffs, specialist summoning
│   ├── ARCHITECTURE.md     ← Folder responsibilities and data flow
│   ├── PIPELINE.md         ← Workflow phases with OpenStack steps
│   ├── DEPENDENCIES.md     ← Cross-domain file dependency matrix
│   └── references/
│       ├── components.md   ← Proven design patterns
│       ├── research-sources.md ← Research methods and sources
│       └── verification-patterns.md ← Reusable verification checks
├── work/
│   ├── _catalog.md         ← Unit status source of truth
│   ├── _manifest-template.md
│   ├── _check-template.md
│   └── units/
│       ├── _template/      ← Template for new units
│       ├── lab1/           ← Cluster unit
│       ├── monitor/        ← Monitoring unit
│       ├── network/        ← Network unit
│       └── osa/            ← OSA unit
├── problem/
│   ├── _template.md
│   └── generic/            ← Reusable cross-domain patterns
├── scripts/
└── CONTRIBUTING.md
```

## Read Order

1. `docs/AGENTS.md` — Common rules every agent follows.
2. `docs/AGENT-SPEC.md` — Who does what and how they hand off.
3. `docs/ARCHITECTURE.md` — What lives where and why.
4. `docs/PIPELINE.md` — Step-by-step workflow from idea to done.
5. `docs/DEPENDENCIES.md` — What to check when any file changes.
6. `work/_catalog.md` — Current status of all work units.

## Quick Start: Using an Agent

1. Identify which agent you need (see table above).
2. Read their spec in `agents/core/{name}.md`.
3. If domain-specific, check `agents/specialists/` — summon if needed.
4. Follow the pipeline in `docs/PIPELINE.md`.
5. Record everything (errors, manifest, lessons).

## The Pipeline (Summary)

```
User requirement
  ↓
Lulu (Research) → writes {unit}-review.md
  ↓
Auron (Design) → writes {unit}.md + source → [ready]
  ↓                     ↓ (domain question?)
  ↓              Summons Specialist (Neutron, etc.)
  ↓
Wakka (Execute) → follows guide, verifies → [done]/[failed]
  ↓                     ↓ (domain failure?)
  ↓              Summons Specialist for diagnosis
  ↓
Yuna (Curate) → syncs catalog, docs, dependencies → closes loop
  ↓
Tidus (Manual) → writes user/operator manual (if requested)
```

## Project Domains

The OS framework operates across four domains in this project:

| Domain | Directory | Purpose |
|---|---|---|
| **lab1** | `../lab1/` | Cluster inventory, services, playbooks — the physical and logical truth |
| **monitor** | `../monitor/` | Monitoring stack, exporters, dashboards, reusable playbooks |
| **network** | `../network/` | Network debugging, VLAN underlay, provider connectivity |
| **osa** | `../osa/` | OpenStack-Ansible config patterns, troubleshooting |

The framework connects them — changing a lab1 IP ripples to monitor targets, network docs, and OSA configs. The dependency map (`docs/DEPENDENCIES.md`) tracks this.
