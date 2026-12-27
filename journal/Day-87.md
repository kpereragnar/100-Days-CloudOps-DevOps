# Day 87 – Ansible: Install Package Using the YUM Module

**Date:** 20 December 2026  
**Platform:** KodeKloud Engineer  
**Category:** Configuration Management / Ansible  
**Task:** Install HTTPD on all application servers in Stratos Datacenter.

## 1. Objective

The Nautilus Application Development team required the installation of the Apache HTTPD package on all application servers in the Stratos Datacenter for application testing.

The DevOps team was required to automate the installation using Ansible rather than manually installing the package on individual servers.

The task involved:

1. Creating an Ansible inventory file at `/home/thor/playbook/inventory` on the jump host.
2. Adding all application servers to the inventory.
3. Creating an Ansible playbook at `/home/thor/playbook/playbook.yml`.
4. Installing the `httpd` package on all application servers using the Ansible `yum` module.
5. Ensuring that the `thor` user could execute the playbook on the jump host.

## 2. Environment and Infrastructure

**Control Node:**
- Jump host
- User: `thor`
- Working directory: `/home/thor/playbook`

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
- YUM Package Manager
- SSH

## 3. Implementation

### Step 1: Create the Working Directory

The playbook directory was created on the jump host.

```bash
mkdir -p /home/thor/playbook
cd /home/thor/playbook
```

### Step 2: Configure the Inventory

An inventory file was created to define all three application servers managed by Ansible.

File: `/home/thor/playbook/inventory`

```ini
[app_servers]
stapp01 ansible_user=<username> ansible_ssh_pass=<password> ansible_connection=ssh
stapp02 ansible_user=<username> ansible_ssh_pass=<password> ansible_connection=ssh
stapp03 ansible_user=<username> ansible_ssh_pass=<password> ansible_connection=ssh
```

The inventory provided Ansible with the connection details required to communicate with the managed application servers. The actual lab credentials were supplied through the KodeKloud environment.

### Step 3: Create the Ansible Playbook

The playbook was created to automate HTTPD package installation across all application servers.

File: `/home/thor/playbook/playbook.yml`

```yaml
---
- name: Install HTTPD on all application servers
  hosts: all
  become: true

  tasks:
    - name: Install httpd package
      ansible.builtin.yum:
        name: httpd
        state: present
```

**Explanation of the Playbook:**

- `hosts: all` – Targets every host defined in the inventory.
- `become: true` – Enables privilege escalation so package installation can be performed with administrative privileges.
- `ansible.builtin.yum` – Uses Ansible's YUM module to manage packages on supported Red Hat-based systems.
- `name: httpd` – Specifies the Apache HTTPD package.
- `state: present` – Ensures the package is installed. If it is already installed, Ansible leaves it unchanged.

### Step 4: Ensure User Permissions

The playbook and inventory were placed under `/home/thor/playbook`, ensuring that the `thor` user could access and execute them.

The required permissions were:

```bash
sudo chown -R thor:thor /home/thor/playbook

chmod 755 /home/thor/playbook
chmod 644 /home/thor/playbook/inventory
chmod 644 /home/thor/playbook/playbook.yml
```

### Step 5: Execute the Playbook

The playbook was executed from the working directory using the exact command required by the task:

```bash
cd /home/thor/playbook

ansible-playbook -i inventory playbook.yml
```

No additional command-line arguments were required.

## 4. Verification and Expected Results

The playbook execution was used to verify that Ansible could reach the application servers and perform the package installation.

The expected results were:

| Validation | Expected Result |
|---|---|
| Inventory configuration | All three application servers detected |
| SSH connectivity | Successful connection to managed nodes |
| Privilege escalation | Administrative operations permitted |
| HTTPD installation | Package installed on all application servers |
| Playbook execution | No failed or unreachable hosts |
| User permissions | `thor` can execute the playbook |

The task was successfully completed on KodeKloud.

## 5. Key Ansible Concepts Learned

**1. Inventory Management**

Ansible inventories define the managed infrastructure and allow hosts to be grouped logically. The `[app_servers]` group made it possible to organize the application servers under a common group.

**2. YUM Module**

The YUM module automates package management on supported Red Hat-based Linux distributions. It eliminates the need to log into each server and install packages manually.

**3. Privilege Escalation**

The `become: true` directive allows Ansible to execute privileged tasks using an elevated account, which is necessary for system-level package installation.

**4. Idempotency**

Using `state: present` makes the task idempotent. Running the same playbook repeatedly does not reinstall an already installed package unnecessarily.

**5. Ansible Control Node and Managed Nodes**

The jump host served as the Ansible control node, while the three application servers acted as managed nodes receiving the configuration changes over SSH.

## 6. Practical Lessons

This exercise reinforced the importance of automating routine infrastructure administration.

Instead of manually installing HTTPD on three separate application servers, a single Ansible playbook was sufficient to enforce the desired package state across the entire application server group.

It also demonstrated the importance of correct inventory configuration, SSH connectivity, privilege escalation and file permissions when working with Ansible.

## 7. Conclusion

Day 87 focused on automating package installation across multiple Linux application servers using Ansible.

By creating an inventory and writing a simple playbook with the YUM module, HTTPD installation was automated across all three application servers in the Stratos Datacenter.

The exercise strengthened practical knowledge of Ansible inventory management, playbook structure, package management, privilege escalation and idempotent configuration management.

**Status:** Completed – KodeKloud task successfully solved.

**Next:** Day 88 – Install and Configure HTTPD Web Server Using Ansible, including service management, webpage deployment with `blockinfile`, and file ownership and permissions.
