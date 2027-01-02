# Monteverde — Hack The Box Walkthrough

A walkthrough of the **Monteverde** machine on Hack The Box, covering Windows Active Directory reconnaissance, domain and group enumeration, SMB share discovery, credential extraction from an Azure AD Connect configuration file, WinRM access, and privilege escalation through Azure AD Connect's stored credential material.

The initial Nmap scan identifies a Windows Server host in the `MEGABANK.LOCAL` domain. Enumeration reveals domain users and groups, including Azure-related groups and an `Azure Admins` group. SMB share enumeration identifies an accessible `users$` share. Within a user's directory, the walkthrough discovers an `azure.xml` file containing an Azure AD PowerShell password credential object. The XML exposes encrypted password material associated with the Azure AD Connect service.

The recovered account credentials provide WinRM access as `mhope` (Mike Hope). Further enumeration shows that the account is a member of `Azure Admins` and that Microsoft Azure AD Sync is installed. The walkthrough follows the Azure AD Connect credential-decryption research published by XPN, locates the relevant `mcrypt.dll` file, and uses a script based on that research to recover the stored domain credential. The recovered credential enables an Evil-WinRM session as Administrator.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, usernames, passwords, hashes and flags are lab-specific. Sensitive credentials and flag values are represented by placeholders in this README.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Monteverde |
| Difficulty | Easy |
| Operating System | Windows Server 2019 |
| Domain | `MEGABANK.LOCAL` |
| Host / Target IP in report | `10.129.228.111` (HTB instance IP; changes per session) |
| Primary Services | DNS, Kerberos, LDAP, SMB, RPC, WinRM |
| Initial Access | Credential discovery in an Azure AD Connect XML file |
| Initial User | `mhope` (Mike Hope) |
| Privilege Escalation | Azure AD Connect stored credential decryption |
| Tools | Nmap, enum4linux, CrackMapExec / NetExec, SMBMap, smbclient, Evil-WinRM, PowerShell, Azure AD Connect research script |
| Final Access | Administrator |

## Scope

The assessment covers network service discovery, domain and group enumeration, SMB share and user-directory enumeration, retrieval and inspection of an Azure-related XML file, credential discovery, WinRM access, Windows account and software enumeration, Azure AD Connect installation discovery, location of the relevant cryptographic library, recovery of stored credential material, and final Administrator access.

## Objectives

- Identify exposed services and the `MEGABANK.LOCAL` domain.
- Enumerate domain users and groups.
- Identify Azure-related groups and accounts.
- Enumerate SMB shares and locate accessible user directories.
- Retrieve and inspect `azure.xml`.
- Understand the Azure AD PowerShell password credential object and its encrypted password field.
- Establish WinRM access as `mhope`.
- Enumerate the account's group memberships and installed software.
- Identify the Microsoft Azure AD Sync installation directory.
- Locate the cryptographic library used by the Azure AD Connect installation.
- Apply the documented Azure AD Connect credential-recovery research in the authorised lab.
- Establish an Administrator WinRM session.
- Retrieve the user and root flags.

## Skills & Tools

`Nmap` · `enum4linux` · `LDAP` · `SMBMap` · `smbclient` · `CrackMapExec / NetExec` · `Evil-WinRM` · `PowerShell` · `Azure AD Connect` · `PSADPasswordCredential` · `mcrypt.dll` · `Windows credential storage` · `Active Directory enumeration`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Domain and user enumeration
        |
        v
Identify MEGABANK.LOCAL and Azure-related groups
        |
        v
SMB share enumeration
        |
        v
Access users$ share
        |
        v
Locate azure.xml in a user directory
        |
        v
Inspect Azure AD PowerShell credential object
        |
        v
Recover mhope account credential
        |
        v
WinRM access as mhope
        |
        v
Enumerate account memberships and installed software
        |
        v
Identify Microsoft Azure AD Sync installation
        |
        v
Locate mcrypt.dll and encrypted credential material
        |
        v
Apply Azure AD Connect credential-recovery research
        |
        v
Recover privileged domain credential
        |
        v
WinRM access as Administrator
        |
        v
Retrieve root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -p- -T4 -A <TARGET_IP>
```

The scan identifies a Windows domain controller and the `MEGABANK.LOCAL` domain. The exposed services include DNS, Kerberos, LDAP, SMB, RPC and WinRM. The screenshot also shows the host's Windows Server version and the Active Directory-related service surface.

![Monteverde evidence 01 — Nmap service and version scan](assets/monteverde-stage-01.png)

## Domain and User Enumeration

### 2. Enumerate the Domain with enum4linux

Use enum4linux to collect domain and SMB information:

```bash
enum4linux -a <TARGET_IP>
```

The output provides the domain name and domain SID. The source evidence identifies the domain as `MEGABANK` and shows the corresponding SID.

![Monteverde evidence 02 — enum4linux domain enumeration](assets/monteverde-stage-02.png)

### 3. Review the Domain SID

Record the domain SID returned by enumeration. It is useful for correlating domain accounts and group memberships in later stages.

![Monteverde evidence 03 — MEGABANK domain SID](assets/monteverde-stage-03.png)

### 4. Enumerate Domain Users

Review the user information returned by the enumeration tools. The source screenshot shows a list of domain users and service accounts, including accounts relevant to the Azure environment.

![Monteverde evidence 04 — Domain user enumeration](assets/monteverde-stage-04.png)

### 5. Enumerate Domain Group Memberships

The source walkthrough uses CrackMapExec to enumerate domain group memberships. The results include groups such as `Trading`, `HelpDesk`, `Domain Users`, `Azure Admins` and `Operations`, together with their members.

```bash
crackmapexec smb <TARGET_IP> \
  -u '<ENUMERATION_USER>' \
  -p '<PASSWORD>' \
  --groups
```

Use the syntax supported by the installed CrackMapExec or NetExec version. The screenshot is the evidence for the actual group-membership results.

![Monteverde evidence 05 — Domain group membership enumeration](assets/monteverde-stage-05.png)

### 6. Validate Candidate Credentials

The report uses CrackMapExec to validate candidate credentials against SMB. The screenshots show the authentication results for the enumerated accounts. Avoid broad password spraying; use only the small set of credentials recovered from the authorised lab evidence.

```bash
crackmapexec smb <TARGET_IP> \
  -u '<USERNAME>' \
  -p '<CANDIDATE_PASSWORD>'
```

![Monteverde evidence 06 — SMB credential validation](assets/monteverde-stage-06.png)

![Monteverde evidence 07 — Additional SMB credential validation results](assets/monteverde-stage-07.png)

## SMB Enumeration and Credential Discovery

### 7. Enumerate SMB Shares

Use SMBMap to inspect the shares accessible with the validated account. The source screenshot shows the `users$` share and other standard Windows shares. The `users$` share is accessible for further enumeration.

```bash
smbmap -H <TARGET_IP> \
  -u '<VALID_USERNAME>' \
  -p '<PASSWORD>'
```

![Monteverde evidence 08 — SMB share enumeration](assets/monteverde-stage-08.png)

### 8. Inspect the Users Share

Connect to the `users$` share:

```bash
smbclient //<TARGET_IP>/users$ \
  -U '<VALID_USERNAME>'
```

List the available directories:

```text
ls
```

The source screenshot shows user directories, including `mhope`. Navigate into the relevant directory and inspect its contents.

![Monteverde evidence 09 — User directories in the users$ share](assets/monteverde-stage-09.png)

### 9. Retrieve azure.xml

The `mhope` directory contains an `azure.xml` file. Download it for local inspection:

```text
cd mhope
get azure.xml
```

The file contains Azure-related PowerShell credential data. Treat the file as sensitive because it contains encrypted credential material.

![Monteverde evidence 10 — Downloading azure.xml from the SMB share](assets/monteverde-stage-10.png)

### 10. Inspect the Azure Credential Object

The XML contains a `Microsoft.Azure.Commands.ActiveDirectory.PSADPasswordCredential` object. Its properties include start and end dates, a key identifier and an encrypted password field.

The encrypted password is not reproduced here. The important finding is that the file exposes credential material associated with the Azure AD Connect environment, which can be investigated using the documented research referenced later in this walkthrough.

![Monteverde evidence 11 — Azure XML and PSADPasswordCredential object](assets/monteverde-stage-11.png)

## Initial Windows Access

### 11. Establish a WinRM Session as mhope

Use the recovered lab credential to connect through Evil-WinRM:

```bash
evil-winrm -i <TARGET_IP> \
  -u 'mhope' \
  -p '<MHOPE_PASSWORD>'
```

Verify the current identity:

```powershell
whoami
```

The screenshot confirms an interactive PowerShell session as the `mhope` user.

![Monteverde evidence 12 — Evil-WinRM session as mhope](assets/monteverde-stage-12.png)

### 12. Retrieve the User Flag

Navigate to the user's Desktop:

```powershell
cd C:\Users\mhope\Desktop
dir
type user.txt
```

The screenshot confirms the presence and retrieval of `user.txt`. The flag value is intentionally omitted from this README.

![Monteverde evidence 13 — User flag retrieval](assets/monteverde-stage-13.png)

## Azure AD Connect Enumeration and Privilege Escalation

### 13. Review the mhope Account

Enumerate the current account:

```powershell
net user mhope
```

The screenshot shows the account's full name as Mike Hope, its local and domain group memberships, and the `Azure Admins` group membership. This is an important clue because the host also contains Azure AD Connect components.

![Monteverde evidence 14 — mhope account and group membership](assets/monteverde-stage-14.png)

### 14. Enumerate Installed Software

Review the installed program directories:

```powershell
Get-ChildItem 'C:\Program Files'
```

The screenshot shows Microsoft Azure AD Connect and related components, including Microsoft Azure AD Sync. This identifies the software installation that is investigated in the final privilege-escalation stage.

![Monteverde evidence 15 — Installed software and Azure AD Connect discovery](assets/monteverde-stage-15.png)

### 15. Inspect the Azure AD Sync Installation

Enumerate the Azure AD Sync installation directory:

```powershell
Get-ChildItem 'C:\Program Files\Microsoft Azure AD Sync'
```

The source screenshot shows the installation files, including `mcrypt.dll`. This library is relevant to the Azure AD Connect credential-decryption technique described in the XPN research.

![Monteverde evidence 16 — Azure AD Sync directory and mcrypt.dll](assets/monteverde-stage-16.png)

### 16. Recover the Stored Privileged Credential

The source walkthrough follows the research published by XPN:

[Azure AD Connect for Red Teamers](https://blog.xpnsec.com/azuread-connect-for-redteam/)

The research describes how credential material stored by Azure AD Connect can be recovered using the installation's cryptographic components. In this lab, the walkthrough transfers and runs a script based on that research. The screenshot shows the script output revealing a privileged domain credential.

The executable recovery script and recovered password are intentionally not reproduced in this README. Treat the output as a high-impact secret and do not commit it to a public repository.

![Monteverde evidence 17 — Azure AD Connect credential recovery and Administrator access evidence](assets/monteverde-stage-17.png)

### 17. Establish an Administrator WinRM Session

Use the recovered lab credential to authenticate as Administrator:

```bash
evil-winrm -i <TARGET_IP> \
  -u 'Administrator' \
  -p '<ADMINISTRATOR_PASSWORD>'
```

Verify the identity:

```powershell
whoami
```

The source screenshot confirms an Administrator session and shows access to the Administrator Desktop.

### 18. Retrieve the Root Flag

Navigate to the Administrator Desktop and retrieve the root flag:

```powershell
cd C:\Users\Administrator\Desktop
dir
type root.txt
```

The final screenshot documents the Administrator session and root-flag retrieval. The flag value is not repeated in this README.

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Domain information exposed through LDAP/SMB enumeration | Medium | Helps identify users, groups and services |
| Azure-related group memberships reveal privileged accounts | High | Provides useful privilege-path information |
| SMB user share exposes `azure.xml` | High | Makes Azure credential material accessible to a domain user |
| Encrypted Azure AD credential material stored in XML | Critical | Can enable recovery of a privileged credential when combined with host access and the relevant cryptographic components |
| Azure AD Connect installed on the domain host | High | Expands the attack surface and may expose synchronisation secrets |
| Azure AD Connect credential-decryption weakness or exposure | Critical | Can result in privileged domain credential recovery |
| Administrator credential recovered | Critical | Enables full administrative access to the host |

## Remediation Recommendations

- Restrict access to SMB shares, especially user directories containing configuration and credential files.
- Remove `azure.xml` and other credential-bearing files from broadly readable shares.
- Avoid storing passwords or reusable credential material in XML, scripts or configuration files.
- Protect Azure AD Connect servers as Tier 0 / highly privileged infrastructure.
- Separate Azure AD Connect from ordinary user workstations and general-purpose servers.
- Restrict local and remote interactive logon to Azure AD Connect hosts.
- Limit access to Azure AD Connect installation directories and cryptographic libraries.
- Keep Azure AD Connect updated and follow Microsoft's current security guidance.
- Rotate synchronisation and privileged credentials if credential material may have been exposed.
- Use dedicated, least-privileged service identities and review their directory permissions.
- Audit membership of `Azure Admins` and other privileged groups.
- Monitor access to Azure AD Connect configuration databases and credential stores.
- Monitor suspicious access to `mcrypt.dll` and related synchronisation components.
- Review SMB access logs for unexpected reads of user configuration files.
- Use Microsoft Defender for Identity and endpoint monitoring to detect credential-access behavior.
- Protect Administrator credentials with strong authentication controls and restrict their use.
- Review and remove unnecessary local administrator and remote-management privileges.

## References

- [Hack The Box](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [enum4linux](https://github.com/CiscoCXSecurity/enum4linux)
- [SMBMap](https://github.com/ShawnDEvans/smbmap)
- [Impacket](https://github.com/fortra/impacket)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [XPN — Azure AD Connect for Red Teamers](https://blog.xpnsec.com/azuread-connect-for-redteam/)
- [Microsoft — Azure AD Connect](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect)
- [Microsoft — Secure Azure AD Connect](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-prerequisites)

---

*All 17 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX order: Nmap scan; enum4linux domain enumeration; domain SID; domain user enumeration; group membership results; credential validation; additional credential validation; SMB share enumeration; users$ directory listing; azure.xml retrieval; Azure AD PowerShell credential object; Evil-WinRM session as mhope; user flag; mhope account and group membership; installed software listing; Azure AD Sync directory and mcrypt.dll; and credential-recovery / Administrator access evidence. Passwords, encrypted credential contents, recovered secrets and flag values are not reproduced in this README.*
