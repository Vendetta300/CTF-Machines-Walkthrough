# Daily Bugle — TryHackMe Walkthrough

A walkthrough of the **Daily Bugle** room on TryHackMe, covering network reconnaissance, web directory enumeration, Joomla CMS fingerprinting, exploitation of the Joomla 3.7.0 SQL injection vulnerability, password-hash cracking, and authenticated access to the Joomla administrator panel. The walkthrough then demonstrates how a template-file modification can be used to obtain a reverse shell, recover additional credentials from the Joomla configuration, and escalate privileges through a sudo-permitted application/plugin workflow to obtain root access.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, credentials, hashes, payloads, and recovered flags are lab-specific and must not be reused against other systems.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Daily Bugle |
| Difficulty | Hard |
| Operating System | Linux — CentOS (identified in the service fingerprint; exact release not confirmed) |
| Machine Type | Boot2Root |
| Primary Services | SSH, HTTP |
| Web Application | Joomla 3.7.0 |
| Main Vulnerabilities | Joomla SQL injection (CVE-2017-8917), weak password, writable Joomla template, exposed database credentials, sudo/plugin misconfiguration |
| Initial Access | Joomla administrator account → reverse shell |
| User Access | SSH as `jjameson` |
| Privilege Escalation | Sudo-enabled custom application/plugin workflow |
| Final Access | Root |

## Scope

The assessment covers the exposed web and SSH services, Joomla application discovery and version identification, exploitation of the known Joomla 3.7.0 SQL injection issue to enumerate account data, password recovery, authenticated template modification, reverse-shell access, credential discovery in `configuration.php`, and local privilege escalation through a sudo-authorized mechanism.

## Objectives

- Enumerate exposed network services and identify the web application.
- Discover hidden web directories and administrative endpoints.
- Fingerprint the Joomla version and identify known vulnerabilities.
- Exploit the Joomla 3.7.0 SQL injection vulnerability to enumerate users and password hashes.
- Crack the recovered password hash and authenticate to Joomla.
- Modify a Joomla template file to execute a PHP reverse shell.
- Enumerate the compromised host and inspect application configuration for additional credentials.
- Use recovered credentials to obtain SSH access as `jjameson`.
- Retrieve the user flag.
- Inspect sudo permissions and exploit the permitted workflow to obtain root access.
- Retrieve the root flag.

## Skills & Tools

`Nmap` · `Gobuster` · `Dirb` · `JoomScan` · `Joomblah` · `John the Ripper` · `Johnny` · `Joomla` · `PHP` · `Netcat` · `SSH` · `GTFOBins` · `Linux Privilege Escalation`

## Attack Path

```text
Network reconnaissance
        |
        v
Web directory enumeration
        |
        v
Joomla 3.7.0 identification
        |
        v
CVE-2017-8917 SQL injection
        |
        v
Enumerate Joomla user and hash
        |
        v
Crack password hash
        |
        v
Joomla administrator login
        |
        v
Modify Beez3 template index.php
        |
        v
PHP reverse shell
        |
        v
Read Joomla configuration.php
        |
        v
Recover database credentials
        |
        v
SSH access as jjameson
        |
        v
Enumerate sudo permissions
        |
        v
Abuse sudo-authorized plugin workflow
        |
        v
Root access
```

## Walkthrough

### 1. Network Reconnaissance

Start with service discovery to identify open ports, running services, and the web server technology. The original scan identifies SSH and HTTP; the HTTP fingerprint indicates Apache on CentOS with PHP.

**Nmap command:**

```bash
nmap -p- -sV -sC <TARGET_IP>
```

![Daily Bugle evidence 01](assets/dailybugle-step-01.png)

### 2. Web Directory Enumeration

Enumerate the web server for common directories and files. The report uses both Gobuster and Dirb to discover Joomla paths, including the administrator area, templates, components, and other application directories.

**Gobuster:**

```bash
gobuster dir -u http://<TARGET_IP>/ -w /usr/share/dirbuster/wordlists/directory-list-2.3-medium.txt
```

**Dirb:**

```bash
dirb http://<TARGET_IP>/
```

![Daily Bugle evidence 02](assets/dailybugle-step-02.png)

![Daily Bugle evidence 03](assets/dailybugle-step-03.png)

### 3. Joomla Administrator Portal and Version Detection

The discovered `/administrator/` endpoint exposes the Joomla administrator login page. Identify the CMS version before selecting an exploit path.

![Daily Bugle evidence 04](assets/dailybugle-step-04.png)

The report uses JoomScan and identifies the installed version as **Joomla 3.7.0**.

**JoomScan:**

```bash
joomscan -u http://<TARGET_IP>/
```

![Daily Bugle evidence 05](assets/dailybugle-step-05.png)

### 4. Exploit Joomla SQL Injection

Joomla 3.7.0 is affected by a SQL injection vulnerability tracked as **CVE-2017-8917**. The report uses the `joomblah.py` proof of concept to enumerate Joomla user information, including the `jonah` account and its password hash.

Reference implementation: [Joomblah — XiphosResearch](https://github.com/XiphosResearch/exploits/tree/master/Joomblah).

**Run the proof of concept in the lab:**

```bash
python joomblah.py http://<TARGET_IP>/
```

Use the syntax supported by the checked-out script version; the command above represents the target URL and may need adjustment to match the script's help output.

![Daily Bugle evidence 06](assets/dailybugle-step-06.png)

### 5. Crack the Joomla Password Hash

The recovered hash uses the bcrypt format (`$2y$`). The report demonstrates cracking it with John the Ripper and the Johnny graphical interface. The recovered lab account is `jonah`.

**John the Ripper:**

```bash
john --wordlist=<WORDLIST_PATH> <HASH_FILE>
```

Display recovered credentials:

```bash
john --show <HASH_FILE>
```

The original report records the recovered lab credentials as:

| Field | Value |
|---|---|
| Username | `jonah` |
| Password | `spiderman123` |

Do not reuse these credentials outside the intentionally vulnerable lab.

![Daily Bugle evidence 07](assets/dailybugle-step-07.png)

![Daily Bugle evidence 08](assets/dailybugle-step-08.png)

### 6. Authenticate to Joomla and Prepare a Reverse Shell

After logging in to the Joomla administrator portal, navigate to **Extensions → Templates** and open the Beez3 template. The report uses the template's `index.php` file as the location for the PHP reverse-shell code.

![Daily Bugle evidence 09](assets/dailybugle-step-09.png)

![Daily Bugle evidence 10](assets/dailybugle-step-10.png)

![Daily Bugle evidence 11](assets/dailybugle-step-11.png)

Open the Beez3 template files and select `index.php` for editing.

![Daily Bugle evidence 12](assets/dailybugle-step-12.png)

![Daily Bugle evidence 13](assets/dailybugle-step-13.png)

The report uses the PHP reverse shell from Pentestmonkey. Configure its callback address and port for the authorized lab environment before saving the template file.

Reference: [Pentestmonkey PHP Reverse Shell](https://github.com/pentestmonkey/php-reverse-shell).

![Daily Bugle evidence 14](assets/dailybugle-step-14.png)

The report's network-interface screenshot shows the attacker's lab interface address. Use your own reachable VPN/tun interface address rather than copying an address from another session.

![Daily Bugle evidence 15](assets/dailybugle-step-15.png)

### 7. Start the Netcat Listener and Trigger the Shell

Start a listener on the attacking machine using the same port configured in the PHP reverse shell.

```bash
nc -lvnp 1234
```

Then request the modified Beez3 template file from the target:

```text
http://<TARGET_IP>/templates/beez3/index.php
```

![Daily Bugle evidence 16](assets/dailybugle-step-16.png)

![Daily Bugle evidence 17](assets/dailybugle-step-17.png)

When the target executes the modified PHP file, the listener should receive a connection. Verify the shell context and begin host enumeration.

![Daily Bugle evidence 18](assets/dailybugle-step-18.png)

### 8. Enumerate the System and Recover Additional Credentials

Inspect the Joomla configuration file at:

```text
/var/www/html/configuration.php
```

The report identifies database connection settings in this file, including a password value. Treat application configuration files as sensitive because they may contain credentials that are reused for operating-system accounts.

![Daily Bugle evidence 19](assets/dailybugle-step-19.png)

The report uses the recovered password to authenticate over SSH as `jjameson`.

### 9. SSH Access and User Flag

Connect to the target using the recovered account credentials:

```bash
ssh jjameson@<TARGET_IP>
```

After logging in, enumerate the account's accessible files and retrieve `user.txt`.

```bash
cat user.txt
```

![Daily Bugle evidence 20](assets/dailybugle-step-20.png)

### 10. Privilege Escalation Enumeration

Check which commands the compromised user can execute with elevated privileges:

```bash
sudo -l
```

The report identifies a sudo-authorized application/plugin workflow. The relevant configuration allows the user to influence a plugin loaded by the privileged command, creating a path to execute a shell with elevated privileges.

![Daily Bugle evidence 21](assets/dailybugle-step-21.png)

The report references GTFOBins and demonstrates a custom plugin-based approach. Review the exact sudo rule and application behavior on the target before using the technique; do not assume that every `sudo` permission for the same executable is exploitable in the same way.

![Daily Bugle evidence 22](assets/dailybugle-step-22.png)

### 11. Exploit the Sudo-Authorized Plugin Workflow

The report creates a temporary plugin configuration and Python plugin file, then invokes the permitted command with the plugin enabled. The Python plugin executes `/bin/sh`, resulting in a root shell.

The screenshot shows the plugin setup and command execution. Preserve the report's exact file contents and options when reproducing this step in the lab; the command-line details are environment-specific.

![Daily Bugle evidence 23](assets/dailybugle-step-23.png)

Verify the effective identity:

```bash
whoami
```

The expected result after successful exploitation is:

```text
root
```

### 12. Retrieve the Root Flag

Once root access is confirmed, read the root flag:

```bash
cat /root/root.txt
```

![Daily Bugle evidence 24](assets/dailybugle-step-24.png)

![Daily Bugle evidence 25](assets/dailybugle-step-25.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Joomla 3.7.0 SQL injection (CVE-2017-8917) | High | Allows unauthenticated database information disclosure, including user data and password hashes |
| Weak Joomla user password | High | Enables account compromise after the hash is recovered |
| Writable Joomla template code | High | An administrator account can modify PHP executed by the web server, enabling remote code execution |
| Sensitive credentials in `configuration.php` | High | Exposes database credentials and may enable lateral movement if passwords are reused |
| Unsafe sudo/plugin configuration | Critical | Allows a permitted user to influence code loaded by a privileged process and obtain root execution |

## Remediation Recommendations

- Upgrade Joomla to a supported, patched release and apply security updates promptly.
- Remove or mitigate the vulnerable Joomla 3.7.0 SQL injection flaw; validate database access through parameterized queries.
- Enforce strong, unique passwords and multi-factor authentication for administrator accounts.
- Restrict administrator access and monitor authentication attempts.
- Prevent unnecessary modification of production template files; apply least-privilege ownership and permissions.
- Store secrets securely and rotate database credentials if configuration files may have been exposed.
- Avoid password reuse between application and operating-system accounts.
- Review sudoers rules and do not permit untrusted users to control plugin paths, configuration files, or code loaded by privileged processes.
- Restrict privileged application execution to trusted, root-owned files and directories.
- Monitor web-server processes, changes to Joomla templates, and privileged command execution.

## References

- [TryHackMe — Daily Bugle](https://tryhackme.com/room/dailybugle)
- [CVE-2017-8917 — Joomla SQL Injection](https://nvd.nist.gov/vuln/detail/CVE-2017-8917)
- [Joomblah — XiphosResearch](https://github.com/XiphosResearch/exploits/tree/master/Joomblah)
- [Joomla Security Centre](https://developer.joomla.org/security-centre.html)
- [Pentestmonkey PHP Reverse Shell](https://github.com/pentestmonkey/php-reverse-shell)
- [GTFOBins](https://gtfobins.github.io/)
- [John the Ripper](https://www.openwall.com/john/)

---

*All 25 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and follow their order in the original DOCX. Commands are provided as copyable code blocks where the report supports an accurate transcription.*
