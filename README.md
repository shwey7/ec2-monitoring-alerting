# EC2 Monitoring and Automated Alerting.

## Overview

Default EC2 monitoring only reports CPU utilization. This project sets up the CloudWatch
agent to collect additional metrics such as memory and disk, configures alarms on CPU,
wires them to an SNS email notification, and
deliberately induces stress to prove the alarm actually fires.

## Architecture

<img width="2080" height="1160" alt="ec2_monitoring_architecture" src="https://github.com/user-attachments/assets/d2f8743a-daa0-4290-8540-524c0bba835f" />

- EC2 instance running the CloudWatch agent (custom memory + disk metrics)
- CloudWatch alarms on CPU, memory, and disk, each set at an 80% threshold
- SNS topic with an email subscription
- Access via SSM Session Manager.
- Load induced with `stress-ng` (CPU/memory) and `dd` (disk) to trigger
  real alarms.

## Setup

**1. IAM role** - `CloudWatchAgentServerPolicy` (publish metrics) +
`AmazonSSMManagedInstanceCore` (SSM access), attached via an instance profile.

**2. CloudWatch agent** - installed and configured using
`config/cloudwatch-agent-config.json`, collecting `mem_used_percent` and
`disk_used_percent` every 60 seconds.

**3. SNS + alarms** - topic with an email subscription, then three
alarms: CPU (`AWS/EC2`, native metric) and memory/disk (`CWAgent`,
custom metrics from the agent), triggering an alarm when threshold hits above 80%.

## Inducing real load

**Baseline - all alarms healthy:**

![Baseline alarms in OK state](assets/01-baseline-alarms-ok.png)

**CPU + memory stress:**

```bash
stress-ng --cpu 2 --vm 2 --vm-bytes 600M --timeout 240s --metrics-brief
```

CPU alarm fired:

![CPU alarm history](assets/02-cpu-alarm-history-fired.png)

Memory alarm fired:

![Memory alarm history](assets/03-memory-alarm-history-fired.png)

**Disk stress:**

```bash
dd if=/dev/zero of=/var/tmp/bigfile bs=1M count=4700
```

Disk alarm fired:

![Disk alarm history](assets/04-disk-alarm-history-fired.png)

**Notifications received:**

![SNS notification - CPU](assets/05a-sns-notification-cpu.png)
![SNS notification - disk](assets/05b-sns-notification-disk.png)
![SNS notification - memory](assets/05c-sns-notification-memory.png)

All three alarms fired, notified via SNS.

## Tools used

AWS EC2, CloudWatch (agent, metrics, alarms, alarm history), SNS, IAM,
Systems Manager (Session Manager), stress-ng
