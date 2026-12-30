# VulNet: Roasted — TryHackMe Walkthrough

A walkthrough of the **VulNet: Roasted** room on TryHackMe, covering Windows Active Directory reconnaissance, anonymous SMB share enumeration, username discovery, Kerberos AS-REP roasting and Kerberoasting, credential recovery, Evil-WinRM access, password-reset script discovery, domain credential extraction, and pass-the-hash authentication to obtain administrative access.

The assessment begins with Nmap and anonymous SMB enumeration. Two publicly readable shares, `VulnNet-Business-Anonymous` and `VulnNet-Enterprise-Anonymous`, expose internal text files. The report uses these files alongside guest-account enumeration to identify the domain and build candidate usernames. Kerbrute and Impacket SID/RID enumeration help validate accounts in the `vulnnet-rst.local` domain.

The report then investigates Kerberos authentication. AS-REP roasting identifies an account whose Kerberos pre-authentication is not required, allowing the returned material to be audited offline. The recovered account is used for further SMB enumeration and Kerberoasting. A service-ticket hash is cracked, and the resulting credentials provide remote access through Evil-WinRM as `enterprise-core-vn`. The user flag is retrieved from that user's Desktop.

For privilege escalation, the report examines the shares available to the compromised account and accesses `SYSVOL`. A `ResetPassword.vbs` script is discovered in the domain scripts directory. The report analyses the script and identifies additional credentials stored in clear text. Using the newly recovered account, it extracts domain credential material and obtains the Administrator NTLM hash. The hash is validated with SMB tooling and then used for pass-the-hash authentication through Evil-WinRM. The final evidence confirms administrative access and retrieval of `system.txt` from the Administrator Desktop.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, usernames, passwords, hashes, and flags are lab-specific. Do not reuse lab credentials or publish recovered secrets. Original screenshots may contain lab-specific evidence.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | VulNet: Roasted |
| Difficulty | Hard (Windows / Active Directory) |
| Operating System | Windows Server 2019 (Build 17763, as identified by SMB enumeration) |
| Domain | `vulnnet-rst.local` |
| Hostname | `WIN-2B08M10E1M1` |
| Target IP in report | `10.10.61.75` (lab instance; may change) |
| Primary Services | DNS, Kerberos, LDAP, SMB, RPC, WinRM |
| Initial Access Vector | Anonymous SMB shares and Kerberos credential attacks |
| Anonymous Shares | `VulnNet-Business-Anonymous`, `VulnNet-Enterprise-Anonymous` |
| Kerberos Attacks | AS-REP roasting and Kerberoasting |
| Initial Remote Access | Evil-WinRM |
| Initial User | `enterprise-core-vn` |
| Privilege Escalation | Clear-text credentials in a SYSVOL script, domain hash extraction, pass-the-hash |
| Final Access | Administrator |
| Root Flag File | `C:\Users\Administrator\Desktop\system.txt` |

## Scope

The assessment covers exposed network services, anonymous SMB share access, review of internal business and enterprise text files, domain and username enumeration, Kerberos pre-authentication checks, AS-REP roasting, Kerberoasting, offline password auditing, SMB access validation, WinRM access, SYSVOL and domain-script inspection, credential discovery in a password-reset script, domain hash extraction, pass-the-hash authentication, and final administrative access.

## Objectives

- Enumerate exposed TCP ports and identify Windows Active Directory services.
- Identify and access anonymous SMB shares.
- Retrieve and review files from both anonymous shares.
- Identify the domain and generate candidate usernames.
- Validate usernames with Kerbrute and SID/RID enumeration.
- Identify AS-REP roastable accounts and audit the returned hash.
- Use recovered credentials for further SMB and Kerberos enumeration.
- Perform Kerberoasting and audit the service-ticket hash.
- Validate recovered credentials and establish an Evil-WinRM session.
- Retrieve the user flag.
- Enumerate accessible SMB shares as the compromised user.
- Inspect SYSVOL and locate `ResetPassword.vbs`.
- Review the script for exposed credentials.
- Use the newly discovered account to extract domain credential material.
- Validate the Administrator hash.
- Perform pass-the-hash authentication.
- Confirm administrative access and retrieve `system.txt`.

## Skills & Tools

`Nmap` · `SMB Enumeration` · `smbclient` · `CrackMapExec / NetExec` · `Kerbrute` · `Impacket` · `lookupsids.py` · `GetNPUsers.py` · `GetUserSPNs.py` · `Kerberos` · `AS-REP Roasting` · `Kerberoasting` · `Hashcat` · `Evil-WinRM` · `SYSVOL` · `PowerShell` · `VBScript` · `NTLM` · `Pass-the-Hash`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Anonymous SMB share enumeration
        |
        +----> VulnNet-Business-Anonymous
        |
        +----> VulnNet-Enterprise-Anonymous
        |
        v
Review exposed text files
        |
        v
Identify domain and candidate usernames
        |
        v
Kerbrute username enumeration
        |
        v
Impacket SID/RID enumeration
        |
        v
AS-REP roasting
        |
        v
Offline password audit
        |
        v
Authenticate and enumerate SMB access
        |
        v
Kerberoasting
        |
        v
Crack service-ticket hash
        |
        v
Validate recovered credentials
        |
        v
Evil-WinRM as enterprise-core-vn
        |
        v
Retrieve user.txt
        |
        v
Enumerate SYSVOL and domain scripts
        |
        v
Discover ResetPassword.vbs
        |
        v
Find additional clear-text credentials
        |
        v
Extract domain credential material
        |
        v
Recover Administrator NTLM hash
        |
        v
Validate hash and perform pass-the-hash
        |
        v
Administrative access
        |
        v
Retrieve system.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -p- -T4 -A <TARGET_IP>
```

The report identifies a Windows Active Directory host. The scan exposes DNS, Kerberos, LDAP, SMB, RPC, and WinRM services.

| Port | Service | Observation |
|---|---|---|
| 53 | DNS | Simple DNS Plus |
| 88 | Kerberos | Microsoft Windows Kerberos |
| 135 | MSRPC | Microsoft Windows RPC |
| 139 | NetBIOS-SSN | Windows networking |
| 389 | LDAP | Active Directory LDAP |
| 445 | SMB | Microsoft file sharing |
| 464 | kpasswd5 | Kerberos password service |
| 593 | RPC over HTTP | Microsoft Windows RPC |
| 636 | LDAPS | LDAP over TLS |
| 3268 | Global Catalog LDAP | Active Directory Global Catalog |
| 3269 | Global Catalog LDAPS | Global Catalog over TLS |
| 5985 | WinRM | Microsoft HTTPAPI |
| 9389 | .NET Message Framing | Windows domain-related service |
| 49665+ | MSRPC | Dynamic Windows RPC endpoints |

SMB enumeration later identifies the domain as `vulnnet-rst.local` and the host as `WIN-2B08M10E1M1`.

![VulNet Roasted walkthrough evidence 01](assets/vulnet-roasted-stage-01.png)

## Anonymous SMB Enumeration

### 2. Enumerate SMB Shares

List the available SMB shares without providing credentials:

```bash
smbclient -L //<TARGET_IP>/
```

The report identifies two anonymous shares of interest:

- `VulnNet-Business-Anonymous`
- `VulnNet-Enterprise-Anonymous`

These shares expose internal text files and provide information useful for subsequent domain-user enumeration.

![VulNet Roasted walkthrough evidence 02](assets/vulnet-roasted-stage-02.png)

### 3. Access the Business Anonymous Share

Connect to the business share:

```bash
smbclient //<TARGET_IP>/VulnNet-Business-Anonymous
```

List and download the available files:

```text
ls
get Business-Manager.txt
get Business-Sections.txt
get Business-Tracking.txt
```

The report retrieves the business-related text files for local review. Treat the contents as reconnaissance data rather than assuming that every name or reference corresponds directly to a valid domain account.

![VulNet Roasted walkthrough evidence 03](assets/vulnet-roasted-stage-03.png)

### 4. Access the Enterprise Anonymous Share

Connect to the second anonymous share:

```bash
smbclient //<TARGET_IP>/VulnNet-Enterprise-Anonymous
```

Retrieve the available files:

```text
ls
get Enterprise-Operations.txt
get Enterprise-Safety.txt
get Enterprise-Sync.txt
```

The enterprise documents provide additional internal context and support the username-discovery stage.

![VulNet Roasted walkthrough evidence 04](assets/vulnet-roasted-stage-04.png)

### 5. Identify the Domain and Guest Access

The report uses CrackMapExec to check guest access and enumerate the shares:

```bash
crackmapexec smb <TARGET_IP> -u 'guest' -p '' --shares
```

The output identifies the Windows host, the `vulnnet-rst.local` domain, and the permissions available to the guest account. Both anonymous business and enterprise shares are readable.

This confirms that the file exposure is not limited to a one-off anonymous connection; the guest context can also enumerate the share permissions.

![VulNet Roasted walkthrough evidence 05](assets/vulnet-roasted-stage-05.png)

## Username Enumeration and Kerberos

### 6. Enumerate Candidate Usernames with Kerbrute

The report uses the information gathered from the exposed shares to prepare a candidate username list. Kerbrute checks which names are valid in the domain:

```bash
kerbrute userenum \
  -d <DOMAIN> \
  --dc <DOMAIN_CONTROLLER_IP> \
  <USER_LIST>
```

The screenshot shows Kerbrute validating candidate accounts in `vulnnet-rst.local`. The report identifies valid usernames for the next enumeration stage.

![VulNet Roasted walkthrough evidence 06](assets/vulnet-roasted-stage-06.png)

### 7. Enumerate Domain SIDs and Users

The report uses Impacket `lookupsids.py` to perform SID/RID enumeration against the domain controller:

```bash
impacket-lookupsids '<DOMAIN>/<USERNAME>:<PASSWORD>'@<TARGET_IP>
```

This technique can reveal domain users and groups by querying well-known domain SIDs and incrementing RID values. The output is saved for further filtering.

![VulNet Roasted walkthrough evidence 07](assets/vulnet-roasted-stage-07.png)

### 8. Filter the Discovered User List

The report filters the SID enumeration output to extract the discovered account names and prepare a cleaner username list.

For example, after saving the enumeration output:

```bash
grep -i 'user' <ENUMERATION_OUTPUT>
```

Review the results carefully and keep the domain-qualified account names consistent for the Kerberos tools.

![VulNet Roasted walkthrough evidence 08](assets/vulnet-roasted-stage-08.png)

### 9. Check for AS-REP Roasting

The report checks whether any discovered accounts do not require Kerberos pre-authentication. Before running the Kerberos request, it adds the domain controller hostname and IP address to `/etc/hosts` where required by the lab setup.

A typical Impacket command is:

```bash
impacket-GetNPUsers <DOMAIN>/ \
  -usersfile <USER_LIST> \
  -dc-ip <DOMAIN_CONTROLLER_IP> \
  -format hashcat
```

An account with Kerberos pre-authentication disabled may return AS-REP material that can be audited offline. The report obtains a Kerberos hash for the next step.

![VulNet Roasted walkthrough evidence 09](assets/vulnet-roasted-stage-09.png)

### 10. Audit the AS-REP Hash

The report saves the returned AS-REP material and uses Hashcat to audit it against a wordlist.

For common `$krb5asrep$23$` hashes:

```bash
hashcat -m 18200 <ASREP_HASH_FILE> <WORDLIST_PATH>
```

The recovered credential is then used to continue domain enumeration. Do not publish the recovered password or hash in the repository.

![VulNet Roasted walkthrough evidence 10](assets/vulnet-roasted-stage-10.png)

## Kerberoasting and Initial Access

### 11. Enumerate SMB Access with the Recovered Account

After recovering an account credential, the report checks which SMB shares are available:

```bash
crackmapexec smb <TARGET_IP> \
  -u '<USERNAME>' \
  -p '<PASSWORD>' \
  --shares
```

The screenshot shows the account successfully authenticating and the resulting share permissions. This provides a basis for further authenticated enumeration.

![VulNet Roasted walkthrough evidence 11](assets/vulnet-roasted-stage-11.png)

### 12. Request Kerberos Service Tickets

The report performs Kerberoasting with the recovered account. Impacket's `GetUserSPNs` can identify accounts with registered service principal names and request service-ticket material:

```bash
impacket-GetUserSPNs <DOMAIN>/<USERNAME>:'<PASSWORD>' \
  -dc-ip <DOMAIN_CONTROLLER_IP> \
  -request
```

The returned service-ticket hash is saved for offline password auditing.

![VulNet Roasted walkthrough evidence 12](assets/vulnet-roasted-stage-12.png)

### 13. Crack the Kerberoast Hash

The report audits the service-ticket hash using Hashcat. The correct mode depends on the encryption type and the hash format returned by Impacket. For example, common RC4-HMAC TGS-REP material uses mode `13100`.

```bash
hashcat -m 13100 <KERBEROAST_HASH_FILE> <WORDLIST_PATH>
```

The report recovers another credential and uses it for subsequent authentication checks.

![VulNet Roasted walkthrough evidence 13](assets/vulnet-roasted-stage-13.png)

### 14. Validate Credentials and Establish Remote Access

The report checks the recovered credentials against the target and then establishes a remote PowerShell session using Evil-WinRM.

Password-based authentication:

```bash
evil-winrm -i <TARGET_IP> \
  -u '<USERNAME>' \
  -p '<PASSWORD>'
```

The screenshot records the successful connection. The report identifies the compromised user context as `enterprise-core-vn`.

![VulNet Roasted walkthrough evidence 14](assets/vulnet-roasted-stage-14.png)

### 15. Retrieve the User Flag

Navigate to the user's Desktop and read the flag:

```powershell
cd C:\Users\enterprise-core-vn\Desktop
dir
type user.txt
```

The report confirms that the user flag is available from the compromised account's Desktop.

![VulNet Roasted walkthrough evidence 15](assets/vulnet-roasted-stage-15.png)

## Privilege Escalation

### 16. Enumerate Additional SMB Access

With the `enterprise-core-vn` account, the report checks for additional SMB shares and access paths:

```bash
smbclient -L //<TARGET_IP>/ -U 'enterprise-core-vn'
```

The report observes that the share permissions remain restricted, so it investigates domain shares and scripts that can be accessed by the current account.

![VulNet Roasted walkthrough evidence 16](assets/vulnet-roasted-stage-16.png)

### 17. Inspect SYSVOL

Connect to the SYSVOL share:

```bash
smbclient //<TARGET_IP>/SYSVOL -U 'enterprise-core-vn'
```

Navigate through the domain directory and inspect the scripts folder:

```text
cd vulnnet-rst.local
cd scripts
ls
```

The report discovers a script named:

```text
ResetPassword.vbs
```

This is an important finding because administrative and maintenance scripts can unintentionally contain credentials or other sensitive configuration data.

![VulNet Roasted walkthrough evidence 17](assets/vulnet-roasted-stage-17.png)

### 18. Review the ResetPassword.vbs Script

Download the script for local inspection:

```text
get ResetPassword.vbs
```

The report analyses the script and identifies another set of credentials stored in clear text. These credentials provide a new authentication context for the next stage.

Avoid copying the exposed password into the public README. Store any recovered secret only in protected lab notes and rotate it if it belongs to a real environment.

![VulNet Roasted walkthrough evidence 18](assets/vulnet-roasted-stage-18.png)

### 19. Analyse the Password-Reset Script

The screenshot shows the contents and logic of `ResetPassword.vbs`. The important security issue is the presence of reusable authentication material in a script stored in SYSVOL.

SYSVOL is replicated across domain controllers and is generally readable by authenticated domain users. Credentials embedded in scripts can therefore become accessible to a much wider audience than intended.

![VulNet Roasted walkthrough evidence 19](assets/vulnet-roasted-stage-19.png)

### 20. Extract Domain Credential Material

Using the newly discovered credentials, the report attempts to extract domain credential material. The resulting output includes the Administrator account's NTLM hash.

The exact extraction command depends on the access and method documented in the lab. The screenshot preserves the original extraction evidence; sensitive hash values are intentionally omitted from this README.

Treat any exposed NTLM hash as a credential because it may be usable directly in pass-the-hash authentication.

![VulNet Roasted walkthrough evidence 20](assets/vulnet-roasted-stage-20.png)

### 21. Validate the Administrator Hash

The report checks the recovered Administrator hash against SMB:

```bash
crackmapexec smb <TARGET_IP> \
  -u 'Administrator' \
  -H '<NTLM_HASH>'
```

A successful authentication result indicates that the hash is valid and can be used for pass-the-hash authentication. The report confirms administrative authentication before moving to the final remote-access step.

![VulNet Roasted walkthrough evidence 21](assets/vulnet-roasted-stage-21.png)

### 22. Authenticate with Pass-the-Hash

The report uses Evil-WinRM with the recovered NTLM hash instead of a plaintext password:

```bash
evil-winrm -i <TARGET_IP> \
  -u 'Administrator' \
  -H '<NTLM_HASH>'
```

This demonstrates pass-the-hash authentication. The technique relies on the target accepting NTLM authentication and the recovered hash being valid for the account.

![VulNet Roasted walkthrough evidence 22](assets/vulnet-roasted-stage-22.png)

### 23. Retrieve the Root Flag

After obtaining an Administrator session, navigate to the Administrator Desktop and retrieve the final flag:

```powershell
cd C:\Users\Administrator\Desktop
dir
type system.txt
```

The screenshot confirms the presence of `system.txt` and records the final flag retrieval.

![VulNet Roasted walkthrough evidence 23](assets/vulnet-roasted-stage-23.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Anonymous access to internal SMB shares | High | Exposes internal business and enterprise information without authentication |
| Guest account can enumerate SMB shares | Medium | Reveals share names and access permissions |
| User enumeration through Kerberos and SID/RID queries | Medium | Helps identify valid domain accounts |
| AS-REP roastable account | High | Exposes Kerberos material for offline password auditing |
| Kerberoastable service account | High | Exposes service-ticket material for offline password auditing |
| Weak/recoverable domain credentials | Critical | Enables authenticated access and further domain enumeration |
| Clear-text credentials in `ResetPassword.vbs` | Critical | Exposes reusable credentials to users who can read SYSVOL |
| Administrator NTLM hash exposure | Critical | Enables pass-the-hash authentication |
| Administrator access through pass-the-hash | Critical | Demonstrates full administrative compromise |

## Remediation Recommendations

- Disable anonymous SMB access unless it is explicitly required.
- Remove sensitive information from publicly readable shares.
- Apply least-privilege share and NTFS permissions to all SMB resources.
- Review guest account permissions and disable unnecessary guest access.
- Monitor username enumeration and suspicious Kerberos authentication requests.
- Disable Kerberos pre-authentication exceptions unless there is a documented business requirement.
- Use long, unique passwords for all domain users and service accounts.
- Audit service accounts with SPNs and use managed service accounts where possible.
- Monitor for AS-REP roasting and Kerberoasting activity.
- Never store passwords or reusable credentials in scripts, especially in SYSVOL.
- Replace embedded credentials with a secure secrets-management solution or managed service accounts.
- Restrict access to administrative scripts and review SYSVOL permissions.
- Rotate all credentials found in scripts or exposed during an assessment.
- Protect NTDS and other domain credential stores with strict access controls.
- Restrict NTLM authentication where possible and monitor pass-the-hash behavior.
- Enable appropriate auditing for privileged logons, credential use, and access to domain controller resources.
- Use privileged access workstations and limit Administrator account use.
- Investigate and remediate any persistence that may have been established during a domain compromise.

## References

- [TryHackMe — VulNet: Roasted](https://tryhackme.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Impacket](https://github.com/fortra/impacket)
- [Kerbrute](https://github.com/ropnop/kerbrute)
- [CrackMapExec / NetExec](https://github.com/Pennyw0rth/NetExec)
- [Hashcat](https://hashcat.net/hashcat/)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [Microsoft — Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Microsoft — SYSVOL and Group Policy](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [MITRE ATT&CK — Kerberoasting](https://attack.mitre.org/techniques/T1558/003/)
- [MITRE ATT&CK — AS-REP Roasting](https://attack.mitre.org/techniques/T1558/004/)
- [MITRE ATT&CK — Pass the Hash](https://attack.mitre.org/techniques/T1550/002/)

---

*All 23 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow the original DOCX order: Nmap scan; anonymous SMB share listing; business share files; enterprise share files; guest share enumeration; Kerbrute username enumeration; SID/RID enumeration; filtered user list; AS-REP roasting output; AS-REP hash audit; authenticated SMB share listing; Kerberoast request; Kerberoast hash audit; credential validation and Evil-WinRM access; user Desktop and user flag; subsequent user-context enumeration; SYSVOL navigation and script discovery; ResetPassword.vbs retrieval; script contents; domain credential extraction; Administrator hash validation; pass-the-hash Evil-WinRM session; and final system.txt evidence. Commands use placeholders for target addresses and credentials. Verify the exact target IP, account names, service-ticket hash format, and extraction method against the lab before reproducing the workflow.*
