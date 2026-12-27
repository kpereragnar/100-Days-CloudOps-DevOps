# Day 88 – Ansible: Install and Configure Apache HTTPD Web Server

**Date:** 28 December 2026  
**Platform:** KodeKloud Engineer  
**Category:** Configuration Management / Ansible  
**Task:** Install, configure and deploy a sample webpage using Ansible on all application servers in Stratos Datacenter.

## 1. Objective

The Nautilus DevOps team was tasked with installing and configuring a simple Apache HTTPD web server on all application servers in the Stratos Datacenter.

In addition to installing the HTTPD package, the requirements included ensuring that its service was running, deploying a sample webpage using Ansible's `blockinfile` module, and configuring the correct file ownership and permissions.

The task involved:

1. Installing the HTTPD package on all application servers.
2. Ensuring the HTTPD service was started and enabled.
3. Creating `/var/www/html/index.html` and inserting the specified webpage content using `blockinfile`.
4. Setting the file owner and group to `apache`.
5. Setting the file permissions to `0644`.
6. Ensuring the playbook could execute using `ansible-playbook -i inventory playbook.yml` without additional arguments.

## 2. Environment and Infrastructure

**Control Node:**
- Jump host
- Ansible control node
- Working directory: `/home/thor/ansible`

**Managed Nodes:**

| Hostname | Role |
|---|---|
| stapp01 | Application Server 1 |
| stapp02 | Application Server 2 |
| stapp03 | Application Server 3 |

**Tools and Technologies:**
- Ansible
- Ansible Inventory
- Ansible Playbooks
- HTTPD (Apache)
- YUM / Package Management
- SSH
- `blockinfile` module
- `service` module
- `file` module

## 3. Implementation

### Step 1: Navigate to the Ansible Working Directory

The existing Ansible inventory was located in `/home/thor/ansible` on the jump host.

```bash
cd /home/thor/ansible
```

The existing inventory was reused rather than creating a new one.

### Step 2: Create the Ansible Playbook

A playbook named `playbook.yml` was created in the Ansible working directory.

File: `/home/thor/ansible/playbook.yml`

```yaml
---
- name: Install and configure Apache HTTPD on app servers
  hosts: all
  become: true

  tasks:
    - name: Install httpd package
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Ensure httpd service is running and enabled
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

    - name: Add sample web page content
      ansible.builtin.blockinfile:
        path: /var/www/html/index.html
        create: true
        block: |
          Welcome to XfusionCorp!

          This is  Nautilus sample file, created using Ansible!

          Please do not modify this file manually!

    - name: Set ownership and permissions of index.html
      ansible.builtin.file:
        path: /var/www/html/index.html
        owner: apache
        group: apache
        mode: '0644'
```

### Step 3: Understand the Ansible Modules Used

**A. Package Module**

```yaml
ansible.builtin.package:
  name: httpd
  state: present
```

The package module ensures that HTTPD is installed on all managed application servers.

It provides a generic package-management interface that selects the appropriate package manager available on the target system.

**B. Service Module**

```yaml
ansible.builtin.service:
  name: httpd
  state: started
  enabled: true
```

This ensures that:
- The HTTPD service is running.
- The service is enabled to start automatically during system boot.

**C. Blockinfile Module**

```yaml
ansible.builtin.blockinfile:
  path: /var/www/html/index.html
  create: true
  block: |
    Welcome to XfusionCorp!

    This is  Nautilus sample file, created using Ansible!

    Please do not modify this file manually!
```

The `blockinfile` module inserts or updates a managed block of text inside a file.

Important observations:
- `path` specifies the destination file.
- `create: true` creates the file if it does not exist.
- `block` defines the content to insert.
- Default Ansible markers are retained because no custom or empty marker was specified.

The default markers identify the section managed by Ansible and help prevent duplicate block insertion during subsequent playbook executions.

**D. File Module**

```yaml
ansible.builtin.file:
  path: /var/www/html/index.html
  owner: apache
  group: apache
  mode: '0644'
```

The file module enforces the required ownership and permissions.

| Attribute | Required Value |
|---|---|
| Owner | apache |
| Group | apache |
| Permissions | 0644 |

Permission `0644` means:
- Owner: Read and write.
- Group: Read only.
- Others: Read only.

## 4. Playbook Execution

The playbook was designed to execute using the exact validation command specified by KodeKloud.

```bash
cd /home/thor/ansible

ansible-playbook -i inventory playbook.yml
```

No additional command-line arguments were required.

## 5. Verification Checklist

The following requirements must be verified on all application servers:

| Requirement | Expected State |
|---|---|
| HTTPD package | Installed |
| HTTPD service | Running |
| HTTPD startup | Enabled |
| Webpage | `/var/www/html/index.html` exists |
| Webpage content | Required text present |
| File owner | apache |
| File group | apache |
| File permissions | 0644 |
| Block markers | Default Ansible markers |
| Playbook execution | No failed or unreachable hosts |

Useful verification commands:

```bash
ansible all -i inventory -b -m command \
  -a "systemctl is-active httpd"

ansible all -i inventory -b -m command \
  -a "stat -c '%U:%G %a %n' /var/www/html/index.html"

ansible all -i inventory -b -m command \
  -a "cat /var/www/html/index.html"
```

## 6. Key Ansible Concepts Learned

**1. Package Management**

The generic package module can manage software installation without explicitly specifying a package manager.

**2. Service Management**

Ansible can manage Linux services, including their running state and automatic startup configuration.

**3. Block-Based File Management**

The `blockinfile` module is useful when inserting or maintaining a specific section of configuration or content within an existing file.

**4. Default Ansible Markers**

The default `BEGIN/END ANSIBLE MANAGED BLOCK` markers help Ansible identify and manage inserted content.

**5. File Ownership and Permissions**

The file module provides a declarative approach to enforcing ownership, group membership and access permissions.

**6. Idempotency**

The playbook is designed to be idempotent. Repeated execution should maintain the desired package, service, content and file-permission states without unnecessarily duplicating the managed block.

## 7. Practical Lessons

This exercise demonstrates how Ansible can automate more than package installation.

A single playbook can install a web server, manage its service, deploy webpage content and enforce filesystem security requirements across multiple servers.

It also reinforces the importance of task ordering: installing the package before starting its service, creating or updating the webpage before setting its ownership and permissions.

## 8. Conclusion

Day 88 focused on deploying and configuring an Apache HTTPD web server across multiple application servers using Ansible.

The exercise combined package management, service management, block-based file modification and filesystem permission enforcement into a single automated workflow.

These capabilities are essential for consistent server provisioning and configuration management in DevOps environments.

**Status:** KodeKloud task implementation prepared. Final completion should be recorded after successful playbook execution and validation.

**Next:** Continue with the next Ansible practical exercise in the 100 Days of CloudOps/DevOps challenge.
