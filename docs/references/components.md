# Component And Pattern Catalog

> Auron-owned catalog of reusable building blocks. Entries added only after real work proves them.

## Entry Template

```markdown
## component:name

Purpose: ...

Use When:
- ...

Avoid When:
- ...

Implementation Notes:
- ...

Verified In:
- work/units/{unit}/
```

---

## Patterns Proven in openstack-lab

### pattern:osa-provider-network

Purpose: Expose OpenStack VMs to an external physical network via VLAN provider networks through OVN.

Use When:
- VMs need direct external network access (not floating IPs).
- A physical gateway or router exists on the provider VLAN.
- You have a Proxmox host with VLAN-aware bridges.

Avoid When:
- You only need floating IP/NAT-based external access.
- Your physical switch does not support VLAN trunking.

Implementation Notes:
- Define `neutron_provider_networks` in `user_variables.yml` with a single physnet.
- Define `provider_networks` per node in `openstack_user_config.yml`.
- Compute node provider NIC on Proxmox: trunk mode (no access VLAN tag).
- Gateway VM provider NIC on Proxmox: access VLAN tag (guest sees untagged traffic).
- One physnet per OVS bridge — never `physnet1:br-vlan,physnet2:br-vlan`.
- OVS bridge must have the provider interface as a port.
- Verify with: `ovs-vsctl get open . external_ids:ovn-bridge-mappings`.

Verified In:
- `lab1/services/openstack-ansible/ovn-provider-network.yml`
- `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md`
- `network/problem/provider-vlan-underlay-proxmox.md`

---

### pattern:ovn-bridge-mapping-single-physnet

Purpose: Map OVN logical networks to physical bridges without breaking port binding.

Use When:
- Configuring `ovn-bridge-mappings` in OSA.
- Debugging `binding:vif_type: binding_failed` on VM ports.

Avoid When:
- N/A — this rule always applies.

Implementation Notes:
- Correct: `physnet2:br-vlan` (one mapping).
- Wrong: `physnet1:br-vlan,physnet2:br-vlan` (duplicate bridge → `Value br-vlan not unique`).
- Verify: `ovs-vsctl get open . external_ids:ovn-bridge-mappings`.
- OSA sets this via `neutron_ovn_bridge_mappings` in `user_variables.yml`.

Verified In:
- `osa/problem/ovn-port-binding-duplicate-bridge-mapping.md`
- `lab1/architecture/decisions.md`

---

### pattern:docker-exporter-host-network

Purpose: Deploy Prometheus exporters as Docker containers with host networking for reliable metric scraping.

Use When:
- Deploying node_exporter, haproxy_exporter, mysqld_exporter, openstack_exporter.
- Prometheus scraper is on a different host/VM within the same network.

Avoid When:
- You need container network isolation.
- The exporter requires a privileged network stack that conflicts with host.

Implementation Notes:
- `--net=host` for direct host network access.
- `--restart=unless-stopped` for resilience.
- Bind-mount config files (`clouds.yaml`, `.my.cnf`, etc.) rather than baking into image.
- Use Ansible `lookup('env', ...)` with `no_log: true` for credentials.
- Node exporter needs `--path.rootfs=/host` and `/: /host:ro,rslave` bind mount.
- Always verify architecture: x86 images for lab1, not ARM.

Verified In:
- `monitor/playbooks/02-node-exporter.yml`
- `monitor/playbooks/04-haproxy-exporter.yml`
- `monitor/playbooks/05-mysqld-exporter.yml`
- `monitor/playbooks/06-openstack-exporter.yml`

---

### pattern:dual-network-monitoring

Purpose: Separate Ansible deployment network from monitoring scrape network when the monitor VM lacks the management network interface.

Use When:
- Monitor VM connects only via `monlog` and `vfw` networks, not `mgmt`.
- Ansible needs `mgmt` IPs to reach hosts but Prometheus scrapes via `monlog`.

Avoid When:
- Monitor VM has the management network interface.

Implementation Notes:
- Ansible inventory `ansible_host` uses `mgmt` IPs.
- Prometheus scrape targets use `monlog` IPs.
- OpenStack API auth goes through VIP internal (`172.90.2.216`), not host IPs.
- Separate inventory groups: `monitoring_exporters`, `monitoring_controller_only`, `monitoring_compute_only`, `monitoring_monitor`.

Verified In:
- `lab1/playbooks/monitoring/inventory/monitoring-hosts.yml`
- `lab1/playbooks/monitoring/vars.yml`
- `monitor/setup/monitor-basics.md`

---

### pattern:osa-extra-config-via-variables

Purpose: Add or override OpenStack service configuration without editing OSA-managed config files directly.

Use When:
- Adding HAProxy stats socket.
- Adding custom MySQL config.
- Adding extra Neutron, Nova, or Cinder options.

Avoid When:
- You need to completely replace a config (rare — consider an OSA override file).

Implementation Notes:
- HAProxy: use `haproxy_extra_global_options` in `user_variables.yml`, never edit `/etc/haproxy/haproxy.cfg`.
- General pattern: search OSA source for `*_extra_*` or `*_overrides` variable names.
- After changing `user_variables.yml`: run `setup-infrastructure.yml` (or targeted playbook) to apply.

Verified In:
- `osa/problem/haproxy-stats-socket-overwritten.md`

---

### pattern:linux-nat-gateway

Purpose: Provide NAT-based external internet access for OpenStack VMs on a provider network.

Use When:
- Provider network does not have a route to the public internet.
- You need a lightweight gateway VM between provider and external networks.

Avoid When:
- A physical router already handles routing/NAT for the provider subnet.
- You need advanced firewall rules — consider a dedicated firewall VM.

Implementation Notes:
- Two NICs: one on external network, one on provider network.
- Provider NIC on Proxmox: access VLAN tag (untagged in guest).
- `sysctl net.ipv4.ip_forward=1` (persist in `/etc/sysctl.d/`).
- `iptables -t nat -A POSTROUTING -o <external-iface> -j MASQUERADE`.
- Persist with `iptables-persistent` / `netfilter-persistent save`.
- Verify: `tcpdump -i <provider-iface> -c5 icmp` on gateway during VM ping test.

Verified In:
- `lab1/services/gateway/gateway-nat-setup.md`
- `network/problem/provider-vlan-underlay-proxmox.md`
