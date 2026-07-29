# SSH Brute Force Detection Dashboard

## Overview

This dashboard was created in Splunk to monitor and analyze SSH brute force activity against a Linux server in a controlled SOC lab environment.

---

## Purpose

The dashboard provides visibility into:

- Failed SSH authentication attempts
- Source IP addresses generating attacks
- Targeted usernames
- Attack timeline
- Authentication activity patterns

---

## Data Source

Operating System:

Ubuntu Linux

Log Source:

/var/log/auth.log

Protocol:

SSH

---

## Dashboard Panels

### 1. Failed Login Attempts

Displays the number of failed SSH authentication attempts over time.

Purpose:

Identify abnormal authentication spikes.

---

### 2. Top Source IP Addresses

Shows IP addresses responsible for multiple failed login attempts.

Purpose:

Identify potential attacker sources.

---

### 3. Targeted User Accounts

Displays usernames targeted during SSH brute force attempts.

Purpose:

Identify accounts under attack.

---

### 4. Authentication Timeline

Provides chronological visibility of login attempts.

Purpose:

Understand attack duration and frequency.

---

## SOC Investigation Usage

Analysts can use this dashboard to:

- Validate brute force activity
- Identify attacking IP addresses
- Check targeted accounts
- Investigate possible account compromise

---

## MITRE ATT&CK Mapping

Technique:

T1110 - Brute Force

Sub-Technique:

T1110.001 - Password Guessing
