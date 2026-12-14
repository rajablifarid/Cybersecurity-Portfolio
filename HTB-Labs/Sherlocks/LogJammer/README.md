# HTB Sherlocks – LogJammer

## Overview

This repository documents my investigation of the **LogJammer** Sherlock lab from Hack The Box.

The scenario focuses on Windows Event Log Analysis and Digital Forensics and Incident Response (DFIR). The investigation involved analyzing Windows event logs to identify suspicious user activity, security configuration changes, malware detection, and possible evidence tampering.

## Lab Information

| Field | Details |
|---|---|
| Platform | Hack The Box |
| Category | Sherlocks |
| Lab Name | LogJammer |
| Focus | Windows Event Log Analysis |
| Difficulty | Beginner |

## Investigation Objectives

- Identify successful user logons.
- Investigate Windows Firewall rule modifications.
- Analyze audit policy changes.
- Examine scheduled task creation.
- Investigate Windows Defender malware detection and remediation.
- Identify PowerShell command execution.
- Detect cleared Windows Event Logs.

## Tools & Technologies

- Windows Event Viewer
- Windows PowerShell
- `Get-WinEvent`
- Windows Security Logs
- Windows Defender Operational Logs
- Windows Firewall Logs
- PowerShell Operational Logs

## Key Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4698 | Scheduled task created |
| 4719 | System audit policy changed |
| 2004 | Windows Firewall rule added |
| 104 | Event log cleared |
| 4104 | PowerShell script block logging |
| 1116 | Malware detected |
| 1117 | Malware remediation action |

## Investigation Screenshots

Screenshots below document the investigation process and key findings. Sensitive information and challenge answers have been obscured where necessary.

1. First Successful Logon
2. Firewall Event Analysis
3. Audit Policy Modification
4. Scheduled Task Creation
5. Windows Defender Detection
6. Antivirus Remediation
7. PowerShell Command Execution
8. Event Log Clearing
9. Sherlock Completion Badge

## Key Learnings

- Analyzing Windows Event Logs using PowerShell.
- Identifying suspicious activity through Windows Event IDs.
- Investigating persistence mechanisms such as scheduled tasks.
- Understanding Windows Defender detection and remediation events.
- Recognizing potential log tampering.
- Applying basic DFIR investigation techniques.

## Completion

Successfully completed the LogJammer Sherlock lab.

This investigation strengthened my practical understanding of Windows event log analysis and digital forensics from a defensive security perspective.
