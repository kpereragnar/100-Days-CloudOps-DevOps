# CloudOps / DevOps Journal

## Day 81 — 8 December 2026

**Challenges:** Jenkins Pipeline Configuration, Agent Integration & Automated Static Website Deployment

> **Context:** Today's task involved configuring a Jenkins Pipeline to automate the deployment and validation of a static website hosted in a Gitea repository. Unlike the previous Freestyle job and webhook challenge, this exercise focused on using a Jenkins Pipeline with clearly defined stages, executing the deployment on a remote Jenkins agent, and verifying the deployed website through HTTP requests.

---

## 1. Jenkins — Static Website Deployment Pipeline (`deploy-job`)

**Task:** Configure a Jenkins Pipeline job named `deploy-job` to deploy a static website from the `sarah/web` repository to the Apache web server on App Server 1.

**Deployment server:** App Server 1 (`stapp01`)

**Deployment directory:** `/var/www/html`

**Source repository:** `sarah/web`

**Branch:** `master`

### Jenkins Agent Configuration

One of the initial requirements was to ensure that Jenkins could execute the pipeline on App Server 1 rather than relying on the Jenkins controller.

I worked on configuring App Server 1 as a Jenkins agent.

The configuration involved:

1. Preparing the remote server for Jenkins agent execution.
2. Installing and configuring Java 17, which was required for the agent.
3. Establishing SSH connectivity between Jenkins and App Server 1.
4. Configuring the Jenkins agent connection.
5. Ensuring the agent could execute pipeline workloads remotely.

The Jenkins agent workspace was located at:

```text
/home/sarah/jenkins_agent
```

### Pipeline Job Configuration

Created a Jenkins Pipeline job named:

```text
deploy-job
```

The pipeline was configured as a regular Pipeline job rather than a Multibranch Pipeline.

The pipeline was structured into two stages:

**1. Deploy**

Responsible for retrieving the latest repository content and deploying it to the Apache web root.

**2. Test**

Responsible for checking whether the deployed website returned the expected homepage content.

An important detail was maintaining the exact stage names:

```text
Deploy
Test
```

The stage names were case-sensitive and needed to match the task requirements.

---

## 2. Deployment Automation — Git Synchronisation and Website Deployment

The deployment process was configured to retrieve the latest version of the website from the remote `master` branch.

The deployment workspace was:

```text
/home/sarah/jenkins_agent/workspace/deploy-job
```

The pipeline used Git synchronisation to ensure that the deployment reflected the latest remote repository state.

During execution, Jenkins successfully checked out:

```text
79b0d1f Update homepage
```

This confirmed that the pipeline had retrieved the expected homepage update from the repository.

The deployment target remained:

```text
/var/www/html
```

The objective was to ensure that the website content was available directly from the Apache web root.

---

## 3. Test Stage — Automated Website Validation

After deployment, the pipeline executed its Test stage.

Rather than relying solely on the deployment command returning successfully, I implemented an HTTP-based validation approach.

The website was tested through:

```text
http://stlb01:8091/
```

The validation checked for the required homepage content:

```text
Welcome to xFusionCorp Industries
```

The pipeline used `curl` to retrieve the website response and `grep` to verify that the expected text was present.

This was important because a successful deployment command does not necessarily guarantee that the website is accessible or serving the correct content.

### Verification Results

The following were confirmed:

1. Jenkins successfully executed the pipeline on the App Server 1 agent.
2. The deployment workspace was correctly established.
3. Git synchronisation retrieved commit `79b0d1f`.
4. The latest homepage content was available in the deployment directory.
5. The HTTP request to `http://stlb01:8091/` returned the expected website content.
6. The Test stage completed successfully.

### Jenkins Build Output

The final pipeline execution returned:

```text
HEAD is now at 79b0d1f Update homepage

Welcome to xFusionCorp Industries

Finished: SUCCESS
```

<badge color="success">Task Successfully Completed</badge>

The Jenkins pipeline executed both deployment and validation successfully.

---

## Key Learnings

- **Jenkins Agents:** Learned how to prepare and configure a remote server to execute Jenkins pipeline workloads.
- **Java 17:** Understood the Java runtime requirement for the Jenkins agent configuration used in this exercise.
- **SSH Integration:** Gained practical experience establishing remote connectivity for Jenkins agent execution.
- **Jenkins Pipeline:** Practised creating a pipeline with separate deployment and testing stages.
- **Git Synchronisation:** Used the remote `master` branch as the source of truth for deployment.
- **HTTP Validation:** Used `curl` and `grep` to verify actual website availability and content.
- **Deployment Verification:** Reinforced the importance of testing the deployed application instead of treating a successful build as sufficient proof of deployment.

---

## Timeline & Next Steps

| Track | Date | Status |
|---|---|---|
| **100 Days Cloud (AWS)** | Nov 3 | ✅ Certified |
| **K8 L1 & L2** | Nov 6 – Nov 19 | ✅ Completed |
| **Codomax Internship** | Nov 21 | ✅ Completed |
| **Acumen Internship** | Nov 23 | 🟢 In Progress |
| **Terraform L2** | Nov 14 – Nov 28 | ✅ Completed |
| **Jenkins CI/CD Automation — Gitea Webhooks** | Dec 3 | ✅ Completed |
| **Jenkins CI/CD Automation — Pipeline Deployment** | Dec 8 | ✅ Completed |

---

## Day Status

| Area | Status |
|---|---|
| Java 17 Configuration | 🟢 Completed |
| Jenkins Agent Setup on App Server 1 | 🟢 Completed |
| SSH Connectivity | 🟢 Completed |
| Jenkins Pipeline Job Configuration | 🟢 Completed |
| Deploy Stage | 🟢 Completed |
| Test Stage | 🟢 Completed |
| Git Repository Synchronisation | 🟢 Completed |
| HTTP Website Verification | 🟢 Passed |
| Pipeline Execution | 🟢 Successful |

**Overall: 🟢 Day 81/100 — Completed**

---

## Personal Reflection

Today marks Day 81 of my CloudOps/DevOps learning journey.

Today's exercise was another practical demonstration of how different components of a CI/CD environment work together.

The task required more than simply creating a Jenkins job. I had to prepare a remote execution environment, configure the Jenkins agent, establish SSH connectivity, build the pipeline stages, automate repository synchronisation and validate the deployed website.

One important lesson from today's exercise was the distinction between deploying an application and verifying that the application is actually working.

A pipeline can execute its deployment commands successfully, but that does not automatically mean the application is accessible or serving the correct content.

By introducing an HTTP-based validation stage using `curl` and `grep`, I was able to verify the actual result of the deployment.

The final pipeline completed successfully, with Jenkins reporting `Finished: SUCCESS`.

Compared with yesterday's webhook-based deployment challenge, today's exercise provided more practical exposure to Jenkins Pipeline configuration and remote agent execution.

**Day 81 completed. Nineteen days left to reach Day 100.**

The journey continues. 🐧
