
# CloudOps / DevOps Journal

## Day 71 — 22 November 2026

**Challenges:** Jenkins CI/CD & Terraform L2

> **Context:** A day of applied independence. Successfully configured Jenkins user permissions entirely from memory using knowledge from the L1 track, and implemented a Terraform `local-exec` provisioner to log resource creation.

---

## 1. Jenkins — Project-Based Matrix Authorization

**Task:** Configure user access for the development team. Create a user `anita`, assign overall read permission, remove Anonymous permissions, and grant read-only access to an existing job while keeping Administer rights for the `admin` user.

**What I Did:**
I completed this entirely on my own without needing a walkthrough, relying directly on the muscle memory built during the Jenkins L1 track.
1.  Logged in as `admin`.
2.  Created the user `anita` with the provided password and full name.
3.  Navigated to **Manage Jenkins** → **Security**.
4.  Selected **Project-based Matrix Authorization Strategy**.
5.  Removed all checkboxes under the **Anonymous** user (deny by default).
6.  Granted **Overall/Read** and **Job/Read** to `anita`.
7.  Ensured the `admin` user retained **Overall/Administer** (the highest privilege).
8.  Saved and verified by logging in as `anita` in an incognito window to confirm she could see the job but not edit it.

### Key Learning
**GUI tasks are just RBAC (Role-Based Access Control) in disguise.** When you break down the Jenkins Matrix strategy, it's identical to AWS IAM policies: a Principal (User), a Resource (Job/System), and an Action (Read/Administer). 

**Deny by default.** Unchecking the "Anonymous" permissions before granting `anita` her specific rights ensures that unauthenticated users cannot see anything on the server. This is the principle of least privilege applied perfectly.

---

## 2. Terraform L2 — IAM User with `local-exec` Provisioner

**Task:** Create an IAM user (`iamuser_anita`) and use a `local-exec` provisioner to log a confirmation message to `KKE_user_created.log`.

**What I Did:**
My initial attempt was 7/10. I created the variables, tfvars, output, and the IAM user resource perfectly. However, I completely forgot the provisioner block—the core requirement of the task!

**The Fix:**
Added the `local-exec` block inside the `aws_iam_user` resource.

```hcl
resource "aws_iam_user" "new_user" {
  name = var.KKE_USER_NAME

  provisioner "local-exec" {
    command = "echo 'KKE ${self.name} has been created successfully!' > ${path.module}/KKE_user_created.log"
  }
}
```

### Key Learning
**Provisioners live *inside* the resource.** They are not standalone resources. The `local-exec` provisioner runs a shell command on the machine running Terraform exactly once, immediately after the resource is created.

**`${self.name}` is dynamic.** Because the provisioner is attached to the `aws_iam_user`, `self` refers to that specific user. `self.name` resolves to `iamuser_anita`. 

**`${path.module}` prevents hardcoding.** Instead of writing `/home/bob/terraform/KKE_user_created.log`, using `${path.module}` ensures the log drops in the correct working directory regardless of where the code is executed.

---

## Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| **100 Days Cloud (AWS)** | Nov 3 | ✅ Certified |
| **K8 L1 & L2** | Nov 6 – Nov 19 | ✅ Completed |
| **Codomax Internship** | Nov 21 | ✅ Completed |
| **Terraform L2** | Nov 14 – Present | 🟢 In Progress |
| **Acumen Internship** | Nov 23 | **Starts Tomorrow** |

---

## Key Takeaways
- 🐧 **Jenkins Matrix Auth = RBAC.** Grant least privilege, deny anonymous by default, and keep Administer rights locked to the admin user.
- 🐧 **Rely on your foundation.** The Jenkins task took 10 minutes because the L1 track had already drilled the UI layout into my brain.
- 🔧 **Provisioners run at creation time.** They execute once after the resource is built.
- 🔧 **Use `self` inside a provisioner** to reference the resource's attributes dynamically.
- 🔧 **Use `${path.module}`** to resolve paths relative to the working directory.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins User Access (Matrix Auth) | 🟢 Completed |
| Terraform L2 — `local-exec` Provisioner | 🟢 Completed |

**Overall: 🟢 Day 71/100 — Completed**

> **Realization:** Today felt like a turning point. For the Jenkins task, I didn't need to read the prompt twice; I just clicked through the UI because the L1 track had made it automatic. Even on the Terraform task, I got 90% of the code right from memory; I just forgot the specific syntax for the provisioner block. 
> 
> Tomorrow, the Acumen Strategy (Springer Capital) internship officially begins. This marks the transition from pure learning and lab simulation into a professional engineering environment. The last 71 days of K8, Terraform, and CI/CD practice have been building the exact toolkit I need. I'm ready for it.
