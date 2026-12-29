# Brooklyn Nine Nine — TryHackMe Walkthrough

A walkthrough of the **Brooklyn Nine Nine** room on TryHackMe, covering network reconnaissance, anonymous FTP enumeration, password discovery, SSH brute-force testing against the `jake` account, and Linux privilege escalation through an incorrectly configured `sudo` permission on `less`. The assessment demonstrates how exposed information and weak credentials can lead to initial access, and how an allowed pager command can be abused to obtain a root shell.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, usernames, password candidates, and recovered flags are lab-specific and should not be reused elsewhere.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Brooklyn Nine Nine |
| Difficulty | Easy |
| Operating System | Linux (Ubuntu-based; exact release not confirmed in the report) |
| Machine Type | Boot2Root |
| Primary Services | FTP, SSH; HTTP also appears in the service scan |
| Main Vulnerabilities | Anonymous FTP access, weak SSH password, overly permissive sudo rule for `less` |
| Initial Access | SSH as `jake` |
| Privilege Escalation | Sudo abuse of `less` |
| Final Access | Root |

## Scope

The assessment focuses on the exposed network services and the Linux host's authentication and privilege configuration. The attack surface includes anonymous FTP access to a note containing a weak-password hint, SSH authentication, and a sudo rule that permits the `less` pager to run with elevated privileges.

## Objectives

- Enumerate exposed ports and identify running services.
- Access the FTP service anonymously and retrieve available files.
- Review the downloaded note for credential-related information.
- Test the `jake` account against the supplied password list in the lab.
- Establish SSH access and enumerate the user's environment.
- Identify sudo permissions available to the compromised user.
- Abuse the permitted `less` command to obtain a root shell.
- Retrieve the user and root flags.

## Skills & Tools

`Nmap` · `FTP` · `Hydra` · `RockYou` · `SSH` · `Linux Enumeration` · `sudo` · `GTFOBins`

## Attack Path

```text
Network reconnaissance
        |
        v
Anonymous FTP access
        |
        v
Retrieve note_to_jake.txt
        |
        v
Password hint for jake
        |
        v
SSH password testing
        |
        v
SSH access as jake
        |
        v
Enumerate sudo permissions
        |
        v
Abuse sudo less
        |
        v
Root shell
```

## Walkthrough

### 1. Network Reconnaissance

Begin with an Nmap scan to identify open ports, running services, and potential entry points. The report's scan identifies FTP and SSH, with a web service also visible in the service enumeration.

![Evidence — brooklyn-step-01.png](assets/brooklyn-step-01.png)

### 2. FTP Enumeration and File Retrieval

Connect to the FTP service using anonymous authentication and enumerate the available files. The directory listing contains `note_to_jake.txt`, which can be downloaded for review.

![Evidence — brooklyn-step-02.png](assets/brooklyn-step-02.png)

The note contains a message warning Jake that his password is weak. This provides a username and a lead for the next authentication test; it does not itself disclose the password.

![Evidence — brooklyn-step-03.png](assets/brooklyn-step-03.png)

![Evidence — brooklyn-step-04.png](assets/brooklyn-step-04.png)

### 3. Initial Access — SSH

Use the identified username, `jake`, and the password candidate list available in the lab to test SSH authentication. The original report uses Hydra with the RockYou wordlist.

![Evidence — brooklyn-step-05.png](assets/brooklyn-step-05.png)

After identifying a valid password, connect to the target over SSH and verify the account context with `whoami`. The screenshot shows a successful session as `jake`.

![Evidence — brooklyn-step-06.png](assets/brooklyn-step-06.png)

### 4. User Flag

Enumerate the user's home directories and inspect the `holt` directory, where the report locates `user.txt`. Read the file to retrieve the user flag.

![Evidence — brooklyn-step-07.png](assets/brooklyn-step-07.png)

### 5. Privilege Escalation — Sudo `less`

Check the user's sudo permissions. The report shows that `jake` can execute `/usr/bin/less` with elevated privileges without being prompted for a password.

![Evidence — brooklyn-step-08.png](assets/brooklyn-step-08.png)

Because `less` can invoke shell commands, permitting it to run as root can provide a route to a privileged shell. The GTFOBins reference documents this class of sudo abuse. In the walkthrough, the pager is opened against `/etc/profile` and its command prompt is used to launch `/bin/sh`.

![Evidence — brooklyn-step-09.png](assets/brooklyn-step-09.png)

### 6. Root Access and Root Flag

After entering the shell, verify the effective identity with `whoami`. The final screenshot shows the identity as `root` and the retrieval of `/root/root.txt`.

![Evidence — brooklyn-step-10.png](assets/brooklyn-step-10.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Anonymous FTP access exposes a credential-related note | Low | Provides information that helps target an account |
| Weak SSH password for `jake` | High | Enables unauthorized account access when combined with password guessing |
| `less` permitted through sudo | Critical | Can be abused to escape the pager and obtain root-level command execution |

## Remediation Recommendations

- Disable anonymous FTP access unless it is explicitly required.
- Restrict FTP file access and avoid storing authentication hints or sensitive operational information in publicly readable locations.
- Enforce strong, unique passwords and use multi-factor authentication for SSH where possible.
- Disable password-based SSH authentication in favor of appropriately managed keys.
- Apply rate limiting and monitoring to detect repeated authentication failures.
- Avoid granting sudo access to interactive programs such as `less` unless there is a compelling, tightly controlled requirement.
- Follow least-privilege principles and review sudoers rules regularly.
- Monitor privileged command execution and SSH authentication events.

## References

- [TryHackMe — Brooklyn Nine Nine](https://tryhackme.com/room/brooklynninenine)
- [GTFOBins — less](https://gtfobins.github.io/gtfobins/less/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Hydra — THC](https://github.com/vanhauser-thc/thc-hydra)

---

*Screenshots are embedded directly in this README using standard Markdown image syntax. All evidence images are stored in the `assets/` directory.*
