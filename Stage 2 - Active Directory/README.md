<a name="top"></a>
# Stage 2 — Active Directory Implementation
## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Environment Configuration](#2-environment-configuration)
- [3. Technologies Used](#3-technologies-used)
- [4. Step-by-Step Implementation](#4-step-by-step-implementation)
  - [Step 1: Install Active Directory Domain Services](#step-1-install-active-directory-domain-services-ad-ds)
  - [Step 2: Promote AZ-DC01 to a Domain Controller](#step-2-promote-az-dc01-to-a-domain-controller)
  - [Step 3: Create Organizational Units](#step-3-create-organizational-units-ous)
  - [Step 4: Create a Domain Administrator Account](#step-4-create-a-domain-administrator-account)
  - [Step 5: Create 20 Employee Accounts Using PowerShell](#step-5-create-20-employee-accounts-using-powershell)
  - [Step 6: Join AZ-CLIENT01 to the Domain](#step-6-join-az-client01-to-the-domain)
  - [Step 7: Test Employee Domain Authentication](#step-7-test-employee-domain-authentication)
- [5. Final Results](#5-final-results)

---


## 1. Project Overview

The second stage of the A&J Market IT Infrastructure Lab focuses on implementing Active Directory Domain Services (AD DS) to establish centralized identity, authentication, and computer management within a simulated small business environment.

Building upon the Azure infrastructure deployed in Stage 1, the Windows Server 2025 virtual machine (AZ-DC01) was configured as a domain controller for the newly established Active Directory domain, `corp.ajmarket.test`.

Organizational Units (OUs) were created to separate administrators, employees, and client computers. PowerShell automation was used to provision 20 employee accounts, demonstrating an efficient approach to bulk user account creation.

The Windows 11 client workstation (AZ-CLIENT01) was joined to the domain, and employee authentication, domain connectivity, and DNS functionality were verified.


### Project Objectives

- Install Active Directory Domain Services (AD DS).
- Promote Windows Server 2025 to a domain controller.
- Establish a new Active Directory forest and domain.
- Create and organize Organizational Units (OUs).
- Configure a dedicated domain administrator account.
- Automate the creation of 20 employee accounts using PowerShell.
- Join a Windows 11 workstation to the Active Directory domain.
- Verify domain membership and secure channel connectivity.
- Validate employee authentication and security group membership.
- Verify domain controller discovery and DNS service records.

### Documentation Note

This documentation includes original implementation screenshots, recreated configuration demonstrations, and verification screenshots captured after the initial deployment.

Recreated demonstrations are identified throughout the project.

The completed Active Directory environment provides the foundation for Stage 3, which focuses on account security and Group Policy.

[↑ Back to Top](#top)

---
## 2. Environment Configuration

| Component | Configuration |
| --- | --- |
| Organization | A&J Market (Simulated Business) |
| Cloud Platform | Microsoft Azure |
| Domain Controller | `AZ-DC01` |
| Server Operating System | Windows Server 2025 Datacenter |
| Domain Controller Private IP | `10.0.0.4` |
| Server IP Allocation | Static (Azure network interface) |
| Client Computer | `AZ-CLIENT01` |
| Client Operating System | Windows 11 Pro |
| Client Private IP | `10.0.0.5` |
| Client DNS Server | `10.0.0.4` |
| Active Directory Domain | `corp.ajmarket.test` |
| Forest Root Domain | `corp.ajmarket.test` |
| NetBIOS Domain Name | `CORP` |
| Domain Functional Level | Windows Server 2025 |
| Forest Functional Level | Windows Server 2025 |
| Global Catalog | Enabled |
| Administrator Account | `CORP\john_admin` |
| Administrator Security Group | Domain Admins |
| Administrator OU | `_ADMINS` |
| Employee OU | `_EMPLOYEES` |
| Client Computer OU | `_CLIENTS` |
| Employee Accounts Created | 20 |
| PowerShell Version | Windows PowerShell 5.1 |
| Script Development Environment | Windows PowerShell ISE |
| Remote Access Protocol | RDP |
| Remote Access Application | Windows App for macOS |
| Host Computer | Apple MacBook |

The domain controller provides centralized authentication, directory services, and DNS resolution for the A&J Market network.

The Windows 11 client workstation uses the domain controller as its DNS server, allowing it to locate Active Directory services and authenticate domain users.
[↑ Back to Top](#top)

---

## 3. Technologies Used

| Technology | Purpose |
| --- | --- |
| Microsoft Azure | Cloud infrastructure hosting and management |
| Azure Virtual Machines | Hosting the domain controller and client workstation |
| Windows Server 2025 Datacenter | Server operating system for centralized domain administration |
| Windows 11 Pro | Domain-joined employee workstation |
| Active Directory Domain Services (AD DS) | Centralized identity, authentication, and resource management |
| Active Directory Users and Computers (ADUC) | Management of user accounts, groups, computers, and Organizational Units |
| Server Manager | Installation and management of Windows Server roles and features |
| Organizational Units (OUs) | Logical organization of administrators, employees, and computers |
| Active Directory Security Groups | Management of user privileges and resource access |
| Domain Name System (DNS) | Domain name resolution and Active Directory service discovery |
| Windows PowerShell 5.1 | Administrative automation and configuration verification |
| Windows PowerShell ISE | Development and execution of employee account creation scripts |
| Active Directory PowerShell Module | Programmatic management of Active Directory objects |
| Remote Desktop Protocol (RDP) | Remote access and administration of Windows virtual machines |
| Windows App for macOS | Remote connectivity from the host computer |
| LDAP | Directory service communication and discovery |
| Kerberos | Domain-based authentication |
| NLTest | Domain controller discovery and connectivity verification |
| NSLookup | DNS resolution and service record verification |
[↑ Back to Top](#top)

---
## 4. Step-by-Step Implementation

### Step 1: Install Active Directory Domain Services (AD DS)

#### Objective

Install the Active Directory Domain Services server role on AZ-DC01 to prepare the server for promotion to a domain controller.

#### Implementation

1. Connect to AZ-DC01 using Windows App for macOS.
2. Sign in using an administrative account.
3. Open Server Manager.
4. Select **Manage** in the upper-right corner.
5. Select **Add Roles and Features**.
6. On the Before You Begin page, select **Next**.
7. Select **Role-based or feature-based installation**.
8. Select **Next**.
9. Choose **Select a server from the server pool**.
10. Select AZ-DC01, which uses the private IP address `10.0.0.4`.
11. Select **Next**.
12. Locate and select **Active Directory Domain Services**.
13. When prompted, select **Add Features** to include the required management tools.
14. Select **Next** through the remaining configuration pages.
15. Review the installation selections on the Confirmation page.
16. Select **Install**.
17. Wait for the installation to complete.

#### Expected Result

Active Directory Domain Services is successfully installed on AZ-DC01, preparing the server for promotion to a domain controller.

#### Screenshot Evidence

The following screenshots include original implementation evidence and recreated demonstrations of the AD DS installation process.

**Installation Type — Recreated Demonstration**

![Role-Based Installation](./screenshots/13-ADDS-Installation-Type-Demo.png)

The role-based or feature-based installation option was selected.

**Destination Server — Recreated Demonstration**

![Destination Server Selection](./screenshots/14-ADDS-Destination-Server-Demo.png)

AZ-DC01 was selected as the destination server, with private IP address `10.0.0.4`.

**Server Role Selection — Recreated Demonstration**

![Server Role Selection](./screenshots/15-ADDS-Server-Role-Selection-Demo.png)

AD DS and DNS Server are already marked as installed because this screenshot was captured after the original deployment.

**AD DS Installation — Original Implementation**

![AD DS Installation Selection](./01-ADDS-Installation-Selection.png)

**Successful Installation — Original Implementation**

![AD DS Installation Successful](./02-ADDS-Installation-Success.png)

#### Verification

Confirmed that Active Directory Domain Services was installed on AZ-DC01, preparing the server for domain controller promotion.
[↑ Back to Top](#top)

---

### Step 2: Promote AZ-DC01 to a Domain Controller

#### Objective

Promote AZ-DC01 to a domain controller and establish a new Active Directory forest and domain for A&J Market.

#### Implementation

1. Open Server Manager on AZ-DC01.
2. Select the notification flag in the upper-right corner.
3. Select **Promote this server to a domain controller**.
4. Under Deployment Configuration, select **Add a new forest**.
5. Enter `corp.ajmarket.test` as the root domain name.
6. Select **Next**.
7. Configure the forest and domain functional levels as Windows Server 2025.
8. Ensure **Domain Name System (DNS) Server** and **Global Catalog (GC)** are selected.
9. Configure a Directory Services Restore Mode (DSRM) password.
10. Continue through DNS Options without creating a DNS delegation.
11. Confirm `CORP` as the NetBIOS domain name.
12. Accept the default Active Directory database, log, and SYSVOL paths.
13. Review the configuration selections.
14. Run the prerequisite checks.
15. Confirm that all prerequisite checks passed.
16. Select **Install** to begin the domain controller promotion.
17. Allow the server to restart automatically.
18. Reconnect to AZ-DC01 using domain administrator credentials.
19. Open **Server Manager > Tools > Active Directory Users and Computers**.
20. Verify that `corp.ajmarket.test` appears in the directory.

#### Expected Result

AZ-DC01 successfully becomes the domain controller for the newly established `corp.ajmarket.test` Active Directory forest.

#### Screenshot Evidence

**New Forest Configuration — Original Implementation**

![Active Directory New Forest Configuration](./03-AD-New-Forest-Configuration.png)

A new Active Directory forest was configured using `corp.ajmarket.test` as the root domain name.

**Prerequisite Check — Original Implementation**

![Active Directory Prerequisite Check](./04-ADDS-Prerequisite-Check.png)

All prerequisite checks passed, allowing the domain controller promotion to proceed.

The wizard displayed warnings related to static IP configuration and DNS delegation. These warnings did not prevent installation. The server's private IP allocation was configured as static through the Azure network interface, and DNS delegation was not required for this standalone lab forest.

**Active Directory Domain — Original Implementation**

![Active Directory Domain Verification](./06-AD-Domain-Verification.png)

Active Directory Users and Computers displayed the newly established `corp.ajmarket.test` domain following server promotion.

#### PowerShell Verification

Additional PowerShell commands were executed after the initial deployment to validate the Active Directory configuration.

**Domain Configuration Verification**

```powershell
Get-ADDomain
```

![Active Directory Domain Verification PowerShell](./screenshots/16-AD-Domain-Verification-PowerShell.png)

The command confirmed:

- DNS root: `corp.ajmarket.test`
- NetBIOS domain name: `CORP`
- Domain functional level: `Windows2025Domain`
- PDC Emulator: AZ-DC01
- RID Master: AZ-DC01
- Infrastructure Master: AZ-DC01

**Forest Configuration Verification**

```powershell
Get-ADForest
```

![Active Directory Forest Verification PowerShell](./screenshots/17-AD-Forest-Verification-PowerShell.png)

The command confirmed:

- Forest root: `corp.ajmarket.test`
- Forest functional level: `Windows2025Forest`
- Schema Master: AZ-DC01
- Domain Naming Master: AZ-DC01
- Global Catalog server: AZ-DC01

**Domain Controller Verification**

```powershell
Get-ADDomainController
```

![Active Directory Domain Controller Verification](./screenshots/18-AD-Domain-Controller-Verification.png)

The command confirmed:

- Domain controller hostname: `AZ-DC01.corp.ajmarket.test`
- IPv4 address: `10.0.0.4`
- Operating system: Windows Server 2025 Datacenter
- Domain controller enabled: True
- Global Catalog enabled: True
- Read-only domain controller: False
- Active Directory site: `Default-First-Site-Name`

#### Verification

Successfully verified that AZ-DC01 was operating as a writable domain controller and Global Catalog server for the `corp.ajmarket.test` domain.

All five Flexible Single Master Operations (FSMO) roles were assigned to AZ-DC01, as expected in this single-domain-controller lab environment.

The Active Directory infrastructure was ready for Organizational Unit creation and user account provisioning.
[↑ Back to Top](#top)

---


### Step 3: Create Organizational Units (OUs)

#### Objective

Establish a logical Active Directory structure to separate employee accounts, administrative accounts, and client computers within the A&J Market domain.

Organizational Units allow administrators to organize directory objects, delegate administrative responsibilities, and apply targeted Group Policies.

#### Implementation

1. Connect to AZ-DC01 using Windows App for macOS.
2. Sign in using a domain administrator account.
3. Open Server Manager.
4. Select **Tools > Active Directory Users and Computers**.
5. Expand the `corp.ajmarket.test` domain.
6. Right-click the domain name.
7. Select **New > Organizational Unit**.
8. Enter `_EMPLOYEES` as the Organizational Unit name.
9. Ensure **Protect container from accidental deletion** is selected.
10. Select **OK**.
11. Repeat the process to create `_ADMINS`.
12. Repeat the process to create `_CLIENTS`.
13. Verify that all three Organizational Units appear directly under the domain.

#### Organizational Unit Structure

| Organizational Unit | Purpose |
| --- | --- |
| `_ADMINS` | Stores dedicated administrative user accounts |
| `_EMPLOYEES` | Stores standard employee user accounts |
| `_CLIENTS` | Stores domain-joined client computer objects |

The resulting directory structure is:

```text
corp.ajmarket.test
├── _ADMINS
├── _CLIENTS
└── _EMPLOYEES
```

#### Expected Result

Three Organizational Units are successfully created within the `corp.ajmarket.test` domain, providing a structured foundation for centralized administration and future Group Policy deployment.

#### Screenshot Evidence

**Organizational Unit Creation — Recreated Demonstration**

![Organizational Unit Creation](./screenshots/19-AD-New-Organizational-Unit-Menu-Demo.png)

The New Organizational Unit option was accessed by right-clicking the Active Directory domain.

**Organizational Unit Configuration — Recreated Demonstration**

![Organizational Unit Configuration](./screenshots/20-AD-Organizational-Unit-Creation-Demo.png)

The `_EMPLOYEES` Organizational Unit was configured with protection against accidental deletion enabled.

This demonstration was recreated after the original deployment. No duplicate Organizational Unit was created.

**Organizational Unit Structure — Original Implementation**

![Active Directory Organizational Units](./07-Active-Directory-OUs.png)

The original implementation established separate Organizational Units for administrators, employees, and client computers.

**Completed Organizational Unit Structure — Post-Deployment Verification**

![Completed Organizational Unit Structure](./screenshots/21-AD-Completed-OU-Structure.png)

The completed directory structure was verified through Active Directory Users and Computers.

#### Verification

Confirmed that the following Organizational Units existed within the `corp.ajmarket.test` domain:

- `_ADMINS`
- `_EMPLOYEES`
- `_CLIENTS`

The Organizational Unit structure provides a foundation for administrative separation, employee account provisioning, computer management, and targeted Group Policy application.
[↑ Back to Top](#top)

---



### Step 4: Create a Domain Administrator Account

#### Objective

Create a dedicated domain administrator account to perform administrative tasks within the A&J Market Active Directory environment.

Separating administrative accounts from standard employee accounts supports better security practices and reduces unnecessary use of elevated privileges.

#### Implementation

1. Connect to AZ-DC01 using Windows App for macOS.
2. Sign in using an existing domain administrator account.
3. Open Server Manager.
4. Select **Tools > Active Directory Users and Computers**.
5. Expand the `corp.ajmarket.test` domain.
6. Locate and right-click the `_ADMINS` Organizational Unit.
7. Select **New > User**.
8. Enter `John` as the first name.
9. Enter `Fitz` as the last name.
10. Enter `john_admin` as the user logon name.
11. Select **Next**.
12. Configure a secure account password.
13. Complete the user creation wizard.
14. Locate the newly created John Fitz account.
15. Right-click the account and select **Properties**.
16. Select the **Member Of** tab.
17. Select **Add**.
18. Enter `Domain Admins` as the group name.
19. Select **Check Names** to resolve the security group.
20. Select **OK**.
21. Select **Apply**, followed by **OK**.
22. Verify that the account appears within the `_ADMINS` Organizational Unit.

#### Administrator Account Configuration

| Component | Configuration |
| --- | --- |
| First Name | John |
| Last Name | Fitz |
| Display Name | John Fitz |
| Username | `john_admin` |
| Domain Logon | `CORP\john_admin` |
| User Principal Name | `john_admin@corp.ajmarket.test` |
| Organizational Unit | `_ADMINS` |
| Administrative Security Group | Domain Admins |
| Default Security Group | Domain Users |
| Account Purpose | Dedicated domain administration |

#### Expected Result

The dedicated administrator account is successfully created within the `_ADMINS` Organizational Unit and assigned membership in the Domain Admins security group.

#### Screenshot Evidence

**Administrator Account Creation — Recreated Demonstration**

![Administrator Account Creation](./screenshots/22-AD-Administrator-Account-Creation-Demo.png)

The user creation wizard demonstrates how the John Fitz administrator account was configured.

This demonstration was recreated after the original deployment. No duplicate administrator account was created.

**Administrator Account — Original Implementation**

![Active Directory Administrator Account](./08-AD-Administrator-Account.png)

The original implementation shows the John Fitz account successfully created within the `_ADMINS` Organizational Unit.

**Administrator Group Membership — Post-Deployment Verification**

![Administrator Group Membership](./screenshots/23-AD-Administrator-Group-Membership.png)

The Member Of tab confirms that the administrator account belongs to the Domain Admins and Domain Users security groups.

#### PowerShell Verification

The following PowerShell command was executed on AZ-DC01 to independently verify the administrator account's security group membership.

```powershell
Get-ADPrincipalGroupMembership -Identity john_admin |
    Select-Object Name, GroupCategory, GroupScope
```

![Administrator PowerShell Verification](./screenshots/24-AD-Administrator-PowerShell-Verification.png)

The command returned the following security group memberships:

| Group Name | Group Category | Group Scope |
| --- | --- | --- |
| Domain Users | Security | Global |
| Domain Admins | Security | Global |

The results confirm that the account was assigned the intended domain administrator privileges.

#### Security Considerations

- Administrative accounts should be separated from standard employee accounts.
- Domain Admins membership should be restricted to authorized administrators.
- Administrative credentials should not be used for routine employee activities.
- Passwords should never be included in public documentation or screenshots.
- The principle of least privilege should be followed when assigning permissions.

#### Verification

Successfully verified that `CORP\john_admin` exists within the `_ADMINS` Organizational Unit and belongs to the Domain Admins security group.

Both Active Directory Users and Computers and PowerShell were used to validate the account configuration.

The dedicated administrator account provides the necessary privileges for subsequent domain administration and employee account provisioning tasks.
[↑ Back to Top](#top)

---


### Step 5: Create 20 Employee Accounts Using PowerShell

#### Objective

Automate the creation of 20 employee accounts within Active Directory using PowerShell, reducing the time and manual effort required to provision individual user accounts.

This implementation simulates the onboarding of multiple employees within the A&J Market business environment.

#### Implementation

1. Connect to AZ-DC01 using Windows App for macOS.
2. Sign in using the dedicated domain administrator account.
3. Open the Windows Start menu.
4. Search for **Windows PowerShell ISE**.
5. Right-click the application and select **Run as administrator**.
6. Create a new PowerShell script.
7. Import the Active Directory PowerShell module.
8. Configure the script to generate 20 employee accounts.
9. Retrieve the Active Directory domain information using `Get-ADDomain`.
10. Configure the destination Organizational Unit as `_EMPLOYEES`.
11. Configure an initial password for the simulated employee accounts.
12. Define a function to generate randomized employee names.
13. Generate usernames using the first-name and last-name naming convention.
14. Configure the required user account attributes.
15. Use the `New-ADUser` cmdlet to create each employee account.
16. Configure the accounts to be enabled upon creation.
17. Execute the script using Windows PowerShell ISE.
18. Review the script execution output.
19. Open Active Directory Users and Computers.
20. Navigate to the `_EMPLOYEES` Organizational Unit.
21. Verify that the employee accounts were created successfully.

#### PowerShell Script Configuration

| Component | Configuration |
| --- | --- |
| Script Name | `# A&J Market - Employee Account Creation.ps1` |
| Scripting Language | PowerShell |
| Development Environment | Windows PowerShell ISE |
| PowerShell Module | ActiveDirectory |
| Number of Accounts | 20 |
| Destination OU | `_EMPLOYEES` |
| Domain | `corp.ajmarket.test` |
| Username Convention | `firstname.lastname` |
| Account Status | Enabled |
| Name Generation | Randomized |
| Account Creation Cmdlet | `New-ADUser` |

#### PowerShell Commands and Functions

| Command or Function | Purpose |
| --- | --- |
| `Import-Module ActiveDirectory` | Loads the Active Directory PowerShell module |
| `Get-ADDomain` | Retrieves domain configuration information |
| `ConvertTo-SecureString` | Converts the configured password into a SecureString object |
| `Get-Random` | Generates randomized values for employee names |
| `Generate-Random-Name` | Custom function used to generate simulated employee names |
| `New-ADUser` | Creates new Active Directory user accounts |
| `Get-ADUser` | Retrieves Active Directory user account information |
| `Select-Object` | Displays selected account properties |
| `Measure-Object` | Counts the retrieved employee accounts |

#### Script Logic

The PowerShell script performs the following operations:

1. Imports the Active Directory module.
2. Defines the number of employee accounts to create.
3. Retrieves the domain's distinguished name.
4. Determines the destination Organizational Unit.
5. Prepares the initial account password.
6. Generates randomized first and last names.
7. Constructs a username for each employee.
8. Creates each employee account using `New-ADUser`.
9. Repeats the account creation process 20 times.
10. Displays a completion message.

#### Expected Result

Twenty enabled employee accounts are successfully created within the `_EMPLOYEES` Organizational Unit.

#### Screenshot Evidence

**Employee Account Creation Script — Post-Deployment Documentation**

![PowerShell Employee Creation Script](./screenshots/25-AD-PowerShell-Employee-Creation-Script.png)

The recovered PowerShell script demonstrates the automation logic used during the original employee account provisioning process.

Sensitive password information is excluded from public documentation.

**Employee Account Creation — Original Implementation**

![20 Employee Accounts Created Using PowerShell](./09-AD-20-Employee-Accounts.png)

The original implementation shows the employee account creation results within Active Directory Users and Computers.

#### PowerShell Verification

Additional PowerShell commands were executed after the original deployment to independently verify the employee accounts.

**Employee Account Verification**

```powershell
Get-ADUser -Filter * -SearchBase "OU=_EMPLOYEES,DC=corp,DC=ajmarket,DC=test" |
    Select-Object Name, SamAccountName, Enabled
```

![PowerShell Employee Account Verification](./screenshots/26-AD-PowerShell-Employee-Account-Verification.png)

This command retrieves employee accounts from the `_EMPLOYEES` Organizational Unit and displays their names, usernames, and enabled status.

The results confirmed that the employee accounts were enabled and available for domain authentication.

**Employee Account Count Verification**

```powershell
Get-ADUser -Filter * -SearchBase "OU=_EMPLOYEES,DC=corp,DC=ajmarket,DC=test" |
    Measure-Object
```

![PowerShell Employee Account Count](./screenshots/27-AD-PowerShell-Employee-Account-Count.png)

The command returned a count of 20, confirming that the intended number of employee accounts existed within the destination Organizational Unit.

#### Security Considerations

The original script used a shared initial password for simulated employee accounts in an isolated lab environment.

In a production environment, the following security improvements should be implemented:

- Generate unique temporary passwords for each employee.
- Require employees to change their passwords at first sign-in.
- Avoid storing plaintext passwords within scripts.
- Use secure credential input or approved secret management solutions.
- Check for duplicate usernames before creating accounts.
- Implement error handling and account creation logging.
- Follow the principle of least privilege.

#### Verification

Successfully verified the creation of 20 enabled employee accounts within the `_EMPLOYEES` Organizational Unit.

Both Active Directory Users and Computers and PowerShell were used to validate the results.

The employee account `CORP\qip.tese` was selected for subsequent domain authentication and security testing.

This implementation demonstrates how PowerShell automation can improve the efficiency of employee onboarding and centralized user account management.
[↑ Back to Top](#top)

---

### Step 6: Join AZ-CLIENT01 to the Domain

#### Objective

Join the Windows 11 client workstation to the A&J Market Active Directory domain to enable centralized authentication, computer management, and future Group Policy deployment.

#### Implementation

1. Verify that AZ-CLIENT01 is connected to the same Azure virtual network as AZ-DC01.
2. Verify that the client uses `10.0.0.4` as its DNS server.
3. Connect to AZ-CLIENT01 using Windows App for macOS.
4. Sign in using the existing local administrator account.
5. Press **Windows + R** to open the Run dialog.
6. Enter `sysdm.cpl` and select **OK**.
7. Navigate to the **Computer Name** tab.
8. Select **Change**.
9. Under Member of, select **Domain**.
10. Enter `corp.ajmarket.test` as the domain name.
11. Select **OK**.
12. When prompted, provide authorized domain administrator credentials using `CORP\john_admin`.
13. Confirm the successful domain join notification.
14. Restart AZ-CLIENT01 to apply the domain membership configuration.
15. Connect to AZ-DC01.
16. Open **Server Manager > Tools > Active Directory Users and Computers**.
17. Expand the `corp.ajmarket.test` domain.
18. Locate AZ-CLIENT01 within the default Computers container.
19. Right-click the AZ-CLIENT01 computer object and select **Move**.
20. Select the `_CLIENTS` Organizational Unit.
21. Select **OK**.
22. Verify that AZ-CLIENT01 appears within the `_CLIENTS` Organizational Unit.

#### Client Configuration

| Component | Configuration |
| --- | --- |
| Computer Name | `AZ-CLIENT01` |
| Operating System | Windows 11 Pro |
| Private IP Address | `10.0.0.5` |
| DNS Server | `10.0.0.4` |
| Active Directory Domain | `corp.ajmarket.test` |
| Fully Qualified Domain Name | `AZ-CLIENT01.corp.ajmarket.test` |
| Domain Controller | `AZ-DC01` |
| Destination OU | `_CLIENTS` |
| Domain Membership | Joined |

#### Expected Result

AZ-CLIENT01 successfully joins the `corp.ajmarket.test` Active Directory domain and its computer object is organized within the `_CLIENTS` Organizational Unit.

#### Screenshot Evidence

**Domain-Joined Computer — Original Implementation**

![Windows 11 Client Joined to Active Directory Domain](./10-AD-Domain-Joined-Client.png)

The original implementation shows the AZ-CLIENT01 computer object within the `_CLIENTS` Organizational Unit in Active Directory Users and Computers.

**Client Domain Membership — Post-Deployment Verification**

![Client Domain Membership](./screenshots/28-AD-Client-Domain-Membership.png)

The Windows System Properties window confirms the computer name, fully qualified domain name, and Active Directory domain membership.

#### PowerShell Verification

Additional PowerShell commands were executed on AZ-CLIENT01 after the original deployment to verify domain membership and the computer's secure channel with Active Directory.

**Domain Membership Verification**

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

![Client Domain Verification](./screenshots/29-AD-Client-Domain-Verification.png)

The command returned the following configuration:

| Property | Result |
| --- | --- |
| Name | AZ-CLIENT01 |
| Domain | corp.ajmarket.test |
| PartOfDomain | True |

The `PartOfDomain` value of `True` confirms that the Windows 11 workstation is joined to the Active Directory domain.

**Secure Channel Verification**

```powershell
Test-ComputerSecureChannel -Verbose
```

![Client Secure Channel Verification](./screenshots/30-AD-Client-Secure-Channel-Verification.png)

The command returned `True`, confirming that the secure channel between AZ-CLIENT01 and the Active Directory domain was functioning correctly at the time of testing.

A functioning secure channel is important for maintaining the computer's trust relationship with the domain.

#### Troubleshooting Considerations

If a workstation fails to join the Active Directory domain, the following configurations should be investigated:

- Verify that the workstation uses the domain controller as its DNS server.
- Verify network connectivity between the workstation and domain controller.
- Confirm that the Active Directory domain name resolves correctly.
- Verify that the supplied credentials have permission to join computers to the domain.
- Confirm that the workstation and domain controller have synchronized system clocks.
- Verify that firewall and network security rules permit the required Active Directory communication.
- Investigate the computer's domain trust relationship if secure channel verification fails.

#### Verification

Successfully verified that:

- AZ-CLIENT01 was joined to `corp.ajmarket.test`.
- The computer object was located within the `_CLIENTS` Organizational Unit.
- The workstation reported successful domain membership through PowerShell.
- The secure channel between the workstation and Active Directory was functioning correctly.

The Windows 11 workstation was ready for employee domain authentication testing and future Group Policy deployment.
[↑ Back to Top](#top)

---


### Step 7: Test Employee Domain Authentication

#### Objective

Verify that a standard employee account can successfully authenticate to the domain-joined Windows 11 workstation using centralized Active Directory credentials.

Additional verification was performed to validate security group membership, domain controller discovery, and DNS service resolution.

#### Implementation

1. Verify that AZ-CLIENT01 is joined to the `corp.ajmarket.test` domain.
2. Verify that the employee account `qip.tese` is enabled in Active Directory.
3. Ensure the employee account has the necessary Remote Desktop access permissions.
4. Open Windows App for macOS.
5. Select the remote connection for AZ-CLIENT01.
6. Enter `CORP\qip.tese` as the username.
7. Enter the employee account password.
8. Establish the Remote Desktop connection.
9. Confirm that the Windows 11 desktop loads successfully.
10. Open the Windows Start menu.
11. Verify that the signed-in account displays Qip Tese.
12. Open Windows PowerShell.
13. Execute additional verification commands to validate the authenticated session and domain connectivity.

#### Employee Account Configuration

| Component | Configuration |
| --- | --- |
| Employee Name | Qip Tese |
| Username | `qip.tese` |
| Domain Logon | `CORP\qip.tese` |
| Account Type | Standard Employee |
| Organizational Unit | `_EMPLOYEES` |
| Active Directory Domain | `corp.ajmarket.test` |
| Client Workstation | `AZ-CLIENT01` |
| Domain Controller | `AZ-DC01` |
| Authentication Result | Successful |

#### Expected Result

The employee successfully signs in to AZ-CLIENT01 using Active Directory domain credentials without requiring domain administrator privileges.

#### Screenshot Evidence

**Successful Employee Login — Original Implementation**

![Successful Employee Domain Login](./12-AD-Employee-Login-Success.png)

The Windows 11 desktop and Start menu confirm that the employee account successfully signed in to the domain-joined workstation.

#### PowerShell and Command-Line Verification

Additional verification commands were executed after the original deployment to validate the employee session and Active Directory functionality.

**Authenticated User Verification**

```powershell
whoami
```

![Employee Authentication Verification](./screenshots/31-AD-Employee-Authentication-Verification.png)

The command returned:

```text
corp\qip.tese
```

This confirms that the current Windows session is operating under the employee's domain account rather than a local computer account.

**Employee Security Group Membership**

```powershell
whoami /groups
```

![Employee Group Membership](./screenshots/32-AD-Employee-Group-Membership.png)

The command displays the security groups associated with the authenticated employee's current access token.

The results included:

- BUILTIN\Remote Desktop Users
- BUILTIN\Users
- Authenticated Users
- CORP\ACCOUNTANTS

The session also reported a Medium Mandatory Level.

Neither Domain Admins nor the local Administrators group appeared in the displayed access token, supporting verification of a standard employee session.

The ACCOUNTANTS group reflects additional security group configuration performed after the initial Active Directory deployment.

**Logon Server Verification**

```powershell
$env:LOGONSERVER
```

![Logon Server Verification](./screenshots/33-AD-Logon-Server-Verification.png)

The command returned:

```text
\\AZ-DC01
```

This identifies AZ-DC01 as the logon server associated with the employee's current domain session.

**Domain Controller Discovery**

```powershell
nltest /dsgetdc:corp.ajmarket.test
```

![Domain Controller Discovery](./screenshots/34-AD-Domain-Controller-Discovery.png)

The command successfully located the Active Directory domain controller.

| Property | Result |
| --- | --- |
| Domain Controller | `AZ-DC01.corp.ajmarket.test` |
| Domain Controller IP | `10.0.0.4` |
| Domain | `corp.ajmarket.test` |
| Forest | `corp.ajmarket.test` |
| Active Directory Site | Default-First-Site-Name |
| Command Result | Successful |

This verification confirms that the client workstation can discover the domain controller using Active Directory domain controller location services.

**DNS Service Record Verification**

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.ajmarket.test
```

![DNS SRV Record Verification](./screenshots/35-AD-DNS-SRV-Record-Verification.png)

The DNS query successfully resolved the LDAP service record associated with the Active Directory domain controller.

| DNS Property | Result |
| --- | --- |
| DNS Server IP | `10.0.0.4` |
| Record Type | SRV |
| Service | LDAP |
| Protocol | TCP |
| Priority | 0 |
| Weight | 100 |
| Port | 389 |
| Target Host | `az-dc01.corp.ajmarket.test` |
| Target IP Address | `10.0.0.4` |

Active Directory uses DNS service records to help client computers locate domain controllers and directory services.

Successful resolution confirms that the required LDAP service record was available through the configured DNS server.

#### Troubleshooting Considerations

If employee domain authentication fails, the following configurations should be investigated:

- Verify that the employee account exists and is enabled.
- Confirm that the employee account is not locked out.
- Verify the username, password, and domain name.
- Confirm that the workstation is joined to the correct domain.
- Verify the computer's secure channel with Active Directory.
- Confirm that the workstation uses the correct DNS server.
- Verify domain controller discovery and network connectivity.
- Confirm that the employee has the required Remote Desktop access permissions.
- Review relevant Windows Event Viewer authentication logs.

#### Verification Summary

| Verification Test | Result |
| --- | --- |
| Employee Domain Login | Successful |
| Authenticated User Verification | Passed |
| Security Group Membership Verification | Passed |
| Logon Server Verification | Passed |
| Domain Controller Discovery | Passed |
| DNS SRV Record Resolution | Passed |

#### Verification

Successfully verified that the employee account `CORP\qip.tese` could authenticate to the domain-joined Windows 11 workstation.

Command-line verification confirmed the authenticated user identity, security group membership, logon server, domain controller discovery, and DNS service record resolution.

The completed Active Directory environment provides a functional foundation for centralized employee authentication, account security, Group Policy administration, and future infrastructure management.
[↑ Back to Top](#top)

---


## 5. Final Results

The second stage of the A&J Market IT Infrastructure Lab successfully established a centralized Active Directory environment using Windows Server 2025 and Microsoft Azure.

The completed implementation provides a functional foundation for centralized identity management, employee authentication, workstation administration, and future enterprise security configurations.

### Implementation Summary

| Implementation Task | Result |
| --- | --- |
| Active Directory Domain Services Installation | Successful |
| Domain Controller Promotion | Successful |
| Active Directory Forest Creation | Successful |
| DNS Configuration | Verified |
| Organizational Unit Creation | 3 OUs Created |
| Dedicated Domain Administrator Account | Created and Verified |
| Automated Employee Account Creation | 20 Accounts Created |
| Windows 11 Client Domain Join | Successful |
| Computer Secure Channel Verification | Passed |
| Employee Domain Authentication | Successful |
| Employee Security Group Verification | Passed |
| Domain Controller Discovery | Passed |
| DNS SRV Record Verification | Passed |

### Final Environment Configuration

| Component | Final Configuration |
| --- | --- |
| Active Directory Domain | `corp.ajmarket.test` |
| NetBIOS Domain Name | `CORP` |
| Domain Controller | `AZ-DC01` |
| Domain Controller IP | `10.0.0.4` |
| Client Workstation | `AZ-CLIENT01` |
| Client Workstation IP | `10.0.0.5` |
| Domain Functional Level | Windows Server 2025 |
| Forest Functional Level | Windows Server 2025 |
| Organizational Units | `_ADMINS`, `_CLIENTS`, `_EMPLOYEES` |
| Dedicated Domain Administrator | `john_admin` |
| Employee Accounts | 20 |
| Test Employee Account | `qip.tese` |

### Technical Skills Demonstrated

- Windows Server 2025 administration
- Active Directory Domain Services deployment
- Domain controller configuration
- Active Directory forest and domain management
- Organizational Unit administration
- User account provisioning
- Administrative privilege management
- PowerShell scripting and automation
- Windows 11 domain integration
- Remote Desktop administration
- Domain authentication verification
- Security group membership analysis
- Computer trust relationship verification
- DNS service record validation
- Command-line troubleshooting
- Technical documentation

### Key Takeaways

This project demonstrates how Active Directory can be used to centrally manage users, computers, authentication, and administrative access within a simulated business environment.

PowerShell automation reduced the manual effort required to provision multiple employee accounts, while independent command-line verification provided additional confirmation of the completed configuration.

The implementation also reinforced the importance of DNS in Active Directory environments, proper organizational structure, administrative account separation, and secure workstation domain membership.

### Next Steps

The completed Active Directory infrastructure provides the foundation for subsequent lab implementations involving:

- Group Policy administration
- Account lockout and password policies
- Employee account management
- Security group administration
- DNS configuration and troubleshooting
- Network file sharing and access permissions
- Role-based access control

These implementations will continue to simulate common enterprise IT administration and technical support responsibilities within the A&J Market business environment.

---

[↑ Back to Top](#top)
