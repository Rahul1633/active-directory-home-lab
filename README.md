# Active Directory Home Lab (Windows Server 2019 + Windows 10)

> A from-scratch build of a small Windows domain in VirtualBox: one Windows Server 2019 Domain Controller running Active Directory, DNS, DHCP and NAT, plus a Windows 10 client joined to the domain. The domain controller hands out IP addresses, resolves names, routes the client to the internet, and authenticates ~1,000 bulk-created user accounts. This is a miniature version of the environment almost every corporate helpdesk and SOC works inside every day.

![Windows Server 2019](https://img.shields.io/badge/Windows_Server-2019-0078D6)
![Windows 10](https://img.shields.io/badge/Windows-10-0078D6)
![VirtualBox](https://img.shields.io/badge/Oracle-VirtualBox-183A61)
![Active Directory](https://img.shields.io/badge/Active_Directory-DS-1F6FEB)
![PowerShell](https://img.shields.io/badge/PowerShell-script-5391FE)
![DHCP](https://img.shields.io/badge/Role-DHCP-444444)
![DNS](https://img.shields.io/badge/Role-DNS-444444)
![RRAS](https://img.shields.io/badge/Role-RRAS_NAT-444444)

---

## Skills and tools

**Tools:** Oracle VirtualBox, Windows Server 2019, Windows 10, Server Manager, Active Directory Users and Computers (ADUC), PowerShell.

**Skills demonstrated:**
- Building and networking virtual machines from ISO
- Installing and promoting a Domain Controller (Active Directory Domain Services)
- Creating and managing a forest, domain, Organizational Units and user accounts
- DHCP server setup (scope, lease range, scope options)
- DNS fundamentals in a domain (DC as authoritative resolver)
- Routing a private network to the internet with RRAS / NAT
- Bulk user provisioning with a PowerShell script
- Joining a client workstation to a domain and authenticating as a domain user
- Network troubleshooting and root cause analysis (ipconfig, ping, PowerShell DHCP cmdlets)

---

## Architecture

```mermaid
flowchart TD
    NET((Internet))

    subgraph DC["Domain Controller - Windows Server 2019"]
        direction TB
        A["NIC 1: NAT adapter - outbound internet"]
        C["Roles: AD DS + DNS + DHCP + RRAS NAT"]
        B["NIC 2: Internal adapter - static 172.16.0.1"]
    end

    CL["Client - Windows 10<br/>DHCP address 172.16.0.100-200<br/>Gateway and DNS: 172.16.0.1"]

    NET --> A
    A --> C
    C --> B
    B -->|"Internal Network 172.16.0.0/24"| CL
    CL -->|"authenticates against"| DC
```

The Domain Controller has **two network cards**. NIC 1 faces the internet (VirtualBox NAT). NIC 2 sits on a private **Internal Network** with a fixed address of `172.16.0.1`, and on that NIC the DC provides every core service: it authenticates logons (AD DS), resolves names (DNS), leases addresses (DHCP), and forwards the client's traffic out to the internet (RRAS NAT). The Windows 10 client has a single NIC on the same Internal Network and knows nothing but what the DC tells it.

---

## Objectives

1. Stand up a Windows Server 2019 Domain Controller from scratch.
2. Create a new Active Directory forest and domain.
3. Create a dedicated domain administrator account (separate from the built-in Administrator).
4. Provide DHCP, DNS and NAT from the Domain Controller so the client needs zero manual configuration.
5. Bulk-create ~1,000 user accounts with PowerShell.
6. Join a Windows 10 client to the domain and log in as a domain user with working internet access.

---

## Build walkthrough

> Addresses and names used in this build: Internal Network `172.16.0.0/24`, Domain Controller `172.16.0.1`, DHCP pool `172.16.0.100 - 172.16.0.200`, domain `mydomain.com`, admin account `rahul` (Rahul Goud).

### 1. Plan the lab

Decide the topology before touching VirtualBox: one DC with two NICs (NAT + Internal), one client on the Internal Network, and the DC owning DHCP/DNS/NAT. Downloads needed: Oracle VirtualBox, a Windows Server 2019 evaluation ISO, and a Windows 10 ISO.

![Lab design, credit Josh Madakor](images/01-lab-diagram.png)

### 2. Create the virtual machines

In VirtualBox, create two VMs: `DC` (Windows Server 2019, ~2 vCPU / 2 GB RAM) and `CLIENT` (Windows 10). Install the operating systems from the ISOs. Server 2019 can be installed as the Desktop Experience edition so you get a GUI.

![VirtualBox VM list](images/02-vm-list.png)

### 3. Attach two network adapters to the DC

With the DC powered off, open its network settings. Set **Adapter 1 = NAT** (this is the DC's path to the internet) and **Adapter 2 = Internal Network** (named `intnet`). This second adapter is the private LAN the client will share.

![DC network adapters](images/03-dc-network-adapters.png)

### 4. Give the DC a static internal IP

Boot the DC. On the Internal Network adapter, set a static address: IP `172.16.0.1`, subnet mask `255.255.255.0`, and **DNS server `127.0.0.1`** (the DC resolves names for itself and later becomes the DNS server for the whole domain). Leave the default gateway blank on this NIC — internet comes through the NAT adapter.

![DC static IP](images/04-dc-static-ip.png)

### 5. Install the Active Directory Domain Services role

In Server Manager, choose **Add Roles and Features** and install **Active Directory Domain Services**. This installs the binaries but does not yet make the server a Domain Controller.

![AD DS install](images/05-adds-install.png)

### 6. Promote the server to a Domain Controller

After the role installs, click the notification flag and choose **Promote this server to a domain controller**. Select **Add a new forest** and enter the root domain name `mydomain.com`. Set a Directory Services Restore Mode (DSRM) password and complete the wizard; the server reboots. (A DNS delegation warning during promotion is expected in a lab and can be ignored.)

After reboot, open **Active Directory Users and Computers** and confirm your new domain appears at the top of the tree, alongside the `_USERS` and `Admins` Organizational Units.

![ADUC showing domain](images/07-aduc-domain.png)

### 7. Create a domain admin account in its own OU

In ADUC, create an Organizational Unit named `Admins`. Inside it, create a dedicated admin account (here: `rahul`, display name Rahul Goud) and add it to the **Domain Admins** group. This separates day-to-day admin identity from the built-in Administrator — a basic good practice that mirrors how real environments are run.

![Admin account in the Admins OU](images/08-admin-ou-user.png)

### 8. Set up routing (NAT) so the internal network reaches the internet

Install the **Remote Access** role and configure **Routing and Remote Access** for **NAT**. Choose the NAT adapter (NIC 1) as the public interface. This lets the DC share its internet connection with everything on `172.16.0.0/24`.

![RRAS NAT configured](images/09-ras-nat.png)

### 9. Install and configure DHCP

Install the **DHCP Server** role, then create a new scope covering `172.16.0.100 - 172.16.0.200`, with scope options set so clients receive everything automatically: **Router / default gateway `172.16.0.1`** (option 003) and **DNS server `172.16.0.1`** (option 006). Authorize and activate the scope. Pointing DHCP's DNS option at the DC is what later lets clients find and join the domain.

![DHCP scope](images/10-dhcp-scope.png)

> Note: this screenshot still shows the scope on the mistyped subnet `172.160.0.0` — the exact fault worked through in the Troubleshooting section below. The client only began leasing addresses once the scope was recreated on the correct `172.16.0.0` subnet.

### 10. Bulk-create users with PowerShell

Download the user-creation PowerShell script and `names.txt` from the tutorial author's GitHub (see Credits), place them in `scripts/`, and run the script from an elevated PowerShell on the DC. It reads the name list and creates an account for each one inside a `_USERS` OU.

![PowerShell user-creation script](images/12-ps-script-run.png)

Refresh ADUC and open the `_USERS` OU to see the accounts populated.

![ADUC _USERS OU populated](images/13-aduc-users.png)

> To get the exact number of accounts created, run `(Get-ADUser -Filter * -SearchBase "OU=_USERS,DC=mydomain,DC=com").Count` on the DC and record it in Results.

### 11. Confirm the client pulls a DHCP lease

Boot the Windows 10 client (its single adapter on the same Internal Network, `intnet`). Open a command prompt and run `ipconfig /all`. It should show an address in the `172.16.0.100 - 172.16.0.200` range with gateway and DNS of `172.16.0.1` and the connection-specific DNS suffix `mydomain.com`. This single screenshot proves DHCP, DNS hand-off and the internal network are all working.

![Client ipconfig](images/14-client-ipconfig.png)

### 12. Join the client to the domain

On the client, go to **System > Rename this PC (advanced) > Change**, select **Domain**, and enter `mydomain.com`. Authenticate with your admin account when prompted. You should get a "Welcome to the mydomain.com domain" message, then reboot.

![Domain join confirmation](images/15-domain-join.png)

Back on the DC in ADUC, the client's computer object now appears under the Computers container, confirming the join.

![ADUC computer object](images/16-aduc-computer-object.png)

### 13. Log in as a domain user

At the client login screen, switch to **Other user** and log in with a domain account in the form `mydomain\username` (here: `mydomain\rahul`). Running `whoami` after login returns `mydomain\rahul`, confirming Active Directory authenticated the account across the network. You can also log in as one of the bulk-created `_USERS` accounts to test a standard, non-admin user.

![whoami shows the domain account](images/17-domain-login.png)

### 14. Verify internet through NAT

From the domain-user session, ping an external host. Working connectivity confirms the client is routing out through the DC's NAT.

![Client internet via NAT](images/18-client-internet.png)

---

## Results / what I verified

- [x] Domain `mydomain.com` created and visible in ADUC, with `_USERS` and `Admins` OUs
- [x] Dedicated admin account `rahul` (Rahul Goud) created in the `Admins` OU
- [x] AD DS and Remote Access (RRAS) roles installed and healthy in Server Manager
- [x] DHCP scope active on `172.16.0.0/24`; client leased `172.16.0.100` *(after correcting a scope-subnet typo — see Troubleshooting)*
- [x] Bulk user accounts created in `_USERS` via PowerShell *(run the count command above and fill in the exact number)*
- [x] Windows 10 client (`CLIENT`) joined to `mydomain.com` — computer object visible in ADUC
- [x] Logged in on the client as `mydomain\rahul` (confirmed with `whoami`)
- [x] Client reaches the internet through the DC's NAT (`ping www.google.com` succeeded, ~9-25 ms)

The client's `ipconfig` confirmed the whole chain in one shot: address `172.16.0.100`, mask `255.255.255.0`, gateway `172.16.0.1`, connection-specific DNS suffix `mydomain.com` — proof that DHCP, the gateway/DNS scope options, and name resolution were all delivered by the Domain Controller.

---

## Troubleshooting: client not receiving a DHCP address

This was the one real fault I hit, and it is a good example of isolating a problem one layer at a time.

### Problem

The Windows 10 client could not get an IP address from the DHCP server on the DC. `ipconfig` showed an APIPA address (`169.254.217.34`) with no default gateway, and `ipconfig /renew` timed out because it could not contact the DHCP server.

![Client showing a 169.254 APIPA address and DHCP timeout](images/ts-01-client-dhcp-error.png)

### Investigation

**1. Checked the virtual network.** The client and the DC's second adapter were both on the same VirtualBox Internal Network, `intnet`.

![DC network adapters](images/ts-02-dc-network-adapters.png)
![Client network adapter](images/ts-03-client-network-adapter.png)

**2. Checked the DC's IP configuration.** The internal NIC had the correct static address, `172.16.0.1/24`.

![ipconfig on the DC](images/ts-04-dc-ipconfig.png)

**3. Checked the DHCP service with PowerShell.**

```powershell
Get-Service DHCPServer
Get-DhcpServerInDC
Get-DhcpServerv4Scope
Get-DhcpServerv4Binding
```

The service was running, the server was authorized, and it was bound to the internal NIC. The scope output showed the fault: the range started with `172.160`, not `172.16`.

![PowerShell output showing the wrong DHCP scope subnet](images/ts-05-dhcp-scope-typo.png)

### Root cause

A typo in the DHCP scope put it on a different subnet (`172.160.0.0`) from the DC's internal interface (`172.16.0.0`), so the server had no scope matching the network the client was on and could not lease it an address.

| Setting | Incorrect | Correct |
|---|---|---|
| Scope ID | `172.160.0.0` | `172.16.0.0` |
| Start range | `172.160.0.100` | `172.16.0.100` |
| End range | `172.160.0.200` | `172.16.0.200` |

### Fix

Removed the incorrect scope, recreated it on the right subnet, and restarted the service:

```powershell
Remove-DhcpServerv4Scope -ScopeId 172.160.0.0 -Force
Add-DhcpServerv4Scope -Name "172.16.0.100-200" -StartRange 172.16.0.100 -EndRange 172.16.0.200 -SubnetMask 255.255.255.0 -State Active
Set-DhcpServerv4OptionValue -ScopeId 172.16.0.0 -Router 172.16.0.1 -DnsServer 172.16.0.1 -DnsDomain mydomain.com
Restart-Service DHCPServer
```

`ipconfig /renew` on the client then pulled an address from the correct range (`172.16.0.100`).

### What I learned

- A `169.254.x.x` address means the client got no usable DHCP response.
- Checking one layer at a time (virtual network, IP configuration, DHCP service, scope) isolates the fault quickly.
- A scope can be active and still not work if its subnet does not match the server's interface.

**Skills shown:** DHCP, TCP/IP troubleshooting, PowerShell, Windows Server administration, root cause analysis.

### Other gotchas when rebuilding

- **Client has an IP but no internet** — RRAS NAT not configured, or scope options 003 (router) / 006 (DNS) not pointing at `172.16.0.1`.
- **Client cannot find the domain when joining** — the client's DNS is not the DC; confirm `172.16.0.1` as DNS via `ipconfig /all`.
- **DNS delegation warning during DC promotion** — expected in an isolated lab; safe to continue.

---

## What I learned and how it applies to a real job

This lab is the on-ramp to a helpdesk or SOC role because it is the environment those jobs live in:

- **Account and identity management** — creating OUs, users and admin groups in ADUC is the single most common Tier 1 helpdesk task (onboarding, offboarding, password resets, group membership).
- **DHCP / DNS / "no internet" troubleshooting** — walking a lease from request to gateway to DNS is exactly the fault-finding a helpdesk does daily. The DHCP scope fault above is a real example of that process.
- **Domain authentication** — understanding how a client authenticates against a DC is the foundation for reading logon events in a SOC. Every `mydomain\user` login here is the same event (Windows Event ID 4624 success / 4625 failure) that a SOC analyst reviews for brute-force and lateral-movement detection.
- **Least-privilege thinking** — using a separate admin account instead of the built-in Administrator is a habit real environments enforce.

---

## Next steps / future improvements

- Apply **Group Policy** (password policy, login banner, mapped drives) to see centralized management in action.
- Forward Windows event logs to a **SIEM** (Splunk, Microsoft Sentinel or Wazuh) and build a simple failed-logon detection — turns this from a helpdesk lab into a SOC lab.
- Simulate real **helpdesk tickets** (locked account, expired password, user cannot reach a share) and document the fix for each.
- Add a **second Domain Controller** for redundancy and to practise replication.

---

## Repository structure

```
active-directory-home-lab/
├── README.md
├── images/          # screenshots referenced above (build 01-18, troubleshooting ts-01 to ts-05)
├── scripts/         # bulk user PowerShell script + names.txt
└── docs/            # optional: longer notes, GPO configs, SIEM setup
```

## Credits

Build based on Josh Madakor's "Basic Home Lab Running Active Directory" ([YouTube](https://youtu.be/MHsI8hJmggI)). The PowerShell user-generation script and name list are from the tutorial author's public GitHub repository.
