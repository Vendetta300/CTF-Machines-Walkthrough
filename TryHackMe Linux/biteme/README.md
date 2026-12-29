# Biteme — TryHackMe Walkthrough
A walkthrough of the **Biteme** room on TryHackMe, covering network reconnaissance, PHP source code disclosure, authentication logic analysis, password candidate generation, MFA enumeration, SSH private key extraction and passphrase cracking, followed by privilege escalation through a misconfigured Fail2ban service.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, credentials, and recovered keys are lab-specific and should not be reused elsewhere.
## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Biteme |
| Difficulty | Medium |
| Operating System | Linux (Ubuntu-based; exact release unconfirmed) |
| Machine Type | Boot2Root |
| Primary Services | HTTP, SSH |
| Main Vulnerabilities | PHP Source Disclosure, Weak Authentication Logic, Insufficient MFA Protection, Arbitrary File Read, Fail2ban Misconfiguration |
| Access | Web Application → SSH → Privilege Escalation |

### Scope

The assessment focuses on identifying weaknesses in a PHP-based web application and its authentication mechanisms, followed by exploitation of local Linux privilege escalation opportunities.

The attack surface includes exposed PHP source code, weak password validation, insufficient MFA rate limiting, arbitrary file access, SSH private key recovery, and misconfigured Fail2ban permissions.

### Objectives

- Perform network reconnaissance and web directory enumeration.
- Identify obfuscated JavaScript and analyze application functionality.
- Discover exposed PHP source files and investigate authentication logic.
- Identify weaknesses in username encoding and password validation.
- Generate password candidates based on the application's MD5 validation logic.
- Enumerate the four-digit MFA verification code.
- Access the application and identify arbitrary file disclosure functionality.
- Extract an SSH private key and recover its passphrase using John the Ripper.
- Obtain SSH access to the target machine.
- Enumerate sudo permissions and identify the Fail2ban misconfiguration.
- Exploit the misconfiguration to obtain root access.
- Retrieve the user and root flags.

### Skills & Tools

`Nmap` · `Gobuster` · `de4js` · `Burp Suite` · `Python` · `MD5` · `John the Ripper` · `SSH` · `Hydra` · `Fail2ban` · `Linux Privilege Escalation`

## Table of contents

- [Overview](#overview)
- [Attack path](#attack-path)
- [1. Reconnaissance](#1-reconnaissance)
- [2. Web enumeration](#2-web-enumeration)
- [3. Initial access](#3-initial-access)
  - [Deobfuscating the console code](#deobfuscating-the-console-code)
  - [Discovering PHP source files](#discovering-php-source-files)
  - [Understanding the authentication checks](#understanding-the-authentication-checks)
  - [Finding password candidates](#finding-password-candidates)
  - [Bypassing the four-digit MFA check](#bypassing-the-four-digit-mfa-check)
- [4. User access](#4-user-access)
  - [Abusing the file browser](#abusing-the-file-browser)
  - [Recovering the SSH key](#recovering-the-ssh-key)
  - [Cracking the key passphrase and connecting over SSH](#cracking-the-key-passphrase-and-connecting-over-ssh)
- [5. Privilege escalation to root](#5-privilege-escalation-to-root)
  - [Inspecting sudo permissions](#inspecting-sudo-permissions)
  - [Abusing the Fail2ban configuration](#abusing-the-fail2ban-configuration)
- [Findings and remediation](#findings-and-remediation)
- [References](#references)

## Overview

The Biteme room demonstrates how several individually weak controls can be chained into full system compromise. The path documented here starts with service and directory enumeration, moves through an exposed and weakly implemented web authentication flow, and ends with SSH access and a Fail2ban-related privilege-escalation path.

The screenshots are included in the [`assets/`](assets/) directory and are referenced below in the order they appear in the original report.

## Attack path

```text
Network reconnaissance
        |
        v
Web directory enumeration
        |
        v
Obfuscated JavaScript in /console
        |
        v
PHP source disclosure (.phps)
        |
        v
Username decoding + weak password validation
        |
        v
Four-digit MFA code enumeration
        |
        v
Web file browser / arbitrary file read
        |
        v
SSH private key recovery
        |
        v
Crack key passphrase -> SSH as jason
        |
        v
Sudo access to a shell as fred
        |
        v
Fail2ban configuration abuse
        |
        v
Root shell
```

## 1. Reconnaissance

The initial Nmap scan identifies the target's exposed services and gathers service/version information. The original report screenshot shows an SSH service and an Apache HTTP service.

```bash
nmap -sC -sV -oN nmap.txt <TARGET_IP>
```

- `-sC` runs the default Nmap scripts.
- `-sV` attempts service and version detection.
- `-oN` saves the results in a readable text file.

<details>
<summary>Screenshot — Nmap results</summary>

![Nmap scan](assets/01.png)

</details>

## 2. Web enumeration

Gobuster is used to discover hidden directories and files under the web application. The initial enumeration reveals the `/console/` endpoint.

```bash
gobuster dir \
  -u http://<TARGET_IP>/ \
  -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -t 30
```

The discovered console becomes the focus of the next stage.

<details>
<summary>Screenshot — Gobuster directory enumeration</summary>

![Gobuster results](assets/02.png)

</details>

## 3. Initial access

### Deobfuscating the console code

The `/console/` page contains obfuscated JavaScript. Rather than treating it as opaque, the code is copied into a JavaScript deobfuscator for inspection.

Tool used in the original report: [de4js](https://lelinhtinh.github.io/de4js/).

The deobfuscated code exposes a message indicating that PHP source files may be accessible through the `.phps` extension. This is an important clue: on some PHP configurations, `.phps` files are served with syntax highlighting, which can disclose source code instead of executing it.

<details>
<summary>Screenshot — Obfuscated and deobfuscated JavaScript</summary>

![Deobfuscation](assets/03.png)

</details>

<details>
<summary>Screenshot — Deobfuscator output</summary>

![Deobfuscator output](assets/04.png)

</details>

### Discovering PHP source files

Based on the clue, directory enumeration is repeated with the `.phps` extension:

```bash
gobuster dir \
  -u http://<TARGET_IP>/console/ \
  -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -x phps \
  -t 30
```

The enumeration reveals source files including `config.phps` and `functions.phps`. Viewing these files exposes parts of the application's authentication logic and configuration.

<details>
<summary>Screenshot — PHP source-file discovery</summary>

![PHP source discovery](assets/05.png)

</details>

### Understanding the authentication checks

The `functions.phps` source contains two relevant checks. The username is transformed with `bin2hex()` before comparison with the configured login value. The password check calculates an MD5 digest and compares only its final three hexadecimal characters with `001`.

Conceptually, the checks look like this:

```php
function is_valid_user($user) {
    $user = bin2hex($user);
    return $user === LOGIN_USER;
}

function is_valid_pwd($pwd) {
    $hash = md5($pwd);
    return substr($hash, -3) === '001';
}
```

The configured username in `config.phps` is represented as a hexadecimal string. Decoding it with `xxd -r -p` or an online hex decoder reveals the username used by the application.

```bash
echo '<HEX_ENCODED_USERNAME>' | xxd -r -p
```

The original report identifies the account as `jason_test_account`.

<details>
<summary>Screenshot — Authentication functions</summary>

![Authentication functions](assets/06.png)

</details>

<details>
<summary>Screenshot — Encoded username in config.phps</summary>

![Encoded username](assets/07.png)

</details>

<details>
<summary>Screenshot — Decoded username</summary>

![Decoded username](assets/08.png)

</details>

### Finding password candidates

The password validation is critically weak because it checks only three characters of the MD5 digest. This means the condition has only 16³ (4,096) possible suffix values and, for a random digest, approximately one in 4,096 candidates will end in `001`.

The original report uses a Python script and the `rockyou.txt` wordlist to identify candidates matching that condition:

```python
import hashlib

wordlist = "/usr/share/wordlists/rockyou.txt"

with open(wordlist, "r", encoding="latin-1") as file:
    for password in file:
        password = password.rstrip("\n")
        digest = hashlib.md5(password.encode()).hexdigest()

        if digest.endswith("001"):
            print(password)
```

Run it and save the matching candidates if desired:

```bash
python3 find_candidates.py | tee pass.txt
```

**Important interpretation:** this process does not recover a unique password. It finds words that satisfy the application's flawed predicate. If the application accepts any password whose MD5 digest ends in `001`, every matching candidate may pass that check. This is an application logic flaw, not a conventional password hash crack.

<details>
<summary>Screenshot — Candidate-generation script and results</summary>

![Password candidate script](assets/09.png)

![Password candidate output](assets/10.png)

![Password candidates](assets/11.png)

![Password candidate list](assets/12.png)

</details>

### Bypassing the four-digit MFA check

After supplying the identified username and a password candidate accepted by the weak check, the application requests a four-digit MFA value.

The report uses Burp Suite Intruder with a numeric payload list covering `0000` through `9999`. This is feasible only because the lab's MFA endpoint does not effectively prevent repeated guesses.

A list can be generated while preserving leading zeroes:

```bash
seq -w 0 9999 > mfa.txt
```

In Burp Suite:

1. Capture the MFA submission request in Proxy.
2. Send the request to Intruder.
3. Mark the four-digit MFA parameter as the payload position.
4. Load `mfa.txt` as the payload list.
5. Compare responses to identify the accepted value.

The original report shows the successful response and the subsequent application form.

<details>
<summary>Screenshot — Login form and MFA stage</summary>

![Login form](assets/13.png)

</details>

<details>
<summary>Screenshot — Burp Intruder results</summary>

![Burp Intruder payload setup](assets/14.png)

![Burp Intruder results](assets/15.png)

</details>

<details>
<summary>Screenshot — Application file browser</summary>

![Application file browser](assets/16.png)

</details>

## 4. User access

### Abusing the file browser

After authentication, the dashboard exposes a file browser and file viewer. The original report uses the viewer to read files from the server, including:

```text
/home/jason/user.txt
/home/jason/.ssh/id_rsa
```

The ability to read arbitrary server-side files through a web interface indicates an arbitrary file-read or path-validation vulnerability. The exact implementation is not included in the report, so the finding is described by its observed behavior rather than assuming a specific underlying PHP function.

The user flag is retrieved from `user.txt`. The same functionality is then used to retrieve Jason's SSH private key.

<details>
<summary>Screenshot — Reading user.txt</summary>

![User flag file](assets/17.png)

</details>

<details>
<summary>Screenshot — Reading the SSH private key</summary>

![SSH private key](assets/18.png)

</details>

### Recovering the SSH key

The recovered private key is encrypted with a passphrase. `ssh2john` converts it into a format that John the Ripper can process.

```bash
ssh2john id_rsa > id_rsa.hash
john id_rsa.hash --wordlist=/usr/share/wordlists/rockyou.txt
john --show id_rsa.hash
```

Use the recovered passphrase when SSH requests it. Keep the private key protected and restrict its permissions:

```bash
chmod 600 id_rsa
```

### Cracking the key passphrase and connecting over SSH

With the passphrase recovered, connect using the private key:

```bash
ssh -i id_rsa jason@<TARGET_IP>
```

After login, verify the current account and inspect the user flag:

```bash
whoami
cat ~/user.txt
```

<details>
<summary>Screenshot — ssh2john / John the Ripper and SSH login</summary>

![SSH key passphrase recovery](assets/19.png)

![SSH login and user flag](assets/20.png)

</details>

## 5. Privilege escalation to root

### Inspecting sudo permissions

The report identifies a permitted transition from `jason` to `fred` using:

```bash
sudo -u fred /bin/bash
```

Once operating as `fred`, inspect the available sudo permissions:

```bash
sudo -l
```

The report shows that `fred` has permission to run the Fail2ban service command with elevated privileges. This becomes the next privilege-escalation avenue.

<details>
<summary>Screenshot — Switching to fred and checking sudo rules</summary>

![Sudo permissions](assets/21.png)

</details>

### Abusing the Fail2ban configuration

Fail2ban monitors log files and can execute configured actions when a rule is triggered. If a privileged Fail2ban action or configuration file can be modified by a lower-privileged user, it may be possible to turn a ban event into command execution with the service's privileges.

The original report follows the Fail2ban privilege-escalation approach documented by [Juggernaut Security](https://juggernaut-sec.com/fail2ban-lpe/).

The high-level sequence in the lab is:

1. Inspect the Fail2ban version and the relevant configuration/action files.
2. Identify a writable action or configuration component that is executed by the privileged service.
3. Modify the relevant action so that a triggered ban runs the intended lab payload.
4. Restart Fail2ban using the permitted sudo command.
5. Trigger the configured action by generating failed SSH authentication attempts.
6. Verify whether the privileged payload has executed.

The report uses Hydra to generate failed SSH login attempts and trigger the modified Fail2ban action. The payload creates a privileged Bash executable under `/tmp`. The final shell is started with Bash's privileged mode:

```bash
/tmp/bash -p
```

The `-p` option prevents Bash from discarding elevated effective privileges in this context. Verify the resulting identity before accessing the root flag:

```bash
whoami
id
cat /root/root.txt
```

<details>
<summary>Screenshot — Fail2ban version and configuration modification</summary>

![Fail2ban version](assets/22.png)

![Fail2ban configuration](assets/23.png)

</details>

<details>
<summary>Screenshot — Restarting Fail2ban and triggering the action</summary>

![Fail2ban restart](assets/24.png)

![Triggering the Fail2ban action](assets/25.png)

</details>

<details>
<summary>Screenshot — Root shell and root flag</summary>

![Root shell and root flag](assets/26.png)

</details>

## Findings and remediation

| Finding | Security impact | Recommended remediation |
|---|---|---|
| Client-side JavaScript exposes implementation clues | Helps an attacker map application behavior | Do not rely on client-side obfuscation for security; keep secrets and authorization logic server-side |
| PHP source exposed through `.phps` | Disclosure of application logic and configuration | Disable source-display handlers in production and prevent source files from being served |
| Username encoding used as an authentication mechanism | Obfuscation is mistaken for protection | Compare normalized usernames securely; never treat encoding as authentication |
| Password check validates only three MD5 hex characters | Many unrelated passwords satisfy the check | Use a password hashing scheme such as Argon2id or bcrypt with a unique salt; verify the complete hash |
| Four-digit MFA with no effective throttling | Online guessing can recover the code | Enforce rate limits, lockouts or progressive delays, short expiry, and monitoring |
| Web file browser permits arbitrary file reads | Disclosure of user files and SSH private keys | Canonicalize and validate paths, restrict access to an allowlisted directory, and run with least privilege |
| SSH private key protected by a guessable passphrase | Key compromise if the passphrase is weak | Use strong passphrases, protect key files, and rotate exposed credentials |
| Overly permissive Fail2ban sudo/configuration setup | Potential privileged command execution | Restrict sudo permissions, make service configuration root-owned and non-writable, and audit action scripts |

## References

- [TryHackMe](https://tryhackme.com/) — training platform
- [de4js JavaScript deobfuscator](https://lelinhtinh.github.io/de4js/)
- [GTFOBins](https://gtfobins.github.io/) — Unix binaries and privilege escalation reference
- [Juggernaut Security — Fail2ban LPE](https://juggernaut-sec.com/fail2ban-lpe/)
- [John the Ripper](https://www.openwall.com/john/)
- [Burp Suite documentation](https://portswigger.net/burp/documentation)

---

**Disclaimer:** This walkthrough is for educational purposes and authorized TryHackMe lab environments only. Do not test these techniques against systems without explicit permission.
