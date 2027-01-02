# Search — Hack The Box Walkthrough

A walkthrough of the **Search** machine on Hack The Box, covering Active Directory reconnaissance, web and TLS enumeration, username discovery, SMB and LDAP enumeration, Kerberos attacks, certificate-based authentication, PowerShell remoting, Group Managed Service Account (gMSA) password retrieval, and domain privilege escalation.

The initial Nmap scan identifies a Windows Server domain controller hosting Active Directory services and a web application. The website exposes employee names and an image containing a password hint. TLS enumeration reveals the `search-RESEARCH-CA` certificate authority. Username candidates are generated from the employee names and validated against the domain.

SMB enumeration exposes a `RedirectedFolders` share containing user files. LDAP enumeration provides additional domain information, while Kerberos and password-spraying attempts help narrow down valid credentials. Further inspection of the redirected user files reveals password-like strings. The walkthrough identifies `Sierra.Frye` as a usable account and retrieves a PFX certificate. After recovering the PFX password and importing the certificate, the certificate is used to authenticate to the PowerShell web-access endpoint on the `RESEARCH` computer.

The final privilege escalation path is identified with BloodHound. `Sierra.Frye`, through membership in `BIRMINGHAM-ITSEC` and `ITSEC`, has `ReadGMSAPassword` rights over `BIR-ADFS-GMSA`. That gMSA has `GenericAll` over `Tristan.Davies`, who is a member of Domain Admins. The walkthrough retrieves the gMSA managed password, resets the Tristan Davies account password, and uses Impacket WMIExec to obtain an administrative shell and retrieve the root flag.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target IP addresses, domain names, usernames, passwords, certificate files, hashes and flags are lab-specific. Secrets and flag values are intentionally not reproduced in this README.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Search |
| Operating System | Windows Server 2019 |
| Domain | `search.htb` |
| Domain Controller | `RESEARCH` |
| Certificate Authority | `search-RESEARCH-CA` |
| Primary Services | HTTP/HTTPS, SMB, LDAP, Kerberos, Active Directory Certificate Services |
| Initial Enumeration | Nmap, Gobuster, testssl/SSLScan, SMB, LDAP |
| Initial Access | SMB-discovered user information and certificate-based authentication |
| Initial User | `Sierra.Frye` |
| Privilege Escalation | gMSA password retrieval and GenericAll over a Domain Admin |
| Tools | Nmap, Gobuster, testssl, namemash, SMBMap, smbclient, LDAPDomainDump, Impacket, Hashcat, Certipy/certificate tools, BloodHound, PowerShell |
| Final Access | Domain Administrator (`Tristan.Davies`) |

## Scope

The assessment covers network and service discovery, web content review, TLS certificate enumeration, username generation, SMB share and file enumeration, LDAP domain enumeration, Kerberos user and service-ticket attacks, password spraying, certificate and PFX handling, PowerShell Web Access, BloodHound relationship analysis, gMSA managed-password retrieval, Active Directory account modification and remote administrative access.

## Objectives

- Identify the domain controller and exposed services.
- Enumerate the web application and collect employee names.
- Review the image-based password hint and TLS certificate details.
- Generate and validate likely domain usernames.
- Enumerate SMB shares and inspect redirected user folders.
- Collect domain information using LDAP.
- Investigate Kerberos and password-spraying opportunities.
- Identify a valid account and obtain its PFX certificate.
- Recover the certificate password and import the certificate.
- Authenticate to the PowerShell Web Access endpoint.
- Enumerate Active Directory relationships with BloodHound.
- Identify the gMSA password-reading relationship.
- Retrieve the gMSA managed password.
- Use the gMSA's rights over a Domain Admin account.
- Obtain a remote administrative shell and retrieve the root flag.

## Skills & Tools

`Nmap` · `Gobuster` · `TLS Enumeration` · `SMB` · `LDAP` · `Kerberos` · `Password Spraying` · `Hashcat` · `PFX Certificates` · `PowerShell Web Access` · `BloodHound` · `gMSA` · `Active Directory ACLs` · `Impacket WMIExec`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Web enumeration and employee-name discovery
        |
        v
TLS certificate enumeration
        |
        v
Generate username candidates
        |
        v
SMB and LDAP enumeration
        |
        v
Inspect RedirectedFolders user files
        |
        v
Kerberos and password-spraying attempts
        |
        v
Identify Sierra.Frye credentials and PFX certificate
        |
        v
Recover PFX password and import certificate
        |
        v
Authenticate to PowerShell Web Access on RESEARCH
        |
        v
BloodHound relationship analysis
        |
        v
ReadGMSAPassword over BIR-ADFS-GMSA
        |
        v
Retrieve gMSA managed password
        |
        v
GenericAll over Tristan.Davies (Domain Admins)
        |
        v
Reset account password
        |
        v
Impacket WMIExec as Tristan.Davies
        |
        v
Administrator access and root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -p- -T4 -A <TARGET_IP>
```

The scan identifies a Windows Server host exposing Active Directory services and web services. The screenshots show the initial port and service inventory.

![Search evidence 01 — Nmap service and version scan](assets/search-stage-01.png)

### 2. Web Directory Enumeration

Enumerate the web server to discover additional paths and content:

```bash
gobuster dir \
  -u http://<TARGET_IP>/ \
  -w /usr/share/wordlists/dirb/common.txt
```

The screenshot shows Gobuster discovering the website's paths while the employee/team section is visible in the background.

![Search evidence 02 — Gobuster web enumeration](assets/search-stage-02.png)

### 3. Collect Employee Names and Review the Website

The website's team page exposes employee names that can be used to generate likely Active Directory usernames. The screenshots show the employee list and the main website content.

![Search evidence 03 — Employee names on the website](assets/search-stage-03.png)

![Search evidence 04 — Search website home page](assets/search-stage-04.png)

### 4. Inspect the Image-Based Password Hint

One of the website images contains a calendar with highlighted text that appears to provide a password hint. Record the clue as an enumeration lead and validate it only within the authorised lab.

![Search evidence 05 — Password hint embedded in a website image](assets/search-stage-05.png)

## TLS, Username and SMB Enumeration

### 5. Enumerate TLS and the Certificate

Use a TLS enumeration tool to inspect the HTTPS service and certificate:

```bash
sslscan <TARGET_IP>
```

The certificate output identifies the subject `research.search.htb` and issuer `search-RESEARCH-CA`. This indicates that Active Directory Certificate Services is part of the environment and may be relevant to later authentication.

![Search evidence 06 — TLS service enumeration](assets/search-stage-06.png)

![Search evidence 07 — TLS certificate details and CA issuer](assets/search-stage-07.png)

### 6. Generate Username Candidates

Use the employee names collected from the website to generate common username formats:

```bash
python3 namemash.py usernames.txt
```

The screenshot shows candidate combinations generated from names such as Hope Sharp and Keely Lyons. These candidates are used in the subsequent domain enumeration.

![Search evidence 08 — Username candidate generation](assets/search-stage-08.png)

### 7. Validate Domain Users

Use the generated username list with the available domain enumeration techniques. The source screenshot shows the domain controller responding to username checks and identifying candidate accounts.

![Search evidence 09 — Domain username validation](assets/search-stage-09.png)

### 8. Enumerate SMB Shares

Enumerate SMB shares and their permissions:

```bash
smbmap -H <TARGET_IP> -u '<USERNAME>'
```

The screenshot shows shares including `ADMIN$`, `C$`, `CertEnroll`, `helpdesk`, `IPC$`, `NETLOGON`, `RedirectedFolders` and `SYSVOL`. The `RedirectedFolders` share is particularly interesting because it is accessible for further inspection.

![Search evidence 10 — SMB share enumeration and permissions](assets/search-stage-10.png)

### 9. Inspect RedirectedFolders

Connect to the redirected folders share:

```bash
smbclient //<TARGET_IP>/RedirectedFolders -U '<USERNAME>'
```

List the available user directories. The screenshot shows numerous employee folders, which provide a source of user-specific files and potentially useful information.

![Search evidence 11 — RedirectedFolders share contents](assets/search-stage-11.png)

### 10. Enumerate LDAP

Use LDAPDomainDump to collect domain information:

```bash
ldapdomaindump \
  -u 'search.htb\<USERNAME>' \
  -p '<PASSWORD>' \
  <TARGET_IP>
```

The tool produces HTML and JSON reports containing domain users, groups, computers, policies and other directory information.

![Search evidence 12 — LDAP domain enumeration](assets/search-stage-12.png)

![Search evidence 13 — LDAPDomainDump report files](assets/search-stage-13.png)

### 11. Review Domain User Information

Review the generated domain user report. The screenshot shows a table of users and their attributes, including group memberships and account information. This data helps correlate website names, SMB folders and domain accounts.

![Search evidence 14 — LDAP domain users report](assets/search-stage-14.png)

## Kerberos and Credential Discovery

### 12. Investigate Kerberos Authentication

The walkthrough proceeds with Kerberos enumeration and ticket-based credential discovery. The source screenshot shows the collected ticket/hash material. Treat all ticket data as authentication secrets.

![Search evidence 15 — Kerberos enumeration output](assets/search-stage-15.png)

### 13. Analyse the Captured Hash

Use Hashcat to test the captured hash against an appropriate password list. Select the mode that matches the exact hash format:

```bash
hashcat -m <HASH_MODE> <HASH_FILE> <WORDLIST>
```

The screenshots show Hashcat processing the captured material. Do not publish recovered passwords or hashes.

![Search evidence 16 — Hashcat password analysis](assets/search-stage-16.png)

![Search evidence 17 — Hashcat output and recovered material](assets/search-stage-17.png)

### 14. Continue Password Validation

The recovered credentials do not provide the expected access through the services initially tested. The walkthrough continues by checking the SMB access available to the identified accounts and performing further validation against the final user list.

![Search evidence 18 — Additional account and service validation](assets/search-stage-18.png)

### 15. Review SMB Access for Additional Accounts

The source screenshot shows another SMB share-permission check. Although the account is authenticated, the available permissions do not yet provide the required access. Continue with the user-file information collected from the redirected folders.

![Search evidence 19 — SMB permissions for an additional account](assets/search-stage-19.png)

### 16. Inspect User Files for Credential Clues

The walkthrough identifies unusual password-like strings in files under the redirected user folders. Consolidating these strings allows the tester to correlate candidate passwords with the usernames collected earlier.

The spreadsheet screenshot shows the extracted first names, last names, password-like values and generated username column. Treat this information as credential material and do not publish the values.

![Search evidence 20 — User-file enumeration and candidate data](assets/search-stage-20.png)

![Search evidence 21 — Extracted user-file contents](assets/search-stage-21.png)

![Search evidence 22 — Consolidated username and password candidates](assets/search-stage-22.png)

### 17. Validate Sierra.Frye

The next SMB enumeration stage uses the `Sierra.Frye` account. The screenshots show authenticated access to the redirected folder and the user's directory contents, including `user.txt` and additional files.

![Search evidence 23 — SMB access as Sierra.Frye](assets/search-stage-23.png)

![Search evidence 24 — Sierra.Frye redirected folder contents](assets/search-stage-24.png)

The source notes also show a retrieved user file and a text file containing additional credential-related material. Sensitive values are omitted.

![Search evidence 25 — Retrieved user file](assets/search-stage-25.png)

![Search evidence 26 — Additional credential-related file](assets/search-stage-26.png)

## Certificate-Based Access and PowerShell Web Access

### 18. Identify and Recover the PFX Certificate Password

The walkthrough discovers a PFX certificate associated with the account. The PFX file is protected by a password, so the next step is to recover its password using an appropriate certificate password-auditing workflow.

```bash
pfx2john <CERTIFICATE_FILE> > pfx.hash
john pfx.hash --wordlist=<WORDLIST>
```

The screenshot shows the certificate files and the password-recovery process. Do not publish the PFX file, its password or its private key.

![Search evidence 27 — PFX certificate discovery and password recovery](assets/search-stage-27.png)

### 19. Import the Certificate

Import the recovered certificate into the certificate store. The screenshot shows the certificate manager listing the imported certificates, including the Sierra Frye certificate.

![Search evidence 28 — Imported certificates in Certificate Manager](assets/search-stage-28.png)

### 20. Open the PowerShell Web Access Endpoint

The website exposes a PowerShell Web Access login page. The screenshot shows the authentication prompt and certificate-related browser interaction.

![Search evidence 29 — PowerShell Web Access login form](assets/search-stage-29.png)

### 21. Authenticate to the RESEARCH Computer

Use the identified account and the computer name obtained during LDAP enumeration. The screenshots show the PowerShell Web Access login form, the computer name field and the resulting PowerShell session.

![Search evidence 30 — PowerShell Web Access credentials](assets/search-stage-30.png)

![Search evidence 31 — PowerShell Web Access computer-name configuration](assets/search-stage-31.png)

![Search evidence 32 — Authenticated PowerShell Web Access session](assets/search-stage-32.png)

## User Access

### 22. Retrieve the User Flag

Once authenticated as `Sierra.Frye`, navigate to the user's Desktop and retrieve `user.txt`:

```powershell
cd C:\Users\Sierra.Frye\Desktop
dir
type user.txt
```

The screenshots show the PowerShell session and the user flag file. The flag value is intentionally omitted.

![Search evidence 33 — Sierra.Frye PowerShell session](assets/search-stage-33.png)

![Search evidence 34 — User flag retrieval](assets/search-stage-34.png)

## Domain Privilege Escalation with BloodHound and gMSA

### 23. Enumerate Active Directory Relationships

Run BloodHound collection and inspect the resulting domain relationships. The source screenshots show the collection process and the BloodHound graph used to identify the privilege escalation path.

![Search evidence 35 — BloodHound collection and enumeration](assets/search-stage-35.png)

![Search evidence 36 — BloodHound data and relationship analysis](assets/search-stage-36.png)

### 24. Identify the gMSA Permission Path

The BloodHound analysis identifies the following relationship:

- `Sierra.Frye` is a member of `BIRMINGHAM-ITSEC`, which is part of `ITSEC`.
- This membership path grants `Sierra.Frye` the `ReadGMSAPassword` right over `BIR-ADFS-GMSA`.
- `BIR-ADFS-GMSA` has `GenericAll` permissions over `Tristan.Davies`.
- `Tristan.Davies` is a member of `Domain Admins`.

This creates a path from the current user to a Domain Admin account through the gMSA's managed password and delegated object permissions.

![Search evidence 37 — BloodHound privilege escalation path](assets/search-stage-37.png)

### 25. Retrieve the gMSA Managed Password

Use the Active Directory PowerShell module to query the gMSA account and retrieve its managed password property:

```powershell
Get-ADServiceAccount -Identity 'BIR-ADFS-GMSA' -Properties msDS-ManagedPassword
```

The source screenshots show the managed password being retrieved and converted from the AD managed-password blob into a usable secure-string credential. The password material is intentionally redacted.

![Search evidence 38 — gMSA managed-password retrieval](assets/search-stage-38.png)

### 26. Convert the Managed Password and Prepare the Credential

The walkthrough converts the managed-password blob into a credential object for the gMSA. This step makes the gMSA identity available for the subsequent account-management operation.

Do not expose the managed password, secure string or credential object in a public repository.

![Search evidence 39 — gMSA password conversion and credential preparation](assets/search-stage-39.png)

### 27. Use GenericAll over Tristan.Davies

Because the gMSA has `GenericAll` over `Tristan.Davies`, the walkthrough uses the gMSA credential to reset the target account's password. The source screenshot shows the PowerShell account-management operation.

The action is powerful because `Tristan.Davies` is a Domain Admin. In a real environment, this permission should be treated as a critical Active Directory ACL misconfiguration.

![Search evidence 40 — Using the gMSA permission over Tristan.Davies](assets/search-stage-40.png)

### 28. Prepare the Tristan.Davies Credential

The next screenshot shows the credential object being prepared for the newly reset account. The actual password is intentionally omitted.

![Search evidence 41 — Preparing the Tristan.Davies credential](assets/search-stage-41.png)

## Domain Administrator Access

### 29. Establish a Remote Shell with WMIExec

Use Impacket WMIExec to authenticate as `Tristan.Davies` and obtain a remote command shell:

```bash
impacket-wmiexec \
  'search.htb/tristan.davies:<PASSWORD>'@<TARGET_IP>
```

The source screenshot shows the remote shell and the account's access to the Administrator Desktop.

![Search evidence 42 — WMIExec connection as Tristan.Davies](assets/search-stage-42.png)

### 30. Retrieve the Root Flag

Navigate to the Administrator Desktop and retrieve the root flag:

```cmd
cd C:\Users\Administrator\Desktop
dir
type root.txt
```

The final screenshot confirms access to the Administrator Desktop and the root flag file. The flag value is intentionally omitted.

![Search evidence 43 — Administrator Desktop and root flag](assets/search-stage-43.png)

![Search evidence 44 — Final WMIExec session and root flag confirmation](assets/search-stage-44.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Public website exposes employee names | Low | Supports targeted username enumeration |
| Website image contains a password hint | Medium | Provides a credential-discovery lead |
| SMB RedirectedFolders exposes user files | High | May disclose credentials and certificates |
| User files contain password-like strings | High | Can enable account compromise when reused |
| PFX certificate is recoverable with password guessing | High | Exposes certificate-based authentication material |
| Sierra.Frye has `ReadGMSAPassword` over a gMSA | Critical | Allows retrieval of the managed service-account password |
| gMSA has `GenericAll` over a Domain Admin | Critical | Allows modification of a privileged account |
| Domain Admin credential can be used for WMIExec | Critical | Provides remote administrative access |

## Remediation Recommendations

- Limit public exposure of employee information and avoid embedding credential hints in website assets.
- Enforce strong, unique passwords and prevent password reuse across domain accounts.
- Monitor Kerberos authentication for unusual user enumeration, ticket requests and password-spraying patterns.
- Restrict SMB share access and avoid storing sensitive user files in broadly readable redirected folders.
- Audit redirected-folder contents for passwords, private keys, PFX files and other secrets.
- Protect PFX certificates with strong passwords and secure private-key storage.
- Review certificate templates and certificate-based authentication permissions.
- Restrict PowerShell Web Access to authorised administrative users and managed endpoints.
- Audit all `ReadGMSAPassword` permissions and ensure only the intended principals can retrieve gMSA passwords.
- Review gMSA object ACLs, especially `GenericAll`, `GenericWrite` and other high-impact rights.
- Never grant a service account unnecessary control over Domain Admin accounts.
- Apply least privilege to service accounts and privileged groups.
- Monitor changes to privileged Active Directory objects and account passwords.
- Monitor WMI remote execution and other lateral-movement techniques.
- Use privileged access workstations and separate administrative identities.
- Regularly review BloodHound attack paths and remediate dangerous ACL relationships.

## References

- [Hack The Box](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster](https://github.com/OJ/gobuster)
- [testssl.sh](https://github.com/testssl/testssl.sh)
- [namemash](https://github.com/urbanadventurer/username-anarchy)
- [SMBMap](https://github.com/ShawnDEvans/smbmap)
- [LDAPDomainDump](https://github.com/dirkjanm/ldapdomaindump)
- [Impacket](https://github.com/fortra/impacket)
- [Hashcat](https://hashcat.net/hashcat/)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
- [Microsoft — Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview)
- [Microsoft — PowerShell Web Access](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/ps-remoting-second-hop)
- [Microsoft — Active Directory Certificate Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/active-directory-certificate-services-overview)

---

*All 44 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX order. They cover Nmap and web enumeration; employee-name and password-hint discovery; TLS certificate inspection; username generation; SMB and LDAP enumeration; Kerberos and Hashcat output; redirected-folder credential discovery; Sierra.Frye access; PFX certificate recovery and import; PowerShell Web Access; user flag retrieval; BloodHound analysis; gMSA password retrieval; the GenericAll relationship over Tristan.Davies; WMIExec access; and root-flag retrieval. Passwords, hashes, private keys, certificate secrets and flag values are not reproduced in this README.*
