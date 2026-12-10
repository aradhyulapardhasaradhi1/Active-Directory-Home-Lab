# Active-Directory-Home-Lab
# Active Directory Home Lab: Windows Server 2025 & Windows 11

A hands-on Active Directory lab built on **VMware Workstation Pro**. It covers installing AD DS, creating a domain, designing an OU structure, creating users and groups, and joining a Windows 11 client to the domain.

---

## Table of Contents

1. [Lab Overview](#lab-overview)
2. [Environment](#environment)
3. [Network Configuration](#network-configuration)
4. [Implementation Steps](#implementation-steps)
5. [Active Directory Structure](#active-directory-structure)
6. [Verification](#verification)
7. [Screenshots](#screenshots)
8. [Skills Demonstrated](#skills-demonstrated)
9. [Future Improvements](#future-improvements)

---

## Lab Overview

| Item | Details |
|------|---------|
| Hypervisor | VMware Workstation Pro |
| Domain Controller | Windows Server 2025 |
| Client | Windows 11 Enterprise |
| Domain Name | `Pardhu.com` |
| Main OU | `DC01-Practice` |
| Additional VM | RHEL (Red Hat Enterprise Linux) for separate Linux practice |

**Goal:** Build a small enterprise-style network to practise core system administration and L1/L2 helpdesk tasks: domain setup, user and group management, and domain-joined client troubleshooting.

---

## Environment

| VM | OS | Role |
|----|----|------|
| DC01 | Windows Server 2025 | Domain Controller, DNS |
| Client | Windows 11 Enterprise | Domain-joined workstation |
| RHEL | Red Hat Enterprise Linux | Linux practice (not part of the domain) |

---

## Network Configuration

### Domain Controller (Windows Server 2025)

| Setting | Value |
|---------|-------|
| IP assignment | Manual (static) |
| IPv4 address | `192.168.164.131` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.164.2` |
| Preferred DNS | `127.0.0.1` (itself) |
| Adapter | Intel(R) 82574L Gigabit Network Connection |

### Client (Windows 11 Enterprise)

| Setting | Value |
|---------|-------|
| Preferred DNS | `192.168.164.131` (the Domain Controller) |

> **Why this matters:** Domain-joined clients find the domain controller through DNS SRV records. If the client's DNS does not point to the DC, the domain join fails.

---

## Implementation Steps

### 1. Install VMware Workstation Pro and create the VMs
- Installed VMware Workstation Pro.
- Created virtual machines for Windows Server 2025 and Windows 11 Enterprise.

### 2. Configure a static IP on the server
- Opened **Settings → Network & internet → Ethernet → IP assignment → Edit**.
- Set a manual IPv4 address, mask, gateway and DNS (see the table above).

### 3. Install Active Directory Domain Services (AD DS)
- Opened **Server Manager → Add Roles and Features**.
- Selected **Active Directory Domain Services** and installed the role.

### 4. Promote the server to a Domain Controller
- Chose **Add a new forest**.
- Root domain name: `Pardhu.com`.
- Installed DNS alongside AD DS and set the DSRM password.
- Restarted the server after promotion.

### 5. Create the OU structure
In **Active Directory Users and Computers**:
- Created the parent OU `DC01-Practice`.
- Created three child OUs inside it: `Computers`, `Groups` and `Users`.

### 6. Create users and groups
- Created users in the `Users` OU and set the **Description** field to the department.
- Created security and distribution groups in the `Groups` OU.

### 7. Join Windows 11 to the domain
- Set the client's preferred DNS to the server IP (`192.168.164.131`).
- Opened **Settings → Accounts → Access work or school → Connect → Join this device to a local Active Directory domain**.
- Entered `Pardhu.com` and signed in with domain admin credentials.
- Restarted the client.
- The computer account then appeared in AD under the `Computers` OU.

---

## Active Directory Structure

```
Pardhu.com
├── Builtin
├── Computers
├── DC01-Practice
│   ├── Computers
│   ├── Groups
│   └── Users
├── Domain Controllers
├── ForeignSecurityPrincipals
├── Managed Service Accounts
└── Users
```

### Users (`DC01-Practice/Users`)

| Name | Department |
|------|------------|
| Ben Stokes | IT |
| David Warner | IT |
| Jos Buttler | IT |
| Kagiso Rabada | Finance |
| Martin Guptill | Finance |
| Mitchell Starc | Finance |
| Rashid Khan | HR |
| Shai Hope | HR |
| Virat Kohli | HR |

### Groups (`DC01-Practice/Groups`)

| Group | Type |
|-------|------|
| Finance | Security Group |
| HR | Distribution Group |
| IT | Security Group |

### Computers (`DC01-Practice/Computers`)

| Name | Type |
|------|------|
| Windows 11 client (CLINT-MAC...) | Computer |

---

## Verification

Commands used to confirm the setup works:

```powershell
# On the Domain Controller
Get-ADDomain
Get-ADOrganizationalUnit -Filter * | Select Name, DistinguishedName
Get-ADUser -Filter * -SearchBase "OU=Users,OU=DC01-Practice,DC=Pardhu,DC=com" | Select Name

# On the Windows 11 client
ipconfig /all
nslookup Pardhu.com
echo %USERDOMAIN%
gpupdate /force
```

Expected results:
- `nslookup Pardhu.com` resolves to `192.168.164.131`.
- The client shows `Pardhu` as its domain.
- The client's computer account is visible in AD Users and Computers.
- A domain user can sign in on the Windows 11 machine.

---

## Screenshots

Place the screenshots in an `images/` folder and update the file names below.

| Description | Screenshot |
|-------------|------------|
| Users OU with department descriptions | `![Users OU](images/ad-users.png)` |
| Groups OU | `![Groups OU](images/ad-groups.png)` |
| Computers OU with the domain-joined client | `![Computers OU](images/ad-computers.png)` |
| Server static IP configuration | `![Server IP](images/server-ip.png)` |

---

## Skills Demonstrated

- Virtualization with VMware Workstation Pro
- Windows Server 2025 installation and configuration
- Active Directory Domain Services (AD DS) and DNS setup
- Domain, forest and OU design
- User, group and computer account management
- Security vs. distribution groups
- Static IP and DNS configuration
- Joining Windows 11 clients to a domain
- Basic troubleshooting with `ipconfig` and `nslookup`

---

## Future Improvements

- [ ] Add Group Policy Objects (password policy, drive mapping, wallpaper)
- [ ] Add users to their department groups and set up shared folders with NTFS permissions
- [ ] Configure DHCP on the server
- [ ] Practise password resets and account unlocks as a helpdesk exercise
- [ ] Set up a second Domain Controller for redundancy

---

## Author

**Pardha Saradhi Aradhyula**
[LinkedIn](https://www.linkedin.com/in/pardhasaradhiaradhyula) | [GitHub](https://github.com/aradhyulapardhasaradhi1)
