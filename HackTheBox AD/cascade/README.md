# Cascade — Hack The Box Walkthrough

A walkthrough of the **Cascade** machine on Hack The Box, covering Windows Active Directory reconnaissance, anonymous SMB and RPC enumeration, LDAP attribute discovery, Base64 credential recovery, VNC password decryption, WinRM access, application/database analysis, group membership enumeration, deleted Active Directory object inspection, and final Administrator access.

The initial Nmap scan identifies a Windows Active Directory environment for `cascade.local`. Anonymous SMB access provides an initial view of the available shares, while RPC enumeration reveals domain users. LDAP enumeration exposes account attributes, including a legacy password attribute stored in Base64. Decoding this value provides credentials that can be used to enumerate the SMB shares as Ryan Thompson.

The SMB share contains user-related files and a VNC configuration file for `s.smith`. The VNC password is stored in an encoded form and can be recovered using the referenced VNC password-decryption utility. This credential enables the next authenticated access path and an Evil-WinRM session.

Further enumeration reveals an Audit application and its supporting database. The application is a .NET executable. Reviewing its code and debugging the database connection path exposes credentials stored in the local database. These credentials provide access as another domain account, `arksvc`. The account's group membership and privileges are then reviewed.

The final stage inspects deleted Active Directory objects and identifies a deleted account named `TempAdmin`. Its `cascadeLegacyPwd` attribute contains a Base64-encoded password. Decoding the value provides the Administrator credential used for the final Evil-WinRM session and root flag retrieval.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, usernames, passwords, hashes, and flags are lab-specific. The original screenshots may contain credential material; this README uses placeholders and does not reproduce recovered passwords.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Cascade |
| Difficulty | Medium |
| Operating System | Windows Server |
| Domain | `cascade.local` |
| Target IP in report | `10.129.224.193` (HTB instance IP; changes per session) |
| Primary Services | DNS, HTTP, Kerberos, RPC, SMB, LDAP, WinRM |
| Initial Enumeration | Anonymous SMB, RPC and LDAP |
| Credential Discovery | `cascadeLegacyPwd` LDAP attribute |
| First User Context | Ryan Thompson |
| Further Credential Discovery | VNC configuration and VNC password decryption |
| Application Analysis | CascAudit .NET application and Audit database |
| Intermediate Account | `arksvc` |
| Final Credential Discovery | Deleted `TempAdmin` Active Directory object |
| Final Access | Administrator |

## Scope

The assessment covers network service discovery, anonymous SMB enumeration, RPC user enumeration, LDAP attribute inspection, Base64 decoding, authenticated SMB enumeration, file retrieval, VNC configuration analysis, VNC password decryption, WinRM access, .NET application inspection, database credential discovery, account/group enumeration, deleted-object enumeration, and final administrative access.

## Objectives

- Identify exposed services and the Active Directory domain.
- Enumerate SMB shares without initial credentials.
- Enumerate domain users through RPC.
- Query LDAP and inspect user attributes.
- Identify and decode the legacy password attribute.
- Authenticate to SMB as Ryan Thompson.
- Enumerate and download accessible share contents.
- Recover the VNC password associated with `s.smith`.
- Establish a remote shell and retrieve the user flag.
- Inspect the Audit application and its supporting database.
- Analyse the .NET executable and identify stored credentials.
- Authenticate as `arksvc` and enumerate its group memberships.
- Inspect deleted Active Directory objects.
- Identify the deleted `TempAdmin` account and decode its legacy password.
- Authenticate as Administrator and retrieve the root flag.

## Skills & Tools

`Nmap` · `SMBMap` · `smbclient` · `rpcclient` · `LDAPSearch` · `Base64` · `VNCDecrypt` · `Evil-WinRM` · `PowerShell` · `.NET` · `CascAudit` · `SQLite` · `Debugger` · `Active Directory` · `Deleted Objects`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Anonymous SMB enumeration
        |
        v
RPC user enumeration
        |
        v
LDAP attribute enumeration
        |
        v
Find cascadeLegacyPwd attribute
        |
        v
Base64 decode legacy password
        |
        v
Authenticated SMB as Ryan Thompson
        |
        v
Enumerate and download share contents
        |
        v
Find s.smith VNC configuration
        |
        v
Decrypt stored VNC password
        |
        v
Remote access / Evil-WinRM
        |
        v
Retrieve user.txt
        |
        v
Enumerate Audit application files
        |
        v
Analyse CascAudit.exe and Audit.db
        |
        v
Recover credentials from application database
        |
        v
Authenticate as arksvc
        |
        v
Enumerate group membership and privileges
        |
        v
Inspect deleted Active Directory objects
        |
        v
Find deleted TempAdmin account
        |
        v
Base64 decode cascadeLegacyPwd
        |
        v
Evil-WinRM as Administrator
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

The scan identifies a Windows Active Directory host. The domain context used throughout the report is `cascade.local`. The exposed services provide several enumeration paths, particularly SMB, RPC and LDAP.

![Cascade walkthrough evidence 01 — Nmap scan](assets/cascade-stage-01.png)

## Initial Enumeration

### 2. Enumerate SMB Shares Anonymously

Use SMBMap to check whether the target permits guest access:

```bash
smbmap -H <TARGET_IP> -u 'guest' -p ''
```

The report also tests an anonymous SMB connection with `smbclient`:

```bash
smbclient -L //<TARGET_IP>/ -N
```

The anonymous connection succeeds, although share listing behavior is limited. This is enough to establish that SMB should be investigated further.

![Cascade walkthrough evidence 02 — Anonymous SMB enumeration](assets/cascade-stage-02.png)

### 3. Enumerate Domain Users Through RPC

Use `rpcclient` with a null session:

```bash
rpcclient <TARGET_IP> -U "" -N
```

At the RPC prompt, enumerate domain users:

```text
enumdomusers
```

The output reveals domain accounts including `s.smith`, `r.thompson`, `arksvc`, and `BackupSvc`. These names provide useful targets for LDAP and SMB enumeration.

![Cascade walkthrough evidence 03 — RPC domain user enumeration](assets/cascade-stage-03.png)

### 4. Enumerate LDAP

Query the LDAP directory for domain information and account attributes:

```bash
ldapsearch -x \
  -H ldap://<TARGET_IP> \
  -b 'DC=cascade,DC=local' \
  '(objectClass=*)'
```

The report identifies the domain naming context and reviews the returned attributes. LDAP exposes additional user information that is not available from the initial SMB listing.

![Cascade walkthrough evidence 04 — LDAP enumeration](assets/cascade-stage-04.png)

### 5. Identify the Legacy Password Attribute

The LDAP output contains an attribute named:

```text
cascadeLegacyPwd
```

The report identifies this attribute on a user object and notes that its value is Base64-encoded. Base64 is an encoding mechanism, not encryption, so the value can be decoded directly.

The original screenshot shows the attribute in the LDAP output. Treat the decoded value as a credential and do not copy it into a public repository.

![Cascade walkthrough evidence 05 — LDAP legacy password attribute](assets/cascade-stage-05.png)

### 6. Decode the Base64 Value

Decode the retrieved value locally:

```bash
echo '<BASE64_VALUE>' | base64 -d
```

The report confirms that the decoded value is a password. This credential is used for the next authenticated SMB enumeration stage.

![Cascade walkthrough evidence 06 — Base64 decoding](assets/cascade-stage-06.png)

## Authenticated SMB Enumeration

### 7. Enumerate SMB as Ryan Thompson

Use the recovered lab credential to enumerate the shares as `r.thompson`:

```bash
smbmap -H <TARGET_IP> \
  -u 'r.thompson' \
  -p '<R_THOMPSON_PASSWORD>'
```

The report identifies accessible shares and read permissions. The `Data` share is particularly useful for the next stage.

![Cascade walkthrough evidence 07 — SMB enumeration as r.thompson](assets/cascade-stage-07.png)

### 8. Download the Accessible Share Contents

Connect to the share:

```bash
smbclient //<TARGET_IP>/Data \
  -U 'r.thompson'
```

Enumerate the directory structure and retrieve the relevant files. The original walkthrough downloads the available share contents for local review.

Keep downloaded files in a dedicated working directory and preserve the folder structure so that configuration files can be traced to their original locations.

![Cascade walkthrough evidence 08 — SMB share enumeration and file retrieval](assets/cascade-stage-08.png)

## VNC Credential Recovery

### 9. Locate the VNC Configuration for s.smith

The retrieved files include a VNC configuration file associated with `s.smith`. Inspect the configuration:

```bash
cat 'VNC Install.reg'
```

The registry content contains a `Password` value stored in the VNC-specific encoded format. This is not ordinary Base64; it uses the encoding employed by the VNC implementation.

![Cascade walkthrough evidence 09 — VNC registry configuration](assets/cascade-stage-09.png)

### 10. Decode the VNC Password

The original report references the `VNCDecrypt` utility:

[ billchaison/VNCDecrypt — GitHub](https://github.com/billchaison/VNCDecrypt)

Use the tool to decode the VNC password value recovered from the registry file. The screenshot records the utility invocation and output.

Do not publish the recovered password. Keep it in private lab notes and use a placeholder in any public documentation.

![Cascade walkthrough evidence 10 — VNC password decryption](assets/cascade-stage-10.png)

## Initial Shell and User Flag

### 11. Establish a Remote Shell

Use the recovered lab credential to establish the remote session shown in the report. The screenshot records a successful Evil-WinRM connection and the resulting Windows command prompt.

Verify the current identity:

```powershell
whoami
```

![Cascade walkthrough evidence 11 — Initial remote shell](assets/cascade-stage-11.png)

### 12. Retrieve the User Flag

Navigate to the user's Desktop and read the flag:

```powershell
cd C:\Users\s.smith\Desktop
dir
type user.txt
```

The screenshot confirms that `user.txt` is present and records successful retrieval. The flag value is not repeated in this README.

![Cascade walkthrough evidence 12 — User flag retrieval](assets/cascade-stage-12.png)

## Audit Application Analysis

### 13. Enumerate the Audit Application Directory

Further enumeration identifies an Audit application directory:

```powershell
cd C:\Shares\Audit
dir
```

The directory contains the `CascAudit.exe` application, supporting DLLs, an `Audit.db` database directory, and a batch file used to launch the application.

The report identifies the database and application as the next source of credential information.

![Cascade walkthrough evidence 13 — Audit application directory](assets/cascade-stage-13.png)

### 14. Retrieve and Identify the Application Files

The report downloads the application files for local analysis and identifies `CascAudit.exe` as a .NET executable.

A file-type check can confirm the executable format:

```bash
file CascAudit.exe
```

The application and its supporting database should be examined together because the executable describes how the database is accessed.

![Cascade walkthrough evidence 14 — CascAudit executable identification](assets/cascade-stage-14.png)

### 15. Analyse CascAudit and Audit.db

Open the .NET executable in an appropriate .NET decompiler or debugger and inspect the database access logic. The report places a breakpoint at the SQLite connection code and examines the local variables when the application opens `Audit.db`.

The debugger's Locals view exposes credential values used by the application. This demonstrates that secrets are stored in, or retrievable from, the local application database.

The screenshot contains sensitive values; they are deliberately omitted from this README.

![Cascade walkthrough evidence 15 — Debugging CascAudit and inspecting SQLite connection variables](assets/cascade-stage-15.png)

### 16. Use the Recovered Credentials

The report uses the credentials recovered from the Audit application to authenticate as the next domain user. The account used in the following stage is `arksvc`.

Validate the credential against the target's available remote services and keep the password private.

![Cascade walkthrough evidence 16 — Recovered application credentials](assets/cascade-stage-16.png)

## arksvc Enumeration

### 17. Establish a Shell and Review Account Privileges

The report establishes an Evil-WinRM session as `arksvc` and reviews the account's privileges and group memberships.

Useful enumeration commands include:

```powershell
whoami
whoami /priv
whoami /groups
net user arksvc /domain
```

The screenshot shows the account information and group memberships. The account is a member of `AD Recycle Bin` and `IT`, in addition to the standard domain group membership.

![Cascade walkthrough evidence 17 — arksvc privileges and group membership](assets/cascade-stage-17.png)

## Deleted Active Directory Objects

### 18. Enumerate Deleted Objects

The report investigates deleted Active Directory objects and identifies entries that may retain useful attributes. The screenshot shows deleted-object enumeration output, including object names, distinguished names, object classes and deletion status.

Deleted objects may retain attributes that are not normally visible through standard user enumeration. Their exposure should therefore be included in an Active Directory security review.

![Cascade walkthrough evidence 18 — Deleted Active Directory objects](assets/cascade-stage-18.png)

### 19. Inspect the TempAdmin Object

One deleted account is particularly interesting: `TempAdmin`.

The report retrieves the object's attributes and identifies a `cascadeLegacyPwd` value. As with the earlier LDAP finding, this value is Base64-encoded rather than encrypted.

The screenshot records the deleted object's details and the legacy password attribute. The credential itself is not reproduced here.

![Cascade walkthrough evidence 19 — TempAdmin deleted-object attributes](assets/cascade-stage-19.png)

### 20. Decode the TempAdmin Password

Decode the Base64 value:

```bash
echo '<TEMPADMIN_BASE64_VALUE>' | base64 -d
```

The report identifies the decoded value as the credential used for the final Administrator access. Because this is a privileged credential, it must be treated as highly sensitive.

![Cascade walkthrough evidence 20 — TempAdmin Base64 password decoding](assets/cascade-stage-20.png)

## Administrator Access

### 21. Authenticate as Administrator

Use the recovered lab credential to connect through Evil-WinRM:

```bash
evil-winrm -i <TARGET_IP> \
  -u 'Administrator' \
  -p '<ADMINISTRATOR_PASSWORD>'
```

Verify the identity:

```powershell
whoami
```

The final screenshot confirms an Administrator session.

![Cascade walkthrough evidence 21 — Administrator Evil-WinRM session and root flag](assets/cascade-stage-21.png)

### 22. Retrieve the Root Flag

Navigate to the Administrator Desktop and read the root flag:

```powershell
cd C:\Users\Administrator\Desktop
dir
type root.txt
```

The screenshot records the successful root flag retrieval. The flag value is not repeated in this README.

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Anonymous SMB access | Medium | Exposes initial share and service information |
| RPC user enumeration | Medium | Enables domain account discovery |
| Legacy password stored in LDAP attribute | High | Exposes a credential through a reversible encoding |
| Readable SMB share contents | High | Exposes user files and configuration data |
| Recoverable VNC password | High | Allows reuse of a stored remote-access credential |
| Credentials recoverable from Audit application/database | High | Exposes another domain account's credentials |
| Sensitive data retained in deleted AD objects | High | Allows recovery of legacy account attributes |
| Base64-encoded TempAdmin password | Critical | Exposes a privileged credential through reversible encoding |
| Administrator access obtained | Critical | Demonstrates full compromise of the host |

## Remediation Recommendations

- Disable anonymous SMB access where it is not explicitly required.
- Restrict SMB share permissions and review access to user and application data.
- Limit RPC enumeration and restrict unauthenticated access to domain information.
- Remove legacy password attributes such as `cascadeLegacyPwd` from Active Directory.
- Never store plaintext passwords in reversible encodings such as Base64.
- Rotate all credentials exposed through LDAP attributes and configuration files.
- Remove or secure VNC configuration files containing recoverable passwords.
- Use modern, centrally managed remote-access authentication and unique credentials.
- Protect application databases with appropriate file-system permissions and encryption.
- Avoid storing reusable credentials in application databases or local configuration.
- Review .NET applications for hard-coded secrets and insecure credential storage.
- Restrict access to debugging interfaces and production application binaries.
- Review deleted Active Directory objects for sensitive retained attributes.
- Secure and monitor the Active Directory Recycle Bin and deleted-object access.
- Remove stale accounts and rotate credentials associated with deleted identities.
- Apply least privilege to service accounts and review group memberships regularly.
- Monitor credential reuse, unusual WinRM access and privileged account logons.
- Use strong, unique passwords and multi-factor authentication where supported.
- Rotate privileged credentials after any suspected exposure.

## References

- [Hack The Box — Cascade](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [SMBMap](https://github.com/ShawnDEvans/smbmap)
- [Impacket](https://github.com/fortra/impacket)
- [VNCDecrypt](https://github.com/billchaison/VNCDecrypt)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [Microsoft — Active Directory Recycle Bin](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/active-directory-recycle-bin)
- [Microsoft — LDAP Query Syntax](https://learn.microsoft.com/en-us/windows/win32/adsi/search-filter-syntax)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

---

*All 21 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX order: Nmap scan; anonymous SMB enumeration; RPC user enumeration; LDAP enumeration; legacy password attribute; Base64 decoding; SMB enumeration as r.thompson; share enumeration and download; VNC registry configuration; VNC password decryption; initial remote shell; user flag; Audit application directory; CascAudit executable identification; .NET debugging and SQLite credential inspection; recovered application credentials; arksvc privileges and group membership; deleted Active Directory objects; TempAdmin attributes; Base64 decoding of the TempAdmin password; and final Administrator session/root flag. The original screenshots may contain lab secrets; this README does not reproduce recovered passwords or credentials. Replace the target IP with the address assigned to your current HTB instance.*
