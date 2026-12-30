# MrRobotCTF — TryHackMe Walkthrough

A walkthrough of the **MrRobot CTF** room on TryHackMe, following the three-key challenge structure. The assessment begins with network and web enumeration, then uses the exposed `robots.txt` file to discover the first key and a password-list file. WordPress enumeration identifies the available accounts, and WPScan is used to test the supplied password list. After obtaining administrator access as `elliot`, the WordPress theme editor is abused to execute a PHP reverse shell. Local file permissions initially prevent direct access to the `robot` user's key, so the password hash is extracted and cracked. A TTY shell is then upgraded to switch to `robot` and retrieve the second key. Finally, SUID enumeration identifies an unusually privileged Nmap binary; its interactive mode is used to obtain a root shell and retrieve the third key.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Test only systems you own or have explicit permission to assess. Target addresses, usernames, passwords, hashes, callback details, and keys are lab-specific. Do not reuse recovered credentials or publish challenge secrets outside the authorized exercise.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | MrRobot CTF |
| Difficulty | Medium |
| Operating System | Linux — Ubuntu-based (as indicated by the target's service and shell output) |
| Machine Type | Boot2Root / CTF |
| Primary Services | HTTP (80), SSH (22) |
| Web Application | WordPress |
| Main Weaknesses | Information disclosure, weak WordPress credentials, authenticated theme-editor code execution, exposed password hash, SUID Nmap |
| Initial Access | WordPress administrator access → PHP reverse shell |
| Initial Shell | `www-data` |
| User Access | `robot` |
| Privilege Escalation | SUID Nmap interactive mode |
| Final Objective | Recover all three keys |

## Scope

The walkthrough covers the target's exposed services and web application, `robots.txt` and WordPress enumeration, password-list discovery, credential testing, authenticated PHP code execution through the WordPress theme editor, local credential/hash recovery, SSH/user-context investigation, SUID enumeration, and privilege escalation through the Nmap interactive feature.

## Objectives

- Enumerate the target's exposed services and web directories.
- Inspect `robots.txt` and retrieve the first key.
- Identify the WordPress installation and enumerate its users.
- Locate and use the `fsocity.dic` password list in the lab.
- Obtain WordPress administrator access as `elliot`.
- Configure and trigger a PHP reverse shell through the WordPress theme editor.
- Establish an initial shell as `www-data`.
- Locate and crack the `robot` user's password hash.
- Upgrade the shell to a TTY and switch to `robot`.
- Retrieve the second key.
- Enumerate SUID binaries and identify the privileged Nmap executable.
- Use Nmap interactive mode to obtain root access.
- Retrieve the third key.

## Skills & Tools

`Nmap` · `Gobuster` · `WPScan` · `WordPress` · `fsocity.dic` · `PHP` · `Pentestmonkey PHP Reverse Shell` · `Netcat` · `Linux Enumeration` · `Hash Cracking` · `Python TTY Upgrade` · `SUID` · `GTFOBins`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Gobuster web enumeration
        |
        v
robots.txt disclosure
        |
        +----> Key 1
        |
        v
Discover fsocity.dic and WordPress
        |
        v
WPScan user enumeration
        |
        v
Password testing with fsocity.dic
        |
        v
WordPress administrator: elliot
        |
        v
Edit 404.php with PHP reverse shell
        |
        v
Reverse shell as www-data
        |
        v
Read robot password hash
        |
        v
Crack hash and upgrade shell to TTY
        |
        v
Switch to robot
        |
        +----> Key 2
        |
        v
SUID enumeration
        |
        v
SUID Nmap identified
        |
        v
Nmap interactive mode
        |
        v
Root shell
        |
        +----> Key 3
```

## Walkthrough

### 1. Network Reconnaissance

Start with Nmap to identify the exposed services and their versions:

```bash
nmap -sC -sV -p- <TARGET_IP>
```

The report begins with service discovery and uses the web service as the primary attack surface.

![MrRobotCTF walkthrough evidence 01](assets/mrrobot-stage-01.png)

### 2. Web Directory Enumeration

Enumerate the web server for accessible directories and files:

```bash
gobuster dir -u http://<TARGET_IP>/ -w <WORDLIST_PATH>
```

The discovered web paths provide the starting point for manual enumeration. Inspect `robots.txt`, which is often used by site owners to request that crawlers avoid particular paths; it is not an access-control mechanism.

![MrRobotCTF walkthrough evidence 02](assets/mrrobot-stage-02.png)

### 3. Key 1 — Inspect `robots.txt`

Open the target's `robots.txt` file:

```text
http://<TARGET_IP>/robots.txt
```

The report identifies the first key file and the `fsocity.dic` password list from the exposed web content. Retrieve the key file from its disclosed path and keep the key itself out of the public README.

![MrRobotCTF walkthrough evidence 03](assets/mrrobot-stage-03.png)

### 4. WordPress Discovery

The web enumeration also identifies a WordPress login form. Open the login page and confirm that the application is WordPress:

```text
http://<TARGET_IP>/wp-login.php
```

![MrRobotCTF walkthrough evidence 04](assets/mrrobot-stage-04.png)

### 5. WordPress User Enumeration with WPScan

Use WPScan to enumerate WordPress users. The report identifies two accounts, including `elliot` and `robot`.

```bash
wpscan --url http://<TARGET_IP>/ -e u
```

![MrRobotCTF walkthrough evidence 05](assets/mrrobot-stage-05.png)

The enumeration output records the discovered usernames:

![MrRobotCTF walkthrough evidence 06](assets/mrrobot-stage-06.png)

### 6. Locate the Password List

The report uses the `fsocity.dic` file discovered during web enumeration as the password list for the WordPress authentication test.

![MrRobotCTF walkthrough evidence 07](assets/mrrobot-stage-07.png)

### 7. Test WordPress Credentials with WPScan

Run a targeted password test against the discovered WordPress user accounts using the supplied lab wordlist:

```bash
wpscan --url http://<TARGET_IP>/ \
  -U <DISCOVERED_USERS> -P fsocity.dic
```

Use the exact username and file path confirmed in your environment. The report's WPScan output records valid credentials for the WordPress accounts.

![MrRobotCTF walkthrough evidence 08](assets/mrrobot-stage-08.png)

The following output shows one discovered credential combination:

![MrRobotCTF walkthrough evidence 09](assets/mrrobot-stage-09.png)

The report then identifies `elliot` as the WordPress administrator account. The recovered password is intentionally omitted from this public write-up.

![MrRobotCTF walkthrough evidence 10](assets/mrrobot-stage-10.png)

### 8. Authenticate to WordPress as `elliot`

Log in to the WordPress administration interface using the lab credentials recovered in the previous step:

```text
http://<TARGET_IP>/wp-login.php
```

The report confirms administrator access to the WordPress dashboard.

![MrRobotCTF walkthrough evidence 11](assets/mrrobot-stage-11.png)

### 9. Prepare the PHP Reverse Shell in the Theme Editor

Navigate to **Appearance → Theme File Editor** and open the `404.php` template in the active theme. The report uses the PHP reverse-shell code from Pentestmonkey.

Reference: [Pentestmonkey PHP Reverse Shell](https://github.com/pentestmonkey/php-reverse-shell).

Update the callback IP and port in the PHP payload so they match the attacking machine's reachable TryHackMe VPN address and the listener port.

![MrRobotCTF walkthrough evidence 12](assets/mrrobot-stage-12.png)

### 10. Start the Listener and Trigger the Reverse Shell

Start a Netcat listener on the attacking machine using the same port configured in the PHP payload:

```bash
nc -nvlp <LISTENER_PORT>
```

Then request the modified `404.php` page to trigger execution of the reverse-shell code:

```text
http://<TARGET_IP>/wp-content/themes/<ACTIVE_THEME>/404.php
```

![MrRobotCTF walkthrough evidence 13](assets/mrrobot-stage-13.png)

When the callback arrives, verify the initial shell context:

```bash
whoami
id
```

The report shows that the initial shell runs as the web-server account, `www-data`.

![MrRobotCTF walkthrough evidence 14](assets/mrrobot-stage-14.png)

### 11. Locate the `robot` Password Hash

The initial `www-data` shell does not have permission to read the `robot` user's key file directly. The report instead locates the `password.raw-md5` file in the `robot` user's home directory and reads the hash.

```bash
find /home -name 'password.raw-md5' -type f 2>/dev/null
cat /home/robot/password.raw-md5
```

The hash is sensitive challenge material and is not reproduced here.

![MrRobotCTF walkthrough evidence 15](assets/mrrobot-stage-15.png)

### 12. Crack the Hash

The report submits the MD5 hash to a password-cracking service and recovers the plaintext password. In a real assessment, use an approved offline cracking workflow and avoid sending sensitive hashes to third-party services without authorization.

![MrRobotCTF walkthrough evidence 16](assets/mrrobot-stage-16.png)

### 13. Upgrade the Shell to a TTY

Before switching users, upgrade the reverse shell to a more usable interactive TTY. The report uses Python's `pty` module:

```bash
python -c 'import pty; pty.spawn("/bin/bash")'
```

If Python 3 is the available interpreter, use:

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

![MrRobotCTF walkthrough evidence 17](assets/mrrobot-stage-17.png)

### 14. Switch to `robot` and Retrieve Key 2

Use the recovered lab password to switch to the `robot` account:

```bash
su robot
```

Then inspect the home directory and read the second key file:

```bash
cd /home/robot
ls -la
cat key-2-of-3.txt
```

The report also shows the `password.raw-md5` file and the second key in the `robot` home directory. Keep the key and password out of the public repository.

![MrRobotCTF walkthrough evidence 18](assets/mrrobot-stage-18.png)

### 15. SUID Enumeration

With access as `robot`, enumerate SUID binaries to identify programs that execute with an elevated effective user ID:

```bash
find / -perm -4000 -type f 2>/dev/null
```

The report identifies the Nmap binary as having the SUID bit set.

![MrRobotCTF walkthrough evidence 19](assets/mrrobot-stage-19.png)

### 16. Nmap SUID Privilege Escalation

The report checks the Nmap entry on GTFOBins and identifies the interactive mode technique. The vulnerable configuration is the SUID permission on Nmap, combined with the ability to invoke its interactive shell feature.

Reference: [GTFOBins — Nmap](https://gtfobins.github.io/gtfobins/nmap/).

![MrRobotCTF walkthrough evidence 20](assets/mrrobot-stage-20.png)

Launch Nmap in interactive mode:

```bash
nmap --interactive
```

At the Nmap prompt, invoke a shell:

```text
nmap> !sh
```

The report's screenshot shows the resulting shell with root effective privileges.

![MrRobotCTF walkthrough evidence 21](assets/mrrobot-stage-21.png)

Verify the effective identity:

```bash
id
whoami
```

### 17. Retrieve Key 3

Navigate to the root user's home directory and read the third key:

```bash
cd /root
ls -la
cat key-3-of-3.txt
```

The final screenshot shows the root context and the third key file. The key value is intentionally omitted from this public README.

![MrRobotCTF walkthrough evidence 22](assets/mrrobot-stage-22.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Sensitive files and password list exposed through web content | High | Provides challenge keys and material for password attacks |
| WordPress accounts enumerable | Medium | Reveals valid usernames for targeted authentication testing |
| Weak/recoverable WordPress passwords | High | Enables administrator access |
| WordPress theme editor permits PHP modification by administrator | Critical | Allows server-side code execution and a reverse shell |
| `robot` password hash readable from local filesystem | High | Enables offline password recovery and lateral movement to the user account |
| SUID Nmap binary | Critical | Interactive mode can be abused to obtain a root shell |

## Remediation Recommendations

- Do not place password lists, credentials, or sensitive challenge files in the web root.
- Treat `robots.txt` as a crawler hint only; protect sensitive resources with authentication and authorization controls.
- Disable unnecessary username enumeration and apply rate limiting to authentication endpoints.
- Enforce strong, unique WordPress passwords and multi-factor authentication.
- Disable the WordPress theme/plugin editor in production where it is not required.
- Restrict administrator access and monitor changes to PHP theme files.
- Store password hashes with a modern password-hashing algorithm such as Argon2id or bcrypt, not unsalted MD5.
- Ensure sensitive user files are readable only by their intended owner and privileged administrators.
- Remove unnecessary SUID bits, especially from complex utilities such as Nmap.
- Apply least privilege and monitor execution of SUID programs and unexpected shell spawning.

## References

- [TryHackMe — Mr Robot CTF](https://tryhackme.com/room/mrrobot)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster](https://github.com/OJ/gobuster)
- [WPScan](https://wpscan.com/)
- [Pentestmonkey PHP Reverse Shell](https://github.com/pentestmonkey/php-reverse-shell)
- [GTFOBins — Nmap](https://gtfobins.github.io/gtfobins/nmap/)

---

*All 22 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and placed in the same sequence as the original DOCX: Nmap, Gobuster, first key/robots.txt, WordPress login, WPScan enumeration, user discovery, password-list discovery, WPScan password testing, valid credentials, administrator identification, dashboard, theme editor, reverse-shell trigger, www-data shell, hash discovery, hash cracking, TTY upgrade, robot account and second key, SUID enumeration, GTFOBins, Nmap root shell, and third key. Commands are copyable; target and callback addresses use placeholders, and recovered secrets are omitted.*
