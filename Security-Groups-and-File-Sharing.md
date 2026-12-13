# Project 2: Security Groups and File Sharing

## Objective

Configure Active Directory security groups and a shared network folder with role-based access control (RBAC) using Windows Server 2025.

This project simulates a school environment where IT staff, teachers, and students have different levels of access to shared resources.

## Environment

- **Domain Controller:** Windows Server 2025 (DC01)
- **Client:** Windows 11 Enterprise (PC01)
- **Domain:** ad.school.test
- **Server IP:** 192.168.74.10
- **Shared Folder:** C:\SchoolShares\Classroom
- **Network Share:** \\\\DC01\\Classroom

## Configuration Steps

### 1. Active Directory Security Groups

1. Opened **Active Directory Users and Computers** on DC01.
2. Created an organizational unit named `Groups`.
3. Created three Global Security groups:
   - `GG_IT`
   - `GG_Teachers`
   - `GG_Students`
4. Assigned fictional Active Directory users to their respective security groups.
5. Verified group memberships through the **Members** tab.

### 2. Shared Folder Configuration

1. Created the directory `C:\SchoolShares\Classroom`.
2. Created a sample text document named `Welcome.txt`.
3. Opened the Classroom folder's **Properties → Security → Advanced**.
4. Disabled NTFS permission inheritance and converted inherited permissions to explicit permissions.
5. Removed unnecessary broad-access entries while preserving SYSTEM and administrator permissions.
6. Assigned permissions based on Active Directory security group membership.

### 3. NTFS Permissions

| Security Group | Permission |
|---|---|
| GG_IT | Modify |
| GG_Teachers | Modify |
| GG_Students | Read & Execute |
| Domain Admins | Full Control |

### 4. Network Sharing

1. Opened **Properties → Sharing → Advanced Sharing**.
2. Enabled **Share this folder**.
3. Assigned the share name `Classroom`.
4. Removed broad-access permissions such as Everyone.
5. Configured the following SMB share permissions.

| Security Group | Share Permission |
|---|---|
| GG_IT | Change + Read |
| GG_Teachers | Change + Read |
| GG_Students | Read |
| Domain Admins | Full Control |

## Testing and Verification

On PC01, accessed the shared folder using:

`\\DC01\Classroom`

### Student Account Test

1. Signed in using an account belonging to `GG_Students`.
2. Opened the shared folder and read `Welcome.txt`.
3. Attempted to create, modify, and delete files.

**Expected Result:** Students can read files but cannot modify or delete them.

### Teacher Account Test

1. Signed in using an account belonging to `GG_Teachers`.
2. Opened the same shared folder.
3. Created, modified, and deleted a test document.

**Expected Result:** Teachers can read, create, modify, and delete files.

### Permission Verification

Verified NTFS permissions through the folder's Security tab and SMB permissions through Advanced Sharing.

The configuration demonstrates how NTFS and share permissions work together to enforce access restrictions.

## Screenshots

- Active Directory security groups and memberships.
- Classroom folder NTFS permissions.
- Classroom SMB share permissions.
- Student account reading the shared document.
- Student access-denied result.
- Teacher account successfully modifying a test file.

## Skills Demonstrated

- Active Directory Security Group Management
- Role-Based Access Control (RBAC)
- NTFS File Permissions
- SMB Network File Sharing
- Principle of Least Privilege
- Windows Server File Administration
