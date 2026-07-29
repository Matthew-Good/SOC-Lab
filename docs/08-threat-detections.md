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

## Planned

- PowerShell detection
- Failed logins
- File Integrity Monitoring
- MITRE ATT&CK mapping
- Custom Wazuh rules