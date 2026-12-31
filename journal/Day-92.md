# KodeKloud 100 Days of DevOps – Daily Journal

**Day:** 92  
**Date:** 31 December 2026  
**Topic:** Ansible – Managing Jinja2 Templates Using Ansible

## Task Overview

Today's task involved extending an existing Ansible role responsible for installing and configuring the Apache HTTP server (`httpd`).

The requirement was to create a Jinja2 template for the Apache default webpage, add a corresponding task inside the existing HTTPD role, and configure the playbook to execute the role on App Server 1 (`stapp01`).

The webpage needed to dynamically display the hostname of the target server without hardcoding its name.

## Implementation

I started by examining the existing Ansible inventory, configuration file, and HTTPD role tasks.

The inventory contained three application servers, with `stapp01` configured to use `tony` as its SSH user.

I performed the following operations:

1. Updated `ansible.cfg` to configure the role search path using `roles_path = ./role`.
2. Updated `playbook.yml` to execute the existing `httpd` role on `stapp01`.
3. Created the `templates` directory inside the HTTPD role.
4. Created `index.html.j2` with the following content:

   ```jinja2
   This file was created using Ansible on {{ inventory_hostname }}
   ```

5. Updated `role/httpd/tasks/main.yml` to include a template deployment task.
6. Configured the template task to deploy the generated webpage to `/var/www/html/index.html`.
7. Used the `ansible_user` inventory variable to dynamically assign file ownership to the respective server user.
8. Set the file permissions to `0755`.
9. Ensured the HTTPD service was started and enabled to run at boot.

## Key Ansible Concepts Learned

- **Ansible Roles:** Provide a structured and reusable way to organize automation tasks.
- **Jinja2 Templates:** Allow dynamic generation of files using variables and expressions.
- **Template Module:** Processes Jinja2 templates and deploys the rendered output to managed hosts.
- **Inventory Variables:** Provide host-specific information that can be referenced during playbook execution.
- **`inventory_hostname`:** Returns the inventory name of the current managed host.
- **`ansible_user`:** Identifies the SSH connection user configured for a managed host.
- **Role Search Paths:** Define where Ansible looks for roles during playbook execution.
- **File Permissions:** Used the `0755` permission mode to configure access to the deployed webpage.

## Challenges and Lessons Learned

One important aspect of this exercise was understanding how Ansible roles locate their templates and execute their tasks.

I also learned the importance of separating reusable automation logic from the main playbook. Instead of defining every operation directly inside `playbook.yml`, the playbook invokes the existing HTTPD role, which handles the installation, service management, and webpage deployment.

Another important lesson was using inventory variables to avoid hardcoding server-specific information. This makes the template reusable across different managed hosts.

## Outcome

Updated the existing HTTPD Ansible role to support Jinja2 template deployment on App Server 1 (`stapp01`).

The expected rendered webpage content was:

```text
This file was created using Ansible on stapp01
```

The expected file ownership was `tony:tony`, with permissions set to `0755`.

**Key Takeaway:** Jinja2 templates make Ansible automation more dynamic and reusable, while roles provide a structured approach to managing infrastructure configuration across multiple servers.
