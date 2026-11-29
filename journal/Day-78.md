# CloudOps / DevOps Journal

## Day 78 — 29 November 2026

**Challenges:** Jenkins CI/CD & Terraform L2

> **Context:** A day of true CI/CD automation and infrastructure abstraction. Built a Jenkins pipeline to deploy a static web app to a remote server, overcoming Java runtime mismatches, and provisioned a DynamoDB table using Terraform wrapping a CloudFormation stack.

---

## 1. Jenkins — Pipeline Deployment (`nautilus-webapp-job`)

**Task:** Create a single-stage pipeline named `nautilus-webapp-job` to deploy the `web_app` repository to `/var/www/html` on App Server 1 (`stapp01`). 

**The Struggle: The Java Version Mismatch (Again)**
When setting up the `stapp01` agent for user `sarah` with the remote root directory `/home/sarah/jenkins_agent`, the node immediately went offline. The log showed:
`UnsupportedClassVersionError: hudson/remoting/Launcher has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version ... only recognizes ... up to 55.0`

**The Fix:**
1. Installed Java 17 on `stapp01`: `ssh sarah@stapp01 "sudo yum install -y java-17-openjdk"`
2. Found the path: `/usr/lib/jvm/java-17-openjdk-17.0.8.0.7-1.el9_2.x86_64/bin/java`
3. Configured the Jenkins node's **Launch method (Advanced)** with the explicit **JavaPath**.
4. The agent came Online.

**The Pipeline Script:**
```groovy
pipeline {
    agent { label 'stapp01' }
    stages {
        stage('Deploy') {
            steps {
                script {
                    sh '''
                        rm -rf /tmp/web_app
                        git clone http://gitea:3000/sarah/web_app.git /tmp/web_app
                        
                        # Use -S to read password from stdin for sudo
                        echo 'Sarah_pass123' | sudo -S cp -r /tmp/web_app/* /var/www/html/
                        
                        rm -rf /tmp/web_app
                    '''
                }
            }
        }
    }
}
```

### Key Learning
**Agent Java versions must match the controller.** This is the second time this week this error appeared. Jenkins controllers on Java 17 cannot talk to agents running Java 11. 
**The `sudo -S` trick.** Because Jenkins runs non-interactively, commands requiring `sudo` will hang waiting for a password. Using `echo 'password' | sudo -S <command>` feeds the password via `stdin`.
**Deploying to the root.** By copying the contents of the repo (`/tmp/web_app/*`) directly into `/var/www/html/`, the website loads at the root URL without sub-directories.

---

## 2. Terraform L2 — CloudFormation Stack for DynamoDB

**Task:** Create a CloudFormation stack (`datacenter-dynamodb-stack`) that provisions a DynamoDB table (`datacenter-cf-dynamodb-table`). Use `locals.tf` for the template, and add a `lifecycle` block to ignore changes to parameters.

**What I Did:**
Used the `aws_cloudformation_stack` resource and referenced the provided `local.cf_template_body`.

```hcl
resource "aws_cloudformation_stack" "dynamodb_stack" {
  name          = "datacenter-dynamodb-stack"
  template_body = local.cf_template_body

  lifecycle {
    ignore_changes = [parameters]
  }
}
```

Inside `locals.tf`, the template interpolated the variable:
```hcl
locals {
  cf_template_body = <<EOF
Resources:
  MyDynamoDBTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: ${var.KKE_DYNAMODB_TABLE_NAME}
      # ... schema ...
EOF
}
```

### Key Learning
**`ignore_changes` prevents state drift.** If someone manually modifies the stack parameters in the AWS console, Terraform will ignore it and not try to revert the change on the next `apply`. This is critical for stacks managed by both Terraform and external processes.
**Locals can hold heredocs.** Embedding the entire CloudFormation YAML template inside a `local` variable keeps `main.tf` clean and readable.

---

## Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| **100 Days Cloud (AWS)** | Nov 3 | ✅ Certified |
| **K8 L1 & L2** | Nov 6 – Nov 19 | ✅ Completed |
| **Codomax Internship** | Nov 21 | ✅ Completed |
| **Acumen Internship** | Nov 23 | 🟢 In Progress |
| **Terraform L2** | Nov 14 – Nov 28 | ✅ Completed |

---

## Key Takeaways
- 🐧 **Jenkins agents require Java 17+.** Always set the explicit `JavaPath` if the default `java` is older.
- 🐧 **Use `echo 'pass' | sudo -S`** in Jenkins pipelines to handle interactive `sudo` prompts.
- 🐧 **Deploy to the root directory** by copying the contents (`*`), not the folder itself, to `/var/www/html`.
- 🔧 **`lifecycle { ignore_changes = [parameters] }`** stops Terraform from fighting manual changes to CloudFormation stacks.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins Pipeline Deployment | 🟢 Completed |
| Terraform CloudFormation Stack | 🟢 Completed |

**Overall: 🟢 Day 78/100 — Completed**

> **Realization:** Today was about removing friction. In Jenkins, the friction was the Java version and the interactive `sudo` prompt. In Terraform, the friction was Terraform constantly trying to update a stack that was already correct. 
> 
> The Jenkins pipeline was a milestone—this was the first time I built a pipeline that actually *deployed* an application to a live web server. Seeing the App button load the website after the build succeeded made the whole CI/CD concept click. It's not just about running tests; it's about taking code from a repository and making it live on a server without a human touching the server. The `git clone` → `sudo cp` sequence is the simplest form of Continuous Deployment.
