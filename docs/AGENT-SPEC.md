# Agent Overview

> Core agents handle the pipeline. Specialist agents provide deep domain expertise on specific OpenStack services.

## Core Agents (Main Party)

| Agent | FFX | Role | Responsibility | Spec |
|---|---|---|---|---|
| **Lulu** | Black Mage | Researcher | Research requirements, evidence, alternatives, pitfalls. | `agents/core/lulu.md` |
| **Auron** | Guardian | Architect | Design from research, write executable guide + source. | `agents/core/auron.md` |
| **Wakka** | Guardian | Executor | Execute guide, verify each step, record failures. | `agents/core/wakka.md` |
| **Yuna** | Summoner | Curator | Sync catalog, docs, dependencies, close loop. | `agents/core/yuna.md` |
| **Tidus** | Blitzer | Manual Writer | Create user/operator documentation. | `agents/core/tidus.md` |

## Specialist Agents (Aeons)

| Specialist | Summoned By | Domain | Spec |
|---|---|---|---|
| **Neutron** | Auron, Wakka | OVN, provider networks, VLAN/bridge mapping | `agents/specialists/neutron.md` |

## Pipeline Flow

```text
User requirement
  ↓
Lulu (Researcher)
  → clarify intent, check inventory
  → write work/units/{unit}/{unit}-review.md
  ↓
Auron (Architect)
  → design from review, check past decisions, summon specialist if needed
  → write work/units/{unit}/{unit}.md + source/config files
  → set status [ready]
  ↓
Wakka (Executor)
  → execute guide step by step
  → verify each meaningful step
  → summon specialist for domain-specific failures
  → write errors/post-check
  → set status [done] or [failed]
  ↓
Yuna (Curator)
  → update catalog/docs/dependencies
  → verify cross-domain consistency (lab1 ↔ monitor ↔ network ↔ osa)
  → backfill lessons into problem/generic/
  → remove temp files, audit secrets
  → close loop
```

## Standalone Manual Flow

```text
User asks for manual
  ↓
Prerequisite: unit status is [done]
  ↓
Tidus (Manual Writer)
  → read guide/review/errors/manifest/source
  → ask Auron about design behavior if unclear
  → ask Wakka about pitfalls if unclear
  → ask Yuna about cross-domain dependencies
  → write work/units/{unit}/manual.md
  ↓
Yuna (Curator)
  → update catalog/docs if manual status matters
```

## Specialist Summoning Flow

```text
Core agent encounters domain question
  ↓
Check if specialist exists for the domain
  ↓ (yes)
Read specialist's triggers → does this match?
  ↓ (yes)
Apply specialist's verification patterns / known pitfalls
  ↓
Backfill new knowledge into specialist if discovered
  ↓
Return to core agent pipeline
```

## Handoff Rules

| Problem | Send To | Why |
|---|---|---|
| Requirement unclear | Lulu (Researcher) | Need context before design. |
| Evidence weak or stale | Lulu (Researcher) | Research must be refreshed. |
| Design too complex or wrong | Auron (Architect) | Source/architecture must change. |
| Command failed or check failed | Wakka (Executor) | Needs verification and error logging. |
| Domain-specific failure | Specialist (Neutron, etc.) | Deep domain diagnosis needed. |
| Repeated generic issue | Yuna (Curator) | Convert into reusable knowledge. |
| User-facing instructions unclear | Tidus (Manual Writer) | Improve user/operator documentation. |

## Cross-Ownership

| Knowledge Domain | Owner | Files |
|---|---|---|
| Research methodology | Lulu | `agents/core/lulu.md`, `docs/references/research-sources.md` |
| Components and design patterns | Auron | `docs/references/components.md` |
| Verification and failure patterns | Wakka | `docs/references/verification-patterns.md`, unit error logs |
| Dependency map and catalog | Yuna | `docs/DEPENDENCIES.md`, `work/_catalog.md` |
| Manual structure | Tidus | `agents/core/tidus.md`, unit manuals |
| Domain-specific knowledge | Specialists | `agents/specialists/{name}.md` |
| Common rules | All agents | `docs/AGENTS.md`, `docs/AGENT-SPEC.md` |
| Cluster truth | All agents | `lab1/inventory/*.md`, `lab1/architecture/*.md` |
