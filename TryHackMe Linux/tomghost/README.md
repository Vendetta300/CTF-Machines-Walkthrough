# Tomghost — TryHackMe Walkthrough

A walkthrough of the **Tomghost** room on TryHackMe, covering network reconnaissance, web enumeration, DNS and subdomain checks, exploitation of the Apache JServ Protocol (AJP) vulnerability known as **Ghostcat (CVE-2020-1938)**, and Linux privilege escalation through an overly permissive sudo rule for `zip`.

The target exposes an AJP service running with Apache Tomcat 9.0.30. The Ghostcat vulnerability allows an unauthenticated attacker to read files from the Tomcat server and, under specific conditions, disclose sensitive application configuration and credentials. The recovered SSH credentials provide initial access as `skyfuck`. During post-exploitation enumeration, encrypted `.asc` and `.pgp` files are discovered. John the Ripper is used to recover the PGP private-key passphrase, allowing the key to be imported and the encrypted credentials file to be decrypted. The recovered credentials provide access as `merlin`.

The `merlin` account is permitted to run `zip` with sudo. Using the documented GTFOBins `zip` technique, this permission can be abused to obtain root access.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable TryHackMe lab only. Test only systems you own or have explicit permission to assess. Target addresses, usernames, credentials, encrypted files, and flags are lab-specific. Recovered secrets and flag values are intentionally omitted from this public write-up.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Tomghost |
| Difficulty | Easy |
| Operating System | Ubuntu Linux |
| Machine Type | Boot2Root |
| Primary Services | SSH (22), AJP13 (8009), HTTP (8080) |
| Web Server | Apache Tomcat 9.0.30 (AJP service evidence) |
| Initial Vulnerability | Ghostcat — CVE-2020-1938 |
| Initial Access | Credentials disclosed through AJP file inclusion |
| Initial User | `skyfuck` |
| Credential Recovery | John the Ripper + GPG |
| Second User | `merlin` |
| Privilege Escalation | Sudo permission to run `zip` |
| Final Access | Root |

## Scope

The assessment covers the target's exposed SSH, AJP, and HTTP services; web content enumeration; DNS and subdomain reconnaissance; Ghostcat exploitation against the Tomcat AJP connector; credential recovery and SSH access; local discovery of encrypted PGP-related files; passphrase recovery and decryption; and privilege escalation through the `merlin` account's sudo permission for `zip`.

## Objectives

- Enumerate exposed ports and identify the running services.
- Enumerate the web server with Gobuster.
- Review the target's hostname mapping and perform DNS/subdomain enumeration.
- Identify the Apache Tomcat AJP service and version.
- Test the AJP connector for CVE-2020-1938 (Ghostcat).
- Retrieve sensitive Tomcat files and identify SSH credentials.
- Authenticate over SSH as `skyfuck`.
- Locate and transfer the encrypted `.asc` and `.pgp` files.
- Convert the encrypted private-key file into a John the Ripper-compatible hash.
- Recover the private-key passphrase and import the key.
- Decrypt the PGP credentials file and identify the `merlin` account credentials.
- Authenticate as `merlin` and inspect sudo permissions.
- Abuse the sudo-authorized `zip` binary using the GTFOBins technique.
- Obtain root access and retrieve the root flag.

## Skills & Tools

`Nmap` · `Gobuster` · `DNS Enumeration` · `Amass` · `Apache Tomcat` · `AJP13` · `Ghostcat` · `CVE-2020-1938` · `SSH` · `SCP` · `John the Ripper` · `GPG` · `PGP` · `sudo` · `zip` · `GTFOBins` · `Linux Privilege Escalation`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Gobuster web enumeration
        |
        v
Hostname mapping and Amass subdomain checks
        |
        v
Identify Tomcat AJP service on port 8009
        |
        v
Exploit Ghostcat (CVE-2020-1938)
        |
        v
Read sensitive Tomcat files / disclose credentials
        |
        v
SSH access as skyfuck
        |
        v
Discover encrypted .asc and .pgp files
        |
        v
Transfer files to attacking machine
        |
        v
John the Ripper recovers PGP key passphrase
        |
        v
Import private key and decrypt credentials.pgp
        |
        v
SSH/user access as merlin
        |
        v
sudo -l identifies NOPASSWD zip
        |
        v
GTFOBins zip technique
        |
        v
Root shell and root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service-version detection:

```bash
nmap -sC -sV -p- <TARGET_IP>
```

The report identifies the following key services:

| Port | Service | Observation |
|---|---|---|
| 22 | SSH | OpenSSH, used for authenticated access |
| 8009 | AJP13 | Apache JServ Protocol; Tomcat AJP connector |
| 8080 | HTTP | Apache Tomcat web interface |

The AJP service on port `8009` is the primary initial attack surface. The report identifies the Tomcat version as `9.0.30`, which is affected by the Ghostcat vulnerability.

![Tomghost walkthrough evidence 01](assets/tomghost-stage-01.png)

### 2. Web Directory Enumeration

Enumerate the Tomcat web service with Gobuster:

```bash
gobuster dir -u http://<TARGET_IP>:8080/ \
  -w <WORDLIST_PATH>
```

The supplied report does not identify a useful directory through this scan. This is still useful reconnaissance: the absence of an obvious web path does not rule out vulnerabilities in another exposed service, such as AJP.

![Tomghost walkthrough evidence 02](assets/tomghost-stage-02.png)

### 3. Configure the Target Hostname

The report adds the target hostname to the attacker's local `/etc/hosts` file so that subsequent DNS and subdomain checks can be performed against the lab target.

Edit the file:

```bash
sudo nano /etc/hosts
```

Add the target's current lab address and hostname:

```text
<TARGET_IP> tomghost.thm
```

Use the IP address assigned to the current lab session; do not reuse an address from the screenshot.

![Tomghost walkthrough evidence 03](assets/tomghost-stage-03.png)

### 4. DNS and Subdomain Enumeration

Use Amass to check for subdomains associated with the target hostname:

```bash
amass enum -d tomghost.thm
```

The report records that no subdomains were discovered. This reconnaissance step does not produce an additional attack surface, so testing proceeds against the exposed AJP connector.

![Tomghost walkthrough evidence 04](assets/tomghost-stage-04.png)

### 5. Initial Access — Exploit Ghostcat (CVE-2020-1938)

The Nmap output identifies an AJP13 service on port `8009` and the Tomcat version `9.0.30`. The report tests the service for **CVE-2020-1938**, commonly known as Ghostcat.

Ghostcat is an AJP file-inclusion and information-disclosure vulnerability. AJP requests can be abused to access files within the web application's context, including sensitive configuration files. Depending on application configuration and file contents, this may disclose credentials that can be reused for SSH access.

The report uses the following public proof-of-concept:

[Hancheng-Lei — CVE-2020-1938 Ghostcat PoC](https://github.com/Hancheng-Lei/Hacking-Vulnerability-CVE-2020-1938-Ghostcat/blob/main/CVE-2020-1938.py)

Review the script's usage and target options before running it against the authorized lab machine. The report's output shows the recovered Tomcat-related information and credentials.

![Tomghost walkthrough evidence 05](assets/tomghost-stage-05.png)

### 6. SSH Access as `skyfuck`

Use the credentials recovered through the Ghostcat investigation to connect to the target over SSH:

```bash
ssh skyfuck@<TARGET_IP>
```

After authentication, verify the current account and inspect the home directory:

```bash
whoami
pwd
ls -la
```

The report confirms access as `skyfuck` and shows the user flag in the user's home directory.

![Tomghost walkthrough evidence 06](assets/tomghost-stage-06.png)

### 7. Locate and Transfer the Encrypted Files

During local enumeration, the report discovers two encrypted files: an ASCII-armored private-key file (`.asc`) and a PGP-encrypted credentials file (`.pgp`).

Transfer the files from the target to the attacking machine using SCP:

```bash
scp skyfuck@<TARGET_IP>:/home/skyfuck/<FILE>.asc .
scp skyfuck@<TARGET_IP>:/home/skyfuck/<FILE>.pgp .
```

Use the exact file paths identified during enumeration. Keep the encrypted files private and do not commit them to the public repository.

![Tomghost walkthrough evidence 07](assets/tomghost-stage-07.png)

### 8. Convert the PGP Private Key for John the Ripper

The report uses `gpg2john` to extract a password-cracking hash from the encrypted private-key file:

```bash
gpg2john <PRIVATE_KEY_FILE>.asc > gpg.hash
```

Then use John the Ripper with a suitable wordlist:

```bash
john --wordlist=<WORDLIST_PATH> gpg.hash
```

Display the recovered result:

```bash
john --show gpg.hash
```

The recovered passphrase is required to import and use the private key. It is intentionally omitted from this public walkthrough.

![Tomghost walkthrough evidence 08](assets/tomghost-stage-08.png)

### 9. Import the Private Key

Import the recovered private key into the local GPG keyring:

```bash
gpg --import <PRIVATE_KEY_FILE>.asc
```

When prompted, provide the passphrase recovered in the previous stage. Confirm that the key has been imported successfully.

![Tomghost walkthrough evidence 09](assets/tomghost-stage-09.png)

### 10. Decrypt the PGP Credentials File

Use GPG to decrypt the credentials file:

```bash
gpg --decrypt <CREDENTIALS_FILE>.pgp
```

The report shows that the file contains credentials for the `merlin` account. These credentials are used to move from the initial `skyfuck` account to the account with the sudo permission required for the final stage.

Do not include the recovered password or decrypted credential contents in the public repository.

![Tomghost walkthrough evidence 10](assets/tomghost-stage-10.png)

### 11. Switch to `merlin` and Inspect Sudo Permissions

Authenticate as `merlin` using the recovered credentials:

```bash
su - merlin
```

Then inspect the sudo policy:

```bash
sudo -l
```

The report identifies permission to execute `zip` as root without a password. This is the privilege-escalation opportunity used in the final stage.

![Tomghost walkthrough evidence 11](assets/tomghost-stage-11.png)

### 12. Privilege Escalation — Sudo `zip`

The report follows the GTFOBins technique for `zip`. A binary that can execute arbitrary commands through its options or interactive behavior can become a privilege-escalation path when it is allowed to run as root through sudo.

Reference: [GTFOBins — zip](https://gtfobins.github.io/gtfobins/zip/).

Use the GTFOBins sudo technique with the exact command syntax supported by the installed `zip` version and the sudo rule discovered on the target. The report's final screenshot documents the successful root escalation.

![Tomghost walkthrough evidence 12](assets/tomghost-stage-12.png)

### 13. Verify Root Access and Retrieve the Root Flag

After obtaining the privileged shell, verify the effective identity:

```bash
whoami
id
```

Then retrieve the root flag:

```bash
cat /root/root.txt
```

The final screenshot confirms root access and shows the root flag retrieval. The flag value is intentionally not reproduced in this public write-up.

![Tomghost walkthrough evidence 13](assets/tomghost-stage-13.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Tomcat AJP connector exposed on port 8009 | Medium | Exposes an additional protocol surface that may not be intended for external access |
| Tomcat 9.0.30 affected by Ghostcat (CVE-2020-1938) | Critical | May allow unauthenticated access to sensitive files and disclosure of application credentials |
| SSH credentials disclosed through the vulnerable AJP service | High | Enables authenticated access to the target as `skyfuck` |
| Encrypted PGP private key and credentials file stored on the host | Medium | Provides material for offline passphrase recovery and subsequent credential disclosure |
| PGP key passphrase recoverable through offline cracking | High | Enables use of the private key and decryption of the credentials file |
| `merlin` can run `zip` as root through sudo | Critical | Allows abuse of the privileged binary to obtain root command execution |

## Remediation Recommendations

- Upgrade Apache Tomcat to a release that includes the Ghostcat security fix.
- Disable the AJP connector if it is not required.
- If AJP is necessary, bind it to a trusted local interface and restrict access with network controls.
- Avoid exposing AJP directly to untrusted networks.
- Review Tomcat configuration and application files for credentials or other sensitive data.
- Rotate any credentials disclosed through file inclusion and avoid reusing passwords between services.
- Store private keys securely and protect them with strong, unique passphrases.
- Use modern password-based key protection and monitor repeated offline or online authentication attempts.
- Protect encrypted credential backups and avoid storing the decryption key and encrypted data together.
- Review sudo rules and avoid granting unrestricted access to powerful utilities such as `zip`.
- Apply least privilege and remove unnecessary `NOPASSWD` permissions.
- Monitor privileged command execution and changes to sensitive files.

## References

- [TryHackMe — Tomghost](https://tryhackme.com/room/tomghost)
- [CVE-2020-1938 — NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-1938)
- [Ghostcat Proof of Concept](https://github.com/Hancheng-Lei/Hacking-Vulnerability-CVE-2020-1938-Ghostcat)
- [Apache Tomcat Security](https://tomcat.apache.org/security.html)
- [John the Ripper](https://www.openwall.com/john/)
- [GnuPG Documentation](https://www.gnupg.org/documentation/)
- [GTFOBins — zip](https://gtfobins.github.io/gtfobins/zip/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster](https://github.com/OJ/gobuster)

---

*All 13 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow the original DOCX order: Nmap scan, Gobuster results, `/etc/hosts` hostname mapping, Amass subdomain enumeration, Ghostcat PoC output and credential discovery, SSH access and user flag, encrypted file transfer, John the Ripper passphrase recovery, GPG key import, PGP credentials decryption, `merlin` sudo permissions, GTFOBins zip privilege escalation, and final root proof. Commands are copyable; target addresses and file paths use placeholders, and recovered credentials, passphrases, and flags are omitted.*
