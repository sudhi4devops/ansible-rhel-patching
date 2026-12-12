# RHEL Patch Automation — Ansible + Red Hat Satellite

![ci](https://github.com/sudhi4devops/ansible-rhel-patching/actions/workflows/ci.yml/badge.svg)
![Ansible](https://img.shields.io/badge/Ansible-production%20profile-EE0000?logo=ansible)
![RHEL](https://img.shields.io/badge/RHEL-8%20%7C%209-EE0000?logo=redhat)

Automates the monthly patch cycle for a fleet of **RHEL 8/9 servers** fed by **Red Hat Satellite**:
pre-checks, **rolling** updates in waves, conditional reboots, post-checks that prove services came back, and an
HTML/CSV **patch report** for the change record. Tested on every commit with **Molecule** on Rocky Linux 8.

## Flow

```mermaid
flowchart TB
  S[Satellite content view<br/>published & promoted] --> W1
  subgraph Run["ansible-playbook playbooks/patch.yml (serial 25%, max_fail 10%)"]
    W1[wave1_canary] --> W2[wave2 app & web] --> W3[wave3 databases<br/>serial: 1]
  end
  subgraph Host["per host"]
    P1[precheck<br/>OS · disk space · Satellite reachable<br/>snapshot running services & kernel] --> P2[patch<br/>dnf update · exclusions · security-only option]
    P2 --> P3{needs-restarting -r}
    P3 -- reboot needed --> P4[reboot & wait]
    P3 -- no --> P5
    P4 --> P5[postcheck<br/>services that were up are up · HTTP health checks]
  end
  W1 -.-> Host
  Run --> R[report<br/>reports/patch-report-DATE.html/.csv]
```

## Why it is built this way

| Concern | Approach |
|---|---|
| Don't take the whole estate down | `serial` batches + `max_fail_percentage: 10`; databases patched **one at a time** |
| Find problems early | **Canary wave** goes first in production |
| Don't patch a sick server | Pre-checks for OS version, free space on `/`, `/var`, `/boot`, Satellite reachability |
| Fast rollback | Optional tagged **LVM snapshot** of `/` before patching (`patch_snapshot_enabled`) |
| Only reboot when needed | `needs-restarting -r` decides; skipped automatically inside containers |
| Prove the server is healthy afterwards | Compares running services **before vs after**, plus optional HTTP health checks |
| Evidence for change management | CSV + HTML report: kernel before/after, packages updated, reboot, failed services |
| Controlled content | Hosts consume Satellite **content views per lifecycle environment** (`Library` → `Production`) |
| Code quality | `ansible-lint` **production profile**, `yamllint`, syntax checks |
| It actually works | **Molecule** converge → **idempotence** → verify ("no updates left") on Rocky Linux 8, weekly scheduled run |

## Usage

```bash
ansible-galaxy collection install -r requirements.yml

# Before the window: readiness and pending update counts, no changes
ansible-playbook playbooks/precheck.yml -i inventories/prod/hosts.yml

# Patch wave by wave
ansible-playbook playbooks/patch.yml -i inventories/prod/hosts.yml -l wave1_canary
ansible-playbook playbooks/patch.yml -i inventories/prod/hosts.yml -l wave2
ansible-playbook playbooks/patch.yml -i inventories/prod/hosts.yml -l wave3_databases

# Security errata only
ansible-playbook playbooks/patch.yml -e patch_security_only=true
```

Reports are written to `reports/` on the control node.

## Optional LVM snapshot (rollback point)

When `/` is an LVM logical volume, the precheck role can take a snapshot of it just before patching, so a bad
kernel or package update can be rolled back with one command. It is off by default.

| Variable | Default | Meaning |
|---|---|---|
| `patch_snapshot_enabled` | `false` | Create the snapshot in the precheck role (never in `playbooks/precheck.yml`) |
| `patch_snapshot_size` | `2G` | Copy-on-write space reserved for the snapshot; must be free in the root VG |
| `patch_snapshot_tag` | `pre_patch` | LVM tag added to the snapshot (`lvs @pre_patch` lists them) |
| `patch_snapshot_name` | `pre_patch_YYYYMMDD` | Snapshot name; re-running on the same day reuses it |

```bash
ansible-playbook playbooks/patch.yml -i inventories/prod/hosts.yml -l wave2 \
  -e patch_snapshot_enabled=true -e patch_snapshot_size=4G
```

The precheck fails (and the host is not patched) if `/` is not on LVM or the volume group has too little free space.
Size the snapshot for everything that will change on `/` during the window; a snapshot that fills up is invalidated.

**Roll back** (on the affected server):

```bash
lvs @pre_patch                              # find the snapshot, e.g. rhel/pre_patch_20261212
grubby --set-default /boot/vmlinuz-<old>    # /boot is not on LVM: boot the previous kernel
lvconvert --merge rhel/pre_patch_20261212   # root is in use, so the merge runs at next activation
reboot
```

**Keep the change** once the post-checks and application owners are happy: `lvremove -y rhel/pre_patch_20261212`.
Old snapshots slow down writes to `/` and use up VG space, so remove them after the change is closed.

## Layout

```
playbooks/{patch,precheck}.yml
roles/
  precheck/    # OS, disk, Satellite, baseline of services & kernel, optional LVM snapshot
  patch/       # Satellite registration (optional), dnf update, reboot logic
  postcheck/   # service comparison, HTTP checks
  report/      # CSV + HTML report
inventories/{lab,prod}/      # prod uses patch waves
molecule/default/            # Rocky Linux 8 test scenario
```

## RHEL 8 compatibility

`ansible-core` 2.17 and later can't manage RHEL 8 hosts: they need Python 3.8+ on the managed node, and the `dnf`
module needs the system Python 3.6 bindings. CI therefore pins **ansible-core 2.16** (`requirements-dev.txt`) for
the Rocky Linux 8 Molecule run. Once the fleet is on RHEL 9, newer releases work too.

## License

MIT
