# Rebound — Hack The Box Walkthrough

A walkthrough of the **Rebound** machine on Hack The Box, covering Windows Active Directory reconnaissance, SMB and RID enumeration, Kerberos ticket attacks, BloodHound analysis, delegated group membership, gMSA password access, constrained delegation / resource-based constrained delegation, and final domain compromise.

The initial Nmap scan identifies a Windows domain controller in the `REBOUND.HTB` domain. SMB enumeration reveals the host and domain naming, while RID brute forcing expands the list of domain users and groups. Kerberos enumeration is then used to identify accounts and obtain ticket material for offline password analysis. Initial credential attempts do not directly provide a shell, so the walkthrough pivots to BloodHound and LDAP-based ACL enumeration.

BloodHound reveals a path involving the `ServiceMgmt` group, the `Service Users` OU and the `WinRM_SVC` account. The user `oorend` has self-membership rights over `ServiceMgmt`; membership in this group can then be used to obtain control over objects in the Service Users OU. The walkthrough uses this delegated access to change the `WinRM_SVC` account password and obtain a WinRM session.

Further enumeration identifies active sessions and a gMSA-related path. The user `brady` has `ReadGMSAPassword` over the `delegator$` group Managed Service Account. The account is associated with constrained delegation to the HTTP service on `dc01.rebound.htb`. The later stages use the retrieved service-account material and delegation configuration to request tickets, impersonate the domain controller computer account, dump domain credentials and authenticate as Administrator.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, domain names, usernames, passwords, hashes, tickets and flags are lab-specific. Sensitive credential values are represented by placeholders and should never be committed to a public repository.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Rebound |
| Operating System | Windows Server 2019 |
| Domain | `REBOUND.HTB` |
| Domain Controller | `dc01.rebound.htb` |
| Primary Services | DNS, Kerberos, LDAP/LDAPS, SMB, WinRM, HTTP |
| Initial Enumeration | Nmap, SMBMap, RID brute force, Kerberos |
| Directory Analysis | BloodHound, bloodhound-python, PowerView |
| Initial Foothold | Delegated Active Directory rights and WinRM_SVC |
| Privilege Escalation | gMSA password access and delegation abuse |
| Tools | Nmap, SMBMap, Impacket, NetExec/CrackMapExec, BloodHound, bloodyAD, PowerView, Evil-WinRM |
| Final Access | Administrator |

## Scope

The assessment covers network and service discovery, local name resolution, SMB share enumeration, RID brute forcing, Kerberos user and ticket enumeration, offline ticket analysis, password spraying in the lab, BloodHound collection and graph analysis, LDAP/LDAPS ACL enumeration, self-membership abuse, delegated rights over the Service Users OU, WinRM access, session enumeration, gMSA password retrieval, delegation discovery, ticket requests, credential dumping and pass-the-hash authentication.

## Objectives

- Identify the domain controller and exposed services.
- Enumerate SMB shares and domain identities.
- Expand domain user enumeration using RID brute forcing.
- Identify Kerberos accounts and collect ticket material for offline analysis.
- Collect and analyse Active Directory relationships with BloodHound.
- Identify the `Self` membership right over `ServiceMgmt`.
- Add `oorend` to the `ServiceMgmt` group.
- Use the group's delegated rights over the Service Users OU.
- Obtain access as `WinRM_SVC`.
- Enumerate active sessions and identify the gMSA-related attack path.
- Use `ReadGMSAPassword` against `delegator$`.
- Confirm the delegation configuration for the relevant HTTP SPN.
- Request the required Kerberos tickets and impersonate the domain controller account.
- Dump privileged credentials and obtain Administrator access.
- Retrieve the user and root flags.

## Skills & Tools

`Nmap` · `SMBMap` · `RID Brute Force` · `Kerberos` · `AS-REP Roasting` · `Kerberoasting` · `Impacket` · `NetExec / CrackMapExec` · `BloodHound` · `bloodhound-python` · `PowerView` · `bloodyAD` · `LDAP / LDAPS` · `gMSA` · `ReadGMSAPassword` · `Constrained Delegation` · `Resource-Based Constrained Delegation` · `Evil-WinRM` · `Pass-the-Hash`

## Attack Path

```text
Nmap reconnaissance
        |
        v
SMB and RID enumeration
        |
        v
Kerberos user / ticket enumeration
        |
        v
BloodHound and LDAP ACL collection
        |
        v
oorend --Self membership--> ServiceMgmt
        |
        v
ServiceMgmt delegated rights over Service Users OU
        |
        v
Control WinRM_SVC account
        |
        v
WinRM access as WinRM_SVC
        |
        v
Enumerate active sessions
        |
        v
Identify Brady --ReadGMSAPassword--> delegator$
        |
        v
Retrieve gMSA secret and inspect delegation
        |
        v
Request / use Kerberos delegation tickets
        |
        v
Impersonate DC01$ for the HTTP service
        |
        v
Dump domain credentials
        |
        v
Administrator pass-the-hash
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

The scan identifies a Windows Server domain controller and several Active Directory services, including DNS, Kerberos, LDAP, SMB and WinRM. The screenshots also show the domain naming and host details.

![Rebound evidence 01 — Nmap service and version scan](assets/rebound-stage-01.png)

### 2. Configure Local Name Resolution

Add the target's domain and hostnames to the local hosts file so tools can resolve the domain controller and domain consistently.

```bash
sudo nano /etc/hosts
```

Add the lab target mapping (use the IP assigned to your own HTB instance):

```text
<TARGET_IP>  rebound.htb dc01.rebound.htb dc01
```

The screenshot shows the hosts-file entries used by the walkthrough.

![Rebound evidence 02 — Local hosts-file configuration](assets/rebound-stage-02.png)

## SMB and Kerberos Enumeration

### 3. Enumerate SMB Shares

Use SMBMap to inspect shares exposed by the domain controller:

```bash
smbmap -H <TARGET_IP> -u 'guest' -p ''
```

The screenshot shows the accessible and restricted shares, including `IPC$`, `NETLOGON`, `SYSVOL` and administrative shares. Record the permissions and continue with domain enumeration.

![Rebound evidence 03 — SMB share enumeration](assets/rebound-stage-03.png)

### 4. Perform RID Brute Force

Use RID enumeration to discover additional domain users and groups. The original walkthrough expands the default range to 20,000 to identify more accounts.

```bash
impacket-lookupsid 'rebound.htb/guest'@<TARGET_IP> \
  -no-pass \
  -max-rid 20000
```

RID enumeration can reveal identities that are not exposed through anonymous user listing. The screenshot shows the expanded results.

![Rebound evidence 04 — RID brute-force enumeration](assets/rebound-stage-04.png)

### 5. Prepare Kerberos User Enumeration

Build a candidate username list from the enumeration results and use it for Kerberos checks. The walkthrough proceeds with ticket-based enumeration after the initial SMB results.

Keep the username list limited to the lab domain and avoid applying these techniques to systems without explicit authorisation.

![Rebound evidence 05 — Kerberos user enumeration preparation](assets/rebound-stage-05.png)

### 6. Identify Accounts and Ticket Material

The source walkthrough obtains Kerberos ticket material for discovered accounts. The first ticket shown could not be recovered with the tested wordlist, so the assessment continues with additional Kerberos enumeration rather than treating that result as a password.

![Rebound evidence 06 — Kerberos ticket output](assets/rebound-stage-06.png)

### 7. Collect Additional Kerberos Tickets

Collect the available ticket material and save the results for offline analysis. The source screenshots show multiple ticket entries being collected and placed into a list.

![Rebound evidence 07 — Additional Kerberos ticket collection](assets/rebound-stage-07.png)

### 8. Attempt Offline Password Analysis

The walkthrough tests the collected ticket material against a password list. The screenshot shows Hashcat starting and the selected mode. The tested wordlist does not recover the password at this stage.

```bash
hashcat -m <KERBEROS_HASH_MODE> <TICKET_HASH_FILE> <WORDLIST>
```

Use the correct Hashcat mode for the ticket format actually collected. Do not assume every Kerberos ticket type uses the same mode.

![Rebound evidence 08 — Hashcat ticket analysis](assets/rebound-stage-08.png)

### 9. Review Service Account Candidates

The source walkthrough identifies service-account candidates and attempts credential validation in the lab. These attempts do not directly produce a shell, so the next stage pivots to BloodHound and ACL enumeration.

![Rebound evidence 09 — Service-account and credential validation results](assets/rebound-stage-09.png)

### 10. Validate Candidate Credentials

The screenshots show a series of SMB authentication checks. None of the tested credentials provides the required interactive session, so continue with directory relationship enumeration rather than assuming that a successful or failed SMB check proves broader access.

![Rebound evidence 10 — SMB credential validation](assets/rebound-stage-10.png)

## BloodHound and LDAP Enumeration

### 11. Start BloodHound Collection

The initial BloodHound collection attempt encounters LDAP resolution or collection errors. The walkthrough adjusts the collection approach instead of using the broad `All` collection method.

![Rebound evidence 11 — Initial BloodHound collection attempt](assets/rebound-stage-11.png)

### 12. Use Alternative Collection Methods

The source walkthrough uses alternative collection paths, including CrackMapExec/NetExec and `bloodhound-python`, with selected collection methods rather than `-c All`.

Example collection structure:

```bash
bloodhound-python \
  -d rebound.htb \
  -u '<DOMAIN_USER>' \
  -p '<PASSWORD>' \
  -dc dc01.rebound.htb \
  -ns <TARGET_IP> \
  -c Group,LocalAdmin,Session,Trusts,ACL
```

Adjust the collection methods to those supported by the installed BloodHound Python collector and the permissions available to the account. The screenshot shows the successful collection approach.

![Rebound evidence 12 — Alternative BloodHound collection](assets/rebound-stage-12.png)

### 13. Review the BloodHound Graph

Import the collected data into BloodHound and inspect the relationship graph. The source graph highlights two users in the `ServiceMgmt` group and the group's relationship to the `Service Users` OU, which contains `WinRM_SVC`.

The important path is the delegated access chain leading from `oorend` to the `WinRM_SVC` account.

![Rebound evidence 13 — BloodHound domain relationship graph](assets/rebound-stage-13.png)

### 14. Enumerate Relevant Accounts over LDAPS

The walkthrough uses a Python implementation of PowerView to query LDAP/LDAPS. Authenticate using an account for which lab credentials are available.

```bash
powerview rebound.htb/<DOMAIN_USER>:'<PASSWORD>' \
  -dc-ip <TARGET_IP>
```

The screenshot shows the LDAPS session and the subsequent enumeration of the relevant users.

![Rebound evidence 14 — PowerView LDAPS connection and user enumeration](assets/rebound-stage-14.png)

### 15. Inspect User Objects

Review the relevant account properties, including object SID, group membership, account flags and service-account attributes. The source screenshot shows the `ldap_monitor` and `oorend` user objects.

![Rebound evidence 15 — Enumeration of ldap_monitor and oorend](assets/rebound-stage-15.png)

### 16. Identify the Self-Membership Right

Inspect the security descriptor and Active Directory rights on the `ServiceMgmt` group. The screenshot shows `ActiveDirectoryRights` set to `Self` for `oorend`, indicating self-membership rights: the user can add themselves to the group.

![Rebound evidence 16 — Self-membership permission on ServiceMgmt](assets/rebound-stage-16.png)

### 17. Confirm the BloodHound Path

The focused BloodHound graph shows the path from `oorend` to `ServiceMgmt`, then to `Service Users`, and onward to `WinRM_SVC`. This confirms why the self-membership permission matters.

![Rebound evidence 17 — Oorend to WinRM_SVC attack path](assets/rebound-stage-17.png)

## Initial Windows Access

### 18. Add Oorend to ServiceMgmt

Use the delegated self-membership permission to add `oorend` to `ServiceMgmt`. The original walkthrough uses bloodyAD for the group-membership operation.

```bash
bloodyAD \
  --host <TARGET_IP> \
  -d rebound.htb \
  -u 'oorend' \
  -p '<OOREND_PASSWORD>' \
  add groupMember 'ServiceMgmt' 'oorend'
```

Verify that the membership change has been applied before continuing.

![Rebound evidence 18 — Adding oorend to ServiceMgmt](assets/rebound-stage-18.png)

### 19. Use ServiceMgmt Rights over the Service Users OU

The walkthrough identifies that membership in `ServiceMgmt` provides the rights needed to modify objects in the Service Users OU. It then grants the controlled account the required rights over the relevant user object.

The source screenshot shows the group and ACL operations used to establish control over the service account.

![Rebound evidence 19 — Delegated rights over Service Users](assets/rebound-stage-19.png)

### 20. Set the WinRM_SVC Password

Use the delegated rights to set a new lab password for `WinRM_SVC`. The password is represented by a placeholder.

```bash
bloodyAD \
  --host <TARGET_IP> \
  -d rebound.htb \
  -u 'oorend' \
  -p '<OOREND_PASSWORD>' \
  set password 'WinRM_SVC' '<NEW_WINRM_SVC_PASSWORD>'
```

The screenshot shows the password operation and the resulting authentication.

![Rebound evidence 20 — WinRM_SVC password change](assets/rebound-stage-20.png)

### 21. Establish WinRM Access as WinRM_SVC

Authenticate to WinRM with the new lab credential:

```bash
evil-winrm -i <TARGET_IP> \
  -u 'WinRM_SVC' \
  -p '<NEW_WINRM_SVC_PASSWORD>'
```

Verify the current identity:

```powershell
whoami
```

![Rebound evidence 21 — WinRM session as WinRM_SVC](assets/rebound-stage-21.png)

### 22. Retrieve the User Flag

Navigate to the service account's Desktop:

```powershell
cd C:\Users\winrm_svc\Desktop
dir
type user.txt
```

The screenshot confirms the user flag file. The flag value is intentionally omitted from this README.

![Rebound evidence 22 — User flag retrieval](assets/rebound-stage-22.png)

## Session Enumeration and gMSA Discovery

### 23. Run SharpHound Again

With the new access, run SharpHound again to refresh the Active Directory collection. New privileges and sessions may expose additional relationships that were not visible during the initial collection.

![Rebound evidence 23 — Updated SharpHound collection](assets/rebound-stage-23.png)

### 24. Enumerate Active Sessions

The walkthrough identifies active sessions on the domain controller. Session information is useful for understanding which users are logged on and which accounts may have access to privileged resources.

![Rebound evidence 24 — Active session enumeration](assets/rebound-stage-24.png)

### 25. Review the ReadGMSAPassword Relationship

The BloodHound graph highlights a `ReadGMSAPassword` relationship involving Brady and the `delegator$` group Managed Service Account. This permission allows an authorised principal to retrieve the managed service account's password material.

![Rebound evidence 25 — ReadGMSAPassword relationship](assets/rebound-stage-25.png)

### 26. Inspect the gMSA and Delegation Configuration

The source walkthrough uses the collected data and directory queries to identify the gMSA and its delegation configuration. It also builds or transfers the required lab tooling to inspect the relevant session and account information.

![Rebound evidence 26 — gMSA and delegation tooling preparation](assets/rebound-stage-26.png)

### 27. Retrieve the gMSA Password Material

Use an authorised account with the `ReadGMSAPassword` right to retrieve the `delegator$` managed password. The source screenshot shows the resulting credential material. Treat it as a secret and do not publish the hash or password.

![Rebound evidence 27 — gMSA password retrieval evidence](assets/rebound-stage-27.png)

### 28. Confirm the Service Principal Name and Delegation

The `delegator$` account is associated with the browser service SPN on the domain controller and is configured for delegation to the HTTP service. The source walkthrough uses `findDelegation` to confirm the delegation type and target.

The report describes constrained delegation without protocol transition and then proceeds with a resource-based constrained delegation / additional-ticket workflow. These are related but distinct Kerberos mechanisms; verify the exact delegation attributes in your own lab data before reproducing the ticket sequence.

![Rebound evidence 28 — Delegation and SPN configuration evidence](assets/rebound-stage-28.png)

## Kerberos Delegation and Domain Compromise

### 29. Confirm Delegation with Impacket

Use Impacket's delegation enumeration to inspect the account and the SPNs it can delegate to:

```bash
impacket-findDelegation \
  'rebound.htb/<DOMAIN_USER>:<PASSWORD>' \
  -dc-ip <TARGET_IP>
```

The screenshot shows the `delegator$` account and the HTTP delegation target.

![Rebound evidence 29 — Impacket findDelegation results](assets/rebound-stage-29.png)

### 30. Review the Delegation Configuration

The walkthrough reviews the `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute and the relevant service-account relationship. This attribute is central to resource-based constrained delegation (RBCD), while the `msDS-AllowedToDelegateTo` attribute is used for classic constrained delegation. Do not conflate the two when documenting or validating the attack path.

![Rebound evidence 30 — Delegation configuration review](assets/rebound-stage-30.png)

### 31. Prepare the Delegation Ticket Workflow

The source walkthrough obtains a Kerberos ticket for the relevant account and configures the Kerberos cache environment for the next request. The credential cache is sensitive and should be stored securely.

![Rebound evidence 31 — Kerberos ticket acquisition](assets/rebound-stage-31.png)

### 32. Set the Kerberos Credential Cache

Point the Kerberos tools to the acquired cache:

```bash
export KRB5CCNAME='<TICKET_CACHE_FILE>'
```

The screenshot shows the cache environment variable being set.

![Rebound evidence 32 — Setting KRB5CCNAME](assets/rebound-stage-32.png)

### 33. Request the Service Ticket

The original walkthrough requests a service ticket for the HTTP SPN and uses an additional ticket to impersonate the domain controller computer account. This is a specialised delegation workflow; ensure the SPN, account identity and ticket cache correspond to the current lab instance.

The original command is retained as a reference in the screenshot, but the credential hash and ticket contents are not reproduced in this README.

![Rebound evidence 33 — Service-ticket request and delegation workflow](assets/rebound-stage-33.png)

### 34. Validate the Resulting Ticket

Review the returned ticket and confirm that the request completed as expected before using it in subsequent authorised lab operations.

![Rebound evidence 34 — Result of the delegation ticket request](assets/rebound-stage-34.png)

### 35. Dump Domain Credentials

The walkthrough uses the resulting Kerberos context with Impacket's secrets-dumping functionality to retrieve domain credential material.

```bash
impacket-secretsdump \
  -k \
  -no-pass \
  '<DOMAIN>/<TARGET_HOST>$'@<DOMAIN_CONTROLLER>
```

Use the exact identity and cache produced by the preceding lab steps. The screenshot shows the credential-dumping output. All hashes and secrets are intentionally omitted.

![Rebound evidence 35 — Domain credential dump](assets/rebound-stage-35.png)

### 36. Authenticate with Pass-the-Hash

Use the recovered Administrator NTLM hash to establish a WinRM session in the lab. The hash is represented by a placeholder.

```bash
evil-winrm -i <TARGET_IP> \
  -u 'Administrator' \
  -H '<ADMINISTRATOR_NTLM_HASH>'
```

Verify the current identity:

```powershell
whoami
```

![Rebound evidence 36 — Administrator pass-the-hash session](assets/rebound-stage-36.png)

### 37. Retrieve the Root Flag

Navigate to the Administrator Desktop and retrieve the root flag:

```powershell
cd C:\Users\Administrator\Desktop
dir
type root.txt
```

The final screenshot documents the Administrator session and root-flag retrieval. The flag value is omitted from this README.

![Rebound evidence 37 — Administrator Desktop and root flag](assets/rebound-stage-37.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| SMB and RID enumeration disclose domain identities | Medium | Supports user and group discovery |
| Kerberos ticket material can be collected for offline analysis | High | May expose weak service-account passwords |
| `oorend` has self-membership rights over `ServiceMgmt` | High | Enables membership in a security group |
| `ServiceMgmt` has delegated rights over Service Users | Critical | Enables control over service-account objects |
| `WinRM_SVC` credentials can be reset | Critical | Provides remote access as a service account |
| `ReadGMSAPassword` exposes gMSA password material | Critical | Can compromise the managed service identity |
| Delegation configuration permits impersonation paths | Critical | Can enable access as a more privileged service or computer account |
| Domain credential material is recoverable | Critical | Enables domain-level administrative access |

## Remediation Recommendations

- Restrict anonymous and guest SMB access and limit information exposed through RID enumeration.
- Monitor Kerberos ticket requests for unusual volume and suspicious service-account targeting.
- Use long, random, managed passwords for service accounts and gMSAs.
- Review service-account SPNs and remove unnecessary SPNs.
- Audit all group membership rights, especially `Self` / self-membership permissions.
- Remove unnecessary delegated ACLs on OUs and user objects.
- Avoid granting broad rights such as `GenericAll` over service-account containers.
- Review who can reset service-account passwords and who can modify service-account attributes.
- Restrict `ReadGMSAPassword` to the smallest possible set of principals.
- Audit gMSA retrieval events and monitor unusual reads of managed password attributes.
- Review constrained delegation and resource-based constrained delegation settings.
- Remove unnecessary `msDS-AllowedToDelegateTo` and `msDS-AllowedToActOnBehalfOfOtherIdentity` entries.
- Avoid allowing delegation to sensitive services or privileged computer accounts without a documented business need.
- Apply the Protected Users group and account-not-delegated controls where appropriate, while validating application compatibility.
- Monitor changes to group membership, object ownership, delegation attributes and privileged ACLs.
- Rotate service-account credentials and invalidate exposed tickets after suspected compromise.
- Restrict WinRM access to approved administrative systems and accounts.
- Protect domain controllers as Tier 0 assets and monitor credential dumping behavior.

## References

- [Hack The Box](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [SMBMap](https://github.com/ShawnDEvans/smbmap)
- [Impacket](https://github.com/fortra/impacket)
- [NetExec](https://github.com/Pennyw0rth/NetExec)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
- [bloodhound-python](https://github.com/dirkjanm/BloodHound.py)
- [bloodyAD](https://github.com/CravateRouge/bloodyAD)
- [PowerView — PowerSploit](https://github.com/PowerShellMafia/PowerSploit)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [Microsoft — Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview)
- [Microsoft — Kerberos Constrained Delegation Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview)

---

*All 43 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX order. They cover Nmap and hosts-file setup; SMB and RID enumeration; Kerberos ticket collection and analysis; credential checks; BloodHound collection and graph analysis; LDAPS user and ACL enumeration; self-membership and ServiceMgmt group changes; WinRM_SVC access and the user flag; updated SharpHound and session enumeration; gMSA and delegation evidence; Impacket delegation checks and ticket requests; credential dumping; Administrator pass-the-hash; and root-flag retrieval. Passwords, hashes, ticket contents and flag values are not reproduced in this README.*
