# Sysmon Integration

## Version
Sysmon v15.21

## Configuration

Attempted to install Sysmon using the SwiftOnSecurity
configuration file, `sysmonconfig-export.xml`.

The configuration validated, but Windows failed to register
the event manifest. After forced removal, installation
succeeded without specifying a configuration file.

## Installation

First installation attempt:

```powershell
.\Sysmon\Sysmon64.exe -accepteula -i .\sysmonconfig-export.xml
```

The configuration validated, but Windows failed to register the event manifest.

Forced removal:

```powershell
.\Sysmon\Sysmon64.exe -u force
```

Installed Sysmon:

```powershell
.\Sysmon\Sysmon64.exe -accepteula -i
```

## Verification

Verified the service:

```powershell
Get-Service Sysmon*
```

Verified the Sysmon log:

```powershell
Get-WinEvent -ListLog *Sysmon*
```

Viewed recent events:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10 | Format-List Id,TimeCreated,Message
```

Confirmed:
- Event ID 1 (Process Creation)
- Event ID 3 (Network Connection)

## Wazuh Configuration

Added the Sysmon event channel:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Restarted the Wazuh agent:

```powershell
Restart-Service Wazuh
```

Verified the agent log:

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 50
```

## Test Commands

```powershell
whoami
net user
tasklist
ipconfig /all
powershell Get-Process
```

## Result

Successfully ingested Sysmon events into Wazuh Discover.

Verified fields:
- Image
- Command Line
- Parent Process
- Process ID
- Process GUID
- User
- Integrity Level
- File Hashes
- Original Filename
- Sysmon Channel
- Event ID
