
# Wazuh SOC Home Lab

A hands-on Security Operations Center (SOC) home lab built using Wazuh, Docker, Sysmon, Windows 11, and Ubuntu Server.

This project demonstrates endpoint monitoring, security event investigation, threat detection, file integrity monitoring, vulnerability assessment, and security hardening.

## Lab Architecture

- **SIEM:** Wazuh Manager, Indexer, and Dashboard deployed with Docker on Ubuntu Server
- **Endpoint:** Windows 11 with Wazuh Agent and Sysmon
- **Virtualization:** VirtualBox

<img src="diagrams/SOC-Lab-Architecture.drawio.png" alt="Wazuh SOC Lab Architecture" width="600">

## Investigation Write-ups

- [Local Group Discovery](docs/09-local-group-discovery.md):
  Ran local group enumeration and reviewed the process evidence in Wazuh.
- [Account Lockout Remediation](docs/10-account-lockout-remediation.md):
  Updated Windows lockout settings and verified that Wazuh check 26006 passed.

## Security Investigations

### Windows Endpoint Monitoring
Configured the Wazuh Agent and Sysmon to collect Windows endpoint telemetry and monitor process activity.

![Windows Agent](screenshots/02-agent-sysmon/windows-agent-active.png.png)

### Account Discovery
Generated Windows account enumeration activity and investigated the resulting alerts using Wazuh and Sysmon.

Mapped the activity to MITRE ATT&CK **T1087 – Account Discovery**.

![Account Discovery](screenshots/03-account-discovery/net-localgroup-alert-details.png.png)

### Failed Login Investigation
Generated and analyzed failed Windows authentication attempts using Security Event ID 4625.

![Failed Logins](screenshots/04-failed-logins/failed-login-event-details.png.png)

### File Integrity Monitoring
Configured Wazuh to monitor changes to a designated Windows directory, detecting file modifications and deletions.

![File Integrity Monitoring](screenshots/05-file-integrity/fim-file-modified.png.png)

### Vulnerability Detection
Used Wazuh Vulnerability Detection to identify vulnerable software and review findings by severity.

![Vulnerability Detection](screenshots/06-vulnerability-detection/vulnerability-dashboard-overview.png.png)

## Security Hardening

Used Wazuh Security Configuration Assessment to identify an insecure Windows account lockout policy.

Implemented the following settings:

- **Account lockout threshold:** 5 failed attempts
- **Lockout duration:** 15 minutes
- **Observation window:** 15 minutes

Verified the remediation through a subsequent Wazuh assessment.

![Remediation Verification](screenshots/07-security-assessment/account-lockout-remediation-verified.png.png)

## Tools Used

Wazuh • Sysmon • Docker • Ubuntu Server • Windows 11 • PowerShell • VirtualBox • MITRE ATT&CK

## Documentation

Additional investigation notes, installation instructions, and troubleshooting records are available in the `docs/` directory.
