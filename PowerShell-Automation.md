# Project 3: Active Directory User Provisioning with PowerShell

## Objective

Automate the creation and management of 20 fictional student accounts in Active Directory using PowerShell and a CSV file.

This project simulates a school IT department's student onboarding process, reducing repetitive manual account creation and demonstrating administrative scripting skills.

## Environment

- **Domain Controller:** Windows Server 2025 (DC01)
- **Domain:** ad.school.test
- **Organizational Unit:** Students
- **Security Group:** GG_Students
- **Scripting Language:** PowerShell
- **Input File:** students.csv
- **Automation Script:** Create-Students.ps1

## Configuration Steps

### 1. Create the CSV File

1. Created a working directory named `C:\ADLab`.
2. Generated a CSV file named `students.csv`.
3. Added 20 fictional student records.
4. Included the following columns:
   - FirstName
   - LastName
   - Username

Example CSV data:

```csv
FirstName,LastName,Username
Student,01,student01
Student,02,student02
Student,03,student03
Student,04,student04
Student,05,student05
```

The complete CSV contains 20 fictional students.

### 2. Develop the PowerShell Script

Created a PowerShell script to automate Active Directory account provisioning.

The script performs the following operations:

1. Imports the Active Directory PowerShell module.
2. Reads student information from `students.csv`.
3. Checks whether each username already exists.
4. Generates a unique initial password for each new user.
5. Creates each account in the Students organizational unit.
6. Enables the accounts.
7. Requires password changes at first sign-in.
8. Adds the accounts to `GG_Students`.
9. Displays account creation results.

The script skips existing usernames to help prevent duplicate account creation.

### 3. Execute the Script

Opened PowerShell with administrative privileges on DC01 and ran:

```powershell
cd C:\ADLab
.\Create-Students.ps1
```

The script uses Active Directory cmdlets including:

- `Import-Csv`
- `Get-ADUser`
- `New-ADUser`
- `Add-ADGroupMember`

### 4. Verify Account Creation

Opened **Active Directory Users and Computers → Students** to inspect the newly created accounts.

Used PowerShell to verify student accounts:

```powershell
Get-ADUser -SearchBase "OU=Students,DC=ad,DC=school,DC=test" -Filter * |
    Select-Object Name,SamAccountName,Enabled
```

Verified student security group membership:

```powershell
Get-ADGroupMember -Identity "GG_Students" |
    Select-Object Name,SamAccountName
```

### 5. Account Validation

Verification checklist:

- [ ] 20 fictional student accounts created successfully.
- [ ] All accounts placed in the Students OU.
- [ ] All new accounts enabled.
- [ ] All accounts added to GG_Students.
- [ ] Users required to change passwords at first sign-in.
- [ ] Script skips existing usernames when executed again.

## Security Considerations

- Used fictional student data only.
- Generated unique initial passwords.
- Avoided storing passwords in the GitHub repository.
- Assigned student accounts to a security group without granting unnecessary administrative privileges.
- Used account existence checks to prevent duplicate provisioning.

## Screenshots

- CSV file containing fictional student data.
- PowerShell provisioning script.
- Script execution output.
- Active Directory Students OU after provisioning.
- Student security group membership verification.

## Skills Demonstrated

- PowerShell Scripting and Automation
- Active Directory User Provisioning
- CSV Data Import and Processing
- Security Group Management
- Identity and Access Management (IAM)
- Account Lifecycle Administration
- Administrative Task Automation
