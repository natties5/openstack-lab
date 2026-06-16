# monitor Errors

> Failed actions and root causes discovered during monitoring stack deployment.

## 2026-05-15 — Docker Ansible Galaxy Warning on Ubuntu Noble

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute |
| Command/Action | Ansible `ansible_distribution_release` not matching in Docker playbook |
| Error | Docker GPG key task failed because `ansible_distribution_release` was undefined or wrong |
| Root Cause | MAAS-deployed VMs had inconsistent Ansible facts; `lsb_release` not installed |
| Fix | Added `ansible_distribution_release` fallback. Documented in `monitor/problem/docker-ansible-distribution-release-undefined.md`. |
| Verification | Playbook `01-docker.yml` runs successfully on all targets. |

---

## 2026-05-18 — node_exporter rootfs Flag Missing

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute |
| Command/Action | `docker run prom/node-exporter:latest` without `--path.rootfs=/host` |
| Error | Host metrics (disk, filesystem) were incorrect or empty |
| Root Cause | node_exporter needs `--path.rootfs=/host` when `/` is bind-mounted to `/host` |
| Fix | Added `--path.rootfs=/host` flag. Documented in `monitor/problem/node-exporter-rootfs-flag.md`. |
| Verification | `curl http://<host>:9100/metrics | grep node_filesystem` returns correct data. |

---

## 2026-05-20 — HAProxy Exporter Socket Not Found

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute |
| Command/Action | `docker run` haproxy_exporter with `--haproxy.scrape-uri=unix:/var/run/haproxy.stat` |
| Error | `unix:/var/run/haproxy.stat: no such file or directory` |
| Root Cause | OSA's `setup-infrastructure.yml` overwrote manual HAProxy config, removing the stats socket line |
| Fix | Added `haproxy_extra_global_options` to `user_variables.yml` instead. Documented in `osa/problem/haproxy-stats-socket-overwritten.md` and `monitor/problem/haproxy-exporter-socket-not-found.md`. |
| Verification | `echo "show stat" | socat /var/run/haproxy.stat stdio` returns stats table. |
| Specialist | Neutron (not applicable — HAProxy, not OVN) |

---

## 2026-05-20 — MySQL Exporter Credentials Wrong

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute |
| Command/Action | mysqld_exporter connecting with wrong credentials |
| Error | `mysql_up 0` in metrics output |
| Root Cause | `.my.cnf` had incorrect user/password or wrong Galera container IP |
| Fix | Corrected credentials, verified Galera container IP. Documented in `monitor/problem/mysqld-exporter-credentials-wrong.md`. |
| Verification | `curl http://<controller>:9104/metrics | grep mysql_up` returns `1`. |

---

## 2026-05-20 — MySQL Exporter .my.cnf Permission

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute |
| Command/Action | mysqld_exporter reading `.my.cnf` from Docker bind mount |
| Error | mysqld_exporter could not read `.my.cnf` — permission denied |
| Root Cause | `.my.cnf` had permissions 0600 on host; Docker container user could not read it |
| Fix | Set `chmod 0644` on host. Documented in `monitor/problem/mysqld-exporter-mycnf-permission.md`. |
| Verification | Exporter starts and successfully connects. |

---

## 2026-05-22 — openstack-exporter ARM Exec Format Error

| Field | Value |
|---|---|
| Status | known-issue |
| Phase | execute |
| Command/Action | `docker run ghcr.io/openstack-exporter/openstack-exporter:latest` |
| Error | `exec format error` — binary is ARM, host is x86 |
| Root Cause | `:latest` tag is ARM-only. No amd64 manifest. |
| Fix | Use version `1.6.0` which has amd64 builds. Documented in `monitor/problem/openstack-exporter-exec-format-arm.md`. |
| Verification | `docker manifest inspect ghcr.io/openstack-exporter/openstack-exporter:1.6.0` confirms amd64. |

---

## 2026-05-22 — openstack-exporter x509 Certificate Error

| Field | Value |
|---|---|
| Status | solved |
| Phase | execute |
| Command/Action | openstack-exporter authenticating to Keystone |
| Error | `x509: certificate signed by unknown authority` |
| Root Cause | `clouds.yaml` had `verify: true` against lab's self-signed cert |
| Fix | Set `verify: false` in `clouds.yaml`. Acceptable for lab. Documented in `monitor/problem/openstack-exporter-x509-cert.md`. |
| Verification | `curl http://<compute>:9180/metrics | grep openstack_` returns metrics. |

---

## Lesson Learned

- Always verify container image architecture before deploying on x86 hosts.
- OSA-managed configs must be modified through `user_variables.yml`, never directly.
- `.my.cnf` needs 0644 for Docker bind mount readability.
- `clouds.yaml` for lab environments needs `verify: false`.
- All 14 problem patterns are documented in `monitor/problem/` for reference.
