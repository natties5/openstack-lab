# Container Image Architecture Mismatch

| Domain | monitor, lab1 |
| Date | 2026-05 |
| Status | known-issue / reusable-pattern |

## Overview

Container images tagged `:latest` may only support a single architecture (typically ARM64 for newer projects). Deploying on x86_64 (amd64) hosts causes `exec format error`. This is a general Docker pattern, not specific to any one image.

## Symptom

```text
docker: Error response from daemon: failed to create shim task: 
OCI runtime create failed: runc create failed: 
unable to start container process: exec: "<binary>": 
exec format error: unknown
```

## Root Cause

The container image was built for a different CPU architecture than the host. The binary inside the image cannot execute.

## Fix

### Step 1: Check Available Architectures

```bash
docker manifest inspect <image>:<tag> | jq '.manifests[] | {arch: .platform.architecture, os: .platform.os}'
```

### Step 2: Pin a Compatible Tag

If the current tag is ARM-only, find a tag with `amd64` support:
```bash
# Example: openstack-exporter:latest is ARM-only
# Use: ghcr.io/openstack-exporter/openstack-exporter:v1.6.0 (amd64 available)
```

### Step 3: Verify After Pull

```bash
docker inspect <image>:<tag> | jq '.[0].Architecture'
# Should return "amd64" for lab1 hosts
```

## Verified Incidents

| Image | Issue | Fix |
|---|---|---|
| `ghcr.io/openstack-exporter/openstack-exporter:latest` | ARM-only binary on x86 host | Use `v1.6.0` tag with amd64 support |
| → `monitor/problem/openstack-exporter-exec-format-arm.md` | | |
| `prom/node-exporter:latest` | Multi-arch, fine | — |

## Lab1 Architecture

All lab1 VMs are **x86_64 (amd64)**. Always verify architecture before deploying any container image.

## Prevention

- Add architecture check to Lulu's research workflow (see `agents/core/lulu.md`).
- Add verification pattern to Wakka's checks (see `docs/references/verification-patterns.md` → `docker-image-architecture`).
- In Ansible playbooks: pin image tags to known-compatible versions, not `:latest`.
