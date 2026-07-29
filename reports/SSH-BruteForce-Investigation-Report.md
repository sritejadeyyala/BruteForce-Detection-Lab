# SSH Brute Force Investigation Report

## Incident Summary

A controlled SSH brute force attack simulation was performed against an Ubuntu server in a SOC lab environment.

The objective was to generate authentication failures, collect logs, create a Splunk detection, and investigate the activity.

---

## Incident Details

Attack Type:

SSH Brute Force

Target System:

Ubuntu Server

Attack Source:

Kali Linux

Protocol:

SSH

Port:

22

Log Source:

/var/log/auth.log

SIEM:

Splunk

---

## Attack Timeline

1. Attacker initiated multiple SSH authentication attempts.
2. Ubuntu generated failed authentication events.
3. Authentication logs were collected.
4. Splunk analyzed the events.
5. Detection rule identified brute force activity.

---

## Evidence Collected

Evidence sources:

- Ubuntu SSH authentication logs
- Splunk search results
- Detection alert
- Dashboard visualization

Evidence File:

ssh-bruteforce-evidence.txt

---

## Detection Analysis

The detection identified:

- Multiple failed SSH login attempts
- Source IP involved in authentication failures
- Targeted user accounts
- Abnormal login pattern

---

## Analyst Investigation

SOC analyst reviewed:

- Source IP address
- Username attempts
- Number of failures
- Authentication timeline
- Successful login attempts after failures

---

## MITRE ATT&CK Mapping

Technique:

T1110 - Brute Force

Sub-Technique:

T1110.001 - Password Guessing

---

## Conclusion

The SSH brute force activity was successfully detected using Splunk monitoring and detection logic.

The investigation workflow demonstrated the process of attack simulation, log analysis, detection engineering, and SOC response.
