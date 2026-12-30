# Day 90 – Ansible File Management and Access Control Lists (ACLs)

**Date:** December 29, 2026  
**Platform:** KodeKloud – 100 Days of DevOps  
**Topic:** Managing Files, Ownership and ACL Permissions with Ansible

## Task Overview

The Nautilus DevOps team required three empty files to be created across three application servers. All files had to be owned by `root`, while specific users or groups needed additional access through Access Control Lists (ACLs).

The task required an Ansible playbook located at:

`/home/thor/ansible/playbook.yml`

The solution had to be implemented entirely through Ansible.

## Requirements

| Server | File | Owner | Additional ACL |
|---|---|---|---|
| stapp01 | `/opt/data/blog.txt` | root | Group `tony`: read |
| stapp02 | `/opt/data/story.txt` | root | User `steve`: read and write |
| stapp03 | `/opt/data/media.txt` | root | Group `banner`: read and write |

## Implementation

I used the following Ansible modules:

- `ansible.builtin.file` – To create the empty files and enforce root ownership.
- `ansible.posix.acl` – To configure the required user and group ACL permissions.

I also used privilege escalation with `become: true` to ensure Ansible could create and manage the files as root.

### Playbook

The playbook was structured into three plays, targeting each application server independently.

```yaml
---
- name: Create blog.txt on stapp01
  hosts: stapp01
  become: true
  tasks:
    - name: Create blog.txt
      ansible.builtin.file:
        path: /opt/data/blog.txt
        state: touch
        owner: root
        group: root

    - name: Grant read access to tony group
      ansible.posix.acl:
        path: /opt/data/blog.txt
        entity: tony
        etype: group
        permissions: r
        state: present

- name: Create story.txt on stapp02
  hosts: stapp02
  become: true
  tasks:
    - name: Create story.txt
      ansible.builtin.file:
        path: /opt/data/story.txt
        state: touch
        owner: root
        group: root

    - name: Grant read and write access to steve
      ansible.posix.acl:
        path: /opt/data/story.txt
        entity: steve
        etype: user
        permissions: rw
        state: present

- name: Create media.txt on stapp03
  hosts: stapp03
  become: true
  tasks:
    - name: Create media.txt
      ansible.builtin.file:
        path: /opt/data/media.txt
        state: touch
        owner: root
        group: root

    - name: Grant read and write access to banner group
      ansible.posix.acl:
        path: /opt/data/media.txt
        entity: banner
        etype: group
        permissions: rw
        state: present
```

## Execution

Navigate to the Ansible working directory:

```bash
cd /home/thor/ansible
```

Create or edit the playbook:

```bash
vi playbook.yml
```

Run the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

If the `ansible.posix` collection is unavailable, install it using:

```bash
ansible-galaxy collection install ansible.posix
```

## Verification

I verified the file ownership and ACL permissions using:

```bash
ls -l /opt/data/
getfacl /opt/data/blog.txt
getfacl /opt/data/story.txt
getfacl /opt/data/media.txt
```

The expected results were:

- All three files owned by `root`.
- `tony` group granted read access to `blog.txt`.
- `steve` user granted read and write access to `story.txt`.
- `banner` group granted read and write access to `media.txt`.

## Key Concepts Learned

**1. Ansible File Management**

The `ansible.builtin.file` module automates file creation and ownership management.

**2. Access Control Lists (ACLs)**

ACLs provide more granular access control than traditional Linux file permissions. They allow administrators to grant specific permissions to individual users and groups without changing the file's primary ownership.

**3. Privilege Escalation**

The `become: true` directive allows Ansible to execute privileged tasks as root.

**4. Idempotency**

Ansible modules are designed to maintain the declared system state. Running the playbook repeatedly should not create duplicate files or duplicate ACL entries.

## Conclusion

Successfully worked with Ansible to automate file creation, ownership enforcement and granular access control across multiple application servers.

This exercise strengthened my understanding of Linux permissions, ACL management, privilege escalation and infrastructure automation using Ansible.
