# Stage 1 — Azure Infrastructure Deployment

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Environment Configuration](#2-environment-configuration)
- [3. Technologies Used](#3-technologies-used)
- [4. Step-by-Step Implementation](#4-step-by-step-implementation)
  - [Step 1: Create the Azure Resource Group](#step-1-create-the-azure-resource-group)
  - [Step 2: Create the Virtual Network](#step-2-create-the-virtual-network)
  - [Step 3: Deploy the Windows Server 2025 Virtual Machine](#step-3-deploy-the-windows-server-2025-virtual-machine)
  - [Step 4: Deploy the Windows 11 Client Virtual Machine](#step-4-deploy-the-windows-11-client-virtual-machine)
  - [Remote Desktop Connection Using Windows App](#remote-desktop-connection-using-windows-app)
  - [Step 5: Configure the Client's DNS Server](#step-5-configure-the-clients-dns-server)
  - [Step 6: Configure and Verify Network Connectivity](#step-6-configure-and-verify-network-connectivity)
- [5. Final Results](#5-final-results)
  - [Completed Objectives](#completed-objectives)
  - [Final Infrastructure Status](#final-infrastructure-status)
  - [Skills Demonstrated](#skills-demonstrated)
  - [Conclusion](#conclusion)

---


## 1. Project Overview

The A&J Market IT Infrastructure Lab is a hands-on
project designed to simulate the deployment and
administration of a small business IT environment
using Microsoft Azure and Windows Server.

Stage 1 focuses on establishing the cloud infrastructure
and networking foundation required to support a
centralized Windows domain environment.

Two virtual machines were deployed in Microsoft Azure:
a Windows Server 2025 virtual machine (AZ-DC01),
intended to serve as the domain controller, and a
Windows 11 Pro client workstation (AZ-CLIENT01).

Both virtual machines were connected to the same
Azure virtual network to establish a private network
communication.

### Project Objectives

- Create and organize Azure infrastructure resources.
- Configure a virtual network and subnet.
- Deploy Windows Server 2025 and Windows 11 Pro.
- Configure a static private IP address for the server.
- Establish remote access using the Windows App for macOS.
- Configure client DNS settings.
- Configure and verify ICMP firewall rules.
- Validate network connectivity between virtual machines.

### Documentation Note

This documentation includes original deployment evidence,
recreated configuration demonstrations and verification
screenshots captured after the initial deployment.
Recreated demonstrations are identified throughout
the project.

The completed infrastructure provides the foundation
for Stage 2 — Active Directory Deployment and
Configuration.

## 2. Environment Configuration

| Component | Configuration |
| --- | --- |
| Organization | A&J Market (Simulated Business) |
| Cloud Platform | Microsoft Azure |
| Resource Group | `rg-ad-infrastructure` |
| Azure Region | East US 2 |
| Virtual Network | `net-corp-network` |
| Network Address Space | `10.0.0.0/16` |
| Subnet | `default` |
| Subnet Address Range | `10.0.0.0/24` |
| Default Gateway | `10.0.0.1` |
| Server Virtual Machine | `AZ-DC01` |
| Server Operating System | Windows Server 2025 Datacenter |
| Server Private IP | `10.0.0.4` |
| Server IP Allocation | Static |
| Client Virtual Machine | `AZ-CLIENT01` |
| Client Operating System | Windows 11 Pro |
| Client Private IP | `10.0.0.5` |
| Client DNS Server | `10.0.0.4` |
| Planned Active Directory Domain | `corp.ajmarket.test` |
| Remote Access Protocol | RDP |
| Remote Access Application | Windows App for macOS |
| Host Computer | Apple MacBook |

The server and client virtual machines were deployed
within the same Azure virtual network and subnet to
enable private network communication.

The server's static private IP address provides a
consistent network address for the Active Directory
and DNS services configured during Stage 2.

## 3. Technologies Used

| Technology | Purpose |
| --- | --- |
| Microsoft Azure | Cloud infrastructure deployment and management |
| Azure Resource Groups | Organization and management of cloud resources |
| Azure Virtual Machines | Hosting Windows Server and Windows 11 |
| Azure Virtual Networks | Private network communication |
| Azure Network Interfaces | IP address and DNS configuration |
| Windows Server 2025 Datacenter | Server infrastructure and preparation for Active Directory |
| Windows 11 Pro | Client workstation |
| Windows App for macOS | Remote access to Azure virtual machines |
| Remote Desktop Protocol (RDP) | Remote Windows administration |
| PowerShell | Administrative tasks and firewall configuration |
| Windows Defender Firewall | Network traffic management |
| DNS | Hostname resolution |
| ICMP | Network connectivity testing |

## 4. Step-by-Step Implementation

[↑ Back to Top](#table-of-contents)

---


### Step 1: Create the Azure Resource Group

**Objective:** Create a resource group to centrally organize and manage the Azure infrastructure resources used in the A&J Market IT Infrastructure Lab.

#### Implementation

1. Signed in to the [Microsoft Azure Portal](https://portal.azure.com).
2. Entered **Resource groups** in the Azure Portal search bar.
3. Selected **Resource groups** from the search results.
4. Clicked **Create** to open the resource group creation interface.
5. Selected the appropriate Azure subscription under the **Basics** tab.
6. Entered `rg-ad-infrastructure` as the resource group name.
7. Selected **East US 2** as the region.

![Resource Group Creation Demonstration](screenshots/02-resource-group-creation-demo.png)

*Figure 1: Recreated demonstration of the Azure resource group creation interface. A temporary resource group name was used for documentation purposes without deploying an additional resource group.*

8. Selected **Review + create** to validate the configuration.
9. After successful validation, selected **Create** to deploy the resource group.
10. Returned to the Resource groups page and opened the newly created resource group.

![Azure Resource Group Overview](screenshots/01-resource-group-overview.png)

*Figure 2: Verification of the existing rg-ad-infrastructure resource group in Microsoft Azure.*

#### Configuration Summary

| Setting | Configuration |
| --- | --- |
| Resource Group Name | `rg-ad-infrastructure` |
| Region | East US 2 |
| Platform | Microsoft Azure |
| Purpose | Centralized organization of lab infrastructure resources |

#### Verification and Results

The resource group `rg-ad-infrastructure` was successfully created in the East US 2 region.

This resource group provides a centralized location for organizing, monitoring, and managing the virtual machines, virtual network, network interfaces, and other Azure resources associated with the A&J Market IT Infrastructure Lab.

[↑ Back to Top](#table-of-contents)

---


### Step 2: Create the Virtual Network

**Objective:** Establish a private virtual network that allows the Windows Server and Windows 11 client virtual machines to communicate within the Azure environment.

#### Implementation

1. Navigated to the Microsoft Azure Portal.
2. Entered **Virtual networks** in the Azure Portal search bar.
3. Selected **Virtual networks** from the search results.
4. Clicked **Create** to begin configuring the virtual network.
5. Selected the appropriate Azure subscription.
6. Selected `rg-ad-infrastructure` as the resource group.
7. Entered `net-corp-network` as the virtual network name.
8. Selected **East US 2** as the region.
9. Navigated to the **IP addresses** configuration tab.
10. Configured the IPv4 address space as `10.0.0.0/16`.

![Virtual Network Address Space](screenshots/04-virtual-network-address-space.png)

*Figure 3: Verification of the IPv4 address space configured for the existing Azure virtual network.*

11. Configured a subnet named `default`.
12. Assigned the subnet address range `10.0.0.0/24`.

![Virtual Network Subnet Configuration](screenshots/05-virtual-network-subnet.png)

*Figure 4: Verification of the default subnet and its configured IPv4 address range.*

13. Reviewed the virtual network configuration.
14. Selected **Review + create** to validate the settings.
15. Selected **Create** to deploy the virtual network.
16. Opened the deployed virtual network to verify its configuration.

![Azure Virtual Network Overview](screenshots/03-virtual-network-overview.png)

*Figure 5: Overview of the successfully deployed net-corp-network virtual network.*

#### Configuration Summary

| Setting | Configuration |
| --- | --- |
| Virtual Network Name | `net-corp-network` |
| Resource Group | `rg-ad-infrastructure` |
| Region | East US 2 |
| IPv4 Address Space | `10.0.0.0/16` |
| Subnet Name | `default` |
| Subnet Address Range | `10.0.0.0/24` |
| Default Gateway | `10.0.0.1` |

#### Technical Explanation

An Azure Virtual Network (VNet) provides a logically isolated network environment that enables Azure resources to communicate privately.

The `/16` address space provides 65,536 total IPv4 addresses, while the `/24` subnet contains 256 total IPv4 addresses, of which Azure reserves five.

Both virtual machines were deployed within the same subnet to support private network communication, DNS resolution, and future Active Directory services.

#### Verification and Results

The virtual network and default subnet were successfully deployed and their configurations were verified in the Azure Portal.

This network provides the foundation for communication between the Windows Server and Windows 11 client virtual machines.

[↑ Back to Top](#table-of-contents)

---

### Step 3: Deploy the Windows Server 2025 Virtual Machine

**Objective:** Deploy a Windows Server 2025 virtual machine that will serve as the Active Directory domain controller and DNS server for the A&J Market network in Stage 2.

#### Implementation

##### A. Configure the Virtual Machine Basics

1. Signed in to the Microsoft Azure Portal.
2. Searched for **Virtual machines** using the portal search bar.
3. Selected **Create** followed by **Azure virtual machine**.
4. Selected the appropriate Azure subscription.
5. Selected `rg-ad-infrastructure` as the resource group.
6. Entered `AZ-DC01` as the virtual machine name.
7. Selected **East US 2** as the region.
8. Selected **Windows Server 2025 Datacenter, Gen 2** as the operating system image.
9. Selected an appropriate virtual machine size based on the lab's resource requirements.

![Windows Server VM Creation Basics](screenshots/09-windows-server-creation-basics-demo.png)

*Figure 6: Recreated demonstration of the Windows Server virtual machine creation interface.*

##### B. Configure the Administrator Account

10. Located the **Administrator account** section.
11. Entered the administrator username.
12. Created a secure administrator password.
13. Confirmed the administrator password.

The administrator credentials provide authorized access to the Windows Server virtual machine for configuration and administrative tasks.

![Windows Server Administrator Setup](screenshots/10-windows-server-admin-setup-demo.png)

*Figure 7: Recreated demonstration of the administrator account configuration. Sensitive credentials are excluded from the public documentation.*

##### C. Configure Virtual Machine Networking

14. Navigated to the **Networking** tab.
15. Selected `net-corp-network` as the virtual network.
16. Selected `default` as the subnet.
17. Reviewed the network interface and inbound access settings required for remote administration.

![Windows Server Networking Setup](screenshots/11-windows-server-networking-setup-demo.png)

*Figure 8: Recreated demonstration of the virtual network and subnet selections during virtual machine creation.*

##### D. Review and Deploy the Virtual Machine

18. Reviewed the remaining virtual machine configuration settings.
19. Selected **Review + create** to validate the configuration.
20. Selected **Create** to deploy the virtual machine.
21. Waited for Azure to complete the deployment.
22. Opened the deployed virtual machine's Overview page to verify its configuration.

![Windows Server Virtual Machine Overview](screenshots/06-windows-server-overview.png)

*Figure 9: Verification of the successfully deployed AZ-DC01 Windows Server virtual machine.*

##### E. Verify Network Configuration

23. Opened the `AZ-DC01` virtual machine in the Azure Portal.
24. Navigated to **Networking** and selected **Network settings**.
25. Located the network interface associated with the virtual machine.
26. Verified that the virtual machine was connected to `net-corp-network` and the `default` subnet.

![Windows Server Networking Configuration](screenshots/07-windows-server-networking.png)

*Figure 10: Verification of the existing Windows Server virtual machine networking configuration.*

##### F. Verify Static Private IP Address

27. Opened the network interface associated with `AZ-DC01`.
28. Navigated to **IP configurations**.
29. Selected the existing IP configuration.
30. Verified that the private IP address was `10.0.0.4`.
31. Confirmed that the private IP allocation method was set to **Static**.

![Windows Server Static IP Configuration](screenshots/08-windows-server-ip-configuration.png)

*Figure 11: Verification of the Windows Server static private IP address configuration.*

#### Static IP Address Configuration

The Windows Server 2025 virtual machine (`AZ-DC01`) was configured with a static private IP address of `10.0.0.4` through its Azure network interface.

A static IP address ensures that the server maintains a consistent network address. This is essential because the server will function as the Active Directory domain controller and DNS server for the A&J Market network.

Configuring a static private IP prevents unexpected address changes that could disrupt DNS resolution, domain authentication, and communication between the server and client computers.

**Verification:** Confirmed that the private IP allocation method was set to **Static** in the Azure network interface settings.

#### Configuration Summary

| Setting | Configuration |
| --- | --- |
| Virtual Machine Name | `AZ-DC01` |
| Operating System | Windows Server 2025 Datacenter |
| Resource Group | `rg-ad-infrastructure` |
| Region | East US 2 |
| Virtual Network | `net-corp-network` |
| Subnet | `default` |
| Private IP Address | `10.0.0.4` |
| Private IP Allocation | Static |
| Remote Access Protocol | RDP |
| Intended Server Role | Active Directory Domain Controller and DNS Server |

#### Verification and Results

The Windows Server 2025 virtual machine was successfully deployed within the Azure environment.

The virtual machine's networking configuration and static private IP address were verified through the Azure Portal.

The server was prepared for the installation and configuration of Active Directory Domain Services and DNS during Stage 2 of the A&J Market IT Infrastructure Lab.

[↑ Back to Top](#table-of-contents)

---

### Step 4: Deploy the Windows 11 Client Virtual Machine

**Objective:** Deploy a Windows 11 Pro client workstation to simulate an employee computer within the A&J Market business network.

#### Implementation

##### A. Configure the Virtual Machine Basics

1. Returned to the Microsoft Azure Portal.
2. Searched for **Virtual machines** using the portal search bar.
3. Selected **Create** followed by **Azure virtual machine**.
4. Selected the appropriate Azure subscription.
5. Selected `rg-ad-infrastructure` as the resource group.
6. Entered `AZ-CLIENT01` as the virtual machine name.
7. Selected **East US 2** as the region.
8. Selected **Windows 11 Pro** as the operating system image.
9. Selected an appropriate virtual machine size based on the lab's resource requirements.

![Windows 11 VM Creation Basics](screenshots/14-windows-client-creation-basics-demo.png)

*Figure 12: Recreated demonstration of the Windows 11 virtual machine creation interface.*

##### B. Configure the Administrator Account

10. Located the **Administrator account** section.
11. Entered the local administrator username.
12. Created a secure administrator password.
13. Confirmed the administrator password.

The local administrator account provides initial access to the workstation before it is joined to the Active Directory domain.

![Windows 11 Administrator Setup](screenshots/15-windows-client-admin-setup-demo.png)

*Figure 13: Recreated demonstration of the Windows 11 administrator account configuration. Sensitive credentials are excluded from the public documentation.*

##### C. Configure Virtual Machine Networking

14. Navigated to the **Networking** tab.
15. Selected `net-corp-network` as the virtual network.
16. Selected `default` as the subnet.
17. Reviewed the network interface and inbound access settings required for remote administration.

![Windows 11 Networking Setup](screenshots/16-windows-client-networking-setup-demo.png)

*Figure 14: Recreated demonstration of the virtual network and subnet configuration for the Windows 11 client.*

##### D. Review and Deploy the Virtual Machine

18. Reviewed the remaining virtual machine configuration settings.
19. Selected **Review + create** to validate the configuration.
20. Selected **Create** to deploy the virtual machine.
21. Waited for Azure to complete the deployment.
22. Opened the virtual machine's Overview page to verify its configuration.

![Windows 11 Virtual Machine Overview](screenshots/12-windows-client-overview.png)

*Figure 15: Verification of the successfully deployed AZ-CLIENT01 Windows 11 virtual machine.*

##### E. Verify Network Configuration

23. Opened the `AZ-CLIENT01` virtual machine in the Azure Portal.
24. Navigated to **Networking** and selected **Network settings**.
25. Located the network interface associated with the virtual machine.
26. Verified that the client was connected to `net-corp-network` and the `default` subnet.
27. Verified that the client's private IP address was `10.0.0.5`.

![Windows 11 Networking Configuration](screenshots/13-windows-client-networking.png)

*Figure 16: Verification of the existing Windows 11 client networking configuration.*

#### Configuration Summary

| Setting | Configuration |
| --- | --- |
| Virtual Machine Name | `AZ-CLIENT01` |
| Operating System | Windows 11 Pro |
| Resource Group | `rg-ad-infrastructure` |
| Region | East US 2 |
| Virtual Network | `net-corp-network` |
| Subnet | `default` |
| Private IP Address | `10.0.0.5` |
| Remote Access Protocol | RDP |
| Intended Role | Employee Workstation |

#### Technical Explanation

The Windows 11 virtual machine simulates an employee workstation within the A&J Market business environment.

Deploying the client and server within the same virtual network and subnet enables private network communication between both machines.

The workstation will be used in later stages to demonstrate Active Directory domain membership, centralized user authentication, Group Policy management, and IT support troubleshooting.

#### Verification and Results

The Windows 11 Pro virtual machine was successfully deployed within the Azure environment.

The client's private IP address and virtual network configuration were verified through the Azure Portal.

The workstation was prepared for DNS configuration and subsequent Active Directory domain integration.

### Remote Desktop Connection Using Windows App

**Objective:** Establish remote access to the Azure virtual machines from a macOS host computer using Remote Desktop Protocol (RDP).

#### Implementation

1. Opened Windows App on the MacBook.
2. Selected the option to add a remote PC.
3. Entered the connection address associated with the Azure virtual machine.
4. Assigned a friendly name to identify the virtual machine.
5. Saved the remote desktop connection.
6. Repeated the process for the second virtual machine.
7. Verified that both AZ-DC01 and AZ-CLIENT01 appeared in Windows App.

#### A. Connect to the Windows Server

8. Selected the `AZ-DC01` remote desktop connection.
9. Entered the authorized administrator credentials.
10. Selected **Continue** to establish the remote desktop session.

![Windows Server Remote Login](screenshots/20a-windows-server-remote-login.png)

*Figure 17: Remote Desktop authentication for AZ-DC01 using Windows App on macOS.*

#### B. Connect to the Windows 11 Client

11. Returned to Windows App.
12. Selected the `AZ-CLIENT01` remote desktop connection.
13. Entered the authorized user credentials.
14. Selected **Continue** to establish the remote desktop session.

![Windows App Remote Connections](screenshots/20-windows-app-remote-connections.png)

*Figure 18: Saved remote desktop connections and authentication interface for the Windows 11 client.*

15. Verified that the Windows 11 desktop was accessible through the remote session.

![Windows 11 Remote Desktop](screenshots/21-windows-client-remote-desktop.png)

*Figure 19: Successful remote desktop connection to the Windows 11 client from macOS.*

#### Technical Explanation

Remote Desktop Protocol (RDP) enables authorized users to remotely access and administer Windows computers over a network connection.

Windows App for macOS provides a remote desktop client that allows administrators to manage Windows-based systems from an Apple computer.

#### Security Considerations

- Sensitive credentials are excluded from public documentation.
- Public IP addresses are redacted from screenshots.
- Remote access should be restricted to authorized users and trusted network sources.
- Production environments should avoid unrestricted public RDP access.

#### Documentation Note

The screenshots in this subsection were captured after Active Directory was configured in Stage 2. Domain credentials are therefore used in the authentication demonstrations rather than the original local administrator credentials.

#### Verification and Results

Remote desktop access was successfully established to both Azure virtual machines using Windows App on macOS.

This enabled remote server administration, client configuration, and network troubleshooting throughout the remaining stages of the A&J Market IT Infrastructure Lab.

[↑ Back to Top](#table-of-contents)

---

### Step 5: Configure the Client's DNS Server

**Objective:** Configure the Windows 11 client to use the Windows Server's private IP address as its DNS server in preparation for Active Directory domain integration.

#### Implementation

##### A. Configure DNS Settings in Azure

1. Signed in to the Microsoft Azure Portal.
2. Navigated to **Virtual machines**.
3. Selected the `AZ-CLIENT01` virtual machine.
4. Navigated to **Networking** and selected **Network settings**.
5. Opened the network interface associated with the client virtual machine.
6. Selected **DNS servers** under the network interface settings.
7. Changed the DNS server configuration from **Inherit from virtual network** to **Custom**.
8. Entered the Windows Server's private IP address, `10.0.0.4`, as the DNS server.
9. Selected **Save** to apply the configuration.

![Azure Client DNS Configuration](screenshots/17-client-dns-azure-configuration.png)

*Figure 20: Verification of the custom DNS server configuration on the Windows 11 client's Azure network interface.*

##### B. Verify DNS Configuration in Windows

10. Connected to `AZ-CLIENT01` using Windows App on macOS.
11. Opened Command Prompt.
12. Executed the following command:

    ```cmd
    ipconfig /all
    ```

13. Located the Ethernet network adapter configuration.
14. Verified that the client's private IPv4 address was `10.0.0.5`.
15. Verified that the configured DNS server was `10.0.0.4`.
16. Verified the subnet mask and default gateway.

![Windows Client DNS Verification](screenshots/18-client-dns-windows-verification.png)

*Figure 21: Verification of the Windows 11 client's IP address, subnet mask, default gateway, and DNS server using ipconfig /all.*

##### C. Verify DNS Name Resolution

After Active Directory Domain Services and DNS were configured in Stage 2, an additional DNS resolution test was performed.

17. Opened Command Prompt on `AZ-CLIENT01`.
18. Executed the following command:

    ```cmd
    nslookup AZ-DC01
    ```

19. Reviewed the DNS server information and hostname resolution results.

![Client DNS Resolution Test](screenshots/19-client-dns-resolution-test.png)

*Figure 22: DNS resolution testing from the Windows 11 client after the DNS service was configured during Stage 2.*

#### Configuration Summary

| Setting | Configuration |
| --- | --- |
| Client Computer | `AZ-CLIENT01` |
| Client Private IP | `10.0.0.5` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `10.0.0.1` |
| DNS Server | `10.0.0.4` |
| DNS Server Configuration | Custom |
| Intended DNS Host | `AZ-DC01` |
| Planned Active Directory Domain | `corp.ajmarket.test` |

#### Technical Explanation

The Domain Name System (DNS) translates hostnames into IP addresses and enables computers to locate network resources and services.

Active Directory relies heavily on DNS to locate domain controllers and essential domain services.

By configuring the Windows 11 client to use the Windows Server's private IP address as its DNS server, the workstation is prepared to locate Active Directory services once they are installed and configured.

Incorrect DNS settings can prevent domain joins, domain authentication, and access to domain resources.

#### Documentation Note

The Windows-based verification screenshots were captured after Active Directory and DNS were configured during Stage 2. They demonstrate the resulting network configuration and subsequent DNS testing.

#### Verification and Results

The Windows 11 client's Azure network interface was successfully configured to use `10.0.0.4` as its custom DNS server.

The configuration was subsequently verified within the Windows operating system using ipconfig /all.

This configuration prepared the client workstation for Active Directory domain integration during Stage 2.

[↑ Back to Top](#table-of-contents)

---

### Step 6: Configure and Verify Network Connectivity

**Objective:** Configure the Windows Server firewall to allow inbound ICMP echo requests and verify private network connectivity between the Windows 11 client and Windows Server virtual machines.

#### Implementation

##### A. Open PowerShell with Administrative Privileges

1. Opened Windows App on macOS.
2. Established a remote desktop connection to `AZ-DC01`.
3. Opened the Windows Start menu.
4. Searched for **Windows PowerShell**.
5. Selected **Run as administrator**.

![PowerShell Administrative Access](screenshots/22a-powershell-run-as-administrator.png)

*Figure 23: Launching Windows PowerShell with administrative privileges on Windows Server.*

##### B. Configure the Windows Firewall

6. Executed the following PowerShell command to enable inbound ICMPv4 echo requests:

    ```powershell
    Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
    ```

7. Executed the following command to verify the firewall rule configuration:

    ```powershell
    Get-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)" | Select-Object DisplayName, Enabled, Direction, Action
    ```

8. Reviewed the command output and confirmed the following firewall rule properties:

    - Enabled: True
    - Direction: Inbound
    - Action: Allow

![Windows Server ICMP Firewall Rule](screenshots/22-server-icmp-firewall-rule.png)

*Figure 24: PowerShell verification confirming that the inbound ICMPv4 echo request firewall rule is enabled and configured to allow traffic.*

##### C. Test Network Connectivity from the Client

9. Returned to Windows App on macOS.
10. Established a remote desktop connection to `AZ-CLIENT01`.
11. Opened Command Prompt.
12. Executed the following command to test connectivity to the Windows Server:

    ```cmd
    ping 10.0.0.4
    ```

13. Reviewed the ping results.
14. Confirmed that all four ICMP echo requests received successful replies from the server.
15. Verified that the test completed with zero packet loss.

![Client to Server Connectivity Test](screenshots/23-client-to-server-ping-test.png)

*Figure 25: Successful ICMP connectivity test from AZ-CLIENT01 to AZ-DC01 with zero packet loss.*

#### Firewall Configuration Summary

| Setting | Configuration |
| --- | --- |
| Target Computer | `AZ-DC01` |
| Firewall | Windows Defender Firewall |
| Protocol | ICMPv4 |
| Rule | File and Printer Sharing (Echo Request - ICMPv4-In) |
| Enabled | True |
| Direction | Inbound |
| Action | Allow |

#### Connectivity Test Results

| Test Parameter | Result |
| --- | --- |
| Source Computer | `AZ-CLIENT01` |
| Source IP Address | `10.0.0.5` |
| Destination Computer | `AZ-DC01` |
| Destination IP Address | `10.0.0.4` |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Average Response Time | 4 ms |
| Test Result | Successful |

#### Technical Explanation

Internet Control Message Protocol (ICMP) is a network-layer protocol used for network diagnostics and error reporting.

The ping command uses ICMP echo requests and echo replies to determine whether a destination device is reachable over an IP network.

Enabling the inbound ICMPv4 echo request firewall rule allows the Windows Server to respond to connectivity tests initiated by the client workstation, provided other network security controls permit the traffic.

PowerShell was used to configure and verify the firewall rule, demonstrating command-line system administration.

#### Security Considerations

Rather than disabling Windows Defender Firewall entirely, the required inbound ICMP firewall rule was enabled to support network diagnostics.

This approach preserves other firewall protections while allowing the necessary connectivity testing.

#### Documentation Note

The firewall screenshot demonstrates verification of the existing firewall rule rather than the original execution of the command used to enable it.

#### Verification and Results

The Windows Server firewall was successfully configured to allow inbound ICMPv4 echo requests.

The Windows 11 client successfully communicated with the Windows Server's private IP address, receiving four successful replies with zero packet loss.

These results confirmed basic IP connectivity between the two virtual machines and established the networking foundation required for subsequent Active Directory configuration.

Successful ICMP testing confirms IP reachability but does not independently verify DNS resolution, domain authentication, or application-level connectivity.

[↑ Back to Top](#table-of-contents)

---

## 5. Final Results

Stage 1 of the A&J Market IT Infrastructure Lab successfully established the cloud infrastructure and networking foundation required to support a centralized Windows domain environment.

### Completed Objectives

- Created and configured an Azure resource group.
- Deployed an Azure virtual network and subnet.
- Deployed a Windows Server 2025 Datacenter virtual machine.
- Deployed a Windows 11 Pro client virtual machine.
- Configured a static private IP address for the Windows Server.
- Established remote desktop access using Windows App for macOS.
- Configured the Windows 11 client's custom DNS server.
- Configured and verified the Windows Server ICMP firewall rule.
- Successfully verified private network connectivity between both virtual machines.

### Final Infrastructure Status

| Component | Configuration | Status |
| --- | --- | --- |
| Resource Group | `rg-ad-infrastructure` | Complete |
| Virtual Network | `net-corp-network` | Complete |
| Subnet | `10.0.0.0/24` | Complete |
| Windows Server | `AZ-DC01` | Operational |
| Windows 11 Client | `AZ-CLIENT01` | Operational |
| Server Static Private IP | `10.0.0.4` | Verified |
| Client Private IP | `10.0.0.5` | Verified |
| Remote Desktop Access | Windows App for macOS | Verified |
| Client DNS Configuration | `10.0.0.4` | Verified |
| ICMP Firewall Rule | Enabled | Verified |
| Network Connectivity | 0% Packet Loss | Successful |

### Skills Demonstrated

- Microsoft Azure infrastructure deployment
- Cloud resource management
- Virtual machine provisioning
- Virtual networking and subnetting
- Static IP address configuration
- Network interface management
- Remote desktop administration
- DNS configuration
- Windows Firewall administration
- PowerShell command-line administration
- Network connectivity troubleshooting
- Technical documentation

### Conclusion

The successful deployment and configuration of the Azure infrastructure established a functional networking environment for the simulated A&J Market business.

Both virtual machines were accessible through Remote Desktop, and private network connectivity was successfully verified through ICMP testing.

The completed infrastructure provides the foundation for Stage 2 — Active Directory Deployment and Configuration, which focuses on establishing centralized identity management, DNS services, and Windows domain integration.

[↑ Back to Top](#table-of-contents)

