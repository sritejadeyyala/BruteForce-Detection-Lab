# BruteForce-Detection-Lab

## SOC & Detection Engineering Project

A hands-on SOC project demonstrating SSH brute force attack simulation, Linux authentication log analysis, Splunk detection engineering, and security investigation in a controlled lab environment.

---

## Lab Architecture

| System | Role |
|---|---|
| Kali Linux | Attack Simulation |
| Ubuntu Server | Target System |
| Splunk | SIEM Monitoring & Detection |

### Data Flow

---

## Attack Scenario

A controlled SSH brute force attack was performed from Kali Linux against an Ubuntu server.

**Attack Details:**

- Protocol: SSH
- Port: 22
- Log Source: `/var/log/auth.log`

The attack generated multiple failed authentication events that were collected and analyzed in Splunk.

---

## Detection Engineering

### Detection Name

SSH Brute Force Detection

### Objective

Identify repeated SSH authentication failures that indicate possible password guessing or brute force activity.

### Detection Logic

The Splunk detection monitors:

- Failed SSH login attempts
- Source IP addresses
- Target usernames
- Authentication frequency
- Time-based attack patterns


### Detection Rule

The complete Splunk SPL detection query with line-by-line explanation is available here:

[SSH Brute Force Detection Rule](detections/ssh-bruteforce-detection.md)---

## Detection Engineering

### Detection Name

SSH Brute Force Detection

### Objective

Identify repeated SSH authentication failures that indicate possible password guessing or brute force activity.

### Detection Rule

The complete Splunk SPL detection query with line-by-line explanation is available here:

[SSH Brute Force Detection Rule](detections/ssh-bruteforce-detection.md)
## Dashboard

The Splunk dashboard provides visibility into:

- Failed authentication attempts
- Top attacking IP addresses
- Targeted user accounts- Attack timeline

This helps SOC analysts quickly identify and investigate suspicious login activity.

---

## Investigation Workflow

1. Analyze authentication logs
2. Identify source IP involved in attacks
3. Review targeted accounts
4. Validate brute force behavior
5. Document findings

Evidence and investigation reports are available in:

---

## MITRE ATT&CK Mapping

| Technique | ID |
|---|---|
| Brute Force | T1110 |
| Password Guessing | T1110.001 |

---

## Skills Demonstrated

- SOC Monitoring
- Splunk SIEM
- Detection Engineering
- Linux Log Analysis
- Threat Detection
- Incident Investigation
- MITRE ATT&CK Mapping

---

## Screenshots

### 1. SSH Brute Force Attack from Kali Linux

![SSH Brute Force Attack](screenshots/kali-ssh-bruteforce.png)

---

### 2. Ubuntu Authentication Logs

Shows multiple failed SSH login attempts recorded in `/var/log/auth.log`.

![Ubuntu Auth Log](screenshots/ubuntu-auth-log.png)

---

### 3. Splunk Detection Search

Detection search identifying SSH brute force activity based on repeated failed authentication attempts.

![Splunk Detection](screenshots/splunk-detection.png)

---

### 4. Splunk Dashboard

Dashboard displaying SSH brute force detection statistics and monitoring panels.

![Splunk Dashboard](screenshots/splunk-dashboard.png)
---

## Disclaimer

This project was performed in an isolated lab environment for cybersecurity learning and defensive detection engineering practice only.
