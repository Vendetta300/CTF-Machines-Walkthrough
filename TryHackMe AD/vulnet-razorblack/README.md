# VulNet: RazorBlack — TryHackMe Walkthrough

A walkthrough of the **VulNet: RazorBlack** room on TryHackMe, covering network reconnaissance, NFS and SMB enumeration, user discovery, Kerberos AS-REP roasting and Kerberoasting, NTLM credential recovery from protected archive files, remote access through Evil-WinRM, Windows backup/restore privileges, registry hive extraction, and recovery of multiple flags and hidden challenge clues.

The assessment begins with Nmap and NFS enumeration. The NFS export contains the first flag and an Excel file listing potential users. The report uses `namemash.py` to generate username combinations and Kerbrute to validate them. Kerberos enumeration identifies an AS-REP roastable account; Hashcat recovers a password, which is then used to obtain additional Kerberoast material and another credential.

The report continues with SMB enumeration. RID/SID brute forcing identifies additional accounts, and the `xyan1d3` account is used to inspect SMB shares. A broader share review identifies `sbradley` with a “password must change” status; after changing the password, the `trash` share is readable. A password-protected ZIP archive is recovered and cracked with `fcrackzip`. It contains `system.hive` and `ntds.dit`, which are processed with Impacket `secretsdump` to extract domain hashes. The report validates recovered hashes and uses Evil-WinRM with available credentials to access user contexts and retrieve XML secrets.

For the final privilege-escalation stage, the report identifies `SeBackupPrivilege` and `SeRestorePrivilege` on the `xyan1d3` account. These rights can permit backup and restore operations against protected system files. The report uses this access to obtain registry data, extract SAM/credential material, and recover the root flag from a root XML artifact. It also retrieves Tyson's flag from the `twilliams` folder and investigates a PNG image in a `Top Secret` directory. The image contains a Vim-related riddle whose answer is `:wq`.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, usernames, passwords, hashes, archive contents, and flags are lab-specific. Recovered credentials and flag values are not repeated in the README text; original evidence screenshots may still show lab-specific information.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | VulNet: RazorBlack |
| Difficulty | Hard (multi-stage Windows / Active Directory assessment) |
| Operating System | Windows domain environment (confirm exact edition/build from the Nmap and host evidence) |
| Primary Services | NFS, SMB, RPC, Kerberos, LDAP, WinRM |
| Initial Enumeration | Nmap and NFS |
| Initial Data Source | NFS export containing a flag and user spreadsheet |
| User Enumeration | `namemash.py` and Kerbrute |
| Kerberos Attacks | AS-REP roasting and Kerberoasting |
| SMB Enumeration | Share access and RID/SID enumeration |
| Archive Attack | Password-protected ZIP cracking with `fcrackzip` |
| Credential Extraction | Impacket `secretsdump` using `system.hive` and `ntds.dit` |
| Remote Access | Evil-WinRM |
| Privilege Escalation | `SeBackupPrivilege` and `SeRestorePrivilege` |
| Registry / Credential Sources | SAM and SYSTEM registry hives |
| Additional Flags | Tyson's flag and root flag |
| Hidden Challenge | PNG image containing a Vim `:wq` riddle |

## Scope

The assessment covers exposed network services, NFS export discovery and retrieval, user-list construction, Kerberos account enumeration, AS-REP and service-ticket hash auditing, SMB share and RID/SID enumeration, password changes permitted by the lab, protected ZIP archive recovery, offline extraction of Active Directory hashes, remote PowerShell access, Windows backup and restore privileges, registry hive extraction, and recovery of the root and additional challenge flags.

## Objectives

- Enumerate exposed TCP ports and identify available services.
- Enumerate NFS exports and retrieve accessible files.
- Recover the first flag and inspect the supplied user spreadsheet.
- Generate likely usernames with `namemash.py`.
- Validate usernames with Kerbrute.
- Identify and audit an AS-REP roastable account.
- Perform Kerberoasting and audit the resulting service-ticket hash.
- Enumerate SMB users and shares, including RID/SID brute forcing.
- Access the SMB share as `xyan1d3`.
- Identify the `sbradley` password-change condition and inspect the `trash` share.
- Crack the protected ZIP archive with `fcrackzip`.
- Extract hashes from `system.hive` and `ntds.dit` using `secretsdump`.
- Validate recovered credentials and establish Evil-WinRM sessions.
- Retrieve XML secrets from the accessible user contexts.
- Identify and abuse the backup/restore privileges documented for `xyan1d3`.
- Extract the required registry data and recover the root flag.
- Retrieve Tyson's flag and solve the Vim riddle in the hidden PNG.

## Skills & Tools

`Nmap` · `NFS` · `showmount` · `mount` · `SMB Enumeration` · `smbclient` · `CrackMapExec / NetExec` · `RID/SID Enumeration` · `namemash.py` · `Kerbrute` · `Kerberos` · `AS-REP Roasting` · `Kerberoasting` · `Hashcat` · `fcrackzip` · `Impacket` · `secretsdump.py` · `Evil-WinRM` · `PowerShell` · `SeBackupPrivilege` · `SeRestorePrivilege` · `SAM` · `SYSTEM` · `NTDS.dit`

## Attack Path

```text
Nmap reconnaissance
        |
        v
NFS export enumeration
        |
        v
Retrieve first flag and user spreadsheet
        |
        v
Generate username combinations with namemash.py
        |
        v
Validate usernames with Kerbrute
        |
        v
AS-REP roasting and Hashcat password audit
        |
        v
Kerberoasting and recover another credential
        |
        v
SMB / RID-SID enumeration
        |
        v
Access SMB as xyan1d3
        |
        v
Enumerate shares for all discovered users
        |
        v
sbradley password-change condition
        |
        v
Read trash share and download protected ZIP
        |
        v
Crack ZIP with fcrackzip
        |
        v
Extract system.hive and ntds.dit
        |
        v
Impacket secretsdump
        |
        v
Validate recovered hashes / credentials
        |
        v
Evil-WinRM access and XML secret retrieval
        |
        v
Identify SeBackupPrivilege + SeRestorePrivilege
        |
        v
Registry hive / SAM extraction
        |
        v
Recover root flag
        |
        +----> Retrieve Tyson's flag
        |
        +----> Inspect Top Secret PNG and solve :wq riddle
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -sC -sV -p- <TARGET_IP>
```

Review the discovered services and identify the Windows file-sharing and authentication surfaces. The report begins with Nmap output before moving to NFS enumeration.

Use the actual scan output to confirm port numbers and service versions for the target instance.

![RazorBlack walkthrough evidence 01](assets/razorblack-stage-01.png)

## NFS Enumeration

### 2. Enumerate NFS Exports

Check which NFS exports are available:

```bash
showmount -e <TARGET_IP>
```

Mount the relevant export locally, using the export path identified by the command:

```bash
sudo mkdir -p /mnt/razorblack
sudo mount -t nfs <TARGET_IP>:<EXPORT_PATH> /mnt/razorblack
```

Inspect the mounted files:

```bash
find /mnt/razorblack -type f -ls
```

The report identifies accessible NFS content and retrieves the first flag.

![RazorBlack walkthrough evidence 02](assets/razorblack-stage-02.png)

### 3. Inspect the NFS Files and Retrieve the First Flag

The report finds a flag in the exported data and an Excel spreadsheet containing a list of potential users. The spreadsheet becomes the input for the account-enumeration stage.

Keep the original spreadsheet and flag evidence in the lab notes. Do not publish recovered flag values or credentials.

![RazorBlack walkthrough evidence 03](assets/razorblack-stage-03.png)

![RazorBlack walkthrough evidence 04](assets/razorblack-stage-04.png)

## User Enumeration and Kerberos

### 4. Generate Username Combinations

The report uses `namemash.py` to generate likely username combinations from the names in the spreadsheet.

The generated list can then be supplied to Kerbrute. Keep the username-generation input and resulting candidate list scoped to the lab.

![RazorBlack walkthrough evidence 05](assets/razorblack-stage-05.png)

### 5. Validate Usernames with Kerbrute

Use Kerbrute to enumerate valid domain usernames:

```bash
kerbrute userenum --dc <DOMAIN_CONTROLLER_IP> \
  -d <DOMAIN> <USER_LIST>
```

The report uses the resulting valid account list for the Kerberos attack stages.

![RazorBlack walkthrough evidence 06](assets/razorblack-stage-06.png)

### 6. AS-REP Roasting

The report checks discovered users for accounts that do not require Kerberos pre-authentication. Such accounts may return AS-REP material that can be audited offline.

A typical Impacket command is:

```bash
impacket-GetNPUsers <DOMAIN>/ \
  -usersfile <VALID_USER_LIST> \
  -dc-ip <DOMAIN_CONTROLLER_IP> \
  -format hashcat
```

The report obtains AS-REP hash material and proceeds to password auditing.

![RazorBlack walkthrough evidence 07](assets/razorblack-stage-07.png)

### 7. Audit the AS-REP Hash

The report uses Hashcat to audit the captured AS-REP hash. For common `$krb5asrep$23$` hashes, Hashcat mode `18200` is used:

```bash
hashcat -m 18200 <ASREP_HASH_FILE> <WORDLIST_PATH>
```

The report recovers the password `roastpotatoes`. Treat this as a lab credential only; do not reuse it or publish it as an active secret.

![RazorBlack walkthrough evidence 08](assets/razorblack-stage-08.png)

### 8. Kerberoasting

Using the recovered credentials, the report requests service-ticket material for accounts with registered service principal names (SPNs).

A common Impacket command is:

```bash
impacket-GetUserSPNs <DOMAIN>/<USERNAME>:'<PASSWORD>' \
  -dc-ip <DOMAIN_CONTROLLER_IP> -request
```

The report obtains another user's service-ticket hash and performs an offline password audit.

![RazorBlack walkthrough evidence 09](assets/razorblack-stage-09.png)

### 9. Audit the Kerberoast Hash

The report cracks the retrieved service-ticket hash and obtains another password. The correct Hashcat mode depends on the ticket encryption type and hash format; verify the prefix before selecting a mode.

The screenshots preserve the report's hash output and cracking workflow. Avoid placing recovered passwords or full hashes in a public README.

![RazorBlack walkthrough evidence 10](assets/razorblack-stage-10.png)

![RazorBlack walkthrough evidence 11](assets/razorblack-stage-11.png)

## SMB Enumeration

### 10. RID/SID Enumeration

The report checks the permissions available to a discovered user and identifies read access to `IPC$`. This allows further account enumeration using RID/SID techniques.

The report uses CrackMapExec to enumerate domain accounts and identify additional users.

A typical NetExec/CrackMapExec command structure is:

```bash
nxc smb <TARGET_IP> -u '<USERNAME>' -p '<PASSWORD>' \
  --rid-brute
```

Use the command syntax supported by the installed version. The report discovers additional usernames, although this stage does not immediately provide a more privileged account.

![RazorBlack walkthrough evidence 12](assets/razorblack-stage-12.png)

![RazorBlack walkthrough evidence 13](assets/razorblack-stage-13.png)

### 11. Enumerate SMB Shares as xyan1d3

The report authenticates to SMB as `xyan1d3` and inspects accessible shares.

A typical share-listing command is:

```bash
smbclient -L //<TARGET_IP>/ -U 'xyan1d3'
```

The report downloads two files from the accessible SMB location for inspection. These files do not immediately provide a clear route forward, so the assessment expands to a broader review of share permissions across the discovered users.

![RazorBlack walkthrough evidence 14](assets/razorblack-stage-14.png)

![RazorBlack walkthrough evidence 15](assets/razorblack-stage-15.png)

### 12. Review SMB Access Across Discovered Users

The report checks which shares are accessible to the enumerated accounts. This identifies `sbradley` with a password-change-required status.

The report changes the account password as permitted by the lab workflow, then lists the shares available to `sbradley`. The `trash` share is readable.

The key finding is that a user-specific share permission exposes additional files not available to the earlier account.

![RazorBlack walkthrough evidence 16](assets/razorblack-stage-16.png)

![RazorBlack walkthrough evidence 17](assets/razorblack-stage-17.png)

### 13. Download the Contents of the trash Share

The report downloads the accessible items from the `trash` share and identifies a password-protected ZIP archive.

Use SMB client commands to inspect and retrieve the files:

```bash
smbclient //<TARGET_IP>/trash -U 'sbradley'
```

Then, from the SMB prompt:

```text
ls
get <ARCHIVE_NAME>
```

The screenshots show the share contents and the retrieved files.

![RazorBlack walkthrough evidence 18](assets/razorblack-stage-18.png)

![RazorBlack walkthrough evidence 19](assets/razorblack-stage-19.png)

## Offline Archive and Credential Recovery

### 14. Crack the Password-Protected ZIP Archive

The report uses `fcrackzip` with `rockyou.txt` to audit the archive password:

```bash
fcrackzip -u -D -p <WORDLIST_PATH> <ARCHIVE_NAME>
```

The recovered password is used to extract the archive. The archive contains two important files:

- `system.hive`
- `ntds.dit`

These files contain Windows registry and Active Directory database material that can be processed offline.

![RazorBlack walkthrough evidence 20](assets/razorblack-stage-20.png)

### 15. Extract the Archive Contents

Extract the ZIP archive using the recovered lab password:

```bash
unzip <ARCHIVE_NAME>
```

The report confirms that `system.hive` and `ntds.dit` are available for offline credential extraction.

![RazorBlack walkthrough evidence 21](assets/razorblack-stage-21.png)

![RazorBlack walkthrough evidence 22](assets/razorblack-stage-22.png)

### 16. Extract Domain Hashes with secretsdump

The report uses Impacket `secretsdump` with the SYSTEM hive and NTDS database:

```bash
impacket-secretsdump -system system.hive \
  -ntds ntds.dit LOCAL
```

This extracts account hash material from the offline Active Directory database. The report then formats the results for subsequent account validation.

![RazorBlack walkthrough evidence 23](assets/razorblack-stage-23.png)

![RazorBlack walkthrough evidence 24](assets/razorblack-stage-24.png)

### 17. Validate Recovered Hashes

The report uses the extracted hashes to check which domain accounts accept the recovered credentials. The evidence includes the `lvetrova` account and its recovered NTLM hash.

A typical validation command is:

```bash
nxc smb <TARGET_IP> -u '<USERNAME>' \
  -H '<NTLM_HASH>'
```

The original report records a successful credential validation for `lvetrova`. The hash is intentionally not reproduced in this README.

![RazorBlack walkthrough evidence 25](assets/razorblack-stage-25.png)

![RazorBlack walkthrough evidence 26](assets/razorblack-stage-26.png)

## Remote Access and Secret Retrieval

### 18. Establish Evil-WinRM Sessions

With the recovered credentials and hashes, the report establishes remote PowerShell sessions using Evil-WinRM.

Example password-based connection:

```bash
evil-winrm -i <TARGET_IP> -u '<USERNAME>' -p '<PASSWORD>'
```

Where supported and authorized, Evil-WinRM can also authenticate using an NTLM hash:

```bash
evil-winrm -i <TARGET_IP> -u '<USERNAME>' -H '<NTLM_HASH>'
```

The report demonstrates access using the `xyan1d3` and `lvetrova` accounts and investigates XML secret files in the accessible user contexts.

![RazorBlack walkthrough evidence 27](assets/razorblack-stage-27.png)

![RazorBlack walkthrough evidence 28](assets/razorblack-stage-28.png)

![RazorBlack walkthrough evidence 29](assets/razorblack-stage-29.png)

### 19. Inspect XML Secret Files

The report retrieves XML files from the accessible user profiles. PowerShell's `Import-Clixml` is attempted to interpret the content, but the relevant `root.xml` data does not decode as expected through that method.

The report therefore inspects the underlying string representation and identifies that the value is a hexadecimal-encoded string. This observation leads to the final decoding step.

![RazorBlack walkthrough evidence 30](assets/razorblack-stage-30.png)

![RazorBlack walkthrough evidence 31](assets/razorblack-stage-31.png)

## Privilege Escalation and Root Flag

### 20. Identify Backup and Restore Privileges

The report identifies that the `xyan1d3` account has:

- `SeBackupPrivilege`
- `SeRestorePrivilege`

These Windows privileges are intended for backup and restore operations. In a security assessment, they are important because they may permit access to protected files and registry data that ordinary file permissions would otherwise restrict.

The report uses the available privileges to obtain registry material for credential extraction.

![RazorBlack walkthrough evidence 32](assets/razorblack-stage-32.png)

### 21. Obtain Registry Hive Data

The report uses the backup/restore rights to retrieve registry data, including the SAM and SYSTEM hives. These files are then downloaded for offline analysis.

The screenshots show the registry backup workflow and the resulting hive files.

![RazorBlack walkthrough evidence 33](assets/razorblack-stage-33.png)

![RazorBlack walkthrough evidence 34](assets/razorblack-stage-34.png)

### 22. Extract Local Account Hashes

The report processes the retrieved registry hives to extract local account credential material.

A typical Impacket command for offline SAM extraction is:

```bash
impacket-secretsdump -sam SAM -system SYSTEM LOCAL
```

The report then reviews the resulting hashes and uses the available account material to continue the root-flag recovery process.

![RazorBlack walkthrough evidence 35](assets/razorblack-stage-35.png)

![RazorBlack walkthrough evidence 36](assets/razorblack-stage-36.png)

### 23. Decode the Root XML Value

The report obtains `root.xml`, but `Import-Clixml` does not produce the expected result. A hash/string-identification step reveals that the value is a hexadecimal-encoded string rather than a conventional password hash.

The report decodes the hexadecimal data and recovers the root flag. The flag value is intentionally omitted from the README body.

![RazorBlack walkthrough evidence 37](assets/razorblack-stage-37.png)

![RazorBlack walkthrough evidence 38](assets/razorblack-stage-38.png)

![RazorBlack walkthrough evidence 39](assets/razorblack-stage-39.png)

![RazorBlack walkthrough evidence 40](assets/razorblack-stage-40.png)

## Additional Flags and Hidden Challenge

### 24. Retrieve Tyson's Flag

The report identifies a file under the `twilliams` directory that contains Tyson's flag. It reads the file and records the flag as an additional objective.

The flag value is not repeated in the README text.

![RazorBlack walkthrough evidence 41](assets/razorblack-stage-41.png)

![RazorBlack walkthrough evidence 42](assets/razorblack-stage-42.png)

### 25. Investigate the Top Secret Directory

The report discovers a `Top Secret` directory under Program Files containing a PNG image. The image is transferred to an SMB share accessible to `xyan1d3`, then downloaded to the attacking machine for inspection.

The image contains a riddle referring to the command used to exit Vim while saving changes.

![RazorBlack walkthrough evidence 43](assets/razorblack-stage-43.png)

![RazorBlack walkthrough evidence 44](assets/razorblack-stage-44.png)

![RazorBlack walkthrough evidence 45](assets/razorblack-stage-45.png)

### 26. Solve the Vim Riddle

The answer to the riddle is:

```vim
:wq
```

In Vim, `:wq` writes (saves) the file and quits the editor. The final image in the report shows the riddle artwork.

![RazorBlack walkthrough evidence 46](assets/razorblack-stage-46.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Sensitive information exposed through NFS | High | Provides flags and user information to an unauthorised reader |
| User enumeration possible through Kerberos | Medium | Helps identify valid domain accounts |
| AS-REP roastable account | High | Exposes Kerberos material for offline password auditing |
| Kerberoastable service account | High | Exposes service-ticket material for offline password auditing |
| SMB share access reveals additional files | Medium | Expands the available attack surface |
| Password-protected ZIP contains `system.hive` and `ntds.dit` | Critical | Enables offline extraction of domain credential material once the archive is cracked |
| Recoverable domain hashes | Critical | May enable authentication and lateral movement |
| `SeBackupPrivilege` and `SeRestorePrivilege` assigned to a user | Critical | Can permit access to protected system files and registry data |
| Root XML contains recoverable hex-encoded flag data | Informational | Allows recovery of the final challenge flag |

## Remediation Recommendations

- Restrict NFS exports to explicitly authorised hosts and users.
- Avoid exposing sensitive spreadsheets, credentials, and flags through shared exports.
- Enforce least-privilege access on SMB shares and review share plus NTFS permissions.
- Disable unnecessary anonymous or broad share access.
- Remove Kerberos pre-authentication exceptions unless explicitly required.
- Use long, unique passwords and monitor for AS-REP roasting and Kerberoasting activity.
- Review service principal names and avoid weak service-account passwords.
- Rotate any credentials exposed in files, archives, or source material.
- Protect backups and NTDS database files with strict access controls and encryption.
- Do not store SYSTEM hives, NTDS backups, or credential material in user-readable shares.
- Restrict `SeBackupPrivilege` and `SeRestorePrivilege` to trusted backup administrators and dedicated service accounts.
- Monitor backup/restore operations and unusual access to SAM, SYSTEM, and NTDS data.
- Protect XML and other configuration files containing secrets; use a proper secrets-management system.
- Audit remote management access and restrict WinRM to approved administrative hosts.
- Investigate credential exposure and rotate affected accounts after a suspected compromise.

## References

- [TryHackMe — VulNet: RazorBlack](https://tryhackme.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Impacket](https://github.com/fortra/impacket)
- [Responder](https://github.com/lgandx/Responder)
- [Kerbrute](https://github.com/ropnop/kerbrute)
- [Hashcat](https://hashcat.net/hashcat/)
- [CrackMapExec / NetExec](https://github.com/Pennyw0rth/NetExec)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [fcrackzip](https://github.com/hyc/fcrackzip)
- [Microsoft — Windows Backup and Restore](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/)
- [Microsoft — Windows Privileges](https://learn.microsoft.com/en-us/windows/win32/secauthz/privileges)

---

*All 46 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow the original DOCX order: Nmap output; NFS enumeration; first flag / NFS file evidence; user spreadsheet; username generation; Kerbrute enumeration; AS-REP enumeration; AS-REP cracking; Kerberoasting; service-ticket evidence; Kerberoast password recovery; RID/SID enumeration; discovered users; SMB mapping as xyan1d3; downloaded SMB files; all-user share review; sbradley password-change status and share listing; trash-share enumeration; archive download; ZIP cracking; archive extraction; hive and NTDS files; secretsdump processing; formatted hash data; hash validation; lvetrova credential evidence; Evil-WinRM access; xyan1d3 session; lvetrova session; XML secret inspection; root XML handling; privilege evidence; registry hive backup; downloaded registry files; local hash extraction; extracted hash output; XML/hash identification; hexadecimal data; decoded root flag evidence; final root-related output; Tyson's flag file; Tyson flag evidence; Top Secret image discovery; SMB transfer; image download; and the Vim riddle image. Commands use placeholders for target addresses and credentials. Verify exact ports, usernames, archive names, and privilege assignments against the lab before reproducing the workflow.*
