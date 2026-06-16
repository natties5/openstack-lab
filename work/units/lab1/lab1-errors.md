# lab1 Errors

> Failed actions and root causes discovered during lab1 cluster work.

## 2026-05-26 — Galera IP Changed After Controller Rebuild

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute / verify |
| Command/Action | MySQL exporter connection to Galera |
| Error | `mysqld_exporter` could not connect to Galera at previously known IP |
| Root Cause | Controller node was rebuilt; Galera LXC container received a new IP from the mgmt network pool |
| Fix | Updated `galera_container` IP in `lab1/playbooks/monitoring/vars.yml`. Documented in `lab1/problem/2026-05-26-galera-ip-changed.md`. |
| Verification | `curl -s http://<controller-monlog>:9104/metrics | grep mysql_up` returns `1`. |

## Lesson Learned

- Any VM/container rebuild on mgmt network may change IPs. Monitor targets must be updated.
- The incident is documented as a reusable problem pattern in `lab1/problem/` and `monitor/problem/galera-ip-changed-after-rebuild.md`.

---

## — — Placeholder for future errors — —

Record every failed AI command/action here with Date, Phase, Command, Error, Root Cause, Fix, and Verification.
