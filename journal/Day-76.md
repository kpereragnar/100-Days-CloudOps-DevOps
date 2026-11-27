---

# CloudOps / DevOps Journal

## Day 76 — 27 November 2026

**Challenges:** Jenkins Distributed Builds & Terraform L2

> **Context:** A day of connecting systems. Expanded the Jenkins architecture to include three remote SSH build agents, and configured a proactive CloudWatch alarm integrated with SNS for EC2 monitoring.

---

## 1. Jenkins — Distributed Builds (SSH Build Agents)

**Task:** Add three app servers (`stapp01`, `stapp02`, `stapp03`) as permanent Jenkins slave nodes. Configure specific remote root directories (`/home/user/jenkins`) and labels (`stapp01`, `stapp02`, `stapp03`).

**The Struggle: The Java Version Mismatch**
After installing the *SSH Build Agents* plugin and creating the nodes in the UI, all three agents immediately failed to launch. The logs showed:
`java.lang.UnsupportedClassVersionError: hudson/remoting/Launcher has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version ... only recognizes ... up to 55.0`

**The Diagnosis:**
*   Jenkins (the controller) is running **Java 17** (class version 61.0).
*   It sent the `remoting.jar` to the app servers, but they were running **Java 11** (class version 55.0).
*   The agents crashed because they couldn't read the Java 17 bytecode.

**The Fix:**
1. From the Jump Host, installed Java 17 on all three app servers:
   ```bash
   ssh tony@stapp01 "sudo yum install -y java-17-openjdk"
   ```
2. In the Jenkins UI, went to each node's configuration. Under **Launch method (Advanced)**, set the explicit **JavaPath** to the Java 17 binary (e.g., `/usr/lib/jvm/java-17-openjdk-.../bin/java`).
3. The nodes instantly came **Online**.

### Key Learning
**Java versions must match (or exceed) the controller.** The `UnsupportedClassVersionError` is a classic distributed systems issue. When adding Jenkins agents, you must ensure the target server has a Java version that is the same or newer than the Jenkins controller. Using the `java -jar remoting.jar` command requires the correct runtime.

---

## 2. Terraform L2 — SNS & CloudWatch Alarm Integration

**Task:** Create an SNS topic (`datacenter-sns-topic`) and a CloudWatch alarm (`datacenter-cpu-alarm`) that triggers if an EC2 instance's CPU exceeds 80% for 5 minutes.

**The Struggle: The `data` Source Argument**
My initial code used `instance_state_names = ["running"]` inside the `data "aws_instance"` block to find an EC2 instance. Terraform threw an `Unsupported argument` error.

**The Fix:**
The lab was using an older AWS provider version that didn't support `instance_state_names`. I had to revert to the classic `filter` block syntax:

```hcl
data "aws_instance" "existing" {
  filter {
    name   = "instance-state-name"
    values = ["running"]
  }
}
```

**The Complete Alarm Block:**
```hcl
resource "aws_cloudwatch_metric_alarm" "alarm" {
  alarm_name          = "datacenter-cpu-alarm"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  
  actions_enabled = true
  alarm_actions   = [aws_sns_topic.topic.arn]

  dimensions = {
    InstanceId = data.aws_instance.existing.id
  }
}
```

### Key Learning
**Provider versions dictate syntax.** The `instance_state_names` argument exists in newer provider versions, but not in older ones. The `filter` block works universally. If a specific argument fails, fall back to the `filter` block. 

**CloudWatch needs `actions_enabled = true` and the correct SNS ARN.** Without `actions_enabled`, the alarm triggers but doesn't send notifications. 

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
- 🐧 **Jenkins agents require Java 17+** to match the controller. The `UnsupportedClassVersionError` confirms a JVM mismatch.
- 🐧 **Set the explicit `JavaPath`** in Jenkins node configurations if the default `java` in the `$PATH` is too old.
- 🔧 **Use `filter` blocks for `data` sources** to ensure compatibility across older AWS provider versions.
- 🔧 **CloudWatch Alarms require `actions_enabled = true`** to actually fire notifications to SNS.

---

## Day Status
| Area | Status |
|---|---|
| Jenkins SSH Agents | 🟢 Completed |
| Terraform SNS & CloudWatch | 🟢 Completed |

**Overall: 🟢 Day 76/100 — Completed**

> **Realization:** Today was about understanding the layers of dependency. In Jenkins, the agent depends on a compatible JVM. In Terraform, the `data` source depends on the provider version supporting the syntax. 
> 
> The `UnsupportedClassVersionError` was a perfect example of a *specific* error message. It didn't just say "failed"—it told me exactly what was wrong: "compiled by Java 17, but you only recognize Java 11." In a distributed system, reading the error message literally is the only way to connect the dots across different machines. Once I installed the correct Java, the connection worked instantly. **The tools are just waiting for you to speak their language.**
