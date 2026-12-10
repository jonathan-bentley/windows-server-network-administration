
<a name="top"></a>

# Stage 3 — Account Security and Group Policy

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Environment Configuration](#2-environment-configuration)
- [3. Technologies Used](#3-technologies-used)
- [4. Step-by-Step Implementation](#4-step-by-step-implementation)
  - [Step 1: Configure Account Lockout Policy Using Group Policy](#step-1-configure-account-lockout-policy-using-group-policy)
  - [Step 2: Apply and Verify Group Policy Settings](#step-2-apply-and-verify-group-policy-settings)
  - [Step 3: Test Employee Account Lockout](#step-3-test-employee-account-lockout)
  - [Step 4: Unlock an Employee Account and Reset Its Password](#step-4-unlock-an-employee-account-and-reset-its-password)
  - [Step 5: Disable and Re-Enable an Employee Account](#step-5-disable-and-re-enable-an-employee-account)
  - [Step 6: Configure Authentication Auditing](#step-6-configure-authentication-auditing)
  - [Step 7: Monitor and Analyze Windows Security Events](#step-7-monitor-and-analyze-windows-security-events)
- [5. Final Results](#5-final-results)

---

## 1. Project Overview

This stage focuses on implementing, testing, and verifying account security controls within the A&J Market Active Directory environment established during Stage 2.

Using Microsoft Azure, Windows Server 2025, and Windows 11 Pro, I configured domain-level account lockout policies through Group Policy, performed employee account administration, and examined Windows Security Event Logs to monitor authentication activity and administrative account changes.

The project simulates common enterprise IT support scenarios, including employee account lockouts, password resets, temporary access restrictions, and authentication troubleshooting.

Both graphical administrative tools and Windows PowerShell were used to implement and verify account security configurations. Windows Event Viewer was also used to examine security audit events and establish administrative accountability.

### Project Objectives

- Configure a domain-wide account lockout policy using Group Policy Management.
- Establish an account lockout threshold of five invalid logon attempts.
- Configure a 10-minute account lockout duration and a 10-minute lockout counter reset interval.
- Apply and verify Group Policy settings using command-line administrative tools.
- Test account lockout behavior using a designated employee account.
- Verify employee account status using Active Directory PowerShell cmdlets.
- Perform administrative account unlocking and password resets.
- Disable and re-enable an employee account to demonstrate access control.
- Verify restored employee access to a domain-joined workstation.
- Configure successful and failed logon auditing on the Windows 11 client.
- Analyze Windows Security Event Logs to investigate authentication activity and administrative account changes.
- Develop practical identity administration, security monitoring, and IT troubleshooting skills.

### Documentation Note

This documentation includes original implementation screenshots, recreated configuration demonstrations, repeated account security exercises, and post-implementation verification screenshots captured from the existing A&J Market lab environment.

Supplementary screenshots were captured to provide additional implementation detail, demonstrate administrative procedures, and independently verify configuration results using PowerShell and Windows Event Viewer.

Recreated demonstrations and subsequent verification activities are identified throughout the documentation to distinguish them from the original implementation evidence.

Sensitive connection information has been redacted from the current published screenshots, and authentication passwords are excluded from the documentation.

The completed account security configuration builds upon the Active Directory environment established in Stage 2 and provides the foundation for Stage 4, which focuses on DNS configuration.

[↑ Back to Top](#top)

---


## 2. Environment Configuration

The account security exercises were performed within the existing Microsoft Azure infrastructure and Active Directory domain established during Stages 1 and 2.

### Infrastructure Configuration

| Component | Configuration |
|---|---|
| Organization | A&J Market |
| Cloud Platform | Microsoft Azure |
| Azure Region | East US 2 |
| Resource Group | rg-ad-infrastructure |
| Virtual Network | net-corp-network |
| Virtual Network Address Space | 10.0.0.0/16 |
| Subnet Address Range | 10.0.0.0/24 |
| Domain Controller | AZ-DC01 |
| Server Operating System | Windows Server 2025 Datacenter |
| Domain Controller Private IP | 10.0.0.4 |
| Client Computer | AZ-CLIENT01 |
| Client Operating System | Windows 11 Pro |
| Client Private IP | 10.0.0.5 |
| Client DNS Server | 10.0.0.4 |
| Remote Access | Windows App for macOS (RDP) |

### Active Directory Configuration

| Component | Configuration |
|---|---|
| Active Directory Domain | corp.ajmarket.test |
| NetBIOS Domain Name | CORP |
| Domain Administrator | CORP\john_admin |
| Test Employee | Qip Tese |
| Test Employee Username | CORP\qip.tese |
| Administrator Organizational Unit | _ADMINS |
| Employee Organizational Unit | _EMPLOYEES |
| Client Organizational Unit | _CLIENTS |
| Group Policy Object | Default Domain Policy |
| Employee Accounts | 20 |

### Account Lockout Policy Configuration

| Policy Setting | Configured Value |
|---|---|
| Account Lockout Threshold | 5 invalid logon attempts |
| Account Lockout Duration | 10 minutes |
| Reset Account Lockout Counter After | 10 minutes |
| Allow Administrator Account Lockout | Enabled |
| Policy Scope | Domain-wide |

The account lockout policy was configured through the Default Domain Policy and verified using Active Directory PowerShell cmdlets.

All account security exercises were performed using a designated test employee account within the controlled lab environment.

[↑ Back to Top](#top)

---



## 3. Technologies Used

The following technologies and administrative tools were used to implement, test, troubleshoot, and verify account security controls within the A&J Market Active Directory environment.

| Technology / Tool | Purpose |
|---|---|
| Microsoft Azure | Hosted the virtual infrastructure supporting the Active Directory environment. |
| Windows Server 2025 Datacenter | Provided the server operating system for the domain controller and centralized account administration. |
| Windows 11 Pro | Provided a domain-joined client workstation for employee authentication and access control testing. |
| Active Directory Domain Services (AD DS) | Provided centralized identity management, domain authentication, and account security enforcement. |
| Group Policy Management Console (GPMC) | Managed domain-level Group Policy Objects and account security configurations. |
| Group Policy Management Editor | Configured account lockout thresholds, lockout durations, and counter reset intervals. |
| Active Directory Users and Computers (ADUC) | Managed employee accounts, account unlocking, password resets, and account enablement and disablement. |
| Windows PowerShell | Verified domain account lockout policies, employee account status, and authentication information. |
| Active Directory PowerShell Module | Retrieved domain password policy settings and employee account properties. |
| Windows Local Security Policy | Configured successful and failed logon auditing on the Windows 11 client. |
| Windows Event Viewer | Reviewed authentication events and administrative account management activity. |
| Remote Desktop Protocol (RDP) | Provided remote access to virtual machines and supported employee authentication testing. |
| Windows App for macOS | Provided the remote desktop interface used to connect to the Azure virtual machines from a MacBook. |

### Command-Line Tools and Utilities

| Command / Utility | Purpose |
|---|---|
| Get-ADDefaultDomainPasswordPolicy | Verified the effective domain account lockout policy settings. |
| Get-ADUser | Retrieved employee account properties, including account status, lockout status, and failed logon counts. |
| Select-Object | Displayed specific PowerShell object properties for targeted verification. |
| gpupdate /force | Forced a refresh of computer and user Group Policy settings. |
| gpresult /r /scope computer | Displayed Group Policy Objects applied to the domain controller. |
| whoami | Verified the identity of the currently authenticated user. |
| hostname | Verified the name of the computer being accessed. |
| secpol.msc | Opened the Windows Local Security Policy console. |
| auditpol /get /subcategory:"Logon" | Verified the effective successful and failed logon audit settings on the Windows 11 client. |


These technologies were used together to demonstrate centralized identity administration, policy enforcement, authentication troubleshooting, access control, and security event monitoring.

[↑ Back to Top](#top)

---


## 4. Step-by-Step Implementation

The following walkthrough documents the configuration, testing, troubleshooting, and verification of account security controls within the A&J Market Active Directory environment.

### Step 1: Configure Account Lockout Policy Using Group Policy

#### Objective

Configure a domain-wide account lockout policy to protect employee accounts against repeated unsuccessful authentication attempts and reduce the risk of password-guessing attacks.

#### Implementation

**1. Connect to the domain controller.**

- Opened Windows App on macOS.
- Established a Remote Desktop connection to `AZ-DC01`.
- Signed in using the domain administrator account `CORP\john_admin`.

**2. Open Group Policy Management.**

- Opened Server Manager.
- Selected **Tools > Group Policy Management**.
- Expanded the following directory structure:

  - Forest: corp.ajmarket.test
  - Domains
  - corp.ajmarket.test

![Group Policy Management Console](./08-Group-Policy-Management.png)

**3. Identify the Default Domain Policy.**

- Selected the Default Domain Policy.
- Reviewed the policy scope and domain link.
- Verified that the policy was linked to `corp.ajmarket.test`.
- Confirmed that the policy link was enabled.

The following supplementary screenshot demonstrates the existing Group Policy scope and domain link configuration.

![Default Domain Policy Scope and Configuration](./screenshots/14-AD-Group-Policy-Management.png)

**4. Edit the Default Domain Policy.**

- Right-clicked **Default Domain Policy**.
- Selected **Edit** to open Group Policy Management Editor.

![Editing the Default Domain Policy](./07-Edit-Default-Domain-Policy.png)

**5. Navigate to the Account Lockout Policy settings.**

Expanded the following configuration path:

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Account Policies
                └── Account Lockout Policy
```

Reviewed the existing account lockout policy settings before making configuration changes.

![Account Lockout Policy Before Configuration](./06-Account-Lockout-Policy-Before.png)

**6. Configure the account lockout threshold.**

- Double-clicked **Account lockout threshold**.
- Selected **Define this policy setting**.
- Entered `5` invalid logon attempts.
- Selected **Apply**.

The following screenshot is a recreated demonstration of the configured account lockout threshold.

![Account Lockout Threshold Configured to Five Invalid Logon Attempts](./03-Group-Policy-Lockout-Threshold.png)

**7. Configure the additional account lockout settings.**

After configuring the account lockout threshold, Windows presented suggested values for the related account lockout settings.

Reviewed and confirmed the suggested configuration.

![Suggested Account Lockout Policy Settings](./05-Group-Policy-Suggested-Settings.png)

**8. Review the completed account lockout policy.**

Verified the following settings within Group Policy Management Editor:

| Policy Setting | Configured Value |
|---|---|
| Account Lockout Threshold | 5 invalid logon attempts |
| Account Lockout Duration | 10 minutes |
| Reset Account Lockout Counter After | 10 minutes |
| Allow Administrator Account Lockout | Enabled |

The following supplementary screenshot documents the completed account lockout policy configuration.

![Completed Account Lockout Policy Configuration](./screenshots/15-AD-Account-Lockout-Policy-Completed.png)

#### Policy Configuration Explanation

| Policy Setting | Purpose |
|---|---|
| Account Lockout Threshold | Determines how many invalid authentication attempts are permitted before an account is locked. |
| Account Lockout Duration | Determines how long a locked account remains locked unless an administrator manually unlocks it. |
| Reset Account Lockout Counter After | Determines how much time must pass without another failed authentication attempt before the failed-attempt counter resets. |
| Allow Administrator Account Lockout | Allows the built-in Administrator account to be subject to account lockout under supported conditions. |

#### Expected Result

Domain employee accounts should become locked after five invalid logon attempts and remain locked for 10 minutes unless manually unlocked by an administrator.

#### Implementation Result

The account lockout policy was successfully configured within the Default Domain Policy.

The effective domain policy settings and actual account lockout behavior are verified in Steps 2 and 3.

[↑ Back to Top](#top)

---

### Step 2: Apply and Verify Group Policy Settings

#### Objective

Apply the configured Group Policy settings and verify that the effective domain account lockout policy matches the intended security configuration.

#### Implementation

**1. Open Windows PowerShell on the domain controller.**

- Connected to `AZ-DC01` using Remote Desktop.
- Signed in using `CORP\john_admin`.
- Opened Windows PowerShell with administrative privileges.

**2. Verify the effective domain account lockout policy.**

Executed the following PowerShell command:

```powershell
Get-ADDefaultDomainPasswordPolicy | Select-Object LockoutThreshold, LockoutDuration, LockoutObservationWindow
```

This command retrieves the effective default domain password policy and displays the account lockout properties.

The command returned the following values:

| Property | Returned Value | Interpretation |
|---|---|---|
| LockoutThreshold | 5 | Account locks after five invalid logon attempts. |
| LockoutDuration | 00:10:00 | Account remains locked for 10 minutes unless manually unlocked. |
| LockoutObservationWindow | 00:10:00 | Failed logon counter resets after 10 minutes without another failed attempt. |

![Domain Account Lockout Policy PowerShell Verification](./screenshots/16-AD-Domain-Lockout-Policy-Verification.png)

**3. Force a Group Policy update.**

Executed the following command:

```powershell
gpupdate /force
```

This command forces a refresh of computer and user Group Policy settings rather than waiting for the standard background refresh interval.

Verified that both updates completed successfully:

- Computer Policy update has completed successfully.
- User Policy update has completed successfully.

![Successful Group Policy Update](./screenshots/17-AD-Group-Policy-Update.png)

**4. Verify applied Group Policy Objects.**

Executed the following command on the domain controller:

```powershell
gpresult /r /scope computer
```

This command displays a summary of the Group Policy settings applied to the local computer.

Reviewed the Applied Group Policy Objects section and confirmed that the following policies were applied to `AZ-DC01`:

- Default Domain Controllers Policy
- Default Domain Policy

![Applied Group Policy Objects Verification](./screenshots/18-AD-Applied-Group-Policy-Verification.png)

#### Verification Results

| Verification Task | Result |
|---|---|
| Effective Domain Lockout Threshold | Verified — 5 attempts |
| Effective Account Lockout Duration | Verified — 10 minutes |
| Effective Lockout Observation Window | Verified — 10 minutes |
| Computer Group Policy Update | Successful |
| User Group Policy Update | Successful |
| Default Domain Policy Applied to AZ-DC01 | Verified |
| Default Domain Controllers Policy Applied to AZ-DC01 | Verified |

#### Expected Result

The effective domain account lockout policy should match the configured security settings, and the domain controller should successfully process its applicable Group Policy Objects.

#### Implementation Result

PowerShell verification confirmed that the effective domain account lockout policy matched the intended configuration.

The Group Policy refresh completed successfully, and the Group Policy results confirmed that the Default Domain Policy was applied to the domain controller.

These supplementary verification activities were performed within the existing lab environment to validate the previously implemented security configuration.

The next step demonstrates whether the configured account lockout policy successfully restricts employee authentication after repeated invalid logon attempts.

[↑ Back to Top](#top)

---


### Step 3: Test Employee Account Lockout

#### Objective

Verify that the configured domain account lockout policy prevents employee authentication after five invalid logon attempts.

#### Implementation

**1. Establish the employee account baseline.**

Before performing the account lockout test, connected to `AZ-DC01` and opened Windows PowerShell.

Executed the following command:

```powershell
Get-ADUser -Identity "qip.tese" -Properties LockedOut, BadLogonCount | Select-Object Name, SamAccountName, Enabled, LockedOut, BadLogonCount
```

This command retrieves the employee account and displays its current account status, lockout status, and failed logon count.

Verified the following baseline values:

| Property | Returned Value |
|---|---|
| Name | Qip Tese |
| SamAccountName | qip.tese |
| Enabled | True |
| LockedOut | False |
| BadLogonCount | 0 |

The baseline confirmed that the employee account was enabled, unlocked, and had no recorded failed logon attempts on the queried domain controller before testing.

![Employee Account Baseline PowerShell Verification](./screenshots/19-AD-Employee-Account-Baseline.png)

**2. Initiate an employee Remote Desktop connection.**

- Opened Windows App on macOS.
- Selected the Remote Desktop connection for `AZ-CLIENT01`.
- Entered the designated employee username `CORP\qip.tese`.
- Intentionally entered an incorrect password.

**3. Simulate repeated unsuccessful authentication attempts.**

Repeated the authentication attempts using an incorrect password until the configured account lockout threshold was reached.

After five invalid logon attempts, Remote Desktop displayed an error indicating that the employee account had been locked.

The Remote Desktop error code was `0xd07`.

![Account Lockout Error During Remote Desktop Authentication](./04-Account-Lockout-Error.png)

**4. Verify the account lockout using Active Directory Users and Computers.**

Returned to the domain controller `AZ-DC01` and performed the following actions:

- Opened Server Manager.
- Selected **Tools > Active Directory Users and Computers**.
- Expanded `corp.ajmarket.test`.
- Selected the `_EMPLOYEES` Organizational Unit.
- Located the employee account **Qip Tese**.
- Right-clicked the account and selected **Properties**.
- Opened the **Account** tab.

Active Directory indicated that the employee account was currently locked out.

![Employee Account Locked in Active Directory](./09-AD-Employee-Account-Locked.png)

**5. Verify the account lockout using PowerShell.**

Executed the following command again on the domain controller:

```powershell
Get-ADUser -Identity "qip.tese" -Properties LockedOut, BadLogonCount | Select-Object Name, SamAccountName, Enabled, LockedOut, BadLogonCount
```

The command returned the following values:

| Property | Returned Value |
|---|---|
| Name | Qip Tese |
| SamAccountName | qip.tese |
| Enabled | True |
| LockedOut | True |
| BadLogonCount | 5 |

The results confirmed that the employee account remained enabled but was temporarily locked because the configured failed authentication threshold had been reached.

![Employee Account Lockout PowerShell Verification](./screenshots/20-AD-Employee-Account-Locked-Verification.png)

**6. Verify the account lockout using Windows Event Viewer.**

On the domain controller `AZ-DC01`:

- Opened Server Manager.
- Selected **Tools > Event Viewer**.
- Expanded **Windows Logs**.
- Selected **Security**.
- Selected **Filter Current Log**.
- Entered Event ID `4740`.
- Applied the filter.
- Opened the corresponding employee account lockout event.

Windows Security Event ID 4740 indicates that a user account was locked out.

Reviewed the event details and confirmed that the affected employee account was `CORP\qip.tese`.

![Windows Security Event ID 4740 - Employee Account Locked Out](./screenshots/21-AD-Account-Lockout-Event-4740.png)

#### Account Status Comparison

| Account Property | Before Testing | After Testing |
|---|---|---|
| Enabled | True | True |
| LockedOut | False | True |
| BadLogonCount | 0 | 5 |
| Authentication Access | Permitted with valid credentials | Temporarily denied |

#### Security Event Verification

| Event Property | Recorded Value |
|---|---|
| Event ID | 4740 |
| Event Description | A user account was locked out |
| Event Log | Security |
| Computer | AZ-DC01 |
| Affected Account | qip.tese |
| Domain | CORP |
| Audit Classification | Audit Success |

The Audit Success classification indicates that the audited account lockout operation occurred successfully. It does not indicate that the employee successfully authenticated.

#### Expected Result

The employee account should become locked after five invalid logon attempts and remain locked for the configured 10-minute duration unless manually unlocked by an administrator.

#### Implementation Result

The account lockout policy successfully prevented further employee authentication after the configured threshold was reached.

The account lockout was verified using four independent sources of evidence:

- Remote Desktop authentication error.
- Active Directory Users and Computers.
- Active Directory PowerShell account properties.
- Windows Security Event ID 4740.

Supplementary verification screenshots were captured during a repeated account lockout exercise within the existing lab environment.

This exercise demonstrated practical experience with account lockout troubleshooting, authentication restrictions, PowerShell verification, and security event analysis.

[↑ Back to Top](#top)

---



### Step 4: Unlock an Employee Account and Reset Its Password

#### Objective

Restore access to a locked employee account using Active Directory Users and Computers, perform an administrative password reset, and verify the successful restoration of employee authentication.

#### Implementation

**1. Locate the locked employee account.**

- Connected to the domain controller `AZ-DC01` using Remote Desktop.
- Signed in using the domain administrator account `CORP\john_admin`.
- Opened Server Manager.
- Selected **Tools > Active Directory Users and Computers**.
- Expanded the domain `corp.ajmarket.test`.
- Navigated to the `_EMPLOYEES` Organizational Unit.
- Located the employee account **Qip Tese** (`qip.tese`).

**2. Unlock the employee account.**

- Right-clicked the employee account.
- Selected **Properties**.
- Navigated to the **Account** tab.
- Confirmed that the employee account was locked.
- Selected the **Unlock account** checkbox.
- Selected **Apply** and **OK** to save the changes.

![Unlock Employee Account Using Active Directory](./10-AD-Unlock-Employee-Account.png)

The following supplementary screenshot demonstrates the manual account unlocking procedure during a repeated account lockout exercise.

![Manual Employee Account Unlock](./screenshots/22-AD-Manual-Employee-Account-Unlock.png)

**3. Verify the account unlock using PowerShell.**

Opened Windows PowerShell on the domain controller and executed the following command:

```powershell
Get-ADUser -Identity "qip.tese" -Properties LockedOut, BadLogonCount | Select-Object Name, SamAccountName, Enabled, LockedOut, BadLogonCount
```

The command returned the following values:

| Property | Returned Value |
|---|---|
| Name | Qip Tese |
| SamAccountName | qip.tese |
| Enabled | True |
| LockedOut | False |
| BadLogonCount | 0 |

The results confirmed that the employee account remained enabled, was no longer locked, and had a failed logon count of zero on the queried domain controller.

![Employee Account Unlock PowerShell Verification](./screenshots/23-AD-Employee-Account-Unlock-Verification.png)

**4. Verify the account unlock using Windows Event Viewer.**

On the domain controller:

- Opened Event Viewer.
- Navigated to **Windows Logs > Security**.
- Selected **Filter Current Log**.
- Entered Event ID `4767`.
- Applied the filter.
- Opened the corresponding account unlock event.

Windows Security Event ID 4767 indicates that a user account was unlocked.

Reviewed the event details and confirmed that the administrative action was performed by `CORP\john_admin` against the employee account `CORP\qip.tese`.

![Windows Security Event ID 4767 - Employee Account Unlocked](./screenshots/24-AD-Account-Unlock-Event-4767.png)

**5. Perform an administrative password reset.**

Returned to Active Directory Users and Computers and performed the following actions:

- Navigated to the `_EMPLOYEES` Organizational Unit.
- Right-clicked the Qip Tese employee account.
- Selected **Reset Password**.
- Entered a new password that satisfied the applicable domain password requirements.
- Confirmed the new password.
- Completed the password reset.

Authentication credentials are intentionally excluded from the published documentation.

![Employee Password Reset Dialog](./11-AD-Employee-Password-Reset.png)

Active Directory displayed a confirmation indicating that the employee password had been successfully changed.

![Employee Password Reset Confirmation](./screenshots/25-AD-Employee-Password-Reset-Confirmation.png)

**6. Verify the password reset using Windows Event Viewer.**

Returned to Event Viewer on `AZ-DC01` and performed the following actions:

- Navigated to **Windows Logs > Security**.
- Selected **Filter Current Log**.
- Entered Event ID `4724`.
- Applied the filter.
- Opened the corresponding password reset event.

Windows Security Event ID 4724 indicates that an attempt was made to reset an account's password.

Reviewed the event details and confirmed that the administrative password reset was associated with the administrator account `CORP\john_admin` and the employee account `CORP\qip.tese`.

![Windows Security Event ID 4724 - Employee Password Reset](./screenshots/26-AD-Password-Reset-Event-4724.png)

**7. Test employee authentication using the updated credentials.**

- Opened Windows App on macOS.
- Established a Remote Desktop connection to `AZ-CLIENT01`.
- Entered the employee username `CORP\qip.tese`.
- Authenticated using the updated employee credentials.
- Successfully accessed the Windows 11 desktop.

**8. Verify the authenticated employee identity and workstation.**

Opened Windows PowerShell on the Windows 11 client and executed the following commands:

```powershell
whoami
hostname
```

The commands returned the following results:

| Command | Returned Value |
|---|---|
| whoami | corp\qip.tese |
| hostname | AZ-CLIENT01 |

The results confirmed that the employee successfully authenticated and accessed the intended domain-joined workstation.

![Successful Employee Authentication After Password Reset](./screenshots/27-AD-Employee-Login-After-Password-Reset.png)

#### Account Status Comparison

| Account Property | Before Unlock | After Unlock |
|---|---|---|
| Enabled | True | True |
| LockedOut | True | False |
| BadLogonCount | 5 | 0 |
| Authentication Access | Temporarily denied | Restored |

#### Security Event Verification

| Event Property | Account Unlock | Password Reset |
|---|---|---|
| Event ID | 4767 | 4724 |
| Event Description | A user account was unlocked | An attempt was made to reset an account's password |
| Event Log | Security | Security |
| Computer | AZ-DC01 | AZ-DC01 |
| Performing Administrator | CORP\john_admin | CORP\john_admin |
| Affected Account | CORP\qip.tese | CORP\qip.tese |
| Audit Classification | Audit Success | Audit Success |

These security events provide an audit trail of administrative account management activity and help establish accountability within the Active Directory environment.

#### Expected Result

The employee account should be successfully unlocked, its password should be reset, and the employee should regain access to the domain-joined Windows 11 workstation using the updated credentials.

#### Implementation Result

The employee account was successfully unlocked and its password was reset using Active Directory Users and Computers.

The administrative actions and restored employee access were verified through:

- Active Directory Users and Computers.
- Active Directory PowerShell account properties.
- Windows Security Event ID 4767.
- Windows Security Event ID 4724.
- Successful Remote Desktop authentication.
- Command-line verification of the authenticated employee and workstation.

Supplementary screenshots were captured during repeated account administration exercises within the existing lab environment.

This exercise demonstrated practical experience with common IT help desk responsibilities, including account lockout resolution, administrative password resets, authentication troubleshooting, identity verification, and security auditing.

[↑ Back to Top](#top)

---


### Step 5: Disable and Re-Enable an Employee Account

#### Objective

Demonstrate how an Active Directory administrator can temporarily revoke and restore employee authentication access without deleting the employee account or its associated directory information.

#### Implementation

**1. Locate the employee account.**

- Connected to the domain controller `AZ-DC01` using Remote Desktop.
- Signed in using the domain administrator account `CORP\john_admin`.
- Opened Server Manager.
- Selected **Tools > Active Directory Users and Computers**.
- Expanded the domain `corp.ajmarket.test`.
- Navigated to the `_EMPLOYEES` Organizational Unit.
- Located the employee account **Qip Tese** (`qip.tese`).

**2. Disable the employee account.**

- Right-clicked the Qip Tese employee account.
- Selected **Disable Account**.
- Reviewed the confirmation message displayed by Active Directory.

The confirmation indicated that the employee account had been successfully disabled.

![Employee Account Disabled Confirmation](./screenshots/28-AD-Employee-Account-Disabled-Confirmation.png)

**3. Verify the disabled account using PowerShell.**

Opened Windows PowerShell on the domain controller and executed the following command:

```powershell
Get-ADUser -Identity "qip.tese" | Select-Object Name, SamAccountName, Enabled
```

The command returned the following values:

| Property | Returned Value |
|---|---|
| Name | Qip Tese |
| SamAccountName | qip.tese |
| Enabled | False |

The `Enabled` property returned `False`, confirming that the employee account had been disabled.

![Disabled Employee Account PowerShell Verification](./screenshots/29-AD-Disabled-Account-PowerShell-Verification.png)

**4. Verify the account disablement using Windows Event Viewer.**

On the domain controller `AZ-DC01`:

- Opened Event Viewer.
- Navigated to **Windows Logs > Security**.
- Selected **Filter Current Log**.
- Entered Event ID `4725`.
- Applied the filter.
- Opened the corresponding account disablement event.

Windows Security Event ID 4725 indicates that a user account was disabled.

Reviewed the event details and confirmed that the administrative action was performed by `CORP\john_admin` against the employee account `CORP\qip.tese`.

![Windows Security Event ID 4725 - Employee Account Disabled](./screenshots/30-AD-Account-Disabled-Event-4725.png)

**5. Test authentication using the disabled employee account.**

- Opened Windows App on macOS.
- Initiated a Remote Desktop connection to `AZ-CLIENT01`.
- Entered the employee username `CORP\qip.tese`.
- Attempted to authenticate using the employee credentials.

Remote Desktop denied the authentication attempt and displayed an error indicating that the employee account was disabled.

The Remote Desktop error code was `0xb07`.

![Disabled Employee Account Remote Desktop Authentication Denied](./13-AD-Disabled-Account-Login-Denied.png)

This test demonstrated that disabling the employee account prevented new authentication attempts even when the employee possessed valid credentials.

**6. Re-enable the employee account.**

Returned to Active Directory Users and Computers on the domain controller and performed the following actions:

- Navigated to the `_EMPLOYEES` Organizational Unit.
- Located the Qip Tese employee account.
- Right-clicked the employee account.
- Selected **Enable Account**.
- Confirmed that the employee account had been enabled again.

![Employee Account Re-Enabled in Active Directory](./14-AD-Employee-Account-Reenabled.png)

**7. Verify the re-enabled account using PowerShell.**

Executed the following command again on the domain controller:

```powershell
Get-ADUser -Identity "qip.tese" | Select-Object Name, SamAccountName, Enabled
```

The command returned the following values:

| Property | Returned Value |
|---|---|
| Name | Qip Tese |
| SamAccountName | qip.tese |
| Enabled | True |

The `Enabled` property returned `True`, confirming that the employee account had been successfully re-enabled.

![Re-Enabled Employee Account PowerShell Verification](./screenshots/31-AD-Reenabled-Account-PowerShell-Verification.png)

**8. Verify the account enablement using Windows Event Viewer.**

Returned to Event Viewer on the domain controller:

- Navigated to **Windows Logs > Security**.
- Selected **Filter Current Log**.
- Entered Event ID `4722`.
- Applied the filter.
- Opened the corresponding account enablement event.

Windows Security Event ID 4722 indicates that a user account was enabled.

Reviewed the event details and confirmed that the administrative action was performed by `CORP\john_admin` against the employee account `CORP\qip.tese`.

![Windows Security Event ID 4722 - Employee Account Enabled](./screenshots/32-AD-Account-Enabled-Event-4722.png)

**9. Verify restored employee authentication.**

- Opened Windows App on macOS.
- Established a Remote Desktop connection to `AZ-CLIENT01`.
- Authenticated using the employee account `CORP\qip.tese`.
- Successfully accessed the Windows 11 desktop.
- Opened Windows PowerShell.

Executed the following commands:

```powershell
whoami
hostname
```

The commands returned the following results:

| Command | Returned Value |
|---|---|
| whoami | corp\qip.tese |
| hostname | AZ-CLIENT01 |

The results confirmed that the employee successfully authenticated and regained access to the intended domain-joined workstation.

![Restored Employee Authentication Verification](./screenshots/33-AD-Restored-Employee-Login-Verification.png)

#### Account Status Comparison

| Account Property | Before Disablement | After Disablement | After Re-Enablement |
|---|---|---|---|
| Enabled | True | False | True |
| New Authentication | Permitted | Denied | Restored |
| Active Directory Account | Retained | Retained | Retained |

#### Account Lockout vs. Account Disablement

| Characteristic | Account Lockout | Account Disablement |
|---|---|---|
| Primary Purpose | Protect against repeated invalid authentication attempts | Administratively restrict account access |
| Trigger | Configured failed logon threshold | Administrative action |
| Enabled Property | True | False |
| Automatic Restoration | Possible after the configured lockout duration | Not automatic |
| Administrative Resolution | Unlock the account | Enable the account |

Understanding the difference between a locked account and a disabled account is important when diagnosing employee authentication issues in an enterprise IT support environment.

#### Security Event Verification

| Event Property | Account Disablement | Account Enablement |
|---|---|---|
| Event ID | 4725 | 4722 |
| Event Description | A user account was disabled | A user account was enabled |
| Event Log | Security | Security |
| Computer | AZ-DC01 | AZ-DC01 |
| Performing Administrator | CORP\john_admin | CORP\john_admin |
| Affected Account | CORP\qip.tese | CORP\qip.tese |
| Audit Classification | Audit Success | Audit Success |

These security events provide an audit trail of administrative changes to employee account access.

#### Expected Result

Disabling the employee account should prevent new domain authentication attempts without deleting the Active Directory account.

Re-enabling the employee account should restore the employee's ability to authenticate using valid credentials.

#### Implementation Result

The employee account was successfully disabled and subsequently re-enabled using Active Directory Users and Computers.

The administrative actions and authentication behavior were verified through:

- Active Directory Users and Computers.
- Active Directory PowerShell account properties.
- Windows Security Event ID 4725.
- Windows Security Event ID 4722.
- Remote Desktop authentication denial.
- Successful Remote Desktop authentication after account restoration.
- Command-line verification of the authenticated employee and workstation.

Supplementary screenshots were captured during repeated account administration exercises within the existing lab environment.

This exercise demonstrated practical experience with identity and access management, employee account administration, authentication troubleshooting, temporary access restrictions, and administrative security auditing.

[↑ Back to Top](#top)

---



### Step 6: Configure Authentication Auditing

#### Objective

Configure and verify authentication auditing on the domain-joined Windows 11 client to record successful and failed logon activity for security monitoring and authentication troubleshooting.

#### Implementation

**1. Connect to the Windows 11 client.**

- Opened Windows App on macOS.
- Established a Remote Desktop connection to `AZ-CLIENT01`.
- Signed in using the domain administrator account `CORP\john_admin`.

**2. Open Windows Local Security Policy.**

- Opened the Windows Run dialog.
- Entered the following command:

```text
secpol.msc
```

- Selected **OK** to launch the Local Security Policy console.

The following supplementary screenshot demonstrates the Local Security Policy console used during the authentication audit configuration.

![Windows Local Security Policy Console](./screenshots/34-AD-Local-Security-Policy-Console.png)

**3. Navigate to the audit policy settings.**

Expanded the following configuration path:

```text
Security Settings
└── Local Policies
    └── Audit Policy
```

Located the **Audit logon events** policy.

The following supplementary screenshot documents the existing audit policy configuration and confirms that successful and failed logon auditing were configured.

![Authentication Audit Policy Navigation](./screenshots/35-AD-Authentication-Audit-Policy-Navigation.png)

**4. Configure successful and failed logon auditing.**

During the original implementation, performed the following actions:

- Double-clicked **Audit logon events**.
- Selected the **Success** checkbox.
- Selected the **Failure** checkbox.
- Applied the configuration and closed the policy properties.

During supplementary documentation, reopened the policy properties and confirmed that both audit settings remained selected.

![Authentication Audit Policy Properties](./screenshots/36-AD-Authentication-Audit-Policy-Properties.png)

#### Authentication Audit Configuration

| Policy Setting | Configured Value |
|---|---|
| Computer | AZ-CLIENT01 |
| Configuration Tool | Windows Local Security Policy |
| Policy Category | Local Policies > Audit Policy |
| Audit Policy | Audit logon events |
| Success Auditing | Enabled |
| Failure Auditing | Enabled |

**5. Verify the effective authentication audit policy.**

To confirm that the configured authentication audit settings were effective on the Windows 11 client, performed the following actions:

- Closed the Local Security Policy console.
- Opened the Windows Start menu.
- Searched for Windows PowerShell.
- Selected **Run as administrator**.
- Executed the following command:

```powershell
auditpol /get /subcategory:"Logon"
```

The `auditpol` command retrieves Windows audit policy information. The `/get` parameter displays the current audit policy settings without modifying the configuration.

The `/subcategory:"Logon"` parameter limits the displayed results to the Logon audit subcategory.

The command returned the following results:

| Property | Returned Value |
|---|---|
| Audit Category | Logon/Logoff |
| Audit Subcategory | Logon |
| Effective Audit Setting | Success and Failure |

The results confirmed that both successful and failed logon auditing were effective on `AZ-CLIENT01`.

![Effective Authentication Audit Policy Verification](./screenshots/37-AD-Effective-Authentication-Audit-Policy-Verification.png)

#### Audit Policy Explanation

| Audit Setting | Purpose |
|---|---|
| Success | Records successful logon activity for authentication monitoring and access verification. |
| Failure | Records unsuccessful logon activity for authentication troubleshooting and security investigations. |

Windows Local Security Policy displays a warning indicating that category-level audit settings may be overridden by other applicable audit policies.

Using the `auditpol` command provides an additional method of verifying the effective audit configuration rather than relying exclusively on the graphical policy settings.

#### Relevant Windows Security Events

| Event ID | Event Description |
|---|---|
| 4624 | An account was successfully logged on. |
| 4625 | An account failed to log on. |

Monitoring both successful and failed logon events helps IT administrators investigate authentication problems, identify repeated unsuccessful sign-in attempts, and review workstation access activity.

#### Verification Results

| Verification Task | Result |
|---|---|
| Local Security Policy Console Access | Successful |
| Audit Policy Navigation | Verified |
| Success Auditing Configuration | Enabled |
| Failure Auditing Configuration | Enabled |
| Effective Logon Audit Policy | Success and Failure |
| Command-Line Audit Policy Verification | Successful |

#### Expected Result

The Windows 11 client should have effective auditing enabled for both successful and failed logon activity, allowing applicable authentication events to be recorded within the Windows Security Event Log.

#### Implementation Result

Successful and failed logon auditing was configured through Windows Local Security Policy on `AZ-CLIENT01` during the original implementation.

Supplementary verification confirmed that the configured audit settings remained present and that both successful and failed logon auditing were effective.

The authentication audit configuration was verified through:

- Windows Local Security Policy.
- Audit Policy configuration settings.
- Audit logon events properties.
- Command-line verification using `auditpol`.

This exercise demonstrated practical experience with Windows security policy administration, authentication auditing, command-line verification, and security monitoring.

#### Documentation Note

The supplementary screenshots were captured from the existing A&J Market lab environment to demonstrate the original configuration procedure and verify the current effective audit settings.

No audit policy settings were modified during the supplementary verification process.

The recorded authentication events are presented and analyzed in Step 7.

[↑ Back to Top](#top)

---




### Step 7: Monitor and Analyze Windows Security Events

#### Objective

Use Windows Event Viewer to monitor authentication activity, investigate unsuccessful logon attempts, verify administrative account changes, and develop an understanding of security auditing within an Active Directory environment.

#### Implementation

**1. Access Event Viewer on the Windows 11 client.**

- Connected to `AZ-CLIENT01` using Remote Desktop.
- Signed in using domain administrator credentials.
- Opened the Windows Start menu.
- Searched for **Event Viewer**.
- Opened the Event Viewer application.

**2. Navigate to the Windows Security Event Log.**

Expanded the following directory structure:

```text
Event Viewer
└── Windows Logs
    └── Security
```

Reviewed the recorded security events associated with workstation authentication activity.

**3. Identify successful and failed logon events.**

Examined the Windows Security Event Log and identified the following authentication events:

| Event ID | Description |
|---|---|
| 4624 | An account was successfully logged on. |
| 4625 | An account failed to log on. |

Event ID 4624 records successful logon activity, while Event ID 4625 records unsuccessful logon activity.

These events provide useful information when investigating employee authentication problems and reviewing workstation access.

![Successful and Failed Logon Events on Windows 11](./01-Client-Security-Logon-Events.png)

**4. Access Event Viewer on the domain controller.**

- Connected to `AZ-DC01` using Remote Desktop.
- Signed in using `CORP\john_admin`.
- Opened Server Manager.
- Selected **Tools > Event Viewer**.
- Navigated to **Windows Logs > Security**.

Reviewed the recorded security events associated with domain authentication and account administration.

**5. Examine credential validation activity.**

Identified Windows Security Event ID `4776`, which records attempts to validate account credentials using NTLM authentication.

This event can assist administrators in investigating credential validation activity within a Windows domain environment.

![Domain Controller Security Events](./02-Domain-Controller-Security-Events.png)

**6. Filter security events by Event ID.**

During the supplementary account security exercises, used the Event Viewer filtering feature to locate specific administrative and account security events.

Performed the following actions:

- Selected the **Security** event log.
- Selected **Filter Current Log** from the Actions pane.
- Entered the relevant Event ID in the Event IDs field.
- Selected **OK** to apply the filter.
- Opened the corresponding security event.
- Reviewed the available event details.

Filtering security events allowed targeted investigation of specific authentication and account management activities without manually searching the entire Security Event Log.

**7. Review administrative account management events.**

The supplementary account security exercises documented in Steps 3 through 5 generated the following security events on the domain controller:

| Event ID | Security Event | Associated Implementation |
|---|---|---|
| 4740 | A user account was locked out. | Step 3 |
| 4767 | A user account was unlocked. | Step 4 |
| 4724 | An attempt was made to reset an account's password. | Step 4 |
| 4725 | A user account was disabled. | Step 5 |
| 4722 | A user account was enabled. | Step 5 |

Reviewed the corresponding event records to verify account security activity and identify the affected employee account.

For administrative account changes, the event details also identified `CORP\john_admin` as the account performing the administrative action.

The individual screenshots documenting these events are included in their corresponding implementation steps.

#### Windows Security Event Reference

The following table consolidates all eight Windows Security Event IDs examined throughout Stage 3.

| Event ID | Event Description | Security Category | Observed On |
|---|---|---|---|
| 4624 | An account was successfully logged on. | Logon Activity | AZ-CLIENT01 |
| 4625 | An account failed to log on. | Logon Activity | AZ-CLIENT01 |
| 4776 | The computer attempted to validate the credentials for an account. | Credential Validation | AZ-DC01 |
| 4740 | A user account was locked out. | Account Management | AZ-DC01 |
| 4767 | A user account was unlocked. | Account Management | AZ-DC01 |
| 4724 | An attempt was made to reset an account's password. | Account Management | AZ-DC01 |
| 4725 | A user account was disabled. | Account Management | AZ-DC01 |
| 4722 | A user account was enabled. | Account Management | AZ-DC01 |

#### Security Event Evidence Index

| Event ID | Screenshot Evidence |
|---|---|
| 4624 and 4625 | [Client Security Logon Events](./01-Client-Security-Logon-Events.png) |
| 4776 | [Domain Controller Security Events](./02-Domain-Controller-Security-Events.png) |
| 4740 | [Employee Account Lockout Event](./screenshots/21-AD-Account-Lockout-Event-4740.png) |
| 4767 | [Employee Account Unlock Event](./screenshots/24-AD-Account-Unlock-Event-4767.png) |
| 4724 | [Employee Password Reset Event](./screenshots/26-AD-Password-Reset-Event-4724.png) |
| 4725 | [Employee Account Disabled Event](./screenshots/30-AD-Account-Disabled-Event-4725.png) |
| 4722 | [Employee Account Enabled Event](./screenshots/32-AD-Account-Enabled-Event-4722.png) |

#### Security Event Analysis

Windows Security Event Logs provide valuable information that can assist IT administrators in investigating authentication issues and reviewing administrative activity.

Depending on the event type, relevant information may include:

- Event ID and event description.
- Date and time of the recorded activity.
- Computer on which the event was recorded.
- Affected user account.
- Associated domain.
- Account performing an administrative action.
- Audit success or audit failure classification.
- Authentication or credential validation information.

The availability of individual event properties depends on the event type and authentication circumstances.

An Audit Success classification indicates that an audited operation was successful. It does not necessarily indicate that an employee successfully authenticated. For example, an account lockout can generate an Audit Success event even though the employee was prevented from signing in.

#### Practical IT Support Applications

| Support Scenario | Relevant Event IDs | Investigation Purpose |
|---|---|---|
| Employee reports unsuccessful sign-in attempts | 4625, 4776 | Investigate failed logons and credential validation activity. |
| Employee account becomes locked | 4740 | Confirm that an account lockout occurred. |
| Administrator unlocks an employee account | 4767 | Verify the account unlock operation. |
| Employee requires a password reset | 4724 | Review the administrative password reset attempt. |
| Employee account access is temporarily restricted | 4725 | Confirm that the account was disabled. |
| Employee account access is restored | 4722 | Confirm that the account was enabled. |
| Employee successfully signs in | 4624 | Review successful logon activity. |

#### Expected Result

Windows Security Event Logs should provide recorded evidence of authentication activity and audited administrative account changes, allowing IT administrators to investigate security-related incidents and verify account management operations.

#### Implementation Result

Successfully examined eight distinct Windows Security Event IDs across the Windows 11 client and Windows Server domain controller.

The original authentication monitoring exercises demonstrated successful and failed logon activity and credential validation events.

Supplementary account security exercises provided additional audit evidence for account lockouts, administrative account unlocking, password resets, account disablement, and account enablement.

The combination of Windows Event Viewer, Active Directory administrative tools, and PowerShell verification provided multiple sources of evidence for investigating authentication issues and confirming account security operations.

This exercise demonstrated practical experience with Windows security auditing, event filtering, authentication troubleshooting, administrative accountability, and basic security incident investigation.

[↑ Back to Top](#top)

---


## 5. Final Results

Successfully implemented, tested, and verified account security controls within the A&J Market Active Directory environment hosted in Microsoft Azure.

The completed implementation demonstrated centralized account security management, Group Policy configuration, employee authentication troubleshooting, administrative access control, and Windows security event monitoring.

### Completed Project Objectives

- [x] Configure a domain-wide account lockout policy.
- [x] Establish a five-attempt account lockout threshold.
- [x] Configure a 10-minute account lockout duration.
- [x] Configure a 10-minute lockout counter reset interval.
- [x] Apply and verify Group Policy settings.
- [x] Test employee account lockout behavior.
- [x] Verify employee account properties using PowerShell.
- [x] Perform administrative account unlocking.
- [x] Perform an employee password reset.
- [x] Verify successful authentication using updated credentials.
- [x] Disable an employee account and test authentication restrictions.
- [x] Re-enable an employee account and verify restored access.
- [x] Configure successful and failed logon auditing.
- [x] Examine Windows Security Event Logs.
- [x] Verify administrative account management activity through security audit events.

### Final Account Security Configuration

| Configuration | Final Value |
|---|---|
| Active Directory Domain | corp.ajmarket.test |
| Group Policy Object | Default Domain Policy |
| Account Lockout Threshold | 5 invalid logon attempts |
| Account Lockout Duration | 10 minutes |
| Lockout Counter Reset Interval | 10 minutes |
| Allow Administrator Account Lockout | Enabled |
| Test Employee Account | CORP\qip.tese |
| Final Employee Account Status | Enabled |
| Final Employee Authentication | Successful |
| Domain Controller | AZ-DC01 |
| Domain-Joined Workstation | AZ-CLIENT01 |

### Implementation Verification Summary

| Implementation Task | Verification Method | Result |
|---|---|---|
| Account Lockout Policy Configuration | Group Policy Management Editor | Successful |
| Effective Domain Lockout Policy | PowerShell | Verified |
| Group Policy Refresh | gpupdate /force | Successful |
| Applied Domain Controller Policies | gpresult | Verified |
| Employee Account Lockout | ADUC, PowerShell, RDP, Event Viewer | Successful |
| Employee Account Unlock | ADUC, PowerShell, Event Viewer | Successful |
| Employee Password Reset | ADUC, Event Viewer, RDP | Successful |
| Employee Account Disablement | ADUC, PowerShell, Event Viewer | Successful |
| Disabled Account Authentication Restriction | Remote Desktop | Access Denied |
| Employee Account Re-Enablement | ADUC, PowerShell, Event Viewer | Successful |
| Restored Employee Authentication | RDP, whoami, hostname | Successful |
| Authentication Audit Configuration | Windows Local Security Policy | Verified |
| Effective Authentication Audit Policy | auditpol | Success and Failure |
| Authentication Event Monitoring | Windows Event Viewer | Verified |
| Administrative Account Security Auditing | Windows Event Viewer | Verified |

### Security Events Successfully Examined

| Event ID | Security Activity |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4776 | Credential validation |
| 4740 | Account lockout |
| 4767 | Account unlock |
| 4724 | Administrative password reset attempt |
| 4725 | Account disablement |
| 4722 | Account enablement |

### Project Accomplishments

| Accomplishment | Result |
|---|---|
| Domain Account Lockout Policy | 1 |
| Documented Account Lockout Settings | 4 |
| Implementation Steps | 7 |
| Windows Security Event IDs Examined | 8 |
| Supplementary Screenshots | 24 |
| Total Unique Screenshots Included in Documentation | 37 |
| Implementation Steps with Screenshot Evidence | 7 of 7 |
| Final Employee Authentication Test | Successful |

### Technical Skills Demonstrated

#### Active Directory Administration

- Domain user account management.
- Employee account status verification.
- Administrative account unlocking.
- Employee password resets.
- Account enablement and disablement.
- Organizational Unit navigation and administration.

#### Group Policy Administration

- Group Policy Management Console navigation.
- Default Domain Policy configuration.
- Domain account lockout policy administration.
- Group Policy refresh and verification.
- Effective domain policy validation.

#### Windows PowerShell

- Retrieving effective domain password policy settings.
- Querying Active Directory user account properties.
- Selecting relevant object properties for verification.
- Verifying account lockout and enablement status.
- Confirming authenticated user identities and computer names.

#### Identity and Access Management

- Centralized domain authentication.
- Employee account access restrictions.
- Account access restoration.
- Account lockout troubleshooting.
- Administrative password management.
- Authentication verification.


#### Security Monitoring and Auditing

- Windows Local Security Policy configuration and verification.
- Effective authentication audit policy verification using auditpol.
- Windows Security Event Log navigation.
- Event filtering by Event ID.
- Successful and failed logon event analysis.
- Credential validation event analysis.
- Administrative account management auditing.
- Correlation of administrative actions with recorded security events.



#### IT Support and Troubleshooting

- Diagnosing employee authentication problems.
- Identifying the difference between locked and disabled accounts.
- Resolving employee account access issues.
- Verifying successful problem resolution.
- Documenting administrative procedures and technical results.

### Key Takeaways

This project demonstrated the importance of implementing account security controls to protect organizational resources while maintaining employee access to authorized systems.

Account lockout policies provide protection against repeated invalid authentication attempts, while administrative account disablement provides a mechanism for restricting employee access when necessary.

Using PowerShell alongside graphical administrative tools provides additional methods for verifying account properties and effective security configurations.

Windows Security Event Logs provide an audit trail that can assist administrators in investigating authentication issues, reviewing administrative activity, and confirming account management operations.

The combination of Group Policy, Active Directory administration, PowerShell, and Windows Event Viewer demonstrates how multiple Windows administrative technologies work together to support identity security and enterprise IT operations.


### Documentation Limitations and Future Improvements

The documentation includes original implementation evidence, recreated configuration demonstrations, repeated account administration exercises, and supplementary verification screenshots.

Although screenshots of the original authentication audit configuration process were not captured, supplementary screenshots now demonstrate the Local Security Policy configuration and verify the effective successful and failed logon audit settings using the `auditpol` command.

No audit policy settings were modified during the supplementary verification process.

Potential future improvements include:

- Implementing centralized Advanced Audit Policy Configuration through Group Policy.
- Configuring centralized Windows Event Log collection.
- Developing automated PowerShell account security reports.
- Implementing security monitoring and alerting for repeated account lockouts.
- Documenting account security incidents using an IT help desk ticketing system.

These improvements represent potential extensions of the lab and were not implemented as part of Stage 3.



### Project Conclusion

Stage 3 successfully expanded the A&J Market Active Directory environment by implementing and testing domain account security controls.

The completed exercises provided hands-on experience with Group Policy administration, employee account management, authentication troubleshooting, PowerShell verification, and Windows security auditing.

The project demonstrates practical technical skills relevant to IT Help Desk, Desktop Support, Technical Support, and junior Systems Administration roles.

### Next Stage

The next stage focuses on DNS configuration within the A&J Market Windows Server environment.

[Continue to Stage 4 — DNS Configuration](../Stage%204%20-%20DNS%20Configuration/README.md)

[↑ Back to Top](#top)
