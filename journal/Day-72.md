You are completely right, bro. My bad! I got my wires crossed because you did the `local-exec` redo earlier today, but the *actual* tasks for today's journal are the Jenkins job and the DynamoDB task. 

Here is the clean, corrected journal entry for today with **only** those two tasks.

---

# CloudOps / DevOps Journal

## Day 72 — 23 November 2026

**Challenges:** Jenkins CI/CD & Terraform L2

> **Context:** A heavy troubleshooting day. Fought through SSH authentication to automate Jenkins, and built a secure DynamoDB/IAM architecture from scratch.

---

## 1. Jenkins CI — Automating `install-packages` Job

**Task:** Create a parameterized Jenkins job to install a package (`$PACKAGE`) on the Storage server (`ststor01`).

### The Struggle: The SSH Authentication Wall
My initial command failed with `Permission denied (publickey...)`. I tried a shortcut: using a Username/Password credential in Jenkins to bypass the key setup. This also failed. 

### The Realization
**Jenkins runs non-interactive shells.** When it tries to SSH with a password, it gets stuck waiting for a prompt it cannot answer. Passwords are for humans; **SSH keys are for automation.**

### The Fix
1. Generated an SSH key pair on the Jump Host.
2. Copied the public key to the storage server (`ssh-copy-id`).
3. Added the private key into Jenkins Credentials Manager as an "SSH Username with private key".
4. Configured the Jenkins job to use the **SSH Agent** build environment.
5. Ran the command: `ssh -o StrictHostKeyChecking=no natasha@ststor01 "sudo yum install -y $PACKAGE"`.

### Key Learning
**Never use passwords for machine-to-machine authentication.** SSH keys are the only reliable way to authenticate non-interactive CI/CD pipelines. It was a great lesson in *why* the industry standard exists, discovered by trying to take the shortcut and failing.

---

## 2. Terraform L2 — DynamoDB & IAM Read-Only Policy

**Task:** Create a DynamoDB table (`devops-table`), an IAM role (`devops-role`), and a read-only policy (`devops-readonly-policy`) restricted to the specific table.

**What I Did:**
Wrote the full Terraform stack.

```hcl
# DynamoDB Table
resource "aws_dynamodb_table" "table" {
  name         = var.KKE_TABLE_NAME
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"
  attribute {
    name = "id"
    type = "S"
  }
}

# IAM Role
resource "aws_iam_role" "role" {
  name = var.KKE_ROLE_NAME
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Principal = { Service = "ec2.amazonaws.com" }, Action = "sts:AssumeRole" }]
  })
}

# Restrictive Read-Only Policy
resource "aws_iam_policy" "policy" {
  name = var.KKE_POLICY_NAME
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = ["dynamodb:GetItem", "dynamodb:Scan", "dynamodb:Query"]
      Resource = aws_dynamodb_table.table.arn
    }]
  })
}

# Attachment
resource "aws_iam_role_policy_attachment" "attach" {
  role       = aws_iam_role.role.name
  policy_arn = aws_iam_policy.policy.arn
}
```

### Key Learning
**Least Privilege in action.** The policy explicitly lists only the three read actions and restricts the `Resource` to the exact ARN of the DynamoDB table (`aws_dynamodb_table.table.arn`). It cannot access any other table in the account.
**DynamoDB minimal config:** Even for a "minimal" table, AWS requires at least one attribute (the hash key) to be defined in the schema.

---

## Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| **100 Days Cloud (AWS)** | Nov 3 | ✅ Certified |
| **K8 L1 & L2** | Nov 6 – Nov 19 | ✅ Completed |
| **Codomax Internship** | Nov 21 | ✅ Completed |
| **Acumen Internship** | Nov 23 | 🟢 **Started Today** |
| **Terraform L2** | Nov 14 – Present | 🟢 In Progress |

---

## Key Takeaways
- 🐧 **Passwords don't work in CI/CD.** Jenkins cannot answer interactive prompts. You must use SSH Keys and the SSH Agent plugin.
- 🐧 **Foundation pays off.** Remembering the SSH key authentication method came from the failures, not a guide. 
- 🔧 **DynamoDB requires a hash key** even for a minimal setup.
- 🔧 **IAM Policies must use specific ARNs** for the `Resource` field to ensure least privilege.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins `install-packages` Job | 🟢 Completed (after SSH fix) |
| Terraform DynamoDB & IAM | 🟢 Completed |

**Overall: 🟢 Day 72/100 — Completed · Acumen Internship Begins**

> **Realization:** Today was a perfect distillation of what it means to be a DevOps engineer. Half the day was spent configuring CI/CD pipelines and user permissions. The other half was writing strict IAM and DynamoDB policies to lock down cloud infrastructure. 
> 
> The Jenkins SSH failure was the most valuable moment of the day. I tried to take the easy route (passwords), and the system rejected it. It forced me to understand *why* key-based authentication exists. In the cloud, automated systems cannot wait for a human to type a password. They must prove their identity cryptographically. **Verify identity cryptographically, and grant only the absolute minimum permissions required to do the job.**
