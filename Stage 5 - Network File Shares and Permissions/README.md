<a name="top"></a>

# Stage 5 — Network File Shares and Permissions

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Environment Configuration](#2-environment-configuration)
- [3. Technologies Used](#3-technologies-used)
- [4. Step-by-Step Implementation](#4-step-by-step-implementation)
  - [Step 1: Create Network Share Folders](#step-1-create-network-share-folders)
  - [Step 2: Configure Read-Only Share Permissions](#step-2-configure-read-only-share-permissions)
  - [Step 3: Configure Write Access Share Permissions](#step-3-configure-write-access-share-permissions)
  - [Step 4: Configure Restricted Share Permissions](#step-4-configure-restricted-share-permissions)
  - [Step 5: Connect to Network Shares and Test Employee Access](#step-5-connect-to-network-shares-and-test-employee-access)
  - [Step 6: Create the Accountants Security Group](#step-6-create-the-accountants-security-group)
  - [Step 7: Configure Accounting Share Permissions](#step-7-configure-accounting-share-permissions)
  - [Step 8: Test Accounting Share Access Before Group Membership](#step-8-test-accounting-share-access-before-group-membership)
  - [Step 9: Assign Employee Security Group Membership](#step-9-assign-employee-security-group-membership)
  - [Step 10: Verify Accounting Share Access After Group Membership](#step-10-verify-accounting-share-access-after-group-membership)
  - [Step 11: Verify SMB and NTFS Permissions Using PowerShell](#step-11-verify-smb-and-ntfs-permissions-using-powershell)
  - [Step 12: Validate Effective Network Share Permissions](#step-12-validate-effective-network-share-permissions)
- [5. Final Results](#5-final-results)

---
## 1. Project Overview

This project represents Stage 5 of the A&J Market IT Infrastructure Lab, a simulated enterprise IT environment designed to demonstrate practical Windows Server administration, Active Directory management, network configuration, and IT support skills.

Building upon the infrastructure, Active Directory, account security, and DNS configurations established in the previous stages, this project focuses on configuring, managing, and troubleshooting network file shares within a Windows Server 2025 Active Directory domain environment hosted in Microsoft Azure.

Four network share folders were configured on the domain controller (AZ-DC01) to demonstrate different levels of employee access:

- **read-access:** Read-only network access for domain users.
- **write-access:** Network access with file creation and modification capabilities for domain users.
- **no-access:** Restricted network access for domain administrators.
- **accounting:** Department-specific network access controlled through an Active Directory security group.

A Windows 11 domain-joined client (AZ-CLIENT01) was used to simulate an employee workstation and validate network share accessibility, permission enforcement, and security group membership.

This project also demonstrates the relationship between Server Message Block (SMB) share permissions and New Technology File System (NTFS) permissions, including how these permission layers work together to determine effective network access.

### Project Objectives

- Create and configure four network share folders on Windows Server 2025.
- Configure SMB share permissions for different levels of employee access.
- Establish network connectivity between the domain controller and client workstation.
- Verify read-only, write, and restricted network share access.
- Create a Global Security group in Active Directory.
- Configure department-specific access using security group membership.
- Demonstrate access denial before an employee receives authorized group membership.
- Verify successful accounting share access after group membership is assigned.
- Inspect SMB and NTFS permissions using PowerShell.
- Verify employee identity and active security group membership.
- Test SMB connectivity over TCP port 445.
- Validate file creation, modification, reading, and deletion capabilities.
- Demonstrate practical file access troubleshooting and permission verification.

### Business Scenario

A&J Market requires a centralized file-sharing solution that allows employees to access shared business resources while restricting sensitive departmental information to authorized personnel.

General employees require read-only access to certain shared resources and write access to collaborative folders. Administrative resources must remain restricted, while accounting resources should be accessible over the network only to authorized members of the accounting department.

This lab simulates these business requirements using Windows Server file sharing, Active Directory security groups, and permission-based access control.

### Documentation Note

This project includes 40 screenshots consisting of 19 original implementation screenshots and 21 supplementary configuration and verification screenshots.

The original screenshots document the initial folder creation, share configuration, security group administration, and employee access testing.

The supplementary screenshots provide additional evidence of the existing environment configuration, SMB share permissions, NTFS permissions, Active Directory security group membership, network connectivity, and repeated employee access tests using PowerShell.

Supplementary screenshots are identified throughout the documentation to distinguish later verification activities from the original implementation process.

Although the configured SMB permissions successfully restricted network access during testing, supplementary NTFS permission inspection identified broader filesystem permissions assigned to Authenticated Users.

These findings are documented to accurately demonstrate the distinction between share-level restrictions and filesystem-level security, as well as opportunities for further security hardening in a production environment.

[Back to Top](#top)

---
## 2. Environment Configuration

### Infrastructure Configuration

| Component | Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Resource Group | rg-ad-infrastructure |
| Region | East US 2 |
| Virtual Network | net-corp-network |
| Virtual Network Address Space | 10.0.0.0/16 |
| Subnet | default |
| Subnet Address Range | 10.0.0.0/24 |
| Active Directory Domain | corp.ajmarket.test |
| NetBIOS Domain Name | CORP |
| Remote Access Tool | Windows App for macOS |

### Domain Controller Configuration

| Component | Configuration |
|---|---|
| Hostname | AZ-DC01 |
| Operating System | Windows Server 2025 Datacenter |
| Server Roles | Active Directory Domain Services, DNS, File Sharing |
| Private IPv4 Address | 10.0.0.4 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.0.1 |
| DNS Servers | ::1 and 127.0.0.1 |
| Primary DNS Suffix | corp.ajmarket.test |
| Administrator Account | CORP\john_admin |

The domain controller provides centralized authentication, DNS resolution, Active Directory security group management, and network file-sharing services.

#### Domain Controller Network Configuration Verification

The following command was executed in an elevated Windows PowerShell session on AZ-DC01:

```powershell
ipconfig /all
```

![Domain controller network configuration](./screenshots/20-Domain-Controller-Network-Configuration.png)

*Supplementary Screenshot 20: Verification of the domain controller hostname, private IPv4 address, subnet mask, default gateway, DNS suffix, and DNS server configuration.*

The output confirms that AZ-DC01 is configured with the private IPv4 address 10.0.0.4 and uses its own DNS service through the IPv4 and IPv6 loopback addresses.

Although DHCP is enabled within the Windows operating system, the domain controller's private IPv4 address is configured with a static allocation at the Azure network interface level.

### Client Workstation Configuration

| Component | Configuration |
|---|---|
| Hostname | AZ-CLIENT01 |
| Operating System | Windows 11 Pro |
| Private IPv4 Address | 10.0.0.5 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.0.1 |
| DNS Server | 10.0.0.4 |
| Primary DNS Suffix | corp.ajmarket.test |
| Domain Membership | corp.ajmarket.test |
| Test Employee Account | CORP\qip.tese |

The client workstation represents an employee computer within the A&J Market domain environment. It was used to test network connectivity, employee authentication, security group membership, and effective network share permissions.

#### Client Workstation Network Configuration Verification

The following command was executed in an elevated Windows PowerShell session on AZ-CLIENT01:

```powershell
ipconfig /all
```

![Client workstation network configuration](./screenshots/21-Client-Network-Configuration.png)

*Supplementary Screenshot 21: Verification of the client workstation hostname, private IPv4 address, subnet mask, default gateway, DNS suffix, and DNS server configuration.*

The output confirms that AZ-CLIENT01 is configured to use AZ-DC01 at 10.0.0.4 as its DNS server.

Both virtual machines are located within the same Azure subnet, allowing communication between the client workstation and domain controller when permitted by the applicable network and host firewall rules.

### Active Directory Account Configuration

| Account | Username | Purpose |
|---|---|---|
| Domain Administrator | CORP\john_admin | Server administration, share configuration, and security group management |
| Qip Tese | CORP\qip.tese | Employee authentication and network share permission testing |

Separate administrator and employee accounts were used to distinguish administrative configuration activities from standard employee access testing.

### Network Share Configuration

The following four folders were configured on AZ-DC01 during the project.

| Share Name | Local Folder Path | Network Path |
|---|---|---|
| read-access | `C:\read-access` | `\\AZ-DC01\read-access` |
| write-access | `C:\write-access` | `\\AZ-DC01\write-access` |
| no-access | `C:\no-access` | `\\AZ-DC01\no-access` |
| accounting | `C:\accounting` | `\\AZ-DC01\accounting` |

### Final SMB Share Permission Configuration

| Network Share | Authorized Group | Access Control Type | Share Permission |
|---|---|---|---|
| read-access | CORP\Domain Users | Allow | Read |
| write-access | CORP\Domain Users | Allow | Change |
| no-access | CORP\Domain Admins | Allow | Change |
| accounting | CORP\ACCOUNTANTS | Allow | Change |

These settings represent the final SMB share permissions verified during supplementary testing.

The Change permission allows file creation, modification, and deletion when the underlying NTFS permissions also permit those operations.

The no-access share restricts ordinary employee network access by granting share permissions to Domain Admins rather than Domain Users.

### Active Directory Security Group Configuration

| Component | Configuration |
|---|---|
| Group Name | ACCOUNTANTS |
| Domain Group | CORP\ACCOUNTANTS |
| Group Category | Security |
| Group Scope | Global |
| Organizational Unit | _ADMINS |
| Assigned Employee | Qip Tese |
| Employee Username | qip.tese |
| Associated Network Share | accounting |

The ACCOUNTANTS security group was created to demonstrate department-specific access control through Active Directory group membership.

Rather than assigning accounting share permissions directly to individual employees, permissions were assigned to the security group.

### Network Communication Configuration

| Component | Configuration |
|---|---|
| File Sharing Protocol | Server Message Block (SMB) |
| Transport Protocol | TCP |
| SMB Port | 445 |
| Source Workstation | AZ-CLIENT01 (10.0.0.5) |
| Destination Server | AZ-DC01 (10.0.0.4) |
| Network Access Method | Universal Naming Convention (UNC) paths |

SMB connectivity was verified during supplementary testing using PowerShell.

### Permission Configuration Considerations

Effective network file access is determined by the combination of SMB share permissions and NTFS filesystem permissions.

Although the SMB share permissions successfully enforced the intended network access restrictions during testing, supplementary NTFS inspection identified broader Modify permissions assigned to Authenticated Users.

These findings are documented in the implementation and verification sections of this project.

In a production environment, both SMB and NTFS permissions should be configured according to the principle of least privilege to prevent unintended access through alternative access methods.

[Back to Top](#top)

---
## 3. Technologies Used

### Infrastructure and Operating Systems

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure hosting the virtual machines |
| Windows Server 2025 Datacenter | Domain controller and network file-sharing server |
| Windows 11 Pro | Domain-joined employee workstation used for access testing |
| Azure Virtual Network | Provides private network communication between virtual machines |
| Windows App for macOS | Remote Desktop access to the Windows virtual machines |

### Network Services and Security Technologies

| Technology | Purpose |
|---|---|
| Active Directory Domain Services (AD DS) | Centralized domain authentication and security group management |
| Domain Name System (DNS) | Hostname resolution within the domain environment |
| Server Message Block (SMB) | Provides network file-sharing services |
| NTFS | Provides filesystem-level access control |
| TCP Port 445 | Supports direct SMB network communication |
| Active Directory Security Groups | Controls access to shared resources through group membership |
| Universal Naming Convention (UNC) | Provides standardized network paths to shared resources |
| Access Control Lists (ACLs) | Defines permissions assigned to users and security groups |

### Administrative Tools

| Tool | Purpose |
|---|---|
| Server Manager | Windows Server administration |
| Active Directory Users and Computers (ADUC) | Security group creation and employee membership management |
| Windows File Explorer | Folder creation, network share configuration, and access testing |
| Advanced Sharing | Configures SMB shares and share-level permissions |
| Windows PowerShell | Command-line administration, permission inspection, and verification |
| Windows Terminal | Command-line interface used on the client workstation |

### PowerShell and Command-Line Tools

The following commands were used during supplementary configuration verification and employee access testing.

| Command | Purpose |
|---|---|
| `ipconfig /all` | Displays detailed network adapter and DNS configuration |
| `Get-SmbShare` | Displays configured SMB network shares |
| `Get-SmbShareAccess` | Displays share-level access control entries |
| `icacls` | Displays NTFS filesystem permissions |
| `Get-ADGroup` | Verifies Active Directory security group properties |
| `Get-ADGroupMember` | Displays members of an Active Directory group |
| `whoami` | Verifies the currently authenticated user |
| `whoami /groups` | Displays security groups associated with the current user access token |
| `Test-NetConnection` | Tests network connectivity to a specified host and TCP port |
| `Test-Path` | Checks whether a specified file or directory path is accessible and exists |
| `Get-ChildItem` | Lists accessible files and directories |
| `New-Item` | Creates test files to verify write permissions |
| `Set-Content` | Writes content to a test file |
| `Get-Content` | Reads file contents to verify successful modification |
| `Remove-Item` | Deletes temporary test files |
| `Format-Table` | Organizes command output into readable tables |
| `Format-List` | Displays selected object properties in list format |
| `ForEach-Object` | Executes permission verification commands against multiple network shares |

### Security and Access Control Concepts

| Concept | Application in This Project |
|---|---|
| Centralized Authentication | Authenticates domain users through Active Directory |
| Group-Based Access Control | Assigns network share permissions to security groups instead of individual users |
| Role-Based Access Control (RBAC) | Demonstrates department-specific access through the ACCOUNTANTS security group |
| Least Privilege | Restricts network share access according to employee responsibilities |
| SMB Share Permissions | Controls access when users connect to shared folders over the network |
| NTFS Permissions | Controls access to files and folders at the filesystem level |
| Effective Network Permissions | Determines permitted network operations through the combined application of SMB and NTFS permissions |
| Access Tokens | Represents authenticated user identity and active security group membership |
| Permission Troubleshooting | Identifies whether access failures are related to connectivity, authentication, or authorization |
| Security Hardening | Identifies opportunities to reduce unnecessary filesystem permissions |

### SMB Share Permission Levels

| Permission | Description |
|---|---|
| Read | Allows users to view and read accessible files and folders |
| Change | Allows reading, creating, modifying, and deleting files when permitted by NTFS permissions |
| Full Control | Includes Change permissions and additional permission-management capabilities, subject to NTFS permissions |

The network shares in this project use Read and Change permissions to demonstrate different levels of network access.

### Verification Methodology

The project uses both graphical administration tools and command-line verification to demonstrate configuration accuracy and effective employee access.

The original implementation was documented using Windows File Explorer, Advanced Sharing, and Active Directory Users and Computers.

Supplementary verification was performed using PowerShell to inspect the existing configuration and repeat network access tests.

The verification process included:

1. Confirming server and client network configuration.
2. Inspecting the configured SMB network shares.
3. Reviewing share-level access control entries.
4. Inspecting NTFS filesystem permissions.
5. Verifying Active Directory security group properties.
6. Confirming employee security group membership.
7. Verifying the authenticated employee identity and access token.
8. Testing SMB connectivity over TCP port 445.
9. Testing authorized and unauthorized network share access.
10. Verifying file creation, modification, reading, and deletion.
11. Removing temporary files created during supplementary testing.

This methodology demonstrates how IT support professionals and system administrators can combine graphical tools and command-line utilities to investigate file-sharing and permission-related issues.

[Back to Top](#top)

---
## 4. Step-by-Step Implementation

### Step 1: Create Network Share Folders

#### Objective

Create four directories on the Windows Server 2025 domain controller (AZ-DC01) to serve as the foundation for configuring and testing different levels of network file access.

Each directory represents a different access control scenario within the simulated A&J Market business environment.

#### Implementation

**1. Connect to the Domain Controller**

Signed in to AZ-DC01 to perform the folder creation and administrative configuration tasks.

**2. Open File Explorer**

Opened Windows File Explorer and navigated to the root of the C: drive.

**3. Initiate Folder Creation**

Right-clicked an empty area within File Explorer and selected **New → Folder**.

![Creating a new folder in File Explorer](./01-File-Explorer-Create-New-Folder.png)

*Original Screenshot 01: Initiating the creation of a new directory using the Windows File Explorer context menu on AZ-DC01.*

**4. Create the Required Folders**

Created the following four directories:

| Folder Name | Local Directory Path | Intended Purpose |
|---|---|---|
| read-access | `C:\read-access` | Provide read-only network access to domain users |
| write-access | `C:\write-access` | Allow domain users to create and modify shared files |
| no-access | `C:\no-access` | Restrict network access to authorized administrators |
| accounting | `C:\accounting` | Provide department-specific access through an Active Directory security group |

**5. Verify Folder Creation**

Confirmed that all four directories appeared in the root of the C: drive.

![Four network share folders created](./02-Four-Network-Share-Folders-Created.png)

*Original Screenshot 02: Verification that the read-access, write-access, no-access, and accounting directories were successfully created on AZ-DC01.*

#### Technical Explanation

Creating local directories establishes the filesystem locations that will subsequently be published as SMB network shares.

A local directory and a network share are separate concepts.

| Component | Description |
|---|---|
| Local Directory | A filesystem location used to store files and subdirectories |
| SMB Network Share | A published resource that allows authorized users to access a directory over the network |
| Share Permissions | Controls access through the published SMB network share |
| NTFS Permissions | Controls access to files and directories at the filesystem level |

Creating a directory does not automatically make it available as an SMB network share.

Each directory must be configured for network sharing, and appropriate access permissions must be assigned before employees can access it through a UNC network path.

#### Business Application

The four directories simulate different resource access requirements within A&J Market.

The read-access directory represents shared resources such as employee policies and reference documents.

The write-access directory represents collaborative resources that employees may need to create or update.

The no-access directory represents administrative resources that should not be accessible to ordinary employees through the network share.

The accounting directory represents departmental resources that require authorization through security group membership.

#### Verification Summary

| Verification Item | Result |
|---|---|
| Domain Controller Access | Successful |
| File Explorer Access | Successful |
| C: Drive Accessibility | Successful |
| read-access Directory Creation | Successful |
| write-access Directory Creation | Successful |
| no-access Directory Creation | Successful |
| accounting Directory Creation | Successful |
| Total Directories Created | 4 |

#### Expected Result

All four directories should exist within the root of the C: drive on AZ-DC01 and be available for subsequent SMB share configuration.

#### Implementation Result

Successfully created four directories on AZ-DC01 to support the network file-sharing and access control exercises.

The directories established the foundation for configuring read-only access, write access, restricted access, and department-specific security group permissions.

At this stage, directory creation was verified. SMB share configuration and effective employee access are addressed in the following implementation steps.

[Back to Top](#top)

---
### Step 2: Configure Read-Only Share Permissions

#### Objective

Configure the read-access directory as an SMB network share that allows domain users to access and read shared resources without granting permission to create, modify, or delete files through the network share.

#### Implementation

**1. Locate the Read-Access Directory**

On AZ-DC01, opened Windows File Explorer and navigated to the root of the C: drive.

Located the following directory:

`C:\read-access`

**2. Open Folder Properties**

Right-clicked the read-access folder and selected **Properties**.

Navigated to the **Sharing** tab and selected **Advanced Sharing**.

**3. Enable Network Sharing**

Enabled the **Share this folder** option and configured the share name as read-access.

![Read-access Advanced Sharing configuration](./03-Read-Access-Advanced-Sharing.png)

*Original Screenshot 03: Advanced Sharing configuration for the read-access directory on AZ-DC01.*

**4. Configure Share Permissions**

Opened the **Permissions** dialog within Advanced Sharing and configured permissions for the Domain Users security group.

The following share permissions were configured:

| Permission | Allow | Deny |
|---|---|---|
| Full Control | Unchecked | Unchecked |
| Change | Unchecked | Unchecked |
| Read | Checked | Unchecked |

![Domain Users read-only share permissions](./04-Read-Access-Domain-Users-Permissions.png)

*Original Screenshot 04: SMB share permission configuration granting Domain Users Read access to the read-access network share.*

**5. Apply and Save the Configuration**

Applied the permission settings and saved the Advanced Sharing configuration.

The directory was made available through the following UNC network path:

`\\AZ-DC01\read-access`

#### Share Configuration Summary

| Configuration Item | Value |
|---|---|
| Hosting Server | AZ-DC01 |
| Local Directory | `C:\read-access` |
| Share Name | read-access |
| Network Path | `\\AZ-DC01\read-access` |
| Authorized Security Group | CORP\Domain Users |
| Access Control Type | Allow |
| SMB Share Permission | Read |

#### Technical Explanation

SMB share permissions determine which operations users are authorized to perform when accessing a published directory over the network.

The Read share permission allows authorized users to browse directories and read accessible files when the underlying NTFS permissions also permit those operations.

The Read permission does not authorize file creation, modification, or deletion through the network share.

| Network Operation | Intended Result |
|---|---|
| Open the Shared Folder | Allowed |
| Browse Folder Contents | Allowed |
| Read Existing Files | Allowed |
| Create New Files | Not Allowed |
| Modify Existing Files | Not Allowed |
| Delete Existing Files | Not Allowed |

Leaving Change and Full Control unchecked is different from explicitly assigning a Deny permission.

In this configuration, Domain Users were granted Read access without being granted additional share permissions.

#### SMB and NTFS Permission Relationship

Effective network access depends on both SMB share permissions and NTFS filesystem permissions.

Supplementary NTFS verification later identified that Authenticated Users had Modify permissions on the underlying read-access directory.

However, the more restrictive SMB Read permission limited ordinary domain users to read-only access through this network share.

This demonstrates that broader NTFS permissions do not automatically grant write access through an SMB share when the share permissions restrict those operations.

The underlying NTFS permissions would require additional hardening if read-only restrictions were also required through other access methods.

Detailed SMB and NTFS permission inspection is documented in Step 11.

#### Business Application

Within the simulated A&J Market environment, a read-only network share could be used to distribute resources such as:

- Employee handbooks.
- Company policies and procedures.
- Training materials.
- Standard operating procedures.
- General reference documents.

Employees could access these resources without being authorized to modify or delete them through the read-only network share.

#### Expected Result

A standard domain user should be able to access the read-access network share and browse permitted resources.

Attempts to create, modify, or delete files through the share should be restricted.

#### Implementation Result

Successfully configured the read-access directory as an SMB network share with Read permissions assigned to the Domain Users security group.

Subsequent employee access testing confirmed that the shared directory was accessible while attempts to create files were denied.

Original employee access testing is documented in Step 5, with additional PowerShell verification documented in Step 12.

[Back to Top](#top)

---
### Step 3: Configure Write Access Share Permissions

#### Objective

Configure the write-access directory as an SMB network share that allows domain users to read, create, modify, and delete shared files without granting unnecessary administrative control.

This configuration simulates a collaborative network resource within the A&J Market business environment.

#### Implementation

**1. Locate the Write-Access Directory**

On AZ-DC01, opened Windows File Explorer and located the following directory:

`C:\write-access`

**2. Open Folder Properties**

Right-clicked the write-access folder and selected **Properties**.

Navigated to the **Sharing** tab and selected **Advanced Sharing**.

**3. Enable Network Sharing**

Enabled the **Share this folder** option and configured the share name as write-access.

**4. Configure Share Permissions**

Opened the **Permissions** dialog and configured the Domain Users security group to allow Change and Read permissions.

The following SMB share permissions were configured:

| Permission | Allow |
|---|---|
| Full Control | Not Granted |
| Change | Granted |
| Read | Granted |

![Domain Users write-access share permissions](./05-Write-Access-Domain-Users-Permissions.png)

*Original Screenshot 05: SMB share permission configuration granting Domain Users Change and Read permissions to the write-access network share.*

**5. Apply and Save the Configuration**

Applied the permission settings and saved the Advanced Sharing configuration.

The directory was made available through the following UNC network path:

`\\AZ-DC01\write-access`

#### Share Configuration Summary

| Configuration Item | Value |
|---|---|
| Hosting Server | AZ-DC01 |
| Local Directory | `C:\write-access` |
| Share Name | write-access |
| Network Path | `\\AZ-DC01\write-access` |
| Authorized Security Group | CORP\Domain Users |
| Access Control Type | Allow |
| SMB Share Permission | Change |

#### Technical Explanation

The SMB Change permission allows authorized users to perform additional file operations beyond those permitted by the Read permission.

When supported by the underlying NTFS permissions, users with Change access can browse directories, read files, create new files, modify existing files, and delete files.

The following table compares the intended network access capabilities of the read-access and write-access shares.

| Network Operation | read-access | write-access |
|---|---|---|
| Open Shared Folder | Allowed | Allowed |
| Browse Folder Contents | Allowed | Allowed |
| Read Existing Files | Allowed | Allowed |
| Create New Files | Restricted | Allowed |
| Modify Existing Files | Restricted | Allowed |
| Delete Existing Files | Restricted | Allowed |
| Full Control Share Permission | Not Granted | Not Granted |

These expected capabilities depend on the combined SMB and NTFS permissions applicable to the authenticated user.

#### SMB and NTFS Permission Relationship

Supplementary NTFS permission inspection identified that Authenticated Users had Modify permissions on both the read-access and write-access directories.

Although the two directories had identical displayed NTFS permissions, their SMB share permissions differed.

| Permission Layer | read-access | write-access |
|---|---|---|
| SMB Share Permission for Domain Users | Read | Change |
| NTFS Permission for Authenticated Users | Modify | Modify |
| Intended Effective Network Access | Read-Only | Read and Modify |

This configuration demonstrates how different SMB share permissions can produce different effective network access levels even when the underlying NTFS permissions are identical.

Detailed permission inspection is documented in Step 11.

#### Business Application

Within the simulated A&J Market environment, a write-access network share could support collaborative employee activities such as:

- Creating and updating inventory spreadsheets.
- Maintaining shared operational documents.
- Collaborating on store reports.
- Updating employee schedules.
- Managing general departmental resources.

Employees could collaborate on shared files without being granted Full Control at the SMB share level.

In a production environment, access to collaborative resources should be assigned to appropriate security groups according to business requirements and the principle of least privilege.

#### Expected Result

A standard domain user should be able to access the write-access network share and perform file operations permitted by the combined SMB and NTFS permissions.

File creation, modification, and deletion should be permitted when the applicable filesystem permissions allow those operations.

#### Implementation Result

Successfully configured the write-access directory as an SMB network share with Change and Read permissions assigned to the Domain Users security group.

Original employee access testing subsequently confirmed successful file creation within the network share.

Supplementary PowerShell testing also confirmed successful file creation and deletion using the standard employee account.

Original employee access testing is documented in Step 5, while supplementary PowerShell verification is documented in Step 12.

[Back to Top](#top)

---
### Step 4: Configure Restricted Share Permissions

#### Objective

Configure the no-access directory as a restricted SMB network share intended for authorized domain administrators.

This configuration demonstrates how network share permissions can prevent standard employees from accessing administrative resources within the A&J Market domain environment.

#### Implementation

**1. Locate the No-Access Directory**

On AZ-DC01, opened Windows File Explorer and located the following directory:

`C:\no-access`

**2. Open Folder Properties**

Right-clicked the no-access folder and selected **Properties**.

Navigated to the **Sharing** tab and selected **Advanced Sharing**.

**3. Configure Network Sharing**

Configured the directory for network sharing using the share name no-access.

**4. Configure Administrative Share Permissions**

Opened the **Permissions** dialog within Advanced Sharing and reviewed the permissions assigned to the Domain Admins security group.

The intended share permission configuration was as follows:

| Permission | Allow |
|---|---|
| Full Control | Not Granted |
| Change | Granted |
| Read | Granted |

Unlike the read-access and write-access network shares, the no-access share was configured for administrative access rather than general Domain Users access.

![Restricted folder administrator permissions](./11-No-Access-Administrator-Permissions.png)

*Original Screenshot 11: Administrative share permission configuration for the restricted no-access network share.*

**5. Apply and Save the Configuration**

Saved the share permission configuration.

The restricted directory was published through the following UNC network path:

`\\AZ-DC01\no-access`

#### Share Configuration Summary

| Configuration Item | Value |
|---|---|
| Hosting Server | AZ-DC01 |
| Local Directory | `C:\no-access` |
| Share Name | no-access |
| Network Path | `\\AZ-DC01\no-access` |
| Authorized Security Group | CORP\Domain Admins |
| Access Control Type | Allow |
| SMB Share Permission | Change |
| Standard Employee Network Access | Restricted |

#### Technical Explanation

Active Directory security groups allow administrators to control access to shared resources according to organizational responsibilities.

The Domain Admins security group is a privileged Active Directory group intended for domain administration.

By granting SMB share permissions to Domain Admins instead of Domain Users, the no-access network share demonstrates how access can be restricted to an authorized administrative group.

A user does not need to receive an explicit Deny permission to be prevented from accessing a network share.

If the authenticated user does not have an applicable Allow permission through their account or security group memberships, access can be denied.

This distinction is important when configuring and troubleshooting Windows access control.

#### Comparison of Network Share Permissions

| Network Share | Authorized Group | SMB Permission | Intended Employee Access |
|---|---|---|---|
| read-access | Domain Users | Read | Read-Only |
| write-access | Domain Users | Change | Read and Modify |
| no-access | Domain Admins | Change | Access Denied |

These three network shares demonstrate different levels of access based on the permissions assigned to Active Directory security groups.

#### SMB and NTFS Permission Relationship

Supplementary NTFS permission inspection identified broader filesystem permissions on the underlying no-access directory.

Although standard domain users were prevented from accessing the directory through the configured SMB share, the underlying NTFS permissions were not independently restricted to administrators.

The successful network access restriction was therefore dependent on the configured SMB share permissions.

In a production environment, both SMB and NTFS permissions should be configured to enforce the intended administrative access restrictions.

Restricting only the SMB share does not necessarily prevent access through other filesystem access methods.

Detailed SMB and NTFS permission inspection is documented in Step 11.

#### Business Application

Within the simulated A&J Market environment, a restricted administrative network share could be used to store resources such as:

- Internal IT administration documentation.
- Infrastructure configuration records.
- Administrative procedures.
- System maintenance documentation.
- Restricted operational resources.

In a production environment, access to these resources should be assigned to dedicated administrative security groups based on specific job responsibilities.

Membership in Domain Admins should not be granted solely to provide access to shared files.

#### Expected Result

An authorized administrator should have access to the no-access network share when permitted by the applicable SMB and NTFS permissions.

A standard domain employee without the required administrative group membership should receive an access-denied message when attempting to open the network share.

#### Implementation Result

Successfully configured the no-access network share to demonstrate restricted administrative network access.

Original employee access testing confirmed that a standard domain user was denied access when attempting to open the restricted network share.

Supplementary PowerShell testing subsequently confirmed that the access restriction remained effective.

Original employee access testing is documented in Step 5, while supplementary PowerShell verification is documented in Step 12.

#### Documentation Note

The restricted share permission configuration was originally documented after the initial employee access tests.

For organizational clarity, this configuration is presented before the employee access testing section in the revised project documentation.

The supplementary verification demonstrates the existing configuration and does not represent a new permission configuration or modification.

[Back to Top](#top)

---
### Step 5: Connect to Network Shares and Test Employee Access

#### Objective

Access the SMB network shares hosted on AZ-DC01 from the domain-joined Windows 11 client workstation and verify that the configured share permissions enforce the intended employee access restrictions.

#### Implementation

**1. Connect to the Client Workstation**

Signed in to AZ-CLIENT01 using a standard domain employee account.

Using a standard employee account rather than a domain administrator account allowed the configured permissions to be tested from an ordinary employee's perspective.

**2. Open the Windows Run Dialog**

Pressed **Windows + R** to open the Windows Run dialog.

Entered the following UNC network path:

`\\AZ-DC01`

![Connecting to the domain controller network shares](./06-Client01-Connect-to-Network-Share.png)

*Original Screenshot 06: Connecting to the network shares hosted on AZ-DC01 using the Windows Run dialog.*

**3. Browse Available Network Shares**

Pressed **Enter** to open the server's published network shares in Windows File Explorer.

Verified that the available shared resources were displayed.

![Network shares displayed on the client workstation](./07-Client01-Network-Shares-Displayed.png)

*Original Screenshot 07: Network shares hosted on AZ-DC01 displayed in File Explorer on AZ-CLIENT01.*

Successfully displaying the network shares demonstrated that the client workstation could locate and communicate with the server's file-sharing service.

However, the visibility of a network share does not necessarily indicate that the authenticated user has permission to access its contents.

Individual share permissions were tested separately.

#### Test 1: Verify Read-Only Access

**Network Path:** `\\AZ-DC01\read-access`

**Testing Procedure**

1. Opened the read-access network share.
2. Attempted to create a new text document within the shared directory.
3. Verified that the file creation operation was restricted.

![Testing read-only network share permissions](./08-Client01-Read-Only-Access-Test.png)

*Original Screenshot 08: Testing the read-access network share from the standard employee account.*

**Expected Result**

The employee should be able to open the shared directory but should not be authorized to create, modify, or delete files through the network share.

**Actual Result**

The employee successfully accessed the shared directory but was restricted from creating a new file.

**Result:** Passed.

#### Test 2: Verify Write Access

**Network Path:** `\\AZ-DC01\write-access`

**Testing Procedure**

1. Opened the write-access network share.
2. Attempted to create a new file within the shared directory.
3. Confirmed that the file creation operation completed successfully.

![Testing write-access network share permissions](./09-Client01-Write-Access-Test.png)

*Original Screenshot 09: Successful file creation within the write-access network share using a standard domain employee account.*

**Expected Result**

The employee should be able to access the shared directory and create files when permitted by the applicable SMB and NTFS permissions.

**Actual Result**

The employee successfully created a file within the write-access network share.

**Result:** Passed.

#### Test 3: Verify Restricted Network Access

**Network Path:** `\\AZ-DC01\no-access`

**Testing Procedure**

1. Attempted to open the no-access network share.
2. Received an access-denied message.
3. Confirmed that the standard employee account did not have the required permissions to access the shared directory.

![Access denied when opening the restricted network share](./10-Client01-No-Access-Permission-Test.png)

*Original Screenshot 10: Access-denied message displayed when the standard employee account attempted to open the no-access network share.*

**Expected Result**

The standard employee account should be denied access to the restricted network share.

**Actual Result**

Windows prevented the employee from opening the no-access network share.

**Result:** Passed.

#### Employee Access Verification Summary

| Verification Item | Expected Result | Actual Result | Status |
|---|---|---|---|
| Connect to AZ-DC01 | Successful | Successful | Passed |
| Browse Published Network Shares | Successful | Successful | Passed |
| Open read-access | Allowed | Allowed | Passed |
| Create File in read-access | Restricted | Restricted | Passed |
| Open write-access | Allowed | Allowed | Passed |
| Create File in write-access | Allowed | Allowed | Passed |
| Open no-access | Denied | Denied | Passed |

All seven verification items produced the expected results.

#### Technical Explanation

Network file access involves several distinct components, including network connectivity, hostname resolution, authentication, and authorization.

| Component | Function |
|---|---|
| Network Connectivity | Allows communication between the client and server |
| DNS | Resolves server hostnames to network addresses |
| SMB | Provides network file-sharing services |
| Authentication | Verifies the identity of the connecting user |
| Authorization | Determines which resources and operations the authenticated user is permitted to access |
| Share Permissions | Controls access through the SMB network share |
| NTFS Permissions | Controls access at the filesystem level |

Successfully connecting to a server does not automatically grant access to every resource hosted on that server.

Windows evaluates the applicable permissions associated with the authenticated user and their security group memberships when determining access to a shared resource.

The employee access tests demonstrated three different authorization outcomes within the same network environment.

- Read-only access to a shared resource.
- Successful file creation within a collaborative resource.
- Access denial when attempting to open a restricted resource.

These results demonstrate the distinction between successful network connectivity and authorization to access individual resources.

#### IT Support and Troubleshooting Application

When troubleshooting an employee's inability to access a network share, an IT support professional should distinguish between connectivity-related failures and permission-related failures.

A structured troubleshooting process may include:

1. Verify that the client workstation has network connectivity.
2. Confirm that the server hostname resolves correctly.
3. Verify that the SMB service is reachable over TCP port 445.
4. Confirm the identity of the authenticated user.
5. Review the user's Active Directory security group memberships.
6. Inspect the configured SMB share permissions.
7. Inspect the underlying NTFS filesystem permissions.
8. Compare the expected access level with the actual access behavior.
9. Implement authorized corrective actions when necessary.
10. Retest access to verify the outcome.

In this lab, the access-denied result for the no-access share was expected behavior rather than a network connectivity failure.

The employee could successfully connect to the server and access other authorized network shares.

This distinction helps prevent unnecessary network configuration changes when the actual cause of an access restriction is authorization.

Additional command-line connectivity and permission verification is documented in Steps 11 and 12.

#### Expected Result

The domain-joined Windows 11 client should successfully connect to the network shares hosted on AZ-DC01.

The configured SMB and NTFS permissions should produce different effective network access levels for the standard employee account.

The read-access share should restrict file creation, the write-access share should permit file creation, and the no-access share should prevent unauthorized employee access.

#### Implementation Result

Successfully connected to the SMB network shares hosted on AZ-DC01 from the domain-joined Windows 11 client workstation.

Employee access testing confirmed that the configured network share permissions produced the intended access restrictions.

The read-access share prevented file creation, the write-access share permitted file creation, and the no-access share denied access to the standard employee account.

These results established a foundation for implementing department-specific network access through Active Directory security group membership in the following steps.

#### Documentation Note

The original graphical access tests demonstrated directory accessibility, file creation restrictions, successful file creation, and restricted share access.

Not every possible file operation was independently tested during the original implementation.

Supplementary PowerShell testing was subsequently performed to provide additional evidence of network connectivity and effective access permissions.

The supplementary tests are documented separately in Step 12.

[Back to Top](#top)

---
### Step 6: Create the Accountants Security Group

#### Objective

Create a Global Security group in Active Directory to manage department-specific access to the accounting network share.

The ACCOUNTANTS security group allows administrators to manage employee access through group membership rather than assigning permissions individually to each user account.

#### Implementation

**1. Connect to the Domain Controller**

Signed in to AZ-DC01 using the domain administrator account.

**2. Open Active Directory Users and Computers**

Opened Server Manager and navigated to:

**Tools → Active Directory Users and Computers**

**3. Locate the Organizational Unit**

Expanded the corp.ajmarket.test Active Directory domain and located the `_ADMINS` organizational unit.

**4. Initiate Security Group Creation**

Right-clicked the `_ADMINS` organizational unit and selected:

**New → Group**

![Creating a new Active Directory security group](./12-Active-Directory-Create-Security-Group.png)

*Original Screenshot 12: Initiating the creation of a new Active Directory group within the _ADMINS organizational unit.*

**5. Configure the Security Group**

Entered ACCOUNTANTS as the group name and configured the following group properties:

| Configuration Item | Value |
|---|---|
| Group Name | ACCOUNTANTS |
| Group Scope | Global |
| Group Type | Security |
| Active Directory Domain | corp.ajmarket.test |
| Organizational Unit | _ADMINS |

![ACCOUNTANTS security group configuration](./13-Active-Directory-Accountants-Group.png)

*Original Screenshot 13: Configuration of the ACCOUNTANTS Active Directory Global Security group.*

**6. Create the Security Group**

Clicked **OK** to complete the group creation process.

**7. Verify Security Group Creation**

Confirmed that the ACCOUNTANTS security group appeared within the `_ADMINS` organizational unit in Active Directory Users and Computers.

![ACCOUNTANTS security group displayed in Active Directory](./14-Accountants-Group-Displayed.png)

*Original Screenshot 14: Verification that the ACCOUNTANTS security group was successfully created in Active Directory.*

#### Security Group Configuration Summary

| Configuration Item | Value |
|---|---|
| Group Name | ACCOUNTANTS |
| Domain Group Name | CORP\ACCOUNTANTS |
| Group Category | Security |
| Group Scope | Global |
| Organizational Unit | _ADMINS |
| Associated Resource | accounting network share |
| Intended Purpose | Department-specific network access control |

#### Technical Explanation

Active Directory security groups allow administrators to manage access to network resources by assigning permissions to groups instead of individual user accounts.

When employees require access to a resource, administrators can add their user accounts to the appropriate security group.

When access is no longer required, administrators can remove the employee from the group.

This approach simplifies permission administration and supports consistent access control across multiple users and resources.

#### Active Directory Group Types

| Group Type | Purpose |
|---|---|
| Security | Assigns permissions and controls access to resources |
| Distribution | Primarily used for email distribution and is not used to assign security permissions |

A Security group was selected because the ACCOUNTANTS group was intended to control access to a shared network resource.

#### Active Directory Group Scopes

| Group Scope | General Purpose |
|---|---|
| Domain Local | Commonly used to assign permissions to resources within a domain |
| Global | Commonly used to organize users and groups from the same domain |
| Universal | Commonly used to organize users and groups across multiple domains within a forest |

A Global Security group was selected because the simulated accounting employees belong to the same Active Directory domain.

The lab uses this group directly for resource permissions to demonstrate the relationship between security group membership and network share access.

#### Group-Based Access Control

The intended access control relationship is as follows:

Employee User Account
        ↓
ACCOUNTANTS Security Group
        ↓
Accounting SMB Share Permissions
        ↓
Authorized Network File Access

This approach allows administrators to manage employee access centrally through Active Directory.

Creating the security group alone does not automatically grant access to the accounting network share.

The group must first be assigned the appropriate resource permissions, and authorized employees must be added as members.

These configuration tasks are documented in the following implementation steps.

#### Business Application

Within the simulated A&J Market environment, accounting employees may require access to sensitive departmental resources such as:

- Financial reports.
- Budget documents.
- Expense records.
- Accounts payable documentation.
- Accounting spreadsheets.
- Departmental procedures.

Rather than assigning permissions individually to every accounting employee, administrators can manage access through the ACCOUNTANTS security group.

This approach supports employee onboarding, departmental transfers, and employee offboarding by allowing access requirements to be managed through security group membership.

#### Organizational Unit Considerations

The ACCOUNTANTS security group was created within the existing `_ADMINS` organizational unit during the original lab implementation.

An organizational unit is an Active Directory container used to organize directory objects and support administrative delegation and Group Policy management.

Placing the ACCOUNTANTS group within the `_ADMINS` organizational unit does not automatically grant its members administrative privileges.

In a production environment, a dedicated security groups organizational unit, such as `_GROUPS`, could provide a more appropriate structure for organizing departmental security groups.

This represents a potential future improvement and was not implemented during this stage.

#### Enterprise Access Management Considerations

Larger Active Directory environments may implement the AGDLP access management model.

AGDLP represents:

- Accounts
- Global Groups
- Domain Local Groups
- Permissions

Under this model, employee accounts are added to Global Security groups, which are then added to Domain Local Security groups associated with resource permissions.

The current lab uses a simpler direct Global Security group permission assignment to demonstrate the fundamental concepts of group-based access control.

The AGDLP model represents a potential future enhancement rather than a configuration implemented during this project.

#### Verification Summary

| Verification Item | Result |
|---|---|
| Active Directory Users and Computers Access | Successful |
| Organizational Unit Located | Successful |
| Security Group Creation | Successful |
| Group Name | ACCOUNTANTS |
| Group Scope | Global |
| Group Category | Security |
| Group Location | _ADMINS |
| Group Displayed in Active Directory | Verified |

#### Expected Result

The ACCOUNTANTS Global Security group should be successfully created within the corp.ajmarket.test Active Directory domain.

The group should appear within the `_ADMINS` organizational unit and be available for assignment to network share permissions.

#### Implementation Result

Successfully created the ACCOUNTANTS Global Security group in Active Directory.

The group established the foundation for department-specific network access control within the simulated A&J Market environment.

Supplementary PowerShell verification subsequently confirmed the group's name, category, scope, and distinguished name.

The security group verification is documented in Step 11.

The assignment of accounting network share permissions is documented in Step 7.

[Back to Top](#top)

---
### Step 7: Configure Accounting Share Permissions

#### Objective

Configure the accounting directory as an SMB network share that grants department-specific access through the ACCOUNTANTS Active Directory security group.

This configuration demonstrates how administrators can assign resource permissions to a security group rather than directly to individual employee accounts.

#### Implementation

**1. Locate the Accounting Directory**

On AZ-DC01, opened Windows File Explorer and located the following directory:

`C:\accounting`

**2. Open Folder Properties**

Right-clicked the accounting folder and selected **Properties**.

Navigated to the **Sharing** tab and selected **Advanced Sharing**.

**3. Configure Network Sharing**

Enabled the **Share this folder** option and configured the share name as accounting.

**4. Configure Security Group Permissions**

Opened the **Permissions** dialog within Advanced Sharing.

Added the ACCOUNTANTS Active Directory security group to the share permission configuration.

Selected the ACCOUNTANTS security group and configured the following permissions:

| Permission | Allow | Deny |
|---|---|---|
| Full Control | Unchecked | Unchecked |
| Change | Checked | Unchecked |
| Read | Checked | Unchecked |

![Accounting share security group permissions](./15-Accounting-Share-Group-Permissions.png)

*Original Screenshot 15: SMB share permission configuration granting the CORP\ACCOUNTANTS security group Change and Read permissions to the accounting network share.*

**5. Apply and Save the Configuration**

Applied the permission settings and saved the Advanced Sharing configuration.

The accounting directory was published through the following UNC network path:

`\\AZ-DC01\accounting`

#### Share Configuration Summary

| Configuration Item | Value |
|---|---|
| Hosting Server | AZ-DC01 |
| Local Directory | `C:\accounting` |
| Share Name | accounting |
| Network Path | `\\AZ-DC01\accounting` |
| Authorized Security Group | CORP\ACCOUNTANTS |
| Group Category | Security |
| Group Scope | Global |
| Access Control Type | Allow |
| SMB Share Permission | Change |
| Access Management Method | Active Directory Security Group Membership |

#### Technical Explanation

Assigning permissions to an Active Directory security group allows administrators to manage resource access centrally.

Instead of modifying the accounting share permissions whenever an employee joins or leaves the accounting department, administrators can update the employee's membership within the ACCOUNTANTS security group.

The configured Change permission allows authorized group members to perform file operations when the applicable NTFS permissions also permit those operations.

| Network Operation | Intended Authorized Group Member Access |
|---|---|
| Open Shared Folder | Allowed |
| Browse Folder Contents | Allowed |
| Read Existing Files | Allowed |
| Create New Files | Allowed |
| Modify Existing Files | Allowed |
| Delete Existing Files | Allowed |
| Full Control Share Permission | Not Granted |

Employees who are not members of the ACCOUNTANTS security group should be denied access unless they receive authorization through another applicable permission entry.

#### Role-Based Access Control

The accounting network share demonstrates a simplified implementation of role-based access control (RBAC).

Access to the resource is associated with an employee's assigned security group rather than being configured separately for every individual employee.

| Employee Role | Security Group Membership | Intended Accounting Share Access |
|---|---|---|
| General Employee | Domain Users | Restricted |
| Accounting Employee | Domain Users and ACCOUNTANTS | Read and Modify |

This configuration supports centralized permission management and reduces the need to maintain individual employee permission entries.

#### SMB and NTFS Permission Relationship

Effective network access is determined by the combined application of SMB share permissions and NTFS filesystem permissions.

Supplementary NTFS permission inspection identified an explicit Modify permission entry for the ACCOUNTANTS security group on the accounting directory.

However, the directory also retained broader inherited Modify permissions for Authenticated Users.

| Permission Layer | Security Principal | Permission |
|---|---|---|
| SMB Share | CORP\ACCOUNTANTS | Change |
| NTFS | CORP\ACCOUNTANTS | Modify |
| NTFS | Authenticated Users | Modify (Inherited) |

Although the SMB share permissions successfully restricted unauthorized network access during testing, the underlying NTFS permissions were not exclusively restricted to the ACCOUNTANTS security group.

The accounting share therefore demonstrates effective group-based SMB access restrictions, while also identifying an opportunity for additional filesystem-level security hardening.

Detailed SMB and NTFS permission inspection is documented in Step 11.

#### Principle of Least Privilege

The accounting share was configured with Change permissions rather than Full Control at the SMB share level.

This configuration provides the intended file management capabilities without granting unnecessary Full Control share permissions.

However, implementing least privilege comprehensively requires appropriate restrictions at both the SMB and NTFS permission layers.

In a production environment, administrators should review inherited permissions and remove unnecessary access while preserving required administrative and system access.

These additional security hardening measures were not implemented during this lab.

#### Business Application

Within the simulated A&J Market environment, the accounting network share represents a departmental resource that should be accessible only to authorized personnel.

Group-based access management could support the following employee lifecycle activities:

| Employee Activity | Administrative Action |
|---|---|
| New Accounting Employee | Add the employee to the ACCOUNTANTS security group |
| Transfer Into Accounting | Assign the required security group membership |
| Transfer Out of Accounting | Remove accounting security group membership |
| Employee Departure | Revoke access according to organizational offboarding procedures |
| Access Troubleshooting | Review group membership and applicable resource permissions |

This approach demonstrates how Active Directory security groups can simplify departmental access administration.

#### Verification Summary

| Verification Item | Result |
|---|---|
| Accounting Directory Located | Successful |
| Advanced Sharing Configuration | Successful |
| Accounting Network Share Configured | Successful |
| ACCOUNTANTS Security Group Assigned | Successful |
| Read Share Permission | Granted |
| Change Share Permission | Granted |
| Full Control Share Permission | Not Granted |
| Group-Based Share Configuration | Completed |
| Effective Employee Access Testing | Addressed in Subsequent Steps |

#### Expected Result

The accounting directory should be available as an SMB network share hosted on AZ-DC01.

Authorized members of the ACCOUNTANTS security group should be able to access and manage shared files when permitted by the applicable NTFS permissions.

Standard employees without the required security group membership should be denied access to the accounting network share.

#### Implementation Result

Successfully configured the accounting network share with Change and Read permissions assigned to the ACCOUNTANTS Active Directory security group.

This configuration established the foundation for department-specific network access within the A&J Market domain environment.

The next implementation step establishes a baseline by testing accounting share access before the employee receives membership in the ACCOUNTANTS security group.

Subsequent implementation steps demonstrate how modifying security group membership changes the employee's effective network access.

[Back to Top](#top)

---
### Step 8: Test Accounting Share Access Before Group Membership

#### Objective

Verify that a standard domain employee who is not a member of the ACCOUNTANTS security group is denied access to the accounting network share.

This test establishes a baseline before modifying the employee's Active Directory security group membership.

#### Implementation

**1. Connect to the Client Workstation**

Signed in to AZ-CLIENT01 using the standard domain employee account.

| Account Property | Value |
|---|---|
| Employee Name | Qip Tese |
| Username | qip.tese |
| Domain Account | CORP\qip.tese |
| Account Type | Standard Domain Employee |
| ACCOUNTANTS Group Membership | Not Assigned at Time of Test |

**2. Connect to the Network Shares**

Opened Windows File Explorer and accessed the network shares hosted on AZ-DC01.

The server was accessible through the following UNC network path:

`\\AZ-DC01`

**3. Attempt to Access the Accounting Share**

Attempted to open the accounting network share using the following UNC path:

`\\AZ-DC01\accounting`

**4. Observe the Access-Denied Result**

Windows displayed an access-denied message indicating that the employee did not have permission to access the accounting network share.

![Accounting share access denied before group membership](./16-Accounting-Access-Denied-Before-Group-Membership.png)

*Original Screenshot 16: Access-denied message displayed on AZ-CLIENT01 when attempting to access the accounting network share before the employee was assigned membership in the ACCOUNTANTS security group.*

#### Baseline Access Verification

| Verification Item | Result |
|---|---|
| Client Workstation Access | Successful |
| Domain Employee Authentication | Successful |
| Network Share Server Accessibility | Successful |
| ACCOUNTANTS Group Membership | Not Assigned |
| Accounting Share Access Attempt | Completed |
| Accounting Share Access | Denied |
| Expected Access Restriction | Verified |
| Baseline Test Status | Passed |

#### Technical Explanation

Authentication and authorization serve different purposes within an Active Directory environment.

| Security Concept | Description |
|---|---|
| Authentication | Verifies the identity of the user |
| Authorization | Determines which resources the authenticated user is permitted to access |

Although the employee successfully authenticated to the Active Directory domain, authentication alone did not grant access to the accounting network share.

The accounting share was configured with Change permissions assigned to the ACCOUNTANTS security group.

Because the employee was not yet a member of that security group and did not have another applicable share permission granting access, Windows denied the access request.

This demonstrates that successful domain authentication does not automatically authorize access to every network resource.

#### Access Control Analysis

The following table illustrates the relationship between the employee's account configuration and the observed access result.

| Access Control Component | Configuration |
|---|---|
| Authenticated Employee | CORP\qip.tese |
| Required Security Group | CORP\ACCOUNTANTS |
| Required Group Membership | Not Assigned |
| Accounting SMB Share Permission | Change for ACCOUNTANTS |
| Effective Accounting Network Access | Denied |

The access-denied result was consistent with the intended security configuration.

Although supplementary verification later identified broader inherited NTFS permissions on the accounting directory, the configured SMB share permissions prevented unauthorized access through the accounting network share.

#### Negative Access Testing

Negative access testing involves intentionally attempting an operation that should be restricted to verify that the configured security controls enforce the intended access policy.

In this exercise, the employee attempted to access a departmental resource without the required authorization.

The expected outcome was access denial.

Receiving an access-denied message therefore represented a successful security test rather than an implementation failure.

Negative access testing is important because verifying that authorized users can access a resource does not independently demonstrate that unauthorized users are prevented from accessing it.

Both authorized and unauthorized access scenarios should be evaluated when validating resource permissions.

#### IT Support and Troubleshooting Application

In an enterprise environment, an employee may report that they are unable to access a departmental network share.

An IT support professional investigating this issue should consider the following:

1. Confirm the employee's authenticated domain identity.
2. Verify network connectivity to the file-sharing server.
3. Confirm that the requested network share exists.
4. Review the employee's Active Directory security group memberships.
5. Inspect the applicable SMB share permissions.
6. Inspect the underlying NTFS filesystem permissions.
7. Determine whether the employee is authorized to access the resource.
8. Obtain appropriate approval before modifying access permissions.
9. Implement the authorized access change.
10. Retest the employee's access to verify the outcome.

In this lab, the access-denied result was intentional because the employee had not yet been assigned the required security group membership.

The next implementation step demonstrates the authorized assignment of that membership.

#### Business Application

Within the simulated A&J Market environment, employees outside the accounting department should not automatically receive access to accounting resources.

Restricting departmental network access helps reduce the risk of unauthorized access to sensitive business information.

This test demonstrates how security group-based permissions can enforce departmental access requirements while allowing employees to continue accessing other authorized network resources.

#### Expected Result

The standard domain employee should successfully authenticate to the Active Directory environment but should be denied access to the accounting network share before receiving the required ACCOUNTANTS security group membership.

#### Implementation Result

Successfully verified that the standard domain employee was denied access to the accounting network share before being assigned membership in the ACCOUNTANTS security group.

The access-denied result established a baseline for evaluating the effect of subsequent Active Directory security group membership changes.

The next implementation step assigns the employee to the ACCOUNTANTS security group.

A subsequent access test will determine whether the authorized membership change provides the intended accounting network share access.

#### Documentation Note

The original screenshot documents the access-denied result before the employee was assigned membership in the ACCOUNTANTS security group.

The employee's pre-membership access token was not independently captured using PowerShell during the original implementation.

Supplementary verification was performed after the employee had already received ACCOUNTANTS group membership.

The original pre-membership access test was not recreated during supplementary verification, and the employee's existing security group membership was not removed.

[Back to Top](#top)

---
### Step 9: Assign Employee Security Group Membership

#### Objective

Assign the standard domain employee to the ACCOUNTANTS Active Directory security group to provide authorized access to the accounting network share.

This exercise demonstrates how administrators can modify employee access through centralized security group membership without changing the existing network share permissions.

#### Implementation

**1. Connect to the Domain Controller**

Signed in to AZ-DC01 using the domain administrator account.

**2. Open Active Directory Users and Computers**

Opened Server Manager and navigated to:

**Tools → Active Directory Users and Computers**

**3. Locate the ACCOUNTANTS Security Group**

Expanded the corp.ajmarket.test Active Directory domain and navigated to the `_ADMINS` organizational unit.

Located the ACCOUNTANTS Global Security group created in Step 6.

**4. Open Security Group Properties**

Right-clicked the ACCOUNTANTS security group and selected **Properties**.

Navigated to the **Members** tab and selected **Add**.

**5. Add the Employee Account**

Entered the employee's name in the object selection dialog.

Selected **Check Names** to resolve and validate the employee's Active Directory account.

Confirmed the selected account and clicked **OK**.

![Adding Qip Tese to the ACCOUNTANTS security group](./17-Add-Quip-to-Accountants-Group.png)

*Original Screenshot 17: Adding the employee account to the ACCOUNTANTS Active Directory security group.*

**6. Apply and Save the Membership Change**

Applied the updated security group membership and saved the group properties.

**7. Verify Employee Group Membership**

Reviewed the Members tab within the ACCOUNTANTS security group properties.

Confirmed that Qip Tese appeared as a member of the security group.

![Verifying employee ACCOUNTANTS group membership](./18-Verify-Quip-Accountants-Group-Membership.png)

*Original Screenshot 18: Verification that the employee was successfully added to the ACCOUNTANTS security group.*

#### Employee Account Configuration

| Configuration Item | Value |
|---|---|
| Employee Name | Qip Tese |
| Username | qip.tese |
| Domain Account | CORP\qip.tese |
| Active Directory Domain | corp.ajmarket.test |
| Account Type | Standard Domain Employee |
| Assigned Security Group | ACCOUNTANTS |
| Security Group Scope | Global |
| Security Group Category | Security |
| Associated Resource | accounting network share |

#### Security Group Membership Change

| Configuration Item | Before Assignment | After Assignment |
|---|---|---|
| Employee Account | CORP\qip.tese | CORP\qip.tese |
| ACCOUNTANTS Membership | Not Assigned | Assigned |
| Accounting SMB Share Permission | Unchanged | Unchanged |
| Intended Accounting Network Access | Denied | Read and Modify |

The employee's account was not directly added to the accounting share permission configuration.

Instead, access was authorized by assigning the employee to the security group that already held the appropriate SMB share permissions.

#### Technical Explanation

Active Directory security groups provide a centralized method for managing access to network resources.

When permissions are assigned to a security group, authorized members can receive the applicable access rights through their group membership.

The accounting share was previously configured with Change permissions assigned to the ACCOUNTANTS security group.

Adding the employee to this group established the authorization required to access the accounting network share, subject to the applicable NTFS permissions and refreshed authentication information.

This approach eliminates the need to create separate share permission entries for every accounting employee.

#### Windows Access Tokens

When a domain user signs in to a Windows workstation, Windows creates an access token containing security information associated with the authenticated account.

This information includes:

- User security identifier (SID).
- Applicable security group identifiers.
- Assigned privileges.
- Other security attributes associated with the authenticated session.

Windows uses security information associated with authenticated users when evaluating access to protected resources.

Changes to Active Directory security group membership may not immediately appear in an existing Windows sign-in session or existing network authentication context.

Signing out and signing back in allows Windows to establish a new authenticated session with updated group membership information.

For this reason, the employee's accounting share access was tested again after refreshing the sign-in session in the following implementation step.

#### Centralized Access Management

The following table compares individual permission assignment with security group-based permission assignment.

| Access Management Method | Description |
|---|---|
| Individual Permission Assignment | Permissions are assigned directly to individual user accounts |
| Security Group Permission Assignment | Permissions are assigned to a group and managed through employee membership |

Security group-based permission management provides several administrative advantages:

- Simplifies employee onboarding.
- Reduces repetitive permission configuration.
- Supports consistent departmental access.
- Simplifies access reviews.
- Supports employee transfers and offboarding.
- Reduces the number of individual resource permission entries.

These advantages become increasingly important as the number of employees and shared resources grows.

#### Business Application

Within the simulated A&J Market environment, assigning Qip Tese to the ACCOUNTANTS security group represents an employee receiving authorized access to departmental resources.

In a production environment, this process could originate from an approved IT service desk request or employee onboarding workflow.

A typical access request workflow may include:

1. Receive an employee access request.
2. Confirm the employee's identity.
3. Verify the requested resource and business justification.
4. Obtain approval from the appropriate department manager or resource owner.
5. Assign the approved security group membership.
6. Verify the updated membership.
7. Refresh the employee's authentication session when necessary.
8. Confirm successful resource access.
9. Document the completed access change.

This workflow demonstrates how technical access management can support organizational security policies and IT service desk operations.

#### Security Considerations

Membership in a departmental security group should be granted only to employees with an authorized business requirement.

The ACCOUNTANTS security group provides access to accounting resources without requiring the employee to receive Domain Admins membership.

This separation supports the principle of least privilege by avoiding unnecessary administrative privileges.

In a production environment, security group memberships should also be reviewed periodically to ensure employees retain only the access required for their current responsibilities.

#### Verification Summary

| Verification Item | Result |
|---|---|
| Active Directory Users and Computers Access | Successful |
| ACCOUNTANTS Security Group Located | Successful |
| Employee Account Resolved | Successful |
| Employee Added to Security Group | Successful |
| Security Group Membership Saved | Successful |
| Employee Membership Displayed | Verified |
| Existing SMB Share Permissions | Unchanged |
| Effective Accounting Share Access | Pending Retest |

#### Expected Result

The employee should appear as a member of the ACCOUNTANTS Global Security group in Active Directory.

After refreshing the employee's authentication session, the updated security group membership should provide the authorization required to access the accounting network share.

#### Implementation Result

Successfully assigned Qip Tese to the ACCOUNTANTS Active Directory security group.

Verified the employee's membership through Active Directory Users and Computers.

The existing accounting SMB share permissions remained unchanged because access was managed through security group membership.

Supplementary PowerShell verification subsequently confirmed the employee's membership in the ACCOUNTANTS security group.

The next implementation step verifies whether the updated security group membership provides the intended accounting network share access.

#### Documentation Note

The original screenshots document the employee's security group membership assignment and graphical membership verification.

Supplementary PowerShell verification of Active Directory group membership is documented in Step 11.

Verification of the employee's active security group membership within the client authentication session is documented in Step 12.

Successful group membership assignment alone does not independently establish effective network share access. Resource access is verified separately in the following implementation step.

[Back to Top](#top)

---
### Step 10: Verify Accounting Share Access After Group Membership

#### Objective

Verify that assigning the employee to the ACCOUNTANTS Active Directory security group provides the intended access to the accounting network share.

Compare the successful access result with the access-denied result documented in Step 8.

#### Implementation

**1. Return to the Client Workstation**

Returned to AZ-CLIENT01 to perform the employee access verification.

**2. Refresh the Employee Authentication Session**

Signed out of the existing Windows session and signed back in using the standard domain employee account:

`CORP\qip.tese`

Refreshing the authentication session allowed updated Active Directory security group membership information to be incorporated into the employee's authentication context.

**3. Connect to the Accounting Network Share**

Opened Windows File Explorer and navigated to the following UNC network path:

`\\AZ-DC01\accounting`

**4. Verify Successful Accounting Share Access**

Confirmed that the employee could successfully open the accounting network share after receiving membership in the ACCOUNTANTS security group.

![Successful accounting share access after group membership](./19-Accounting-Folder-Access-Success.png)

*Original Screenshot 19: Successful access to the accounting network share after assigning the employee to the ACCOUNTANTS security group.*

The access-denied result observed in Step 8 was no longer encountered.

#### Before-and-After Access Comparison

| Configuration Item | Before Group Membership | After Group Membership |
|---|---|---|
| Employee Account | CORP\qip.tese | CORP\qip.tese |
| ACCOUNTANTS Membership | Not Assigned | Assigned |
| Accounting SMB Share Permission | Change for ACCOUNTANTS | Change for ACCOUNTANTS |
| Network Share Path | `\\AZ-DC01\accounting` | `\\AZ-DC01\accounting` |
| Accounting Share Access | Denied | Allowed |
| Expected Result | Access Denied | Successful Access |
| Test Status | Passed | Passed |

The employee account, network share path, and SMB share permission configuration remained unchanged.

The relevant authorization change was the assignment of the employee to the ACCOUNTANTS security group, followed by refreshing the employee's authentication session.

#### Technical Explanation

Active Directory security group membership allows administrators to manage authorization to protected resources centrally.

Before the employee was added to the ACCOUNTANTS security group, the employee did not have the applicable SMB share permission required to access the accounting network share.

After the employee was added to the security group and established a refreshed authentication session, the employee received the applicable group-based authorization.

The accounting share was configured with Change permissions for the ACCOUNTANTS security group.

The successful access test demonstrated that the employee's updated group membership provided the intended authorization to open the network share.

#### Authentication Session Refresh

Changes to Active Directory security group membership may not immediately become effective within an existing authenticated session.

Existing Windows access tokens, Kerberos tickets, and SMB authentication sessions may retain previously established security information.

Signing out and signing back in provides a practical method of refreshing the employee's authentication context.

| Administrative Action | Purpose |
|---|---|
| Assign Security Group Membership | Updates the employee's group membership in Active Directory |
| Sign Out | Ends the existing interactive Windows session |
| Sign Back In | Establishes a new authenticated session |
| Reconnect to Network Share | Tests access using the refreshed authentication context |

This distinction is important when troubleshooting situations where an employee has been assigned the correct security group membership but continues to experience access-denied errors.

#### Positive and Negative Access Testing

The accounting network share was evaluated using both negative and positive access testing.

| Test Type | Test Scenario | Expected Result | Actual Result |
|---|---|---|---|
| Negative Access Test | Employee without ACCOUNTANTS membership | Access Denied | Access Denied |
| Positive Access Test | Employee with ACCOUNTANTS membership | Access Allowed | Access Allowed |

Both tests produced the expected results.

Together, these tests demonstrate that the accounting network share restricted unauthorized employee access while permitting access after the required security group membership was assigned.

#### IT Support and Troubleshooting Application

In an enterprise environment, an employee may continue to experience access-denied errors after receiving an approved security group membership change.

An IT support professional may investigate the issue by:

1. Confirming the employee's domain account.
2. Verifying that the employee was added to the correct security group.
3. Confirming that the security group has the required resource permissions.
4. Reviewing the employee's current authentication session.
5. Requesting that the employee sign out and sign back in when appropriate.
6. Retesting the requested network resource.
7. Confirming that the employee can perform the authorized file operations.
8. Documenting the resolution.

This approach helps distinguish between incorrect permission configuration and authentication information that has not yet been refreshed.

#### Business Application

Within the simulated A&J Market environment, the accounting share demonstrates how administrators can provide departmental resource access without modifying the share permissions for every individual employee.

An employee receiving approved accounting responsibilities can be added to the ACCOUNTANTS security group.

The employee can then access the associated network resource after the updated authorization becomes effective.

This approach supports centralized access administration, employee onboarding, departmental transfers, and consistent resource permission management.

#### Verification Summary

| Verification Item | Result |
|---|---|
| Employee Security Group Membership | Assigned |
| Employee Authentication Session | Refreshed |
| Accounting Network Share Accessibility | Successful |
| Previous Access-Denied Condition | No Longer Encountered |
| Group-Based Network Authorization | Verified |
| Positive Access Test | Passed |
| Negative Access Test | Passed |

#### Expected Result

The employee should successfully open the accounting network share after receiving membership in the ACCOUNTANTS security group and refreshing the authentication session.

The existing SMB share permission configuration should remain unchanged.

#### Implementation Result

Successfully verified that the employee could access the accounting network share after receiving membership in the ACCOUNTANTS Active Directory security group.

The before-and-after access tests demonstrated that security group membership controlled the employee's authorization to access the accounting network share.

This completed the original graphical implementation and employee access testing portion of the project.

Supplementary PowerShell verification was subsequently performed to provide additional evidence of the existing SMB share configuration, NTFS permissions, Active Directory security group membership, network connectivity, and effective file access capabilities.

These supplementary verification activities are documented in Steps 11 and 12.

#### Documentation Note

The original graphical access test confirmed successful access to the accounting network share.

However, opening the shared directory does not independently verify every file operation associated with Change permissions.

Supplementary PowerShell testing was subsequently performed to verify file creation, content modification, reading, and deletion within the accounting network share.

These additional tests are documented in Step 12.

[Back to Top](#top)

---
### Step 11: Verify SMB and NTFS Permissions Using PowerShell

#### Objective

Perform supplementary verification of the existing network share configuration, SMB share permissions, NTFS filesystem permissions, and Active Directory security group membership using Windows PowerShell.

This verification provides additional technical evidence of the implemented configuration and identifies opportunities for further security hardening.

#### Implementation

**1. Connect to the Domain Controller**

Signed in to AZ-DC01 using the domain administrator account.

Opened Windows PowerShell with administrative privileges to perform server-side configuration verification.

The following verification activities inspected the existing configuration without modifying the established share permissions or security group membership.

#### 11.1 Verify Advanced Sharing Configuration

Reviewed the existing Advanced Sharing configuration for the read-access directory.

Confirmed that the Share this folder option was enabled and that the configured share name was read-access.

![Existing read-access Advanced Sharing configuration](./screenshots/22-Read-Access-Advanced-Sharing-Configuration.png)

*Supplementary Screenshot 22: Verification of the existing Advanced Sharing configuration for the read-access network share.*

This confirms that the local directory was configured as a published SMB network share.

#### 11.2 Verify Configured SMB Network Shares

Executed the following PowerShell command:

```powershell
Get-SmbShare | Format-Table Name, Path, Description -AutoSize
```

The Get-SmbShare cmdlet retrieves information about SMB shares configured on the local Windows server.

The Format-Table cmdlet organizes the selected properties into a readable table.

![Final SMB network share configuration](./screenshots/23-Final-SMB-Share-Configuration.png)

*Supplementary Screenshot 23: PowerShell verification of the configured SMB network shares and their associated local filesystem paths.*

The following four project-specific network shares were verified:

| Share Name | Local Directory |
|---|---|
| accounting | `C:\accounting` |
| no-access | `C:\no-access` |
| read-access | `C:\read-access` |
| write-access | `C:\write-access` |

The command output also displayed existing Windows administrative and domain-related shares, including ADMIN$, C$, IPC$, NETLOGON, and SYSVOL.

These shares are associated with Windows administration and Active Directory functionality and were not created as part of this network file-sharing exercise.

**Result:** All four project-specific SMB network shares were verified.

#### 11.3 Verify SMB Share Permissions

Executed the following PowerShell command:

```powershell
'read-access','write-access','no-access','accounting' | ForEach-Object { Get-SmbShareAccess -Name $_ } | Format-Table Name,AccountName,AccessControlType,AccessRight -AutoSize
```

This command retrieves the access control entries associated with each of the four project-specific SMB network shares.

| Command Component | Purpose |
|---|---|
| Share Name List | Identifies the four network shares to inspect |
| ForEach-Object | Processes each share name individually |
| Get-SmbShareAccess | Retrieves SMB share access control entries |
| $_ | Represents the current share name being processed |
| Format-Table | Displays the selected permission properties |

![SMB share permissions verified using PowerShell](./screenshots/24-SMB-Share-Permissions-Verification.png)

*Supplementary Screenshot 24: PowerShell verification of the security principals, access control types, and SMB access rights assigned to the four project-specific network shares.*

The following SMB share permissions were verified:

| Network Share | Security Principal | Access Control Type | Access Right |
|---|---|---|---|
| read-access | CORP\Domain Users | Allow | Read |
| write-access | CORP\Domain Users | Allow | Change |
| no-access | CORP\Domain Admins | Allow | Change |
| accounting | CORP\ACCOUNTANTS | Allow | Change |

The verified configuration matched the intended SMB share permission settings established during the original implementation.

**Result:** All four SMB share permission configurations were verified.

#### 11.4 Inspect Read-Access NTFS Permissions

Executed the following command:

```powershell
icacls C:\read-access
```

The icacls utility displays and manages Windows filesystem access control lists.

In this verification, the command was used only to display the existing NTFS permissions.

![Read-access NTFS permissions](./screenshots/25-Read-Access-NTFS-Permissions.png)

*Supplementary Screenshot 25: Inspection of the existing NTFS access control entries associated with the read-access directory.*

The displayed permissions included the following security principals:

| Security Principal | NTFS Permission |
|---|---|
| NT AUTHORITY\Authenticated Users | Modify |
| NT AUTHORITY\SYSTEM | Full Control |
| BUILTIN\Administrators | Full Control |
| BUILTIN\Users | Read and Execute |

Although Authenticated Users had Modify permissions at the filesystem level, the SMB Read permission assigned to Domain Users restricted ordinary employee network access.

| Permission Layer | Applicable Permission |
|---|---|
| SMB Share Permission | Read |
| NTFS Permission | Modify |
| Effective Network Access | Read-Only |

This demonstrates how a restrictive SMB share permission can limit network file operations even when broader NTFS permissions exist.

**Result:** NTFS permissions inspected successfully.

#### 11.5 Inspect Write-Access NTFS Permissions

Executed the following command:

```powershell
icacls C:\write-access
```

![Write-access NTFS permissions](./screenshots/26-Write-Access-NTFS-Permissions.png)

*Supplementary Screenshot 26: Inspection of the existing NTFS access control entries associated with the write-access directory.*

The displayed permissions included the following security principals:

| Security Principal | NTFS Permission |
|---|---|
| NT AUTHORITY\Authenticated Users | Modify |
| NT AUTHORITY\SYSTEM | Full Control |
| BUILTIN\Administrators | Full Control |
| BUILTIN\Users | Read and Execute |

The write-access directory had the same displayed NTFS permissions as the read-access directory.

However, its SMB share permission allowed Change access rather than Read access.

| Permission Layer | Applicable Permission |
|---|---|
| SMB Share Permission | Change |
| NTFS Permission | Modify |
| Intended Effective Network Access | Read and Modify |

The combination of SMB Change permissions and NTFS Modify permissions supports file creation, modification, reading, and deletion when the applicable permissions allow those operations.

**Result:** NTFS permissions inspected successfully.

#### 11.6 Inspect Restricted Share NTFS Permissions

Executed the following command:

```powershell
icacls C:\no-access
```

![Restricted directory NTFS permissions](./screenshots/27-No-Access-NTFS-Permissions.png)

*Supplementary Screenshot 27: Inspection of the existing NTFS permissions associated with the no-access directory.*

The NTFS permission inspection identified broader filesystem permissions than the administrative restrictions established at the SMB share level.

The SMB share permission configuration granted Change access to Domain Admins.

Ordinary employees without an applicable SMB Allow permission were therefore prevented from accessing the directory through the configured network share.

| Permission Layer | Configuration |
|---|---|
| SMB Share Permission | Change for Domain Admins |
| NTFS Permission Configuration | Broader filesystem access entries |
| Standard Employee Network Access | Denied |

The restricted network access observed during employee testing does not establish that the underlying directory is independently restricted to administrators through every possible access method.

Additional NTFS security hardening would be required to enforce equivalent filesystem-level restrictions.

**Result:** NTFS permissions inspected successfully, with a security hardening opportunity identified.

#### 11.7 Inspect Accounting NTFS Permissions

Executed the following command:

```powershell
icacls C:\accounting
```

![Accounting directory NTFS permissions](./screenshots/28-Accounting-NTFS-Permissions.png)

*Supplementary Screenshot 28: Inspection of the accounting directory NTFS permissions, including the explicit ACCOUNTANTS security group permission entry and inherited filesystem permissions.*

The displayed permissions included the following security principals:

| Security Principal | NTFS Permission | Permission Source |
|---|---|---|
| CORP\ACCOUNTANTS | Modify | Explicit |
| NT AUTHORITY\Authenticated Users | Modify | Inherited |
| NT AUTHORITY\SYSTEM | Full Control | Inherited |
| BUILTIN\Administrators | Full Control | Inherited |
| BUILTIN\Users | Read and Execute | Inherited |

The ACCOUNTANTS security group had an explicit Modify permission entry.

However, the accounting directory also retained inherited Modify permissions for Authenticated Users.

The accounting SMB share restricted network access by granting Change permissions to the ACCOUNTANTS security group.

Consequently, the successful department-specific network access restriction was enforced by the SMB share permission configuration despite the broader inherited NTFS permissions.

| Permission Layer | Configuration |
|---|---|
| SMB Share Permission | Change for ACCOUNTANTS |
| Explicit NTFS Permission | Modify for ACCOUNTANTS |
| Inherited NTFS Permission | Modify for Authenticated Users |
| Authorized Accounting Employee Network Access | Read and Modify |
| Unauthorized Employee Network Access | Denied |

**Result:** NTFS permissions inspected successfully, with an inherited permission hardening opportunity identified.

#### Understanding ICACLS Permission Indicators

The icacls command output uses abbreviated indicators to describe filesystem permissions and inheritance behavior.

| Indicator | Meaning |
|---|---|
| (F) | Full Control |
| (M) | Modify |
| (RX) | Read and Execute |
| (I) | Inherited Permission Entry |
| (OI) | Object Inherit |
| (CI) | Container Inherit |
| (IO) | Inherit Only |

Object Inherit indicates that an access control entry can be inherited by files.

Container Inherit indicates that an access control entry can be inherited by subdirectories.

Inherit Only indicates that an access control entry applies through inheritance rather than directly to the current object.

The presence of the Inherited indicator identifies permission entries inherited from a parent object.

These indicators help administrators distinguish permission levels, explicit access control entries, and inherited filesystem permissions when troubleshooting access-related issues.

#### 11.8 Verify Active Directory Security Group Properties

Executed the following PowerShell command:

```powershell
Get-ADGroup -Identity "ACCOUNTANTS" | Format-List Name,GroupCategory,GroupScope,DistinguishedName
```

The Get-ADGroup cmdlet retrieves information about an Active Directory group.

The Format-List cmdlet displays the selected group properties.

![ACCOUNTANTS security group PowerShell verification](./screenshots/29-Accountants-Security-Group-Verification.png)

*Supplementary Screenshot 29: PowerShell verification of the ACCOUNTANTS security group name, category, scope, and distinguished name.*

The following security group properties were verified:

| Group Property | Verified Value |
|---|---|
| Name | ACCOUNTANTS |
| Group Category | Security |
| Group Scope | Global |
| Organizational Unit | _ADMINS |
| Active Directory Domain | corp.ajmarket.test |

The distinguished name was displayed as:

```text
CN=ACCOUNTANTS,OU=_ADMINS,DC=corp,DC=ajmarket,DC=test
```

The distinguished name identifies the location of the group within the Active Directory hierarchy.

| Distinguished Name Component | Meaning |
|---|---|
| CN=ACCOUNTANTS | Common name of the security group |
| OU=_ADMINS | Organizational unit containing the group |
| DC=corp | Domain component |
| DC=ajmarket | Domain component |
| DC=test | Domain component |

The verified properties matched the security group configuration established during the original implementation.

**Result:** ACCOUNTANTS Global Security group configuration verified successfully.

#### 11.9 Verify Active Directory Security Group Membership

Executed the following PowerShell command:

```powershell
Get-ADGroupMember -Identity "ACCOUNTANTS" | Format-Table Name,SamAccountName,ObjectClass -AutoSize
```

The Get-ADGroupMember cmdlet retrieves the members of the specified Active Directory group.

![ACCOUNTANTS group membership PowerShell verification](./screenshots/30-Accountants-Group-Membership-Verification.png)

*Supplementary Screenshot 30: PowerShell verification of Qip Tese's membership in the ACCOUNTANTS Active Directory security group.*

The following employee membership information was verified:

| Membership Property | Verified Value |
|---|---|
| Employee Name | Qip Tese |
| SAM Account Name | qip.tese |
| Object Class | user |
| Security Group | ACCOUNTANTS |

This confirmed that the employee account remained a member of the ACCOUNTANTS security group following the original implementation.

Directory-level membership verification confirms the stored Active Directory configuration.

It does not independently establish that the employee's current client authentication session contains the updated security group membership.

Client-side identity and active security group membership verification are documented in Step 12.

**Result:** Employee security group membership verified successfully.

#### SMB and NTFS Permission Comparison

| Network Share | SMB Permission | Relevant NTFS Finding | Expected Standard Employee Network Access |
|---|---|---|---|
| read-access | Read for Domain Users | Authenticated Users Modify | Read-Only |
| write-access | Change for Domain Users | Authenticated Users Modify | Read and Modify |
| no-access | Change for Domain Admins | Broader filesystem permissions | Denied |
| accounting | Change for ACCOUNTANTS | Explicit ACCOUNTANTS Modify and inherited Authenticated Users Modify | Read and Modify for authorized group members |

When accessing files through an SMB network share, the requested operation must be permitted by both the applicable SMB share permissions and NTFS filesystem permissions.

A broader permission at one layer does not override a restriction imposed by the other layer.

This explains why the read-access share prevented file creation and the no-access share prevented ordinary employee network access despite broader underlying filesystem permissions.

#### Security Assessment and Findings

The supplementary verification identified several important configuration findings.

**Finding 1: Correct SMB Share Configuration**

All four project-specific SMB network shares were present and associated with their intended local directories.

**Finding 2: Correct SMB Share Permissions**

The configured SMB share permissions matched the intended access requirements for general employees, administrators, and authorized accounting employees.

**Finding 3: Broader NTFS Permissions**

The NTFS inspection identified filesystem permissions that were broader than the intended network access restrictions.

**Finding 4: Inherited Accounting Directory Permissions**

The accounting directory retained inherited Modify permissions for Authenticated Users despite having an explicit Modify permission entry for ACCOUNTANTS.

**Finding 5: Correct Active Directory Security Group Configuration**

The ACCOUNTANTS group was verified as a Global Security group within the corp.ajmarket.test domain.

**Finding 6: Correct Employee Security Group Membership**

Qip Tese was verified as a member of the ACCOUNTANTS security group.

#### Recommended Security Hardening

Although the configured SMB permissions successfully enforced the intended network access restrictions during testing, a production implementation should also enforce appropriate filesystem-level restrictions.

Potential future improvements include:

- Review and restrict unnecessary NTFS permissions assigned to Authenticated Users.
- Configure filesystem permissions according to the intended access requirements of each shared resource.
- Review inherited access control entries before modifying permission inheritance.
- Preserve required SYSTEM and authorized administrative access.
- Assign resource permissions through dedicated security groups.
- Consider implementing the AGDLP access management model.
- Use a dedicated file server rather than hosting general departmental shares on a domain controller.
- Store shared business resources within dedicated data directories or volumes.
- Perform periodic security group membership and resource permission reviews.
- Retest authorized and unauthorized access after implementing permission changes.

These recommendations represent potential production security improvements and were not implemented during the supplementary verification.

#### Verification Summary

| Verification Item | Result |
|---|---|
| Existing Advanced Sharing Configuration | Verified |
| Four Project-Specific SMB Network Shares | Verified |
| SMB Share Permissions | Verified |
| read-access NTFS Permissions | Inspected |
| write-access NTFS Permissions | Inspected |
| no-access NTFS Permissions | Inspected |
| accounting NTFS Permissions | Inspected |
| ACCOUNTANTS Group Properties | Verified |
| Employee Security Group Membership | Verified |
| NTFS Security Hardening Opportunities | Identified |
| Existing Configuration Modified | No |

#### Expected Result

The existing SMB network shares, share permissions, NTFS permissions, Active Directory security group properties, and employee group membership should be successfully inspected and documented.

The verification should establish whether the existing configuration matches the intended network access requirements and identify any additional security considerations.

#### Implementation Result

Successfully performed supplementary server-side verification using PowerShell and Windows command-line utilities.

Verified the four configured SMB network shares, their assigned share permissions, the ACCOUNTANTS security group configuration, and the employee's Active Directory security group membership.

Inspected the NTFS permissions associated with all four shared directories and identified opportunities for additional filesystem-level security hardening.

The verification demonstrated the importance of evaluating both SMB share permissions and NTFS filesystem permissions when investigating effective network access.

No existing share permissions, NTFS permissions, or Active Directory security group memberships were modified during these verification activities.

The following implementation step validates the effective network access permissions from the standard employee's Windows 11 client session.

[Back to Top](#top)

---
### Step 12: Validate Effective Network Share Permissions

#### Objective

Perform supplementary client-side verification to confirm employee authentication, active security group membership, SMB network connectivity, and effective network share permissions.

Validate the employee's ability to access authorized resources, perform permitted file operations, and encounter access restrictions when attempting unauthorized operations.

#### Testing Environment

| Configuration Item | Value |
|---|---|
| Client Workstation | AZ-CLIENT01 |
| Operating System | Windows 11 Pro |
| Client Private IPv4 Address | 10.0.0.5 |
| File Sharing Server | AZ-DC01 |
| Server Private IPv4 Address | 10.0.0.4 |
| Active Directory Domain | corp.ajmarket.test |
| Employee Account | CORP\qip.tese |
| Assigned Security Group | ACCOUNTANTS |
| Network Protocol | SMB |
| TCP Port | 445 |
| Testing Tool | Windows PowerShell |
| PowerShell Session | Non-Elevated Employee Session |

The supplementary access tests were performed using the standard employee account rather than the domain administrator account.

This ensured that the verification reflected the effective permissions available to the employee during normal workstation usage.

#### 12.1 Verify Employee Identity and Active Security Group Membership

Signed in to AZ-CLIENT01 using the standard domain employee account.

Opened Windows PowerShell without administrative elevation.

Executed the following commands:

```powershell
whoami
whoami /groups
```

The whoami command displays the identity of the currently authenticated user.

The whoami /groups command displays security group information associated with the current Windows access token.

![Employee identity and active security group membership](./screenshots/31-Client01-Employee-Group-Membership-Verification.png)

*Supplementary Screenshot 31: Verification of the authenticated employee identity and active ACCOUNTANTS security group membership within the Windows client session.*

The command output confirmed the following information:

| Verification Item | Result |
|---|---|
| Authenticated User | corp\qip.tese |
| ACCOUNTANTS Group Membership | Present |
| ACCOUNTANTS Group Status | Enabled |
| Windows Integrity Level | Medium |
| Employee Authentication Context | Verified |

The presence of CORP\ACCOUNTANTS in the current access token confirmed that the employee's security group membership was active within the authenticated Windows session.

This complements the directory-level group membership verification performed on AZ-DC01 in Step 11.

**Result:** Employee identity and active security group membership verified successfully.

#### 12.2 Verify SMB Network Connectivity

Executed the following PowerShell command:

```powershell
Test-NetConnection -ComputerName AZ-DC01 -Port 445
```

The Test-NetConnection cmdlet provides network connectivity diagnostics.

Specifying TCP port 445 allows verification of connectivity to the server's SMB service.

![SMB network connectivity verification](./screenshots/32-Client01-SMB-Connectivity-Verification.png)

*Supplementary Screenshot 32: Successful TCP connectivity test from AZ-CLIENT01 to AZ-DC01 over SMB port 445.*

The command returned the following relevant information:

| Output Property | Verified Value |
|---|---|
| ComputerName | AZ-DC01 |
| RemoteAddress | 10.0.0.4 |
| RemotePort | 445 |
| InterfaceAlias | Ethernet |
| SourceAddress | 10.0.0.5 |
| TcpTestSucceeded | True |

The successful TCP connectivity test confirmed that the client workstation could reach the server over the port used for direct SMB communication.

The successful result also confirmed that the server hostname resolved to its expected private IPv4 address.

However, successful TCP connectivity does not independently establish that the authenticated employee has permission to access individual network shares.

Resource authorization was verified through the following access tests.

**Result:** SMB network connectivity verified successfully.

#### 12.3 Verify Accounting Share Accessibility

Executed the following commands:

```powershell
Test-Path "\\AZ-DC01\accounting"

Get-ChildItem "\\AZ-DC01\accounting" -ErrorAction Stop
```

The Test-Path cmdlet checks whether the specified path exists and can be resolved within the current access context.

The Get-ChildItem cmdlet retrieves accessible files and directories within the specified location.

![Accounting network share accessibility verification](./screenshots/33-Client01-Accounting-Share-Access-Verification.png)

*Supplementary Screenshot 33: Verification that the employee could access and enumerate the accounting network share.*

The Test-Path command returned:

```text
True
```

The Get-ChildItem command completed without an access-denied error and returned no directory entries because the shared directory was empty at the time of testing.

| Verification Item | Result |
|---|---|
| Accounting Network Path | Accessible |
| Test-Path | True |
| Directory Enumeration | Successful |
| Access-Denied Error | Not Encountered |

**Result:** Accounting network share accessibility verified successfully.

#### 12.4 Verify Accounting Share File Creation

Executed the following PowerShell command:

```powershell
New-Item -Path "\\AZ-DC01\accounting\Accounting-Write-Test.txt" -ItemType File -ErrorAction Stop
```

The New-Item cmdlet was used to create a temporary text file within the accounting network share.

The ErrorAction Stop parameter ensures that applicable command errors are treated as terminating errors.

Executed the following command to verify that the file appeared within the shared directory:

```powershell
Get-ChildItem "\\AZ-DC01\accounting"
```

![Accounting share file creation verification](./screenshots/34-Client01-Accounting-Share-Write-Verification.png)

*Supplementary Screenshot 34: Successful creation and verification of a temporary test file within the accounting network share.*

The following test file was successfully created:

```text
Accounting-Write-Test.txt
```

| Verification Item | Result |
|---|---|
| Accounting Share Accessibility | Successful |
| Temporary File Creation | Successful |
| File Displayed in Directory | Verified |
| Write Permission | Verified for File Creation |

The successful file creation demonstrated that the employee's effective network permissions extended beyond read-only directory access.

**Result:** Accounting share file creation verified successfully.

#### 12.5 Verify Accounting Share File Modification and Reading

Executed the following PowerShell command to write content to the temporary test file:

```powershell
Set-Content -Path "\\AZ-DC01\accounting\Accounting-Write-Test.txt" -Value "A&J Market Accounting Permission Test" -ErrorAction Stop
```

The Set-Content cmdlet writes or replaces content within a specified file.

Executed the following command to retrieve the file contents:

```powershell
Get-Content "\\AZ-DC01\accounting\Accounting-Write-Test.txt"
```

![Accounting share file modification and reading verification](./screenshots/35-Client01-Accounting-File-Modification-Verification.png)

*Supplementary Screenshot 35: Successful modification and retrieval of the temporary accounting test file contents.*

The Get-Content command returned:

```text
A&J Market Accounting Permission Test
```

The returned text matched the content written to the test file.

| Verification Item | Result |
|---|---|
| Existing Test File Accessible | Successful |
| File Content Modification | Successful |
| File Content Retrieval | Successful |
| Retrieved Content Matches Written Content | Verified |
| Read Permission | Verified |
| Modify Permission | Verified |

This test demonstrated that the employee could create a file, modify its contents, and subsequently read the stored information through the accounting network share.

**Result:** Accounting share file modification and reading verified successfully.

#### 12.6 Verify Accounting Share File Deletion

Executed the following PowerShell command:

```powershell
Remove-Item "\\AZ-DC01\accounting\Accounting-Write-Test.txt" -ErrorAction Stop
```

The Remove-Item cmdlet was used to delete the temporary test file.

Executed the following command to verify that the file no longer existed:

```powershell
Test-Path "\\AZ-DC01\accounting\Accounting-Write-Test.txt"
```

![Accounting share file deletion verification](./screenshots/36-Client01-Accounting-File-Deletion-Verification.png)

*Supplementary Screenshot 36: Successful deletion of the temporary accounting test file and verification that the file no longer existed.*

The Test-Path command returned:

```text
False
```

Because the file had been successfully created, modified, and accessed during the preceding tests, the successful deletion command followed by the False result confirmed its removal.

| Verification Item | Result |
|---|---|
| Temporary Test File Deletion | Successful |
| Test-Path After Deletion | False |
| Delete Permission | Verified |
| Temporary Accounting Test File Cleanup | Completed |

The deletion test completed the accounting share file operation verification.

**Result:** Accounting share file deletion verified successfully.

#### Accounting Share File Operation Summary

| File Operation | Expected Result | Actual Result | Status |
|---|---|---|---|
| Open Shared Directory | Allowed | Allowed | Passed |
| Enumerate Directory | Allowed | Allowed | Passed |
| Create File | Allowed | Allowed | Passed |
| Modify File Contents | Allowed | Allowed | Passed |
| Read File Contents | Allowed | Allowed | Passed |
| Delete Test File | Allowed | Allowed | Passed |

All six accounting share verification items produced the expected results.

These tests demonstrated that the employee's effective network permissions supported the intended file management operations associated with SMB Change and NTFS Modify permissions.

#### 12.7 Verify Read-Only Share Restrictions

Executed the following command to verify accessibility of the read-access network share:

```powershell
Test-Path "\\AZ-DC01\read-access"
```

The command returned:

```text
True
```

Attempted to create a temporary test file using the following command:

```powershell
New-Item -Path "\\AZ-DC01\read-access\Read-Only-Test.txt" -ItemType File -ErrorAction Stop
```

![Read-only network share write restriction](./screenshots/37-Client01-Read-Only-Write-Denied.png)

*Supplementary Screenshot 37: Successful read-access directory accessibility verification followed by an access-denied result when attempting to create a file.*

PowerShell returned an access-denied error associated with an UnauthorizedAccessException.

The employee could access the shared directory but could not create the temporary test file.

| Verification Item | Expected Result | Actual Result |
|---|---|---|
| Shared Directory Accessibility | Allowed | Allowed |
| Test-Path | True | True |
| File Creation | Restricted | Restricted |
| UnauthorizedAccessException | Expected | Encountered |

The result was consistent with the SMB Read permission assigned to Domain Users.

Although the underlying NTFS permissions included Modify access for Authenticated Users, the more restrictive SMB Read permission prevented file creation through the network share.

This test independently verified directory accessibility and the file creation restriction. Reading the contents of an existing file was not separately tested within this share.

**Result:** Read-only network share write restriction verified successfully.

#### 12.8 Verify Write-Access Share File Creation

Executed the following command:

```powershell
Test-Path "\\AZ-DC01\write-access"
```

The command returned:

```text
True
```

Created a temporary test file using the following command:

```powershell
New-Item -Path "\\AZ-DC01\write-access\Write-Access-Test.txt" -ItemType File -ErrorAction Stop
```

Verified the existence of the newly created file:

```powershell
Test-Path "\\AZ-DC01\write-access\Write-Access-Test.txt"
```

![Write-access network share file creation verification](./screenshots/38-Client01-Write-Access-Verification.png)

*Supplementary Screenshot 38: Successful write-access directory accessibility verification, temporary file creation, and file existence verification.*

The file existence verification returned:

```text
True
```

| Verification Item | Result |
|---|---|
| Shared Directory Accessibility | Successful |
| Temporary File Creation | Successful |
| Test-Path for Created File | True |
| File Creation Permission | Verified |

The successful file creation was consistent with the SMB Change permission assigned to Domain Users and the underlying NTFS Modify permissions.

**Result:** Write-access share file creation verified successfully.

#### 12.9 Verify Write-Access Share File Deletion

Executed the following command to delete the temporary test file:

```powershell
Remove-Item "\\AZ-DC01\write-access\Write-Access-Test.txt" -ErrorAction Stop
```

Verified that the file no longer existed:

```powershell
Test-Path "\\AZ-DC01\write-access\Write-Access-Test.txt"
```

![Write-access network share file deletion verification](./screenshots/39-Client01-Write-Access-File-Deletion.png)

*Supplementary Screenshot 39: Successful deletion of the temporary write-access test file and verification that the file no longer existed.*

The Test-Path command returned:

```text
False
```

| Verification Item | Result |
|---|---|
| Temporary File Deletion | Successful |
| Test-Path After Deletion | False |
| Delete Permission | Verified |
| Temporary Write-Access Test File Cleanup | Completed |

These tests confirmed that the standard employee could create and delete files within the write-access network share.

File content modification and retrieval were independently demonstrated within the accounting network share rather than repeated within the write-access share.

**Result:** Write-access share file deletion verified successfully.

#### 12.10 Verify Restricted Network Share Access

Executed the following command:

```powershell
Test-Path "\\AZ-DC01\no-access"
```

PowerShell returned an access-denied error and a False result.

Executed an additional command to attempt directory enumeration:

```powershell
Get-ChildItem "\\AZ-DC01\no-access" -ErrorAction Stop
```

![Restricted network share access denial](./screenshots/40-Client01-No-Access-Permission-Denied.png)

*Supplementary Screenshot 40: Verification that the standard employee was denied access when attempting to access and enumerate the restricted no-access network share.*

The directory enumeration attempt returned an access-denied error associated with an UnauthorizedAccessException.

| Verification Item | Expected Result | Actual Result |
|---|---|---|
| Server Network Connectivity | Successful | Successful |
| Restricted Share Access | Denied | Denied |
| Test-Path | False with Access-Denied Error | False with Access-Denied Error |
| Directory Enumeration | Restricted | Restricted |
| UnauthorizedAccessException | Expected | Encountered |

The False result did not indicate that the network share was missing.

The existence of the no-access share had already been independently verified using Get-SmbShare on AZ-DC01.

The accompanying access-denied errors established that the employee was not authorized to access the restricted resource.

**Result:** Restricted network share access denial verified successfully.

#### Effective Network Share Permission Comparison

The following table summarizes the file operations independently tested during supplementary client-side verification.

| Verification Item | read-access | write-access | no-access | accounting |
|---|---|---|---|---|
| Directory Accessibility | Allowed | Allowed | Denied | Allowed |
| Directory Enumeration | Not Separately Tested | Not Separately Tested | Denied | Allowed |
| File Creation | Denied | Allowed | Not Attempted | Allowed |
| File Content Modification | Not Tested | Not Tested | Not Attempted | Allowed |
| File Content Reading | Not Tested | Not Tested | Not Attempted | Allowed |
| File Deletion | Not Tested | Allowed | Not Attempted | Allowed |
| Overall Access Test | Passed | Passed | Passed | Passed |

The accounting share results reflect the employee's authorized ACCOUNTANTS security group membership at the time of supplementary verification.

Operations identified as Not Tested or Not Attempted were not independently performed during this supplementary verification and are not presented as completed tests.

#### Effective Permission Analysis

The supplementary client-side verification demonstrated the relationship between the configured SMB permissions, underlying NTFS permissions, and actual employee access.

| Network Share | Applicable SMB Permission | Relevant NTFS Permission | Observed Employee Access |
|---|---|---|---|
| read-access | Read | Authenticated Users Modify | Directory accessible; file creation denied |
| write-access | Change | Authenticated Users Modify | File creation and deletion allowed |
| no-access | No Applicable Employee Allow Entry | Broader filesystem permissions | Directory access denied |
| accounting | Change through ACCOUNTANTS | ACCOUNTANTS Modify and inherited Authenticated Users Modify | Directory access and tested file operations allowed |

The results demonstrate that broader NTFS permissions do not override restrictions imposed by the applicable SMB share permissions.

The underlying NTFS permissions remain an identified security hardening opportunity.

#### Network Access Troubleshooting Methodology

The supplementary verification demonstrates a layered approach to investigating network file-sharing issues.

| Troubleshooting Layer | Verification Method | Purpose |
|---|---|---|
| User Identity | whoami | Confirm the authenticated account |
| Active Group Membership | whoami /groups | Confirm applicable security groups |
| Network Connectivity | Test-NetConnection | Verify connectivity to TCP port 445 |
| Share Accessibility | Test-Path | Check resource accessibility |
| Directory Enumeration | Get-ChildItem | Verify access to directory contents |
| File Creation | New-Item | Verify file creation capability |
| File Modification | Set-Content | Verify content modification capability |
| File Reading | Get-Content | Verify content retrieval |
| File Deletion | Remove-Item | Verify deletion capability |
| Share Permissions | Get-SmbShareAccess | Inspect server-side SMB access control |
| Filesystem Permissions | icacls | Inspect server-side NTFS access control |

This methodology demonstrates how IT support professionals can distinguish connectivity problems, authentication issues, missing security group membership, and resource permission restrictions.

Rather than relying on a single command or graphical error message, the verification combines multiple sources of evidence to evaluate the employee's effective network access.

#### Positive and Negative Security Testing

Both authorized and unauthorized operations were evaluated during the supplementary verification.

**Positive Access Tests**

- Successful employee authentication.
- Active ACCOUNTANTS security group membership.
- Successful SMB network connectivity.
- Successful accounting share access.
- Successful accounting file creation, modification, reading, and deletion.
- Successful write-access file creation and deletion.

**Negative Access Tests**

- Denied file creation within the read-access network share.
- Denied access to the no-access network share.
- Denied directory enumeration within the no-access network share.

The negative access tests produced intentional access-denied errors.

These errors represented successful enforcement of the configured access restrictions rather than unexpected implementation failures.

#### Temporary Test File Cleanup

The supplementary verification used temporary files to demonstrate permitted file operations.

| Temporary Test File | Network Share | Final Status |
|---|---|---|
| Accounting-Write-Test.txt | accounting | Successfully Deleted |
| Write-Access-Test.txt | write-access | Successfully Deleted |
| Read-Only-Test.txt | read-access | Creation Denied |

Both successfully created temporary files were removed following verification.

No existing SMB share permissions, NTFS permissions, or Active Directory security group memberships were modified during the supplementary client-side tests.

#### Verification Summary

| Verification Item | Result |
|---|---|
| Employee Identity | Verified |
| Active ACCOUNTANTS Group Membership | Verified |
| SMB TCP Port 445 Connectivity | Successful |
| Accounting Share Accessibility | Successful |
| Accounting File Creation | Successful |
| Accounting File Modification | Successful |
| Accounting File Reading | Successful |
| Accounting File Deletion | Successful |
| Read-Only Share Accessibility | Successful |
| Read-Only Share File Creation Restriction | Verified |
| Write-Access File Creation | Successful |
| Write-Access File Deletion | Successful |
| Restricted Share Access Denial | Verified |
| Restricted Share Directory Enumeration Denial | Verified |
| Temporary Test File Cleanup | Completed |

All supplementary verification items produced the expected results.

#### Expected Result

The standard domain employee should successfully authenticate to the Windows client workstation and possess active ACCOUNTANTS security group membership.

The client should successfully communicate with AZ-DC01 over TCP port 445.

The employee should be able to perform authorized file operations within the accounting and write-access network shares while encountering the intended restrictions within the read-access and no-access network shares.

Temporary files created during verification should be removed after testing.

#### Implementation Result

Successfully completed supplementary client-side verification of effective network share permissions using Windows PowerShell.

Verified the authenticated employee identity, active security group membership, SMB network connectivity, authorized file operations, and unauthorized access restrictions.

The accounting network share permitted directory access, file creation, content modification, reading, and deletion.

The write-access network share permitted file creation and deletion.

The read-access network share permitted directory access while preventing file creation.

The no-access network share denied directory access and enumeration.

The supplementary verification confirmed that the configured SMB share permissions enforced the intended network access requirements for the tested employee account.

The verification also reinforced the importance of inspecting both SMB and NTFS permissions when evaluating effective access and identifying opportunities for security hardening.

All successfully created temporary test files were removed.

This completed the implementation and supplementary verification portion of Stage 5 of the A&J Market IT Infrastructure Lab.

[Back to Top](#top)

---
## 5. Final Results

### Project Completion Summary

Successfully completed Stage 5 of the A&J Market IT Infrastructure Lab by configuring, managing, and validating SMB network file shares within a Windows Server 2025 Active Directory domain environment hosted in Microsoft Azure.

The project demonstrated centralized network file sharing, security group-based access management, employee authorization, SMB and NTFS permission analysis, and practical IT support troubleshooting.

Four network shares were configured on AZ-DC01 and tested from the domain-joined Windows 11 client workstation, AZ-CLIENT01.

The original graphical implementation was supplemented with PowerShell verification to provide additional evidence of the existing configuration and effective employee access permissions.

### Completed Project Objectives

- [x] Create four directories for network file sharing.
- [x] Configure four SMB network shares.
- [x] Configure read-only network share permissions.
- [x] Configure write-access network share permissions.
- [x] Configure restricted administrative network share permissions.
- [x] Connect to network shares from a domain-joined Windows 11 client.
- [x] Verify standard employee access restrictions.
- [x] Create the ACCOUNTANTS Global Security group.
- [x] Configure department-specific network share permissions.
- [x] Verify accounting share access denial before group membership.
- [x] Assign the employee to the ACCOUNTANTS security group.
- [x] Verify successful accounting share access after group membership.
- [x] Inspect SMB share permissions using PowerShell.
- [x] Inspect NTFS filesystem permissions using icacls.
- [x] Verify Active Directory security group properties and membership.
- [x] Verify employee identity and active security group membership.
- [x] Verify SMB connectivity over TCP port 445.
- [x] Validate authorized file creation, modification, reading, and deletion.
- [x] Validate unauthorized network access restrictions.
- [x] Remove temporary files created during supplementary testing.
- [x] Identify opportunities for additional filesystem security hardening.

### Final Infrastructure Configuration

| Component | Final Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Resource Group | rg-ad-infrastructure |
| Region | East US 2 |
| Virtual Network | net-corp-network |
| Virtual Network Address Space | 10.0.0.0/16 |
| Subnet | 10.0.0.0/24 |
| Active Directory Domain | corp.ajmarket.test |
| Domain Controller | AZ-DC01 |
| Domain Controller Operating System | Windows Server 2025 Datacenter |
| Domain Controller Private IP | 10.0.0.4 |
| Client Workstation | AZ-CLIENT01 |
| Client Operating System | Windows 11 Pro |
| Client Private IP | 10.0.0.5 |
| Client DNS Server | 10.0.0.4 |
| File Sharing Protocol | SMB |
| SMB Communication Port | TCP 445 |
| Test Employee Account | CORP\qip.tese |

### Final Network Share Configuration

| Network Share | Local Directory | UNC Network Path |
|---|---|---|
| read-access | `C:\read-access` | `\\AZ-DC01\read-access` |
| write-access | `C:\write-access` | `\\AZ-DC01\write-access` |
| no-access | `C:\no-access` | `\\AZ-DC01\no-access` |
| accounting | `C:\accounting` | `\\AZ-DC01\accounting` |

### Final SMB Share Permissions

| Network Share | Authorized Security Group | Access Control Type | SMB Permission |
|---|---|---|---|
| read-access | CORP\Domain Users | Allow | Read |
| write-access | CORP\Domain Users | Allow | Change |
| no-access | CORP\Domain Admins | Allow | Change |
| accounting | CORP\ACCOUNTANTS | Allow | Change |

The supplementary PowerShell verification confirmed that all four project-specific network shares were configured with their intended SMB share permissions.

### Final Active Directory Security Group Configuration

| Configuration Item | Final Value |
|---|---|
| Group Name | ACCOUNTANTS |
| Domain Group Name | CORP\ACCOUNTANTS |
| Group Category | Security |
| Group Scope | Global |
| Organizational Unit | _ADMINS |
| Assigned Employee | Qip Tese |
| Employee Username | qip.tese |
| Associated Resource | accounting network share |

The ACCOUNTANTS security group provided a centralized method of managing department-specific network access without assigning permissions directly to individual employee accounts.

### Final Employee Access Verification

| Network Share | Tested Operation | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| read-access | Open Shared Directory | Allowed | Allowed | Passed |
| read-access | Create File | Denied | Denied | Passed |
| write-access | Open Shared Directory | Allowed | Allowed | Passed |
| write-access | Create File | Allowed | Allowed | Passed |
| write-access | Delete File | Allowed | Allowed | Passed |
| no-access | Open Shared Directory | Denied | Denied | Passed |
| no-access | Enumerate Directory | Denied | Denied | Passed |
| accounting | Access Before Group Membership | Denied | Denied | Passed |
| accounting | Access After Group Membership | Allowed | Allowed | Passed |
| accounting | Enumerate Directory | Allowed | Allowed | Passed |
| accounting | Create File | Allowed | Allowed | Passed |
| accounting | Modify File Contents | Allowed | Allowed | Passed |
| accounting | Read File Contents | Allowed | Allowed | Passed |
| accounting | Delete File | Allowed | Allowed | Passed |

All 14 summarized employee access verification items produced the expected results.

The results reflect the combined original graphical implementation and supplementary PowerShell verification activities.

### Network Connectivity and Authentication Verification

| Verification Item | Final Result |
|---|---|
| Domain Controller Network Configuration | Verified |
| Client Workstation Network Configuration | Verified |
| Server Hostname Resolution | Successful |
| SMB TCP Port 445 Connectivity | Successful |
| Employee Domain Identity | Verified |
| ACCOUNTANTS Directory-Level Membership | Verified |
| Active ACCOUNTANTS Group Membership | Verified |
| Authorized Network Share Access | Verified |
| Unauthorized Network Share Restrictions | Verified |
| Temporary Test File Cleanup | Completed |

The successful verification demonstrated that network connectivity, employee authentication, and resource authorization were functioning as intended for the tested access scenarios.

### Security Assessment

The supplementary permission inspection identified an important distinction between the configured SMB share permissions and the underlying NTFS filesystem permissions.

Although the SMB share permissions successfully enforced the intended network access restrictions, the underlying filesystem permissions included broader access entries for Authenticated Users.

| Security Finding | Assessment |
|---|---|
| SMB Share Configuration | Verified |
| SMB Share Permissions | Matched Intended Configuration |
| Group-Based Network Authorization | Verified |
| Unauthorized Employee Network Access | Successfully Restricted During Testing |
| NTFS Permissions | Broader Than Intended Network Restrictions |
| Accounting NTFS Inheritance | Additional Hardening Recommended |
| Comprehensive Filesystem-Level Least Privilege | Not Fully Implemented |

The accounting directory included an explicit Modify permission entry for the ACCOUNTANTS security group while retaining inherited Modify permissions for Authenticated Users.

The read-access directory also retained broader NTFS permissions despite its restrictive SMB Read permission.

These findings demonstrate that successful network access restrictions do not necessarily establish comprehensive filesystem-level security.

The project therefore achieved its intended network access objectives while identifying opportunities to improve the underlying security configuration.

### Project Accomplishments

#### Windows Server Administration

- Configured local directories for network file sharing.
- Published SMB network shares using Windows Advanced Sharing.
- Assigned share permissions to Active Directory security groups.
- Verified existing server-side configurations using PowerShell.

#### Active Directory Administration

- Created a Global Security group.
- Assigned employee security group membership.
- Verified group properties and membership.
- Demonstrated centralized departmental access management.
- Distinguished directory-level membership from active authentication session membership.

#### Network Administration

- Verified server and client network configurations.
- Confirmed server hostname resolution.
- Verified SMB communication over TCP port 445.
- Accessed network resources using UNC paths.
- Distinguished network connectivity from resource authorization.

#### Security and Access Control

- Configured different SMB share permission levels.
- Demonstrated group-based access control.
- Performed positive and negative access testing.
- Inspected NTFS access control entries.
- Identified inherited and explicit filesystem permissions.
- Evaluated effective network access.
- Identified opportunities for additional security hardening.

#### PowerShell and Command-Line Administration

- Retrieved configured SMB network shares.
- Inspected SMB share access control entries.
- Inspected NTFS filesystem permissions.
- Retrieved Active Directory security group properties.
- Verified employee group membership.
- Verified authenticated user identity and active security groups.
- Tested network connectivity.
- Validated file creation, modification, reading, and deletion.
- Interpreted command output and access-denied errors.

#### IT Support and Troubleshooting

- Distinguished authentication from authorization.
- Identified expected permission-related access failures.
- Demonstrated the importance of refreshing authentication sessions after group membership changes.
- Verified resource accessibility using multiple troubleshooting methods.
- Compared expected access behavior with actual test results.
- Documented configuration findings and potential corrective actions.

### Technical Skills Demonstrated

| Skill Category | Demonstrated Skills |
|---|---|
| Cloud Infrastructure | Microsoft Azure virtual machine environment administration |
| Windows Server | Network file sharing and server-side configuration verification |
| Active Directory | Security group creation and membership administration |
| Networking | DNS hostname resolution, TCP connectivity, SMB communication, and UNC paths |
| Access Management | Group-based authorization and departmental resource permissions |
| Windows Security | SMB permissions, NTFS permissions, ACLs, and access tokens |
| PowerShell | Cmdlets, pipelines, object processing, formatted output, and verification commands |
| Troubleshooting | Connectivity, authentication, authorization, and permission analysis |
| Technical Documentation | Step-by-step implementation, screenshots, command output, and verification summaries |
| Security Assessment | Identification of excessive permissions and potential hardening measures |

### Key Technical Takeaways

#### 1. Network Connectivity Does Not Guarantee Resource Access

A workstation can successfully communicate with a file-sharing server while remaining unauthorized to access specific network shares.

Connectivity and authorization must be evaluated separately.

#### 2. Authentication and Authorization Are Different

Successful domain authentication verifies a user's identity but does not automatically grant permission to every network resource.

Authorization depends on applicable permissions and security group membership.

#### 3. SMB and NTFS Permissions Work Together

Effective network file access depends on both SMB share permissions and NTFS filesystem permissions.

Broader permissions at one layer do not override restrictions imposed by the other layer.

#### 4. Security Groups Simplify Access Management

Assigning resource permissions to security groups allows administrators to manage employee access centrally.

This reduces the need to maintain individual permission entries for every employee.

#### 5. Authentication Sessions May Require Refreshing

Active Directory security group membership changes may not immediately become effective within an existing authentication session.

Signing out and signing back in provides a practical method of refreshing the employee's authentication context.

#### 6. Access-Denied Errors Can Represent Successful Security Tests

An access-denied error is not always evidence of a configuration failure.

When unauthorized access is intentionally tested, access denial demonstrates that the applicable security restriction is functioning as expected.

#### 7. Configuration Verification and Effective Access Testing Are Both Necessary

Inspecting configured permissions establishes the intended access control configuration.

Testing actual employee access establishes whether those permissions produce the expected results.

Combining both approaches provides stronger verification evidence.

#### 8. Network Share Restrictions Do Not Replace Filesystem Security

Restrictive SMB permissions can prevent unauthorized network access even when broader NTFS permissions exist.

However, comprehensive security requires appropriate permissions at both layers.

### Documentation Summary

This project includes 40 screenshots documenting the original implementation and supplementary verification activities.

| Documentation Category | Screenshot Count |
|---|---|
| Original Implementation Screenshots | 19 |
| Supplementary Verification Screenshots | 21 |
| Total Project Screenshots | 40 |

The documentation includes:

- Project overview and business scenario.
- Detailed environment configuration.
- Technologies and administrative tools used.
- Twelve implementation and verification steps.
- Original graphical configuration evidence.
- Supplementary PowerShell commands and output.
- Expected and actual access test results.
- Security assessment findings.
- Technical explanations and troubleshooting considerations.
- Final configuration and verification summaries.

Original implementation screenshots and supplementary verification screenshots are identified separately throughout the documentation.

### Documentation Limitations

The following limitations are acknowledged to maintain technical accuracy:

- The original pre-membership accounting access test did not include independent command-line verification of the employee's access token.
- The original pre-membership accounting access test was not recreated during supplementary verification.
- Reading the contents of an existing file was not independently tested within the read-access network share.
- File content modification and reading were independently demonstrated within the accounting share rather than repeated within the write-access share.
- Administrative access to the no-access share was not independently tested during supplementary employee verification.
- The supplementary verification focused on the configured environment and the tested employee account rather than every possible user account or access scenario.
- The underlying NTFS permissions were inspected but were not modified to implement additional security hardening.
- The project demonstrates a simulated enterprise environment rather than a production deployment.

These limitations do not invalidate the completed access tests but define the scope of the documented verification.

### Future Improvements

Potential enhancements to the A&J Market network file-sharing environment include:

| Improvement | Purpose |
|---|---|
| Dedicated File Server | Separate general file-sharing services from the domain controller |
| Dedicated Data Volume | Separate shared business resources from the operating system volume |
| NTFS Permission Hardening | Restrict filesystem access according to business requirements |
| Permission Inheritance Review | Identify and remove unnecessary inherited access entries |
| Dedicated Security Groups OU | Improve Active Directory group organization |
| AGDLP Implementation | Establish a scalable group-based permission management structure |
| Additional Departmental Shares | Extend group-based access management to other business departments |
| File Access Auditing | Monitor selected file access and permission-related security events |
| Access-Based Enumeration | Hide shared folder contents that users are not authorized to access |
| Backup and Recovery Testing | Verify the recoverability of shared business resources |
| Additional Employee Access Testing | Validate permissions across multiple employee accounts |
| Periodic Access Reviews | Ensure security group memberships remain appropriate |
| PowerShell Automation | Automate repetitive share configuration and permission verification tasks |
| IT Service Desk Integration | Document access requests, approvals, troubleshooting, and resolutions |

These improvements represent potential future enhancements and were not implemented during Stage 5.

### Conclusion

Stage 5 of the A&J Market IT Infrastructure Lab successfully demonstrated the configuration, administration, and verification of network file-sharing services within a Windows Server 2025 Active Directory environment hosted in Microsoft Azure.

The project established four SMB network shares with different access requirements and demonstrated how Active Directory security groups can be used to manage department-specific network authorization.

Employee access testing confirmed that the configured SMB share permissions produced the intended access restrictions.

Supplementary PowerShell verification provided additional evidence of server configuration, security group membership, network connectivity, and effective file access.

The project also identified broader underlying NTFS permissions, demonstrating the importance of evaluating multiple permission layers and recognizing opportunities for security hardening.

Through this implementation, I developed practical experience in Windows Server administration, Active Directory security group management, network file sharing, access control, PowerShell verification, and IT support troubleshooting.

This project strengthened my understanding of how enterprise IT environments manage shared resources, employee authorization, and network security.

### A&J Market IT Infrastructure Lab Completion

Stage 5 concludes the five-stage A&J Market IT Infrastructure Lab.

| Stage | Project | Status |
|---|---|---|
| Stage 1 | Azure Infrastructure Deployment | Completed |
| Stage 2 | Active Directory | Completed |
| Stage 3 | Account Security and Group Policy | Completed |
| Stage 4 | DNS Configuration and Troubleshooting | Completed |
| Stage 5 | Network File Shares and Permissions | Completed |

Together, these five stages demonstrate the deployment, configuration, administration, security, and troubleshooting of a simulated enterprise Windows Server infrastructure environment.

[Return to Main Project Repository](../README.md)

[Back to Top](#top)

---
