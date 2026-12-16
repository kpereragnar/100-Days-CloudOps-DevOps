# CloudOps / DevOps Journal

## Day 84 — 16 December 2026

**Challenge: Ansible – Copying Files Across Multiple Application Servers**

### 1. Task Overview

Today's Nautilus DevOps challenge involved using Ansible to distribute a file from the Jump Host to all application servers in the Stratos Datacenter.

The objective was to configure an Ansible inventory containing all application servers and create a playbook that copies `/usr/src/devops/index.html` from the Jump Host to `/opt/devops` on every managed application server.

The task required:

1. Creating an inventory file at `/home/thor/ansible/inventory`.
2. Adding all application servers as managed nodes.
3. Creating a playbook at `/home/thor/ansible/playbook.yml`.
4. Copying `/usr/src/devops/index.html` to `/opt/devops/index.html` on all application servers.
5. Ensuring the playbook works with the exact validation command:

```bash
ansible-playbook -i inventory playbook.yml
```

### 2. Working Environment

| Component | Configuration |
|---|---|
| Control Node | Jump Host |
| Control Node User | thor |
| Working Directory | `/home/thor/ansible` |
| Target Environment | Stratos Datacenter |
| Managed Nodes | App Server 1, App Server 2, App Server 3 |
| Inventory File | `/home/thor/ansible/inventory` |
| Playbook File | `/home/thor/ansible/playbook.yml` |
| Source File | `/usr/src/devops/index.html` |
| Destination Directory | `/opt/devops` |
| Destination File | `/opt/devops/index.html` |
| Automation Tool | Ansible |

### 3. Inventory Configuration

The first requirement was to create an Ansible inventory containing all three application servers.

Navigated to the working directory:

```bash
cd /home/thor/ansible
```

Opened the inventory file:

```bash
vi inventory
```

Configured the inventory with an application server group:

```ini
[app_servers]
stapp01 ansible_host=stapp01 ansible_user=tony ansible_password='APP_SERVER_1_PASSWORD'
stapp02 ansible_host=stapp02 ansible_user=steve ansible_password='APP_SERVER_2_PASSWORD'
stapp03 ansible_host=stapp03 ansible_user=banner ansible_password='APP_SERVER_3_PASSWORD'
```

*Note: The password placeholders above represent the actual lab credentials, which should be retained in the working inventory rather than committed to public repositories.*

**Configuration explanation:**

- `[app_servers]`: Defines a logical inventory group containing all application servers.
- `stapp01`: Represents App Server 1.
- `stapp02`: Represents App Server 2.
- `stapp03`: Represents App Server 3.
- `ansible_host`: Specifies the hostname or address Ansible uses to connect to each server.
- `ansible_user`: Defines the remote SSH account.
- `ansible_password`: Provides password-based SSH authentication.

Grouping the servers allows one playbook to target all application servers without writing separate plays for each machine.

### 4. Ansible Configuration and SSH Host Key Checking

Based on the SSH authentication issue encountered during the previous Ansible challenge, an Ansible configuration file was introduced to disable host key checking for the controlled lab environment.

Created the configuration file:

```bash
vi ansible.cfg
```

Added:

```ini
[defaults]
host_key_checking = False
```

**Explanation:**

- `[defaults]`: Defines the default Ansible configuration section.
- `host_key_checking = False`: Disables SSH host key verification for Ansible connections.

This configuration helps prevent password-based SSH connections from failing because the remote server's fingerprint has not yet been added to the Jump Host's `known_hosts` file.

**Security consideration:** This is a temporary lab convenience. Production environments should validate and trust SSH host fingerprints instead of disabling host key checking.

### 5. Playbook Creation

Created the required playbook:

```bash
vi playbook.yml
```

Added the following YAML configuration:

```yaml
---
- name: Copy index.html to all application servers
  hosts: app_servers
  become: yes

  tasks:
    - name: Create destination directory
      ansible.builtin.file:
        path: /opt/devops
        state: directory
        mode: '0755'

    - name: Copy index.html to application servers
      ansible.builtin.copy:
        src: /usr/src/devops/index.html
        dest: /opt/devops/index.html
        owner: root
        group: root
        mode: '0644'
```

**Technical explanation:**

- `---`: Marks the beginning of the YAML document.
- `name`: Describes the play being executed.
- `hosts: app_servers`: Targets every server in the application server inventory group.
- `become: yes`: Enables privilege escalation to perform operations requiring elevated permissions.
- `tasks`: Defines the operations to be executed on the managed nodes.

**First task – Create destination directory**

The `ansible.builtin.file` module ensures that `/opt/devops` exists on every application server.

- `path`: Specifies the directory path.
- `state: directory`: Ensures the destination exists as a directory.
- `mode: '0755'`: Sets the directory permissions.

**Second task – Copy the source file**

The `ansible.builtin.copy` module transfers the file from the Jump Host to each application server.

- `src`: Specifies `/usr/src/devops/index.html` on the control node.
- `dest`: Specifies `/opt/devops/index.html` on each managed node.
- `owner: root`: Sets the destination file owner to root.
- `group: root`: Sets the destination file group to root.
- `mode: '0644'`: Sets the file permissions.

An important distinction is that the `copy` module reads the source file from the Ansible control node by default, then transfers it to the managed hosts. This makes it suitable for distributing a common file across multiple servers.

### 6. Source File Validation

Before running the playbook, the source file needed to be present on the Jump Host.

The source file can be checked using:

```bash
ls -l /usr/src/devops/index.html
```

This confirms that the file exists at the expected source location before Ansible attempts to distribute it.

### 7. Ansible Connectivity Testing

Before executing the playbook, connectivity to the managed nodes can be checked using:

```bash
ansible app_servers -i inventory -m ping
```

The Ansible ping module tests whether Ansible can communicate with each managed node and execute its module.

A successful response should return `pong` for each application server.

### 8. Playbook Execution

The playbook is executed from the Ansible working directory using the exact command specified by the task:

```bash
ansible-playbook -i inventory playbook.yml
```

This is important because the validation system executes the playbook without additional command-line arguments.

The expected execution sequence is:

1. Ansible reads the inventory.
2. Ansible identifies all three application servers in the `app_servers` group.
3. Ansible establishes SSH connections.
4. Ansible creates `/opt/devops` on each server.
5. Ansible copies `index.html` from the Jump Host to each managed node.

**Expected play recap:**

```text
PLAY RECAP
stapp01 : ok=3 changed=2 unreachable=0 failed=0
stapp02 : ok=3 changed=2 unreachable=0 failed=0
stapp03 : ok=3 changed=2 unreachable=0 failed=0
```

The exact number of changed tasks may vary depending on whether the destination directories and files already exist.

### 9. File Distribution Verification

After successful playbook execution, the destination file can be verified across all application servers using:

```bash
ansible app_servers -i inventory -m command -a "ls -l /opt/devops/index.html"
```

This checks whether the expected file exists on each managed node.

A successful result should show `/opt/devops/index.html` on App Server 1, App Server 2 and App Server 3.

**Verification status:** The implementation and verification procedures are documented. The final execution output and evaluator result have not yet been supplied.

### 10. Key Learnings

1. **Ansible Inventory Groups:** Learned how to organise multiple managed nodes under a single inventory group and target them collectively.

2. **Ansible File Distribution:** Practised using the Ansible `copy` module to distribute a file from the control node to multiple remote servers.

3. **Remote Directory Management:** Used the `ansible.builtin.file` module to ensure that destination directories exist before copying files.

4. **Privilege Escalation:** Applied `become: yes` to perform administrative operations on remote application servers.

5. **Ansible Configuration:** Learned how an `ansible.cfg` file can define default behaviour, including SSH host key checking.

6. **Infrastructure Automation:** Understood how one playbook can perform the same configuration operation across several managed servers.

7. **Idempotency:** Learned how Ansible modules can ensure the desired state without requiring manual intervention on every server.

### 11. Timeline & Next Steps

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
| Ansible Playbook – Remote File Creation | 15 Dec 2026 | Completed |
| Ansible Playbook – Multi-Server File Distribution | 16 Dec 2026 | Awaiting final verification |

### 12. Day Status

| Area | Status |
|---|---|
| Inventory Creation | Configured |
| Application Server Grouping | Configured |
| Ansible Configuration | Configured |
| Playbook Creation | Completed |
| Destination Directory Management | Implemented |
| File Distribution | Implemented |
| Multi-Server Connectivity | Awaiting verification |
| Final Evaluation | Pending |

**Overall Progress: Day 84/100**

### 13. Personal Reflection

Today's challenge focused on expanding the use of Ansible from managing an individual remote server to performing coordinated operations across multiple application servers.

Previously, the focus was on configuring inventory entries and creating files on individual managed nodes. This challenge introduced a more practical infrastructure automation scenario: distributing a common file across multiple servers using a single playbook.

One of the most important concepts reinforced today was inventory grouping. Rather than defining separate plays for each application server, I could place the servers under one inventory group and execute the same tasks against all of them.

I also gained a better understanding of how the Ansible `copy` module operates between the control node and managed nodes, particularly the distinction between the source location on the Jump Host and the destination location on remote servers.

As I continue developing my DevOps and Cloud Engineering skills, these automation techniques will be valuable when managing larger infrastructure environments where consistency, repeatability and reduced manual intervention are essential.

The next step is to confirm successful execution across all three application servers and obtain the final platform evaluation.

**16 days remaining until Day 100.**
