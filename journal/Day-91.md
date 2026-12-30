# KodeKloud 100 Days of DevOps – Daily Journal

**Date:** 30 December 2026  
**Topic:** Ansible – Installing and Configuring Apache HTTP Server

## Task Overview
Today's task involved using Ansible to automate the installation and configuration of the Apache HTTP server (`httpd`) across all application servers in the Stratos Datacenter.

The objective was to install the web server, ensure its service was running, deploy a sample HTML page, and configure the file's content, ownership, and permissions.

## Implementation

I created an Ansible playbook at `/home/thor/ansible/playbook.yml` using the existing inventory file.

The playbook performed the following operations:

1. Used the `package` module to install `httpd` on the target application servers.
2. Used the `service` module to start the Apache service and enable it at boot.
3. Used the `copy` module to create `/var/www/html/index.html` with the required sample content.
4. Used the `lineinfile` module with `insertbefore: BOF` to insert the welcome message at the beginning of the HTML file.
5. Used the `file` module to enforce the required ownership and permissions:
   - Owner: `apache`
   - Group: `apache`
   - Permission: `0755`

## Key Ansible Concepts Learned

- **Package module:** Automates software installation and package management.
- **Service module:** Manages system services and their startup configuration.
- **Copy module:** Creates files and deploys content to remote hosts.
- **Lineinfile module:** Adds or modifies individual lines in files.
- **File module:** Manages file ownership, group, permissions, and state.
- **Privilege escalation:** Used `become: true` to execute administrative operations.

## Challenges and Lessons

An important lesson from this task is that Ansible modules have specific responsibilities and supported parameters. For example, ownership and permission settings should be managed using the `copy` or `file` module rather than passed to `lineinfile`.

I also reinforced the importance of idempotency: a well-written Ansible playbook should be safe to execute repeatedly without creating duplicate entries or unnecessarily changing the system.

## Outcome

Successfully developed an Ansible playbook to automate Apache HTTP server installation, service management, and sample webpage deployment across the target application servers.

**Key takeaway:** Ansible makes repetitive infrastructure configuration tasks more consistent, predictable, and scalable through automation.
