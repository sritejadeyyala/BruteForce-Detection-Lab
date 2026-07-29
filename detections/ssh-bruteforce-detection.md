# SSH Brute Force Detection

## Detection Name
SSH Multiple Failed Login Attempts Detection

## Description
Detects possible SSH brute force attacks by identifying multiple failed authentication attempts from the same source IP address.

## Data Source
- Linux Authentication Logs
- Source: /var/log/auth.log
- Platform: Splunk Enterprise

## Splunk Detection Query

```spl
index=main source="/var/log/auth.log" "Failed password"
| rex "Failed password for (invalid user )?(?<failed_user>\S+) from (?<attacker_ip>\S+)"
| stats count values(failed_user) as targeted_users min(_time) as first_seen max(_time) as last_seen by attacker_ip
| where count >= 5
| eval duration_seconds=last_seen-first_seen
| eval first_seen=strftime(first_seen,"%Y-%m-%d %H:%M:%S"), last_seen=strftime(last_seen,"%Y-%m-%d %H:%M:%S")


