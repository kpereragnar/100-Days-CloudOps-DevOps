# CloudOps / DevOps Journal

## Day 82 — 9 December 2026

**Challenges:** Ansible INI Inventory Configuration, Managed Host Identification & Remote Connectivity

> **Context:** Today's Nautilus DevOps challenge focused on configuring an Ansible inventory file on the jump host to enable automated playbook execution against App Server 3 in Stratos DC. The objective was to correctly identify the target server, define its connection variables and ensure Ansible could execute the supplied playbook without requiring additional command-line arguments.

---

## 1. Ansible — Creating an INI Inventory File

**Task:** Create an INI-format Ansible inventory file named `inventory`.

**Control node:** Jump Host

**Inventory location:**

```text
/home/thor/playbook/inventory
```

**Target server:** App Server 3

**Inventory hostname:** `stapp03`

### Understanding the Requirement

Ansible relies on inventory files to identify managed hosts and determine how to establish connections to them.

The task required more than simply listing App Server 3. The inventory had to contain the appropriate connection variables to allow Ansible to communicate with the target server and execute the supplied playbook successfully.

An important requirement was using the official server hostname, `stapp03`, rather than an arbitrary alias such as `app-server-3`.

---

## 2. Inventory Configuration

Created the inventory file inside the existing playbook directory:

```bash
cd /home/thor/playbook

vi inventory
```

Configured the inventory in INI format, including App Server 3 and the necessary connection variables obtained from the Stratos DC environment.

The inventory configuration established:

- The official inventory hostname: `stapp03`.
- The target server address.
- The SSH connection username.
- The required authentication credentials.
- The SSH connection port.

This ensured that the connection configuration was maintained inside the inventory instead of having to supply the connection details separately whenever the playbook was executed.

---

## 3. Ansible Inventory and Connectivity Verification

After creating the inventory, verified that Ansible could recognise the configured managed host.

Used:

```bash
ansible-inventory -i inventory --list
```

This allowed verification of the inventory structure and the variables associated with the target server.

Subsequently, tested connectivity using:

```bash
ansible all -i inventory -m ping
```

This verified that Ansible could communicate with the configured target host.

### Playbook Execution

The final validation was performed using the exact command specified in the task:

```bash
ansible-playbook -i inventory playbook.yml
```

No additional connection arguments were required because the necessary connection configuration was already defined in the inventory.

<badge color="success">Task Successfully Completed</badge>

---

## Key Learnings

- **Ansible Inventory Management:** Learned how to register managed servers using an INI-format inventory.
- **Host Identification:** Understood why official infrastructure hostnames such as `stapp03` must be used instead of arbitrary aliases.
- **Connection Variables:** Practised defining SSH connection parameters directly inside an inventory file.
- **Ansible Inventory Validation:** Used `ansible-inventory --list` to inspect configured hosts and their variables.
- **Connectivity Testing:** Used Ansible's ping module to verify communication with a managed server.
- **Playbook Execution:** Reinforced the importance of keeping connection settings in the inventory so playbooks can execute with the required command alone.

---

## Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| **100 Days Cloud (AWS)** | Nov 3 | ✅ Certified |
| **K8 L1 & L2** | Nov 6 – Nov 19 | ✅ Completed |
| **Codomax Internship** | Nov 21 | ✅ Completed |
| **Acumen Internship** | Nov 23 | 🟢 In Progress |
| **Terraform L2** | Nov 14 – Nov 28 | ✅ Completed |
| **Jenkins CI/CD — Gitea Webhooks** | Dec 3 | ✅ Completed |
| **Jenkins CI/CD — Pipeline Deployment** | Dec 8 | ✅ Completed |
| **Ansible — INI Inventory Configuration** | Dec 9 | ✅ Completed |

---

## Day Status

| Area | Status |
|---|---|
| Identify App Server 3 | 🟢 Completed |
| Create INI Inventory File | 🟢 Completed |
| Configure Host Connection Variables | 🟢 Completed |
| Ansible Inventory Verification | 🟢 Completed |
| Remote Connectivity Testing | 🟢 Completed |
| Playbook Execution | 🟢 Completed |
| Task Validation | 🟢 Passed |

**Overall: 🟢 Day 82/100 — Completed**

---

## Personal Reflection

Today marks Day 82 of my CloudOps/DevOps learning journey.

Today's exercise was relatively straightforward compared with the Jenkins challenges from the previous two days, but it reinforced an important aspect of Ansible automation: inventory management.

Ansible needs to know which machines it is managing, how to identify them and how to establish connections to them. These details can be maintained centrally in an inventory file, making automation easier to execute and maintain.

One particularly important lesson was that the inventory hostname must correspond to the official infrastructure hostname. Incorrect host identification or missing connection variables can prevent an otherwise correctly written playbook from executing.

I successfully configured the inventory for App Server 3 and completed the task using the required playbook execution command without supplying additional connection arguments.

Today's exercise reinforced the importance of understanding the infrastructure configuration that supports automation, rather than focusing exclusively on the playbooks themselves.

**Day 82 completed. Eighteen days left to reach Day 100.**

The journey continues. 🐧
