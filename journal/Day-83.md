# CloudOps / DevOps Journal

## Day 83 — 15 December 2026

**Challenge: Ansible Playbook – Inventory Configuration and Remote File Creation**

### 1. Task Overview

Today's challenge involved completing an unfinished Ansible configuration on the Jump Host. The objective was to configure an existing inventory file to target App Server 1 in the Stratos Datacenter and create an empty file at `/tmp/file.txt` on the remote server using an Ansible playbook.

The task required:

1. Updating `/home/thor/ansible/inventory` to target App Server 1.
2. Creating `/home/thor/ansible/playbook.yml`.
3. Writing an Ansible task to create an empty `/tmp/file.txt` on App Server 1.
4. Executing the playbook and verifying the result.

### 2. Working Environment

| Component | Configuration |
|---|---|
| Control Node | Jump Host |
| Control Node User | thor |
| Working Directory | `/home/thor/ansible` |
| Target Server | App Server 1 |
| Inventory Hostname | `stapp01` |
| Remote User | `tony` |
| Connection Method | SSH |
| Configuration Management | Ansible |
| Required Remote File | `/tmp/file.txt` |

### 3. Inventory Configuration

The existing inventory file required adjustments to ensure Ansible could identify and connect to App Server 1.

Navigated to the working directory:

```bash
cd /home/thor/ansible
```

Opened the inventory file:

```bash
vi inventory
```

Configured the inventory:

```ini
[app_server]
stapp01 ansible_host=stapp01 ansible_user=tony ansible_password='YOUR_PASSWORD' ansible_connection=ssh
```

**Configuration explanation:**

- `[app_server]`: Defines an inventory group for the application server.
- `stapp01`: Inventory hostname representing App Server 1.
- `ansible_host`: Specifies the hostname or IP address used for the SSH connection.
- `ansible_user`: Specifies the remote SSH account.
- `ansible_password`: Supplies the SSH password.
- `ansible_connection=ssh`: Specifies SSH as the connection method.

The actual lab password was retained in the inventory and is not reproduced here.

### 4. Playbook Creation

Created the required playbook:

```bash
vi playbook.yml
```

Added the following configuration:

```yaml
---
- name: Create an empty file on App Server 1
  hosts: stapp01
  become: yes

  tasks:
    - name: Create /tmp/file.txt
      ansible.builtin.file:
        path: /tmp/file.txt
        state: touch
        mode: '0644'
```

**Technical explanation:**

- `---`: Indicates the beginning of a YAML document.
- `name`: Provides a descriptive name for the play.
- `hosts: stapp01`: Specifies App Server 1 as the target.
- `become: yes`: Enables privilege escalation.
- `tasks`: Contains the operations to execute.
- `ansible.builtin.file`: Uses Ansible's built-in file module.
- `path`: Specifies the destination file.
- `state: touch`: Creates the file if it does not exist.
- `mode: '0644'`: Sets the file permissions.

The `touch` state ensures that the file exists without requiring any content to be written into it.

### 5. Initial Execution and SSH Authentication Issue

Executed the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

The first execution failed during fact gathering.

Error returned:

```text
fatal: [stapp01]: FAILED! => {
    "msg": "Using a SSH password instead of a key is not possible
    because Host Key checking is enabled and sshpass does not support this.
    Please add this host's fingerprint to your known_hosts file
    to manage this host."
}
```

**Investigation:**

The issue was not caused by the inventory hostname or the file module.

Ansible was attempting to authenticate using an SSH password. However, SSH host key checking was enabled, and the remote server's fingerprint had not been added to the Jump Host's `known_hosts` file.

Because `sshpass` does not support this interactive host-key confirmation process, the connection failed before the playbook could execute its tasks.

### 6. Troubleshooting and Resolution

For the controlled lab environment, disabled SSH host key checking for the current terminal session:

```bash
export ANSIBLE_HOST_KEY_CHECKING=False
```

**Command explanation:**

- `export`: Sets an environment variable for the current shell session and its child processes.
- `ANSIBLE_HOST_KEY_CHECKING=False`: Instructs Ansible not to enforce SSH host key checking for subsequent connections.

This allowed Ansible to proceed without requiring interactive host-key confirmation.

**Security consideration:**

Disabling host key checking reduces SSH server identity verification. This is acceptable as a temporary workaround in a controlled lab, but production environments should verify and trust server fingerprints instead.

### 7. Final Execution and Verification

After applying the SSH workaround, the playbook was ready for another execution:

```bash
ansible-playbook -i inventory playbook.yml
```

The expected successful execution should show:

```text
PLAY RECAP
stapp01 : ok=2 changed=1 unreachable=0 failed=0
```

The remote file can then be checked using:

```bash
ansible stapp01 -i inventory -m command -a "ls -l /tmp/file.txt"
```

Expected result: Ansible returns the file listing for `/tmp/file.txt` on App Server 1.

**Verification status:** The initial execution failure and troubleshooting command were observed. The successful rerun and final evaluator result were not recorded in the available task output.

### 8. Key Learnings

1. **Ansible Inventory Management:** Learned how to configure inventory groups and connection variables to target specific managed hosts.

2. **Ansible Playbooks:** Practised defining plays, targeting remote hosts, enabling privilege escalation and executing tasks.

3. **Ansible File Module:** Used `ansible.builtin.file` with `state: touch` to create an empty file on a remote machine.

4. **SSH Authentication:** Understood the interaction between password-based SSH authentication, `sshpass` and SSH host key checking.

5. **Ansible Environment Variables:** Learned how to configure Ansible behaviour temporarily using environment variables.

6. **Troubleshooting:** Identified that a connection-level SSH verification problem can prevent Ansible from reaching the actual task execution stage.

### 9. Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| AWS 100 Days Cloud Challenge | 3 Nov 2026 | Completed |
| Kubernetes L1 & L2 | 6–19 Nov 2026 | Completed |
| Terraform L2 | 14–28 Nov 2026 | Completed |
| Codomax Internship | 21 Nov 2026 | Completed |
| Acumen Internship | 23 Nov 2026 | In Progress |
| Jenkins CI/CD – Gitea Webhooks | 3 Dec 2026 | Completed |
| Jenkins Pipeline – Static Website Deployment | 8 Dec 2026 | Completed |
| Ansible Inventory Configuration – App Server 3 | 9 Dec 2026 | Completed |
| Ansible Playbook – Remote File Creation | 15 Dec 2026 | Awaiting final verification |

### 10. Day Status

| Area | Status |
|---|---|
| Inventory Configuration | Configured |
| Playbook Creation | Completed |
| Remote Host Targeting | Configured |
| SSH Troubleshooting | Workaround applied |
| Remote File Creation | Awaiting verification |
| Final Evaluation | Pending |

**Overall Progress: Day 83/100**

### 11. Personal Reflection

Today's challenge reinforced an important aspect of infrastructure automation: a correctly written playbook is not enough if the control node cannot establish a connection to the managed host.

The initial failure occurred before Ansible could execute the actual file creation task. Investigating the error helped distinguish between an SSH authentication problem and a playbook configuration problem.

Another important takeaway was understanding why password-based SSH connections can behave differently when host key checking is enabled.

As I continue progressing towards DevOps and Cloud Engineering, understanding the underlying connection mechanisms behind automation tools is just as important as knowing their syntax.

The next step is to confirm successful execution, verify the remote file and obtain the platform's final evaluation.

**17 days remaining until Day 100.**
