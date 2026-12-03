---

# CloudOps / DevOps Journal

## Day 79 — 30 November 2026

**Challenges:** Jenkins CI/CD

> **Context:** A deeper dive into conditional CI/CD pipelines. Configured a parameterized Jenkins Pipeline job to dynamically deploy specific git branches to a live web server.

---

## 1. Jenkins — Parameterized Pipeline Deployment (`xfusion-webapp-job`)

**Task:** Create a pipeline job to conditionally deploy the `web_app` repository based on a `BRANCH` parameter (`master` or `feature`) to `/var/www/html` on App Server 1.

**What I Did:**
Configured the `App Server 1` agent and wrote a single-stage declarative pipeline.

**The Pipeline Script:**
```groovy
pipeline {
    agent { label 'stapp01' }
    
    parameters {
        string(name: 'BRANCH', defaultValue: 'master', description: 'Branch to deploy (master or feature)')
    }

    stages {
        stage('Deploy') {
            steps {
                script {
                    // 1. Checkout the requested branch dynamically
                    git branch: "${params.BRANCH}", url: 'http://gitea:3000/sarah/web_app.git'
                    
                    // 2. Deploy to the Apache document root
                    sh '''
                        # Remove old files to prevent leftover files from previous branch
                        echo 'Sarah_pass123' | sudo -S rm -rf /var/www/html/*
                        
                        # Copy the new files from the Jenkins workspace
                        echo 'Sarah_pass123' | sudo -S cp -r . /var/www/html/
                        
                        # Fix permissions
                        echo 'Sarah_pass123' | sudo -S chmod -R 755 /var/www/html/
                    '''
                }
            }
        }
    }
}
```

**Verification:**
1. Ran `Build with Parameters` with `BRANCH=master`. Clicked the App button → verified the master branch code was live.
2. Ran `Build with Parameters` with `BRANCH=feature`. Clicked the App button → verified the feature branch code was live.

### Key Learning
**Dynamic parameter injection in Pipeline.** The `git` step reads the `params.BRANCH` variable to fetch exactly the branch requested. This eliminates the need to hardcode the branch.
**Cleaning the directory is critical.** Before deploying, we must `rm -rf /var/www/html/*`. If we just copied files over, switching from `master` to `feature` would leave old files from `master` sitting in the directory. The website must be a clean mirror of the branch.
**`sudo -S` is required for non-interactive pipelines.** Jenkins runs in the background. The `-S` flag tells `sudo` to read the password from standard input, allowing us to pipe it in with `echo 'Sarah_pass123' | sudo -S ...`.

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
- 🐧 **`params.BRANCH` allows pipelines to accept user input** at runtime.
- 🐧 **Always clean the target directory (`rm -rf *`)** before deploying a new branch to avoid stale files.
- 🐧 **Use `echo 'pass' | sudo -S`** to handle privilege escalation in non-interactive Jenkins builds.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins Parameterized Pipeline | 🟢 Completed |

**Overall: 🟢 Day 79/100 — Completed**

> **Realization:** Today showed the real power of Pipeline as Code. A Freestyle job with a parameter requires clicking through the UI to add the shell script, but a Pipeline script defines the logic (if branch == master, do this) directly in the code. The `git branch: "${params.BRANCH}"` line is a tiny piece of Groovy, but it completely changes how the deployment works. Instead of manually switching branches on the server, the pipeline handles the branch checkout, cleans the directory, and copies the files. The logic is now documented in the Jenkinsfile, not hidden in a shell script. This is how real DevOps teams deploy code.
