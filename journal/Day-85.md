# Day 85 – Ansible: File Creation, Permissions and Ownership Management

**Challenge:** 100 Days of DevOps  
**Environment:** KodeKloud – Stratos Data Center  
**Technology:** Ansible, YAML, Linux, SSH

## 1. Task Overview

Today's task focused on using Ansible to automate file management across multiple application servers in the Stratos Data Center.

The objective was to create a blank file named `/tmp/webdata.txt` on all three application servers, configure its permissions to `0755`, and assign specific user and group ownership to each server.

### Requirements

| Application Server | File Owner | File Group | Permissions |
|---|---|---|---|
| App Server 1 | tony | tony | 0755 |
| App Server 2 | steve | steve | 0755 |
| App Server 3 | banner | banner | 0755 |

The validation command specified by the task was:

`ansible-playbook -i inventory playbook.yml`

## 2. Working Environment

The task was to be performed from the Jump Host.

The working directory was:

`~/playbook/`

Two files were required:

- `inventory` – Defines the application servers and their SSH connection details.
- `playbook.yml` – Contains the Ansible automation instructions.

## 3. Inventory Configuration

The inventory needed to contain all three application servers under a common group named `app_servers`.

The required structure was:

```ini
[app_servers]
stapp01 ansible_host=<APP1_IP> ansible_user=<SSH_USER> ansible_ssh_pass='<PASSWORD>' ansible_connection=ssh
stapp02 ansible_host=<APP2_IP> ansible_user=<SSH_USER> ansible_ssh_pass='<PASSWORD>' ansible_connection=ssh
stapp03 ansible_host=<APP3_IP> ansible_user=<SSH_USER> ansible_ssh_pass='<PASSWORD>' ansible_connection=ssh
```

Actual IP addresses and SSH credentials were not recorded in the working session.

## 4. Playbook Implementation

The Ansible `file` module was selected because it supports file creation, permission management and ownership configuration.

The intended playbook was:

```yaml
---
- name: Create webdata file on application servers
  hosts: app_servers
  become: true

  tasks:
    - name: Create blank file with correct permissions and ownership
      ansible.builtin.file:
        path: /tmp/webdata.txt
        state: touch
        mode: '0755'
        owner: "{{ file_owner }}"
        group: "{{ file_owner }}"
      vars:
        file_owner: "{{ {'stapp01': 'tony', 'stapp02': 'steve', 'stapp03': 'banner'}[inventory_hostname] }}"
```

### Important Ansible Concepts

- `hosts`: Defines the target inventory group.
- `become: true`: Enables privilege escalation to perform ownership changes.
- `ansible.builtin.file`: Manages files and directories.
- `state: touch`: Creates an empty file if it does not exist.
- `mode: '0755'`: Sets the required file permissions.
- `owner` and `group`: Define the required ownership.
- `inventory_hostname`: Allows host-specific configuration.

## 5. Troubleshooting and Challenges

An important consideration during inventory configuration was the need to include SSH connection information rather than relying solely on host aliases.

The inventory required actual host addresses, SSH usernames and passwords from the lab environment.

These credentials had not yet been established in the recorded session.

## 6. Execution and Verification

The required execution command was:

```bash
cd ~/playbook

ansible-playbook -i inventory playbook.yml
```

The intended verification command was:

```bash
ansible all -i inventory -m shell \
-a "ls -l /tmp/webdata.txt" -b
```

Expected results:

- `/tmp/webdata.txt` exists on all three application servers.
- Permissions are `0755`.
- Ownership is `tony:tony` on App Server 1.
- Ownership is `steve:steve` on App Server 2.
- Ownership is `banner:banner` on App Server 3.

**Execution status:** Successful playbook execution and remote verification were not recorded.

## 7. Key Technical Learnings

1. Ansible inventory files can define multiple remote hosts and group them for centralized automation.
2. The Ansible `file` module can manage file existence, permissions and ownership.
3. Privilege escalation is necessary when changing ownership of files requiring elevated privileges.
4. Host-specific variables can make a single playbook reusable across multiple servers.
5. File permissions should be quoted in YAML to avoid unintended numeric interpretation.
6. Inventory configuration must provide the correct SSH connection details for remote execution.

## 8. Next Steps

- Complete the SSH inventory configuration using the actual Stratos DC credentials.
- Execute the playbook against all three application servers.
- Troubleshoot any connection or permission errors.
- Verify file existence, permissions and ownership on each server.
- Record the successful execution results.

## 9. Personal Reflection

Today's exercise reinforced the importance of Ansible in automating repetitive Linux administration tasks across multiple servers.

Rather than manually creating files and configuring permissions on each application server, Ansible provides a centralized and repeatable approach.

The most important takeaway was understanding how inventory groups, privilege escalation, host-specific variables and the file module work together to achieve consistent configuration across remote infrastructure.

**Day 85 Status: In Progress**
