# Local Group Discovery

## Goal

Check whether Wazuh captures local group enumeration on the
Windows endpoint.

## Test

Ran this command in PowerShell:

```powershell
net localgroup
```

The command listed local groups, including Administrators,
Guests, and Users.

![Command output](../screenshots/03-account-discovery/net-localgroup-command.png.png)

## Findings

Found a related process event in Wazuh Discover showing:

- Process: `C:\Windows\System32\net1.exe`
- Command line: `C:\WINDOWS\system32\net1 localgroup`
- Original filename: `net1.exe`
- Integrity level: `High`

The terminal command used `net`, while the captured event
showed `net1.exe`.

![Wazuh event details](../screenshots/03-account-discovery/net-localgroup-alert-details.png.png)

## Analysis

The command line shows that the process was listing local
groups. Wazuh captured the executable path and arguments,
providing enough detail to identify the activity.

This was an expected lab test. In a real investigation,
I would check the user, parent process, and nearby events
to determine whether the command was routine or suspicious.

## Result

Wazuh captured process evidence consistent with the test.
This confirms visibility of the activity, but does not show
that a custom detection rule was triggered.
