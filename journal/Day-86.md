# Day 86 – Configure Passwordless SSH Authentication Between Ansible Controller and Managed Node

**Challenge:** 100 Days of DevOps  
**Platform:** KodeKloud – Stratos Data Center  
**Category:** Configuration Management  
**Tools:** Ansible, SSH, OpenSSH, Linux

## 1. Task Overview

Today's challenge focused on establishing passwordless SSH authentication between an Ansible controller and a managed node.

The Nautilus DevOps team required the Jump Host to function as the Ansible controller, with all Ansible operations executed through the `thor` user.

The specific requirement was to configure passwordless SSH authentication to App Server 3 and verify connectivity using Ansible's ping module.

### Objectives

- Use the Jump Host as the Ansible controller.
- Execute Ansible commands as `thor`.
- Configure SSH key-based authentication to App Server 3.
- Use the existing inventory file at `/home/thor/ansible/inventory`.
- Successfully execute Ansible ping against App Server 3.

## 2. Working Environment

| Component | Configuration |
|---|---|
| Ansible Controller | Jump Host |
| Controller User | thor |
| Managed Node | App Server 3 |
| Inventory Alias | stapp03 |
| Remote SSH User | banner |
| Authentication | SSH Public Key Authentication |
| SSH Key Algorithm | ED25519 |

Working directory:

`/home/thor/ansible/`

## 3. Initial Inventory Inspection

The first step was inspecting the existing Ansible inventory.

```bash
cat /home/thor/ansible/inventory
```

The inventory contained three application servers with SSH password variables.

The initial configuration relied on password-based authentication rather than SSH key authentication.

## 4. SSH Host Key Verification

The first Ansible ping attempt against App Server 3 failed.

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping
```

The error indicated that SSH password authentication could not proceed because host-key checking was enabled and `sshpass` could not handle an unknown host fingerprint.

### Troubleshooting

The issue was addressed by registering App Server 3's SSH fingerprint.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

ssh-keyscan -H stapp03 >> ~/.ssh/known_hosts

chmod 600 ~/.ssh/known_hosts
```

This allowed the SSH client to recognize the managed server's host key.

## 5. SSH Key Pair Generation

After inspecting the SSH directory, it was established that `thor` did not have an existing SSH key pair.

An ED25519 key pair was generated:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519
```

A blank passphrase was used to enable non-interactive SSH authentication.

The generated files were:

- `~/.ssh/id_ed25519` – Private key.
- `~/.ssh/id_ed25519.pub` – Public key.

The generated key fingerprint was:

`SHA256:SWENcIlkiqphploAnm8Uwm8DS4Cvy6xew11UmGwjJcA`

## 6. Public Key Deployment

The public key was transferred to App Server 3 using `ssh-copy-id`.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub banner@stapp03
```

The remote account password was supplied during the initial key installation.

The public key was added to the remote user's `authorized_keys` file.

### Passwordless SSH Verification

The SSH connection was tested using public-key authentication:

```bash
ssh -o PreferredAuthentications=publickey banner@stapp03
```

**Result:** Successful.

The connection was established without requesting the remote account password.

This confirmed that passwordless SSH authentication was working.

## 7. Ansible Inventory Configuration

Although passwordless SSH was working, the initial Ansible ping attempt still failed.

The error indicated incorrect password authentication.

Further investigation showed that the inventory still contained an SSH password variable for App Server 3.

The inventory was edited:

```bash
nano /home/thor/ansible/inventory
```

The App Server 3 entry was updated to:

```ini
stapp03 ansible_user=banner ansible_connection=ssh ansible_ssh_private_key_file=/home/thor/.ssh/id_ed25519
```

### Explanation of Configuration Parameters

- `ansible_user=banner`: Specifies the remote SSH account.
- `ansible_connection=ssh`: Explicitly selects SSH as the connection method.
- `ansible_ssh_private_key_file`: Specifies the private key Ansible must use for authentication.

The previous `ansible_ssh_pass` setting was removed from the App Server 3 entry to prevent password-based authentication from interfering with key-based authentication.

## 8. Final Ansible Connectivity Test

After updating the inventory, the final connectivity test was executed:

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping
```

### Successful Output

```text
stapp03 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

### Verification Results

| Verification | Result |
|---|---|
| SSH key generation | Successful |
| Public key deployment | Successful |
| Passwordless SSH login | Successful |
| Inventory configuration | Successful |
| Ansible connectivity | Successful |
| Python interpreter discovery | Successful |
| Ansible ping response | pong |

## 9. Key Technical Learnings

1. **SSH Key Generation:** Learned how to generate ED25519 SSH key pairs for secure authentication.
2. **Public Key Deployment:** Used `ssh-copy-id` to install a controller's public key on a managed node.
3. **Known Hosts Management:** Understood SSH host fingerprint verification and how to register remote host fingerprints.
4. **Ansible Inventory Configuration:** Learned how to configure remote usernames, connection types and private key paths.
5. **Authentication Troubleshooting:** Identified how an existing `ansible_ssh_pass` variable can interfere with SSH key authentication.
6. **Ansible Ad-hoc Commands:** Used the Ansible ping module to validate connectivity between the controller and managed node.

## 10. Timeline and Next Steps

### Activities Completed

- Inspected the existing inventory.
- Identified the SSH host-key verification problem.
- Registered App Server 3's SSH fingerprint.
- Generated an ED25519 SSH key pair.
- Deployed the public key to App Server 3.
- Verified passwordless SSH login.
- Updated the Ansible inventory to use key-based authentication.
- Successfully executed the Ansible ping module.

### Next Steps

- Continue practising Ansible inventory management.
- Configure passwordless authentication for additional managed nodes where required.
- Explore Ansible playbooks, privilege escalation and remote configuration management.

## 11. Day Status

**COMPLETED**

Successfully established passwordless SSH authentication from the Jump Host (`thor`) to App Server 3 (`banner`) and verified connectivity using Ansible's ping module.

## 12. Personal Reflection

Today's exercise demonstrated that successful Ansible automation depends heavily on correctly configured SSH authentication.

One important lesson was that establishing passwordless SSH manually does not automatically guarantee that Ansible will use the same authentication method. The inventory must also be configured correctly.

Troubleshooting the interaction between SSH passwords, host-key verification and private-key authentication provided practical experience with Ansible's connection management.

This is an important foundation for automating infrastructure configuration and managing multiple Linux servers efficiently.
