# Active-Directory-Homelab-2025

## Overview

Created a virtualized Active Directory environment using Windows Server 2025 and Windows 11 Enterprise in VMware Workstation. The lab simulates a small school network for practicing Windows Server administration, Active Directory, DNS, Group Policy, and domain management.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation |
| Domain Controller | Windows Server 2025 (DC01) |
| Client Workstation | Windows 11 Enterprise (PC01) |
| Active Directory Domain | ad.school.test |
| Domain Controller IP | 192.168.74.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.74.2 |
| DNS Server | 192.168.74.10 |
| Virtual Network | VMnet8 (NAT) |
| Network Subnet | 192.168.74.0/24 |

## 1. Virtual Machine Installation

1. Installed VMware Workstation.
2. Created a Windows Server 2025 virtual machine.
3. Created a Windows 11 Enterprise virtual machine.
4. Configured both virtual machines to use VMware's VMnet8 NAT network.

## 2. Network Configuration

1. Opened VMware's Virtual Network Editor.
2. Configured VMnet8 with NAT networking using the `192.168.74.0/24` subnet.
3. Assigned Windows Server a static IP address:
   - IP Address: `192.168.74.10`
   - Subnet Mask: `255.255.255.0`
   - Gateway: `192.168.74.2`
   - Preferred DNS: `192.168.74.10`
4. Verified connectivity by pinging the VMware gateway (`192.168.74.2`) and an external address (`1.1.1.1`).

## 3. Active Directory Domain Controller Setup

1. Renamed Windows Server to `DC01`.
2. Opened **Server Manager → Manage → Add Roles and Features**.
3. Installed **Active Directory Domain Services (AD DS)**.
4. Promoted the server to a domain controller.
5. Selected **Add a new forest**.
6. Created the domain `ad.school.test`.
7. Enabled DNS Server and Global Catalog during configuration.
8. Restarted the server to complete domain controller installation.

## 4. Active Directory Organizational Structure

1. Opened **Server Manager → Tools → Active Directory Users and Computers**.
2. Expanded the `ad.school.test` domain.
3. Created organizational units (OUs) to organize domain resources:
   - IT
   - Teachers
   - Students
   - Workstations
4. Created fictional Active Directory user accounts for testing, including `john.smith`.

## 5. Windows 11 Domain Join

1. Configured the Windows 11 VM to use the same VMware NAT network as DC01.
2. Assigned `192.168.74.10` as the client's preferred DNS server.
3. Verified network and domain connectivity using `ping` and `nslookup`.
4. Opened **System Properties → Computer Name → Change**.
5. Selected **Domain** and entered `ad.school.test`.
6. Authenticated using domain administrator credentials.
7. Restarted Windows 11 and signed in using an Active Directory user account.
8. Verified that `PC01` appeared in Active Directory Users and Computers.

## 6. Initial Verification

Used the following commands to verify the environment:

```powershell
# Check IP configuration
ipconfig /all

# Test domain controller connectivity
ping 192.168.74.10

# Verify domain DNS resolution
nslookup ad.school.test

# Locate the domain controller
nltest /dsgetdc:ad.school.test

# Verify logged-in domain identity
whoami

# Check applied Group Policies
gpresult /r
```

## Result

Established a functional Windows Server 2025 Active Directory lab with centralized domain authentication, DNS services, organizational units, user accounts, and a domain-joined Windows 11 Enterprise workstation.

The environment provides the foundation for additional projects involving Group Policy management, role-based access control, SMB network shares, PowerShell automation, and IT troubleshooting.



## Projects

### 1. Group Policy Configuration
Configured a GPO to automatically lock Windows 11
workstations after 10 minutes of inactivity.

[View Project](Group-Policy/README.md)

### 2. Security Groups and File Sharing
Implemented role-based access control using Active
Directory security groups, NTFS permissions, and SMB
network shares.

[View Project](Security-Groups-and-File-Sharing/README.md)

### 3. PowerShell Automation
Automated the provisioning of 20 fictional student
accounts using PowerShell and CSV imports.

[View Project](PowerShell-Automation/README.md)
  
