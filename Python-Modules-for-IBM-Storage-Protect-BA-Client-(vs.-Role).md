# Design: Python Modules for IBM Storage Protect BA Client (vs. Role)

## 0) Context & Goals

- Today, the Ansible Galaxy role **`ibm.storage_protect.ba_client_install`** “manages the life cycle of BA Client on remote hosts” (install/upgrade, etc.).
- We will **replace role logic with custom Python modules** where SP-specific intelligence is required, while **retaining Ansible built-ins** for generic OS/package tasks.
- Design targets: **idempotency**, **clear module interfaces**, **robust pre-checks**, **SP config (dsm.sys/dsm.opt)**, **registration/validation** post-install, and a **clean migration path**.

## 1) Functional Scope

### 1.1 In-Scope Capabilities
- **Pre-check**: OS, version, disk/mem, required packages, prior BA Client, network reachability, permissions.
- **Install/Upgrade/Remove** BA Client (multi-platform where supported).
- **Configure** SP client files (`dsm.sys`, `dsm.opt`), set service, register node, and verify connection.
- **Validate**: confirm correct version, service status, server connectivity, minimal functional test.
- **Idempotency**: honor `state: present/absent`, detect current version, act only when needed.
- **Return semantics** compatible with Ansible (JSON, `changed`, `failed`, `msg`, …).

### 1.2 Out-of-Scope (Phase-1)
- Building platform images, full hardening, or broad OS compliance beyond BA Client needs.
- Non-BA SP components (handled by other roles/modules) unless explicitly added later.

## 2) Architecture Overview

**Orchestration** stays in a thin Ansible playbook. **Logic** moves into **custom Python modules**:

- `sp_baclient_precheck` (custom Python module)
- `sp_baclient_install` (custom Python module)
- `sp_baclient_config` (custom Python module)
- `sp_baclient_validate` (custom Python module)

**Built-ins** (still leveraged in playbook or via `module_utils` helpers):
- `package`/`yum`/`dnf`/`apt`, `file`, `get_url`, `unarchive`, `systemd`, `service`, `shell/command`, `fail`, etc.

**Rationale:** generic OS tasks are stable and battle-tested in Ansible; SP logic (versions, registration, config files, connectivity) merits custom code.

## 3) Module Specifications

### 3.1 `sp_baclient_precheck`
**Purpose:** Fail fast with actionable diagnostics.

**Params**
- `target_version` (str, optional)
- `state` (enum: `present|absent`, default `present`)
- `min_disk_mb` (int, optional)
- `require_pkgs` (list[str], optional)
- `repo_url` or `artifact_src` (str, optional)
- `server` (str, optional)
- `port` (int, default 1500)

**Behavior**
- Detect OS family/version; validate support.
- Check dependencies, disk, existing BA Client & version.
- Optional TCP check to `server:port`.

**Returns**
```json
{
  "changed": false,
  "failed": false,
  "status": "ok|warn|fail",
  "facts": {
    "os_family": "RedHat|Suse|...",
    "current_version": "8.1.x|none",
    "missing_packages": [],
    "disk_mb_free": 12345
  },
  "recommendations": ["..."]
}
```

### 3.2 `sp_baclient_install`
**Purpose:** Install/upgrade/remove BA Client.

**Params**
- `state` (`present|absent`, default `present`)
- `version` (str, optional)
- `source` (str)
- `checksum` (str, optional)
- `install_method` (`pkg|archive|custom`, default auto)
- `service_name` (str, default platform-specific)

**Behavior**
- Determine current state/version.
- If `present`: install/upgrade; if `absent`: uninstall.
- Start/enable service.
- **Idempotent**: set `changed` only when needed.

### 3.3 `sp_baclient_config`
**Purpose:** Create/update BA Client configuration and register with SP server.

**Params**
- `dsm_sys` (mapping)
- `dsm_opt` (mapping)
- `paths` (mapping)
- `register_node` (bool)
- `node_name`, `domain`, `credentials`
- `validate_after` (bool, default true)

**Behavior**
- Write config files with permissions.
- Register node if required.
- Optionally validate connection.

### 3.4 `sp_baclient_validate`
**Purpose:** Post-install/config functional checks.

**Params**
- `server`, `node_name`
- `expected_version` (str, optional)
- `checks` (list: `["service","connect","backup_test"]`)

**Behavior**
- Verify service active.
- Confirm version.
- Attempt connectivity check.

## 4) Built-in vs Custom

| Area | Built-in (keep) | Custom (Python module) |
|---|---|---|
| OS package deps | `package/yum/dnf/apt` | — |
| File/dir mgmt | `file`, `copy`, `template` | — |
| Service control | `systemd`/`service` | — |
| Artifact fetch | `get_url` | — |
| SP version logic | — | Yes |
| SP config | — | Yes |
| Registration | — | Yes |
| Validation | — | Yes |

## 5) Module Packaging

```
collections/
  myco/storage_protect/
    plugins/
      modules/
        sp_baclient_precheck.py
        sp_baclient_install.py
        sp_baclient_config.py
        sp_baclient_validate.py
      module_utils/
        sp_common.py
        sp_paths.py
        sp_templates.py
    tests/
      unit/
      integration/
```

## 6) Playbook Example

```yaml
- name: BA Client lifecycle
  hosts: baclient_hosts
  become: true

  tasks:
    - name: Precheck
      myco.storage_protect.sp_baclient_precheck:
        target_version: "8.1.25.0"
        state: present
      register: pre

    - name: Install
      myco.storage_protect.sp_baclient_install:
        version: "8.1.25.0"
        source: "https://repo.example.com/sp/client.tar.gz"

    - name: Configure
      myco.storage_protect.sp_baclient_config:
        register_node: true
        node_name: "client01"
        domain: "DOMAIN1"

    - name: Validate
      myco.storage_protect.sp_baclient_validate:
        server: "spserver.example.com"
        node_name: "client01"
```

