# Administrator — Hack The Box Walkthrough

A walkthrough of the **Administrator** machine on Hack The Box, covering Windows Active Directory reconnaissance, SID enumeration, BloodHound relationship analysis, chained account-control abuse, SMB and FTP enumeration, Password Safe database recovery, targeted Kerberoasting, DCSync, and pass-the-hash access to the domain Administrator account.

The assessment begins with the credentials supplied by the lab. Nmap identifies a Windows Active Directory environment, and Impacket SID enumeration reveals domain users and groups. BloodHound analysis identifies a chain of delegated rights: `olivia` has GenericAll over `michael`, and `michael` has ForceChangePassword over `benjamin`. The report uses these relationships to reset passwords and move between accounts.

The `benjamin` account can access SMB and FTP. FTP exposes `Backup.psafe3`, a Password Safe database. The report converts the database into a John the Ripper-compatible hash, audits it offline, and opens the database to recover additional user credentials. Access testing identifies `emily` as the account with the required remote access. An Evil-WinRM session as Emily provides the user flag.

BloodHound then identifies that `emily` has GenericWrite over `ethan`. The report uses a targeted Kerberoasting technique to obtain a service-ticket hash associated with Ethan and audits it offline. Ethan's account has DCSync rights, which allow domain credential material to be replicated and extracted with Impacket `secretsdump`. The Administrator NTLM hash is then used for pass-the-hash authentication with Evil-WinRM, resulting in an Administrator shell and access to the root flag.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, initial credentials, passwords, hashes, and flags are lab-specific. Do not reuse lab credentials or publish recovered secrets. Screenshots are retained as evidence, but secret values are not repeated in this README.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Administrator |
| Difficulty | Hard |
| Operating System | Windows Server (Active Directory) |
| Domain | `administrator.htb` |
| Target IP in report | `10.129.89.138` (HTB instance IP; changes per session) |
| Primary Services | FTP, DNS, Kerberos, LDAP, SMB, WinRM, RPC |
| Initial Access | Credentials supplied by the lab |
| Enumeration | SID/RID enumeration and BloodHound |
| Account-Control Chain | Olivia → Michael → Benjamin |
| File Discovery | `Backup.psafe3` via FTP |
| Credential Recovery | Password Safe + John the Ripper |
| Intermediate Access | Emily via Evil-WinRM |
| Privilege Escalation | GenericWrite → targeted Kerberoasting → DCSync |
| Final Authentication | Administrator pass-the-hash |
| Final Access | Domain Administrator |

## Scope

The assessment covers exposed network services, authenticated SID enumeration, Active Directory relationship analysis, delegated password-reset permissions, SMB and FTP access, Password Safe database recovery, credential validation, WinRM access, BloodHound ACL analysis, targeted Kerberoasting, offline password auditing, DCSync abuse, NTDS credential extraction, and pass-the-hash authentication.

## Objectives

- Enumerate exposed ports and identify Active Directory services.
- Use the lab-provided credentials for initial domain enumeration.
- Enumerate domain SIDs and identify user accounts.
- Collect and analyse Active Directory data with BloodHound.
- Identify the GenericAll relationship from Olivia to Michael.
- Use the delegated password-reset permission to move to Michael.
- Identify Michael's ForceChangePassword permission over Benjamin.
- Reset Benjamin's password and enumerate accessible services.
- Access FTP and retrieve `Backup.psafe3`.
- Convert the Password Safe database for offline password auditing.
- Recover and review credentials stored in the Password Safe database.
- Identify Emily's remote access and retrieve the user flag.
- Identify Emily's GenericWrite permission over Ethan.
- Perform targeted Kerberoasting against Ethan.
- Audit the returned Kerberos hash offline.
- Use Ethan's DCSync rights to extract domain credential material.
- Recover the Administrator NTLM hash.
- Authenticate with pass-the-hash and retrieve the root flag.

## Skills & Tools

`Nmap` · `Impacket` · `lookupsid.py` · `BloodHound` · `bloodhound-python` · `rpcclient` · `SMBMap` · `smbclient` · `FTP` · `Password Safe` · `pwsafe2john` · `John the Ripper` · `Evil-WinRM` · `targetedKerberoast.py` · `Kerberos` · `DCSync` · `secretsdump.py` · `NTLM` · `Pass-the-Hash`

## Attack Path

```text
Lab-provided initial credentials
        |
        v
Nmap and Active Directory reconnaissance
        |
        v
SID/RID enumeration
        |
        v
BloodHound relationship analysis
        |
        v
Olivia --GenericAll--> Michael
        |
        v
Reset Michael's password
        |
        v
Michael --ForceChangePassword--> Benjamin
        |
        v
Reset Benjamin's password
        |
        v
SMB and FTP enumeration as Benjamin
        |
        v
Retrieve Backup.psafe3
        |
        v
pwsafe2john + John the Ripper
        |
        v
Recover Password Safe database access
        |
        v
Extract stored user credentials
        |
        v
Evil-WinRM as Emily
        |
        v
Retrieve user.txt
        |
        v
Emily --GenericWrite--> Ethan
        |
        v
Targeted Kerberoasting against Ethan
        |
        v
Offline service-ticket password audit
        |
        v
Ethan has DCSync rights
        |
        v
Impacket secretsdump
        |
        v
Recover Administrator NTLM hash
        |
        v
Evil-WinRM pass-the-hash
        |
        v
Administrator access
        |
        v
Retrieve root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -sC -sV -p- <TARGET_IP>
```

The scan identifies a Windows Active Directory host. Relevant services include FTP, DNS, Kerberos, LDAP, SMB, RPC, and WinRM. The domain context used throughout the report is `administrator.htb`.

| Port | Service | Relevance |
|---|---|---|
| 21 | FTP | File access as an authenticated user |
| 53 | DNS | Domain name resolution |
| 88 | Kerberos | Active Directory authentication |
| 135 | MSRPC | Windows RPC |
| 139 | NetBIOS-SSN | Windows networking |
| 389 | LDAP | Directory enumeration |
| 445 | SMB | Windows file sharing and domain operations |
| 464 | kpasswd5 | Kerberos password service |
| 593 | RPC over HTTP | Windows RPC |
| 636 | LDAPS | LDAP over TLS |
| 3268 / 3269 | Global Catalog | Forest-wide directory queries |
| 5985 | WinRM | Remote PowerShell access |
| 9389 | .NET Message Framing | Active Directory Web Services |

![Administrator walkthrough evidence 01 — Nmap scan](assets/administrator-stage-01.png)

## Active Directory Enumeration

### 2. Validate the Initial Credentials and Enumerate Services

The report starts with credentials supplied by the Hack The Box lab. These credentials are used to test the available domain services and establish the initial authenticated context.

Use the relevant SMB and WinRM checks with the lab-provided username and password:

```bash
smbmap -H <TARGET_IP> -u '<INITIAL_USER>' -p '<INITIAL_PASSWORD>'
```

```bash
evil-winrm -i <TARGET_IP> -u '<INITIAL_USER>' -p '<INITIAL_PASSWORD>'
```

The screenshot records the initial authentication and service checks. The initial account is used for domain enumeration rather than assuming that it already has an interactive remote shell.

![Administrator walkthrough evidence 02 — Initial authenticated service checks](assets/administrator-stage-02.png)

### 3. Perform SID/RID Enumeration

Use Impacket `lookupsid.py` to enumerate domain SIDs and resolve account names:

```bash
impacket-lookupsid administrator.htb/<INITIAL_USER>:'<INITIAL_PASSWORD>'@<TARGET_IP>
```

The output reveals domain groups and user accounts. The report identifies users including Olivia, Michael, Benjamin, Emily, Ethan, Alexander, and Emma.

SID enumeration provides a useful user and group inventory for BloodHound analysis.

![Administrator walkthrough evidence 03 — SID enumeration](assets/administrator-stage-03.png)

### 4. Extract the User List

Save the SID enumeration output and filter it for user entries:

```bash
cat users_sid | awk '{print $2}'
```

Review the resulting names and distinguish user accounts from domain groups and aliases. The report uses this list as supporting input for the next directory-enumeration stage.

![Administrator walkthrough evidence 04 — Filtered user list](assets/administrator-stage-04.png)

### 5. Collect Active Directory Data with BloodHound

Run `bloodhound-python` using the initial domain credentials:

```bash
bloodhound-python \
  -d administrator.htb \
  -u '<INITIAL_USER>' \
  -p '<INITIAL_PASSWORD>' \
  -dc <DOMAIN_CONTROLLER> \
  -c All
```

If DNS resolution is unavailable, configure the domain controller's address in the local resolver or use the appropriate DNS options supported by the installed BloodHound collector.

The report collects domain information and imports the resulting JSON files into BloodHound for relationship and ACL analysis.

![Administrator walkthrough evidence 05 — BloodHound collection](assets/administrator-stage-05.png)

### 6. Review the BloodHound Findings

The first relevant relationship is:

```text
olivia --GenericAll--> michael
```

GenericAll provides broad control over the target object and, in this lab, permits the password-reset path demonstrated in the report.

The BloodHound graph and help panel identify the available abuse technique. The report uses this permission to change Michael's password and continue along the delegated-rights chain.

![Administrator walkthrough evidence 06 — BloodHound GenericAll relationship](assets/administrator-stage-06.png)

![Administrator walkthrough evidence 07 — GenericAll relationship detail](assets/administrator-stage-07.png)

## Chained Password Reset Permissions

### 7. Reset Michael's Password with rpcclient

Connect to the domain controller using Olivia's lab credentials:

```bash
rpcclient -U 'administrator.htb/olivia%<INITIAL_PASSWORD>' <TARGET_IP>
```

At the `rpcclient` prompt, use the password-setting operation documented in the report:

```text
setuserinfo2 michael 23 <NEW_MICHAEL_PASSWORD>
```

The report confirms that Olivia's delegated rights allow the password of Michael to be changed. Use a unique lab-only password and do not reuse an existing credential.

![Administrator walkthrough evidence 08 — Reset Michael's password](assets/administrator-stage-08.png)

### 8. Identify Michael's Permission over Benjamin

BloodHound identifies a second relationship:

```text
michael --ForceChangePassword--> benjamin
```

This permission allows Michael to reset Benjamin's password without knowing Benjamin's existing password. The report follows this relationship to obtain the next account context.

![Administrator walkthrough evidence 09 — ForceChangePassword relationship](assets/administrator-stage-09.png)

### 9. Reset Benjamin's Password

Authenticate to `rpcclient` as Michael using the newly set lab password:

```bash
rpcclient -U 'administrator.htb/michael%<NEW_MICHAEL_PASSWORD>' <TARGET_IP>
```

At the prompt:

```text
setuserinfo2 benjamin 23 <NEW_BENJAMIN_PASSWORD>
```

The report confirms the password-reset operation. Benjamin's account is then used to enumerate SMB and FTP access.

![Administrator walkthrough evidence 10 — Reset Benjamin's password](assets/administrator-stage-10.png)

### 10. Check Benjamin's Remote Access

The report checks whether Benjamin can establish a WinRM session:

```bash
evil-winrm -i <TARGET_IP> -u 'benjamin' -p '<NEW_BENJAMIN_PASSWORD>'
```

The screenshot records the unsuccessful WinRM attempt. This does not prevent further enumeration: Benjamin has access to other services, including SMB and FTP.

![Administrator walkthrough evidence 11 — Benjamin WinRM access check](assets/administrator-stage-11.png)

### 11. Enumerate SMB and FTP as Benjamin

Use SMBMap to inspect Benjamin's share access:

```bash
smbmap -H <TARGET_IP> -u 'benjamin' -p '<NEW_BENJAMIN_PASSWORD>'
```

The report identifies access to SMB and FTP. FTP is especially useful because it exposes a Password Safe database backup.

![Administrator walkthrough evidence 12 — SMB and service enumeration as Benjamin](assets/administrator-stage-12.png)

## Password Safe Database Recovery

### 12. Enumerate FTP

Connect to the FTP service with Benjamin's credentials:

```bash
ftp <TARGET_IP>
```

Authenticate as Benjamin and list the available files:

```text
Name: benjamin
Password: <NEW_BENJAMIN_PASSWORD>
ftp> ls
```

The report discovers:

```text
Backup.psafe3
```

Download the database:

```text
ftp> get Backup.psafe3
```

The Password Safe file may contain additional user credentials. It must first be converted into a format suitable for offline password auditing.

![Administrator walkthrough evidence 13 — FTP enumeration and Backup.psafe3 retrieval](assets/administrator-stage-13.png)

### 13. Identify the Backup File and Convert It for John

Confirm the downloaded file type:

```bash
file Backup.psafe3
```

Use `pwsafe2john` to extract the password hash:

```bash
pwsafe2john Backup.psafe3 > Backup.hash
```

Audit the extracted hash with John the Ripper:

```bash
john Backup.hash --wordlist=<WORDLIST_PATH>
```

The report recovers the master password required to open the Password Safe database. The recovered secret is intentionally omitted here.

![Administrator walkthrough evidence 14 — Password Safe hash extraction and John audit](assets/administrator-stage-14.png)

### 14. Open the Password Safe Database

Open `Backup.psafe3` with Password Safe and provide the recovered master password. The screenshot shows the database interface and the available stored entries.

The report identifies credential records for users including Alexander, Emily, and Emma. These entries provide the next set of candidate domain credentials.

![Administrator walkthrough evidence 15 — Password Safe database opened](assets/administrator-stage-15.png)

### 15. Review the Stored User Entries

The report inspects the stored records and identifies credentials for the listed users. The relevant accounts are then checked against the available domain services.

Do not copy recovered passwords into a public repository. Use protected local notes for lab-only secrets and rotate any credentials that may belong to a real environment.

![Administrator walkthrough evidence 16 — Password Safe user entries](assets/administrator-stage-16.png)

### 16. Identify the Account with Remote Access

The report validates the recovered user credentials against the available services. The access checks identify Emily as the account with the required remote access path.

The screenshots preserve the service enumeration and the comparison of account access. This demonstrates why credential recovery should be followed by careful validation rather than assuming that every stored account has identical permissions.

![Administrator walkthrough evidence 17 — Account access enumeration](assets/administrator-stage-17.png)

## Initial Shell and User Flag

### 17. Establish an Evil-WinRM Session as Emily

Use Emily's recovered lab credential to connect over WinRM:

```bash
evil-winrm -i <TARGET_IP> -u 'emily' -p '<EMILY_PASSWORD>'
```

Verify the current security context:

```powershell
whoami
```

The report confirms an interactive PowerShell session as Emily.

![Administrator walkthrough evidence 18 — Evil-WinRM as Emily](assets/administrator-stage-18.png)

### 18. Retrieve the User Flag

Navigate to Emily's Desktop and read the user flag:

```powershell
cd C:\Users\emily\Desktop
dir
type user.txt
```

The screenshot records the user flag retrieval. The flag value is not repeated in this README.

![Administrator walkthrough evidence 19 — User flag retrieval](assets/administrator-stage-19.png)

## BloodHound ACL Analysis and Targeted Kerberoasting

### 19. Identify Emily's GenericWrite Permission over Ethan

The report returns to BloodHound and identifies the relationship:

```text
emily --GenericWrite--> ethan
```

GenericWrite allows modification of certain attributes on the target account. In this lab, the permission can be used as part of a targeted Kerberoasting path.

![Administrator walkthrough evidence 20 — Emily GenericWrite relationship](assets/administrator-stage-20.png)

### 20. Review the Targeted Kerberoasting Technique

The BloodHound help panel describes targeted Kerberoasting as a way to obtain a service-ticket hash by manipulating an account's service principal name (SPN), where the necessary directory permissions exist.

The report uses the GenericWrite relationship over Ethan to request the targeted Kerberos material.

![Administrator walkthrough evidence 21 — Targeted Kerberoasting guidance](assets/administrator-stage-21.png)

### 21. Perform Targeted Kerberoasting

Run the targeted Kerberoasting tool with Emily's credentials and the domain controller address. The exact command-line options depend on the installed version of the tool:

```bash
targetedKerberoast.py \
  -d administrator.htb \
  -u emily \
  -p '<EMILY_PASSWORD>' \
  --dc-ip <TARGET_IP>
```

The tool attempts to obtain Kerberos service-ticket material for the target account. The report captures the resulting hash for offline auditing.

![Administrator walkthrough evidence 22 — Targeted Kerberoasting output](assets/administrator-stage-22.png)

### 22. Audit the Kerberos Hash

Save the returned hash and use the matching Hashcat mode for its format. For a common etype 23 TGS-REP hash:

```bash
hashcat -m 13100 <KERBEROAST_HASH_FILE> <WORDLIST_PATH>
```

The report successfully audits the hash and recovers Ethan's password. Keep the full hash and recovered password private.

![Administrator walkthrough evidence 23 — Kerberos hash cracking](assets/administrator-stage-23.png)

## DCSync and Domain Credential Extraction

### 23. Confirm Ethan's DCSync Rights

BloodHound identifies that Ethan has DCSync-related directory replication privileges. These rights allow an account to request credential data from a domain controller through the directory replication protocols.

The report's graph shows the relevant replication rights and the path from Ethan to domain credential extraction.

![Administrator walkthrough evidence 24 — Ethan DCSync relationship](assets/administrator-stage-24.png)

### 24. Review the DCSync Abuse Method

The BloodHound help panel describes the DCSync technique and the use of Impacket `secretsdump.py` to request credential material from a domain controller.

The report uses Ethan's delegated replication privileges to retrieve domain hashes. This is a high-impact permission and should be restricted to tightly controlled directory replication identities.

![Administrator walkthrough evidence 25 — DCSync technique guidance](assets/administrator-stage-25.png)

### 25. Run Impacket secretsdump

Use Ethan's recovered credentials to request domain credential material:

```bash
impacket-secretsdump administrator.htb/ethan:'<ETHAN_PASSWORD>'@<TARGET_IP>
```

Where appropriate, the domain-controller-only extraction option can be used:

```bash
impacket-secretsdump -just-dc administrator.htb/ethan:'<ETHAN_PASSWORD>'@<TARGET_IP>
```

The report's output includes domain account credential material, including the Administrator NTLM hash. Treat all returned hashes as sensitive authentication secrets.

![Administrator walkthrough evidence 26 — Impacket secretsdump](assets/administrator-stage-26.png)

### 26. Review the Extracted Hashes

The report reviews the extracted domain credential data and identifies the Administrator account's NTLM hash. This hash is used for the final pass-the-hash authentication.

The hash itself is intentionally omitted from this README. A public write-up should document the technique and evidence without publishing reusable credential material.

![Administrator walkthrough evidence 27 — Extracted domain hashes](assets/administrator-stage-27.png)

## Administrator Access

### 27. Authenticate with Pass-the-Hash

Use Evil-WinRM with the Administrator account and the recovered NTLM hash:

```bash
evil-winrm -i <TARGET_IP> \
  -u 'Administrator' \
  -H '<ADMINISTRATOR_NTLM_HASH>'
```

The report confirms successful authentication. Verify the resulting account context:

```powershell
whoami
```

The session runs with Administrator privileges, completing the domain credential escalation path.

![Administrator walkthrough evidence 28 — Pass-the-hash relationship and access context](assets/administrator-stage-28.png)

### 28. Confirm the Administrator Session

The final Evil-WinRM evidence shows the Administrator session and the ability to inspect the Administrator Desktop.

Navigate to the Desktop:

```powershell
cd C:\Users\Administrator\Desktop
dir
```

The report confirms the presence of `root.txt`.

![Administrator walkthrough evidence 29 — Administrator Desktop](assets/administrator-stage-29.png)

### 29. Retrieve the Root Flag

Read the final flag:

```powershell
type root.txt
```

The screenshot records the root flag retrieval and completes the machine.

![Administrator walkthrough evidence 30 — Domain credential extraction evidence](assets/administrator-stage-30.png)

![Administrator walkthrough evidence 31 — Final Administrator shell and root flag](assets/administrator-stage-31.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Excessive delegated GenericAll permission from Olivia to Michael | High | Allows control of another domain user's account |
| ForceChangePassword permission from Michael to Benjamin | High | Enables password reset without the target's existing password |
| FTP access exposes a Password Safe database backup | High | Provides an offline target for password auditing |
| Weak Password Safe master password | High | Exposes credentials stored in the password database |
| Emily has GenericWrite over Ethan | High | Enables targeted Kerberoasting through account attribute manipulation |
| Ethan has DCSync privileges | Critical | Allows extraction of domain credential material |
| Administrator NTLM hash recovered | Critical | Enables privileged pass-the-hash authentication |
| Administrator access obtained | Critical | Demonstrates compromise of the domain's highest-privilege account |

## Remediation Recommendations

- Review all Active Directory ACLs and remove unnecessary GenericAll, GenericWrite, and ForceChangePassword permissions.
- Restrict password-reset permissions to approved help-desk or identity-management roles.
- Monitor password resets and changes to sensitive user-object attributes.
- Restrict FTP access and remove credential backups from broadly accessible directories.
- Protect Password Safe databases with strong, unique master passwords and appropriate file permissions.
- Audit Password Safe entries and rotate any credentials exposed during the assessment.
- Use managed service accounts where possible and avoid shared or manually managed service credentials.
- Review SPN assignments and monitor for targeted Kerberoasting activity.
- Restrict GenericWrite permissions over user accounts, especially accounts that can be targeted for Kerberos abuse.
- Limit DCSync rights to approved domain-controller replication identities.
- Audit directory replication permissions, including Replicating Directory Changes and Replicating Directory Changes All.
- Monitor for suspicious directory replication requests and credential-dumping activity.
- Protect domain controller credential stores and restrict administrative access.
- Disable or restrict NTLM where operationally feasible and monitor pass-the-hash behavior.
- Use privileged access workstations and tiered administration for domain-level accounts.
- Rotate all credentials and invalidate exposed hashes after a confirmed compromise.

## References

- [Hack The Box — Administrator](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Impacket](https://github.com/fortra/impacket)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
- [BloodHound.py](https://github.com/dirkjanm/BloodHound.py)
- [John the Ripper](https://www.openwall.com/john/)
- [Password Safe](https://pwsafe.org/)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [Targeted Kerberoast](https://github.com/ShutdownRepo/targetedKerberoast)
- [MITRE ATT&CK — Kerberoasting](https://attack.mitre.org/techniques/T1558/003/)
- [MITRE ATT&CK — DCSync](https://attack.mitre.org/techniques/T1003/006/)
- [MITRE ATT&CK — Pass the Hash](https://attack.mitre.org/techniques/T1550/002/)

---

*All 31 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow the original DOCX order: Nmap scan; initial authenticated service checks; SID enumeration; filtered user list; BloodHound collection; GenericAll relationship; GenericAll relationship detail; Michael password reset; ForceChangePassword relationship; Benjamin password reset; Benjamin WinRM check; SMB/service enumeration; FTP and Backup.psafe3 retrieval; Password Safe hash conversion and John audit; Password Safe database; stored user entries; account access enumeration; Evil-WinRM as Emily; user flag; Emily-to-Ethan GenericWrite relationship; targeted Kerberoasting guidance; targeted Kerberoasting output; Kerberos hash audit; DCSync relationship; DCSync guidance; secretsdump output; extracted domain hashes; pass-the-hash relationship/access context; Administrator Desktop; domain credential extraction evidence; and final Administrator shell/root flag evidence. Commands use placeholders for target addresses and credentials. Verify tool syntax and lab-specific account permissions against the current machine instance before reproducing the workflow.*
