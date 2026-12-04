# Account Lockout Remediation

## Goal

Fix the account lockout settings flagged by Wazuh and verify
the change.

## Finding

Wazuh check 26006 failed because the account lockout threshold
did not meet the assessment's requirement.

![Failed assessment](../screenshots/07-security-assessment/account-lockout-finding.png.png)

Checked the existing settings with:

```powershell
net accounts
```

![Original settings](../screenshots/07-security-assessment/account-lockout-before-remediation.png.png)

## Changes

Updated the settings:

```powershell
net accounts /lockoutthreshold:5
net accounts /lockoutduration:15
net accounts /lockoutwindow:15
```

An earlier attempt to set the duration to 5 minutes returned
error 87. The command succeeded when set to 15 minutes.

Ran `net accounts` again to confirm the updated values.

![Updated settings](../screenshots/07-security-assessment/account-lockout-after-remediation.png.png)

## Analysis

The original threshold allowed 10 failed attempts, while the
Wazuh check required 5 or fewer, but not zero.

The updated settings matched that threshold and increased
the lockout duration and observation window to 15 minutes.

## Result

Wazuh check 26006 changed from Failed to Passed after the
settings were updated.

This verifies the configuration check passed.

![Passed assessment](../screenshots/07-security-assessment/account-lockout-remediation-verified.png.png)
