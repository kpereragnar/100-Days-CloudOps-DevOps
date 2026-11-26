---

# CloudOps / DevOps Journal

## Day 74 — 25 November 2026

**Challenges:** Jenkins CI/CD & Terraform L2

> **Context:** A heavy troubleshooting day in CI/CD. Overcame a major SSH authentication hurdle using the Jenkins SSH Agent, set up automated log shipping, and provisioned secure access to AWS Secrets Manager.

---

## 1. Jenkins CI — Automated Log Shipping (`copy-logs`)

**Task:** Create a parameterized Jenkins job to run every 7 minutes, copying Apache logs (`access_log`, `error_log`) from `stapp01` to `/usr/src/dba` on `ststor01`.

### The Struggle: The SSH Key & Plugin Wall
My first attempt failed with `Permission denied (publickey)`.
1. I initially tried to use `root`, which failed due to lab restrictions.
2. I switched to standard users (`tony` and `natasha`) but still got `Permission denied`. 
3. The real issue: **The SSH Agent plugin wasn't installed.** Jenkins had the private key stored in credentials, but without the plugin, it couldn't inject the key into the build environment.
4. I also had a quoting issue in my shell script where `&& sudo chmod` was running locally on the Jenkins server instead of remotely on the storage server.

### The Fix
1. Installed the **SSH Agent** plugin via the Jenkins Plugin Manager (and restarted Jenkins).
2. Added the SSH private key to Jenkins Credentials (`kodekloud-ssh`).
3. Configured the job's **Build Environment** to use the SSH Agent with that credential.
4. Corrected the shell script to wrap the remote commands in quotes:

```bash
# 1. Create the directory remotely (notice the quotes)
ssh -o StrictHostKeyChecking=no natasha@ststor01 "sudo mkdir -p /usr/src/dba && sudo chmod 777 /usr/src/dba"

# 2. Pipe the access log
ssh -o StrictHostKeyChecking=no tony@stapp01 "sudo cat /var/log/httpd/access_log" | ssh -o StrictHostKeyChecking=no natasha@ststor01 "sudo tee /usr/src/dba/access_log > /dev/null"

# 3. Pipe the error log
ssh -o StrictHostKeyChecking=no tony@stapp01 "sudo cat /var/log/httpd/error_log" | ssh -o StrictHostKeyChecking=no natasha@ststor01 "sudo tee /usr/src/dba/error_log > /dev/null"
```

### Key Learning
**The `ssh-agent` is mandatory for secure CI/CD.** Jenkins runs as a background service and cannot answer interactive password prompts. The SSH Agent plugin loads the private key into memory for the duration of the build, allowing `ssh` and `scp` to authenticate silently. 
**Quoting matters in shell scripts.** Without quotes around the entire SSH command, bash interprets the `&&` locally, running the second half of the command on the Jenkins server instead of the remote server.

---

## 2. Terraform L2 — AWS Secrets Manager & IAM

**Task:** Create a secret (`datacenter-app-secret`), an IAM role (`datacenter-app-role`), and an inline IAM policy (`datacenter-app-policy`) allowing EC2 to retrieve the secret.

**What I Did:**
Wrote the Terraform configuration. The tricky part was ensuring the correct resource type was used for the inline policy.

```hcl
# 1. Create the Secret Container
resource "aws_secretsmanager_secret" "app_secret" {
  name = var.KKE_SECRET_NAME
}

# 2. Store the Secret Value
resource "aws_secretsmanager_secret_version" "app_secret_version" {
  secret_id     = aws_secretsmanager_secret.app_secret.id
  secret_string = var.KKE_SECRET_VALUE
}

# 3. Create IAM Role
resource "aws_iam_role" "app_role" {
  name = var.KKE_ROLE_NAME
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Principal = { Service = "ec2.amazonaws.com" }, Action = "sts:AssumeRole" }]
  })
}

# 4. Create INLINE Policy (Attached directly to the role)
resource "aws_iam_role_policy" "app_policy" {
  name = var.KKE_POLICY_NAME
  role = aws_iam_role.app_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "secretsmanager:GetSecretValue"
      Resource = aws_secretsmanager_secret.app_secret.arn
    }]
  })
}
```

### Key Learning
**Inline policies use `aws_iam_role_policy`, not `aws_iam_policy`.** 
*   An **inline policy** is embedded directly into the role and is destroyed when the role is destroyed. 
*   A **managed policy** (`aws_iam_policy`) exists independently and requires an `aws_iam_role_policy_attachment` to link them.
*   The task explicitly asked for an *inline* policy, so `aws_iam_role_policy` was the correct resource. 

**Secrets Manager is a two-resource process.** `aws_secretsmanager_secret` only creates the vault. You must use `aws_secretsmanager_secret_version` to actually put the JSON string inside it.

---

## Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| **100 Days Cloud (AWS)** | Nov 3 | ✅ Certified |
| **K8 L1 & L2** | Nov 6 – Nov 19 | ✅ Completed |
| **Codomax Internship** | Nov 21 | ✅ Completed |
| **Acumen Internship** | Nov 23 | 🟢 In Progress |
| **Terraform L2** | Nov 14 – Present | 🟢 In Progress |

---

## Key Takeaways
- 🐧 **Install the SSH Agent plugin** for any Jenkins job that needs to SSH into a remote server.
- 🐧 **Quote your SSH commands** (`ssh user@host "cmd1 && cmd2"`) so the remote server executes the whole chain, not just the first command.
- 🔧 **Inline IAM policies** use the `aws_iam_role_policy` resource, not the standalone `aws_iam_policy`.
- 🔧 **Secrets Manager** requires both the Secret resource and the Secret Version resource to store data.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins `copy-logs` Job | 🟢 Completed |
| Terraform Secrets Manager & IAM | 🟢 Completed |

**Overall: 🟢 Day 74/100 — Completed**

> **Realization:** Today was all about *state and context*. In Jenkins, I had to realize that the context of the build (the SSH Agent) was missing, which is why the keys weren't working. In Terraform, I had to realize that the state of the secret is split across two resources (the secret and the secret version). 
> 
> The biggest lesson was the quoting bug in bash. It looked correct, but without quotes, the `&&` broke the context—it ran part of the command on the wrong server. In CI/CD, context is everything. You have to be explicit about *where* a command is running and *who* it is running as.
