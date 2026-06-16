# Agents — OpenStack-Lab

> AI agent architecture for the openstack-lab project. Five core agents handle the pipeline (like the FFX party), while specialist agents provide deep domain expertise on specific OpenStack services (like Aeons).

## Directory

```
agents/
├── core/              # Main party — pipeline roles
│   ├── lulu.md        # Researcher
│   ├── auron.md       # Architect
│   ├── wakka.md       # Executor
│   ├── yuna.md        # Curator
│   └── tidus.md       # Manual Writer
├── specialists/       # Aeons — deep domain expertise
│   ├── _template.md   # Template for creating new specialists
│   └── neutron.md     # OVN/Neutron specialist
└── README.md          # This file
```

## Core Agents (Pipeline)

| Agent | FFX | Role | Trigger |
|---|---|---|---|
| **Lulu** | Black Mage | Research requirements, evidence, alternatives | New work unit, no review exists |
| **Auron** | Guardian | Design from research, write guide + source | Review exists, guide needed |
| **Wakka** | Guardian | Execute guide, verify, record failures | Guide status is `[ready]` |
| **Yuna** | Summoner | Sync catalog, docs, dependencies, close loop | Execution done or failed |
| **Tidus** | Blitzer | Write user/operator manuals | User request + unit `[done]` |

## Specialist Agents (Aeons)

Specialists are summoned by core agents when deep domain expertise is needed. They have no pipeline of their own — they provide knowledge, verification patterns, and known pitfalls.

| Specialist | Summoned By | Domain |
|---|---|---|
| **Neutron** | Auron, Wakka | OVN, provider networks, port binding, VLAN/bridge mapping |

### When to Summon a Specialist

- Auron hits a design question in a specific service domain.
- Wakka hits a verification failure he cannot diagnose from general knowledge.
- Lulu needs deep domain context before researching alternatives.

### Adding a New Specialist

1. Copy `specialists/_template.md` → `specialists/{service}.md`
2. Fill in: domain, triggers, summoned-by, knowledge base, verification patterns, known pitfalls.
3. Add the row to the table above.
4. Yuna (Curator) updates `docs/DEPENDENCIES.md` if the specialist references cross-domain files.

## Pipeline Flow

```text
User requirement
  ↓
Lulu (Researcher) → clarifies intent → writes review
  ↓
Auron (Architect) → designs from review → writes guide + source → [ready]
  ↓
Wakka (Executor) → executes guide → verifies → records errors → [done]/[failed]
  ↓                      ↓ (if domain issue)
  ↓               Summons Specialist (Neutron, Heat, Manila...)
  ↓
Yuna (Curator) → syncs catalog/docs/dependencies → closes loop
  ↓ (if user asks)
Tidus (Manual Writer) → writes user/operator manual
```

## Core Rules (All Agents)

See `docs/AGENTS.md` for universal rules that apply to every agent, core and specialist alike.
