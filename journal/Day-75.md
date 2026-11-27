---

# CloudOps / DevOps Journal

## Day 75 — 26 November 2026

**Challenges:** Jenkins CI/CD & Terraform L2

> **Context:** A deep dive into automation and observability. Built a robust Jenkins pipeline to securely dump and transfer a MySQL database, and configured a CloudWatch alarm to monitor EC2 CPU utilization.

---

## 1. Jenkins CI — Database Backup Automation (`database-backup`)

**Task:** Create a Jenkins job to dump `kodekloud_db01` from `stapp01` (user: `kodekloud_roy`), name it `db_YYYY-MM-DD.sql`, and copy it to `/home/natasha/db_backups` on `ststor01`. Schedule it to run every 10 minutes.

**What I Did:**
Configured the SSH Agent and wrote a shell script that pipes the database dump directly from the App Server to the Storage Server, avoiding the Jenkins host's disk entirely.

```bash
# 1. Create the backup directory on the Storage Server
ssh -o StrictHostKeyChecking=no natasha@ststor01 "mkdir -p /home/natasha/db_backups"

# 2. Dump the database from App Server 1 and pipe it directly to the Storage Server
ssh -o StrictHostKeyChecking=no tony@stapp01 "MYSQL_PWD=asdfgdsd mysqldump -u kodekloud_roy kodekloud_db01" | ssh -o StrictHostKeyChecking=no natasha@ststor01 "cat > /home/natasha/db_backups/db_\$(date +%F).sql"
```

**Verification:**
```bash
ssh natasha@ststor01 "ls -la /home/natasha/db_backups/"
# → db_2026-11-26.sql (1319 bytes)
```

### Key Learning
**`MYSQL_PWD` prevents corruption.** If you use `mysqldump -p<password>`, MySQL prints a warning to `stderr` (Standard Error). Because we are piping `stdout` into a file, the warning would actually end up inside the `.sql` file, corrupting the backup. Using the `MYSQL_PWD` environment variable suppresses the warning.
**Piping over SSH saves disk space.** Instead of dumping the file locally on Jenkins, copying it to `ststor01`, and deleting it, the `|` operator streams the data directly between the two servers.
**Escaping the date:** Using `\$(date +%F)` ensures the date is evaluated during the SSH session, resulting in the correct file name format (`db_2026-11-26.sql`).

---

## 2. Terraform L2 — EC2 & CloudWatch Alarm

**Task:** Create an EC2 instance (`xfusion-ec2`), and a CloudWatch alarm (`xfusion-alarm`) that triggers if CPU exceeds 90% for 5 minutes, sending alerts to an existing SNS topic (`xfusion-sns-topic`).

**What I Did:**
Used a `data` source to look up the existing SNS topic, and configured the CloudWatch alarm with the exact metrics requested.

```hcl
# Fetch the existing SNS Topic
data "aws_sns_topic" "xfusion_topic" {
  name = "xfusion-sns-topic"
}

# Launch the EC2 Instance
resource "aws_instance" "xfusion_ec2" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"
  tags = { Name = "xfusion-ec2" }
}

# Create the Alarm
resource "aws_cloudwatch_metric_alarm" "xfusion_alarm" {
  alarm_name          = "xfusion-alarm"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = 1
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 90
  
  alarm_actions = [data.aws_sns_topic.xfusion_topic.arn]

  dimensions = {
    InstanceId = aws_instance.xfusion_ec2.id
  }
}
```

### Key Learning
**Never create existing resources.** The task stated the SNS topic was already created. If I used a `resource "aws_sns_topic"` block, it would have failed with `EntityAlreadyExists`. Using `data "aws_sns_topic"` simply reads the ARN without trying to modify it.
**Translating metrics to Terraform:** 
*   "exceeds 90% for one consecutive 5-minute period" translates to `period = 300` (5 minutes), `evaluation_periods = 1`, and `comparison_operator = "GreaterThanOrEqualToThreshold"`. 
*   The `dimensions` block is crucial. It tells CloudWatch *which* EC2 instance to monitor (`aws_instance.xfusion_ec2.id`).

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
- 🐧 **Piping over SSH (`|`)** is the most efficient way to transfer data between servers without using local disk space.
- 🐧 **`MYSQL_PWD`** suppresses password warnings that could corrupt SQL dumps.
- 🔧 **Use `data` sources** to reference existing infrastructure.
- 🔧 **CloudWatch Alarms** need exact metric names (`CPUUtilization`), namespaces (`AWS/EC2`), and dimensions (`InstanceId`) to work.
- 🔧 **Always verify `terraform plan` returns "No changes"** before submitting to ensure the state is clean and matches reality.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins `database-backup` Job | 🟢 Completed |
| Terraform EC2 & CloudWatch | 🟢 Completed |

**Overall: 🟢 Day 75/100 — Completed**

> **Realization:** Today was a perfect showcase of two sides of operations. In Jenkins, I was focused on data movement—getting logs and databases from one place to another securely and efficiently using `ssh` and pipes. In Terraform, I was focused on observability—creating alarms to watch the system and notify us when things go wrong. 
> 
> The most satisfying part of today was the database backup. Seeing the `db_2026-11-26.sql` file land on the storage server with the exact dynamic naming, all without a single password prompt, felt like pure automation. The `MYSQL_PWD` trick was a great reminder that *how* you run a command matters just as much as *what* command you run. You have to account for stdout, stderr, and exit codes. Automation isn't just about making the task run; it's about making it run cleanly.
