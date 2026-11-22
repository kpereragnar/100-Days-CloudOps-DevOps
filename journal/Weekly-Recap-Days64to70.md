---

# 📊 Weekly Recap — Days 64–70

[![Week](https://img.shields.io/badge/week-10-blue)](#)
[![Days](https://img.shields.io/badge/days-64--70-green)](#)
[![Status](https://img.shields.io/badge/status-completed-brightgreen)](#)
[![Track](https://img.shields.io/badge/track-CloudOps%20%2F%20DevOps-purple)](#)

## 🗓️ Week 10: Days 64–70

> **The Independence Sprint & Codomax Completion.** This week marked the official transition from guided learning to independent engineering. I completed multiple Jenkins and Terraform tasks entirely without walkthroughs, navigated complex data migrations, debunked mock AWS quirks, and officially closed out the Codomax internship.

Covered: **K8 Secrets/ConfigMaps, Multi-Tier Apps, Terraform State/Provisioners, S3 Migrations, SNS/SQS Messaging, Jenkins CI, and Host OS Optimization.**

> 🔑 **Theme of the week:** *The tool doesn't care about your intent.* A 63-character hash is invalid. `aws_s3_object_copy` silently drops special characters. LocalStack ignores tags. If it doesn't match the exact spec, it fails.

---

## 📅 Daily Summary

| Day | 100 Days DevOps / K8 Track | Terraform L2 & Internships |
|---|---|---|
| **64** | Iron Gallery App (NodePort + ClusterIP wiring) | Kinesis + CloudWatch (defeated by LocalStack tag drift) |
| **65** | Python App Troubleshooting (`targetPort` mismatch) | S3 Bucket Migration (`s3 sync` via `local-exec`) |
| **66** | Redis Deployment with ConfigMap (`maxmemory`) | S3 Bucket with `prevent_destroy` lifecycle |
| **67** | — | **EC2 + S3 + IAM** (`data.tf`, instance profiles) |
| **68** | Guestbook 3-Tier App (Exact SHA256 hash) | S3 Lifecycle Rules & Versioning |
| **69** | — | **Solo Win:** Jenkins Install & SNS/SQS |
| **70** | — | Jenkins Plugins, IAM Attach, **Codomax Internship Complete** |

---

## 🎯 Three Big Themes

### 1. Terraform State and Provisioners
We learned that Terraform has strict rules about state and syntax. Whether it was stripping `tags` to stop LocalStack drift (Day 64), correcting `prevent_destroy` to live inside a `lifecycle` block (Day 66), or writing a `local-exec` provisioner (Day 70), the code had to match the provider's exact schema. We also saw that for bulk data (S3 migration), `null_resource` running `aws s3 sync` is far more reliable than trying to loop Terraform resources.

### 2. K8 Exactness: Labels, Ports, and Hashes
Kubernetes troubleshooting this week was all about precision. The Iron Gallery failed if labels didn't match. The Python app failed because `targetPort: 8080` didn't match the Flask app's actual port `5000`. The Guestbook app failed because a SHA256 hash was mangled during copy-paste. **K8 is a system of exact strings.**

### 3. Independence Achieved
Days 69 and 70 were the turning point. You installed Jenkins, configured the admin user, and wrote a complete Terraform SNS/SQS stack entirely from memory. No guides, no hand-holding. Just reading the prompt and building the solution.

---

## 🔥 Hardest Moments

**The Guestbook SHA256 (Day 68).** The task required an exact `@sha256:a908...` image. The copy-paste was truncated to 63 characters, resulting in `InvalidImageName`. I tried to cheat with `:v5`, which made the pod run but failed the grader. The fix was verifying the exact character count and applying the precise 64-character digest.

**The S3 Migration (Day 65).** Pure Terraform (`aws_s3_object_copy`) failed to migrate all files because of URL-encoding issues with spaces and special characters. The fix was admitting that the AWS CLI (`aws s3 sync`) is the correct tool for bulk data, orchestrated via a `local-exec` provisioner.

**The Kinesis LocalStack Drift (Day 64).** The Kinesis stream deployed successfully, but the grader failed because `terraform plan` showed pending changes. The culprit? LocalStack (mock AWS) doesn't persist `tags`. Removing the tags made the plan clean and passed the grader.

**Disk Thrashing (Day 65).** Unrelated to the cloud, but critical. The host laptop froze because 3 paused VMs and 1 running Kali VM overcommitted the 16GB of RAM, causing 100% disk I/O wait. Fixing the VM allocations saved the laptop.

---

## 🧠 Skills Sharpened

| Area | Growth |
|---|---|
| **Kubernetes** | ConfigMaps, Secrets, Multi-tier deployments, troubleshooting `InvalidImageName` |
| **Terraform** | Provisioners (`local-exec`), `prevent_destroy`, `data` sources, IAM attachment |
| **AWS IAM** | Role-to-Policy attachment, EC2 Instance Profiles |
| **AWS Messaging** | SNS to SQS subscription (with Queue Policies) |
| **AWS Storage** | S3 Migrations, Lifecycle Rules, Versioning |
| **CI/CD** | Jenkins Plugin Management & Matrix Authorization |
| **Host OS** | VM RAM management, Pagefile thrashing, I/O Wait diagnosis |

---

## 🏅 Certifications & Milestones

| Badge / Project | Status |
|---|---|
| ☁️ 100 Days of Cloud (AWS) | 100% ✅ |
| ☸️ Kubernetes L1 | 99% ✅ |
| ☸️ Kubernetes L2 | Completed ✅ |
| 🏢 **Codomax AWS Cloud & DevOps Internship** | **Completed ✅** |

---

## 🎓 Five Lessons That Stuck

1. **Mock environments have quirks.** LocalStack doesn't persist tags. If the grader says "pending changes," strip the optional metadata (`tags`, `descriptions`) until `terraform plan` says `No changes`.
2. **`InvalidImageName` vs `ImagePullBackOff`.** `Invalid` means the string is malformed (e.g., a 63-char hash). `PullBackOff` means the string is valid but the image doesn't exist. Read the K8 status literally.
3. **CLI > Terraform for bulk data.** `aws_s3_object_copy` fails silently on edge cases. Use `null_resource` + `aws s3 sync` for migrations.
4. **Flask defaults to port 5000.** Don't assume `targetPort` is 8080 or 80 just because the service port is.
5. **You don't need to memorize the arguments.** You need to memorize the *shape* of the resource and run `terraform validate` to let the tool tell you what's missing.

---

## 📊 Week in Numbers

| Metric | Count |
|---|---|
| Days completed | 7 |
| K8 Apps Deployed | 3 (Iron Gallery, Guestbook, Redis) |
| Terraform Tasks | 6 |
| Internships Completed | 1 (Codomax) |
| `terraform plan` battles | 4 (Kinesis, IAM, S3, Lifecycle) |
| VMs powered off to save laptop | 3 |

---

## 🎯 Focus for Next Week (Days 71–77)

*   🏢 **Acumen Strategy (Springer Capital) Internship Begins:** Starts Nov 23. Time to apply the CI/CD and security skills.
*   🔧 **Terraform L2 Final Push:** Wrapping up the remaining tasks.
*   ☸️ **100 Days DevOps:** Continuing the final stretch.
*   📝 **Portfolio Update:** Adding the Codomax S3/Lambda projects and K8 Guestbook app to the GitHub README.

---

## 💡 Week 10 Major Realisation

> **The training wheels are officially off.**
> 
> This week, the prompts didn't change, but my reaction to them did. On Day 69, when asked to build an SNS/SQS messaging system, I didn't open a guide. I opened `main.tf`, typed out the resources, added the queue policy (because I remembered the IAM trust policy lesson), and ran `terraform apply`. 
> 
> The failures this week were no longer "I don't know how to do this." They were "I missed a character in a string" or "I forgot the exact syntax for a lifecycle block." That is a massive shift. **A junior engineer struggles to write the code; an intermediate engineer struggles to debug the exactness of the code.** 
> 
> I am no longer learning *what* the tools do. I am learning how to make them do exactly what I want, under the specific constraints of the environment. That is the difference between a student and an operator.

---

<div align="center">

## ✅ Overall: 🟢 Week 10 — Days 64–70 Completed

**Codomax Internship Closed · K8 L1 & L2 Completed · Terraform L2 in Progress · Acumen Internship Begins**

</div>
