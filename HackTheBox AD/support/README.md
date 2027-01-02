# Support — Hack The Box Walkthrough

A walkthrough of the **Support** machine on Hack The Box, covering Windows Active Directory reconnaissance, SMB share enumeration, .NET application reverse engineering, encrypted credential recovery, LDAP enumeration, authenticated WinRM access, Resource-Based Constrained Delegation (RBCD), Kerberos ticket generation and remote SYSTEM access.

The initial Nmap scan identifies a Windows Server domain controller exposing SMB, LDAP, Kerberos, DNS and WinRM-related services. SMB enumeration reveals a readable `support-tools` share containing a ZIP archive with utilities and a Windows application. Inspection of the application in dnSpy exposes an LDAP username and an encrypted password. Reverse engineering the application's decryption routine makes it possible to recover the credential and use it for LDAP enumeration.

LDAP reveals the `support` account and a password-like value in its account description. The credentials are validated and used to establish an Evil-WinRM session as `support`.

The privilege-escalation path uses Resource-Based Constrained Delegation. The domain's machine-account quota permits a user to create a computer account. PowerView and Powermad are used to create a controlled computer object and configure the domain controller's `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute so that the new computer account is trusted for delegation to the DC. Rubeus derives the computer account's RC4 key and requests an S4U service ticket impersonating `Administrator`. The resulting Kerberos ticket is converted to a ccache file and used with Impacket PsExec to obtain an `NT AUTHORITY\\SYSTEM` shell on the domain controller.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target IP addresses, domain names, usernames, passwords, hashes, Kerberos tickets and flags are lab-specific. Credentials, hashes, ticket material and flag values are intentionally not reproduced in this README.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Support |
| Operating System | Windows Server 2022 |
| Domain | `support.htb` |
| Domain Controller | `dc.support.htb` |
| Primary Services | SMB, LDAP, Kerberos, DNS, WinRM, RPC |
| Initial Enumeration | Nmap, SMBMap, smbclient, dnSpy |
| Initial Credential Discovery | Reverse engineering `UserInfo.exe` and LDAP enumeration |
| Initial Access | WinRM as `support` |
| Privilege Escalation | Resource-Based Constrained Delegation (RBCD) |
| Tools | Nmap, SMBMap, smbclient, dnSpy, Python, LDAP utilities, Evil-WinRM, PowerView, Powermad, Rubeus, Impacket |
| Final Access | `NT AUTHORITY\SYSTEM` |

## Scope

The assessment covers network and service discovery, SMB share permissions, inspection of files in the support-tools share, .NET application reverse engineering, encrypted credential recovery, LDAP enumeration, account validation, WinRM access, machine-account quota checks, domain controller delegation attributes, computer-account creation, RBCD configuration, Kerberos S4U ticket requests, ticket conversion and remote administrative execution.

## Objectives

- Identify the target's exposed services and Active Directory domain.
- Enumerate SMB shares and identify accessible support tooling.
- Inspect the supplied ZIP archive and `UserInfo.exe`.
- Reverse engineer the application's credential decryption logic.
- Recover and validate the LDAP credentials.
- Enumerate the domain and inspect user attributes.
- Identify the `support` account and validate its credentials.
- Establish a remote PowerShell session over WinRM.
- Check the domain machine-account quota and the DC's RBCD attribute.
- Create a controlled computer account.
- Configure RBCD on the domain controller computer object.
- Use Rubeus to request a Kerberos ticket impersonating Administrator.
- Convert the ticket to a ccache file.
- Use Impacket to obtain SYSTEM access and retrieve the root flag.

## Skills & Tools

`Nmap` · `SMB` · `SMBMap` · `smbclient` · `dnSpy` · `.NET Reverse Engineering` · `Python` · `LDAP` · `Evil-WinRM` · `PowerView` · `Powermad` · `RBCD` · `Kerberos` · `Rubeus` · `Impacket` · `PsExec`

## Attack Path

```text
Nmap reconnaissance
        |
        v
SMB share enumeration
        |
        v
Read support-tools share and retrieve ZIP archive
        |
        v
Inspect UserInfo.exe with dnSpy
        |
        v
Reverse engineer encrypted LDAP credential handling
        |
        v
Recover credential and enumerate LDAP
        |
        v
Discover support account information
        |
        v
Validate support credentials
        |
        v
Evil-WinRM as support
        |
        v
Check machine-account quota and DC delegation attribute
        |
        v
Create controlled computer account
        |
        v
Configure RBCD on the domain controller object
        |
        v
Rubeus: derive RC4 key and request S4U ticket
        |
        v
Impersonate Administrator with Kerberos
        |
        v
Convert .kirbi ticket to ccache
        |
        v
Impacket PsExec
        |
        v
NT AUTHORITY\\SYSTEM on dc.support.htb
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -p- -T4 -A <TARGET_IP>
```

The scan identifies a Windows Server 2022 domain controller with Active Directory services. Important exposed services include SMB, LDAP, Kerberos, DNS and Windows remote-management-related ports.

![Support evidence 01 — Nmap service and version scan](assets/support-stage-01.png)

## SMB Enumeration and Application Reverse Engineering

### 2. Enumerate SMB Shares

Use SMBMap to identify accessible shares and their permissions:

```bash
smbmap -H <TARGET_IP> -u '<USERNAME>' -p '<PASSWORD>'
```

The source screenshot shows the available shares, including administrative shares, `NETLOGON`, `SYSVOL` and `support-tools`. The `support-tools` share is readable and contains files worth investigating.

![Support evidence 02 — SMB share enumeration](assets/support-stage-02.png)

### 3. Inspect the Support Tools Share

Connect to the share and list its contents:

```bash
smbclient //<TARGET_IP>/support-tools -U '<USERNAME>'
```

The screenshot shows a ZIP archive and several Windows utilities, including a .NET application named `UserInfo.exe`. Download the archive for offline inspection.

![Support evidence 03 — Support tools share contents](assets/support-stage-03.png)

### 4. Inspect UserInfo.exe in dnSpy

Open `UserInfo.exe` in dnSpy and inspect its classes and methods. The application contains LDAP-related functionality and credential-handling logic. The source screenshots show the relevant code and the encrypted password value.

![Support evidence 04 — UserInfo.exe code inspection in dnSpy](assets/support-stage-04.png)

### 5. Identify the Credential Decryption Logic

Follow the code path that handles the LDAP password. The application includes a custom decryption routine rather than storing the credential as ordinary plaintext. Understanding the implementation makes it possible to reproduce the decryption process outside the application.

![Support evidence 05 — Credential decryption routine in dnSpy](assets/support-stage-05.png)

### 6. Reproduce the Decryption in Python

The source walkthrough recreates the application's decryption process in Python. The screenshot shows the small script and its output. Keep recovered credentials private and do not copy them into public notes.

![Support evidence 06 — Python credential decryption](assets/support-stage-06.png)

## LDAP Enumeration and Credential Validation

### 7. Enumerate LDAP

Use the recovered LDAP credentials to query the domain controller:

```bash
ldapsearch \
  -x -H ldap://<DOMAIN_CONTROLLER> \
  -D '<BIND_DN>' \
  -w '<PASSWORD>' \
  -b 'DC=support,DC=htb'
```

The source screenshots show LDAP entries and domain information, including the Users container and user attributes.

![Support evidence 07 — LDAP enumeration output](assets/support-stage-07.png)

![Support evidence 08 — LDAP Users container details](assets/support-stage-08.png)

### 8. Inspect the Support Account

Review the LDAP attributes for the `support` user. The source document shows account metadata and a password-like value in the `info` attribute. This is a credential exposure issue: sensitive authentication material should not be placed in descriptive directory fields.

![Support evidence 09 — Support user LDAP attributes](assets/support-stage-09.png)

### 9. Validate the Credentials

Validate the recovered account credentials against the available domain services. The source screenshot shows the credential check and successful authentication to the remote management service.

![Support evidence 10 — Credential validation](assets/support-stage-10.png)

## Initial Shell Access

### 10. Establish an Evil-WinRM Session

Use the validated `support` account to connect to WinRM:

```bash
evil-winrm -i <TARGET_IP> -u 'support' -p '<PASSWORD>'
```

The screenshot shows a PowerShell session running as the `support` user. This provides the foothold required to inspect the host and continue the Active Directory privilege-escalation path.

![Support evidence 11 — Evil-WinRM session as support](assets/support-stage-11.png)

### 11. Retrieve the User Flag

Navigate to the `support` user's Desktop and retrieve `user.txt`:

```powershell
cd C:\Users\support\Desktop
dir
type user.txt
```

The source screenshot confirms that the user flag file is present. The flag value is intentionally omitted.

![Support evidence 12 — User flag retrieval](assets/support-stage-12.png)

## Resource-Based Constrained Delegation

### 12. Transfer the Required PowerShell Tools

The walkthrough transfers PowerView, Powermad and Rubeus to the target for the Active Directory operations:

- `PowerView.ps1` — Active Directory enumeration and object/ACL operations.
- `Powermad.ps1` — computer-account creation.
- `Rubeus.exe` — Kerberos ticket and S4U operations.

The screenshot shows the three files being uploaded to a working directory. Treat these tools as dual-use security utilities and use them only in the authorised lab.

![Support evidence 13 — Uploading PowerView, Powermad and Rubeus](assets/support-stage-13.png)

### 13. Load the PowerShell Modules

Change to the working directory and load the scripts:

```powershell
Set-Location C:\ProgramData
. .\PowerView.ps1
. .\Powermad.ps1
```

The source screenshot shows the tools in the directory and the scripts being invoked.

![Support evidence 14 — Tool directory and PowerShell module loading](assets/support-stage-14.png)

### 14. Check the Machine Account Quota

Check the domain's machine-account quota:

```powershell
Get-DomainObject -Identity "DC=SUPPORT,DC=HTB" |
    Select-Object -ExpandProperty 'ms-DS-MachineAccountQuota'
```

The source walkthrough shows a quota of 10, meaning an authenticated domain user can create computer accounts within the configured limit, subject to domain policy.

![Support evidence 15 — Machine account quota check](assets/support-stage-15.png)

### 15. Inspect the Domain Controller and RBCD Attribute

Identify the domain controller and verify that the `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute is empty before the lab modification:

```powershell
Get-DomainController | Select-Object Name, OSVersion
Get-DomainComputer DC | Select-Object Name, msds-allowedtoactonbehalfofotheridentity
```

The source screenshot identifies a Windows Server 2022 domain controller and shows the RBCD attribute as unset.

![Support evidence 16 — Domain controller and RBCD attribute checks](assets/support-stage-16.png)

### 16. Create a Controlled Computer Account

Use the available machine-account quota to create a computer account controlled by the current user. The source screenshot shows the computer-account creation operation and the resulting object information.

The new computer account's credentials and SID are sensitive and are intentionally omitted.

![Support evidence 17 — Creating a controlled computer account](assets/support-stage-17.png)

### 17. Configure Resource-Based Constrained Delegation

Configure the domain controller's RBCD security descriptor so that the newly created computer account is permitted to act on behalf of other identities to services on the DC.

At a high level, the operation sets the `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute on the domain controller computer object to a security descriptor containing the controlled computer account's SID.

This is the key privilege-escalation step: the attacker-controlled computer account becomes trusted for resource-based delegation to the domain controller.

![Support evidence 18 — Configuring RBCD on the domain controller](assets/support-stage-18.png)

## Kerberos S4U Ticket Generation

### 18. Derive the Computer Account Kerberos Key

Use Rubeus to calculate the Kerberos key material for the controlled computer account from its password:

```powershell
.\Rubeus.exe hash /password:<COMPUTER_ACCOUNT_PASSWORD> /user:<COMPUTER_ACCOUNT> /domain:support.htb
```

The source screenshot shows the available hash types. The walkthrough selects the `rc4_hmac` value for the subsequent ticket request. Do not publish the key or password.

![Support evidence 19 — Rubeus hash calculation](assets/support-stage-19.png)

### 19. Request an S4U Ticket for Administrator

Use the controlled computer account and its Kerberos key to request a service ticket that impersonates the `Administrator` identity to the target service on the domain controller.

The source screenshots show Rubeus performing the S4U workflow and producing the resulting ticket. The ticket contents are intentionally omitted.

![Support evidence 20 — Rubeus S4U ticket request](assets/support-stage-20.png)

![Support evidence 21 — Kerberos ticket output](assets/support-stage-21.png)

![Support evidence 22 — Completed ticket request](assets/support-stage-22.png)

### 20. Convert the Kerberos Ticket

Convert the generated `.kirbi` ticket to the ccache format expected by Impacket:

```bash
ticketConverter.py <TICKET_FILE>.kirbi <TICKET_FILE>.ccache
```

Set the Kerberos cache environment variable to the resulting file:

```bash
export KRB5CCNAME=<TICKET_FILE>.ccache
```

The screenshots show the ticket conversion and cache preparation.

![Support evidence 23 — Converting the Kerberos ticket to ccache](assets/support-stage-23.png)

## SYSTEM Access and Root Flag

### 21. Obtain a SYSTEM Shell with Impacket PsExec

Use the Kerberos ticket with Impacket PsExec to connect to the domain controller:

```bash
impacket-psexec -k -no-pass <DOMAIN>/<ADMINISTRATOR>@<DOMAIN_CONTROLLER>
```

The source screenshot shows PsExec connecting to the domain controller, creating and starting a remote service, and opening a Windows command shell. The `whoami` output confirms `nt authority\system`.

![Support evidence 24 — Impacket PsExec and SYSTEM shell](assets/support-stage-24.png)

### 22. Retrieve the Root Flag

Navigate to the Administrator Desktop and retrieve `root.txt`:

```cmd
cd C:\Users\Administrator\Desktop
dir
type root.txt
```

The final screenshot shows the root flag file and its retrieval from the SYSTEM-level session. The flag value is intentionally omitted.

![Support evidence 25 — Administrator Desktop and root flag](assets/support-stage-25.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Readable support-tools SMB share exposes an application and utilities | Medium | Provides material for offline reverse engineering |
| Application contains recoverable LDAP credential material | High | Exposes a domain credential |
| Password-like value stored in an LDAP user attribute | High | Allows credential discovery by directory enumeration |
| User can create a computer account due to machine-account quota | Medium | Provides a prerequisite for the RBCD attack path |
| RBCD can be configured on the domain controller object | Critical | Enables Kerberos impersonation to services on the DC |
| S4U ticket impersonates Administrator | Critical | Provides privileged service access |
| Kerberos ticket enables remote PsExec execution | Critical | Results in SYSTEM access on the domain controller |

## Remediation Recommendations

- Restrict access to SMB shares and review the contents of software/tool distribution shares.
- Remove unnecessary archives, binaries and source material from broadly readable shares.
- Do not embed credentials or reversible credential material in client applications.
- Avoid custom reversible password encryption; use a secrets manager and appropriate identity-based access.
- Remove passwords and other secrets from LDAP attributes such as `info` and `description`.
- Rotate any credentials exposed through application binaries or directory attributes.
- Apply least privilege to domain accounts and review remote management access.
- Consider reducing or disabling the domain machine-account quota where business requirements permit.
- Monitor computer-account creation and changes to computer objects.
- Audit `msDS-AllowedToActOnBehalfOfOtherIdentity` on domain controllers and other high-value computer objects.
- Restrict who can modify the RBCD attribute and the DACLs of computer objects.
- Monitor suspicious S4U2Self and S4U2Proxy activity and unusual service-ticket requests.
- Prefer AES Kerberos encryption where supported and reduce reliance on RC4.
- Protect domain controller administrative services and restrict SMB/RPC access to trusted management systems.
- Monitor remote service creation and PsExec-style lateral movement.
- Review Active Directory delegation configurations regularly and remove unneeded delegation relationships.

## References

- [Hack The Box](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [SMBMap](https://github.com/ShawnDEvans/smbmap)
- [dnSpy](https://github.com/dnSpy/dnSpy)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [PowerView / PowerSploit](https://github.com/PowerShellMafia/PowerSploit)
- [Powermad](https://github.com/Kevin-Robertson/Powermad)
- [Rubeus](https://github.com/GhostPack/Rubeus)
- [Impacket](https://github.com/fortra/impacket)
- [Microsoft — Kerberos Constrained Delegation Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview)
- [Microsoft — Active Directory Security](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/active-directory-security-best-practices)

---

*All 25 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX order. They cover Nmap reconnaissance; SMB share enumeration and support-tools contents; dnSpy inspection and credential decryption; LDAP enumeration and the support account attributes; credential validation and Evil-WinRM access; user flag retrieval; PowerView, Powermad and Rubeus transfer; machine-account quota and RBCD attribute checks; computer-account creation; RBCD configuration; Rubeus key calculation and S4U ticket generation; Kerberos ticket conversion; Impacket PsExec; SYSTEM confirmation; and root flag retrieval. Passwords, hashes, ticket contents and flag values are not reproduced in this README.*
