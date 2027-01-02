# StreamIO — Hack The Box Walkthrough

A walkthrough of the **StreamIO** machine on Hack The Box, covering Windows Active Directory reconnaissance, subdomain discovery, web enumeration, SQL injection, credential recovery, authenticated application access, PHP source disclosure, remote code execution, Windows shell access, database connection-string discovery, credential reuse, Firefox credential recovery, BloodHound analysis, Active Directory object ownership, LAPS password retrieval and domain privilege escalation.

The initial scan identifies a Windows Server environment exposing web services and Active Directory-related ports. Subdomain enumeration reveals the `streamio.htb` application. The site contains a movie-search feature that is vulnerable to SQL injection. The injection reveals the SQL Server version, database name, table names and user records. Password hashes recovered from the user table are analysed offline; one recovered credential pair grants access to the web application.

The authenticated user can reach an administrative movie-management area. Parameter fuzzing identifies a `debug` behaviour, and PHP stream-wrapper techniques expose application source code. The source reveals that a POST parameter named `include` is read using `file_get_contents()` and passed to `eval()`, creating a remote-code-execution path. The walkthrough uses this behaviour to obtain a shell.

After obtaining a shell, the application files reveal SQL Server connection details. The locally installed SQL command-line utility is used to query the application database and retrieve additional user/hash records. Recovered credentials enable access as `nikk37`. That account's Firefox profile contains stored login information, which is decrypted and inspected. Further credential testing and BloodHound collection identify an ownership relationship: `JDGODD@STREAMIO.HTB` can modify the owner of the `CORE STAFF@STREAMIO.HTB` group.

The walkthrough uses that ownership relationship to gain the ability to change group membership. The `CORE STAFF` group has permission to read the Local Administrator Password Solution (LAPS) password for the domain controller computer account. The LAPS password is retrieved from Active Directory and used to obtain administrative access to the domain controller.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target IP addresses, domain names, usernames, passwords, hashes, database contents, certificates and flags are lab-specific. Credentials, hashes, LAPS passwords and flag values are intentionally redacted from this README.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | StreamIO |
| Operating System | Windows Server 2019 |
| Domain | `streamio.htb` |
| Domain Controller | `DC.STREAMIO.HTB` |
| Web Application | StreamIO movie-streaming site |
| Database | Microsoft SQL Server 2019 Express |
| Primary Services | HTTP/HTTPS, SMB, LDAP, Kerberos, WinRM |
| Initial Enumeration | Nmap, subdomain enumeration, Gobuster |
| Initial Access | SQL injection and recovered application credentials |
| Web Exploitation | PHP source disclosure and unsafe include/eval behaviour |
| Privilege Escalation | BloodHound ownership relationship and LAPS |
| Tools | Nmap, Gobuster, Burp Suite, SQLMap/manual SQLi, Hashcat, PowerShell, SQLCMD, Evil-WinRM, Firefox credential tools, BloodHound, PowerView, LDAP utilities |
| Final Access | Domain controller administrator |

## Scope

The assessment covers network and subdomain discovery, web application enumeration, SQL injection, database schema and user enumeration, password-hash analysis, authenticated application access, administrative functionality, parameter fuzzing, PHP source disclosure, remote code execution, Windows shell access, SQL Server enumeration, credential reuse, Firefox stored credential recovery, Active Directory relationship analysis, group ownership modification, LAPS enumeration and administrative access.

## Objectives

- Identify the exposed services and Windows domain.
- Discover the StreamIO subdomain and enumerate its web application.
- Identify and validate the SQL injection vulnerability.
- Enumerate the SQL Server version, database, tables and user records.
- Recover and test application credentials.
- Access the administrative movie-management functionality.
- Discover the PHP include parameter and understand its unsafe implementation.
- Obtain a shell through the vulnerable include/eval behaviour.
- Inspect application files for database connection information.
- Query the local SQL Server database and retrieve further account data.
- Recover additional credentials and access the `nikk37` account.
- Inspect and decrypt Firefox-stored credentials in the lab.
- Use BloodHound to identify the ownership relationship affecting `CORE STAFF`.
- Modify group membership through the discovered ownership rights.
- Read the domain controller's LAPS password through the resulting group permissions.
- Use the LAPS credential to obtain administrative access.

## Skills & Tools

`Nmap` · `Subdomain Enumeration` · `Gobuster` · `Burp Suite` · `SQL Injection` · `Microsoft SQL Server` · `Hashcat` · `PHP Wrappers` · `Remote Code Execution` · `PowerShell` · `SQLCMD` · `Evil-WinRM` · `Firefox Credential Recovery` · `BloodHound` · `PowerView` · `Active Directory ACLs` · `LAPS`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Subdomain discovery: streamio.htb
        |
        v
Web and directory enumeration
        |
        v
SQL injection in movie search
        |
        v
Enumerate SQL Server, database, tables and users
        |
        v
Extract password hashes and analyse offline
        |
        v
Authenticate to StreamIO application
        |
        v
Access admin movie-management area
        |
        v
Fuzz parameters and identify debug behaviour
        |
        v
PHP source disclosure
        |
        v
Unsafe include -> file_get_contents() -> eval()
        |
        v
Remote shell as web application identity
        |
        v
Inspect PHP files and SQL Server connection details
        |
        v
Query application database with SQLCMD
        |
        v
Recover additional credentials
        |
        v
Access as nikk37 and inspect Firefox profile
        |
        v
Recover stored credentials
        |
        v
BloodHound: WriteOwner over CORE STAFF
        |
        v
Take ownership / modify group membership
        |
        v
CORE STAFF can read LAPS password for DC.STREAMIO.HTB
        |
        v
Retrieve LAPS password from Active Directory
        |
        v
Domain controller administrator access
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -p- -T4 -A <TARGET_IP>
```

The initial scan identifies a Windows Server environment with web services and Active Directory-related services. Record the domain information and service versions for later enumeration.

![StreamIO evidence 01 — Nmap service and version scan](assets/streamio-stage-01.png)

![StreamIO evidence 02 — Domain and service details](assets/streamio-stage-02.png)

## Subdomain and Web Enumeration

### 2. Enumerate Subdomains

Perform subdomain enumeration against the discovered domain. The source screenshots show the results used to identify the StreamIO application host.

Add the discovered hostnames to the local hosts file as appropriate for the lab:

```text
<TARGET_IP>  streamio.htb
<TARGET_IP>  <DISCOVERED_SUBDOMAIN>
```

![StreamIO evidence 03 — Subdomain enumeration](assets/streamio-stage-03.png)

### 3. Review the Web Services

The primary web service displays the default IIS landing page, while the discovered HTTPS subdomain hosts the StreamIO movie-streaming application.

![StreamIO evidence 04 — IIS web service](assets/streamio-stage-04.png)

![StreamIO evidence 05 — StreamIO application landing page](assets/streamio-stage-05.png)

### 4. Enumerate Web Directories

Use Gobuster to discover application paths:

```bash
gobuster dir \
  -u https://streamio.htb/ \
  -w <WORDLIST> \
  -k
```

Review the discovered directories and endpoints. The screenshots show the directory enumeration results and the login page found during application exploration.

![StreamIO evidence 06 — Gobuster directory enumeration](assets/streamio-stage-06.png)

![StreamIO evidence 07 — Discovered application paths](assets/streamio-stage-07.png)

![StreamIO evidence 08 — Login page](assets/streamio-stage-08.png)

## SQL Injection and Database Enumeration

### 5. Identify the Application's Defensive Behaviour

The movie-search field reacts to SQL-like input with a temporary session block. The application displays a message indicating that malicious activity has been detected and the session is blocked for five minutes. This suggests an application-level filtering or WAF-like control, but does not prove that the input is safe.

![StreamIO evidence 09 — Temporary block after suspicious input](assets/streamio-stage-09.png)

### 6. Identify the SQL Server Version

Further testing of the search functionality reveals a SQL injection path. The source screenshot shows the database version information returned by the application: Microsoft SQL Server 2019 Express on Windows Server 2019.

![StreamIO evidence 10 — SQL Server version disclosure](assets/streamio-stage-10.png)

### 7. Identify the Database

Continue the SQL injection enumeration to identify the application database. The screenshots show the database name returned by the injected query.

![StreamIO evidence 11 — Database name enumeration](assets/streamio-stage-11.png)

### 8. Enumerate Database Tables

Enumerate the tables in the application database. The source document identifies the `movies` and `users` tables.

![StreamIO evidence 12 — Database table enumeration](assets/streamio-stage-12.png)

### 9. Enumerate the Users Table

Inspect the columns in the `users` table. The screenshots show fields including the user ID, staff indicator, password hash and username.

![StreamIO evidence 13 — Users table column enumeration](assets/streamio-stage-13.png)

### 10. Extract User Records and Password Hashes

The next query retrieves user records and password hashes. The screenshots show the returned usernames and corresponding hash material. Treat this output as sensitive authentication data.

![StreamIO evidence 14 — User records and hash extraction](assets/streamio-stage-14.png)

![StreamIO evidence 15 — Extracted user/hash data](assets/streamio-stage-15.png)

### 11. Analyse the Password Hashes

Prepare the extracted hashes for offline analysis and use Hashcat with the correct mode for the hash format:

```bash
hashcat -m <HASH_MODE> <HASH_FILE> <WORDLIST>
```

The screenshots show the recovered username/password candidates. One credential pair is accepted by the web application; the other recovered values should not be assumed to work without validation.

![StreamIO evidence 16 — Preparing extracted hashes](assets/streamio-stage-16.png)

![StreamIO evidence 17 — Hashcat output](assets/streamio-stage-17.png)

![StreamIO evidence 18 — Recovered credential candidates](assets/streamio-stage-18.png)

### 12. Validate Application Credentials

The walkthrough tests the recovered credentials against the StreamIO login form. Only one of the recovered credential pairs works for the site.

![StreamIO evidence 19 — Testing recovered credentials](assets/streamio-stage-19.png)

## Authenticated Application Enumeration

### 13. Access the Administrative Area

After authenticating, the user can access the administrative movie-management page. The source screenshots show the admin panel and its user-management, staff-management, movie-management and messaging sections.

![StreamIO evidence 20 — Movie management page](assets/streamio-stage-20.png)

![StreamIO evidence 21 — StreamIO admin panel](assets/streamio-stage-21.png)

### 14. Fuzz the Application Parameters

Use Burp Suite to inspect and fuzz the parameters used by the administrative endpoints. The walkthrough identifies a `debug` parameter that returns an error message and provides a useful lead for source-code inspection.

![StreamIO evidence 22 — Parameter fuzzing](assets/streamio-stage-22.png)

### 15. Inspect the Debug Behaviour

The application responds to the debug parameter with a developer-oriented error. The screenshot shows the response from this behaviour.

![StreamIO evidence 23 — Debug parameter response](assets/streamio-stage-23.png)

### 16. Disclose PHP Source Code

Because the application is written in PHP, PHP stream-wrapper behaviour can be used to inspect source code through the vulnerable file inclusion functionality. The walkthrough retrieves the source of the administrative `master.php` page and decodes the returned content.

![StreamIO evidence 24 — PHP source disclosure](assets/streamio-stage-24.png)

![StreamIO evidence 25 — Encoded PHP source output](assets/streamio-stage-25.png)

![StreamIO evidence 26 — Decoded PHP source](assets/streamio-stage-26.png)

### 17. Identify the Unsafe Include and Evaluation Logic

The source code reveals a POST parameter named `include`. When the parameter is set to a value other than the expected index page, the application reads the supplied resource using `file_get_contents()` and passes the returned content to `eval()`.

This is a critical remote-code-execution vulnerability: attacker-controlled content is evaluated as PHP code by the application.

The source screenshot shows the relevant logic:

```php
if (isset($_POST['include'])) {
    if ($_POST['include'] != "index.php") {
        eval(file_get_contents($_POST['include']));
    } else {
        echo "ERROR";
    }
}
```

![StreamIO evidence 27 — Unsafe include and eval implementation](assets/streamio-stage-27.png)

## Shell Access

### 18. Prepare a Test Payload and Local HTTP Server

The walkthrough hosts a PHP payload from the attacker machine using a simple HTTP server:

```bash
python3 -m http.server 80
```

The screenshot shows the server receiving a request for the hosted PHP file.

![StreamIO evidence 28 — Hosting the PHP payload](assets/streamio-stage-28.png)

### 19. Modify the Request in Burp Suite

Capture the application request in Burp Suite and change it to a POST request containing the vulnerable `include` parameter. In the authorised lab, the parameter is pointed to the hosted PHP payload.

![StreamIO evidence 29 — Modified POST request and include parameter](assets/streamio-stage-29.png)

### 20. Obtain a Shell

The source walkthrough uses the unsafe evaluation behaviour to execute commands and establish a reverse shell. The screenshots show the command execution and the resulting Windows PowerShell session.

![StreamIO evidence 30 — Remote command execution](assets/streamio-stage-30.png)

![StreamIO evidence 31 — PowerShell shell as the web application identity](assets/streamio-stage-31.png)

## Application Database and Additional Credentials

### 21. Inspect Application Files

With a shell on the host, inspect the PHP application files. The source document identifies connection strings in the application code, including SQL Server connection details and database credentials.

![StreamIO evidence 32 — Application PHP files and connection details](assets/streamio-stage-32.png)

![StreamIO evidence 33 — Database connection information in index.php](assets/streamio-stage-33.png)

### 22. Query the Local SQL Server

The host has the SQL Server command-line utility installed. The walkthrough uses it to query the application's database and retrieve further user records.

The source screenshots show queries against the application's database metadata and user table. Keep recovered credentials and hashes private.

![StreamIO evidence 34 — SQLCMD database queries](assets/streamio-stage-34.png)

![StreamIO evidence 35 — Retrieved user records](assets/streamio-stage-35.png)

### 23. Crack the Additional Hashes

Analyse the additional password hashes using Hashcat:

```bash
hashcat -m <HASH_MODE> <HASH_FILE> <WORDLIST>
```

The screenshots show the recovered account information. One of the resulting credentials is used to authenticate as `nikk37`.

![StreamIO evidence 36 — Additional hash analysis](assets/streamio-stage-36.png)

### 24. Authenticate as nikk37

Test the recovered credential against the available remote management service. The walkthrough establishes an Evil-WinRM session as `nikk37`.

![StreamIO evidence 37 — Evil-WinRM access as nikk37](assets/streamio-stage-37.png)

![StreamIO evidence 38 — nikk37 user profile enumeration](assets/streamio-stage-38.png)

### 25. Locate the Firefox Profile

Enumeration of the `nikk37` profile reveals a Firefox profile containing browser data, including the files used to store saved logins.

![StreamIO evidence 39 — Firefox profile directory](assets/streamio-stage-39.png)

### 26. Identify Stored Login Data

The Firefox profile contains files such as `logins.json` and `key4.db`. These files are used by Firefox to store saved login records and the associated key material.

![StreamIO evidence 40 — Firefox profile and credential database files](assets/streamio-stage-40.png)

### 27. Decrypt the Stored Firefox Credentials

The walkthrough retrieves the Firefox login database and associated key database, then uses an appropriate Firefox credential recovery tool to decrypt the saved entries. The screenshot shows recovered login records for services associated with the StreamIO environment.

Treat browser profile data as highly sensitive. Do not publish recovered passwords or tokens.

![StreamIO evidence 41 — Firefox credential recovery](assets/streamio-stage-41.png)

### 28. Test the Recovered Credentials

The recovered credentials are tested against the available remote management service. The screenshots show the account checks and the subsequent failed remote shell attempt for one candidate, which motivates further Active Directory enumeration.

![StreamIO evidence 42 — Credential validation and service access checks](assets/streamio-stage-42.png)

## BloodHound and Active Directory Privilege Escalation

### 29. Collect Active Directory Data

Run BloodHound's Python collector with the available domain account:

```bash
bloodhound-python \
  -d streamio.htb \
  -u '<USERNAME>' \
  -p '<PASSWORD>' \
  -dc <DOMAIN_CONTROLLER> \
  -c All
```

The source screenshots show the collection process and domain information being gathered.

![StreamIO evidence 43 — BloodHound Python collection](assets/streamio-stage-43.png)

### 30. Identify the WriteOwner Relationship

BloodHound identifies that `JDGODD@STREAMIO.HTB` has the `WriteOwner` right over the `CORE STAFF@STREAMIO.HTB` group.

The `WriteOwner` permission allows a principal to change the owner of the target object. An object owner can generally modify the object's discretionary access control list (DACL), which can then be used to grant additional rights. In this walkthrough, the relationship is used to obtain the ability to modify membership of the `CORE STAFF` group.

![StreamIO evidence 44 — BloodHound WriteOwner relationship](assets/streamio-stage-44.png)

![StreamIO evidence 45 — BloodHound WriteOwner explanation](assets/streamio-stage-45.png)

### 31. Change Group Ownership and Membership

The walkthrough uses PowerView to work with the group ownership and membership relationship. The source screenshots show the PowerView script being transferred and the relevant ownership and group-management operations.

The exact commands and credential values are environment-specific; do not reuse them outside the authorised lab.

![StreamIO evidence 46 — PowerView and group ownership operations](assets/streamio-stage-46.png)

![StreamIO evidence 47 — Group membership and account information](assets/streamio-stage-47.png)

### 32. Identify the LAPS Read Permission

BloodHound's help information shows that members of `CORE STAFF@STREAMIO.HTB` can read the Local Administrator Password Solution (LAPS) password for the domain controller computer account `DC.STREAMIO.HTB`.

The password is stored in the confidential Active Directory attribute `ms-Mcs-AdmPwd` in this lab. The screenshots show the permission explanation and the LDAP query used to retrieve the value.

![StreamIO evidence 48 — ReadLAPSPassword relationship](assets/streamio-stage-48.png)

### 33. Retrieve the LAPS Password

After obtaining the required group membership, query Active Directory for the domain controller's LAPS attribute. The source screenshot shows the returned `ms-Mcs-AdmPwd` value.

The actual password is intentionally redacted from this README.

![StreamIO evidence 49 — LDAP query for the LAPS attribute](assets/streamio-stage-49.png)

![StreamIO evidence 50 — LAPS password attribute output](assets/streamio-stage-50.png)

## Domain Controller Access and Root Flag

### 34. Authenticate with the LAPS Credential

Use the retrieved LAPS password to authenticate to the domain controller's administrative account through the available remote management service. The screenshot shows the resulting administrative session and identity verification.

![StreamIO evidence 51 — Domain controller administrative access](assets/streamio-stage-51.png)

### 35. Locate the Root Flag

Navigate to the relevant user's Desktop and locate `root.txt`. The final screenshot shows the root flag file and its retrieval from the administrative session. The flag value is intentionally omitted.

![StreamIO evidence 52 — Root flag file location](assets/streamio-stage-52.png)

![StreamIO evidence 53 — Root flag retrieval](assets/streamio-stage-53.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| SQL injection in movie search | Critical | Enables database enumeration and credential hash extraction |
| Weak/recoverable application passwords | High | Allows authenticated access and credential reuse |
| Administrative functionality exposed to a normal application user | High | Expands the attack surface after login |
| PHP source disclosure | High | Reveals application logic and sensitive implementation details |
| User-controlled include passed to `eval()` | Critical | Enables server-side code execution |
| Database connection details stored in application files | High | Exposes database credentials and enables further enumeration |
| Reusable credentials and browser-stored passwords | High | Enables lateral movement between application and domain accounts |
| WriteOwner over CORE STAFF group | High | Allows ownership changes and subsequent modification of group permissions |
| CORE STAFF can read domain controller LAPS password | Critical | Exposes the local administrator credential for the domain controller |
| LAPS credential enables administrative access | Critical | Results in domain controller compromise |

## Remediation Recommendations

- Use parameterised SQL queries and prepared statements for all database access.
- Apply server-side input validation and context-aware output encoding.
- Do not rely on keyword filters or temporary blocking as the primary SQL injection defence.
- Ensure database accounts use least privilege and cannot access unrelated schemas or sensitive tables.
- Store application secrets in a dedicated secrets manager rather than source files.
- Remove unnecessary debug functionality and avoid exposing detailed application errors.
- Never pass user-controlled data to `eval()`.
- Avoid dynamic file inclusion based on user-controlled parameters; use strict server-side allow-lists.
- Restrict administrative application functions to appropriately authorised roles.
- Use unique passwords and prevent credential reuse between web applications, Windows accounts and administrative services.
- Protect browser profiles and saved credentials, especially on shared or privileged endpoints.
- Audit `WriteOwner`, `GenericAll`, `GenericWrite` and other high-impact Active Directory permissions.
- Restrict group ownership changes to trusted administrative principals.
- Review group membership and delegated permissions regularly.
- Restrict access to LAPS password attributes to explicitly authorised administrators.
- Prefer Windows LAPS where supported and plan migration from legacy Microsoft LAPS.
- Monitor reads of LAPS password attributes and changes to privileged group membership.
- Use separate privileged accounts and privileged access workstations.
- Rotate credentials and invalidate exposed secrets after a compromise.
- Monitor suspicious remote PowerShell, WinRM and other lateral-movement activity.

## References

- [Hack The Box](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster](https://github.com/OJ/gobuster)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [Hashcat](https://hashcat.net/hashcat/)
- [PHP — Stream Wrappers](https://www.php.net/manual/en/wrappers.php)
- [PHP — eval](https://www.php.net/manual/en/function.eval.php)
- [Microsoft — SQL Server Documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
- [PowerView](https://github.com/PowerShellMafia/PowerSploit)
- [Microsoft — Windows LAPS Overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)

---

*All 53 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX order. They cover Nmap and subdomain enumeration; IIS and StreamIO web pages; directory enumeration; SQL injection and database discovery; user/hash extraction and Hashcat; authenticated admin access; parameter fuzzing and PHP source disclosure; unsafe include/eval logic; payload hosting and shell access; application connection strings and SQLCMD queries; additional credential recovery; nikk37 profile enumeration; Firefox credential recovery; BloodHound collection and WriteOwner analysis; PowerView group ownership and membership operations; LAPS permission discovery and retrieval; and administrative access with root flag retrieval. Passwords, hashes, LAPS values and flag values are not reproduced in this README.*
