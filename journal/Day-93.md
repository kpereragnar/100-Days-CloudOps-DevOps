# KodeKloud 100 Days of DevOps – Daily Journal

**Day:** 93  
**Date:** 1 January 2027  
**Topic:** Ansible – Using Conditionals (`when`)

## Task Overview

Today's exercise focused on using Ansible conditionals to execute specific automation tasks on different application servers based on their host information.

The Nautilus DevOps team required a single Ansible playbook that would copy different files from the jump host to three application servers in the Stratos Datacenter.

The objective was to use Ansible's `when` conditional statement alongside the `ansible_nodename` gathered fact to determine which task should execute on each managed server.

## Implementation

I created an Ansible playbook named `playbook.yml` inside `/home/thor/ansible/` using the existing inventory file.

The playbook targeted all application servers using `hosts: all` and performed the following operations:

1. Created the `/opt/devops` destination directory on the application servers using the `file` module.
2. Used the `copy` module to transfer `blog.txt` from `/usr/src/devops` on the jump host to App Server 1 (`stapp01`).
3. Configured the ownership of `blog.txt` as `tony:tony` and permissions as `0644`.
4. Used a `when` condition to ensure the blog file deployment task executed only when `ansible_nodename` matched `stapp01`.
5. Copied `story.txt` to App Server 2 (`stapp02`), assigning ownership to `steve:steve` and permissions of `0644`.
6. Copied `media.txt` to App Server 3 (`stapp03`), assigning ownership to `banner:banner` and permissions of `0644`.

## Key Ansible Concepts Learned

- **Ansible Conditionals:** Allow tasks to execute only when specified conditions are satisfied.
- **`when` Statement:** Evaluates a condition before executing a task.
- **`ansible_nodename`:** A gathered fact that provides the hostname of the managed server.
- **Gathered Facts:** System information automatically collected from managed hosts before task execution.
- **Copy Module:** Transfers files from the Ansible control node to managed servers.
- **File Module:** Manages directories, file permissions, ownership, and other file attributes.
- **Privilege Escalation:** Used `become: true` to perform administrative operations on remote servers.

## Challenges and Lessons Learned

One important lesson from this exercise was understanding how a single Ansible playbook can perform different operations on multiple managed hosts without requiring separate playbooks.

By combining the `when` conditional with gathered facts, I could control which file was deployed to each application server.

I also learned that Ansible evaluates conditional expressions independently for each managed host, allowing tasks to be skipped automatically when their conditions are not satisfied.

## Outcome

Developed an Ansible playbook that uses conditional task execution to deploy different files to the appropriate application servers while maintaining the required ownership and permissions.

**Key Takeaway:** Ansible conditionals make automation more flexible by allowing tasks to execute selectively based on host-specific facts and variables. This helps build reusable playbooks that can manage different configurations across multiple servers.
