# Reset — TryHackMe Walkthrough

A walkthrough of the **Reset** room on TryHackMe, covering Windows Active Directory reconnaissance, SMB share enumeration, NTLMv2 credential capture through a writable share, Kerberos authentication attacks, remote access with recovered credentials, and a BloodHound-guided privilege-escalation chain using delegated Active Directory permissions.

The assessment begins with Nmap and SMB enumeration. The target exposes a `Data` share that is writable even though the initial enumeration does not reveal useful credentials. A document recovered from the share provides the name **Lilly O'Neill** and an OTP-style password clue, `ResetMe123!`, but the username is not immediately sufficient to authenticate. Because the share is writable, the report uses `ntlm_theft` to generate an LNK file and places it in the share while Responder listens for authentication attempts. This captures an NTLMv2 challenge-response for the `AUTOMATE` account, which is then audited offline with Hashcat.

Using the recovered account, the report performs Kerberos enumeration and identifies AS-REP roastable account material. One of the retrieved hashes is crackable. The recovered credentials are used to access the target through Evil-WinRM and retrieve the user flag.

For the final stage, BloodHound is used to map the shortest privilege path to the domain controller. The report identifies a sequence of object-control and password-reset relationships: `TABATHA_BRITT` has `GenericAll` over `SHAWNA_BRAY`; `SHAWNA_BRAY` can force a password change for `CRUZ_HALL`; and `CRUZ_HALL` can force a password change for `DARLA_WINTERS`. The `DARLA_WINTERS` account has RDP rights on the domain controller and constrained-delegation rights. The report uses the delegated account and Impacket's `getST` to request an Administrator service ticket, exports the resulting Kerberos cache, and uses `wmiexec` to obtain an Administrator shell on the domain controller.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, domain accounts, passwords, hashes, tickets, callback details, and flags are lab-specific. Passwords, hashes, and flag values are not repeated in the README text; original screenshots may still display lab evidence.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Reset |
| Difficulty | Hard (Active Directory challenge) |
| Operating System | Windows Server domain environment |
| Domain | `THM.CORP` |
| Domain Controller | `HAYSTACK.THM.CORP` |
| Primary Services | SMB, RPC, Kerberos, LDAP, WinRM, RDP |
| SMB Share | `Data` |
| Initial Credential Technique | NTLMv2 capture via malicious LNK file and Responder |
| Initial Account | `AUTOMATE` |
| Kerberos Technique | AS-REP roasting and offline password auditing |
| Initial Remote Access | Evil-WinRM |
| BloodHound Starting Account | `TABATHA_BRITT` |
| AD Privilege Chain | `GenericAll` → `ForceChangePassword` → `ForceChangePassword` → RDP / constrained delegation |
| Final Technique | Kerberos constrained-delegation abuse with Impacket `getST` and `wmiexec` |
| Final Access | Domain Administrator context |

## Scope

The assessment covers Windows service discovery, SMB share enumeration, recursive review of the `Data` share, identification of user-related information in a document, NTLMv2 capture from a writable share, offline hash auditing, Kerberos account enumeration and AS-REP roasting, remote access using recovered credentials, user-flag retrieval, BloodHound collection and graph analysis, abuse of delegated password-reset rights, constrained-delegation ticket requests, and remote command execution on the domain controller.

## Objectives

- Enumerate exposed Windows and Active Directory services.
- Identify SMB shares and determine their access permissions.
- Recursively inspect the writable `Data` share.
- Review the recovered document for account and authentication clues.
- Generate an LNK file with `ntlm_theft` and place it in the share.
- Capture an NTLMv2 challenge-response with Responder.
- Audit the captured hash offline with Hashcat.
- Enumerate domain accounts and identify AS-REP roastable users.
- Recover a usable password from the Kerberos hash material.
- Establish remote access and retrieve the user flag.
- Collect Active Directory data for BloodHound.
- Map the privilege path from `TABATHA_BRITT` to the domain controller.
- Exercise the documented `GenericAll` and `ForceChangePassword` relationships.
- Use constrained delegation to request an Administrator service ticket.
- Export the Kerberos ticket cache and use Impacket `wmiexec`.
- Verify administrative access and retrieve the root flag.

## Skills & Tools

`Nmap` · `SMB Enumeration` · `smbclient` · `NTLMv2` · `ntlm_theft` · `Responder` · `Hashcat` · `Kerberos` · `AS-REP Roasting` · `Impacket` · `Evil-WinRM` · `BloodHound` · `bloodhound-python` · `Neo4j` · `rpcclient` · `getST.py` · `wmiexec.py` · `RDP` · `Active Directory ACLs` · `Constrained Delegation`

## Attack Path

```text
Nmap reconnaissance
        |
        v
SMB share enumeration
        |
        v
Discover writable Data share
        |
        v
Recover document with user / OTP clue
        |
        v
Generate LNK with ntlm_theft
        |
        v
Upload LNK to Data share
        |
        v
Capture AUTOMATE NTLMv2 challenge-response with Responder
        |
        v
Crack/audit hash with Hashcat
        |
        v
Kerberos enumeration and AS-REP roasting
        |
        v
Crack one AS-REP hash
        |
        v
Remote access with Evil-WinRM
        |
        v
Retrieve user.txt
        |
        v
BloodHound collection and graph analysis
        |
        v
TABATHA_BRITT --GenericAll--> SHAWNA_BRAY
        |
        v
SHAWNA_BRAY --ForceChangePassword--> CRUZ_HALL
        |
        v
CRUZ_HALL --ForceChangePassword--> DARLA_WINTERS
        |
        v
DARLA_WINTERS: RDP rights + constrained delegation
        |
        v
Impacket getST requests Administrator ticket
        |
        v
Export Administrator.ccache
        |
        v
Impacket wmiexec against HAYSTACK.THM.CORP
        |
        v
Administrator access and root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -sC -sV -p- <TARGET_IP>
```

The report identifies a Windows Active Directory environment with services relevant to SMB, RPC, Kerberos, LDAP, remote management, and RDP. The domain controller is later identified as `HAYSTACK.THM.CORP` in the report.

Use the actual Nmap output to confirm the exposed ports and service versions before proceeding.

![Reset walkthrough evidence 01](assets/reset-stage-01.png)

### 2. SMB Share Enumeration

Enumerate the available SMB shares:

```bash
smbclient -L //<TARGET_IP>/ -U '<USERNAME>'
```

The report identifies the following shares:

- `ADMIN$`
- `C$`
- `Data`
- `IPC$`
- `NETLOGON`
- `SYSVOL`

The `Data` share is the important finding. The report proceeds to inspect it and identifies that it is accessible for file operations.

![Reset walkthrough evidence 02](assets/reset-stage-02.png)

### 3. Recursively Download the Data Share

The report recursively downloads the contents of the `Data` share for local inspection. This reveals files that may contain useful account information.

A typical `smbclient` workflow is:

```bash
smbclient //<TARGET_IP>/Data -U '<USERNAME>'
```

Within the SMB client, inspect the directory structure and retrieve relevant files:

```text
recurse ON
prompt OFF
ls
mget *
```

The screenshot shows the recursive file retrieval and the files discovered in the share.

![Reset walkthrough evidence 03](assets/reset-stage-03.png)

### 4. Review the Recovered Document

Among the recovered files, the report identifies a document containing the name **Lilly O'Neill** and an OTP-style password clue.

The document includes the value `ResetMe123!`. The report does not treat this information as sufficient to identify a working account. Instead, it uses the share's write access to investigate whether an account authentication challenge can be captured.

Do not reuse the lab password or publish recovered secrets in a public repository.

![Reset walkthrough evidence 04](assets/reset-stage-04.png)

## NTLMv2 Credential Capture

### 5. Generate an LNK File with ntlm_theft

Because the `Data` share is writable, the report uses `ntlm_theft` to generate a shortcut file designed to trigger an outbound authentication attempt when accessed.

The screenshot shows the `ntlm_theft` command and the generated artifacts. The report selects an LNK file named `test.lnk` for the next step.

Use the script's own help output to confirm the available options in the version installed in your lab:

```bash
python3 ntlm_theft.py -h
```

![Reset walkthrough evidence 05](assets/reset-stage-05.png)

### 6. Start Responder

Start Responder on the interface connected to the TryHackMe lab network:

```bash
sudo responder -I <VPN_INTERFACE>
```

Responder listens for supported name-resolution and authentication traffic. Keep it running while the LNK file is present in the writable share and wait for the target to access it.

![Reset walkthrough evidence 06](assets/reset-stage-06.png)

### 7. Upload the LNK File to the Data Share

Connect to the share and upload the generated shortcut:

```bash
smbclient //<TARGET_IP>/Data -U '<USERNAME>'
```

Within the SMB client:

```text
put test.lnk
ls
```

The report confirms that `test.lnk` is uploaded to the `Data` share. The intended outcome is an authentication attempt from a domain account when the shortcut is accessed.

![Reset walkthrough evidence 07](assets/reset-stage-07.png)

### 8. Capture the NTLMv2 Challenge-Response

Responder receives an NTLMv2 challenge-response associated with the **`AUTOMATE`** account. The captured material is saved for offline password auditing.

The screenshot shows the captured authentication exchange. The hash itself is intentionally not copied into the README because it is credential material.

![Reset walkthrough evidence 08](assets/reset-stage-08.png)

### 9. Audit the NTLMv2 Hash with Hashcat

The report uses Hashcat to audit the captured NTLMv2 response against a wordlist.

A typical command for NetNTLMv2 is:

```bash
hashcat -m 5600 <HASH_FILE> <WORDLIST_PATH>
```

The exact hash format must be checked before selecting the Hashcat mode. The report successfully recovers the lab password for the `AUTOMATE` account.

![Reset walkthrough evidence 09](assets/reset-stage-09.png)

## Kerberos Enumeration

### 10. Enumerate AS-REP Roastable Accounts

With the `AUTOMATE` account, the report performs additional Kerberos enumeration and identifies accounts that return AS-REP material without requiring Kerberos pre-authentication.

The screenshot shows the account and hash output. AS-REP roasting is possible when an account has the `Do not require Kerberos preauthentication` setting enabled.

A common Impacket workflow is:

```bash
impacket-GetNPUsers <DOMAIN>/ -usersfile <USER_LIST> \
  -dc-ip <DOMAIN_CONTROLLER_IP> -format hashcat
```

Only perform this check within the authorized lab scope.

![Reset walkthrough evidence 10](assets/reset-stage-10.png)

### 11. Audit the AS-REP Hash

The report identifies an AS-REP hash that can be cracked with Hashcat. The exact Hashcat mode depends on the format returned by the enumeration tool; for common `$krb5asrep$23$` material, mode `18200` is used.

```bash
hashcat -m 18200 <ASREP_HASH_FILE> <WORDLIST_PATH>
```

The screenshot records the password-audit result. The recovered password is omitted from the README body.

![Reset walkthrough evidence 11](assets/reset-stage-11.png)

### 12. Review the Recovered Kerberos Credential Evidence

The next screenshot records the completed hash-audit output and supporting account information from the report. This credential material is used for the remote-access stage.

Keep recovered credentials in a protected lab notes location rather than committing them to a public repository.

![Reset walkthrough evidence 12](assets/reset-stage-12.png)

## Initial Access

### 13. Establish Remote Access with Evil-WinRM

The report uses the recovered `AUTOMATE` credentials to connect to the Windows target using Evil-WinRM:

```bash
evil-winrm -i <TARGET_IP> -u 'AUTOMATE' -p '<PASSWORD>'
```

The screenshot shows the remote PowerShell session being established.

![Reset walkthrough evidence 13](assets/reset-stage-13.png)

### 14. Retrieve the User Flag

After connecting, the report navigates to the user's Desktop and reads `user.txt`:

```powershell
cd Desktop
dir
type user.txt
```

The screenshot confirms the user flag is present in the `AUTOMATE` profile. The flag value is not repeated in the README text.

![Reset walkthrough evidence 14](assets/reset-stage-14.png)

## Active Directory Privilege Escalation

### 15. Collect Active Directory Data for BloodHound

To map relationships and identify a path to the domain controller, the report runs `bloodhound-python` using the `TABATHA_BRITT` account.

A typical collection command is:

```bash
bloodhound-python -d <DOMAIN> -u 'TABATHA_BRITT' \
  -p '<PASSWORD>' -dc <DOMAIN_CONTROLLER> \
  -c All -ns <DOMAIN_CONTROLLER_IP>
```

The report collects the domain data and generates JSON files for import into BloodHound.

![Reset walkthrough evidence 15](assets/reset-stage-15.png)

### 16. Import the Data into BloodHound

Start the Neo4j service and open BloodHound. Import the JSON files generated by the collector.

The report uses the BloodHound graph to identify the shortest available privilege path from the current account to the domain controller. The following screenshots preserve the individual relationship views and the path's progression.

![Reset walkthrough evidence 16](assets/reset-stage-16.png)

### 17. Identify GenericAll over SHAWNA_BRAY

BloodHound shows that `TABATHA_BRITT` has `GenericAll` rights over `SHAWNA_BRAY` (and also identifies control over `RAQUEL_BENSON`).

`GenericAll` represents broad control over the target Active Directory object. In the path documented by the report, this control is used to take over the `SHAWNA_BRAY` account and continue through its outbound privileges.

![Reset walkthrough evidence 17](assets/reset-stage-17.png)

### 18. Identify ForceChangePassword from SHAWNA_BRAY to CRUZ_HALL

The next BloodHound relationship shows that `SHAWNA_BRAY` has `ForceChangePassword` rights over `CRUZ_HALL`.

This permission allows the trustee to reset the target user's password without knowing the target's current password. The report uses the relationship to move to the next account in the privilege chain.

![Reset walkthrough evidence 18](assets/reset-stage-18.png)

### 19. Identify ForceChangePassword from CRUZ_HALL to DARLA_WINTERS

BloodHound then shows that `CRUZ_HALL` has `ForceChangePassword` rights over `DARLA_WINTERS`.

This creates the next step in the chain:

```text
TABATHA_BRITT
    |
    | GenericAll
    v
SHAWNA_BRAY
    |
    | ForceChangePassword
    v
CRUZ_HALL
    |
    | ForceChangePassword
    v
DARLA_WINTERS
```

![Reset walkthrough evidence 19](assets/reset-stage-19.png)

### 20. Identify DARLA_WINTERS Rights on the Domain Controller

The report identifies two important rights associated with `DARLA_WINTERS`:

- RDP access to the domain controller `HAYSTACK.THM.CORP`.
- Constrained delegation rights, represented through the `msDS-AllowedToDelegateTo` attribute.

The BloodHound view shows the relationship to the domain controller. The report notes that the delegation relationship can be abused to obtain a service ticket while impersonating a higher-privileged user, subject to the delegation configuration and account restrictions.

![Reset walkthrough evidence 20](assets/reset-stage-20.png)

### 21. Reset the SHAWNA_BRAY Password

The report uses `rpcclient` to exercise the password-reset permission associated with `TABATHA_BRITT` and `SHAWNA_BRAY`.

The screenshot shows the `setuserinfo2` workflow. A representative command structure is:

```text
rpcclient -U '<DOMAIN>/TABATHA_BRITT%<PASSWORD>' <DOMAIN_CONTROLLER_IP>
setuserinfo2 SHAWNA_BRAY 23 <NEW_PASSWORD>
```

The exact syntax and password level should be checked against the `rpcclient` version and the lab's domain configuration. The report then authenticates as `SHAWNA_BRAY` for the next link in the chain.

![Reset walkthrough evidence 21](assets/reset-stage-21.png)

### 22. Reset the CRUZ_HALL Password

After authenticating as `SHAWNA_BRAY`, the report uses the next `ForceChangePassword` relationship to reset `CRUZ_HALL`:

```text
rpcclient -U '<DOMAIN>/SHAWNA_BRAY%<PASSWORD>' <DOMAIN_CONTROLLER_IP>
setuserinfo2 CRUZ_HALL 23 <NEW_PASSWORD>
```

The screenshot shows the password-reset command and successful completion.

![Reset walkthrough evidence 22](assets/reset-stage-22.png)

### 23. Reset the DARLA_WINTERS Password

The report repeats the process as `CRUZ_HALL`, using the delegated password-reset permission over `DARLA_WINTERS`:

```text
rpcclient -U '<DOMAIN>/CRUZ_HALL%<PASSWORD>' <DOMAIN_CONTROLLER_IP>
setuserinfo2 DARLA_WINTERS 23 <NEW_PASSWORD>
```

This gives the report access to the account that has the constrained-delegation relationship to the domain controller.

![Reset walkthrough evidence 23](assets/reset-stage-23.png)

### 24. Review the Constrained Delegation Configuration

The report reviews the `msDS-AllowedToDelegateTo` values associated with `DARLA_WINTERS`. The screenshot lists the permitted service SPNs on `HAYSTACK.THM.CORP`.

Constrained delegation allows a service account to request tickets to configured services on behalf of another identity. The report investigates the delegation configuration and the service-name substitution issue described in the resource it follows.

This technique is sensitive to the exact delegation configuration, account flags, SPNs, and domain protections. Validate these prerequisites rather than assuming every constrained-delegation configuration is exploitable in the same way.

![Reset walkthrough evidence 24](assets/reset-stage-24.png)

### 25. Request an Administrator Service Ticket with Impacket getST

The report uses Impacket's `getST.py` to request a service ticket while impersonating the Administrator account through the delegation path.

A representative command structure is:

```bash
impacket-getST -spn '<DELEGATED_SPN>' \
  -impersonate Administrator \
  '<DOMAIN>/<DARLA_WINTERS>:<PASSWORD>' \
  -dc-ip <DOMAIN_CONTROLLER_IP>
```

The report obtains an `Administrator.ccache` ticket file. The screenshot shows the ticket request and successful cache creation.

![Reset walkthrough evidence 25](assets/reset-stage-25.png)

### 26. Export the Kerberos Ticket Cache

Set the Kerberos cache environment variable so Impacket tools can use the ticket:

```bash
export KRB5CCNAME=Administrator.ccache
```

The screenshot shows the environment variable being set to the generated cache file.

![Reset walkthrough evidence 26](assets/reset-stage-26.png)

### 27. Add the Domain Controller Hostname to /etc/hosts

The report notes that `HAYSTACK.THM.CORP` must resolve to the domain controller's IP address for the next Impacket connection.

Add the mapping to `/etc/hosts`:

```text
<TARGET_IP> HAYSTACK.THM.CORP
```

The screenshot shows the domain controller hostname and DNS domain information.

![Reset walkthrough evidence 27](assets/reset-stage-27.png)

### 28. Use Impacket wmiexec to Access the Domain Controller

With the Administrator ticket cache exported and the hostname resolving correctly, the report uses Impacket `wmiexec` to connect to the domain controller:

```bash
impacket-wmiexec -no-pass <DOMAIN>/Administrator@HAYSTACK.THM.CORP
```

The report verifies the resulting Windows identity with:

```cmd
whoami
```

The screenshot shows an Administrator context on the domain controller and the root-flag retrieval.

![Reset walkthrough evidence 28](assets/reset-stage-28.png)

### 29. Verify the Final Domain Controller Context

The final screenshot records the host/domain information used during the remote execution stage, including the `HAYSTACK.THM.CORP` hostname and the `THM.CORP` domain.

Together with the preceding `wmiexec` evidence, this confirms the final access path to the domain controller.

![Reset walkthrough evidence 29](assets/reset-stage-29.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Writable SMB `Data` share | High | Allows an attacker to place files that may trigger outbound authentication |
| NTLMv2 challenge-response captured through LNK | High | Enables offline password auditing and potential credential recovery |
| AS-REP roastable domain account | High | Exposes Kerberos material that can be attacked offline |
| Weak/recoverable domain password | Critical | Enables authenticated access and further domain enumeration |
| `GenericAll` over SHAWNA_BRAY | Critical | Allows broad manipulation of the target AD object |
| `ForceChangePassword` relationships | High | Permit password resets without knowing the target's existing password |
| Constrained delegation exposure | Critical | Can allow impersonation to delegated services and, in this case, a path to domain-controller compromise |
| Administrator ticket obtained and used with wmiexec | Critical | Demonstrates administrative compromise of the domain controller |

## Remediation Recommendations

- Remove unnecessary write permissions from SMB shares, especially shares accessible to multiple domain users.
- Restrict SMB share access and apply least-privilege share and NTFS permissions.
- Disable or restrict outbound NTLM authentication where operationally possible; prefer Kerberos and stronger authentication protections.
- Enable SMB signing and deploy protections against NTLM relay and credential capture.
- Treat captured NTLMv2 responses as sensitive and enforce long, unique passwords resistant to offline cracking.
- Disable Kerberos pre-authentication exceptions unless explicitly required and formally approved.
- Use strong passwords and monitor for AS-REP roasting and unusual Kerberos requests.
- Remove unnecessary `GenericAll`, `GenericWrite`, and `ForceChangePassword` rights from user objects.
- Review all AD ACLs regularly with BloodHound or equivalent directory-permission auditing.
- Protect privileged accounts and place them in appropriate protected groups.
- Review constrained-delegation configurations and restrict delegation to the minimum required service SPNs.
- Avoid delegation configurations that allow broad impersonation of privileged users.
- Monitor password resets, SPN changes, ticket requests, and unusual remote execution on domain controllers.
- Restrict RDP and WMI access to approved administrative hosts and accounts.
- Rotate all credentials exposed during the assessment and investigate potential persistence after domain compromise.

## References

- [TryHackMe — Reset](https://tryhackme.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Impacket](https://github.com/fortra/impacket)
- [Responder](https://github.com/lgandx/Responder)
- [ntlm_theft](https://github.com/Greenwolf/ntlm_theft)
- [Hashcat](https://hashcat.net/hashcat/)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
- [bloodhound-python](https://github.com/dirkjanm/BloodHound.py)
- [Microsoft — Kerberos constrained delegation](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview)
- [Microsoft — Active Directory security](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/)
- [Impacket getST.py](https://github.com/fortra/impacket)
- [Impacket wmiexec.py](https://github.com/fortra/impacket)

---

*All 29 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow the original DOCX order: Nmap output; SMB share enumeration; recursive share download; recovered Lilly O'Neill document; ntlm_theft LNK generation; Responder startup; LNK upload; captured AUTOMATE NTLMv2 response; Hashcat cracking output; AS-REP enumeration; Kerberos hash audit; supporting cracking output; Evil-WinRM connection; user-flag retrieval; BloodHound data collection; initial graph; GenericAll relationship; SHAWNA_BRAY-to-CRUZ_HALL ForceChangePassword; CRUZ_HALL-to-DARLA_WINTERS ForceChangePassword; DARLA_WINTERS RDP relationship; password reset for SHAWNA_BRAY; password reset for CRUZ_HALL; password reset for DARLA_WINTERS; constrained-delegation SPNs; getST ticket request; KRB5CCNAME export; domain-controller hostname information; wmiexec Administrator session and root-flag evidence; and final host/DNS mapping evidence. Commands use placeholders for target addresses and credentials. Verify exact account names, SPNs, service permissions, and ticket options against the lab before reproducing the workflow.*
