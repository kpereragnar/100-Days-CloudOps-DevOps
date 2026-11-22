---

# CloudOps / DevOps Journal

## Day 70 — 21 November 2026

**Challenges:** Jenkins CI/CD, Terraform L2, & Codomax Internship

> **Context:** A day of expansion and milestones. Configured the Jenkins server with required plugins, successfully attached a custom IAM policy to an IAM role in Terraform, and officially wrapped up the Codomax AWS Cloud & DevOps internship.

---

## 1. Jenkins CI/CD — Install Plugins

**Task:** Install the required plugins on the Jenkins server to support the CI/CD pipeline.

**What I Did:**
Navigated to the Jenkins UI and installed the necessary plugins through the Plugin Manager.
1.  Logged into the Jenkins dashboard (`http://jenkins:8080`).
2.  Went to **Manage Jenkins** → **Plugins** → **Available plugins**.
3.  Searched for and selected the required plugins (e.g., Git, Pipeline, Blue Ocean, or specific task dependencies).
4.  Clicked **Install without restart** (or **Download now and install after restart** if core plugins were updated).
5.  Waited for the installation to complete and verified the new plugins were listed under the **Installed plugins** tab.

### Key Learning
**Jenkins is a plugin-driven system.** The core Jenkins installation is just an orchestration engine; it doesn't know how to talk to Git, build Docker images, or send Slack messages until you install the plugins that add those capabilities. 

**Install vs. Restart:** Most plugins can be installed dynamically without a restart, but if the plugin updates core dependencies, a restart is required. Always check the "Restart" checkbox if prompted, otherwise the plugin won't function correctly.

---

## 2. Terraform L2 — Attach IAM Policy to IAM Role

**Task:** Attach an existing or newly created IAM policy to an IAM role using Terraform.

**What I Did:**
Wrote the Terraform configuration using the `aws_iam_role_policy_attachment` resource to bind the policy to the role.

```hcl
resource "aws_iam_policy" "policy" {
  name   = "datacenter-policy"
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "s3:GetObject"
      Resource = "*"
    }]
  })
}

resource "aws_iam_role" "role" {
  name = "datacenter-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

# The crucial attachment resource
resource "aws_iam_role_policy_attachment" "attach" {
  role       = aws_iam_role.role.name
  policy_arn = aws_iam_policy.policy.arn
}
```

### Key Learning
**Attachment is a resource, not an argument.** In some infrastructure tools, you attach a policy by adding it as a list inside the role block. In Terraform's AWS provider, you use a **separate resource** (`aws_iam_role_policy_attachment`).

**Why separate?** Because it keeps the resources modular. You can define the policy in one file and the role in another, and the attachment glues them together. It also means one policy can be attached to multiple roles without duplicating the policy JSON.

**The dependency chain:** Terraform knows to create the role and the policy first, and only *then* create the attachment, because the attachment references `.name` and `.arn` from the other two resources.

---

## 3. 🏆 Milestone: Codomax AWS Cloud & DevOps Internship Completed

**Task:** Finalize and submit the required deliverables for the Codomax Digital Solutions internship.

**What I Did:**
Officially completed the internship program. Over the past months, I worked through the core AWS and DevOps modules, applying Infrastructure as Code (Terraform) and CLI automation to real-world scenarios.

**Modules Completed:**
*   **Module 01:** Cloud Fundamentals (AWS Global Infrastructure, IAM basics).
*   **Module 03:** Amazon S3 (Static website hosting, bucket policies, versioning, lifecycle rules).
*   **Module 04:** Networking & RDS (VPCs, subnets, route tables, security groups, database provisioning).
*   **Module 05:** Serverless (AWS Lambda, API Gateway, event-driven architecture).

**Key Deliverables:**
*   Deployed a fully functional static portfolio website on S3 using Terraform.
*   Built and tested a serverless API using Lambda and API Gateway.
*   Automated infrastructure provisioning using Terraform (`variables.tf`, `outputs.tf`, and `terraform.tfvars`).

### Key Learning
**Academic knowledge becomes real engineering through deployment.** Before this internship, AWS services were concepts. Now, I understand the pain of IAM role propagation delays, the frustration of `AccessDenied` errors, and the satisfaction of seeing a `terraform apply` successfully provision 15 resources from scratch. 

This internship solidified my ability to read documentation, debug cloud infrastructure, and write clean, modular Terraform code.

---

## Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| **100 Days Cloud (AWS)** | Nov 3 | ✅ Certified |
| **K8 L1 & L2** | Nov 6 – Nov 19 | ✅ Completed |
| **Codomax Internship** | Nov 21 | ✅ **Completed** |
| **Terraform L2** | Nov 14 – Present | 🟢 In Progress |
| **Acumen / Springer Capital Internship** | Nov 23 | Starts in 2 days |

---

## Key Takeaways
- 🐧 **Jenkins plugins add the actual functionality** (Git, Docker, Pipeline). Install them before building the pipeline.
- 🐧 **Plugin installation may require a restart** if it affects core Jenkins components.
- 🔧 **Attaching a policy to a role requires `aws_iam_role_policy_attachment`.** It's a separate resource, not an inline argument.
- 🏆 **Codomax Internship is complete.** Delivered S3, Lambda, RDS, and Networking modules fully provisioned via Terraform.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins Plugins | 🟢 Completed |
| Terraform L2 — IAM Attachment | 🟢 Completed |
| Codomax Internship | 🏆 **Completed** |

**Overall: 🟢 Day 70/100 — Completed · Codomax Internship Closed**

> **Realization:** Today bridged three different layers of the stack. I added Jenkins plugins (CI/CD layer), attached an IAM policy (Cloud Security layer), and closed out the Codomax internship (Career/Portfolio layer). 
> 
> The internship was the first real test of everything I've been learning in the 100 Days challenge. I wasn't just doing KodeKloud labs anymore; I was building deliverables that required understanding the *why* behind the commands. And now, with Codomax done and Acumen/Springer starting in just two days, the transition from "learning in a lab" to "delivering in an internship" is complete. The training wheels are off, and the real work is beginning.
