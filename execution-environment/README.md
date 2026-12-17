# Execution Environment for Compliance Automation Service (CAS)

This directory contains the definition for building an Ansible Execution Environment (EE) that includes OpenSCAP tools and SCAP Security Guide content for use with AAP.

## Architecture

Scanning runs OpenSCAP **locally on the target host** via standard Ansible SSH managed by AAP. The EE is not used to scan targets directly — it orchestrates the workflow and handles fix generation.

```
AAP EE → SSH to target → install + run oscap → fetch result.xml → generate fix
```

This avoids `oscap-ssh`, which bypasses AAP credential management.

## Building the Execution Environment

### Prerequisites

- `ansible-builder` installed (`pip install ansible-builder`)
- Podman or Docker

### Build Command

```bash
cd execution-environment/
ansible-builder build -t compliance-scanner-ee:latest
```

### Build with verbose output

```bash
ansible-builder build -t compliance-scanner-ee:latest -v 3
```

## What's Included

### System Packages (bindep.txt)
- `openscap-scanner` — OpenSCAP scanning engine (also installed on targets via role)
- `scap-security-guide` — SCAP content (CIS, STIG, PCI-DSS, etc.)
- `openscap-utils` — includes `oscap xccdf generate fix` for remediation generation
- `git` — for committing generated remediation playbooks

### Python Packages (requirements.txt)
- `lxml` — XML processing for ARF result parsing

### Ansible Collections (requirements.yml)
- `ansible.posix`
- `community.general`
- `ansible.utils`

## Fix Generation Modes

The EE supports two modes for `oscap xccdf generate fix`, controlled by `generate_fix_mode` in `group_vars/all.yml`:

### `report_server` (default)

Fix generation runs on the report server using the stored `result.xml`. The EE delegates the task to the report server via `delegate_to`.

```yaml
generate_fix_mode: "report_server"
```

Report server needs `openscap-utils` installed. Best for persistent infrastructure where results are re-generated without re-scanning.

### `execution_environment`

Fix generation runs inside this EE during the job. The result XML is fetched to a temp directory in the EE, the fix is generated in memory, then committed to Git.

```yaml
generate_fix_mode: "execution_environment"
```

Best for environments where report server access is restricted or a simpler infrastructure is preferred.

## Using with AAP

### Push to Registry

```bash
podman tag compliance-scanner-ee:latest registry.example.com/compliance-scanner-ee:latest
podman push registry.example.com/compliance-scanner-ee:latest
```

### Configure in AAP

1. Navigate to: **Administration → Execution Environments**
2. Click **Add**
3. Name: `Compliance Scanner EE`
4. Image: `registry.example.com/compliance-scanner-ee:latest`
5. Assign to job templates in the CAS workflow

### Using with ansible-navigator (local testing)

```bash
ansible-navigator run playbooks/oscap_scan.yml \
  --eei compliance-scanner-ee:latest \
  -m stdout
```

## SCAP Content Location in EE

```
/usr/share/xml/scap/ssg/content/
├── ssg-rhel7-ds.xml
├── ssg-rhel8-ds.xml
├── ssg-rhel9-ds.xml
├── ssg-ubuntu2004-ds.xml
├── ssg-ubuntu2204-ds.xml
└── ...
```

These paths are referenced in `group_vars/all.yml` via the `ssg_datastream` variable.

## Verification

```bash
# Build and verify OpenSCAP is included
ansible-builder build -t compliance-scanner-ee:test
podman run -it --rm compliance-scanner-ee:test oscap --version
podman run -it --rm compliance-scanner-ee:test ls /usr/share/xml/scap/ssg/content/
```

## Customization

### Add System Packages

Edit `bindep.txt`:
```
openscap-scanner [platform:rpm]
scap-security-guide [platform:rpm]
openscap-utils [platform:rpm]
git [platform:rpm platform:dpkg]
```

### Add Python Dependencies

Edit `requirements.txt`:
```
lxml>=4.9.0
```

### Add Collections

Edit `requirements.yml`:
```yaml
---
collections:
  - name: ansible.posix
  - name: community.general
  - name: ansible.utils
```

## Versioning

```bash
ansible-builder build -t compliance-scanner-ee:1.0.0
podman tag compliance-scanner-ee:1.0.0 compliance-scanner-ee:latest
```

Pin the image version in AAP and update deliberately — rebuilding brings in updated SCAP content and OS patches.

## Further Reading

- [Ansible Builder Documentation](https://ansible-builder.readthedocs.io/)
- [OpenSCAP Documentation](https://www.open-scap.org/tools/openscap-base/)
- [SCAP Security Guide](https://github.com/ComplianceAsCode/content)
- [AAP Execution Environments Guide](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform)
