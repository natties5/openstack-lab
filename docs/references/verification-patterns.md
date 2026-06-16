# Verification Patterns

> Wakka-owned catalog of reusable checks and failure routing. Built from real execution in openstack-lab.

## Verification Principles

- Check observable behavior, not just command success.
- Verify prerequisites before making changes.
- Record expected output beside the command when possible.
- Distinguish expected exceptions from real failures.
- Make checks repeatable.
- Always check `lab1/inventory/` for expected values before verifying.

## Check Template

```markdown
## Check: <name>

Purpose: ...

Command/Action:
`...`

Expected:
`...`

Failure Means:
- ...

Default Action:
- ...
```

---

## Verification Patterns from openstack-lab

### Check: ovn-bridge-mappings-single-physnet

Purpose: Confirm OVN bridge mappings are correctly configured with one physnet per bridge.

Command/Action:
```bash
ovs-vsctl get open . external_ids:ovn-bridge-mappings
```

Expected:
```
"physnet2:br-vlan"
```
(Single entry, no commas.)

Failure Means:
- Multiple physnets on one bridge → OVN port binding will fail.
- Wrong bridge name → provider network unreachable.

Default Action:
- Correct `neutron_ovn_bridge_mappings` in OSA `user_variables.yml`.
- Run relevant OSA playbook to reconfigure.
- Re-verify with same command.

Verified In:
- `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md`
- `lab1/services/openstack-ansible/ovn-provider-network.yml`

---

### Check: provider-network-dataplane

Purpose: Verify that provider network traffic reaches and leaves the compute node correctly.

Command/Action:
```bash
# On compute node
tcpdump -i <tap-iface> -c5 -nne vlan
```

Expected:
- VLAN-tagged packets leaving the tap interface with correct VLAN ID.
- ARP requests visible from VM IPs.

Failure Means:
- No packets → VM tap interface is not connected to provider bridge.
- Wrong VLAN tag → OVN localnet or bridge VLAN config mismatch.
- Untagged packets → Proxmox bridge stripping VLAN (access mode instead of trunk).

Default Action:
- Check `ovn-nbctl show | grep localnet` for logical-to-physical binding.
- Check Proxmox bridge VLAN awareness: `ip -d link show <bridge>`.
- Check Proxmox VM hardware config: compute provider NIC must be trunk (no access VLAN).
- Reference: `network/problem/provider-vlan-underlay-proxmox.md`.

Verified In:
- `network/problem/provider-vlan-underlay-proxmox.md`
- `network/problem/provider-path-debug-checklist.md`

---

### Check: haproxy-stats-socket

Purpose: Verify HAProxy stats socket exists and is accessible for exporter scraping.

Command/Action:
```bash
echo "show stat" | socat /var/run/haproxy.stat stdio
```

Expected:
- Full stats table with backend names, statuses, and metrics.
- No permission errors, no "connection refused".

Failure Means:
- Socket missing → OSA overwrote manual config. Use `haproxy_extra_global_options` instead.
- Permission denied → socket mode needs `chmod 666`.
- Connection refused → HAProxy not running or different socket path.

Default Action:
- Check `haproxy_extra_global_options` in `user_variables.yml`.
- Run `setup-infrastructure.yml` to apply.
- `chmod 666 /var/run/haproxy.stat` as temp fix, then fix config permanently.

Verified In:
- `osa/problem/haproxy-stats-socket-overwritten.md`
- `monitor/problem/haproxy-exporter-socket-not-found.md`

---

### Check: prometheus-targets-healthy

Purpose: Verify all Prometheus scrape targets are UP after deploying or reconfiguring exporters.

Command/Action:
```bash
curl -s http://<monitor-ip>:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'
```

Expected:
- All targets report `health: "up"`.
- One entry per expected exporter.

Failure Means:
- `health: "down"` → exporter not running, wrong port, firewall blocking, or IP changed.
- Missing target → Prometheus config not updated after deploy.
- Scrape timeout → network path issue between monitor and target.

Default Action:
- Check exporter container: `docker ps | grep exporter` on target host.
- Check port: `ss -tlnp | grep <port>` on target host.
- Check IP: does `ansible_host` in inventory match the scrape target IP?
- For network path: check `monlog` network reachability: `ping <monlog-ip>` from monitor.
- Reference: individual exporter problem patterns in `monitor/problem/`.

Verified In:
- `monitor/playbooks/07-prometheus-config.yml`
- All exporter problem patterns in `monitor/problem/`

---

### Check: galera-cluster-healthy

Purpose: Verify Galera (MariaDB cluster) is operational before touching MySQL-dependent services.

Command/Action:
```bash
mysql -h 172.90.2.183 -u <user> -p -e "SHOW STATUS LIKE 'wsrep%';" | grep -E '(cluster_size|local_state_comment|ready)'
```

Expected:
- `wsrep_cluster_size: 3` (or expected node count).
- `wsrep_local_state_comment: Synced`.
- `wsrep_ready: ON`.

Failure Means:
- Size < expected → node(s) down or split brain.
- State not "Synced" → node is joining or donor state.
- `wsrep_ready: OFF` → node is not accepting queries.

Default Action:
- Check `lxc-ls -f` for galera containers on controller.
- Check `lab1/problem/2026-05-26-galera-ip-changed.md` for IP change pattern.
- Run Galera recovery procedure if nodes need bootstrap.

Verified In:
- `lab1/problem/2026-05-26-galera-ip-changed.md`
- `monitor/problem/mysqld-exporter-route-galera.md`

---

### Check: mysqld-exporter-connection

Purpose: Verify mysqld_exporter can connect to Galera and return metrics.

Command/Action:
```bash
curl -s http://<controller-monlog-ip>:9104/metrics | grep mysql_up
```

Expected:
```
mysql_up 1
```

Failure Means:
- `mysql_up 0` → credentials wrong, container IP changed, or `.my.cnf` has wrong permissions.
- Connection refused → container not running.
- Timeout → wrong IP or network.

Default Action:
- Check `.my.cnf` permissions (must be 0644 on host, readable inside container).
- Check credentials match `lookup('env', 'LAB1_MYSQL_EXPORTER_PASSWORD')`.
- Check Galera container IP: `lxc-info -n <galera-container> -i`.
- Reference: `monitor/problem/mysqld-exporter-*.md` files.

Verified In:
- `monitor/problem/mysqld-exporter-credentials-wrong.md`
- `monitor/problem/mysqld-exporter-mycnf-permission.md`
- `monitor/problem/mysqld-exporter-route-galera.md`

---

### Check: openstack-exporter-metrics

Purpose: Verify openstack_exporter can authenticate to OpenStack and return metrics.

Command/Action:
```bash
curl -s http://<compute-monlog-ip>:9180/metrics | grep openstack_
```

Expected:
- Multiple `openstack_*` metrics with numeric values.
- No `x509` or `Unauthorized` errors in the scrape output.

Failure Means:
- x509 error → `clouds.yaml` has wrong auth URL or `verify: true` against self-signed cert.
- Unauthorized → wrong credentials in `clouds.yaml`.
- No metrics → exporter crashed or wrong architecture (ARM on x86).

Default Action:
- Check `clouds.yaml` on compute: auth URL must be VIP internal (`172.90.2.216:5000/v3`).
- Check `verify: false` for lab environment.
- Check `clouds.yaml` permissions (0644).
- Check image architecture: `docker inspect <image> | grep Architecture`.
- Reference: `monitor/problem/openstack-exporter-*.md` files.

Verified In:
- `monitor/problem/openstack-exporter-x509-cert.md`
- `monitor/problem/openstack-exporter-auth-url-wrong.md`
- `monitor/problem/openstack-exporter-exec-format-arm.md`

---

### Check: docker-image-architecture

Purpose: Verify a container image is available for the target architecture before deploying.

Command/Action:
```bash
docker manifest inspect <image>:<tag> | jq '.manifests[] | {arch: .platform.architecture, os: .platform.os}'
```

Expected:
- At least one entry with `arch: "amd64"` and `os: "linux"`.

Failure Means:
- Only `arm64` entries → image will fail with `exec format error` on x86 lab1.
- No manifests → image name or tag wrong.

Default Action:
- Find alternative image tag with amd64 build.
- Check if `:latest` tag is multi-arch on Docker Hub.
- For openstack-exporter: use specific version tags known to have amd64.

Verified In:
- `monitor/problem/openstack-exporter-exec-format-arm.md`

---

### Check: gateway-nat-functional

Purpose: Verify the NAT gateway VM is forwarding traffic from provider network to external network.

Command/Action:
```bash
# On gateway VM
sysctl net.ipv4.ip_forward    # Must be 1
iptables -t nat -L POSTROUTING -n -v    # Must show MASQUERADE rule
tcpdump -i <provider-iface> -c5 icmp   # Must see ICMP from VM IPs
```

Expected:
- `net.ipv4.ip_forward = 1`.
- POSTROUTING chain has MASQUERADE rule on external interface with packet counters > 0.
- ICMP echo requests from VM IPs visible on provider interface.

Failure Means:
- `ip_forward = 0` → `sysctl -w net.ipv4.ip_forward=1` (and persist in `/etc/sysctl.d/`).
- No MASQUERADE rule → `iptables -t nat -A POSTROUTING -o <external> -j MASQUERADE` then `netfilter-persistent save`.
- No ICMP from VMs → provider network path broken (see provider-network-dataplane check).

Default Action:
- Follow full setup guide: `lab1/services/gateway/gateway-nat-setup.md`.
- Cross-check with provider network checklist: `network/problem/provider-path-debug-checklist.md`.

Verified In:
- `lab1/services/gateway/gateway-nat-setup.md`
- `network/problem/provider-vlan-underlay-proxmox.md`
- `network/problem/provider-path-debug-checklist.md`
