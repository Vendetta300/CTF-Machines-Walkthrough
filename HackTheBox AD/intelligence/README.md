# Intelligence — Hack The Box Walkthrough

A walkthrough of the **Intelligence** machine on Hack The Box, covering Windows Active Directory reconnaissance, web/PDF enumeration, username discovery, password validation, SMB access, abuse of a scheduled web-monitoring script, NTLMv2 capture, BloodHound analysis, group-managed service account (gMSA) enumeration, Kerberos delegation, and domain privilege escalation.

The initial Nmap scan identifies a Windows domain controller in the `intelligence.htb` domain. The web server hosts two PDF documents. One document exposes a default password, while the other describes an internal IT update and a script that checks web servers and emails Ted Graves when a host is unavailable. PDF metadata/content enumeration is used to recover usernames and likely account information. Kerbrute validates domain users, and password testing identifies an account that can access SMB.

The SMB `IT` share contains the monitoring script, `downdetector.ps1`. Its logic queries LDAP for computer objects whose names begin with `web`, then makes web requests using the current user's credentials. When a target does not return HTTP 200, the script sends an email to Ted Graves. The document notes that the script is scheduled to run every five minutes. This behavior creates an opportunity to redirect a monitored hostname and capture an outbound NTLM authentication attempt. Responder captures the NTLMv2 response, which is then audited offline.

The recovered Ted Graves credentials provide further SMB access and allow BloodHound collection. BloodHound reveals the relevant Active Directory relationships and a service account (`svc_int`) with delegation capability. The report uses gMSA enumeration to inspect the managed service account and proceeds with the delegation path. Time synchronisation with the domain controller is required for the Kerberos workflow. A ticket is obtained, although the source notes that the attempted `psexec`/`wmiexec` authentication did not succeed. The document also shows the user flag in an SMB share and a `creds.txt` file. The original document has a `Root flag` heading but does not include a separate readable root-flag screenshot.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, usernames, passwords, hashes, tickets and flags are lab-specific. Sensitive values are represented by placeholders in this README.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Intelligence |
| Difficulty | Medium |
| Operating System | Windows Server |
| Domain | `intelligence.htb` |
| Domain Controller | `intelligence.htb` (target IP changes per HTB instance) |
| Primary Services | HTTP, DNS, Kerberos, LDAP, SMB, RPC |
| Initial Access | PDF-derived account information and password validation |
| Credential Capture | NTLMv2 via scheduled web-monitoring script behavior |
| Further Enumeration | SMB, BloodHound and gMSA |
| Privilege Escalation Path | Kerberos delegation / service-account relationships |
| Tools | Nmap, Python, Kerbrute, CrackMapExec/NetExec, SMBMap, smbclient, Responder, Impacket, BloodHound, gMSADumper, Hashcat |
| Final Objective | Domain-level access and root flag |

## Scope

The assessment covers network service discovery, web enumeration, PDF content and metadata review, username discovery, Kerberos user validation, password validation, SMB share enumeration, analysis of a PowerShell monitoring script, DNS manipulation in the lab, NTLMv2 capture and offline password auditing, SMB access as Ted Graves, BloodHound collection and relationship analysis, gMSA enumeration, Kerberos delegation review, domain-controller time synchronisation, ticket handling, and flag retrieval.

## Objectives

- Identify exposed services and the `intelligence.htb` domain.
- Inspect the two PDF documents hosted by the web server.
- Extract usernames and password clues from the PDF content.
- Validate domain users with Kerbrute.
- Identify a valid account for SMB access.
- Enumerate the `IT` share and retrieve the monitoring script.
- Understand how the scheduled script queries LDAP and checks web hosts.
- Validate the lab's DNS redirection and outbound authentication behavior.
- Capture and audit an NTLMv2 response.
- Enumerate SMB as Ted Graves.
- Collect and analyse Active Directory relationships with BloodHound.
- Enumerate the gMSA and inspect delegation relationships.
- Synchronise time with the domain controller for Kerberos operations.
- Review the ticket-based authentication results.
- Locate the user flag and supporting credential evidence in the SMB share.

## Skills & Tools

`Nmap` · `Python` · `PDF analysis` · `Kerbrute` · `CrackMapExec / NetExec` · `SMBMap` · `smbclient` · `Responder` · `Impacket` · `BloodHound` · `gMSADumper` · `Hashcat` · `PowerShell` · `DNS` · `NTLMv2` · `Kerberos` · `gMSA` · `Delegation`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Web enumeration: two PDF documents
        |
        v
PDF content / metadata enumeration
        |
        v
Discover usernames and password clue
        |
        v
Kerbrute user enumeration
        |
        v
Validate credentials against SMB
        |
        v
Access IT share
        |
        v
Retrieve downdetector.ps1
        |
        v
Analyse scheduled LDAP + HTTP monitoring logic
        |
        v
Lab DNS redirection / monitored-host request
        |
        v
Responder captures NTLMv2 authentication
        |
        v
Offline password audit
        |
        v
SMB access as Ted Graves
        |
        v
BloodHound collection and relationship analysis
        |
        v
gMSA enumeration and svc_int delegation review
        |
        v
Synchronise time with domain controller
        |
        v
Kerberos ticket workflow
        |
        v
Review ticket-based access and flag evidence
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -p- -T4 -A <TARGET_IP>
```

The scan identifies the Windows host and its domain context. The exposed services include HTTP and common Active Directory services such as DNS, Kerberos, LDAP and SMB. The web server is the first useful enumeration target.

![Intelligence evidence 01 — Nmap service and version scan](assets/intelligence-stage-01.png)

### 2. Web Enumeration

Browse to the web service:

```text
http://intelligence.htb/
```

The site presents two downloadable PDF documents, labelled **Announcement Document** and **Other Document**. Download both for local inspection.

![Intelligence evidence 02 — Intelligence website and two PDF documents](assets/intelligence-stage-02.png)

### 3. Enumerate the PDF Documents

Inspect the downloaded documents for text, metadata and embedded clues. The source walkthrough uses a Python script to enumerate PDF content. The extracted text reveals a default password hint and an internal IT update referring to a monitoring script and the account Ted Graves.

Use a PDF text extraction utility or a script in the lab:

```bash
pdftotext <PDF_FILE> -
```

The screenshot shows the extracted PDF text, including the default-password clue and the internal IT update. Treat the recovered password as sensitive and do not publish it.

![Intelligence evidence 03 — PDF text enumeration and credential clue](assets/intelligence-stage-03.png)

### 4. Enumerate Domain Users with Kerbrute

Build a candidate username list from the PDF-derived naming pattern and enumerate valid domain users:

```bash
kerbrute userenum \
  -d intelligence.htb \
  --dc <TARGET_IP> \
  users.txt
```

The screenshot shows Kerbrute validating domain usernames. Save the confirmed names for subsequent credential checks.

![Intelligence evidence 04 — Kerbrute domain user enumeration](assets/intelligence-stage-04.png)

### 5. Validate Credentials Against SMB

Use the password clue from the PDF against the enumerated users in the authorised lab. Keep the candidate list narrow and avoid repeated or broad password spraying:

```bash
nxc smb <TARGET_IP> \
  -d intelligence.htb \
  -u users.txt \
  -p '<PDF_DERIVED_PASSWORD>' \
  --continue-on-success
```

The source screenshot shows the SMB credential-validation results and the account that authenticates successfully.

![Intelligence evidence 05 — SMB credential validation](assets/intelligence-stage-05.png)

### 6. Enumerate SMB Shares

Use SMBMap to inspect the shares available to the valid account. The source evidence shows access to the `IT` share and read-only access to several standard shares.

```bash
smbmap -H <TARGET_IP> \
  -u '<VALID_USERNAME>' \
  -p '<PASSWORD>'
```

![Intelligence evidence 06 — SMB share and permission enumeration](assets/intelligence-stage-06.png)

### 7. Inspect the SMB Share

Connect to the host using smbclient:

```bash
smbclient //<TARGET_IP>/IT \
  -U '<VALID_USERNAME>'
```

List the available files and directories:

```text
ls
```

The screenshot shows the share contents and the account's accessible files.

![Intelligence evidence 07 — SMB share directory listing](assets/intelligence-stage-07.png)

### 8. Locate the User Flag

The source document shows a `user.txt` file in an SMB-accessible user Desktop directory. The screenshot confirms the file's presence. Do not include the flag value in public documentation.

![Intelligence evidence 08 — User flag file in the SMB share](assets/intelligence-stage-08.png)

## Scheduled Script and NTLMv2 Capture

### 9. Retrieve the Monitoring Script

The `IT` share contains `downdetector.ps1`. Download it for local analysis:

```text
get downdetector.ps1
```

The screenshot shows the script being retrieved from the share.

![Intelligence evidence 09 — Downloading downdetector.ps1](assets/intelligence-stage-09.png)

### 10. Analyse the Script Logic

The script queries LDAP for computer objects and filters for names beginning with `web`. It then makes an HTTP request to each matching host using the running user's credentials. If a request does not return HTTP 200, the script emails Ted Graves to report that the host is down.

The comment at the top indicates that the script is scheduled to run every five minutes. This creates a security issue if an attacker can influence the name resolution of a monitored host: the scheduled task may initiate outbound authentication to an attacker-controlled system.

![Intelligence evidence 10 — PowerShell monitoring script logic](assets/intelligence-stage-10.png)

### 11. Start Responder

Start Responder on the interface connected to the HTB lab network:

```bash
sudo responder -I <INTERFACE>
```

Responder is used in the source walkthrough to observe and capture the NTLM authentication attempt generated by the scheduled script.

![Intelligence evidence 11 — Responder listener](assets/intelligence-stage-11.png)

### 12. Validate the DNS Redirection Behavior

The source walkthrough uses `dnstool.py` to manipulate the lab DNS record for a monitored web host and checks the resulting connection behavior. It also uses a listener to confirm the request path before waiting for the scheduled script execution.

Only perform DNS modification and listener setup against the assigned HTB target and your own lab interface. The original screenshots document the two DNS-tool operations and connection checks.

![Intelligence evidence 12 — DNS tool operations and connection validation](assets/intelligence-stage-12.png)

### 13. Capture and Audit the NTLMv2 Response

After the scheduled script runs, Responder captures an NTLMv2 challenge-response. Save the response and perform an offline password audit:

```bash
hashcat -m 5600 <NTLMV2_HASH_FILE> <WORDLIST>
```

The source document shows the captured response and Hashcat processing. The recovered credential is not reproduced in this README.

![Intelligence evidence 13 — NTLMv2 capture and Hashcat audit](assets/intelligence-stage-13.png)

## Ted Graves SMB Access and Further Enumeration

### 14. Enumerate SMB as Ted Graves

Use the recovered Ted Graves credential to inspect SMB permissions and available shares:

```bash
smbmap -H <TARGET_IP> \
  -u 'Ted.Graves' \
  -p '<TED_GRAVES_PASSWORD>'
```

The screenshot shows the authenticated SMB session and available share permissions.

![Intelligence evidence 14 — SMB enumeration as Ted Graves](assets/intelligence-stage-14.png)

### 15. Review the Retrieved Account and Hash Evidence

The source document includes additional credential-audit and account-enumeration output. Keep all recovered passwords, NTLM material and service-account secrets out of the public README. Use placeholders when reproducing commands or findings.

![Intelligence evidence 15 — Credential and account enumeration output](assets/intelligence-stage-15.png)

### 16. Confirm Access to the IT Share

The walkthrough revisits SMB share access and confirms the available resources under the Ted Graves identity. This provides the context for the subsequent domain collection and privilege-path analysis.

![Intelligence evidence 16 — Ted Graves SMB share access](assets/intelligence-stage-16.png)

## BloodHound, gMSA and Kerberos Delegation

### 17. Collect Active Directory Data

Run the appropriate BloodHound collector in the lab and import the resulting data into BloodHound. The source screenshots show the collection process and its output.

Use a collector appropriate to the lab and the permissions of the current account. Avoid publishing collection archives that contain sensitive directory data.

![Intelligence evidence 17 — BloodHound collection commands and output](assets/intelligence-stage-17.png)

### 18. Review BloodHound Enumeration Results

The collection identifies domain users, groups, computers and relationships. Review the graph for service-account relationships and delegation paths rather than relying only on individual account properties.

![Intelligence evidence 18 — BloodHound enumeration results](assets/intelligence-stage-18.png)

### 19. Analyse the BloodHound Relationship Graph

The graph in the source document illustrates the discovered relationships and the path toward the service account used in the next stage.

![Intelligence evidence 19 — BloodHound relationship graph](assets/intelligence-stage-19.png)

### 20. Review the gMSA and Delegation Findings

The report references [gMSADumper](https://github.com/micahvandeusen/gMSADumper) to enumerate group Managed Service Account information. The screenshot shows a service-account result for `svc_int`; the source notes that the hash was not cracked.

A later BloodHound view indicates that `svc_int` has a delegation relationship. Review the account's delegation configuration and the exact principal/service relationship before attempting any Kerberos workflow.

![Intelligence evidence 20 — BloodHound delegation details](assets/intelligence-stage-20.png)

### 21. Enumerate gMSA Information

The source walkthrough uses gMSADumper to query managed service account information. The screenshot shows the resulting service-account data. Treat any retrieved managed password material as a secret, even if it cannot be cracked offline.

Reference:

```text
https://github.com/micahvandeusen/gMSADumper
```

![Intelligence evidence 21 — gMSADumper service-account output](assets/intelligence-stage-21.png)

### 22. Confirm the Delegation Relationship

The next BloodHound view highlights the delegation configuration associated with `svc_int`. The source notes that this account can delegate, which motivates the subsequent Kerberos ticket workflow.

![Intelligence evidence 22 — svc_int delegation relationship](assets/intelligence-stage-22.png)

### 23. Synchronise Time with the Domain Controller

Kerberos is sensitive to clock skew. The report synchronises the attacking machine's time with the domain controller before continuing:

```bash
sudo ntpdate <DOMAIN_CONTROLLER_IP>
```

Use the lab domain controller as the time source and confirm that the local clock is aligned before requesting or using Kerberos tickets.

![Intelligence evidence 23 — Synchronising time with the domain controller](assets/intelligence-stage-23.png)

### 24. Review the Kerberos Ticket Workflow

The source walkthrough obtains Kerberos ticket material using the delegation relationship. Ticket files and encoded ticket contents are sensitive authentication material and should not be included in a public repository.

The screenshot documents the ticket workflow and its output. Keep the exact ticket and account-specific parameters private.

![Intelligence evidence 24 — Kerberos ticket workflow](assets/intelligence-stage-24.png)

### 25. Review the Authentication Result

The source notes that a ticket was obtained, but the subsequent `psexec` or `wmiexec` authentication attempts did not provide the expected access. This is an important distinction: obtaining a Kerberos ticket does not automatically mean that every remote execution service will accept it. Service principal names, delegation scope, ticket type, target service and account privileges all matter.

![Intelligence evidence 25 — Remote execution authentication attempt](assets/intelligence-stage-25.png)

## User and Root Flag Evidence

### 26. Locate the User Flag and Supporting File

The final page of the source document shows the `user.txt` file in an SMB share and a `creds.txt` file in the same view. Treat the credential file as sensitive and do not publish its contents.

The original document ends with a `Root flag` heading, but does not provide a separate readable screenshot of the root flag. The README therefore does not claim to show a verified root-flag value.

![Intelligence evidence 26 — SMB share containing user.txt and creds.txt](assets/intelligence-stage-26.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| PDF documents expose internal information and password clues | High | Helps attackers identify users and credentials |
| Weak/default password accepted by a domain account | High | Enables authenticated SMB access |
| SMB shares expose scripts and user files | Medium–High | Reveals internal automation and potentially sensitive data |
| Scheduled script uses the running user's credentials for web requests | High | Can expose NTLM authentication to attacker-influenced name resolution |
| DNS records for monitored hosts can be influenced in the lab | High | Can redirect outbound authentication attempts |
| NTLMv2 challenge-response can be captured | High | Enables offline password auditing |
| Service-account and delegation relationships are discoverable | High | Exposes potential Kerberos attack paths |
| gMSA and delegation configuration require careful review | High | Misconfiguration can expose service-account privileges |
| Kerberos ticket obtained but remote execution fails | Informational | Demonstrates that ticket acquisition alone does not guarantee service access |

## Remediation Recommendations

- Remove passwords and credential hints from public or internally accessible PDF documents.
- Replace default and shared passwords with unique, long credentials.
- Audit user accounts for weak passwords and enforce strong authentication controls.
- Restrict SMB share access and remove unnecessary read access to internal scripts and user files.
- Review scheduled scripts for outbound authentication behavior.
- Avoid making HTTP requests to hostnames that can be influenced by untrusted DNS records.
- Use fully qualified, trusted service endpoints and validate DNS resolution.
- Block outbound SMB from servers and application hosts unless explicitly required.
- Reduce NTLM usage and monitor outbound NTLM authentication attempts.
- Prefer Kerberos and modern authentication mechanisms where feasible.
- Protect service-account credentials and use gMSA where appropriate.
- Review gMSA password-read permissions and remove unnecessary principals.
- Audit constrained and resource-based delegation configurations.
- Restrict delegation to explicitly approved services and accounts.
- Monitor unusual Kerberos service-ticket requests and delegation use.
- Synchronise domain systems with trusted time sources.
- Protect ticket caches, credential files, hashes and other authentication artifacts.
- Monitor access to sensitive SMB shares and credential files.
- Review BloodHound attack paths regularly and remediate excessive privileges.

## References

- [Hack The Box](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Kerbrute](https://github.com/ropnop/kerbrute)
- [NetExec](https://github.com/Pennyw0rth/NetExec)
- [SMBMap](https://github.com/ShawnDEvans/smbmap)
- [Responder](https://github.com/lgandx/Responder)
- [Impacket](https://github.com/fortra/impacket)
- [Hashcat](https://hashcat.net/hashcat/)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
- [gMSADumper](https://github.com/micahvandeusen/gMSADumper)
- [MITRE ATT&CK — LLMNR/NBT-NS Poisoning and SMB Relay](https://attack.mitre.org/techniques/T1557/001/)
- [MITRE ATT&CK — Steal or Forge Kerberos Tickets](https://attack.mitre.org/techniques/T1558/)
- [Microsoft — Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview)

---

*All 26 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX order: Nmap scan; Intelligence website and PDF links; PDF text enumeration; Kerbrute user enumeration; SMB credential validation; SMB share permissions; SMB directory listing; user flag file; monitoring script download; PowerShell script logic; Responder listener; DNS tool operations; NTLMv2/Hashcat output; Ted Graves SMB enumeration; credential/account evidence; further SMB access; BloodHound collection; BloodHound enumeration; relationship graph; delegation view; gMSADumper output; svc_int delegation; time synchronisation; Kerberos ticket workflow; remote execution attempt; and final SMB user/credential file evidence. Passwords, hashes, tickets and flag values are not reproduced in this README.*
