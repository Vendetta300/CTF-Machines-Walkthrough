# LazyAdmin — TryHackMe Walkthrough

A walkthrough of the **LazyAdmin** room on TryHackMe, covering Linux network reconnaissance, enumeration of a **SweetRice CMS** installation, backup-file disclosure, credential discovery and cracking, authenticated CMS access, PHP reverse-shell upload through the Media Center, and Linux privilege escalation through a root-executed Perl backup script.

The target exposes SSH on port `22` and Apache HTTP on port `80`. Directory enumeration identifies the `/content/` path and reveals that the site is running SweetRice CMS. The report follows the backup-disclosure issue documented in Exploit-DB 40718 to retrieve backup material, including a MySQL database backup containing a password hash. After cracking the hash, the report uses the credentials to access the SweetRice administration dashboard at `/as/`. The Media Center upload feature is then used to place a PHP reverse shell and obtain an initial shell as `www-data`.

Post-exploitation enumeration identifies the `itguy` home directory, the user flag, and a `backup.pl` script that executes `/etc/copy.sh`. The report uses the available sudo permission to run the Perl backup script as root after changing the shell script it invokes. A second Netcat listener receives a root shell.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, credentials, callback addresses, and flags are lab-specific. The README avoids repeating recovered passwords and flag values in prose; however, original screenshots may visibly contain lab evidence, including sensitive values.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | LazyAdmin |
| Difficulty | Easy |
| Operating System | Ubuntu Linux (Ubuntu 18.04-era services indicated by the scan) |
| Machine Type | Linux Boot2Root |
| Primary Services | SSH (22), HTTP (80) |
| Web Server | Apache 2.4.18 (Ubuntu) |
| CMS | SweetRice |
| Initial Vulnerability | SweetRice backup-file disclosure |
| Exploit Reference | Exploit-DB 40718 |
| Additional CMS Reference | Exploit-DB 40716 |
| Initial Access | PHP reverse shell uploaded through Media Center |
| Initial User | `www-data` |
| User Account | `itguy` |
| Privilege Escalation | Root-executed Perl backup script invoking `/etc/copy.sh` |
| Final Access | `root` |

## Scope

The assessment covers the exposed SSH and HTTP services, web directory enumeration, SweetRice CMS identification, backup-file disclosure, database hash recovery and password auditing, authenticated CMS administration, PHP file upload through Media Center, reverse-shell access, local Linux enumeration, inspection of `backup.pl` and `/etc/copy.sh`, sudo permission review, and privilege escalation to root.

## Objectives

- Enumerate exposed TCP ports and identify service versions.
- Discover the `/content/` directory and identify SweetRice CMS.
- Review the SweetRice backup-disclosure vulnerability documented in Exploit-DB 40718.
- Retrieve and inspect the exposed backup material.
- Identify the database password hash and perform an authorized password audit.
- Locate the SweetRice administrative interface under `/as/`.
- Authenticate to the CMS using the recovered lab credentials.
- Upload a PHP reverse shell through the Media Center.
- Establish a Netcat callback and verify the initial `www-data` shell.
- Enumerate the target and locate the `itguy` user flag.
- Inspect `backup.pl` and the shell script it invokes.
- Use the permitted sudo execution path to obtain a root shell.
- Verify root access and retrieve the root flag.

## Skills & Tools

`Nmap` · `Gobuster` · `Apache` · `SweetRice CMS` · `Exploit-DB 40718` · `Exploit-DB 40716` · `MySQL` · `Database Backup Analysis` · `Password Hash Auditing` · `CrackStation` · `PHP` · `Netcat` · `Reverse Shell` · `Linux Enumeration` · `sudo` · `Perl` · `Bash`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Identify SSH (22) and Apache HTTP (80)
        |
        v
Gobuster discovers /content/
        |
        v
Identify SweetRice CMS
        |
        v
Exploit backup-file disclosure (Exploit-DB 40718)
        |
        v
Retrieve database backup and extract password hash
        |
        v
Audit/crack the recovered hash
        |
        v
Discover SweetRice admin path /as/
        |
        v
Authenticate to CMS dashboard
        |
        v
Upload PHP reverse shell through Media Center
        |
        v
Initial shell as www-data
        |
        v
Enumerate /home/itguy and locate user.txt
        |
        v
Inspect backup.pl and /etc/copy.sh
        |
        v
Run permitted Perl backup script with sudo
        |
        v
Receive second reverse shell
        |
        v
Verify root and retrieve root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with service and version detection:

```bash
nmap -sC -sV <TARGET_IP>
```

The report identifies two primary services:

| Port | Service | Observation |
|---|---|---|
| 22 | SSH | OpenSSH 7.2p2 Ubuntu |
| 80 | HTTP | Apache 2.4.18 (Ubuntu) |

The Apache web server is the primary initial attack surface. SSH may become useful if valid credentials are recovered, but the report begins with web enumeration.

![LazyAdmin walkthrough evidence 01](assets/lazyadmin-stage-01.png)

### 2. Web Directory Enumeration

Enumerate the web root using Gobuster:

```bash
gobuster dir -u http://<TARGET_IP>/ \
  -w <WORDLIST_PATH>
```

The report discovers `/content/` and `/server-status`. Browsing to `/content/` reveals a SweetRice CMS notice indicating that the site is still being built.

The CMS identification provides a direction for further research and version-specific enumeration.

![LazyAdmin walkthrough evidence 02](assets/lazyadmin-stage-02.png)

### 3. Identify SweetRice and Review Backup Disclosure

The report identifies the application as **SweetRice CMS** and references an issue that can expose backup files:

[Exploit-DB 40718 — SweetRice Backup Disclosure](https://www.exploit-db.com/exploits/40718)

The report uses the disclosure to locate backup material associated with the CMS. The exposed backup contains database information, including a stored password hash.

Treat backup disclosure as a serious information-exposure issue: database backups can contain user credentials, application configuration, and other sensitive information even when the main application appears to be inaccessible.

![LazyAdmin walkthrough evidence 03](assets/lazyadmin-stage-03.png)

### 4. Inspect the Database Backup and Identify the Hash

The report retrieves and inspects the backup material, then identifies a password hash in the MySQL database content.

The screenshot on page 2 shows the database backup evidence. The hash is not repeated in the README text because it is credential material from the lab.

Database backups should never be stored in publicly accessible web directories. They should be moved outside the document root and protected with restrictive filesystem and access-control permissions.

![LazyAdmin walkthrough evidence 04](assets/lazyadmin-stage-04.png)

### 5. Audit the Recovered Password Hash

The report submits the recovered hash to CrackStation and obtains a plaintext match. The recovered credential is then used in the following stage to access the CMS administration panel.

The screenshot on page 2 shows the hash audit result. The recovered password is intentionally not copied into the README body.

For real assessments, use an approved offline password-auditing workflow and handle recovered passwords as sensitive data. Rotate any credential that may have been exposed.

![LazyAdmin walkthrough evidence 05](assets/lazyadmin-stage-05.png)

### 6. Discover the Administrative Endpoint

The report references a second SweetRice proof of concept:

[Exploit-DB 40716 — SweetRice](https://www.exploit-db.com/exploits/40716)

The proof of concept reveals the `/as/` administrative path. The report's script sends its login request to:

```text
http://<TARGET_IP>/as/?type=signin
```

The screenshot shows the relevant path in the exploit code. The report then uses the previously recovered database-manager credentials to authenticate to the SweetRice dashboard.

![LazyAdmin walkthrough evidence 06](assets/lazyadmin-stage-06.png)

### 7. Authenticate to the SweetRice Dashboard

Browse to the administrative login page:

```text
http://<TARGET_IP>/as/
```

Use the credentials recovered during the backup analysis. The report confirms successful authentication and access to the SweetRice administration dashboard.

The dashboard exposes the Media Center functionality used for the initial-access stage.

![LazyAdmin walkthrough evidence 07](assets/lazyadmin-stage-07.png)

### 8. Upload the PHP Reverse Shell Through Media Center

The report uses the CMS Media Center upload feature to upload a PHP reverse-shell file. Configure the payload with the attacking machine's reachable lab VPN address and the callback port.

Start a Netcat listener on port `1234`:

```bash
nc -nvlp 1234
```

After uploading the PHP file, trigger it through its location on the web server. Use the exact uploaded filename and path shown in the CMS.

The screenshot on page 3 shows the Media Center upload interface and the uploaded file.

![LazyAdmin walkthrough evidence 08](assets/lazyadmin-stage-08.png)

### 9. Confirm the Initial Shell

When the uploaded PHP file executes, the Netcat listener receives a connection. Verify the current identity:

```bash
whoami
id
```

The report confirms that the initial shell runs as:

```text
www-data
```

This provides a foothold on the Linux host. Continue with local enumeration to identify accessible user files and privilege-escalation opportunities.

![LazyAdmin walkthrough evidence 09](assets/lazyadmin-stage-09.png)

### 10. Locate the User Flag and Enumerate the `itguy` Home Directory

The report enumerates the filesystem and identifies the `itguy` home directory. It locates the user flag at:

```text
/home/itguy/user.txt
```

The report also identifies a `backup.pl` script in the same home directory. This script becomes important during privilege-escalation analysis because it invokes another shell script.

The screenshot on page 4 shows the shell session, home-directory enumeration, and user-flag location.

![LazyAdmin walkthrough evidence 10](assets/lazyadmin-stage-10.png)

![LazyAdmin walkthrough evidence 11](assets/lazyadmin-stage-11.png)

## Linux Privilege Escalation

### 11. Inspect `backup.pl`

Read the backup script:

```bash
cat /home/itguy/backup.pl
```

The report shows that the Perl script executes:

```text
/etc/copy.sh
```

This is a significant finding because the next step is to determine whether the invoking script can be modified and whether `backup.pl` can be run with elevated privileges.

Review the script's ownership and permissions, along with the sudo policy:

```bash
ls -l /home/itguy/backup.pl
ls -l /etc/copy.sh
sudo -l
```

The screenshot on page 5 shows the contents of `backup.pl` and the command it invokes.

![LazyAdmin walkthrough evidence 12](assets/lazyadmin-stage-12.png)

### 12. Prepare the Root-Executed Script

The report modifies `/etc/copy.sh` so that the script invoked by `backup.pl` initiates a reverse-shell callback. The callback address and port must point to the attacking machine in the authorized lab environment.

The report's shell command uses a named pipe and an interactive shell connected to Netcat. The important security issue is not the payload itself: it is that a script executed through a privileged Perl backup process can be altered by a lower-privileged user.

Before running the backup script, start a second listener on port `5554`:

```bash
nc -nvlp 5554
```

The screenshot on page 5 shows the modified script content and the attempted execution sequence.

![LazyAdmin walkthrough evidence 13](assets/lazyadmin-stage-13.png)

### 13. Execute the Backup Script with Sudo

The report invokes the Perl script using sudo:

```bash
sudo perl /home/itguy/backup.pl
```

Because the Perl script executes `/etc/copy.sh`, the modified shell script runs in the privileged execution context. The listener receives a second connection.

Verify the identity:

```bash
whoami
id
```

The report confirms:

```text
root
```

It then retrieves the root flag:

```bash
cat /root/root.txt
```

The final screenshot on page 5 shows the root shell and root-flag retrieval.

![LazyAdmin walkthrough evidence 14](assets/lazyadmin-stage-14.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Publicly accessible SweetRice backup material | High | Exposes database contents and potentially sensitive credentials |
| Password hash exposed in database backup | High | Enables offline password guessing and potential credential reuse |
| Weak/recoverable CMS credential | High | Allows access to the SweetRice administration interface |
| CMS Media Center permits PHP upload | Critical | Enables server-side code execution when uploaded PHP is accessible and executable |
| Initial shell as `www-data` | High | Provides a foothold for local enumeration |
| Privileged backup script invokes `/etc/copy.sh` | Critical | Creates a privilege-escalation path if the invoked script is writable |
| Root shell obtained through sudo-executed Perl script | Critical | Demonstrates full compromise of the Linux host |

## Remediation Recommendations

- Upgrade SweetRice CMS to a maintained and supported release, or replace the unsupported application.
- Remove database backups and archives from publicly accessible web directories.
- Restrict access to backup files and store them outside the web document root.
- Rotate credentials exposed in database backups and eliminate password reuse.
- Store password hashes using a modern, salted password-hashing algorithm.
- Enforce strong, unique administrator passwords and multi-factor authentication where supported.
- Restrict the CMS Media Center to safe file types and validate uploads server-side.
- Store uploaded files outside executable web paths and disable PHP execution in upload directories.
- Run Apache and the CMS under a dedicated least-privileged account.
- Review sudo rules and remove unnecessary privileged script execution.
- Ensure scripts executed by root are owned by root and are not writable by unprivileged users.
- Audit parent-directory permissions as well as the permissions of `/etc/copy.sh`.
- Avoid privileged scripts that execute mutable files or accept untrusted input.
- Monitor changes to system scripts, sudo configuration, and web application upload directories.
- Rotate credentials and investigate persistence following confirmed root compromise.

## References

- [TryHackMe — LazyAdmin](https://tryhackme.com/room/lazyadmin)
- [Exploit-DB 40718 — SweetRice Backup Disclosure](https://www.exploit-db.com/exploits/40718)
- [Exploit-DB 40716 — SweetRice](https://www.exploit-db.com/exploits/40716)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster](https://github.com/OJ/gobuster)
- [CrackStation](https://crackstation.net/)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
- [sudo Manual](https://www.sudo.ws/docs/man/sudoers.man/)

---

*All 14 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow the original DOCX order: Nmap scan, Gobuster directory enumeration, SweetRice content page, database backup/hash evidence, CrackStation hash result, `/as/` login endpoint in the exploit, SweetRice login page, administration dashboard, Media Center upload, Netcat reverse-shell session, `itguy` home and user-flag evidence, `backup.pl` contents, modified `/etc/copy.sh` and attempted command, and final root shell with root-flag evidence. Commands use placeholders for target and callback addresses. The report does not include a separate screenshot of the `sudo -l` output; the privilege-escalation explanation follows the supplied script and execution evidence.*
