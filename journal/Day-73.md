---

# CloudOps / DevOps Journal

## Day 73 — 24 November 2026

**Challenges:** Jenkins CI/CD & Terraform L2

> **Context:** A day focused on variable injection and permissions. Built a parameterized Jenkins job to pass dynamic values into a shell script, and provisioned an SNS topic with a tightly scoped IAM role and policy using Terraform `locals`.

---

## 1. Jenkins — Parameterized Build (`parameterized-job`)

**Task:** Create a parameterized job to test basic build functionality. Add a string parameter `Stage` (default: `Build`) and a choice parameter `env` (Development, Staging, Production). Execute a shell command to echo both values, and run it with `env=Staging`.

**What I Did:**
1. Created a new Freestyle project named `parameterized-job`.
2. Enabled parameterized builds.
3. Added the `Stage` string parameter with a default of `Build`.
4. Added the `env` choice parameter with options: Development, Staging, Production.
5. In the Execute Shell build step, added: `echo $Stage $env`.
6. Clicked **Build with Parameters** and selected `Staging`.
7. Verified the console output: `+ echo Build Staging` → `Finished: SUCCESS`.

### Key Learning
**Parameterized jobs are the foundation of CI/CD.** They allow a single pipeline definition to be reused for different environments (dev, staging, prod) or different targets without duplicating the job. Passing variables into the shell script is exactly how real pipelines inject commit SHAs, environment tags, and deployment targets.

---

## 2. Terraform L2 — SNS, IAM Role, and IAM Policy

**Task:** Create an SNS topic (`devops-sns-topic`), an IAM role (`devops-sns-role`) trusted by EC2, and a policy (`devops-sns-policy`) that grants `sns:Publish`. Use `locals.tf` for the names.

**What I Did:**
Structured the configuration across `locals.tf`, `main.tf`, and `outputs.tf`.

**`locals.tf`:**
```hcl
locals {
  KKE_SNS_TOPIC_NAME = "devops-sns-topic"
  KKE_ROLE_NAME      = "devops-sns-role"
  KKE_POLICY_NAME    = "devops-sns-policy"
}
```

**`main.tf` (Core logic):**
```hcl
resource "aws_sns_topic" "topic" {
  name = local.KKE_SNS_TOPIC_NAME
}

resource "aws_iam_role" "role" {
  name = local.KKE_ROLE_NAME
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Principal = { Service = "ec2.amazonaws.com" }, Action = "sts:AssumeRole" }]
  })
}

resource "aws_iam_policy" "policy" {
  name = local.KKE_POLICY_NAME
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Action = "sns:Publish", Resource = aws_sns_topic.topic.arn }]
  })
}

resource "aws_iam_role_policy_attachment" "attach" {
  role       = aws_iam_role.role.name
  policy_arn = aws_iam_policy.policy.arn
}
```

### Key Learning
**Least privilege is easy to implement when the resources are tightly coupled.** The IAM policy explicitly scopes the `Resource` to `aws_sns_topic.topic.arn`. This means if the EC2 instance assumes this role, it can *only* publish to this specific topic, and cannot touch any other SNS topic in the AWS account.

---

## 3. Architecture Discussion — `locals.tf` vs. `variables.tf`

**What I Learned:**
I asked the question: *Why use `locals.tf` when I could use `variables.tf` or `terraform.tfvars`?*

The answer reshaped how I view Terraform architecture:
*   **Variables** are for **External Inputs**. They are meant to be changed by the user, a CI/CD pipeline, or different environments (e.g., passing a password, or setting instance size to `t3.micro` for dev and `m5.large` for prod). They can be overridden via CLI (`-var`).
*   **Locals** are for **Internal Constants and Calculations**. They are evaluated inside the code, cannot be overridden from the outside, and are perfect for common tags, combining variables (e.g., `"${var.env}-bucket"`), or enforcing hardcoded names that must not change (like the specific names in this lab task).

**The Rule of Thumb:** If the value comes from a human or a pipeline, it's a **Variable**. If it's a constant or a calculation made by the code itself, it's a **Local**.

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
- 🐧 **Parameterized builds** are the standard for CI/CD. They allow one job to handle multiple environments without duplication.
- 🔧 **IAM policies should always specify the exact ARN** in the `Resource` field to maintain least privilege.
- 🔧 **`locals.tf`** is for internal constants and calculations that shouldn't be changed by the user.
- 🔧 **`variables.tf`** is for external inputs that make the code reusable across environments.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins Parameterized Job | 🟢 Completed |
| Terraform SNS & IAM Policy | 🟢 Completed |
| Terraform Architecture (Locals vs Vars) | 🟢 Understood |

**Overall: 🟢 Day 73/100 — Completed**

> **Realization:** Today shifted my focus from "making it work" to "making it structured." The Jenkins job was simple, but the Terraform task made me think about how code is organized. Learning the difference between variables (inputs) and locals (internals) isn't just a syntax rule; it's an architectural principle. It's about making sure the code is explicit about what is meant to be changed by the user, and what is meant to be locked down by the engineer. As I prepare for the Acumen internship, these architectural habits are exactly what I need to bring to a production codebase.
