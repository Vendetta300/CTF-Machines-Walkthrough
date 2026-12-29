# Cyborg — TryHackMe Walkthrough

A walkthrough of the **Cyborg** room on TryHackMe, covering network reconnaissance, web directory enumeration, manual discovery of an exposed backup archive, and analysis of a Borg Backup repository. The walkthrough follows the recovery of a protected archive, identification and cracking of a stored hash to obtain the Borg passphrase, extraction of user credentials, SSH access as `alex`, and privilege escalation through an improperly secured backup script.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, credentials, hashes, and recovered files are lab-specific and should not be reused elsewhere.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Cyborg |
| Difficulty | Easy |
| Operating System | Linux (exact distribution/version not confirmed in the report) |
| Machine Type | Boot2Root |
| Primary Services | SSH, HTTP |
| Main Vulnerabilities | Exposed backup archive, weakly protected Borg repository, recoverable credentials, writable privileged backup script |
| Initial Access | SSH as `alex` |
| Privilege Escalation | Sudo abuse of `backup.sh` |
| Final Access | Root |

## Scope

The assessment covers externally exposed services, web content and backup artefacts, password/hash analysis, Borg repository access, credential recovery, SSH authentication, and local privilege escalation. The documented attack path moves from unauthenticated enumeration to access as a regular user, then to root through an insecurely configured backup workflow.

## Objectives

- Enumerate the target's exposed ports and services.
- Discover web directories and manually inspect accessible content.
- Locate and download the exposed backup archive.
- Identify the backup format and inspect the Borg repository metadata.
- Identify and crack the stored hash to recover the repository passphrase.
- Decrypt or extract the backup and locate user credentials.
- Authenticate over SSH as `alex` and retrieve the user flag.
- Enumerate sudo permissions and inspect the privileged backup script.
- Exploit the script's insecure permissions or configuration to obtain root access.
- Retrieve the root flag.

## Skills & Tools

`Nmap` · `Gobuster` · `Linux Enumeration` · `Hashid` · `Hashcat` · `Borg Backup` · `SSH` · `sudo` · `Bash Scripting` · `Linux Privilege Escalation`

## Attack Path

```text
Network reconnaissance
        |
        v
Web directory enumeration
        |
        v
Manual discovery of backup archive
        |
        v
Inspect Borg repository and stored hash
        |
        v
Identify hash format and crack it
        |
        v
Recover Borg passphrase
        |
        v
Extract backup and recover alex credentials
        |
        v
SSH access as alex
        |
        v
Enumerate sudo permissions
        |
        v
Abuse privileged backup.sh workflow
        |
        v
Root access
```

## Walkthrough

### 1. Network Reconnaissance

Start with an Nmap scan to identify open ports and the services exposed by the target. Use the results to establish the initial attack surface and determine which services require further enumeration.

![Cyborg walkthrough evidence 01](assets/cyborg-step-01.png)

### 2. Web Enumeration with Gobuster

Enumerate the web server for common directories and files. Gobuster helps identify content that is not directly linked from the landing page and provides leads for manual inspection.

![Cyborg walkthrough evidence 02](assets/cyborg-step-02.png)

### 3. Manual Directory Inspection and Backup Discovery

Review the discovered web paths manually. The report identifies an `archive.tar` file available through the archive area. Download the archive for offline inspection.

![Cyborg walkthrough evidence 03](assets/cyborg-step-03.png)

![Cyborg walkthrough evidence 04](assets/cyborg-step-04.png)

### 4. Inspect the Archive and Identify the Hash

After extracting or inspecting the downloaded archive, review the included configuration and repository-related files. The report identifies a file under the `/etc` content that contains a password hash associated with the backup setup.

Use `hashid` to identify the likely hash type before selecting an appropriate cracking mode. Hash identification is a best-effort classification; verify the format against the source file and tool documentation before proceeding.

![Cyborg walkthrough evidence 05](assets/cyborg-step-05.png)

### 5. Crack the Hash and Recover the Borg Passphrase

The report uses Hashcat with mode `1600` for the identified hash type. Once the hash is successfully cracked, the recovered value is used as the passphrase for the Borg repository.

The presence of Borg-related repository files indicates that Borg Backup is used to protect the archive. Consult the Borg documentation for the correct repository inspection and extraction workflow rather than treating the archive as a conventional tar file.

![Cyborg walkthrough evidence 06](assets/cyborg-step-06.png)

![Cyborg walkthrough evidence 07](assets/cyborg-step-07.png)

### 6. Extract the Backup and Recover User Credentials

After accessing the Borg repository with the recovered passphrase, inspect its contents. The report identifies a file containing credentials for the `alex` account.

Treat recovered credentials as sensitive lab evidence and avoid publishing plaintext passwords in the repository.

![Cyborg walkthrough evidence 08](assets/cyborg-step-08.png)

### 7. SSH Initial Access and User Flag

Use the recovered `alex` credentials to authenticate to the target over SSH. Verify the current account and enumerate the user's accessible files.

The report then locates and reads `user.txt` to obtain the user flag.

![Cyborg walkthrough evidence 09](assets/cyborg-step-09.png)

![Cyborg walkthrough evidence 10](assets/cyborg-step-10.png)

### 8. Privilege Escalation — Backup Script

Enumerate the user's sudo permissions and inspect the permitted backup command. The report identifies a privileged `backup.sh` script in the sudo configuration.

Review the script's ownership and write permissions. The documented method changes the script's permissions and modifies its contents so that the privileged execution path can be abused. This is a serious configuration weakness: a user who can modify a script that is executed with elevated privileges can potentially execute arbitrary commands as root.

![Cyborg walkthrough evidence 11](assets/cyborg-step-11.png)

![Cyborg walkthrough evidence 12](assets/cyborg-step-12.png)

### 9. Root Access and Root Flag

Execute the modified backup workflow through the permitted sudo rule, then verify the effective identity. Once root access is confirmed, retrieve the root flag.

![Cyborg walkthrough evidence 13](assets/cyborg-step-13.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Backup archive exposed through the web application | Medium | Allows an unauthenticated user to retrieve backup data and configuration artefacts |
| Password hash stored in backup-related files | Medium | Enables offline password-guessing if the hash is weak or uses a fast hash function |
| Borg repository protected by a crackable passphrase | High | Allows recovery of backup contents, including user credentials |
| Privileged backup script is writable or insufficiently protected | Critical | Can permit command execution with root privileges through the sudo workflow |

## Remediation Recommendations

- Restrict access to backup archives and ensure they are not stored in publicly accessible web directories.
- Apply strict file permissions to backup configuration files and repository metadata.
- Use strong, unique passphrases for backup repositories and avoid storing reusable password hashes in accessible locations.
- Use a modern password-hashing scheme with appropriate work factors for password storage.
- Protect backup scripts with root ownership and permissions that prevent unprivileged modification.
- Avoid granting sudo access to scripts that users can edit or influence.
- Use absolute paths, controlled environments, and validated inputs in privileged scripts.
- Review sudoers rules regularly and follow the principle of least privilege.
- Monitor access to backup repositories and execution of privileged backup jobs.

## References

- [TryHackMe — Cyborg](https://tryhackme.com/room/cyborg)
- [Borg Backup Documentation](https://borgbackup.readthedocs.io/)
- [Hashcat Wiki — Example Hashes](https://hashcat.net/wiki/doku.php?id=example_hashes)
- [Hashid](https://github.com/psypanda/hashID)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [GTFOBins](https://gtfobins.github.io/)

---

*All screenshots are embedded directly in this README using standard Markdown image syntax. The evidence images are stored in the `assets/` directory and follow their order in the original DOCX.*
