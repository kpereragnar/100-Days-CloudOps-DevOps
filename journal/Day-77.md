---

# CloudOps / DevOps Journal

## Day 77 — 28 November 2026

**Challenges:** Jenkins CI/CD & Terraform L2

> **Context:** A day of permissions and infrastructure bridging. Configured fine-grained, per-job access for two developers in Jenkins, and completed the Terraform L2 track by using Terraform to provision a CloudFormation stack that creates an SNS topic.

---

## 1. Jenkins — Grant Per-Job Permissions (Sam & Rohan)

**Task:** Grant `sam` (build, configure, read) and `rohan` (build, cancel, configure, read, update, tag) access to the existing `Packages` job using Project-based Matrix Authorization with **Inherit permissions from parent ACL**.

**What I Did:**
1. Ensured the **Matrix Authorization Strategy** plugin was installed and updated.
2. In **Manage Jenkins → Security**, selected **Project-based Matrix Authorization Strategy** and set the inheritance strategy to **Inherit permissions from parent ACL**.
3. Added `admin` with **Overall/Administer** to avoid lockout.
4. On the `Packages` job → **Configure**, checked **Enable project-based security**, added `sam` and `rohan`, and ticked their specific permissions.
5. Verified by logging in as each user in an incognito window.

### Key Learning
**Inheritance strategy is not cosmetic.** If it is not set to "Inherit permissions from parent ACL," job-level permissions do not cascade correctly. The option only appears after enabling **Project-based Matrix Authorization** at the global level; it is not visible on the job config page until then. If the option is missing entirely, the plugin version is too old and needs an update.
**Least privilege at the job level.** `sam` gets only what is needed to build and edit the job. `rohan` gets a broader set (including cancel and tag) but still scoped to this single job. This is the same principle as IAM policies.

---

## 2. Terraform L2 — CloudFormation Stack for SNS Topic

**Task:** Use Terraform to create a CloudFormation stack that provisions an SNS topic. The stack should create a topic named `datacenter-sns-topic` (or the name required by the lab), and outputs should expose the stack name and the SNS topic ARN.

**What I Did:**
Used the `aws_cloudformation_stack` resource, embedding a minimal CloudFormation template as a heredoc. The template defines the SNS topic, and Terraform outputs the stack name and the topic ARN from the stack outputs.

```hcl
resource "aws_cloudformation_stack" "sns_stack" {
  name = "datacenter-sns-stack"

  template_body = <<STACK
Resources:
  DatacenterSNSTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: datacenter-sns-topic
Outputs:
  SNSTopicArn:
    Value: !Ref DatacenterSNSTopic
STACK

  tags = {
    Name = "datacenter-sns-stack"
  }
}

output "kke_stack_name" {
  value = aws_cloudformation_stack.sns_stack.name
}

output "kke_sns_topic_arn" {
  value = aws_cloudformation_stack.sns_stack.outputs["SNSTopicArn"]
}
```

### Key Learning
**Terraform can act as a wrapper for CloudFormation.** The `aws_cloudformation_stack` resource lets Terraform manage the stack lifecycle, while CloudFormation manages the individual resources inside it. This is useful when a resource type is only available in CloudFormation, or when an organisation has existing CloudFormation templates.
**Stack outputs are the bridge.** Terraform reads the CloudFormation stack's `Outputs` section via `aws_cloudformation_stack.sns_stack.outputs["KeyName"]`. Without a matching output in the template, Terraform cannot retrieve the created resource's attributes.

---

## Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| **100 Days Cloud (AWS)** | Nov 3 | ✅ Certified |
| **K8 L1 & L2** | Nov 6 – Nov 19 | ✅ Completed |
| **Codomax Internship** | Nov 21 | ✅ Completed |
| **Acumen Internship** | Nov 23 | 🟢 In Progress |
| **Terraform L2** | Nov 14 – Nov 28 | ✅ **Completed** |

---

## Key Takeaways
- 🐧 **Inheritance strategy must be "Inherit permissions from parent ACL"** for project-based matrix auth to work on a job.
- 🐧 **Project-based security is enabled per job** by checking the box in the job configuration.
- 🔧 **`aws_cloudformation_stack`** wraps a CloudFormation template inside a Terraform resource.
- 🔧 **CloudFormation `Outputs`** must be defined in the template to expose values (like an SNS ARN) to Terraform.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins Per-Job Permissions | 🟢 Completed |
| Terraform CloudFormation SNS Stack | 🟢 Completed |

**Overall: 🟢 Day 77/100 — Completed · Terraform L2 Track Finished**

> **Realization:** Today bridged two layers of abstraction. In Jenkins, I moved from "global access" to "per-job access"—the same shift from broad to narrow permissions that IAM policies represent. In Terraform, I moved from "Terraform manages the resource" to "Terraform manages a stack that manages the resource"—a wrapper around a wrapper. Both tasks were about **controlling the scope**: who can do what, and where the real source of truth lives. And with the CloudFormation task done, Terraform L2 is officially complete. The next milestone is the Acumen internship and the final stretch of 100 Days.
