
<a name="top"></a>

# Stage 4 — DNS Configuration and Troubleshooting

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Environment Configuration](#2-environment-configuration)
- [3. Technologies Used](#3-technologies-used)
- [4. Step-by-Step Implementation](#4-step-by-step-implementation)
  - [Step 1: Test DNS Resolution Before Creating an A Record](#step-1-test-dns-resolution-before-creating-an-a-record)
  - [Step 2: Create a DNS A Record for Fileserver](#step-2-create-a-dns-a-record-for-fileserver)
  - [Step 3: Verify DNS Resolution After Creating the A Record](#step-3-verify-dns-resolution-after-creating-the-a-record)
  - [Step 4: Modify the DNS A Record to Test DNS Caching](#step-4-modify-the-dns-a-record-to-test-dns-caching)
  - [Step 5: Inspect and Clear the DNS Client Cache](#step-5-inspect-and-clear-the-dns-client-cache)
  - [Step 6: Create a DNS CNAME Alias Record](#step-6-create-a-dns-cname-alias-record)
  - [Step 7: Verify the DNS CNAME Alias](#step-7-verify-the-dns-cname-alias)
  - [Step 8: Restore and Verify the Original DNS A Record](#step-8-restore-and-verify-the-original-dns-a-record)
- [5. Final Results](#5-final-results)

---

## 1. Project Overview

This stage focuses on configuring, administering, and troubleshooting Domain Name System (DNS) services within the A&J Market IT infrastructure lab, a simulated enterprise retail environment hosted in Microsoft Azure.

Building upon the Azure infrastructure, Active Directory implementation, and account security configurations established in the previous stages, this project demonstrates how DNS supports hostname resolution and network communication within a Windows domain environment.

Using Windows Server 2025 and a domain-joined Windows 11 Pro workstation, I configured DNS host and alias records, investigated DNS resolution failures, examined client-side DNS caching, and verified DNS configuration changes using administrative tools and networking commands.

The project also demonstrates practical troubleshooting techniques commonly used by IT support technicians, help desk professionals, and system administrators when investigating DNS-related connectivity issues.

### Project Objectives

- Verify the DNS server and client network configurations.
- Establish a baseline DNS name resolution failure.
- Create and configure a DNS A record within an existing forward lookup zone.
- Verify hostname resolution and network connectivity from a domain-joined workstation.
- Modify an existing DNS A record to demonstrate client-side DNS caching behavior.
- Inspect the Windows DNS resolver cache and examine Time to Live (TTL) information.
- Clear outdated DNS cache entries and verify updated name resolution.
- Create and configure a DNS CNAME alias record.
- Verify DNS alias resolution using ping and nslookup.
- Restore the original DNS record configuration after troubleshooting.
- Verify the final DNS configuration and restored network connectivity.
- Document DNS administration and troubleshooting procedures using screenshots and command-line output.

### Documentation Note

This project contains original implementation screenshots and supplementary verification screenshots captured after the initial implementation.

The original screenshots document the DNS configuration process, record modifications, client-side caching behavior, and troubleshooting procedures.

Supplementary screenshots document the domain controller and client network configurations, DNS name resolution, restored fileserver connectivity, CNAME resolution, and final DNS record configuration.

The supplementary verification was performed against the existing A&J Market lab environment to provide additional evidence of the completed implementation.

The temporary use of 8.8.8.8 as a destination for the fileserver A record was performed exclusively for DNS caching and troubleshooting demonstrations. The client's configured DNS server remained 10.0.0.4.

[Back to Top](#top)

---


## 2. Environment Configuration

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
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.0.1 |
| Active Directory Domain | corp.ajmarket.test |
| NetBIOS Domain Name | CORP |
| Domain Controller | AZ-DC01 |
| Client Workstation | AZ-CLIENT01 |

### DNS Server Configuration

The Windows Server 2025 domain controller serves as the DNS server for the A&J Market Active Directory environment.

| Configuration | Value |
|---|---|
| Hostname | AZ-DC01 |
| Operating System | Windows Server 2025 Datacenter |
| Server Roles | Active Directory Domain Services and DNS Server |
| Private IPv4 Address | 10.0.0.4 |
| Private IP Allocation | Static (Azure Network Interface) |
| Primary DNS Suffix | corp.ajmarket.test |
| Local IPv4 DNS Resolver | 127.0.0.1 |
| Local IPv6 DNS Resolver | ::1 |
| Forward Lookup Zone | corp.ajmarket.test |

The domain controller uses its locally hosted DNS service to support Active Directory and internal hostname resolution.

To verify the domain controller's network configuration, I opened Windows PowerShell on AZ-DC01 and executed:

```powershell
ipconfig /all
```

The command confirmed the domain controller's hostname, private IPv4 address, subnet mask, default gateway, DNS suffix, and local DNS resolver configuration.

![Domain controller network and DNS configuration](./screenshots/20-DNS-Domain-Controller-Network-Configuration.png)

*Figure 20 — Supplementary verification of the domain controller's network and DNS configuration.*

### Client Network Configuration

The Windows 11 Pro workstation is joined to the A&J Market Active Directory domain and uses the domain controller as its DNS server.

| Configuration | Value |
|---|---|
| Hostname | AZ-CLIENT01 |
| Operating System | Windows 11 Pro |
| Private IPv4 Address | 10.0.0.5 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.0.1 |
| Configured DNS Server | 10.0.0.4 |
| Primary DNS Suffix | corp.ajmarket.test |
| DNS Suffix Search List | corp.ajmarket.test |
| Domain Membership | corp.ajmarket.test |

To verify the client network configuration, I opened Windows PowerShell on AZ-CLIENT01 and executed:

```powershell
ipconfig /all
```

The output confirmed that the client was configured to use the domain controller at 10.0.0.4 for DNS resolution.

![Client network and DNS configuration](./screenshots/21-DNS-Client-Network-Configuration.png)

*Figure 21 — Supplementary verification of the Windows 11 client's network and DNS configuration.*

### DNS Name Resolution Verification

To verify that the client could successfully resolve the domain controller's fully qualified domain name (FQDN), I executed the following command on AZ-CLIENT01:

```powershell
nslookup AZ-DC01.corp.ajmarket.test
```

The lookup returned the following information:

| Verification Item | Result |
|---|---|
| DNS Server Address | 10.0.0.4 |
| Queried Hostname | AZ-DC01.corp.ajmarket.test |
| Resolved IPv4 Address | 10.0.0.4 |
| DNS Resolution | Successful |

![Domain controller DNS name resolution verification](./screenshots/22-DNS-Domain-Controller-Name-Resolution.png)

*Figure 22 — Supplementary verification of successful domain controller hostname resolution from AZ-CLIENT01.*

### Configuration Explanation

Active Directory relies heavily on DNS to locate domain controllers and other domain services.

Configuring AZ-CLIENT01 to use AZ-DC01 as its DNS server allows the workstation to resolve internal domain resources and locate services required for domain authentication.

Although Windows reports DHCP as enabled, the domain controller's private IPv4 address is reserved through the Azure network interface configuration. Azure delivers the assigned network configuration to the virtual machine through DHCP.

Maintaining a consistent private IP address for the domain controller helps ensure reliable DNS resolution and Active Directory service availability.

[Back to Top](#top)

---


## 3. Technologies Used

### Technologies and Services

| Technology | Purpose |
|---|---|
| Microsoft Azure | Hosted the virtual machines and virtual networking infrastructure used throughout the lab. |
| Azure Virtual Network | Provided private network connectivity between the domain controller and client workstation. |
| Windows Server 2025 Datacenter | Hosted Active Directory Domain Services and DNS Server services. |
| Windows 11 Pro | Served as the domain-joined client workstation for DNS resolution and connectivity testing. |
| Active Directory Domain Services (AD DS) | Provided centralized domain services that rely on DNS for service discovery and authentication. |
| Windows DNS Server | Provided DNS name resolution services for the Active Directory environment. |
| DNS Manager | Provided a graphical administrative interface for creating, modifying, and verifying DNS records. |
| Server Manager | Provided access to Windows Server administrative tools, including DNS Manager. |
| DNS Forward Lookup Zone | Stored DNS records used to resolve hostnames to IP addresses or other DNS names. |
| DNS Host (A) Record | Mapped the fileserver hostname to an IPv4 address. |
| DNS Alias (CNAME) Record | Mapped the search alias to the canonical hostname www.google.com. |
| Windows DNS Resolver Cache | Temporarily stored DNS lookup results on the client workstation. |
| DNS Time to Live (TTL) | Determined how long DNS records could remain cached before requiring renewed resolution. |
| Windows Terminal | Provided a command-line interface for executing networking and troubleshooting commands. |
| Windows PowerShell | Provided a command-line environment for network configuration verification and DNS troubleshooting. |
| Remote Desktop Protocol (RDP) | Enabled remote access to the Windows Server and Windows 11 virtual machines. |
| Windows App for macOS | Provided remote desktop access to the Azure virtual machines from a MacBook. |

### Command-Line Tools and Utilities

|
| Command | Purpose |
|---|---|
| `dnsmgmt.msc` | Launched the Windows DNS Manager administrative console. |
| `ipconfig /all` | Displayed detailed network adapter configuration, IP addressing, DNS servers, and DNS suffix information. |
| `ping fileserver` | Tested hostname resolution and ICMP connectivity to the IP address associated with the fileserver record. |
| `ipconfig /displaydns` | Displayed locally cached DNS records, resolved IP addresses, and remaining TTL values. |
| `ipconfig /flushdns` | Cleared the Windows DNS resolver cache to remove outdated cached resolution information. |
| `nslookup AZ-DC01.corp.ajmarket.test` | Verified DNS resolution of the domain controller's fully qualified domain name. |
| `nslookup fileserver` | Queried the configured DNS server to verify the IPv4 address associated with the fileserver hostname. |
| `ping search` | Tested DNS alias resolution and ICMP connectivity to the resolved destination. |
| `nslookup search` | Verified the CNAME alias, canonical hostname, and associated IPv4 and IPv6 addresses. |


### DNS Concepts Demonstrated

| Concept | Description |
|---|---|
| Forward DNS Resolution | Resolving a hostname to an IP address through DNS. |
| Fully Qualified Domain Name (FQDN) | A complete DNS name that identifies a host within the DNS namespace. |
| DNS Suffix Search List | Allows unqualified hostnames to be resolved by appending configured DNS suffixes. |
| DNS Record Administration | Creating, modifying, restoring, and verifying DNS records within a forward lookup zone. |
| Client-Side DNS Caching | Temporarily storing DNS lookup results to reduce repeated DNS queries. |
| Stale DNS Cache Entries | Previously cached DNS information that no longer matches the current DNS server record. |
| DNS Cache Flushing | Removing cached DNS information so subsequent lookups can obtain updated results. |
| Canonical Name Resolution | Resolving a DNS alias through its associated canonical hostname. |
| DNS Troubleshooting | Identifying, investigating, and resolving hostname resolution problems using administrative tools and networking commands. |
| ICMP Connectivity Testing | Using ping to determine whether a resolved network destination responds to ICMP echo requests. |

### Troubleshooting Methodology

The DNS troubleshooting exercises followed a structured approach:

1. Establish a baseline by testing the existing DNS behavior.
2. Identify the DNS record or configuration associated with the issue.
3. Implement the required DNS configuration change.
4. Test hostname resolution and network connectivity.
5. Inspect the client-side DNS resolver cache when results differ from the expected configuration.
6. Clear outdated cached DNS information when necessary.
7. Retest and verify the updated DNS resolution.
8. Restore the intended DNS configuration after completing the troubleshooting exercise.
9. Document the configuration, troubleshooting process, and verification results.

This approach demonstrates practical IT support and system administration skills applicable to investigating DNS-related issues in enterprise Windows environments.

[Back to Top](#top)

---


## 4. Step-by-Step Implementation

The following implementation steps demonstrate the configuration, administration, and troubleshooting of DNS services within the A&J Market Active Directory environment.

Each step includes an objective, implementation procedures, screenshot evidence, technical explanations, and verification results.

### Step 1: Test DNS Resolution Before Creating an A Record

#### Objective

Establish a baseline DNS resolution failure before creating a DNS A record for the fileserver hostname.

This test demonstrates the behavior of a Windows client when attempting to resolve a hostname that does not have a corresponding DNS record.

#### Implementation

**1. Connect to the Windows 11 client workstation.**

- Opened the Windows App on my MacBook.
- Connected to the AZ-CLIENT01 virtual machine.
- Signed in using the domain administrator account.

**2. Open Windows Terminal.**

- Right-clicked the Windows Start button.
- Selected Terminal from the Quick Link menu.
- Accessed the Windows PowerShell command-line environment.

**3. Test hostname resolution.**

Executed the following command:

```powershell
ping fileserver
```

The command attempted to resolve the fileserver hostname before sending ICMP echo requests to the destination.

**4. Examine the returned error message.**

The command returned the following error:

```text
Ping request could not find host fileserver. Please check the name and try again.
```

![Initial failed DNS resolution test for fileserver](./01-DNS-Fileserver-Ping-Failed.png)

*Figure 01 — Original implementation evidence showing unsuccessful hostname resolution before creating the fileserver DNS A record.*

#### Troubleshooting Analysis

The error indicates that Windows could not resolve the specified hostname to an IP address.

Because hostname resolution failed, the client could not proceed with sending ICMP echo requests to the intended destination.

This differs from a request timed out error, which can occur after a hostname has successfully resolved but the destination does not respond to ICMP echo requests.

| Error or Symptom | Possible Meaning |
|---|---|
| Ping request could not find host | Hostname resolution failed. |
| Request timed out | The destination did not respond to the ICMP echo request. |
| Destination host unreachable | A network device or the local system reported that the destination could not be reached. |
| Reply from an IP address | The destination successfully responded to an ICMP echo request. |

In this controlled lab exercise, the fileserver A record had not yet been created.

In a production environment, similar hostname resolution failures could also result from:

- Incorrect DNS server configuration.
- Missing or incorrect DNS records.
- Incorrect DNS suffix configuration.
- DNS server unavailability.
- Network connectivity issues affecting DNS queries.
- Incorrectly entered hostnames.
- Cached negative DNS responses.

Additional troubleshooting would be required to determine the exact cause in an unfamiliar environment.

#### Verification Results

| Verification Item | Result |
|---|---|
| Client Workstation | AZ-CLIENT01 |
| Hostname Tested | fileserver |
| Command Executed | ping fileserver |
| Hostname Resolution | Failed |
| Destination IP Address | Not resolved |
| ICMP Connectivity Test | Not performed because name resolution failed |
| Baseline DNS Failure | Established |

#### Expected Result

The fileserver hostname should fail to resolve because its corresponding DNS A record has not yet been created.

#### Implementation Result

The initial hostname resolution test failed as expected, establishing a troubleshooting baseline before configuring the DNS A record.

This baseline will be used to compare DNS resolution behavior after the record is created in Step 2.

[Back to Top](#top)

---


### Step 2: Create a DNS A Record for Fileserver

#### Objective

Create a DNS Host (A) record within the corp.ajmarket.test forward lookup zone to associate the fileserver hostname with the private IPv4 address of the domain controller.

This configuration will allow the domain-joined Windows 11 client to resolve the fileserver hostname using the internal DNS server.

#### Implementation

**1. Connect to the domain controller.**

- Opened the Windows App on my MacBook.
- Connected to the AZ-DC01 virtual machine.
- Signed in using the domain administrator account.

**2. Launch DNS Manager.**

- Opened the Windows Run dialog.
- Entered the following command:

```text
dnsmgmt.msc
```

- Selected OK to launch the DNS Manager console.

![Launching DNS Manager using the Windows Run dialog](./02-DNS-Manager-Opened.png)

*Figure 02 — Original implementation evidence showing the command used to launch DNS Manager.*

DNS Manager provides a graphical administrative interface for managing DNS servers, lookup zones, and DNS resource records.

DNS Manager can also be accessed through Server Manager by selecting Tools and then DNS.

**3. Navigate to the forward lookup zone.**

Within DNS Manager:

- Expanded the AZ-DC01 DNS server.
- Located Forward Lookup Zones.

![Locating Forward Lookup Zones in DNS Manager](./03-DNS-Forward-Lookup-Zones.png)

*Figure 03 — Original implementation evidence showing the DNS Manager console and Forward Lookup Zones.*

- Expanded Forward Lookup Zones.
- Located the corp.ajmarket.test domain zone.

The navigation path was:

```text
DNS
└── AZ-DC01
    └── Forward Lookup Zones
        └── corp.ajmarket.test
```

**4. Initiate the creation of a DNS host record.**

- Right-clicked the corp.ajmarket.test forward lookup zone.
- Selected New Host (A or AAAA).

![Selecting New Host in the domain forward lookup zone](./04-DNS-Create-New-Host-Record.png)

*Figure 04 — Original implementation evidence showing the procedure for creating a new DNS host record.*

**5. Configure the DNS A record.**

Within the New Host configuration dialog, entered the following settings:


| Configuration | Value |
|---|---|
| DNS Server | AZ-DC01 |
| Forward Lookup Zone | corp.ajmarket.test |
| Record Type | Host (A) |
| Name | fileserver |
| Fully Qualified Domain Name | fileserver.corp.ajmarket.test |
| IPv4 Address | 10.0.0.4 |
| Create Associated PTR Record | Unchecked |


![Configuring the fileserver DNS A record](./05-DNS-Fileserver-A-Record.png)

*Figure 05 — Original implementation evidence showing the hostname, fully qualified domain name, and IPv4 address entered in the New Host dialog.*

**6. Create the DNS record.**

- Reviewed the hostname and IPv4 address.
- Selected Add Host to create the DNS A record.
- Closed the New Host configuration dialog after completing the record creation.

The resulting DNS record was configured to associate fileserver.corp.ajmarket.test with 10.0.0.4.

#### DNS Record Configuration Explanation

An A record associates a DNS hostname with a 32-bit IPv4 address.

An AAAA record performs a similar function but associates a DNS hostname with a 128-bit IPv6 address.

| DNS Record Type | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address. |
| AAAA | Maps a hostname to an IPv6 address. |
| CNAME | Maps a DNS alias to another DNS name. |
| PTR | Associates an IP address with a hostname for reverse DNS resolution. |

An A record was appropriate for this exercise because 10.0.0.4 is an IPv4 address.

The Create Associated PTR Record option was left unchecked because reverse DNS resolution was not required for this exercise.

#### Forward Lookup Zone Explanation

A forward lookup zone contains DNS resource records associated with a specific DNS namespace.

The existing corp.ajmarket.test forward lookup zone allows the internal DNS server to manage and resolve names associated with the A&J Market domain.

The fileserver record was created within this zone rather than creating a separate DNS zone.

#### Hostname Resolution Relationship

The configured DNS resolution relationship is illustrated below:

```text
AZ-CLIENT01
    |
    | DNS query for fileserver
    v
AZ-DC01 DNS Server (10.0.0.4)
    |
    v
corp.ajmarket.test Forward Lookup Zone
    |
    v
fileserver.corp.ajmarket.test
    |
    v
A Record: 10.0.0.4
```

When the client resolves the unqualified hostname fileserver, its configured DNS suffix allows the corresponding fully qualified domain name to be queried.

The DNS server can then return the IPv4 address associated with the A record.

#### Practical IT Support Applications

DNS A records are commonly used to provide recognizable hostnames for internal network resources, including:

- File servers.
- Application servers.
- Internal websites.
- Database servers.
- Network management systems.
- Other enterprise infrastructure resources.

Using hostnames instead of manually entering IP addresses simplifies resource access and allows administrators to update DNS records when infrastructure addresses change.

In this lab, the fileserver hostname points to the domain controller's private IPv4 address for DNS demonstration purposes. Creating the DNS record does not independently configure or verify file-sharing services.

#### Verification Summary

| Verification Item | Result |
|---|---|
| DNS Manager Access | Successful |
| DNS Server Identified | AZ-DC01 |
| Forward Lookup Zone Identified | corp.ajmarket.test |
| Record Creation Dialog | Documented |
| Configured Hostname | fileserver |
| Configured IPv4 Address | 10.0.0.4 |
| Client-Side Resolution Verification | Performed in Step 3 |

#### Expected Result

The DNS server should contain an A record associating fileserver.corp.ajmarket.test with 10.0.0.4.

The Windows 11 client should subsequently be able to resolve the hostname through the configured internal DNS server.

#### Implementation Result

The fileserver DNS A record was configured within the existing Active Directory domain forward lookup zone.

The original screenshots document the DNS Manager launch procedure, zone navigation, record creation procedure, and configuration values.

Successful client-side hostname resolution is demonstrated in Step 3.

[Back to Top](#top)

---

### Step 3: Verify DNS Resolution After Creating the A Record

#### Objective

Verify that the Windows 11 client can successfully resolve the fileserver hostname to 10.0.0.4 after creating the DNS A record on the domain controller.

Compare the successful resolution result with the initial DNS resolution failure established in Step 1.

#### Implementation

**1. Return to the Windows 11 client workstation.**

- Connected to AZ-CLIENT01 using the Windows App on my MacBook.
- Accessed the Windows desktop.

**2. Open Windows Terminal.**

- Accessed the Windows PowerShell command-line environment.

**3. Retest hostname resolution.**

Executed the following command:

```powershell
ping fileserver
```

**4. Examine the command output.**

The command successfully resolved the hostname to:

```text
fileserver.corp.ajmarket.test [10.0.0.4]
```

The client transmitted four ICMP echo requests and received four successful replies from the destination.

![Successful DNS resolution and connectivity test for fileserver](./06-DNS-Fileserver-Ping-Success.png)

*Figure 06 — Original implementation evidence showing the initial hostname resolution failure followed by successful hostname resolution and ICMP connectivity after creating the DNS A record.*

#### Verification Results

| Verification Item | Result |
|---|---|
| Client Workstation | AZ-CLIENT01 |
| Configured DNS Server | 10.0.0.4 |
| Hostname Tested | fileserver |
| Resolved FQDN | fileserver.corp.ajmarket.test |
| Resolved IPv4 Address | 10.0.0.4 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Minimum Response Time | 1 ms |
| Maximum Response Time | 6 ms |
| Average Response Time | 3 ms |
| Hostname Resolution | Successful |
| ICMP Connectivity | Successful |

#### Before-and-After Comparison

| Verification Item | Before A Record Creation | After A Record Creation |
|---|---|---|
| DNS A Record | Not configured | Configured |
| Hostname Resolution | Failed | Successful |
| Resolved IPv4 Address | Not resolved | 10.0.0.4 |
| ICMP Connectivity | Not tested due to resolution failure | Successful |
| Packet Loss | Not applicable | 0% |

The comparison demonstrates that creating the DNS A record resolved the initial hostname resolution issue.

#### Technical Explanation

When the ping command is executed using a hostname instead of an IP address, Windows must first resolve the hostname to an IP address.

The configured DNS suffix allows the client to resolve the unqualified hostname fileserver as fileserver.corp.ajmarket.test.

Once the hostname is successfully resolved, the ping utility sends ICMP echo requests to the associated IPv4 address.

The successful replies confirmed that:

- The fileserver hostname resolved to the intended IPv4 address.
- The client could communicate with the destination using ICMP.
- The DNS configuration change produced the expected resolution result.
- The initial hostname resolution failure was resolved.

#### DNS Resolution vs. Network Connectivity

Although DNS resolution and network connectivity are related, they represent different functions.

| Function | Purpose |
|---|---|
| DNS Resolution | Translates a hostname into an IP address. |
| ICMP Connectivity | Determines whether a destination responds to ICMP echo requests. |
| Application Connectivity | Determines whether a specific application or network service is accessible. |

A successful ping confirms hostname resolution and ICMP connectivity but does not independently verify application availability or access to services such as SMB file sharing.

Similarly, an unsuccessful ping does not necessarily indicate a DNS problem because ICMP traffic may be blocked even when hostname resolution is functioning correctly.

#### Practical IT Support Applications

When troubleshooting access to an internal network resource, an IT support technician can compare connectivity tests using both the hostname and the destination IP address.

For example:

```powershell
ping fileserver
ping 10.0.0.4
```

If connectivity succeeds using the IP address but hostname resolution fails, the results may indicate a DNS or other name resolution issue.

Additional DNS troubleshooting commands, such as nslookup and ipconfig /displaydns, can then be used to investigate the cause.

These additional commands are presented as general troubleshooting examples rather than additional tests performed during this implementation step.

#### Expected Result

The fileserver hostname should resolve to 10.0.0.4, and the destination should respond to ICMP echo requests.

#### Implementation Result

The Windows 11 client successfully resolved fileserver.corp.ajmarket.test to 10.0.0.4 and received four successful ICMP replies with 0% packet loss.

The successful test verified the effectiveness of the DNS A record created in Step 2 and resolved the initial hostname resolution failure established in Step 1.

[Back to Top](#top)

---

### Step 4: Modify the DNS A Record to Test DNS Caching

#### Objective

Modify the existing fileserver DNS A record to observe how the Windows 11 client handles previously cached DNS resolution information.

This exercise simulates a situation in which a DNS record has been updated on the server, but a client workstation continues resolving the hostname to its previous IP address.

#### Implementation

**1. Return to the domain controller.**

- Connected to AZ-DC01 using the Windows App on my MacBook.
- Accessed the Windows Server desktop.
- Opened DNS Manager.

![Accessing the DNS Manager console](./07-DNS-Manager-Console.png)

*Figure 07 — Original implementation evidence showing the DNS Manager administrative console.*

**2. Locate the existing DNS A record.**

Within DNS Manager:

- Expanded the AZ-DC01 DNS server.
- Expanded Forward Lookup Zones.
- Selected the corp.ajmarket.test forward lookup zone.
- Located the existing fileserver Host (A) record.

**3. Modify the DNS A record.**

- Right-clicked the fileserver A record.
- Selected Properties.
- Changed the IPv4 address from 10.0.0.4 to 8.8.8.8.

| Configuration | Original Value | Temporary Value |
|---|---|---|
| Record Name | fileserver | fileserver |
| Record Type | Host (A) | Host (A) |
| FQDN | fileserver.corp.ajmarket.test | fileserver.corp.ajmarket.test |
| IPv4 Address | 10.0.0.4 | 8.8.8.8 |

![Modifying the fileserver DNS A record](./09-DNS-Modify-A-Record.png)

*Figure 09 — Original implementation evidence showing the temporary IPv4 address entered in the fileserver A record properties.*

- Selected Apply or OK to save the modified DNS record.

The IPv4 address 8.8.8.8, commonly associated with Google's public DNS service, was used as a temporary test destination to demonstrate DNS caching behavior.

This modification changed only the destination address associated with the fileserver A record. It did not change the client's configured DNS server, which remained 10.0.0.4.

**4. Return to the Windows 11 client workstation.**

- Connected to AZ-CLIENT01.
- Right-clicked the Windows Start button.
- Selected Terminal from the Quick Link menu.

![Opening Windows Terminal on the client workstation](./08-DNS-Open-Client-Terminal.png)

*Figure 08 — Original implementation evidence showing how Windows Terminal was accessed on AZ-CLIENT01.*

**5. Retest hostname resolution.**

Executed the following command:

```powershell
ping fileserver
```

Despite modifying the DNS A record on the domain controller, the client continued resolving the hostname to:

```text
fileserver.corp.ajmarket.test [10.0.0.4]
```

![Client continuing to resolve the previously cached IP address](./10-DNS-Cached-Old-IP.png)

*Figure 10 — Original implementation evidence showing that the Windows 11 client continued resolving fileserver to its previous IPv4 address after the DNS record was modified.*

#### Verification Results

| Verification Item | Result |
|---|---|
| DNS Server | AZ-DC01 |
| Configured Client DNS Server | 10.0.0.4 |
| DNS Record Modified | fileserver |
| Original Record Address | 10.0.0.4 |
| Updated Record Address | 8.8.8.8 |
| Client-Resolved Address | 10.0.0.4 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Minimum Response Time | 1 ms |
| Maximum Response Time | 4 ms |
| Average Response Time | 1 ms |
| Updated Address Reflected on Client | No |
| Suspected Cause | Previously cached DNS resolution information |

#### Troubleshooting Analysis

Although the DNS record was modified on the server, the Windows 11 client continued using the previous IPv4 address.

The successful ping responses confirmed that the original destination remained reachable. However, they did not confirm that the client was using the updated DNS record.

This behavior was consistent with client-side DNS caching.

Windows temporarily stores previously resolved DNS records in its local DNS resolver cache. Subsequent hostname resolution requests may use these cached records instead of immediately querying the DNS server again.

#### DNS Caching Explanation

DNS caching provides several benefits:

- Reduces repeated DNS queries.
- Improves hostname resolution performance.
- Reduces network traffic associated with DNS requests.
- Reduces unnecessary processing on DNS servers.

However, cached DNS information can temporarily become outdated when an administrator modifies a DNS record before its cached entry expires.

#### Time to Live (TTL)

Time to Live, commonly abbreviated as TTL, specifies how long a DNS resource record may remain cached before its cached information expires.

TTL values are expressed in seconds.

When a DNS record is cached, its remaining TTL decreases over time. After the cached entry expires, a subsequent resolution request can obtain updated information from the DNS server.

Changing a DNS record on the server does not automatically invalidate every previously cached copy of that record on client workstations.

#### DNS Resolution Behavior

The observed DNS resolution behavior can be represented as follows:

```text
DNS Server (AZ-DC01)
    |
    | Updated fileserver A record
    v
8.8.8.8


Client Workstation (AZ-CLIENT01)
    |
    | ping fileserver
    v
Local DNS Resolver Cache
    |
    | Previously cached A record
    v
10.0.0.4
```

The DNS server contained the updated record, while the client continued using previously cached resolution information.

#### Practical IT Support Applications

Outdated DNS cache entries can affect users when organizations make infrastructure changes, including:

- Migrating internal servers.
- Changing server IP addresses.
- Moving applications to new infrastructure.
- Updating internal website addresses.
- Relocating network resources.
- Performing infrastructure maintenance.

An IT support technician investigating these issues should distinguish between the current DNS server configuration and previously cached information on the affected workstation.

A successful ping alone does not establish that a client is resolving a hostname to its intended destination.

#### Expected Result

The DNS server should contain the updated fileserver A record pointing to 8.8.8.8.

The Windows 11 client may temporarily continue resolving the hostname to 10.0.0.4 while the previous DNS entry remains cached.

#### Implementation Result

The fileserver DNS A record was temporarily modified from 10.0.0.4 to 8.8.8.8.

The Windows 11 client continued resolving the hostname to its original IPv4 address and received successful ICMP replies from that destination.

The observed behavior indicated a potential stale DNS cache entry.

In Step 5, the Windows DNS resolver cache will be inspected and cleared to confirm the cause and verify the updated DNS resolution.

[Back to Top](#top)

---

### Step 5: Inspect and Clear the DNS Client Cache

#### Objective

Investigate why the Windows 11 client continued resolving the fileserver hostname to its previous IPv4 address after the DNS A record was modified.

Identify outdated DNS information stored in the Windows DNS resolver cache, clear the cached information, and verify that the client resolves the hostname to the updated IPv4 address.

#### Implementation

**1. Access the Windows 11 client workstation.**

- Connected to AZ-CLIENT01 using the Windows App on my MacBook.
- Accessed the Windows PowerShell command-line environment.

**2. Inspect the Windows DNS resolver cache.**

Executed the following command:

```powershell
ipconfig /displaydns
```

This command displays DNS resource records currently stored in the Windows DNS resolver cache.

![Inspecting the Windows DNS resolver cache](./11-DNS-Display-Cache.png)

*Figure 11 — Original implementation evidence showing the previously cached fileserver DNS A record and its remaining Time to Live (TTL).*

**3. Identify the outdated DNS cache entry.**

Examined the command output and located the cached DNS record associated with fileserver.corp.ajmarket.test.

The following information was observed:

| Cache Entry Property | Observed Value |
|---|---|
| Record Name | fileserver.corp.ajmarket.test |
| Record Type | 1 (A Record) |
| Remaining Time to Live | 3065 seconds |
| Data Length | 4 bytes |
| Cached IPv4 Address | 10.0.0.4 |
| Updated DNS Server Record | 8.8.8.8 |

The cached IPv4 address did not match the updated DNS record configured on the domain controller.

This confirmed that the Windows client retained outdated DNS resolution information.

**4. Clear the Windows DNS resolver cache.**

Opened Windows PowerShell with administrator privileges and executed:

```powershell
ipconfig /flushdns
```

The command returned the following confirmation:

```text
Successfully flushed the DNS Resolver Cache.
```

![Successfully flushing the Windows DNS resolver cache](./12-DNS-Flush-Cache.png)

*Figure 12 — Original implementation evidence showing successful execution of the DNS cache flushing command.*

**5. Verify that the outdated cache entry was removed.**

Executed the following command again:

```powershell
ipconfig /displaydns
```

Examined the remaining DNS cache entries and confirmed that the previously cached fileserver record was no longer displayed.

![Inspecting the DNS resolver cache after flushing](./14-DNS-Cache-After-Flush.png)

*Figure 14 — Original implementation evidence showing the DNS resolver cache after flushing and before retesting the fileserver hostname.*

The presence of other DNS cache entries does not indicate that the flush operation failed. Windows may repopulate DNS cache entries as background services and applications perform additional name resolution requests.

**6. Retest hostname resolution.**

Executed the following command:

```powershell
ping fileserver
```

The client successfully resolved the hostname to the updated IPv4 address:

```text
fileserver.corp.ajmarket.test [8.8.8.8]
```

![Verifying the updated fileserver DNS resolution](./13-DNS-Updated-IP-Ping.png)

*Figure 13 — Original implementation evidence showing successful hostname resolution to the updated IPv4 address after clearing the DNS resolver cache.*

The client transmitted four ICMP echo requests and received four successful replies from the temporary destination.

#### Verification Results

| Verification Item | Result |
|---|---|
| Client Workstation | AZ-CLIENT01 |
| Configured DNS Server | 10.0.0.4 |
| Hostname Tested | fileserver |
| Previously Cached IPv4 Address | 10.0.0.4 |
| Updated DNS Record Address | 8.8.8.8 |
| Outdated Cache Entry Identified | Yes |
| DNS Cache Flush | Successful |
| Outdated Cache Entry Removed | Verified |
| Resolved IPv4 Address After Flushing | 8.8.8.8 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Minimum Response Time | 5 ms |
| Maximum Response Time | 5 ms |
| Average Response Time | 5 ms |
| Updated DNS Resolution | Successful |
| ICMP Connectivity | Successful |

#### Before-and-After Comparison

| Verification Item | Before Cache Flush | After Cache Flush and Retest |
|---|---|---|
| DNS Server A Record | 8.8.8.8 | 8.8.8.8 |
| Client-Resolved IPv4 Address | 10.0.0.4 | 8.8.8.8 |
| Outdated DNS Cache Entry | Present | Removed |
| Resolution Matches DNS Server Record | No | Yes |
| Configured Client DNS Server | 10.0.0.4 | 10.0.0.4 |

The comparison demonstrates that clearing the Windows DNS resolver cache allowed the client to obtain updated DNS resolution information.

#### Root Cause Analysis

| Troubleshooting Component | Finding |
|---|---|
| Reported Symptom | The client continued resolving fileserver to its previous IPv4 address. |
| Investigation | Inspected the Windows DNS resolver cache using ipconfig /displaydns. |
| Root Cause | An outdated DNS A record remained in the local DNS resolver cache. |
| Corrective Action | Cleared the Windows DNS resolver cache using ipconfig /flushdns. |
| Resolution Verification | Retested hostname resolution using ping fileserver. |
| Final Result | The hostname successfully resolved to the updated IPv4 address. |

#### Technical Explanation

Windows maintains a local DNS resolver cache to improve name resolution performance and reduce unnecessary DNS queries.

Each cached DNS resource record has an associated Time to Live (TTL) value that determines how long the information may remain cached.

The fileserver record had a remaining TTL of 3065 seconds when inspected, equivalent to approximately 51 minutes and 5 seconds.

Without intervention, the outdated entry could remain available until its remaining TTL expired or it was otherwise removed from the cache.

Executing ipconfig /flushdns removed the outdated cached information, allowing the subsequent hostname resolution request to obtain the updated DNS record.

The cache flushing operation did not modify the DNS server's resource records or change the client's configured DNS server.

#### DNS Resolution After Clearing the Cache

```text
AZ-CLIENT01
    |
    | ipconfig /flushdns
    v
Outdated DNS Cache Entry Removed
    |
    | ping fileserver
    v
DNS Query to AZ-DC01 (10.0.0.4)
    |
    v
corp.ajmarket.test Forward Lookup Zone
    |
    v
Updated fileserver A Record
    |
    v
8.8.8.8
    |
    v
Successful ICMP Replies
```

#### Command Comparison

| Command | Troubleshooting Function |
|---|---|
| ipconfig /displaydns | Inspects DNS records stored in the local Windows DNS resolver cache. |
| ipconfig /flushdns | Clears cached DNS resolution information. |
| ping | Tests hostname resolution and ICMP connectivity. |
| nslookup | Queries a DNS server directly to inspect DNS resolution information. |

In a production environment, nslookup can also be used to compare the DNS server's response with the resolution behavior observed through ping.

If nslookup returns the updated address while ping continues resolving the previous address, the discrepancy may indicate a client-side caching or other local name resolution issue.

This is an additional troubleshooting technique and was not performed during this specific implementation step.

#### Practical IT Support Applications

DNS cache troubleshooting is useful when investigating issues involving:

- Recently migrated servers.
- Changed internal server IP addresses.
- Internal websites resolving to outdated destinations.
- Applications attempting to connect to previous server addresses.
- Network resources becoming inaccessible after infrastructure changes.
- Workstations experiencing inconsistent hostname resolution.

This exercise demonstrates the importance of identifying the cause of a DNS issue before implementing corrective actions.

Rather than immediately clearing the cache, inspecting its contents first provides evidence that can help establish the root cause.

#### Expected Result

After clearing the Windows DNS resolver cache, the outdated fileserver record should no longer be available in the local cache.

A subsequent hostname resolution request should obtain the updated IPv4 address of 8.8.8.8 from the configured DNS server.

#### Implementation Result

Successfully identified an outdated DNS A record within the Windows DNS resolver cache.

Cleared the cached DNS information and verified that fileserver.corp.ajmarket.test resolved to the updated IPv4 address of 8.8.8.8.

The destination responded to all four ICMP echo requests with 0% packet loss.

This exercise demonstrated successful DNS cache inspection, root cause identification, corrective action, and resolution verification.

The temporary DNS A record modification will be restored to its original configuration in Step 8.

[Back to Top](#top)

---

### Step 6: Create a DNS CNAME Alias Record

#### Objective

Create a DNS Canonical Name (CNAME) record within the corp.ajmarket.test forward lookup zone to demonstrate how a DNS alias can reference another hostname.

Configure the search alias to reference www.google.com and demonstrate the difference between DNS A records and CNAME records.

#### Implementation

**1. Return to the domain controller.**

- Connected to AZ-DC01 using the Windows App on my MacBook.
- Accessed the Windows Server desktop.
- Opened DNS Manager.

**2. Navigate to the domain forward lookup zone.**

Within DNS Manager:

- Expanded the AZ-DC01 DNS server.
- Expanded Forward Lookup Zones.
- Located the corp.ajmarket.test forward lookup zone.

The navigation path was:

```text
DNS
└── AZ-DC01
    └── Forward Lookup Zones
        └── corp.ajmarket.test
```

**3. Initiate the creation of a CNAME record.**

- Right-clicked the corp.ajmarket.test forward lookup zone.
- Selected New Alias (CNAME).

![Creating a new DNS CNAME alias record](./15-DNS-Create-CNAME-Record.png)

*Figure 15 — Original implementation evidence showing the New Alias (CNAME) option within the domain forward lookup zone.*

**4. Configure the CNAME alias.**

Within the New Resource Record configuration dialog, entered the following settings:

| Configuration | Value |
|---|---|
| DNS Server | AZ-DC01 |
| Forward Lookup Zone | corp.ajmarket.test |
| Record Type | Alias (CNAME) |
| Alias Name | search |
| Fully Qualified Domain Name | search.corp.ajmarket.test |
| Target Hostname | www.google.com |

![Configuring the search DNS CNAME alias](./16-DNS-Search-CNAME-Record.png)

*Figure 16 — Original implementation evidence showing the alias name, fully qualified domain name, and target hostname entered in the CNAME configuration dialog.*

**5. Create the CNAME record.**

- Reviewed the alias name and target hostname.
- Selected OK to create the CNAME record.
- Returned to the corp.ajmarket.test forward lookup zone.

**6. Verify the record in DNS Manager.**

Located the newly created search Alias (CNAME) record and confirmed that its target hostname was www.google.com.

![Verifying the configured CNAME record in DNS Manager](./19-DNS-CNAME-Configuration.png)

*Figure 19 — Original implementation evidence showing the completed search CNAME record within the domain forward lookup zone.*

At this point in the implementation, the fileserver A record still pointed to the temporary IPv4 address of 8.8.8.8. This record will be restored to its original configuration in Step 8.

#### DNS Record Configuration Explanation

A CNAME record associates one DNS name with another DNS name rather than directly associating a hostname with an IP address.

When a client queries a CNAME alias, DNS resolution continues through the target hostname to obtain the corresponding address records.

In this exercise, the following relationship was configured:

```text
search.corp.ajmarket.test
          |
          | CNAME Record
          v
    www.google.com
          |
          | DNS Resolution
          v
  Associated IP Addresses
```

This configuration allows the internal search alias to resolve through the DNS records associated with www.google.com.

Unlike an A record, the CNAME record does not require a specific IPv4 address to be manually entered as its destination.

#### A Record vs. CNAME Record

| Feature | A Record | CNAME Record |
|---|---|---|
| Full Name | Address Record | Canonical Name Record |
| Maps To | IPv4 address | Another DNS name |
| Lab Record Name | fileserver | search |
| Configured Destination | 10.0.0.4 (original address) | www.google.com |
| Destination Type | IPv4 address | Hostname |
| Primary Purpose | Direct IPv4 address resolution | DNS alias resolution |
| Address Maintenance | Record must be updated if its assigned IP address changes | Alias can remain unchanged when the target hostname's IP address changes |

A CNAME record can simplify DNS administration by allowing multiple DNS names to reference a common target hostname.

If the target hostname's IP address changes, the CNAME record generally does not require modification as long as the target hostname remains valid.

#### DNS Alias Resolution Process

The expected DNS resolution process for the configured alias is illustrated below:

```text
AZ-CLIENT01
    |
    | DNS query for search
    v
AZ-DC01 DNS Server (10.0.0.4)
    |
    v
corp.ajmarket.test Forward Lookup Zone
    |
    v
search.corp.ajmarket.test
    |
    | CNAME Record
    v
www.google.com
    |
    | DNS Resolution
    v
Associated IPv4 and/or IPv6 Addresses
```

The DNS server resolves the internal alias and obtains the address information associated with the target hostname, using cached information or additional DNS resolution as necessary.

#### Practical IT Support Applications

CNAME records are commonly used in enterprise environments to provide recognizable aliases for network resources and services, including:

- Internal web applications.
- Company intranet services.
- Help desk and support portals.
- Application servers.
- Cloud-hosted services.
- Network resources undergoing infrastructure migrations.

For example, an organization could configure the following DNS aliases:

| Example Alias | Example Target |
|---|---|
| helpdesk.corp.ajmarket.test | support01.corp.ajmarket.test |
| intranet.corp.ajmarket.test | webserver01.corp.ajmarket.test |
| portal.corp.ajmarket.test | appserver01.corp.ajmarket.test |

These examples illustrate potential enterprise applications of CNAME records and were not additional records created during this lab.

#### DNS Aliases vs. Website Redirects

A DNS CNAME record is not an HTTP or HTTPS website redirect.

A CNAME record provides a DNS-level relationship between hostnames. It does not instruct a web browser to redirect to a different URL.

Successful DNS alias resolution also does not independently verify:

- Web application availability.
- HTTPS certificate compatibility.
- Web server hostname configuration.
- Application authentication.
- Access permissions.

Additional application-level testing would be required to verify these services.

The search alias was created specifically to demonstrate DNS alias resolution rather than to configure a functional website redirect.

#### Verification Summary

| Verification Item | Result |
|---|---|
| DNS Server | AZ-DC01 |
| Forward Lookup Zone | corp.ajmarket.test |
| Record Type | Alias (CNAME) |
| Alias Name | search |
| Fully Qualified Domain Name | search.corp.ajmarket.test |
| Target Hostname | www.google.com |
| Record Creation Dialog | Documented |
| Completed Record in DNS Manager | Verified |
| Client-Side DNS Resolution | Tested in Step 7 |

#### Expected Result

The corp.ajmarket.test forward lookup zone should contain a CNAME record associating search.corp.ajmarket.test with www.google.com.

The Windows 11 client should subsequently be able to resolve the search alias through the configured internal DNS server.

#### Implementation Result

Successfully created and verified the search CNAME record within the existing Active Directory domain forward lookup zone.

The original screenshots document the CNAME record creation procedure, configuration values, and completed record within DNS Manager.

Client-side DNS alias resolution and ICMP connectivity will be tested in Step 7 using ping and nslookup.

[Back to Top](#top)

---

### Step 7: Verify the DNS CNAME Alias

#### Objective

Verify that the Windows 11 client can successfully resolve the search CNAME alias configured within the corp.ajmarket.test forward lookup zone.

Use ping and nslookup to examine DNS alias resolution, identify the canonical hostname, and verify the associated network connectivity.

#### Implementation

**1. Return to the Windows 11 client workstation.**

- Connected to AZ-CLIENT01 using the Windows App on my MacBook.
- Accessed the Windows desktop.
- Opened the Windows PowerShell command-line environment.

**2. Test the DNS alias using ping.**

Executed the following command:

```powershell
ping search
```

The command successfully resolved the alias to:

```text
www.google.com [142.251.156.119]
```

The client transmitted four ICMP echo requests and received four successful replies.

![Testing the search CNAME alias using ping](./17-DNS-Search-CNAME-Ping.png)

*Figure 17 — Original implementation evidence showing successful DNS alias resolution and ICMP connectivity to the resolved destination.*

**3. Examine the ping results.**

| Verification Item | Result |
|---|---|
| Client Workstation | AZ-CLIENT01 |
| Hostname Tested | search |
| Canonical Hostname | www.google.com |
| Resolved IPv4 Address | 142.251.156.119 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Average Response Time | 6 ms |
| DNS Alias Resolution | Successful |
| ICMP Connectivity | Successful |

The successful ping demonstrated that the client could resolve the internal DNS alias and communicate with the resulting destination using ICMP.

**4. Verify the DNS alias using nslookup.**

Executed the following command:

```powershell
nslookup search
```

Unlike ping, nslookup directly queries a DNS server to examine DNS resolution information.

![Verifying the search CNAME alias using nslookup](./18-DNS-Search-CNAME-Nslookup.png)

*Figure 18 — Original implementation evidence showing the DNS server response, canonical hostname, associated IP addresses, and configured DNS alias.*

**5. Examine the DNS lookup results.**

The nslookup command returned the following information:

| Verification Item | Observed Result |
|---|---|
| DNS Server Name | az-dc01.internal.cloudapp.net |
| DNS Server Address | 10.0.0.4 |
| Queried Hostname | search |
| DNS Alias | search.corp.ajmarket.test |
| Canonical Hostname | www.google.com |
| IPv4 Addresses Returned | Yes |
| IPv6 Addresses Returned | Yes |
| DNS Lookup | Successful |

The lookup confirmed that search.corp.ajmarket.test was associated with www.google.com and that DNS resolution returned address information for the target hostname.

The DNS server name displayed by nslookup reflects the name associated with the DNS server's IP address in the Azure environment. The server address of 10.0.0.4 confirms that the query was directed to the configured internal DNS server.

#### Supplementary DNS Resolution Verification

After completing the original implementation, I performed an additional DNS lookup from AZ-CLIENT01 to verify that the search CNAME alias remained correctly configured.

Executed:

```powershell
nslookup search
```

![Supplementary verification of the search CNAME alias](./screenshots/25-DNS-CNAME-Resolution-Verification.png)

*Figure 25 — Supplementary verification confirming continued successful resolution of the search CNAME alias through the internal DNS server.*

The supplementary lookup confirmed:

- The client continued querying the DNS server at 10.0.0.4.
- The search.corp.ajmarket.test alias remained configured.
- The alias continued resolving through www.google.com.
- Both IPv4 and IPv6 address information was returned.
- The CNAME configuration remained functional after the original implementation.

No DNS configuration changes were required during this supplementary verification.

#### Technical Explanation

When the client attempts to resolve the unqualified hostname search, the configured DNS suffix allows the corresponding fully qualified domain name to be queried.

The internal DNS server identifies the CNAME record associated with search.corp.ajmarket.test and resolves the target hostname, www.google.com.

The resulting address information is returned to the client.

The IP addresses associated with www.google.com may change over time because public services can use multiple servers, distributed infrastructure, and dynamic DNS responses.

Therefore, successful verification does not require the same public IP address to be returned during every lookup.

The important verification criteria are that the alias continues referencing the intended canonical hostname and that valid address information is returned.

#### DNS Resolution Flow

```text
AZ-CLIENT01
    |
    | Query: search
    v
AZ-DC01 DNS Server (10.0.0.4)
    |
    v
search.corp.ajmarket.test
    |
    | CNAME Record
    v
www.google.com
    |
    | Address Resolution
    v
Associated IPv4 and IPv6 Addresses
```

#### Comparing Ping and Nslookup

| Feature | Ping | Nslookup |
|---|---|---|
| Primary Purpose | Test ICMP connectivity | Investigate DNS resolution |
| Hostname Resolution | Yes | Yes |
| Sends ICMP Echo Requests | Yes | No |
| Directly Queries a DNS Server | Not necessarily | Yes |
| May Use the Windows DNS Resolver Cache | Yes | No |
| Displays DNS Server Information | No | Yes |
| Displays DNS Alias Information | Limited | Yes |
| Verifies ICMP Connectivity | Yes | No |
| Verifies Application Availability | No | No |

Using both commands provides complementary troubleshooting information.

Ping demonstrates whether a hostname resolves and whether the resulting destination responds to ICMP echo requests.

Nslookup provides more detailed DNS information, including the responding DNS server, canonical hostname, alias information, and returned IP addresses.

#### IPv4 and IPv6 Resolution

The nslookup results returned both IPv4 and IPv6 address information associated with www.google.com.

| Record Type | Address Family | Address Length |
|---|---|---|
| A | IPv4 | 32 bits |
| AAAA | IPv6 | 128 bits |
| CNAME | DNS hostname alias | Not an IP address |

The presence of IPv6 addresses in the DNS response demonstrates successful resolution of IPv6 address information.

However, it does not independently establish that the client has functional IPv6 network connectivity.

The original ping test demonstrated successful IPv4 ICMP connectivity.

#### Practical IT Support Applications

When troubleshooting DNS aliases in an enterprise environment, an IT support technician can use nslookup to investigate whether:

- The client is querying the intended DNS server.
- The DNS alias exists.
- The alias references the correct canonical hostname.
- The canonical hostname resolves successfully.
- The returned IP addresses are consistent with the expected configuration.

If DNS resolution succeeds but an application remains inaccessible, further troubleshooting may be required to investigate:

- Network connectivity.
- Firewall configurations.
- Application availability.
- Service-specific ports.
- HTTPS certificate compatibility.
- Authentication and access permissions.

Successful DNS resolution represents one component of a complete network and application troubleshooting process.

#### Verification Summary

| Verification Item | Result |
|---|---|
| CNAME Record Created | Successful |
| Internal DNS Server Used | 10.0.0.4 |
| DNS Alias | search.corp.ajmarket.test |
| Canonical Hostname | www.google.com |
| Original Ping Verification | Successful |
| Original Nslookup Verification | Successful |
| IPv4 Address Resolution | Successful |
| IPv6 Address Resolution | Successful |
| IPv4 ICMP Connectivity | Successful |
| Supplementary DNS Verification | Successful |
| CNAME Configuration Remained Functional | Verified |

#### Expected Result

The search hostname should resolve through the configured CNAME record to www.google.com.

The nslookup command should identify the canonical hostname, associated DNS alias, and returned IP address information.

The ping command should demonstrate successful hostname resolution and ICMP connectivity if the destination permits ICMP traffic.

#### Implementation Result

Successfully verified the search CNAME alias using both ping and nslookup from the Windows 11 client workstation.

The original implementation demonstrated successful DNS alias resolution and IPv4 ICMP connectivity with 0% packet loss.

Supplementary verification confirmed that the CNAME alias remained functional and continued resolving through the configured internal DNS server.

This exercise demonstrated DNS alias administration, DNS query analysis, canonical hostname resolution, and the practical differences between DNS lookup utilities and network connectivity testing.

[Back to Top](#top)

---

### Step 8: Restore and Verify the Original DNS A Record

#### Objective

Restore the fileserver DNS A record to its original private IPv4 address of 10.0.0.4 after completing the DNS caching and troubleshooting exercises.

Verify that the Windows 11 client can successfully resolve the restored hostname and communicate with the intended internal network destination.

Confirm that the search CNAME record remains correctly configured.

#### Implementation

**1. Return to the domain controller.**

- Connected to AZ-DC01 using the Windows App on my MacBook.
- Accessed the Windows Server desktop.
- Opened DNS Manager.

**2. Locate the fileserver DNS A record.**

Within DNS Manager:

- Expanded the AZ-DC01 DNS server.
- Expanded Forward Lookup Zones.
- Selected the corp.ajmarket.test forward lookup zone.
- Located the existing fileserver Host (A) record.

**3. Restore the original IPv4 address.**

- Right-clicked the fileserver A record.
- Selected Properties.
- Changed the IPv4 address from 8.8.8.8 back to 10.0.0.4.
- Saved the updated DNS record.

| Configuration | Temporary Value | Restored Value |
|---|---|---|
| Record Name | fileserver | fileserver |
| Record Type | Host (A) | Host (A) |
| FQDN | fileserver.corp.ajmarket.test | fileserver.corp.ajmarket.test |
| IPv4 Address | 8.8.8.8 | 10.0.0.4 |

Restoring the original IPv4 address returned the fileserver hostname to its intended internal network destination.

**4. Verify the restored DNS record from the client workstation.**

Returned to AZ-CLIENT01 and executed the following command:

```powershell
nslookup fileserver
```

The DNS lookup confirmed that fileserver.corp.ajmarket.test once again resolved to 10.0.0.4.

#### Supplementary Verification

Additional verification screenshots were captured after the original implementation to document the restored DNS record, client connectivity, and final DNS configuration.

No DNS configuration changes were required during the supplementary verification process.

**1. Verify the restored DNS A record.**

On AZ-CLIENT01, executed:

```powershell
nslookup fileserver
```

![Verifying the restored fileserver DNS A record](./screenshots/23-DNS-Fileserver-A-Record-Verification.png)

*Figure 23 — Supplementary verification showing that the fileserver hostname resolves to its original private IPv4 address through the internal DNS server.*

The lookup returned the following information:

| Verification Item | Result |
|---|---|
| DNS Server Name | az-dc01.internal.cloudapp.net |
| DNS Server Address | 10.0.0.4 |
| Queried Hostname | fileserver |
| Resolved FQDN | fileserver.corp.ajmarket.test |
| Resolved IPv4 Address | 10.0.0.4 |
| DNS Resolution | Successful |

**2. Verify restored hostname resolution and ICMP connectivity.**

Executed the following command on AZ-CLIENT01:

```powershell
ping fileserver
```

The hostname successfully resolved to:

```text
fileserver.corp.ajmarket.test [10.0.0.4]
```

![Verifying restored fileserver hostname resolution and connectivity](./screenshots/24-DNS-Restored-Fileserver-Connectivity.png)

*Figure 24 — Supplementary verification showing successful hostname resolution and ICMP connectivity to the restored internal IPv4 address.*

The client transmitted four ICMP echo requests and received four successful replies.

| Verification Item | Result |
|---|---|
| Hostname Tested | fileserver |
| Resolved IPv4 Address | 10.0.0.4 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Minimum Response Time | 1 ms |
| Maximum Response Time | 8 ms |
| Average Response Time | 3 ms |
| Hostname Resolution | Successful |
| ICMP Connectivity | Successful |

**3. Verify the final DNS record configuration.**

Returned to AZ-DC01 and opened DNS Manager.

Navigated to:

```text
DNS
└── AZ-DC01
    └── Forward Lookup Zones
        └── corp.ajmarket.test
```

Reviewed the DNS records within the domain forward lookup zone.

![Final DNS record configuration in DNS Manager](./screenshots/26-DNS-Final-Record-Configuration.png)

*Figure 26 — Supplementary verification showing the final DNS record configuration, including the restored fileserver A record and the retained search CNAME record.*

The following relevant DNS records were verified:

| Record Name | Record Type | Configured Destination |
|---|---|---|
| az-dc01 | Host (A) | 10.0.0.4 |
| AZ-CLIENT01 | Host (A) | 10.0.0.5 |
| fileserver | Host (A) | 10.0.0.4 |
| search | Alias (CNAME) | www.google.com |

The final DNS configuration confirmed that the fileserver record had been restored while the search CNAME record remained correctly configured.

#### DNS Record Configuration Lifecycle

The fileserver A record underwent three configuration states throughout the implementation.

| Implementation Phase | DNS Record Address | Purpose |
|---|---|---|
| Initial Record Creation | 10.0.0.4 | Establish internal hostname resolution. |
| Temporary Record Modification | 8.8.8.8 | Demonstrate DNS caching and troubleshooting behavior. |
| Final Record Restoration | 10.0.0.4 | Restore the intended internal DNS configuration. |

The complete configuration lifecycle is illustrated below:

```text
Initial DNS Resolution Failure
              |
              v
Create fileserver A Record
          10.0.0.4
              |
              v
Verify Successful Resolution
              |
              v
Temporarily Modify A Record
           8.8.8.8
              |
              v
Identify Outdated DNS Cache Entry
              |
              v
Flush DNS Resolver Cache
              |
              v
Verify Updated DNS Resolution
              |
              v
Restore Original A Record
          10.0.0.4
              |
              v
Verify DNS Resolution and Connectivity
              |
              v
Confirm Final DNS Configuration
```

#### Technical Explanation

Restoring the original DNS record ensures that the fileserver hostname resolves to its intended internal network destination rather than the temporary external IPv4 address used during troubleshooting.

However, restoring a DNS record on the server does not automatically remove previously cached DNS information from every client workstation.

If a workstation continues resolving the hostname to the temporary IPv4 address, an administrator can investigate the discrepancy using:

```powershell
nslookup fileserver
ipconfig /displaydns
```

If outdated client-side DNS information is identified, the administrator can clear the DNS resolver cache using:

```powershell
ipconfig /flushdns
```

The administrator can then retest hostname resolution and ICMP connectivity:

```powershell
ping fileserver
```

These commands illustrate an additional troubleshooting procedure that could be used if outdated DNS information persisted after restoration.

During the supplementary verification, the client successfully resolved fileserver to 10.0.0.4 without requiring additional corrective actions.

#### Change Management and Configuration Restoration

Temporary configuration changes should be documented, monitored, and reversed when they are no longer required.

In enterprise IT environments, configuration restoration and post-change verification help reduce the risk of unintended service disruptions.

This exercise demonstrates several fundamental change management practices:

- Establishing the original configuration.
- Documenting the intended temporary modification.
- Testing the effects of the configuration change.
- Identifying and resolving unexpected client behavior.
- Restoring the original configuration.
- Performing post-restoration verification.
- Confirming that other relevant DNS records remain correctly configured.
- Documenting the final operational state.

Although this project was performed in a controlled lab environment, these practices are applicable to enterprise IT support and system administration responsibilities.

#### Final Verification Summary

| Verification Item | Result |
|---|---|
| Original DNS A Record Restored | Successful |
| Restored IPv4 Address | 10.0.0.4 |
| Configured Client DNS Server | 10.0.0.4 |
| Fileserver Nslookup Verification | Successful |
| Fileserver Ping Verification | Successful |
| ICMP Packet Loss | 0% |
| Search CNAME Record Retained | Verified |
| Final DNS Manager Configuration | Verified |
| Temporary DNS Modification Reversed | Successful |
| Supplementary Verification | Completed |

#### Documentation Note

Screenshots of the original A record restoration procedure were not captured during the initial implementation.

Supplementary verification screenshots were subsequently collected to demonstrate the restored DNS record, successful client-side hostname resolution, ICMP connectivity, and final DNS configuration.

These screenshots verify the completed configuration rather than recreate the original restoration procedure.

The existing DNS records were not modified during supplementary verification.

#### Expected Result

The fileserver hostname should resolve to its original private IPv4 address of 10.0.0.4.

The Windows 11 client should successfully resolve the hostname through the internal DNS server and receive ICMP replies from the restored destination.

The search CNAME record should remain configured to reference www.google.com.

#### Implementation Result

Successfully restored the fileserver DNS A record to its original IPv4 address of 10.0.0.4 after completing the DNS caching and troubleshooting exercises.

Supplementary verification confirmed successful DNS resolution, ICMP connectivity with 0% packet loss, and the intended final DNS record configuration.

The search CNAME record remained correctly configured.

This completed the DNS configuration and troubleshooting implementation while returning the fileserver record to its intended internal network configuration.

Successful ICMP connectivity verified network reachability but did not independently establish SMB file-sharing availability or access permissions. File-sharing services and permissions are addressed in Stage 5.

[Back to Top](#top)

---

## 5. Final Results

### Project Summary

Successfully configured, administered, and troubleshot Domain Name System (DNS) services within the A&J Market Active Directory environment hosted in Microsoft Azure.

Using Windows Server 2025 Datacenter and a domain-joined Windows 11 Pro workstation, I created DNS resource records, investigated hostname resolution failures, examined client-side DNS caching behavior, implemented corrective actions, and verified the final DNS configuration.

The project demonstrated practical DNS administration and troubleshooting skills applicable to enterprise IT support, network administration, and Windows system administration.

### Completed Project Objectives

- [x] Verify the domain controller's network and DNS configuration.
- [x] Verify the client workstation's network and DNS configuration.
- [x] Establish an initial DNS resolution failure.
- [x] Create a DNS Host (A) record.
- [x] Verify successful hostname resolution.
- [x] Verify ICMP connectivity to the resolved destination.
- [x] Temporarily modify an existing DNS A record.
- [x] Identify outdated client-side DNS resolution information.
- [x] Inspect DNS cache entries and remaining TTL values.
- [x] Clear the Windows DNS resolver cache.
- [x] Verify updated hostname resolution.
- [x] Create a DNS Canonical Name (CNAME) record.
- [x] Verify DNS alias resolution using ping.
- [x] Verify DNS alias resolution using nslookup.
- [x] Restore the original DNS A record.
- [x] Verify restored hostname resolution and ICMP connectivity.
- [x] Verify the final DNS record configuration.
- [x] Document implementation and verification evidence.

### Final DNS Configuration

#### Infrastructure Configuration

| Component | Final Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Active Directory Domain | corp.ajmarket.test |
| Domain Controller | AZ-DC01 |
| Domain Controller IPv4 Address | 10.0.0.4 |
| Client Workstation | AZ-CLIENT01 |
| Client IPv4 Address | 10.0.0.5 |
| Configured Client DNS Server | 10.0.0.4 |
| DNS Forward Lookup Zone | corp.ajmarket.test |

#### Verified DNS Resource Records

| Record Name | Record Type | Fully Qualified Domain Name | Destination |
|---|---|---|---|
| az-dc01 | A | az-dc01.corp.ajmarket.test | 10.0.0.4 |
| AZ-CLIENT01 | A | AZ-CLIENT01.corp.ajmarket.test | 10.0.0.5 |
| fileserver | A | fileserver.corp.ajmarket.test | 10.0.0.4 |
| search | CNAME | search.corp.ajmarket.test | www.google.com |

The fileserver A record was restored to its intended private IPv4 address following the temporary DNS caching exercise.

The search CNAME record remained configured and functional.

### Implementation Verification Summary

| Implementation Task | Verification Method | Result |
|---|---|---|
| Domain Controller Network Configuration | ipconfig /all | Verified |
| Client Network Configuration | ipconfig /all | Verified |
| Domain Controller Name Resolution | nslookup | Successful |
| Initial Hostname Resolution Failure | ping fileserver | Expected failure |
| DNS A Record Creation | DNS Manager | Successful |
| Initial A Record Resolution | ping fileserver | Successful |
| Temporary A Record Modification | DNS Manager | Successful |
| Outdated DNS Cache Identification | ipconfig /displaydns | Confirmed |
| DNS Resolver Cache Flush | ipconfig /flushdns | Successful |
| Updated A Record Resolution | ping fileserver | Successful |
| DNS CNAME Record Creation | DNS Manager | Successful |
| CNAME Resolution and ICMP Connectivity | ping search | Successful |
| CNAME DNS Lookup | nslookup search | Successful |
| Original A Record Restoration | DNS Manager | Successful |
| Restored A Record Resolution | nslookup fileserver | Successful |
| Restored ICMP Connectivity | ping fileserver | Successful |
| Continued CNAME Resolution | Supplementary nslookup | Successful |
| Final DNS Record Configuration | DNS Manager | Verified |

### DNS Troubleshooting Case Summary

| Troubleshooting Component | Result |
|---|---|
| Issue | Client continued resolving a hostname to its previous IPv4 address after a DNS record modification. |
| Affected Workstation | AZ-CLIENT01 |
| Affected DNS Record | fileserver.corp.ajmarket.test |
| Previous IPv4 Address | 10.0.0.4 |
| Temporary Updated IPv4 Address | 8.8.8.8 |
| Diagnostic Command | ipconfig /displaydns |
| Root Cause | Outdated DNS information stored in the local Windows DNS resolver cache. |
| Corrective Action | ipconfig /flushdns |
| Resolution Verification | ping fileserver |
| Troubleshooting Result | Successfully resolved the hostname to the updated IPv4 address. |
| Configuration Restoration | Returned the A record to 10.0.0.4. |
| Final Verification | Successful DNS resolution and ICMP connectivity. |

### Project Accomplishments

| Accomplishment | Quantity or Result |
|---|---|
| Virtual Machines Used | 2 |
| DNS Server Administered | 1 |
| Active Directory Domain | 1 |
| Forward Lookup Zone Used | 1 |
| DNS A Records Created | 1 |
| DNS CNAME Records Created | 1 |
| Temporary A Record Modifications | 1 |
| A Record Restorations | 1 |
| Implementation Steps Completed | 8 |
| Original Implementation Screenshots | 19 |
| Supplementary Verification Screenshots | 7 |
| Total Screenshots Documented | 26 |
| Final Fileserver Ping Packet Loss | 0% |
| Final DNS Configuration | Verified |

### Technical Skills Demonstrated

#### DNS Administration

- Windows Server DNS administration.
- DNS Manager navigation and configuration.
- Forward lookup zone administration.
- DNS Host (A) record creation and modification.
- DNS Canonical Name (CNAME) record creation.
- Fully qualified domain name configuration.
- DNS record restoration and verification.
- Internal hostname and alias resolution.

#### Network Troubleshooting

- Baseline connectivity testing.
- Hostname resolution troubleshooting.
- IPv4 address verification.
- ICMP connectivity testing.
- DNS resolver cache inspection.
- Identification of outdated DNS cache entries.
- DNS cache flushing.
- Time to Live (TTL) analysis.
- DNS query and response analysis.
- Root cause identification.
- Post-resolution verification.

#### Windows System Administration

- Windows Server 2025 administration.
- Windows 11 client administration.
- Active Directory-integrated infrastructure administration.
- Windows PowerShell command execution.
- Windows network configuration verification.
- Remote Desktop administration.
- Azure virtual machine administration.

#### IT Support and Operational Practices

- Structured troubleshooting methodology.
- Technical problem identification.
- Root cause analysis.
- Corrective action implementation.
- Configuration change documentation.
- Temporary configuration restoration.
- Post-change verification.
- Technical documentation and screenshot evidence collection.

### Key Takeaways

#### 1. DNS Is Essential to Active Directory

Active Directory depends on DNS for locating domain controllers and other domain services.

Correct DNS server configuration is important for domain authentication, resource discovery, and internal network communication.

#### 2. DNS Record Types Serve Different Purposes

A records associate hostnames with IPv4 addresses, while CNAME records associate DNS aliases with other DNS names.

Selecting the appropriate DNS record type depends on the intended configuration and resource requirements.

#### 3. DNS Server Changes Are Not Always Immediately Reflected on Clients

Client workstations may retain previously resolved DNS information until the associated cache entry expires or is removed.

An updated DNS server record does not automatically invalidate previously cached information on every workstation.

#### 4. DNS Cache Inspection Supports Root Cause Analysis

Inspecting the DNS resolver cache before clearing it provides valuable evidence when investigating outdated hostname resolution.

The ipconfig /displaydns command helped identify the discrepancy between the current DNS server record and the cached client-side record.

#### 5. Troubleshooting Commands Provide Different Information

The ping command tests hostname resolution and ICMP connectivity, while nslookup directly queries a DNS server to examine DNS resolution information.

Using multiple troubleshooting tools provides a more complete understanding of network behavior.

#### 6. Successful DNS Resolution Does Not Guarantee Application Availability

Successful DNS resolution confirms that a hostname can be translated into address information.

Successful ICMP connectivity confirms that the resolved destination responds to ICMP echo requests.

Neither result independently verifies application availability, file-sharing services, authentication, or access permissions.

#### 7. Configuration Restoration Is an Important Administrative Practice

Temporary configuration changes should be reversed when they are no longer required.

Post-restoration verification helps ensure that the intended configuration has been successfully restored and that relevant services continue functioning as expected.

### Documentation Limitations and Future Improvements

#### Documentation Limitations

The project includes 19 original implementation screenshots and seven supplementary verification screenshots.

The original screenshots document the DNS record creation procedures, configuration changes, client-side DNS caching behavior, and troubleshooting results.

Screenshots of the original fileserver A record restoration procedure were not captured during the initial implementation.

Supplementary verification screenshots were subsequently collected to confirm the restored DNS record, successful hostname resolution, ICMP connectivity, and final DNS configuration.

The supplementary screenshots verify the completed configuration rather than recreate the original restoration procedure.

The DNS records were not modified during supplementary verification.

Although successful DNS resolution and ICMP connectivity were demonstrated, application-level connectivity, SMB file-sharing availability, and IPv6 network connectivity were not independently verified during this stage.

#### Future Improvements

Potential future enhancements to the A&J Market DNS environment include:

- Configuring reverse lookup zones and PTR records.
- Testing DNS reverse lookup functionality.
- Investigating DNS SRV records used by Active Directory.
- Configuring and testing DNS forwarders.
- Investigating DNS record TTL configuration and expiration behavior.
- Comparing DNS server responses with client-side cached resolution information before clearing the cache.
- Using PowerShell DNS administration cmdlets to automate record management.
- Using Resolve-DnsName for additional DNS troubleshooting.
- Investigating DNS event logs and diagnostic logging.
- Testing DNS redundancy using an additional DNS server.
- Investigating DNS replication in a multi-domain-controller environment.
- Documenting DNS-related support incidents through a help desk ticketing system.

These enhancements represent potential future lab exercises and were not implemented during this stage.

### Project Conclusion

Stage 4 successfully demonstrated the configuration, administration, and troubleshooting of DNS services within a simulated enterprise Active Directory environment.

Through the creation and modification of DNS A records, configuration of a CNAME alias, inspection of the Windows DNS resolver cache, and verification of hostname resolution, I developed practical experience with fundamental DNS administration and network troubleshooting procedures.

The project reinforced the importance of identifying the root cause of technical issues, selecting appropriate troubleshooting tools, implementing corrective actions, and verifying the results.

Restoring the original fileserver DNS record and confirming the final DNS configuration also demonstrated responsible configuration management and post-change verification practices.

The knowledge and skills developed throughout this stage provide a foundation for supporting enterprise Windows environments, troubleshooting network resource accessibility, and administering internal infrastructure services.

### Next Stage

With the DNS configuration and troubleshooting exercises completed, the next stage focuses on configuring network file shares and managing access permissions within the A&J Market Active Directory environment.

[Continue to Stage 5 — Network File Shares and Permissions](../Stage%205%20-%20Network%20File%20Shares%20and%20Permissions/README.md)

[Back to Top](#top)

---

