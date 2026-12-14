# HTB Sherlocks – LogJammer

## Overview

This repository documents my investigation of the **LogJammer** Sherlock lab from Hack The Box.

The scenario focuses on Windows Event Log Analysis and Digital Forensics and Incident Response (DFIR). The investigation involved analyzing Windows event logs to identify suspicious user activity, security configuration changes, malware detection, PowerShell execution, and evidence of log tampering.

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
- Investigate Windows Defender detection and remediation events.
- Analyze PowerShell command execution.
- Identify cleared Windows Event Logs.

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

The following screenshots document the investigation process and selected findings. Sensitive challenge answers and values have been obscured where necessary.

### 1. First Successful Logon
![First Successful Logon](images/01-first-successful-login.png)

### 2. Firewall Rule Modification
![Firewall Rule Added](images/02-firewall-rule-added.png)

### 3. Audit Policy Modification
![Audit Policy Change](images/03-audit-policy-change.png)

### 4. Scheduled Task Creation
![Scheduled Task Created](images/04-scheduled-task-created.png)

### 5. Windows Defender Detection
![Windows Defender Detection](images/05-windows-defender-detection.png)

### 6. Antivirus Remediation
![Defender Remediation Action](images/06-defender-remediation-action.png)

### 7. PowerShell Command Execution
![PowerShell Command Execution](images/07-powershell-command-execution.png)

### 8. Event Log Clearing
![Event Log Cleared](images/08-event-log-cleared.png)

### 9. Sherlock Completion
![Sherlock Completion Badge](images/09-sherlock-completion-badge.png)

## Key Learnings

- Analyzing Windows Event Logs using PowerShell.
- Identifying suspicious activity through Windows Event IDs.
- Investigating persistence mechanisms such as scheduled tasks.
- Understanding Windows Defender detection and remediation events.
- Recognizing potential evidence of log tampering.
- Applying basic DFIR investigation techniques.

## Completion

Successfully completed the **LogJammer** Sherlock lab.

This investigation strengthened my practical understanding of Windows Event Log Analysis and Digital Forensics from a defensive security perspective.
