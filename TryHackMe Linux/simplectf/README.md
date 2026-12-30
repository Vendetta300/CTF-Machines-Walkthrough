# SimpleCTF — TryHackMe Walkthrough

A walkthrough of the **SimpleCTF** room on TryHackMe, covering network reconnaissance, anonymous FTP access, web content discovery, and exploitation of a SQL injection vulnerability in **CMS Made Simple 2.2.8**. Anonymous FTP access reveals a text file indicating that a user's password is weak. Web enumeration identifies the CMS installation, and the public exploit for the affected version is adapted to run under Python 3. The exploit returns a username, email address, and salted MD5 password hash. After the attempted Hashcat recovery does not succeed, Hydra is used to test SSH credentials and obtain access as `mitch`.

After retrieving the user flag, local enumeration reveals that `mitch` can execute `/usr/bin/vim` as root without a password. The Vim shell escape documented by GTFOBins is used to obtain a root shell and retrieve the root flag.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable TryHackMe lab only. Test only systems you own or have explicit permission to assess. Target addresses, usernames, passwords, hashes, and flags are lab-specific. Recovered secrets are intentionally omitted from this public write-up.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | SimpleCTF |
| Difficulty | Easy |
| Operating System | Ubuntu 16.04.6 LTS (shown in the SSH session) |
| Machine Type | Boot2Root |
| Primary Services | FTP (21), HTTP (80), SSH (2222) |
| Web Application | CMS Made Simple 2.2.8 |
| Initial Weakness | SQL injection in CMS Made Simple |
| Information Disclosure | Anonymous FTP |
| User Access | `mitch` |
| Privilege Escalation | Sudo permission to run Vim as root |
| Final Access | Root |

## Scope

The assessment covers the target's exposed FTP, HTTP, and SSH services; anonymous FTP enumeration; web directory discovery; CMS Made Simple version identification; exploitation of the SQL injection vulnerability documented as Exploit-DB 46635; password recovery attempts against the resulting salted MD5 hash; SSH authentication testing; and local privilege escalation through the root-authorized Vim binary.

## Objectives

- Enumerate exposed ports and identify service versions.
- Discover web paths using Gobuster.
- Connect to FTP anonymously and enumerate available files.
- Review the FTP-discovered text file for credential-related clues.
- Identify the CMS Made Simple 2.2.8 installation.
- Locate the relevant SQL injection exploit using SearchSploit.
- Adapt the exploit script for Python 3 compatibility.
- Extract the username, email address, salt, and password hash.
- Attempt password recovery with Hashcat mode 10.
- Use Hydra to test the discovered username against SSH on port `2222`.
- Authenticate as `mitch` and retrieve `user.txt`.
- Inspect sudo permissions and identify root-authorized Vim.
- Use Vim's shell escape to obtain root access.
- Retrieve `root.txt`.

## Skills & Tools

`Nmap` · `Gobuster` · `FTP` · `Anonymous FTP` · `SearchSploit` · `Exploit-DB` · `CMS Made Simple` · `SQL Injection` · `Python 3` · `Hashcat` · `MD5` · `Hydra` · `SSH` · `sudo` · `Vim` · `GTFOBins` · `Linux Privilege Escalation`

## Attack Path

```text
Nmap reconnaissance
        |
        v
FTP (21), HTTP (80), SSH (2222)
        |
        v
Anonymous FTP enumeration
        |
        v
Retrieve text file with weak-password clue
        |
        v
Gobuster discovers /simple/
        |
        v
Identify CMS Made Simple 2.2.8
        |
        v
SearchSploit / Exploit-DB 46635
        |
        v
Adapt exploit for Python 3
        |
        v
Extract username, email, salted MD5 hash
        |
        v
Attempt Hashcat mode 10
        |
        v
Hydra SSH password testing on port 2222
        |
        v
SSH access as mitch
        |
        +----> user.txt
        |
        v
sudo -l identifies root NOPASSWD Vim
        |
        v
Vim shell escape
        |
        v
Root shell
        |
        +----> root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service-version detection:

```bash
nmap -sC -sV -p- <TARGET_IP>
```

The report identifies three relevant services:

| Port | Service | Observation |
|---|---|---|
| 21 | FTP | Anonymous login is permitted |
| 80 | HTTP | Apache HTTP Server on Ubuntu |
| 2222 | SSH | OpenSSH service on a non-default port |

The FTP service is an initial information-disclosure opportunity, while the web service hosts the CMS application. SSH on port `2222` becomes relevant after credential discovery.

![SimpleCTF walkthrough evidence 01](assets/simplectf-stage-01.png)

### 2. Web Directory Enumeration

Enumerate the HTTP service with Gobuster:

```bash
gobuster dir -u http://<TARGET_IP>/ \
  -w <WORDLIST_PATH>
```

The report discovers the `/simple/` path, which hosts the CMS Made Simple application.

![SimpleCTF walkthrough evidence 02](assets/simplectf-stage-02.png)

### 3. FTP Enumeration — Anonymous Access

Connect to the FTP service and authenticate with the anonymous account:

```bash
ftp <TARGET_IP>
```

When prompted, use:

```text
Username: anonymous
Password: anonymous
```

Enumerate the available files and directories:

```text
ftp> ls
ftp> pwd
ftp> get <DISCOVERED_TEXT_FILE>
ftp> bye
```

The report confirms that anonymous FTP access is enabled and retrieves a text file. The file contains a message suggesting that a user's password is weak, providing a clue for the later credential-testing stage.

![SimpleCTF walkthrough evidence 03](assets/simplectf-stage-03.png)

The downloaded message reinforces the weak-password clue:

![SimpleCTF walkthrough evidence 04](assets/simplectf-stage-04.png)

### 4. Identify CMS Made Simple and Search for an Exploit

Browse to the discovered `/simple/` directory and identify the CMS version. The report identifies **CMS Made Simple 2.2.8**.

Search locally for known exploits:

```bash
searchsploit "CMS Made Simple 2.2.8"
```

The report identifies an SQL injection exploit, Exploit-DB **46635**.

Reference: [Exploit-DB 46635 — CMS Made Simple SQL Injection](https://www.exploit-db.com/exploits/46635).

![SimpleCTF walkthrough evidence 05](assets/simplectf-stage-05.png)

### 5. Adapt and Run the SQL Injection Exploit

The original exploit script did not run successfully in the report's environment. The script was modified for Python 3 compatibility, including the required syntax changes and removal of the unsupported `colored` parameter noted in the source report.

After adapting the script, run it against the discovered CMS path:

```bash
python3 46635.py -u "http://<TARGET_IP>/simple/" --crack -w <WORDLIST_PATH>
```

Use the exact options supported by the local copy of the exploit. The report's command targets the `/simple/` application and supplies a wordlist for the exploit's password-cracking stage.

![SimpleCTF walkthrough evidence 06](assets/simplectf-stage-06.png)

### 6. Extract the Username, Email, Salt, and Hash

The exploit output identifies the username `mitch`, an email address, and a salted MD5 password hash. The output also shows a salt value that is required to format the hash for offline password recovery.

The report records a Unicode decoding error in the adapted exploit's cracking routine. Although the extraction stage reveals the hash information, the script's built-in cracking step does not complete successfully.

![SimpleCTF walkthrough evidence 07](assets/simplectf-stage-07.png)

The extracted hash and salt are shown in the report. The actual hash is challenge-specific and is not repeated in this public README.

![SimpleCTF walkthrough evidence 08](assets/simplectf-stage-08.png)

### 7. Attempt Password Recovery with Hashcat

The report identifies Hashcat mode `10`, corresponding to `md5($pass.$salt)`, for the extracted hash format.

Check the relevant mode:

```bash
hashcat --help | grep -i "md5(\$pass.\$salt)"
```

The report then attempts the recovery using Hashcat:

```bash
hashcat -m 10 <HASH_FILE> <WORDLIST_PATH>
```

The attempt does not recover the password in the recorded run. This is why the walkthrough proceeds to test the discovered username against the SSH service.

![SimpleCTF walkthrough evidence 09](assets/simplectf-stage-09.png)

The Hashcat execution output is shown below:

![SimpleCTF walkthrough evidence 10](assets/simplectf-stage-10.png)

### 8. SSH Credential Testing with Hydra

The FTP message indicates that a user's password is weak, and the SQL injection exploit has identified the username `mitch`. The report uses Hydra to test the username against the SSH service on its non-standard port `2222`.

Example command structure:

```bash
hydra -l mitch -P <WORDLIST_PATH> ssh://<TARGET_IP>:2222
```

Use only the authorized lab target and an appropriate wordlist. The report records a successful credential discovery.

![SimpleCTF walkthrough evidence 11](assets/simplectf-stage-11.png)

### 9. SSH Access as `mitch` and Retrieve the User Flag

Connect to SSH using the discovered credentials:

```bash
ssh mitch@<TARGET_IP> -p 2222
```

Verify the account and inspect the home directory:

```bash
whoami
pwd
ls -la
cat user.txt
```

The report confirms an SSH session as `mitch` on Ubuntu 16.04.6 LTS and retrieves the user flag from the user's home directory. The flag value is intentionally omitted.

![SimpleCTF walkthrough evidence 12](assets/simplectf-stage-12.png)

### 10. Local Privilege Enumeration

After obtaining access as `mitch`, inspect the sudo policy:

```bash
sudo -l
```

The report shows that `mitch` can run `/usr/bin/vim` as root without supplying a password:

```text
(root) NOPASSWD: /usr/bin/vim
```

This is a significant privilege-escalation finding because Vim supports command execution and shell escapes.

The report also references LinPEAS as an alternative way to identify the sudo permission during local enumeration.

![SimpleCTF walkthrough evidence 13](assets/simplectf-stage-13.png)

### 11. Privilege Escalation — Sudo Vim

Check the Vim entry on GTFOBins. Its sudo technique uses Vim's command mode to execute a shell.

Reference: [GTFOBins — Vim](https://gtfobins.github.io/gtfobins/vim/).

Run Vim with sudo and invoke a shell from its command prompt:

```bash
sudo vim -c ':!/bin/sh'
```

Verify the resulting identity:

```bash
whoami
id
```

The report confirms that the shell runs as `root`.

![SimpleCTF walkthrough evidence 14](assets/simplectf-stage-14.png)

### 12. Retrieve the Root Flag

Once root access is confirmed, navigate to the root home directory and read the final flag:

```bash
cd /root
ls -la
cat root.txt
```

The final screenshot shows the root shell and the contents of `root.txt`. The flag value is not reproduced in this public write-up.

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Anonymous FTP access enabled | Medium | Exposes files and information that may assist further attacks |
| Weak-password clue disclosed through FTP | Medium | Provides context for targeted password testing |
| CMS Made Simple 2.2.8 vulnerable to SQL injection | High | Exposes application account information and password hashes |
| Salted MD5 password hash exposed | High | Enables offline password-guessing attempts |
| Weak SSH credentials for `mitch` | High | Allows authenticated access to the target |
| `mitch` can run Vim as root without a password | Critical | Vim shell escape provides root command execution |

## Remediation Recommendations

- Disable anonymous FTP access unless it is explicitly required.
- Restrict FTP directory access and avoid exposing internal notes or credential-related information.
- Upgrade CMS Made Simple to a supported, patched release.
- Apply vendor security updates and validate third-party exploit advisories during patch management.
- Use parameterized database queries and strict input handling to prevent SQL injection.
- Store passwords using modern password-hashing algorithms such as Argon2id or bcrypt, with unique salts and appropriate work factors; avoid MD5 for password storage.
- Enforce strong, unique passwords and rate-limit authentication attempts.
- Restrict SSH access to trusted sources and use key-based authentication where practical.
- Review sudo permissions and avoid granting unrestricted access to interactive editors such as Vim.
- Remove unnecessary `NOPASSWD` entries and apply least privilege to all sudo rules.
- Monitor authentication failures, unusual SSH activity, and execution of privileged interactive utilities.

## References

- [TryHackMe — Simple CTF](https://tryhackme.com/room/easyctf)
- [Exploit-DB 46635 — CMS Made Simple SQL Injection](https://www.exploit-db.com/exploits/46635)
- [SearchSploit / Exploit Database](https://www.exploit-db.com/searchsploit)
- [Hashcat](https://hashcat.net/hashcat/)
- [Hydra](https://github.com/vanhauser-thc/thc-hydra)
- [GTFOBins — Vim](https://gtfobins.github.io/gtfobins/vim/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster](https://github.com/OJ/gobuster)

---

*All 14 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow the original DOCX order: Nmap scan, Gobuster results, anonymous FTP enumeration, weak-password message, SearchSploit CMS Made Simple result, adapted exploit invocation, exploit output and decoding error, extracted hash and salt, Hashcat mode reference, Hashcat execution, Hydra SSH result, SSH login and user flag, sudo/LinPEAS Vim permission finding, and root shell/root flag. Commands are copyable; target addresses and wordlist paths use placeholders, and recovered credentials, hashes, and flags are omitted.*
