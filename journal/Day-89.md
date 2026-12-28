# Day 89 – Ansible: Install and Manage VSFTPD Service

**Date:** 28 December 2026  
**Platform:** KodeKloud Engineer  
**Category:** Configuration Management / Ansible  
**Task:** Install, start and enable the VSFTPD service on all application servers in Stratos Datacenter.

## 1. Objective

The Nautilus development team required additional dependencies to be installed and executed on application servers in the Stratos Datacenter.

The DevOps team was tasked with automating the installation and service management of the VSFTPD package using Ansible.

The objectives were:

1. Create an Ansible playbook at `/home/thor/ansible/playbook.yml`.
2. Install the `vsftpd` package on all application servers.
3. Start the VSFTPD service after installation.
4. Enable the service to start automatically during system boot.
5. Reuse the existing Ansible inventory at `/home/thor/ansible/inventory`.
6. Ensure the `thor` user could execute the playbook without additional command-line arguments.

## 2. Environment and Infrastructure

**Control Node:**
- Jump host
- User: `thor`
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
- VSFTPD
- Linux systemd
- SSH
- Package and Service Management Modules

## 3. Implementation

### Step 1: Navigate to the Ansible Directory

The existing Ansible working directory and inventory were reused.

```bash
cd /home/thor/ansible
```

### Step 2: Create the Ansible Playbook

A playbook named `playbook.yml` was created to automate VSFTPD installation and service management across all application servers.

File: `/home/thor/ansible/playbook.yml`

```yaml
---
- name: Install and configure VSFTPD on app servers
  hosts: all
  become: true

  tasks:
    - name: Install vsftpd package
      ansible.builtin.package:
        name: vsftpd
        state: present

    - name: Start and enable vsftpd service
      ansible.builtin.service:
        name: vsftpd
        state: started
        enabled: true
```

### Step 3: Understand the Ansible Modules

**A. Package Module**

```yaml
ansible.builtin.package:
  name: vsftpd
  state: present
```

The package module ensures that VSFTPD is installed on every managed application server.

- `name`: Specifies the package to install.
- `state: present`: Ensures that the package is installed and avoids unnecessary reinstallation if it already exists.

**B. Service Module**

```yaml
ansible.builtin.service:
  name: vsftpd
  state: started
  enabled: true
```

The service module manages the VSFTPD system service.

- `state: started`: Ensures the service is currently running.
- `enabled: true`: Configures the service to start automatically during system boot.

### Step 4: Privilege Escalation

The playbook used:

```yaml
become: true
```

This enables privilege escalation for tasks requiring administrative access, such as installing packages and managing system services.

The playbook was stored in the designated directory and made accessible to the `thor` user.

### Step 5: Execute the Playbook

The playbook was designed to run using the exact command required by KodeKloud:

```bash
cd /home/thor/ansible

ansible-playbook -i inventory playbook.yml
```

No additional command-line arguments were necessary.

## 4. Verification

The service status can be checked across all managed application servers using:

```bash
ansible all -i inventory -b -m command \
  -a "systemctl is-active vsftpd"
```

Expected service status:

```text
active
```

The service's boot configuration can also be verified:

```bash
ansible all -i inventory -b -m command \
  -a "systemctl is-enabled vsftpd"
```

Expected result:

```text
enabled
```

### Expected Validation Results

| Requirement | Expected State |
|---|---|
| VSFTPD package | Installed |
| VSFTPD service | Running |
| Service startup | Enabled |
| Inventory | Existing inventory reused |
| Playbook location | `/home/thor/ansible/playbook.yml` |
| Execution user | thor |
| Playbook execution | No failed or unreachable hosts |

## 5. Key Ansible Concepts Learned

**1. Package Management**

The Ansible package module provides a consistent interface for installing and managing software packages across managed Linux systems.

**2. Service Management**

The service module allows administrators to control service states, including starting, stopping, restarting and enabling services.

**3. Service Persistence**

Starting a service does not automatically guarantee that it will start after a reboot. The `enabled: true` parameter ensures persistent service activation.

**4. Privilege Escalation**

The `become` directive allows Ansible to execute administrative tasks without requiring the user to log in directly as root.

**5. Idempotent Automation**

The combination of `state: present`, `state: started` and `enabled: true` ensures that repeated playbook executions maintain the desired system configuration.

## 6. Practical Lessons

This exercise demonstrated how Ansible can automate both software installation and Linux service lifecycle management.

Instead of manually installing VSFTPD and starting its service on each application server, a single playbook can enforce the required configuration across the entire application server group.

It also reinforced the distinction between installing a package, starting its service and enabling it for automatic startup.

## 7. Conclusion

Day 89 focused on automating VSFTPD installation and service management across multiple application servers in the Stratos Datacenter.

Using Ansible's package and service modules, the desired software and service states were defined declaratively and applied across the managed infrastructure.

This practical exercise strengthened knowledge of configuration management, privilege escalation, Linux service administration and idempotent infrastructure automation.

**Status:** Playbook prepared; record successful completion after KodeKloud validation.

**Next:** Continue with the next Ansible package-management and service-automation exercise.
