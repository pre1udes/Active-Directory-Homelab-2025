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
<img width="1054" height="491" alt="GPM1" src="https://github.com/user-attachments/assets/dfcce25e-f0f3-4624-9c37-6d2d9034d217" />
<img width="977" height="177" alt="image" src="https://github.com/user-attachments/assets/c458a61a-7ff0-4f69-a802-229b93052ae1" />

- The configured Machine inactivity limit of 600 seconds.
<img width="1099" height="562" alt="GPM3" src="https://github.com/user-attachments/assets/75d5acf8-f40f-4670-817b-8e7a3271a201" />

- The Group Policy Results or `gpresult` output on PC01.
- The registry value confirming the inactivity timeout.
<img width="977" height="177" alt="GPM4" src="https://github.com/user-attachments/assets/d23dcb40-86ef-4c18-8d7b-d91e76cb9458" />


## Skills Demonstrated

- Active Directory Group Policy Management
- Organizational Unit (OU) Administration
- Windows Endpoint Security
- Centralized Security Policy Enforcement
- Group Policy Troubleshooting and Verification
