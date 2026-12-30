# VulNet: Active — TryHackMe Walkthrough

A walkthrough of the **VulNet: Active** room on TryHackMe, covering Windows network reconnaissance, Redis service enumeration, file disclosure through Redis/Lua functionality, NTLMv2 credential capture, SMB enumeration, PowerShell reverse-shell execution, and Active Directory privilege escalation through misconfigured Group Policy Object (GPO) permissions.

The initial Nmap scan identifies a Windows Server 2019 host with SMB/RPC services and Redis exposed on port `6379`. Redis enumeration reveals the Windows host configuration and a file path associated with the Redis installation. The report investigates a Redis/Lua file-read weakness and uses it to retrieve `userflag.txt`.

The assessment then uses the Redis functionality to trigger an outbound SMB authentication attempt toward the attacking machine. Responder captures an NTLMv2 challenge-response, which is audited offline. With the recovered credentials, SMB enumeration identifies the `Enterprise-Share` share and a PowerShell script named `PurgeIrrelevantData_1826.ps1`. The report modifies the script to invoke a PowerShell reverse shell, uploads it with `nc.exe`, and receives a shell as `vulnet\enterprise-security`. The user flag is retrieved from that account's Desktop.

For privilege escalation, the report runs SharpHound and imports the collected data into BloodHound. The graph identifies that `enterprise-security` has Generic Write rights over the `security-pol-vn` GPO in the `vulnet.local` domain. The report uses a GPO abuse technique to add the account to the local Administrators group through policy, refreshes Group Policy with `gpupdate /force`, and authenticates with Impacket `psexec`. The resulting shell runs as `NT AUTHORITY\SYSTEM`, allowing retrieval of `system.txt` from the Administrator Desktop.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, callback addresses, credentials, hashes, and flags are lab-specific. Do not reuse lab credentials or publish recovered secrets. Original screenshots may contain lab-specific evidence.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | VulNet: Active |
| Difficulty | Hard (Windows / Active Directory) |
| Operating System | Windows Server 2019 |
| Domain | `vulnet.local` |
| Target IP in report | `10.10.140.206` (lab instance; may change) |
| Primary Services | SMB, RPC, Redis |
| Redis Port | `6379` |
| Redis Version | `2.8.2402` |
| Initial File Disclosure | Redis / Lua-based file-read weakness |
| Credential Capture | NTLMv2 via Responder |
| Initial Access | Modified PowerShell script in SMB share |
| Initial Account | `vulnet\enterprise-security` |
| User Flag | `userflag.txt` |
| Privilege Escalation | BloodHound-identified Generic Write over GPO |
| GPO | `security-pol-vn` |
| Final Access | `NT AUTHORITY\SYSTEM` |
| Root Flag File | `system.txt` |

## Scope

The assessment covers exposed TCP services, Redis configuration and command enumeration, file disclosure through Redis/Lua functionality, NTLMv2 authentication capture, offline password auditing, SMB share enumeration, PowerShell script analysis and modification, reverse-shell access, BloodHound data collection, GPO permission analysis, Group Policy abuse, and SYSTEM-level access.

## Objectives

- Enumerate exposed ports and identify the Windows and Redis services.
- Enumerate Redis and identify useful host configuration and file paths.
- Investigate the Redis/Lua file-read weakness.
- Retrieve the user flag through the identified file-read path.
- Trigger an outbound SMB authentication attempt and capture NTLMv2 material.
- Audit the captured response offline.
- Enumerate SMB shares using the recovered credentials.
- Download and inspect `PurgeIrrelevantData_1826.ps1`.
- Modify the script to establish a lab reverse shell.
- Retrieve the user flag as `enterprise-security`.
- Run SharpHound and import the data into BloodHound.
- Identify Generic Write rights over the `security-pol-vn` GPO.
- Apply the documented GPO abuse technique.
- Refresh Group Policy and verify elevated access.
- Obtain a SYSTEM shell using Impacket `psexec`.
- Retrieve the root flag from the Administrator Desktop.

## Skills & Tools

`Nmap` · `Redis` · `redis-cli` · `Lua` · `Responder` · `NTLMv2` · `Hashcat` · `SMB Enumeration` · `smbclient` · `PowerShell` · `Invoke-PowerShellTcp` · `Netcat` · `SharpHound` · `BloodHound` · `Group Policy` · `GPO ACLs` · `Generic Write` · `Impacket` · `psexec.py`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Redis service discovery on port 6379
        |
        v
Redis configuration and file-path enumeration
        |
        v
Redis / Lua file-read weakness
        |
        v
Retrieve userflag.txt
        |
        v
Trigger outbound SMB authentication
        |
        v
Capture NTLMv2 with Responder
        |
        v
Offline password audit
        |
        v
SMB enumeration with recovered credentials
        |
        v
Discover Enterprise-Share
        |
        v
Download PurgeIrrelevantData_1826.ps1
        |
        v
Modify script to invoke PowerShell reverse shell
        |
        v
Upload modified script and nc.exe
        |
        v
Receive shell as vulnet\enterprise-security
        |
        v
Retrieve user.txt
        |
        v
Run SharpHound and import data into BloodHound
        |
        v
Identify Generic Write over security-pol-vn GPO
        |
        v
Abuse GPO to add account to Administrators
        |
        v
gpupdate /force
        |
        v
Impacket psexec
        |
        v
NT AUTHORITY\SYSTEM
        |
        v
Retrieve system.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -sC -sV -p- <TARGET_IP>
```

The report identifies a Windows Server 2019 host. The most notable exposed service is Redis on port `6379`, alongside SMB and Windows RPC services.

| Port | Service | Observation |
|---|---|---|
| 33 | Domain-related service | Listed in the original scan |
| 135 | MSRPC | Microsoft Windows RPC |
| 139 | NetBIOS-SSN | Windows networking |
| 445 | SMB | Microsoft file sharing |
| 464 | kpasswd5 | Kerberos password service |
| 6379 | Redis | Redis key-value store, version `2.8.2402` |
| 9389 | .NET Message Framing | Windows domain-related service |
| 49665+ | MSRPC | Dynamic Windows RPC endpoints |

The Redis service is the primary initial investigation target because it is exposed over the network and reports a legacy Redis version.

![VulNet Active walkthrough evidence 01](assets/vulnet-active-stage-01.png)

## Redis Enumeration and File Disclosure

### 2. Enumerate Redis

Connect to the Redis service:

```bash
redis-cli -h <TARGET_IP> -p 6379
```

Query the server information:

```redis
INFO
```

The report identifies Redis version `2.8.2402` running on Windows. Redis information also reveals host and configuration details that help guide further enumeration.

![VulNet Active walkthrough evidence 02](assets/vulnet-active-stage-02.png)

### 3. Identify Redis File Paths and Configuration

The report inspects Redis configuration-related values and identifies a Windows path associated with the Redis installation:

```text
C:\Users\enterprise-security\Downloads\Redis-x64-2.8.2402
```

This provides useful context about the service's execution environment and the files available to the Redis process.

![VulNet Active walkthrough evidence 03](assets/vulnet-active-stage-03.png)

### 4. Investigate the Redis / Lua File-Read Weakness

The report investigates a Redis/Lua-related file-read weakness. The Redis functionality is used to access files on the Windows host, including the user flag.

The original report references this research:

- [Red Team Diary — Stealthily Backdooring CMS Through Redis Memory Space](https://medium.com/@d.bougioukas/red-team-diary-entry-2-stealthily-backdooring-cms-through-redis-memory-space-5813c62f8add)

The report demonstrates that the Redis/Lua functionality can be used to read a local file and retrieve `userflag.txt`.

![VulNet Active walkthrough evidence 04](assets/vulnet-active-stage-04.png)

## NTLMv2 Credential Capture

### 5. Start Responder

The report starts Responder on the interface connected to the lab network to capture outbound NTLM authentication:

```bash
sudo responder -I <VPN_INTERFACE>
```

Keep Responder running while testing the Redis-based path that causes the target to attempt SMB authentication to the attacking machine.

![VulNet Active walkthrough evidence 05](assets/vulnet-active-stage-05.png)

### 6. Trigger the Outbound Authentication Attempt

The report uses the Redis/Lua functionality to make the target attempt to access an SMB path hosted by the attacking machine. This results in an NTLM authentication attempt.

The screenshot captures the Redis/Lua execution and the resulting access attempt. The exact callback/share address is lab-specific and should be replaced with the attacker's current VPN address.

![VulNet Active walkthrough evidence 06](assets/vulnet-active-stage-06.png)

### 7. Capture the NTLMv2 Challenge-Response

Responder receives an NTLMv2 challenge-response from the target. The report saves the captured response for offline password auditing.

The account context shown in the evidence is associated with the `enterprise-security` user. Do not publish the full captured response or recovered password in a public repository.

![VulNet Active walkthrough evidence 07](assets/vulnet-active-stage-07.png)

### 8. Audit the NTLMv2 Response

The report uses Hashcat to audit the captured NetNTLMv2 response against a wordlist:

```bash
hashcat -m 5600 <HASH_FILE> <WORDLIST_PATH>
```

The recovered credentials are then used for SMB enumeration. The original screenshot preserves the cracking evidence without requiring the recovered secret to be repeated in this README.

![VulNet Active walkthrough evidence 08](assets/vulnet-active-stage-08.png)

## SMB Enumeration and Initial Access

### 9. Enumerate SMB Shares

Using the recovered credentials, enumerate the SMB shares:

```bash
smbclient -L //<TARGET_IP>/ -U '<USERNAME>'
```

The report identifies the following shares:

- `ADMIN$`
- `C$`
- `Enterprise-Share`
- `IPC$`
- `NETLOGON`
- `SYSVOL`

The `Enterprise-Share` share is particularly relevant because it contains a PowerShell script named `PurgeIrrelevantData_1826.ps1`.

![VulNet Active walkthrough evidence 09](assets/vulnet-active-stage-09.png)

### 10. Download the PowerShell Script

Connect to the share and download the script:

```bash
smbclient //<TARGET_IP>/Enterprise-Share -U '<USERNAME>'
```

From the SMB prompt:

```text
ls
get PurgeIrrelevantData_1826.ps1
```

The report retrieves the script for local inspection.

![VulNet Active walkthrough evidence 10](assets/vulnet-active-stage-10.png)

### 11. Inspect the Original Script

Review the downloaded PowerShell script:

```bash
cat PurgeIrrelevantData_1826.ps1
```

The original script includes a cleanup operation targeting files under the public documents directory. The report modifies the script so that its execution can be used to establish a reverse PowerShell session in the authorised lab.

![VulNet Active walkthrough evidence 11](assets/vulnet-active-stage-11.png)

### 12. Prepare the PowerShell Reverse-Shell Function

The report uses an `Invoke-PowerShellTcp`-style function to create a reverse PowerShell connection. The screenshot shows the function and its parameters, including the callback IP address and port.

The callback must point to the attacking machine's reachable TryHackMe VPN address. The function is included in the modified lab script rather than being treated as a general-purpose production script.

![VulNet Active walkthrough evidence 12](assets/vulnet-active-stage-12.png)

### 13. Upload the Modified Script and Netcat Binary

The report uploads the modified PowerShell script and `nc.exe` to the `Enterprise-Share` SMB share:

```text
put PurgeIrrelevantData_1826.ps1
put nc.exe
```

The screenshot confirms that both files are present in the share.

![VulNet Active walkthrough evidence 13](assets/vulnet-active-stage-13.png)

### 14. Start the Listener and Receive the Shell

Start a Netcat listener on the port configured in the modified script:

```bash
nc -nvlp 1234
```

When the target executes the modified script, the listener receives a PowerShell connection. The report verifies the account context:

```powershell
whoami
```

The resulting shell runs as:

```text
vulnet\enterprise-security
```

![VulNet Active walkthrough evidence 14](assets/vulnet-active-stage-14.png)

### 15. Retrieve the User Flag

Navigate to the user's Desktop and read the flag:

```powershell
cd C:\Users\enterprise-security\Desktop
dir
type user.txt
```

The report confirms successful retrieval of the user flag.

![VulNet Active walkthrough evidence 15](assets/vulnet-active-stage-15.png)

## Active Directory Enumeration and Privilege Escalation

### 16. Run SharpHound

The report uses SharpHound to collect Active Directory information for BloodHound analysis. It transfers the PowerShell collector to the target and runs a collection:

```powershell
Invoke-BloodHound -CollectionMethod All -ZipFileName blood.zip
```

The resulting ZIP archive contains the data required for BloodHound.

![VulNet Active walkthrough evidence 16](assets/vulnet-active-stage-16.png)

### 17. Transfer the BloodHound Collection

The report transfers the generated BloodHound ZIP archive to the SMB share so that it can be downloaded to the attacking machine and imported into BloodHound.

The screenshot shows the archive being copied from the target's Downloads directory to the `Enterprise-Share` location.

![VulNet Active walkthrough evidence 17](assets/vulnet-active-stage-17.png)

### 18. Download and Import the Collection

Download the BloodHound archive from the SMB share and import it into the BloodHound interface.

The imported data allows the report to inspect domain relationships and identify the permissions held by `enterprise-security`.

![VulNet Active walkthrough evidence 18](assets/vulnet-active-stage-18.png)

### 19. Identify the GPO Permission in BloodHound

BloodHound identifies that `enterprise-security` has **Generic Write** rights over the GPO:

```text
security-pol-vn
```

The GPO belongs to the `vulnet.local` domain. Generic Write grants the ability to modify non-protected attributes of the target object. In this lab, the report uses the GPO permission as a route to influence group membership through policy.

![VulNet Active walkthrough evidence 19](assets/vulnet-active-stage-19.png)

### 20. Review the Active Directory Attack Path

The BloodHound graph shows the relevant domain relationships and the GPO permission that provides the route to elevated access.

The key finding is the control relationship between `enterprise-security` and `security-pol-vn`. This is the basis for the GPO abuse stage.

![VulNet Active walkthrough evidence 20](assets/vulnet-active-stage-20.png)

### 21. Abuse the GPO Permission

The report downloads and runs a GPO exploitation script to modify the policy so that the `enterprise-security` account is added to the local Administrators group through the GPO.

The screenshot shows the script execution and the policy modification. The exact command and parameters should be taken from the original lab evidence and adapted only to the authorised target environment.

![VulNet Active walkthrough evidence 21](assets/vulnet-active-stage-21.png)

### 22. Refresh Group Policy

After modifying the GPO, refresh policy on the target:

```powershell
gpupdate /force
```

The report confirms that both computer and user policy updates complete successfully. This applies the modified policy and enables the account's elevated group membership.

![VulNet Active walkthrough evidence 22](assets/vulnet-active-stage-22.png)

### 23. Obtain an Elevated Shell with Impacket psexec

The report authenticates with Impacket `psexec` using the account and recovered credentials:

```bash
impacket-psexec <DOMAIN>/<USERNAME>:'<PASSWORD>'@<TARGET_IP>
```

Verify the resulting security context:

```cmd
whoami
```

The screenshot confirms:

```text
nt authority\system
```

This demonstrates successful privilege escalation to SYSTEM.

![VulNet Active walkthrough evidence 23](assets/vulnet-active-stage-23.png)

### 24. Retrieve the Root Flag

With SYSTEM-level access, navigate to the Administrator Desktop and read the final flag:

```cmd
cd C:\Users\Administrator\Desktop
dir
type system.txt
```

The report confirms the root flag is stored in `system.txt`.

![VulNet Active walkthrough evidence 24](assets/vulnet-active-stage-24.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Redis exposed on the network | High | Exposes a legacy service and its data/configuration interface |
| Redis/Lua file-read weakness | High | Allows local file disclosure through the Redis service context |
| NTLMv2 authentication captured through outbound SMB access | High | Enables offline password auditing and possible credential recovery |
| SMB share exposes a PowerShell script | Medium | Provides an application/script execution path for further testing |
| Modified script results in shell as `enterprise-security` | High | Provides authenticated access to the Windows host |
| Generic Write permission over `security-pol-vn` GPO | Critical | Allows policy modification that can affect privileged group membership |
| GPO modification grants administrative membership | Critical | Enables privilege escalation |
| SYSTEM shell obtained through Impacket psexec | Critical | Demonstrates full compromise of the Windows host |

## Remediation Recommendations

- Do not expose Redis directly to untrusted networks.
- Upgrade unsupported Redis versions and restrict access with firewall rules and authentication.
- Disable or restrict dangerous Redis commands and scripting capabilities where not required.
- Run Redis under a dedicated low-privilege service account with minimal file-system access.
- Prevent Redis from accessing sensitive operating-system files.
- Monitor Redis for unusual Lua execution, file access, and outbound SMB connections.
- Restrict outbound NTLM authentication and use stronger authentication protections where possible.
- Apply least-privilege access to SMB shares and review writable script locations.
- Protect administrative PowerShell scripts from unauthorised modification.
- Sign PowerShell scripts and use application control to restrict untrusted script execution.
- Remove unnecessary Generic Write and other broad ACL permissions from GPOs.
- Restrict who can modify Group Policy Objects and monitor GPO changes.
- Ensure GPOs cannot be modified by ordinary user accounts.
- Monitor changes to local Administrators group membership and Group Policy application.
- Restrict remote service creation and administrative SMB access.
- Rotate credentials exposed during the assessment and investigate persistence after a confirmed compromise.

## References

- [TryHackMe — VulNet: Active](https://tryhackme.com/)
- [Redis Documentation](https://redis.io/docs/)
- [Redis Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Responder](https://github.com/lgandx/Responder)
- [Hashcat](https://hashcat.net/hashcat/)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
- [SharpHound](https://github.com/SpecterOps/SharpHound)
- [Impacket](https://github.com/fortra/impacket)
- [Microsoft — Group Policy](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)

---

*All 24 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow the original DOCX order: Nmap scan; Redis server information; Redis Windows path/configuration evidence; Redis/Lua file-read and user-flag evidence; Responder startup; Redis-triggered outbound SMB attempt; captured NTLMv2 response; Hashcat audit; SMB share listing; PowerShell script download; original script contents; reverse-shell function; modified script and nc.exe upload; received PowerShell shell; user Desktop and user flag; SharpHound collection; BloodHound ZIP transfer; SMB download of collection; initial BloodHound GPO view; domain graph; GPO exploitation script; gpupdate output; psexec SYSTEM shell; and final system.txt evidence. Commands use placeholders for target addresses and credentials. Verify the exact Redis weakness, script behavior, domain configuration, and GPO ACLs against the lab before reproducing the workflow.*
