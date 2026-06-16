# Work Catalog

> Source of truth for work unit status in openstack-lab. Keep aligned with actual unit folders and domain directories.

| Unit | Category | Status | Folder | Target | Owner | Manifest | Next Action |
|---|---|---|---|---|---|---|---|
| lab1 | cluster | done | `work/units/lab1/` | lab1 (test cluster) | — | pending | Maintain inventory; add new services |
| monitor | infrastructure | done | `work/units/monitor/` | monitoring stack | — | pending | Add new exporters as services grow |
| network | domain | done | `work/units/network/` | network knowledge base | — | pending | Update for new network topologies |
| osa | domain | done | `work/units/osa/` | OSA knowledge base | — | pending | Add new OSA problem patterns |
| _template | template | draft | `work/units/_template/` | — | — | pending | Copy template for new units |

## Column Rules

| Column | Meaning |
|---|---|
| Unit | Human-readable work unit name. |
| Category | cluster, infrastructure, domain, feature, integration, research. |
| Status | Must match status tag in unit docs: `[draft]`, `[reviewed]`, `[ready]`, `[done]`, `[failed]`, `[deprecated]`. |
| Folder | Path to the unit folder under `work/units/`. |
| Target | Version, milestone, or intended outcome. |
| Owner | Person or role currently responsible. |
| Manifest | Link to `{unit}-manifest.md` or `pending`. |
| Next Action | The next real action needed. |

## Domain Directory Mapping

These domain directories contain the real source files, services, playbooks, and problem patterns. The `work/units/{unit}/` folders provide the OS-level guide, review, and error tracking for each domain.

| Work Unit | Domain Directory | Contains |
|---|---|---|
| lab1 | `lab1/` | inventory, architecture, services, playbooks |
| monitor | `monitor/` | setup guides, playbooks, dashboards, problem patterns |
| network | `network/` | debugging guides, problem patterns |
| osa | `osa/` | OSA config patterns, problem patterns |
