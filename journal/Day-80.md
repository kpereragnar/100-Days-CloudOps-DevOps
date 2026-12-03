# CloudOps / DevOps Journal

## Day 80 — 3 December 2026

**Challenges:** Jenkins CI/CD, Gitea Webhooks & Continuous Deployment

> **Context:** A challenging two-day period of troubleshooting Jenkins automation. Started the task on December 2, but repeated failed attempts and debugging pushed its completion into December 3. The objective was to build a fully automated deployment workflow where every push to a Gitea repository's `master` branch automatically triggers Jenkins and deploys the entire application to a remote Apache web server.

---

## 1. Jenkins — Gitea Push-Triggered Automatic Deployment (`nautilus-app-deployment`)

**Task:** Configure a Jenkins Freestyle job named `nautilus-app-deployment` to automatically deploy the `sarah/web` repository from Gitea whenever a new commit is pushed to the `master` branch.

**Deployment destination:** App Server 1 (`stapp01`)

**Web root:** `/var/www/html`

### The Struggle: A Successful Build That Still Failed Evaluation

My initial submission was unsuccessful despite Jenkins reporting a successful build.

The evaluator returned this error:

> A new commit pushed to the master branch was not deployed. Check the Gitea webhook triggers the job on every push, and that the job deploys the entire repository to /var/www/html.

This was particularly frustrating because the Jenkins job could execute successfully when manually triggered.

The real challenge was ensuring that the entire process worked automatically, rather than simply making Jenkins execute a deployment script.

### The Investigation and Fix

After several attempts, I identified a critical configuration issue involving the repository URL.

Jenkins was initially configured with an external KodeKloud proxy URL, while Gitea's webhook payload referenced the internal repository URL.

**The corrected repository URL:**

```text
http://gitea.stratos.xfusioncorp.com:3000/sarah/web.git
```

I then verified the following configurations:

1. Configured Jenkins Source Code Management using Git.
2. Set the repository branch to `*/master`.
3. Enabled **GitHub hook trigger for GITScm polling**.
4. Configured the Gitea webhook to send push events to Jenkins.
5. Used the GitHub-compatible webhook endpoint:

```text
https://<jenkins-host>/github-webhook/
```

6. Verified that Gitea webhook deliveries returned HTTP 200.
7. Confirmed that Jenkins received the push event and scheduled a new build.

### SSH Authentication and Deployment Automation

Configured SSH key-based authentication between Jenkins and App Server 1.

Added the required Jenkins credentials for:
- Gitea repository authentication.
- SSH access to App Server 1.

Configured the Jenkins Build Environment to use the SSH Agent credential.

### The Deployment Script

Used the following shell script in the Jenkins Freestyle job:

```bash
#!/bin/bash
set -euo pipefail

APP_SERVER="sarah@stapp01"
WEB_ROOT="/var/www/html"

echo "Deploying complete repository to App Server 1..."

tar -czf - \
    --exclude=.git \
    -C "$WORKSPACE" . | \
ssh -o StrictHostKeyChecking=accept-new "$APP_SERVER" '
    set -e

    sudo find /var/www/html -mindepth 1 -maxdepth 1 -exec rm -rf -- {} +

    sudo tar -xzf - -C /var/www/html

    sudo chown -R sarah:sarah /var/www/html

    sudo systemctl enable --now httpd
'

echo "Deployment completed successfully."
```

### Understanding the Deployment Logic

**1. Deploying the entire repository**

```bash
tar -czf - --exclude=.git -C "$WORKSPACE" .
```

Packages the entire Jenkins workspace while excluding Git metadata.

**2. Cleaning the destination**

```bash
sudo find /var/www/html -mindepth 1 -maxdepth 1 -exec rm -rf -- {} +
```

Removes existing files, including hidden files, before deploying the latest version.

**3. Extracting directly into the web root**

```bash
sudo tar -xzf - -C /var/www/html
```

Ensures that repository contents are deployed directly into `/var/www/html`, rather than creating an additional repository subdirectory.

**4. Correcting ownership**

```bash
sudo chown -R sarah:sarah /var/www/html
```

Ensures the required deployment directory ownership.

**5. Maintaining Apache availability**

```bash
sudo systemctl enable --now httpd
```

Enables and starts the Apache HTTP server.

---

## 2. Verification — Testing Actual Continuous Deployment

I initially confirmed that a push to Gitea triggered Jenkins automatically.

The Jenkins console output showed:

```text
Started by GitHub push
Cloning repository:
http://gitea.stratos.xfusioncorp.com:3000/sarah/web.git

Checking out Revision:
0992a353cfe4f2cac0d7173730071dd0d2c7776c

Deploying complete repository to App Server 1...

Deployment completed successfully.

Finished: SUCCESS
```

However, I didn't stop at the first successful deployment.

To address the exact failure reported by the evaluator, I performed a second push to the `master` branch.

Created a test file:

```bash
cd /home/sarah/web

date >> deployment-test.txt

git add deployment-test.txt
git commit -m "Verify repeated automatic deployment"
git push origin master
```

### Verification Results

1. **Automatic triggering:** The second Git push automatically triggered another Jenkins build.
2. **Successful execution:** The latest Jenkins build completed with `SUCCESS`.
3. **Actual deployment:** The newly committed `deployment-test.txt` appeared on the deployed application.
4. **Repeated deployment:** The file contained timestamps from separate writes, confirming that subsequent commits were being deployed.
5. **Homepage verification:** The application displayed the required content:

```text
Welcome to the xFusionCorp Industries
```

### Final Outcome

<badge>Task Successfully Passed</badge>

The task was resubmitted after correcting the webhook and deployment configuration, and the KodeKloud evaluator finally accepted it.

---

## Key Learnings

- **Webhook delivery and deployment are different things.** A successful HTTP 200 response does not, by itself, prove that Jenkins executed a deployment.
- **Repository URL consistency matters.** Jenkins must be configured to access the correct Gitea repository endpoint.
- **GitHub-compatible webhook integration works with Gitea.** The GitHub hook trigger can be used to receive Gitea push events through the compatible endpoint.
- **Continuous Deployment must be tested repeatedly.** A successful initial build is insufficient when the requirement is deployment on every push.
- **Clean deployments prevent stale files.** Clearing the destination before extracting the new repository ensures the deployed directory reflects the latest version.
- **SSH Agent integration simplifies remote deployment.** Jenkins can authenticate to a remote server using SSH keys instead of embedding passwords in deployment scripts.
- **`set -euo pipefail` improves shell reliability.** It helps prevent silent failures during deployment.

---

## Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| **100 Days Cloud (AWS)** | Nov 3 | ✅ Certified |
| **K8 L1 & L2** | Nov 6 – Nov 19 | ✅ Completed |
| **Codomax Internship** | Nov 21 | ✅ Completed |
| **Acumen Internship** | Nov 23 | 🟢 In Progress |
| **Terraform L2** | Nov 14 – Nov 28 | ✅ Completed |
| **Jenkins CI/CD Automation** | Dec 3 | ✅ Completed |

---

## Day Status

| Area | Status |
|---|---|
| Jenkins Freestyle Job Configuration | 🟢 Completed |
| Gitea Webhook Integration | 🟢 Completed |
| SSH Agent Authentication | 🟢 Completed |
| Remote Deployment Automation | 🟢 Completed |
| Repeated Push Deployment Verification | 🟢 Completed |
| KodeKloud Evaluation | 🟢 Passed |

**Overall: 🟢 Day 80/100 — Completed**

---

## Personal Reflection

Today marks Day 80 of my CloudOps/DevOps learning journey.

Although I started this task on December 2, repeated failed attempts, troubleshooting and configuration changes pushed its completion into December 3.

I also had a two-day break from my regular practice. Unfortunately, the incident involving my stolen salary affected me financially and mentally, making it difficult to maintain my usual learning schedule. I consider that an understandable interruption rather than a loss of commitment.

What matters is that I returned to the work and completed the task.

This exercise reinforced an important lesson: **a successful CI/CD pipeline is not simply one that produces a green Jenkins build. It must reliably respond to source-code changes and deliver those changes to the intended production environment.**

The most significant part of today's exercise was troubleshooting the difference between a manually successful deployment and a genuinely automated deployment.

I initially had a working deployment script, but that wasn't enough. The webhook, repository configuration, Jenkins trigger and deployment process all had to work together.

After multiple attempts, I finally identified and corrected the configuration issue, verified repeated deployments and passed the evaluator.

**Day 80 completed. Ten days left to reach Day 90.**

The journey continues. 🐧
