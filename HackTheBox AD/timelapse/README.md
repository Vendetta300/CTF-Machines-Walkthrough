# Timelapse — Hack The Box Walkthrough

A walkthrough of the **Timelapse** machine on Hack The Box, covering Windows Active Directory reconnaissance, SMB share enumeration, password-protected ZIP discovery, LAPS documentation review, PFX certificate password recovery, certificate extraction, WinRM authentication, Windows host enumeration, and privilege escalation through membership in the `LAPS_Readers` group.

The initial Nmap scan identifies a Windows Server domain controller exposing SMB, LDAP, Kerberos, DNS and WinRM-related services. SMB enumeration reveals a `Shares` share containing LAPS documentation and a password-protected backup archive. The archive contains a PFX certificate named `legacy_dev_auth.pfx`.

The walkthrough cracks the archive password and then recovers the PFX password. The certificate is associated with the `legacy` identity. Its private key and public certificate are extracted from the PFX file and used for certificate-based authentication to WinRM, providing an initial shell.

Further host enumeration reveals the `svc_deploy` account. This account is a member of `LAPS_Readers`, a group that can read Local Administrator Password Solution (LAPS) credentials. The LAPS password for the domain controller computer account `DC01` is retrieved from Active Directory and used to authenticate as the domain Administrator. The final root flag is located in the `TRX` user's Desktop directory.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target IP addresses, domain names, usernames, passwords, hashes, PFX files, private keys and flags are lab-specific. Passwords, private-key material and flag values are intentionally not reproduced in this README.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Timelapse |
| Operating System | Windows Server |
| Domain | `timelapse.htb` |
| Domain Controller | `DC01` |
| Primary Services | SMB, LDAP, Kerberos, DNS, WinRM |
| Initial Enumeration | Nmap, SMBMap, smbclient |
| Initial Credential Discovery | Password-protected ZIP and PFX certificate |
| Initial Access | Certificate-based WinRM authentication |
| Initial Identity | `legacy` |
| Privilege Escalation | LAPS password access through `LAPS_Readers` |
| Tools | Nmap, SMBMap, smbclient, John the Ripper, OpenSSL, Evil-WinRM, WinPEAS, PowerShell, LAPS tooling |
| Final Access | Domain Administrator |

## Scope

The assessment covers network and service discovery, SMB share enumeration, archive inspection, password recovery for a protected ZIP and PFX certificate, certificate and private-key extraction, certificate-based WinRM authentication, Windows host enumeration, PowerShell history review, local and domain account discovery, LAPS group membership analysis, retrieval of the domain controller's LAPS password and administrative access.

## Objectives

- Identify the target's exposed services and Active Directory domain.
- Enumerate SMB shares and inspect the `Shares` directory.
- Identify the password-protected backup archive and LAPS documentation.
- Recover the ZIP archive password.
- Locate and recover the password for `legacy_dev_auth.pfx`.
- Extract the certificate and private key from the PFX file.
- Authenticate to WinRM using the certificate identity.
- Enumerate the Windows host and user accounts.
- Identify the `svc_deploy` account and its group memberships.
- Confirm membership in `LAPS_Readers`.
- Retrieve the LAPS password for the `DC01` computer account.
- Authenticate as the domain Administrator and retrieve the root flag.

## Skills & Tools

`Nmap` · `SMB` · `SMBMap` · `smbclient` · `ZIP Password Recovery` · `John the Ripper` · `PFX` · `OpenSSL` · `X.509 Certificates` · `WinRM` · `Evil-WinRM` · `WinPEAS` · `PowerShell` · `Active Directory` · `LAPS`

## Attack Path

```text
Nmap reconnaissance
        |
        v
SMB share enumeration
        |
        v
Enumerate Shares directory
        |
        v
Discover password-protected ZIP archive
        |
        v
Recover ZIP password
        |
        v
Extract LAPS documentation and legacy_dev_auth.pfx
        |
        v
Recover PFX password
        |
        v
Extract private key and public certificate
        |
        v
Certificate-based WinRM authentication
        |
        v
Initial shell as legacy
        |
        v
Windows host and account enumeration
        |
        v
Identify svc_deploy account
        |
        v
Confirm membership in LAPS_Readers
        |
        v
Retrieve LAPS password for DC01
        |
        v
Authenticate as domain Administrator
        |
        v
Retrieve root.txt from TRX user's Desktop
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -p- -T4 -A <TARGET_IP>
```

The scan identifies a Windows domain environment exposing SMB, LDAP, Kerberos, DNS and WinRM-related services. The screenshots show the initial service inventory and domain information for the target.

![Timelapse evidence 01 — Nmap service and version scan](assets/timelapse-stage-01.png)

## SMB Enumeration and Archive Discovery

### 2. Enumerate SMB Shares

Use SMBMap to identify available shares and their permissions:

```bash
smbmap -H <TARGET_IP> -u '<USERNAME>' -p '<PASSWORD>'
```

The screenshot shows the available shares, including `Shares`, `NETLOGON` and `SYSVOL`. The `Shares` share is readable and is the next target for enumeration.

![Timelapse evidence 02 — SMB share enumeration](assets/timelapse-stage-02.png)

### 3. Inspect the Shares Directory

Connect to the SMB server and enumerate the available shares and directories:

```bash
smbclient -L //<TARGET_IP>/ -U '<USERNAME>'
smbclient //<TARGET_IP>/Shares -U '<USERNAME>'
```

The source screenshots show the share listing and the contents of the `Shares` directory. The files include LAPS documentation and a password-protected archive named `winrm_backup.zip`.

![Timelapse evidence 03 — SMB share listing](assets/timelapse-stage-03.png)

![Timelapse evidence 04 — Files in the Shares directory](assets/timelapse-stage-04.png)

### 4. Identify the Protected ZIP Archive

The archive contains a backup set with a PFX certificate and LAPS-related documentation. The ZIP file prompts for a password when opened, so its contents cannot be inspected until the archive password is recovered.

![Timelapse evidence 05 — Password-protected winrm_backup.zip](assets/timelapse-stage-05.png)

### 5. Recover the ZIP Password

Use a ZIP hash extraction tool and a password-auditing utility to test the archive against an appropriate wordlist:

```bash
zip2john winrm_backup.zip > zip.hash
john zip.hash --wordlist=<WORDLIST>
```

The screenshot shows the archive hash being processed and the password recovery completing. The recovered password is intentionally omitted.

![Timelapse evidence 06 — ZIP password recovery](assets/timelapse-stage-06.png)

## PFX Certificate Recovery

### 6. Open the PFX Certificate

After extracting the archive, locate `legacy_dev_auth.pfx`. The certificate file is password protected and contains the certificate and its associated private key.

![Timelapse evidence 07 — Password prompt for legacy_dev_auth.pfx](assets/timelapse-stage-07.png)

### 7. Recover the PFX Password

Extract the PFX password hash and use John the Ripper to test it against a wordlist:

```bash
pfx2john legacy_dev_auth.pfx > pfx.hash
john pfx.hash --wordlist=<WORDLIST>
```

The source screenshot shows the PFX hash being processed and the password recovered. Do not publish the PFX password or the certificate's private key.

![Timelapse evidence 08 — PFX password recovery](assets/timelapse-stage-08.png)

### 8. Inspect the Certificate

After unlocking the PFX file, inspect its certificate details. The source screenshot identifies the certificate identity as `legacy` and shows an RSA private key. Certificate metadata can help establish which account the certificate is intended to authenticate as.

![Timelapse evidence 09 — PFX certificate identity and key details](assets/timelapse-stage-09.png)

![Timelapse evidence 10 — Certificate properties](assets/timelapse-stage-10.png)

![Timelapse evidence 11 — Additional certificate and key properties](assets/timelapse-stage-11.png)

### 9. Extract the Private Key and Public Certificate

Use OpenSSL to extract the private key and public certificate from the PFX archive:

```bash
# Extract the encrypted private key
openssl pkcs12 -in legacy_dev_auth.pfx \
  -nocerts -out legacy_dev_auth.key-enc

# Decrypt the private key
openssl rsa -in legacy_dev_auth.key-enc \
  -out legacy_dev_auth.key

# Extract the public certificate
openssl pkcs12 -in legacy_dev_auth.pfx \
  -clcerts -nokeys -out legacy_dev_auth.crt
```

Protect the private key and do not commit it to a repository. The screenshot shows the extracted certificate and key files.

![Timelapse evidence 12 — Extracting the certificate and private key](assets/timelapse-stage-12.png)

## Certificate-Based WinRM Access

### 10. Authenticate with the Certificate

Use the extracted certificate and matching private key to authenticate to the WinRM service as the certificate identity. The source walkthrough uses Evil-WinRM and obtains a session as `legacy`.

The exact certificate-authentication options depend on the Evil-WinRM version and the lab configuration. Keep the certificate and private key local and protected.

![Timelapse evidence 13 — User flag and initial WinRM session context](assets/timelapse-stage-13.png)

### 11. Enumerate Local Users

Once authenticated, enumerate local user profiles:

```powershell
Get-ChildItem C:\Users
```

The screenshot shows profiles including `Administrator`, `legacy`, `Public`, `svc_deploy` and `TRX`. The `svc_deploy` account is particularly relevant to the subsequent LAPS investigation.

![Timelapse evidence 14 — Local user profile enumeration](assets/timelapse-stage-14.png)

### 12. Run Windows Host Enumeration

Transfer and execute a trusted Windows enumeration utility such as WinPEAS in the authorised lab. Review its output for stored credentials, account permissions, service configuration, group memberships and other privilege-escalation leads.

![Timelapse evidence 15 — WinPEAS enumeration output](assets/timelapse-stage-15.png)

### 13. Review PowerShell History

Inspect the PowerShell history file for commands and account information that may reveal the intended administrative workflow:

```powershell
Get-Content "$env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt"
```

The source screenshot shows PowerShell history containing previous administrative and LAPS-related commands. Shell history can disclose operational details and should be protected from unauthorised access.

![Timelapse evidence 16 — PowerShell history inspection](assets/timelapse-stage-16.png)

## LAPS-Based Privilege Escalation

### 14. Authenticate as svc_deploy

The walkthrough establishes a remote management session using the `svc_deploy` account. The source screenshot shows the account context and the remote PowerShell prompt.

![Timelapse evidence 17 — Evil-WinRM session as svc_deploy](assets/timelapse-stage-17.png)

### 15. Confirm LAPS_Readers Membership

Inspect the account's group memberships:

```cmd
net user svc_deploy
```

The screenshot shows `LAPS_Readers` among the account's global group memberships. This group membership is significant because it grants the ability to read LAPS-managed local administrator passwords in the environment.

![Timelapse evidence 18 — svc_deploy account and group memberships](assets/timelapse-stage-18.png)

### 16. Retrieve the Domain Controller LAPS Password

Use the available LAPS enumeration utility to retrieve managed passwords, or query the relevant computer object using the Active Directory module:

```powershell
Get-ADComputer DC01 -Properties 'ms-Mcs-AdmPwd' |
    Select-Object Name, 'ms-Mcs-AdmPwd'
```

The source screenshots show LAPS enumeration and the `ms-Mcs-AdmPwd` attribute for `DC01`. The actual password is intentionally redacted from this README.

![Timelapse evidence 19 — LAPS password enumeration](assets/timelapse-stage-19.png)

![Timelapse evidence 20 — LAPS utility output](assets/timelapse-stage-20.png)

![Timelapse evidence 21 — DC01 LAPS attribute](assets/timelapse-stage-21.png)

## Domain Administrator Access and Root Flag

### 17. Authenticate as Administrator

Use the retrieved LAPS password for the domain controller's local Administrator account to establish a remote management session. The source screenshot shows a successful Evil-WinRM connection and an identity check confirming the Administrator account.

![Timelapse evidence 22 — Evil-WinRM as Administrator](assets/timelapse-stage-22.png)

### 18. Retrieve the Root Flag

The root flag is located in the `TRX` user's Desktop directory. Navigate to the directory and read `root.txt`:

```powershell
Set-Location C:\Users\TRX\Desktop
Get-ChildItem
Get-Content .\root.txt
```

The final screenshot shows the `root.txt` file and its contents. The flag value is intentionally omitted.

![Timelapse evidence 23 — TRX Desktop and root flag](assets/timelapse-stage-23.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Readable SMB share exposes backup archive and operational documentation | Medium | Provides access to sensitive files and authentication material |
| Password-protected ZIP archive contains a PFX certificate | High | Archive password recovery exposes certificate material |
| PFX certificate is protected by a recoverable password | High | Exposes a private key and certificate identity |
| Certificate enables WinRM authentication | Critical | Provides remote access as the certificate identity |
| PowerShell history contains operational information | Medium | May disclose administrative commands and sensitive workflow details |
| `svc_deploy` belongs to `LAPS_Readers` | Critical | Allows retrieval of managed local administrator passwords |
| LAPS password for DC01 can be read by the account | Critical | Enables administrative access to the domain controller |

## Remediation Recommendations

- Restrict SMB share access and apply least privilege to shared folders.
- Remove backup archives and sensitive administrative documentation from broadly readable shares.
- Use strong, unique passwords for encrypted archives and rotate credentials that may have been exposed.
- Protect PFX files and private keys with strong encryption and secure storage.
- Avoid distributing authentication certificates through general-purpose SMB shares.
- Revoke and reissue certificates if private-key exposure is suspected.
- Restrict certificate-based WinRM authentication to authorised identities and trusted management hosts.
- Protect PowerShell history files and avoid entering secrets directly into interactive command lines.
- Review account group memberships and remove unnecessary membership in `LAPS_Readers`.
- Limit access to LAPS password attributes to explicitly authorised administrators.
- Prefer Windows LAPS where supported and review the security of legacy Microsoft LAPS deployments.
- Monitor reads of LAPS password attributes and unusual access to domain controller computer objects.
- Rotate local administrator passwords after suspected exposure.
- Use separate privileged accounts and privileged access workstations.
- Monitor remote PowerShell and WinRM logons, especially those using certificate authentication.
- Regularly audit SMB permissions, certificate issuance and privileged group membership.

## References

- [Hack The Box](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [SMBMap](https://github.com/ShawnDEvans/smbmap)
- [John the Ripper](https://www.openwall.com/john/)
- [OpenSSL](https://www.openssl.org/docs/)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [WinPEAS](https://github.com/peass-ng/PEASS-ng)
- [Microsoft — Windows LAPS Overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- [Microsoft — Active Directory PowerShell](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)

---

*All 23 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX order. They cover Nmap reconnaissance; SMB share enumeration; the Shares directory and protected ZIP archive; ZIP and PFX password recovery; certificate identity and properties; OpenSSL key and certificate extraction; initial WinRM access; local user enumeration; WinPEAS and PowerShell history; svc_deploy access and LAPS_Readers membership; LAPS password enumeration; DC01 LAPS attribute retrieval; Administrator WinRM access; and root flag retrieval. Passwords, private keys, hashes and flag values are not reproduced in this README.*
