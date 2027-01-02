# Sizzle — Hack The Box Walkthrough

A walkthrough of the **Sizzle** machine on Hack The Box, covering Windows Active Directory reconnaissance, anonymous FTP, web enumeration, SMB share discovery, NTLM capture, Active Directory Certificate Services (AD CS), certificate-based WinRM authentication, AppLocker constraints, Kerberos ticket extraction, BloodHound analysis and DCSync privilege escalation.

The initial scan identifies a Windows domain environment with FTP, HTTP/HTTPS, SMB and Active Directory services. Anonymous FTP access is enabled. SMB enumeration reveals departmental shares and user folders, including a public folder containing an `.scf` file. The source walkthrough uses Responder to capture NTLM challenge-response material and Hashcat to analyse it.

Further enumeration identifies the `CertEnroll` share and an AD CS web enrollment endpoint. Although direct browsing to `/certenroll` returns HTTP 403, the certificate enrollment interface is accessible. The walkthrough authenticates as Amanda, submits an advanced certificate request using a generated certificate request, and downloads the issued certificate. The corresponding private key and issued certificate are then used for certificate-based WinRM authentication.

The host has AppLocker restrictions that prevent normal file execution or access in some locations. The walkthrough transfers tools through SMB and uses an allowed execution path. Rubeus is used to obtain Kerberos ticket material. BloodHound analysis then identifies a principal with DCSync rights over the domain. Impacket `secretsdump` extracts domain credential material, and `psexec` is used to obtain a SYSTEM shell.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target IP addresses, domain names, usernames, passwords, hashes, certificates, tickets and flags are lab-specific. Secrets and flag values are intentionally not reproduced in this README.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Sizzle |
| Operating System | Windows Server |
| Domain | `htb.local` |
| Hostname | `sizzle.htb.local` |
| Primary Services | FTP, HTTP/HTTPS, SMB, LDAP, Kerberos, AD CS |
| Initial Enumeration | Nmap, FTP, Feroxbuster, SMBMap, smbclient |
| Initial Credential Discovery | NTLM challenge-response capture |
| Certificate Service | Active Directory Certificate Services |
| Certificate Enrollment | Web enrollment / advanced certificate request |
| Initial Shell | Certificate-based WinRM |
| Privilege Escalation | DCSync |
| Tools | Nmap, Feroxbuster, Responder, Hashcat, SMBMap, smbclient, OpenSSL, Rubeus, BloodHound, Impacket |
| Final Access | `NT AUTHORITY\SYSTEM` |

## Scope

The assessment covers network and service discovery, anonymous FTP, web content and directory enumeration, SMB share and user-folder inspection, NTLM challenge-response capture, password-hash analysis, AD CS share and web enrollment discovery, certificate request and issuance, certificate-based WinRM authentication, AppLocker restrictions, Kerberos ticket extraction, Active Directory relationship analysis, DCSync and remote administrative execution.

## Objectives

- Identify the target's exposed services and domain information.
- Check anonymous FTP access and enumerate web content.
- Enumerate SMB shares and accessible user folders.
- Identify the public `.scf` file and understand its role in NTLM capture.
- Capture and analyse NTLM challenge-response material.
- Discover the AD CS certificate enrollment service.
- Request and retrieve a certificate through the web enrollment interface.
- Authenticate to WinRM using the certificate and its private key.
- Work around the lab's AppLocker execution restrictions using permitted paths.
- Obtain Kerberos ticket material with Rubeus.
- Enumerate Active Directory relationships with BloodHound.
- Identify the account with DCSync permissions.
- Extract domain credential material and obtain SYSTEM access.

## Skills & Tools

`Nmap` · `FTP` · `Feroxbuster` · `SMB` · `Responder` · `NTLM` · `Hashcat` · `AD CS` · `Certificate Enrollment` · `OpenSSL` · `WinRM` · `AppLocker` · `Rubeus` · `BloodHound` · `DCSync` · `Impacket`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Anonymous FTP and web enumeration
        |
        v
SMB share and user-folder enumeration
        |
        v
Discover public .scf file
        |
        v
Responder captures NTLM challenge-response
        |
        v
Hashcat analyses captured material
        |
        v
Discover CertEnroll and AD CS web enrollment
        |
        v
Authenticate to certificate enrollment
        |
        v
Submit advanced certificate request
        |
        v
Download issued certificate
        |
        v
Certificate-based WinRM authentication
        |
        v
AppLocker-aware tool transfer and execution
        |
        v
Rubeus Kerberos ticket extraction
        |
        v
BloodHound identifies DCSync rights
        |
        v
Impacket secretsdump
        |
        v
Impacket psexec
        |
        v
NT AUTHORITY\\SYSTEM
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -p- -T4 -A <TARGET_IP>
```

The initial scan identifies a Windows host exposing FTP, HTTP/HTTPS, SMB and Active Directory-related services. The domain and host information in the scan includes `htb.local` and `sizzle.htb.local`.

![Sizzle evidence 01 — Nmap service and version scan](assets/sizzle-stage-01.png)

![Sizzle evidence 02 — Domain and host information](assets/sizzle-stage-02.png)

## FTP and Web Enumeration

### 2. Check Anonymous FTP Access

The FTP service allows anonymous authentication:

```text
ftp <TARGET_IP>
Name: anonymous
Password: <EMAIL_OR_BLANK>
```

The screenshot confirms that the server accepts an anonymous login. Enumerate the available files and directories before moving to the other exposed services.

![Sizzle evidence 03 — Anonymous FTP login](assets/sizzle-stage-03.png)

### 3. Review the Website

The HTTP/HTTPS site displays an animated image on its landing page. The screenshot shows the web application content and the image served by the site.

![Sizzle evidence 04 — Website content](assets/sizzle-stage-04.png)

### 4. Enumerate Web Directories

Use Feroxbuster to discover paths and files:

```bash
feroxbuster -u http://<TARGET_IP>/
```

Review any discovered paths and correlate them with the services found during the Nmap scan.

![Sizzle evidence 05 — SMBMap share enumeration](assets/sizzle-stage-05.png)

## SMB Enumeration and NTLM Capture

### 5. Enumerate SMB Shares

Use SMBMap to identify shares and permissions:

```bash
smbmap -H <TARGET_IP> -u '<USERNAME>'
```

The screenshots show departmental shares, including `Accounting`, `Audit`, `Banking`, `Devops`, `Finance`, `HR`, `IT`, `Legal`, `Marketing`, `R&D`, `Sales`, `Security`, `Users` and `ZZ_ARCHIVE`.

![Sizzle evidence 06 — Departmental SMB shares and user folders](assets/sizzle-stage-06.png)

### 6. Enumerate User Directories

Connect to the `Department Shares` share and inspect the `Users` directory:

```bash
smbclient //<TARGET_IP>/'Department Shares' -U '<USERNAME>'
```

The user directory contains several employee folders. The screenshot also shows a public folder and a file named `@shell.scf`.

![Sizzle evidence 07 — User folders and public directory](assets/sizzle-stage-07.png)

### 7. Inspect the SCF File

The public folder contains an `.scf` file. Such files can reference remote resources and may cause Windows clients to initiate authentication attempts when handled in certain contexts. This can expose NTLM challenge-response material in a lab environment.

The screenshot shows the file being retrieved from the share.

![Sizzle evidence 08 — SCF file in the public share](assets/sizzle-stage-08.png)

### 8. Capture NTLM Material with Responder

Start Responder on the appropriate lab interface:

```bash
responder -I <INTERFACE>
```

The source screenshots show Responder running and receiving authentication traffic. The captured challenge-response material should be treated as sensitive credential data.

![Sizzle evidence 09 — Responder listener](assets/sizzle-stage-09.png)

![Sizzle evidence 10 — Captured NTLM challenge-response material](assets/sizzle-stage-10.png)

### 9. Analyse the Captured Hash

Use Hashcat with the mode matching the captured NTLM format:

```bash
hashcat -m <HASH_MODE> <HASH_FILE> <WORDLIST>
```

The screenshots show the hash-analysis process and its output. Do not publish recovered passwords or captured hashes.

![Sizzle evidence 11 — Hashcat analysis](assets/sizzle-stage-11.png)

![Sizzle evidence 12 — Hashcat result](assets/sizzle-stage-12.png)

## Active Directory Certificate Services

### 10. Identify the Certificate Enrollment Share

Further SMB enumeration reveals the `CertEnroll` share. It contains CA-related certificate and enrollment files, including CA certificate material.

![Sizzle evidence 13 — Certificate-related SMB share](assets/sizzle-stage-13.png)

![Sizzle evidence 14 — CertEnroll share contents](assets/sizzle-stage-14.png)

### 11. Inspect the Web Certificate Enrollment Path

The website exposes a `/certenroll` path, but direct browsing returns HTTP 403 Forbidden. This does not necessarily mean the certificate enrollment service is unavailable; inspect the other web application paths and authentication workflow.

![Sizzle evidence 15 — HTTP 403 response for CertEnroll](assets/sizzle-stage-15.png)

### 12. Review AD CS Web Enrollment Documentation

The documentation screenshot describes the role of the AD CS web enrollment interface, which can allow users to request and retrieve certificates through a browser.

![Sizzle evidence 16 — AD CS web enrollment documentation](assets/sizzle-stage-16.png)

### 13. Authenticate to the Enrollment Interface

The walkthrough reaches the certificate enrollment login prompt and authenticates as Amanda using the lab credentials.

![Sizzle evidence 17 — Certificate enrollment authentication prompt](assets/sizzle-stage-17.png)

### 14. Open the Certificate Request Workflow

After authentication, the AD CS web enrollment interface provides options to request a certificate, check a pending request or download CA certificate material.

![Sizzle evidence 18 — AD CS web enrollment home page](assets/sizzle-stage-18.png)

Select the certificate request workflow:

![Sizzle evidence 19 — Certificate request task selection](assets/sizzle-stage-19.png)

### 15. Select the Advanced Certificate Request

The source walkthrough proceeds through the advanced certificate request option. This allows a certificate request to be submitted using a generated request rather than relying only on the basic user certificate form.

![Sizzle evidence 20 — Advanced certificate request option](assets/sizzle-stage-20.png)

### 16. Generate a Certificate Request

The walkthrough generates a certificate request and corresponding private key with OpenSSL. Keep the private key protected and ensure the request is appropriate for the authorised lab environment.

```bash
openssl req -new -newkey rsa:2048 \
  -keyout <PRIVATE_KEY_FILE> \
  -out <CERTIFICATE_REQUEST_FILE>
```

The screenshot shows the certificate request-generation process and the resulting files. Exact subject and request parameters are environment-specific.

![Sizzle evidence 21 — Certificate request and private-key generation](assets/sizzle-stage-21.png)

### 17. Submit the Certificate Request

Paste the generated certificate request into the AD CS advanced request form and submit it using the certificate template selected in the walkthrough.

![Sizzle evidence 22 — Submitting the certificate request](assets/sizzle-stage-22.png)

### 18. Download the Issued Certificate

The web enrollment interface confirms that the certificate has been issued. Download the certificate and retain the matching private key generated in the previous step.

![Sizzle evidence 23 — Issued certificate download](assets/sizzle-stage-23.png)

## Certificate-Based WinRM Access

### 19. Prepare the Certificate and Private Key

The walkthrough combines the issued certificate with the corresponding private key to authenticate to the Windows host through WinRM. Protect both files as authentication secrets.

![Sizzle evidence 24 — Certificate and private-key preparation](assets/sizzle-stage-24.png)

### 20. Transfer Required Tools Through SMB

The source notes indicate that a direct upload path did not work. The walkthrough instead transfers the required utilities through an accessible SMB share and then moves them to a working directory on the target.

![Sizzle evidence 25 — Transferring tools through SMB](assets/sizzle-stage-25.png)

### 21. Account for AppLocker Restrictions

AppLocker prevents normal access or execution from some locations. The screenshots show that the tools are present but that a protected path cannot be accessed in the expected way. The source notes reference an AppLocker bypass research list.

Reference: [Ultimate AppLocker ByPass List](https://github.com/api0cradle/UltimateAppLockerByPassList/blob/master/Generic-AppLockerbypasses.md)

![Sizzle evidence 26 — AppLocker execution restrictions](assets/sizzle-stage-26.png)

Use only the permitted execution paths available in the authorised lab. Do not assume that a file being present on disk means it can be launched under the current policy.

### 22. Attempt Kerberos Service Ticket Enumeration

The walkthrough first attempts service principal name enumeration with Impacket. The screenshot shows that the initial `GetUserSPNs` attempt does not provide the required ticket material.

![Sizzle evidence 27 — Initial GetUserSPNs attempt](assets/sizzle-stage-27.png)

### 23. Obtain Kerberos Ticket Material with Rubeus

The next stage uses Rubeus to request and display the relevant Kerberos ticket material. Treat ticket output and cached tickets as credentials.

![Sizzle evidence 28 — Rubeus ticket acquisition](assets/sizzle-stage-28.png)

### 24. Analyse the Ticket Material

The captured ticket/hash material is analysed with Hashcat using a mode appropriate to its format:

```bash
hashcat -m <HASH_MODE> <TICKET_HASH_FILE> <WORDLIST>
```

The screenshots show the ticket analysis and the resulting output. Sensitive ticket data and recovered secrets are intentionally omitted.

![Sizzle evidence 29 — Ticket hash analysis](assets/sizzle-stage-29.png)

![Sizzle evidence 30 — Ticket analysis output](assets/sizzle-stage-30.png)

## BloodHound and DCSync

### 25. Collect Active Directory Relationship Data

The source notes indicate that Evil-WinRM did not work with the account, so the walkthrough proceeds with BloodHound collection using the Python collector.

```bash
bloodhound-python \
  -d htb.local \
  -u '<USERNAME>' \
  -p '<PASSWORD>' \
  -dc <DOMAIN_CONTROLLER> \
  -c All
```

The screenshot shows the collector enumerating domain objects and relationships.

![Sizzle evidence 31 — BloodHound Python collection](assets/sizzle-stage-31.png)

### 26. Identify the DCSync Relationship

BloodHound reveals that the identified user has DCSync privileges over the domain controller. DCSync rights are associated with the directory replication permissions `DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All`.

The graph and the BloodHound help panel in the source document illustrate the replication rights that enable a DCSync operation.

![Sizzle evidence 32 — BloodHound domain relationship graph](assets/sizzle-stage-32.png)

![Sizzle evidence 33 — DCSync relationship path](assets/sizzle-stage-33.png)

![Sizzle evidence 34 — BloodHound DCSync permission explanation](assets/sizzle-stage-34.png)

### 27. Extract Domain Credential Material

Use Impacket `secretsdump` to perform the authorised DCSync operation and retrieve domain credential material:

```bash
impacket-secretsdump \
  '<DOMAIN>/<USER>:<PASSWORD>'@<DOMAIN_CONTROLLER> \
  -just-dc-user <TARGET_ACCOUNT>
```

The source screenshot shows the domain credential extraction output. Hashes and other secrets are intentionally excluded from this README.

![Sizzle evidence 35 — Impacket secretsdump output](assets/sizzle-stage-35.png)

## SYSTEM Access and Flags

### 28. Obtain a Remote Shell with PsExec

The walkthrough uses Impacket PsExec with the obtained administrative credential material:

```bash
impacket-psexec \
  '<DOMAIN>/<ADMIN_USER>@<TARGET_IP>' \
  -hashes <LM_HASH>:<NTLM_HASH>
```

The screenshot shows the remote service creation and an interactive Windows shell. The identity check confirms SYSTEM-level access.

![Sizzle evidence 36 — Impacket PsExec session](assets/sizzle-stage-36.png)

![Sizzle evidence 37 — SYSTEM identity confirmation](assets/sizzle-stage-37.png)

### 29. Retrieve the User Flag

The source document shows the user flag being retrieved from the user profile Desktop. The flag value is intentionally omitted.

![Sizzle evidence 38 — User flag retrieval](assets/sizzle-stage-38.png)

### 30. Retrieve the Root Flag

The final screenshot shows `root.txt` on the Administrator Desktop and confirms that the root flag can be read from the SYSTEM-level session. The flag value is intentionally omitted.

![Sizzle evidence 39 — Administrator Desktop and root flag](assets/sizzle-stage-39.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Anonymous FTP access enabled | Medium | May expose files or information without authentication |
| SMB shares expose departmental and user folders | High | May disclose sensitive files and credential material |
| Public SCF file can trigger outbound authentication | High | Can expose NTLM challenge-response material |
| NTLM challenge-response material is captured | High | May allow offline password recovery |
| AD CS web enrollment is accessible | High | Certificate issuance may enable alternate authentication paths |
| Certificate-based WinRM authentication is possible | Critical | Can provide remote access under the certificate identity |
| AppLocker policy has execution-path weaknesses | High | May allow unapproved tooling to run |
| Account has DCSync privileges | Critical | Enables extraction of domain credential material |
| PsExec provides SYSTEM access | Critical | Results in full host compromise |

## Remediation Recommendations

- Disable anonymous FTP unless there is a documented business requirement.
- Restrict FTP access and remove sensitive files from publicly accessible directories.
- Review SMB share permissions and apply least privilege to departmental and user folders.
- Remove unnecessary SCF files and other files that can trigger remote authentication.
- Disable or restrict outbound SMB authentication to untrusted hosts.
- Enforce SMB signing where appropriate and monitor unusual NTLM authentication attempts.
- Prefer Kerberos and modern authentication mechanisms over NTLM where possible.
- Audit AD CS templates, enrollment permissions, issuance requirements and certificate mappings.
- Restrict web enrollment access to authorised users and trusted administrative networks.
- Require appropriate approval and authentication for certificate issuance.
- Protect private keys and certificate files; use strong storage protections and rotate exposed certificates.
- Review WinRM access controls and restrict remote management to approved administrative endpoints.
- Enforce AppLocker or Windows Defender Application Control with a tested allow-list policy.
- Prevent execution from user-writable directories and monitor policy bypass attempts.
- Audit `DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All` permissions.
- Remove DCSync rights from accounts that do not explicitly require them.
- Monitor replication requests and suspicious directory credential extraction.
- Protect Domain Admin credentials and use privileged access workstations.
- Monitor remote service creation and PsExec-style lateral movement.

## References

- [Hack The Box](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Feroxbuster](https://github.com/epi052/feroxbuster)
- [SMBMap](https://github.com/ShawnDEvans/smbmap)
- [Responder](https://github.com/lgandx/Responder)
- [Hashcat](https://hashcat.net/hashcat/)
- [Microsoft — Active Directory Certificate Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/active-directory-certificate-services-overview)
- [Microsoft — Windows Remote Management](https://learn.microsoft.com/en-us/windows/win32/winrm/portal)
- [Rubeus](https://github.com/GhostPack/Rubeus)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
- [Impacket](https://github.com/fortra/impacket)
- [Ultimate AppLocker ByPass List](https://github.com/api0cradle/UltimateAppLockerByPassList/blob/master/Generic-AppLockerbypasses.md)

---

*All 39 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX order. They cover Nmap and domain discovery; anonymous FTP; website and SMB enumeration; user folders and the SCF file; Responder and NTLM capture; Hashcat; CertEnroll and AD CS web enrollment; certificate request generation and issuance; certificate-based WinRM; SMB tool transfer and AppLocker restrictions; Kerberos ticket acquisition; BloodHound and DCSync analysis; secretsdump; PsExec; and user/root flag retrieval. Passwords, hashes, private keys, tickets and flag values are not reproduced in this README.*
