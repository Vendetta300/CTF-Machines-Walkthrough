# Active — Hack The Box Walkthrough

A walkthrough of the **Active** machine on Hack The Box, covering Windows network reconnaissance, SMB share enumeration, anonymous access to the `Replication` share, Group Policy Preferences (GPP) credential discovery, GPP `cpassword` decryption, Kerberoasting, offline service-ticket password auditing, and privilege escalation to `NT AUTHORITY\SYSTEM` using Impacket PsExec.

The initial Nmap scan identifies a Windows domain controller exposing typical Active Directory services. SMB enumeration shows that the `Replication` share is readable. Anonymous access to this share exposes the `active.htb` domain directory, including Group Policy files. Under the Group Policy Preferences path, the report finds `Groups.xml`, which contains a GPP `cpassword` value. The value is decrypted with `gpp-decrypt`, revealing credentials for the `SVC_TGS` account.

The recovered service-account credentials provide authenticated SMB access. The report then performs Kerberoasting and obtains a service-ticket hash for the Administrator account. Hashcat is used to audit the ticket offline and recover the Administrator password. Finally, Impacket PsExec authenticates to the target and creates a remote service, resulting in a shell running as `NT AUTHORITY\SYSTEM`. The user and root flags are retrieved from the corresponding Desktop directories.

> **Disclaimer:** This walkthrough is for the retired, intentionally vulnerable Hack The Box machine only. Test only systems you own or have explicit permission to assess. The target address, credentials, hashes, and flags are lab-specific. Do not reuse recovered credentials or expose secrets from real environments.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Active |
| Difficulty | Easy |
| Operating System | Windows Server 2008 R2 (as indicated by the scan evidence) |
| Domain | `active.htb` |
| Target IP in report | `10.129.221.13` (HTB instance IP; changes per session) |
| Primary Services | SMB, RPC, LDAP, Kerberos, DNS |
| Initial Access Vector | Anonymous SMB access to `Replication` |
| Credential Exposure | Group Policy Preferences `Groups.xml` |
| Credential Recovery | GPP `cpassword` decryption |
| Service Account | `SVC_TGS` |
| Kerberos Attack | Kerberoasting |
| Offline Password Audit | Hashcat |
| Privilege Escalation | Administrator credential recovery and Impacket PsExec |
| Final Access | `NT AUTHORITY\SYSTEM` |

## Scope

The assessment covers network service discovery, SMB share and permission enumeration, anonymous SMB access, Group Policy directory inspection, discovery of exposed GPP credentials, `cpassword` decryption, authenticated SMB access, Kerberos service-ticket enumeration, Kerberoasting, offline password auditing, administrative authentication, and remote SYSTEM access.

## Objectives

- Identify the exposed Windows and Active Directory services.
- Enumerate SMB shares and identify accessible resources.
- Access the `Replication` share anonymously.
- Browse the `active.htb` domain policy directory.
- Locate `Groups.xml` under Group Policy Preferences.
- Extract and decrypt the GPP `cpassword` value.
- Use the recovered service-account credentials for authenticated enumeration.
- Request Kerberos service-ticket material for the Administrator account.
- Audit the Kerberoast hash with Hashcat.
- Authenticate as Administrator using the recovered credential.
- Obtain a SYSTEM shell with Impacket PsExec.
- Retrieve the user and root flags.

## Skills & Tools

`Nmap` · `SMBMap` · `smbclient` · `SMB` · `SYSVOL` · `Group Policy Preferences` · `Groups.xml` · `gpp-decrypt` · `Kerberos` · `Kerberoasting` · `Impacket` · `GetUserSPNs.py` · `Hashcat` · `PsExec`

## Attack Path

```text
Nmap reconnaissance
        |
        v
SMB share enumeration
        |
        v
Identify readable Replication share
        |
        v
Anonymous SMB access
        |
        v
Browse active.htb Policies directory
        |
        v
Locate Group Policy Preferences Groups.xml
        |
        v
Extract GPP cpassword
        |
        v
Decrypt cpassword with gpp-decrypt
        |
        v
Recover SVC_TGS credentials
        |
        v
Authenticated SMB enumeration
        |
        v
Kerberoast Administrator service ticket
        |
        v
Offline hash audit with Hashcat
        |
        v
Recover Administrator password
        |
        v
Impacket PsExec
        |
        v
NT AUTHORITY\SYSTEM
        |
        v
Retrieve user.txt and root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -sC -sV -p- <TARGET_IP>
```

The scan identifies a Windows host exposing Active Directory and file-sharing services. The important attack surface includes SMB, RPC, LDAP, Kerberos, and DNS. The machine's domain context is `active.htb`.

![Active walkthrough evidence 01 — Nmap scan](assets/active-stage-01.png)

## SMB Enumeration

### 2. Enumerate SMB Shares and Permissions

Use SMBMap to enumerate the target's shares and identify which resources are accessible:

```bash
smbmap -H <TARGET_IP>
```

The report shows that most administrative shares are inaccessible, while the `Replication` share is readable. This share is the initial entry point for file-system enumeration.

![Active walkthrough evidence 02 — SMBMap share enumeration](assets/active-stage-02.png)

### 3. Access the Replication Share Anonymously

Connect to the `Replication` share using an anonymous SMB session:

```bash
smbclient //<TARGET_IP>/Replication -N
```

List the share contents:

```text
ls
```

The share contains the `active.htb` directory. This is a significant finding because it exposes domain policy data to an unauthenticated user.

![Active walkthrough evidence 03 — Anonymous Replication access](assets/active-stage-03.png)

### 4. Browse the Active Directory Policy Files

Navigate through the domain directory:

```text
cd active.htb
ls
```

The report identifies the `Policies` directory, alongside other domain-related folders such as `DfsrPrivate` and `scripts`.

Continue into the policy directory:

```text
cd Policies
ls
```

The directory contains Group Policy Object folders identified by GUIDs.

![Active walkthrough evidence 04 — Domain directory enumeration](assets/active-stage-04.png)

### 5. Locate Group Policy Preferences

The report inspects the relevant Group Policy folder and navigates to:

```text
Machine/Preferences/Groups
```

The directory contains `Groups.xml`. Group Policy Preferences XML files may contain configuration values, including legacy password fields. In older GPP deployments, the `cpassword` attribute can expose encrypted credentials that are recoverable with the publicly documented Microsoft GPP key.

![Active walkthrough evidence 05 — Group Policy folder enumeration](assets/active-stage-05.png)

### 6. Retrieve and Inspect Groups.xml

Download the file from the SMB session:

```text
get Groups.xml
```

Inspect the XML locally:

```bash
cat Groups.xml
```

The report identifies a `cpassword` value in the Group Policy Preferences file. This is the credential material used in the next stage.

![Active walkthrough evidence 06 — Groups.xml discovery](assets/active-stage-06.png)

## GPP Credential Recovery

### 7. Decrypt the GPP cpassword

Use `gpp-decrypt` to recover the plaintext value from the `cpassword` field:

```bash
gpp-decrypt '<CPASSWORD_VALUE>'
```

The report recovers credentials associated with the `SVC_TGS` account. This is a legacy Group Policy Preferences exposure: the encryption used by GPP was not sufficient to protect stored passwords because the decryption key was publicly documented.

Do not publish the recovered password in the README or reuse it outside the lab.

![Active walkthrough evidence 07 — GPP cpassword decryption](assets/active-stage-07.png)

### 8. Enumerate SMB with the Recovered Service Account

Use the recovered service-account credentials to enumerate SMB permissions again:

```bash
smbmap -H <TARGET_IP> -u 'SVC_TGS' -p '<RECOVERED_PASSWORD>'
```

The authenticated enumeration confirms access to additional shares, including read-only access to domain resources. The recovered account is also suitable for Kerberos service-ticket enumeration.

![Active walkthrough evidence 08 — Authenticated SMB enumeration](assets/active-stage-08.png)

## Kerberoasting

### 9. Request a Kerberos Service Ticket

The report uses the `SVC_TGS` credentials to request service-ticket material for accounts with registered Service Principal Names (SPNs).

A typical Impacket command is:

```bash
impacket-GetUserSPNs active.htb/SVC_TGS:'<RECOVERED_PASSWORD>' \
  -dc-ip <TARGET_IP> \
  -request
```

The report obtains a Kerberos service-ticket hash associated with the Administrator account. This hash can be audited offline without further interaction with the domain controller.

![Active walkthrough evidence 09 — Kerberoast service enumeration](assets/active-stage-09.png)

### 10. Save the Kerberoast Hash

Save the returned ticket hash to a file for offline password auditing:

```bash
nano hash.txt
```

Paste the complete hash returned by `GetUserSPNs` into the file. Keep the hash private because it is credential material and may enable offline password recovery.

![Active walkthrough evidence 10 — Captured service-ticket hash](assets/active-stage-10.png)

### 11. Audit the Service Ticket with Hashcat

The report uses Hashcat to audit the Kerberoast hash against a wordlist. For the common Kerberos 5 TGS-REP etype 23 format, use mode `13100`:

```bash
hashcat -m 13100 hash.txt <WORDLIST_PATH>
```

The screenshot shows Hashcat processing the ticket hash. The recovered password is then used to authenticate to the target as Administrator.

![Active walkthrough evidence 11 — Hashcat Kerberoast audit](assets/active-stage-11.png)

### 12. Review the Recovered Password Result

The report confirms that the Kerberoast hash has been successfully audited and the Administrator credential recovered. The original evidence includes the recovered result; the secret is intentionally not reproduced in this README.

This completes the credential-recovery stage and provides the authentication material required for the final access step.

![Active walkthrough evidence 12 — Hashcat result](assets/active-stage-12.png)

## Privilege Escalation and Flags

### 13. Obtain a SYSTEM Shell with Impacket PsExec

Use Impacket PsExec with the recovered Administrator credentials:

```bash
impacket-psexec active.htb/Administrator:'<RECOVERED_PASSWORD>'@<TARGET_IP>
```

PsExec authenticates over SMB, creates and starts a remote service, and provides an interactive command shell. Verify the security context:

```cmd
whoami
```

The report confirms that the resulting shell runs as:

```text
nt authority\system
```

This demonstrates full SYSTEM-level compromise of the Windows host.

![Active walkthrough evidence 13 — Impacket PsExec SYSTEM shell](assets/active-stage-13.png)

### 14. Retrieve the User Flag

The report retrieves the user flag from the `SVC_TGS` user's Desktop:

```cmd
cd C:\Users\SVC_TGS\Desktop
type user.txt
```

The screenshot confirms the user flag file and its contents. The flag value is not repeated in the README.

![Active walkthrough evidence 14 — User flag](assets/active-stage-14.png)

### 15. Retrieve the Root Flag

With SYSTEM-level access, navigate to the Administrator Desktop and read the root flag:

```cmd
cd C:\Users\Administrator\Desktop
type root.txt
```

The report confirms successful retrieval of `root.txt`, completing the machine.

![Active walkthrough evidence 15 — Root flag](assets/active-stage-15.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Anonymous read access to the `Replication` SMB share | High | Exposes domain policy files without authentication |
| Group Policy Preferences XML readable by anonymous users | High | Allows unauthorised retrieval of stored policy configuration |
| GPP `cpassword` exposed in `Groups.xml` | Critical | Enables recovery of a service-account password using the publicly known GPP decryption key |
| Weak service-account password | High | Enables authenticated domain access and Kerberoasting |
| Kerberoastable Administrator service ticket | Critical | Exposes Administrator ticket material for offline password auditing |
| Recoverable Administrator password | Critical | Enables privileged authentication to the host |
| SYSTEM access through PsExec | Critical | Demonstrates full compromise of the Windows machine |

## Remediation Recommendations

- Remove anonymous access to SMB shares, especially `Replication`, `SYSVOL`, and other domain policy resources.
- Review SMB share and NTFS permissions to ensure unauthenticated users cannot read sensitive files.
- Remove all legacy Group Policy Preferences password entries and any exposed `cpassword` values.
- Rotate every password that may have been stored in GPP XML files.
- Do not store passwords in Group Policy Preferences or other replicated policy files.
- Use Group Managed Service Accounts (gMSAs) or another secure secrets-management mechanism for service identities.
- Enforce long, unique passwords for service accounts and privileged users.
- Review accounts with registered SPNs and minimise unnecessary service-account privileges.
- Monitor for Kerberoasting activity and unusual service-ticket requests.
- Restrict privileged accounts from being used as service accounts.
- Apply least privilege to domain accounts and administrative groups.
- Restrict remote service creation and administrative SMB access.
- Monitor Windows service installation, privileged logons, and suspicious PsExec-like activity.
- Upgrade unsupported Windows Server versions and apply current security updates.

## References

- [Hack The Box — Active](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [SMBMap](https://github.com/ShawnDEvans/smbmap)
- [Impacket](https://github.com/fortra/impacket)
- [Hashcat](https://hashcat.net/hashcat/)
- [Microsoft — MS14-025: Vulnerability in Group Policy Preferences](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2014/ms14-025)
- [MITRE ATT&CK — Kerberoasting](https://attack.mitre.org/techniques/T1558/003/)
- [Microsoft — Group Policy Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)

---

*All 15 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow the original DOCX order: Nmap scan; SMBMap share enumeration; anonymous Replication share access; active.htb directory listing; Policies GUID directory listing; Groups.xml discovery; GPP cpassword decryption; authenticated SMB enumeration as SVC_TGS; Kerberos service-ticket enumeration; saved Kerberoast hash; Hashcat audit; Hashcat result; Impacket PsExec SYSTEM shell; user flag from the SVC_TGS Desktop; and root flag from the Administrator Desktop. Commands use placeholders for target addresses and credentials. The original screenshot order is preserved.*
