# Detection Testing

## Completed

### Sysmon Process Creation

Verified Sysmon Event ID 1 for:

- whoami.exe
- net.exe
- tasklist.exe
- ipconfig.exe
- powershell.exe

### Sysmon Network Connections

Verified Sysmon Event ID 3 locally.

## Evidence

Wazuh Discover displayed:

- Process Image
- Original Filename
- Command Line
- Parent Process
- User
- Process ID
- File Hashes
- Event Channel
- Event ID

## Additional Completed Investigations

### Account Discovery
Generated Windows account enumeration activity and reviewed the
resulting evidence in Wazuh. Mapped the activity to MITRE ATT&CK
T1087, Account Discovery.

### Failed Logins
Generated failed Windows authentication attempts and reviewed
Security Event ID 4625 in Wazuh.

### File Integrity Monitoring
Monitored a designated Windows directory and verified that Wazuh
recorded file modifications and deletions.

### Overall Security Assessment
Identified an insecure Windows account lockout policy, updated
the settings, and verified remediation through another
Wazuh assessment.

## Next Steps

- Expand investigation write-ups with commands, event evidence,
  analysis, and limitations.
- Test a dedicated PowerShell detection scenario.
- Develop and validate custom Wazuh detection rules.
