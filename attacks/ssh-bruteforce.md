# SSH Brute Force Attack

## Overview

A brute force attack is an authentication attack where an attacker repeatedly attempts different username and password combinations until valid credentials are discovered.

In this lab, we simulate SSH brute force activity in a controlled environment and create Splunk detections to identify suspicious authentication behavior.

## Attack Scenario

Attacker:
Kali Linux

Target:
Ubuntu SSH Service

Target IP:
192.168.58.30

Attacker IP:
192.168.58.10

Target Account:
student

## Attack Flow

1. Attacker initiates SSH connection attempts.
2. Multiple failed authentication attempts are generated.
3. Linux authentication logs record the failed attempts.
4. Splunk collects and analyzes the logs.
5. Detection rules identify suspicious activity.

## MITRE ATT&CK Mapping

Technique:
T1110 - Brute Force

Sub-Technique:
T1110.001 - Password Guessing

## Detection Objective

Detect multiple failed SSH authentication attempts from the same source IP within a defined time window.
