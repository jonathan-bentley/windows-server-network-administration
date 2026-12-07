# Windows Server & Network Administration Portfolio

## A&J Market — IT Infrastructure Lab

### Portfolio Overview

This portfolio demonstrates practical information technology infrastructure deployment, Windows Server administration, network configuration, security management, and troubleshooting using Microsoft Azure.

The lab simulates the IT environment of A&J Market, a fictional retail business requiring centralized employee account management, secure network access, internal DNS services, and controlled access to shared business resources.

The portfolio consists of five interconnected technical projects, each documented in a dedicated directory and focused on a specific area of IT infrastructure administration.

## Table of Contents

- [Project Directory](#project-directory)
- [Individual Project Summaries](#individual-project-summaries)
- [Shared Lab Environment](#shared-lab-environment)
- [Technologies Used](#technologies-used)
- [Technical Skills Demonstrated](#technical-skills-demonstrated)
- [Overall Project Outcomes](#overall-project-outcomes)

---

## Project Directory

| Project | Technical Focus | Documentation |
| --- | --- | --- |
| Project 1 | Azure Infrastructure Deployment | [View Project](./Stage%201%20-%20Azure%20Infrastructure/README.md) |
| Project 2 | Active Directory Administration | [View Project](./Stage%202%20-%20Active%20Directory/README.md) |
| Project 3 | Account Security and Group Policy | [View Project](./Stage%203%20-%20Account%20Security/README.md) |
| Project 4 | DNS Configuration and Troubleshooting | [View Project](./Stage%204%20-%20DNS%20Configuration/README.md) |
| Project 5 | Network File Shares and Permissions | [View Project](./Stage%205%20-%20Network%20File%20Shares%20and%20Permissions/README.md) |

Each project has its own dedicated README containing technical documentation for its respective area of implementation.

[↑ Back to Top](#table-of-contents)

---

## Individual Project Summaries

### Project 1 — Azure Infrastructure Deployment

**Objective:** Establish the cloud infrastructure and networking foundation for a simulated small business IT environment.

**Implementation Highlights:**

- Created an Azure resource group.
- Configured a virtual network and subnet.
- Deployed Windows Server 2025 and Windows 11 Pro virtual machines.
- Configured a static private IP address.
- Established remote desktop access using Windows App for macOS.
- Configured client DNS settings.
- Configured Windows Firewall using PowerShell.
- Verified private network connectivity with zero packet loss.

**Skills Demonstrated:** Azure infrastructure deployment, virtual networking, subnetting, virtual machine provisioning, PowerShell, RDP, and network troubleshooting.

**[View Project 1 — Azure Infrastructure Deployment](./Stage%201%20-%20Azure%20Infrastructure/README.md)**

---

### Project 2 — Active Directory Administration

**Objective:** Establish a centralized Windows domain environment for employee identity and account management.

**Implementation Highlights:**

- Installed Active Directory Domain Services.
- Configured a Windows domain controller.
- Established the `corp.ajmarket.test` domain.
- Configured organizational units.
- Created employee accounts using PowerShell.

**Skills Demonstrated:** Active Directory administration, identity management, organizational unit configuration, user account administration, and PowerShell scripting.

**[View Project 2 — Active Directory Administration](./Stage%202%20-%20Active%20Directory/README.md)**

---

### Project 3 — Account Security and Group Policy

**Objective:** Implement and test security controls to protect employee accounts within the Windows domain environment.

**Implementation Highlights:**

- Configured account lockout policies.
- Tested account lockout behavior.
- Disabled and re-enabled employee accounts.
- Reviewed Windows security events.

**Skills Demonstrated:** Group Policy administration, account security, security auditing, Windows Event Viewer, and account troubleshooting.

**[View Project 3 — Account Security and Group Policy](./Stage%203%20-%20Account%20Security/README.md)**

---

### Project 4 — DNS Configuration and Troubleshooting

**Objective:** Configure and troubleshoot internal DNS services within the Windows domain environment.

**Implementation Highlights:**

- Created DNS A records.
- Created DNS CNAME records.
- Tested hostname resolution.
- Investigated DNS caching behavior.
- Verified DNS functionality.

**Skills Demonstrated:** DNS administration, DNS record management, hostname resolution, network diagnostics, and DNS troubleshooting.

**[View Project 4 — DNS Configuration and Troubleshooting](./Stage%204%20-%20DNS%20Configuration/README.md)**

---

### Project 5 — Network File Shares and Permissions

**Objective:** Establish secure access to shared business resources using centralized security groups and file permissions.

**Implementation Highlights:**

- Configured network shared folders.
- Configured SMB file sharing.
- Managed NTFS and share permissions.
- Configured Active Directory security groups.
- Tested resource access using a standard employee account.

**Skills Demonstrated:** Windows file server administration, SMB, NTFS permissions, access control, security group management, and permissions troubleshooting.

**[View Project 5 — Network File Shares and Permissions](./Stage%205%20-%20Network%20File%20Shares%20and%20Permissions/README.md)**

[↑ Back to Top](#table-of-contents)

---

## Shared Lab Environment

All five projects were implemented within a shared Microsoft Azure environment to simulate interconnected IT infrastructure in a small business.

| Component | Configuration |
| --- | --- |
| Organization | A&J Market (Simulated Business) |
| Cloud Platform | Microsoft Azure |
| Resource Group | `rg-ad-infrastructure` |
| Azure Region | East US 2 |
| Virtual Network | `net-corp-network` |
| Network Address Space | `10.0.0.0/16` |
| Subnet Address Range | `10.0.0.0/24` |
| Domain Controller | `AZ-DC01` |
| Server Operating System | Windows Server 2025 Datacenter |
| Domain Controller Private IP | `10.0.0.4` |
| Client Workstation | `AZ-CLIENT01` |
| Client Operating System | Windows 11 Pro |
| Client Private IP | `10.0.0.5` |
| Active Directory Domain | `corp.ajmarket.test` |
| Remote Access Application | Windows App for macOS |
| Host Computer | Apple MacBook |

[↑ Back to Top](#table-of-contents)

---

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Microsoft Azure | Cloud infrastructure hosting and management |
| Windows Server 2025 | Windows server administration |
| Windows 11 Pro | Employee workstation simulation |
| Active Directory Domain Services | Centralized identity and account management |
| Group Policy | Centralized security policy management |
| DNS | Internal hostname resolution |
| PowerShell | Command-line administration and automation |
| Windows Defender Firewall | Network traffic management |
| Windows Event Viewer | Security event monitoring and troubleshooting |
| SMB | Network file sharing |
| NTFS | File and folder access permissions |
| Remote Desktop Protocol | Remote system administration |
| Windows App for macOS | Remote access to Windows virtual machines |
| GitHub | Technical documentation and portfolio hosting |

[↑ Back to Top](#table-of-contents)

---

## Technical Skills Demonstrated

### Cloud Infrastructure and Networking

- Azure resource management
- Virtual machine deployment
- Virtual network configuration
- IPv4 addressing and subnetting
- Static IP address configuration
- Network connectivity testing

### Windows Server Administration

- Active Directory Domain Services
- Domain controller configuration
- Organizational unit management
- Employee account administration
- Remote system administration

### Security and Access Management

- Group Policy administration
- Account lockout policies
- Windows Firewall configuration
- Active Directory security groups
- NTFS and share permissions
- Security event auditing

### Troubleshooting and Automation

- PowerShell administration
- DNS troubleshooting
- Network connectivity diagnostics
- Windows Event Viewer analysis
- User account troubleshooting
- Technical documentation

[↑ Back to Top](#table-of-contents)

---

## Overall Project Outcomes

The A&J Market IT Infrastructure Lab demonstrates the implementation and administration of a simulated small business Windows domain environment.

Through the five interconnected projects, the lab demonstrates cloud infrastructure deployment, centralized identity management, account security, DNS administration, secure resource sharing, and practical IT troubleshooting.

This portfolio was developed to strengthen hands-on technical skills relevant to IT support, help desk operations, desktop support, network administration, and Windows system administration.

[↑ Back to Top](#table-of-contents)

---
