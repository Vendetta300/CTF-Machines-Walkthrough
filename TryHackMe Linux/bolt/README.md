# Bolt — TryHackMe Walkthrough

A walkthrough of the **Bolt** room on TryHackMe, covering network reconnaissance, web application enumeration, credential discovery, and authenticated remote code execution against a vulnerable Bolt CMS installation.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses and credentials are lab-specific and should not be reused elsewhere.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | [Bolt](https://tryhackme.com/room/bolt) |
| Difficulty | Easy |
| Operating System | Linux — Ubuntu (18.04-era environment, inferred from the reported service banners) |
| Machine Type | Boot2Root / Capture the Flag |
| Primary Services | SSH (22), HTTP (80), HTTP (8000) |
| Web Technology | Apache, PHP, Bolt CMS |
| CMS Version | Bolt 3.7.1 (room reference; verify against the deployed instance) |
| Main Vulnerability | Authenticated Remote Code Execution in Bolt CMS |
| Access Path | Web enumeration → exposed credentials → CMS authentication → authenticated RCE → root/flag |

### Scope

The assessment covers the exposed network services and the Bolt CMS web application. The primary attack surface is the web service on TCP port **8000**, with supporting enumeration of SSH and the HTTP service on port 80. The walkthrough focuses on identifying information disclosed by the website, authenticating to the CMS, confirming its version, and validating the known authenticated-RCE weakness in the lab environment.

### Objectives

- Enumerate open ports and identify exposed services.
- Discover web application routes and the CMS login endpoint.
- Review publicly accessible CMS content for information disclosure.
- Use the discovered lab credentials to authenticate to the CMS.
- Identify the Bolt CMS version and research the matching public vulnerability.
- Obtain command execution through the authenticated CMS exploit.
- Locate and retrieve `flag.txt`.

### Skills & Tools

`Nmap` · `Gobuster` · `Web Enumeration` · `Bolt CMS` · `Exploit-DB` · `Metasploit` · `Authenticated RCE` · `Linux`

## Attack Path Overview

```text
Network discovery
      |
      v
Identify SSH / HTTP / CMS services
      |
      v
Enumerate web content and login route
      |
      v
Find credentials in publicly accessible CMS content
      |
      v
Authenticate to Bolt CMS and identify its version
      |
      v
Match the version to the authenticated-RCE vulnerability
      |
      v
Execute the lab exploit and obtain a shell
      |
      v
Locate flag.txt
```

## Walkthrough

### 1. Network Reconnaissance

An Nmap scan identifies the target's exposed services. The supplied scan shows SSH and web services, including the Bolt CMS instance hosted on the non-standard HTTP port **8000**.

![Nmap service enumeration](assets/01.png)

**Enumeration goals:** identify the web server, note service versions, and determine which HTTP endpoint hosts the application. Keep the target address in a local variable or replace it with your current TryHackMe target IP; lab IPs change between deployments.

### 2. Web Content Enumeration

Gobuster is used to discover directories and application routes. The initial scan takes longer than expected, so the login route is also identified by manually reviewing the discovered paths and the site's own navigation/content.

![Initial Gobuster results](assets/02.png)

![Additional web path enumeration](assets/03.png)

The CMS login endpoint is available under the Bolt application path. Directory enumeration and manual browsing complement each other: a wordlist scan may miss routes, while visible links and page content can reveal useful paths directly.

### 3. Credential Discovery

The public-facing site contains posts authored by the administrator. One post discloses a username, while another contains a password intended for the IT department. This is an information-disclosure issue: authentication secrets should never be published in publicly accessible content.

![CMS page and login information](assets/04.png)

![Public post containing credential information](assets/05.png)

The administrator's profile provides the username used for the CMS account.

![Administrator profile information](assets/06.png)

> The screenshots preserve the evidence from the lab. Treat any credentials shown there as disposable CTF credentials, not as reusable passwords.

### 4. CMS Authentication and Version Identification

Navigate to the Bolt login page and authenticate using the credentials discovered during content enumeration.

![Bolt CMS login page](assets/07.png)

After authentication, inspect the administration interface and identify the installed CMS version. Version identification is important because exploit compatibility depends on the exact release and affected code path.

![Bolt CMS administration interface and version evidence](assets/08.png)

The room is built around Bolt CMS **3.7.1** and a known authenticated remote-code-execution issue affecting an earlier Bolt release. The public room description explicitly frames the challenge around authenticated RCE. Confirm the version shown by your own deployed target before selecting an exploit.

### 5. Authenticated Remote Code Execution

The original report uses a public exploit associated with the vulnerable Bolt CMS version. The exploit is run with the target URL and the credentials obtained from the CMS content. The final screenshot shows the exploit interaction and a command shell on the target.

![Authenticated Bolt CMS exploit execution](assets/09.png)

**Important validation points:**

- Confirm that the exploit targets the installed CMS version and the correct login endpoint.
- Use only the credentials and target address assigned to your TryHackMe instance.
- A successful authenticated exploit should provide command execution in the context granted by the vulnerable application; verify the effective user rather than assuming privilege level.

### 6. Flag Retrieval

After obtaining the shell, enumerate the accessible filesystem and locate `flag.txt`. The final screenshot in the supplied report records the resulting shell output and flag retrieval.

![Shell access and flag retrieval](assets/10.png)

## Security Findings

| Finding | Security impact | Recommended remediation |
|---|---|---|
| Credentials disclosed in public CMS content | Unauthorised users may obtain valid account credentials | Remove secrets from public content, rotate exposed credentials, and review access logs |
| Vulnerable/outdated CMS version | An authenticated user may exploit a known code-execution flaw | Upgrade Bolt CMS to a supported, patched release and keep dependencies current |
| High-impact CMS administrator access | Compromise of an administrator account can expose application functionality and content | Enforce unique strong passwords, MFA, least privilege, and administrative access restrictions |
| Publicly reachable administration interface | Increases exposure to credential attacks and exploitation attempts | Restrict administrative access by network policy where practical; monitor and rate-limit authentication |

## References

- [TryHackMe — Bolt room](https://tryhackme.com/room/bolt)
- [Exploit-DB — Bolt CMS 3.7.0 Authenticated Remote Code Execution (EDB-48296)](https://www.exploit-db.com/exploits/48296)
- [GTFOBins](https://gtfobins.github.io/) — general Linux binary reference (not required for the exploit path documented here)

## Notes

- This README follows the supplied DOCX walkthrough and its ten embedded screenshots.
- The Ubuntu release is described as an 18.04-era environment based on the service-banner evidence and public room references; the original report does not independently document `/etc/os-release` output.
- The original report's final section describes obtaining a root shell. Verify the effective privileges on your own instance and avoid assuming that every exploit run produces the same result across versions or configurations.
