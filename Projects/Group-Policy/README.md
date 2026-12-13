# Project 1: Group Policy Configuration

## Objective

Configure a Group Policy Object (GPO) in Windows Server 2025 to automatically lock domain-joined Windows 11 Enterprise workstations after 10 minutes of inactivity.

This simulates a security policy commonly implemented in enterprise and educational environments to prevent unauthorized access to unattended computers.

## Environment

- **Domain Controller:** Windows Server 2025 (DC01)
- **Client:** Windows 11 Enterprise (PC01)
- **Domain:** ad.school.test
- **Target OU:** Workstations
- **GPO Name:** Workstation - 10 Minute Auto Lock

## Configuration Steps

1. Opened **Server Manager → Tools → Group Policy Management** on DC01.
2. Created a `Workstations` organizational unit (OU) in Active Directory.
3. Moved the domain-joined Windows 11 computer (PC01) into the Workstations OU.
4. Right-clicked the Workstations OU and selected **Create a GPO in this domain, and Link it here**.
5. Named the GPO `Workstation - 10 Minute Auto Lock`.
6. Edited the GPO and navigated to:

   **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**

7. Opened **Interactive logon: Machine inactivity limit**.
8. Enabled the policy setting and configured the inactivity limit to **600 seconds (10 minutes)**.
9. Saved the configuration.

## Applying and Verifying the Policy

On PC01, opened PowerShell as Administrator and executed:

```powershell
gpupdate /force
```

Checked applied computer policies:

```powershell
gpresult /r /scope computer
```

Verified the configured inactivity timeout using:

```powershell
Get-ItemPropertyValue -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name InactivityTimeoutSecs
```

The expected value is `600`.

## Testing

To validate the configuration:

1. Signed in to PC01 using a domain user account.
2. Left the workstation idle for 10 minutes.
3. Checked whether Windows automatically locked the session.
4. Attempted to unlock the workstation using the domain account password.

**Expected Result:** Windows automatically locks after approximately 10 minutes of inactivity and requires authentication to regain access.

## Screenshots

Add screenshots demonstrating:

- The GPO linked to the Workstations OU.
- The configured Machine inactivity limit of 600 seconds.
- The Group Policy Results or `gpresult` output on PC01.
- The registry value confirming the inactivity timeout.

## Skills Demonstrated

- Active Directory Group Policy Management
- Organizational Unit (OU) Administration
- Windows Endpoint Security
- Centralized Security Policy Enforcement
- Group Policy Troubleshooting and Verification
