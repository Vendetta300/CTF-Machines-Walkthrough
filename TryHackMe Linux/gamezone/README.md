# GameZone — TryHackMe Walkthrough

A walkthrough of the **GameZone** room on TryHackMe, covering network reconnaissance, web directory enumeration, SQL injection authentication bypass, UNION-based SQL injection to enumerate database tables and recover password hashes, and SSH access using the recovered credentials. The walkthrough then explores two privilege-escalation paths: membership in the `lxd` group and an internally exposed Webmin 1.580 service reached through SSH port forwarding, followed by exploitation of CVE-2012-2982 to obtain root access.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, credentials, hashes, callback addresses, and recovered flags are lab-specific and must not be reused elsewhere.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | GameZone |
| Difficulty | Easy |
| Operating System | Linux — Ubuntu (the report identifies Ubuntu 16.04.6 LTS after SSH access) |
| Machine Type | Boot2Root |
| Primary Services | SSH (22), HTTP (80); Webmin (10000, localhost-only) |
| Web Application | Game Zone Portal |
| Main Vulnerabilities | SQL injection, weak/recoverable password hash, LXD group privilege escalation, vulnerable Webmin 1.580 (CVE-2012-2982) |
| Initial Access | SQL injection → recovered credentials → SSH as `agent47` |
| Privilege Escalation | LXD group; alternative Webmin exploit through SSH tunnel |
| Final Access | Root |

## Scope

The assessment covers the externally exposed SSH and HTTP services, the Game Zone web portal's login and search functionality, database enumeration through SQL injection, credential recovery, and local privilege-escalation opportunities. The report documents two root-access routes: abusing LXD group membership and forwarding the internally listening Webmin service to the attacking machine before exploiting the vulnerable Webmin version.

## Objectives

- Enumerate exposed ports and identify running services.
- Discover web directories and application endpoints.
- Test the login form for SQL injection authentication bypass.
- Enumerate SQL query column counts and identify injectable output columns.
- Enumerate database tables and the `users` table columns.
- Extract and crack the stored password hash.
- Authenticate to the target over SSH as `agent47`.
- Retrieve the user flag.
- Enumerate local groups and identify the LXD privilege-escalation vector.
- Inspect listening services and identify the localhost-only Webmin service.
- Use SSH local port forwarding to access Webmin.
- Identify the Webmin version and assess CVE-2012-2982 in the lab.
- Obtain root access and retrieve the root flag.

## Skills & Tools

`Nmap` · `Gobuster` · `Burp Suite` · `SQL Injection` · `UNION SELECT` · `information_schema` · `Hash Cracking` · `SSH` · `LXD` · `SSH Port Forwarding` · `Webmin` · `CVE-2012-2982` · `Netcat`

## Attack Path

```text
Network reconnaissance
        |
        v
HTTP directory enumeration
        |
        v
SQL injection authentication bypass
        |
        v
UNION-based SQL injection
        |
        v
Enumerate database tables and users columns
        |
        v
Extract username and password hash
        |
        v
Crack hash and recover credentials
        |
        v
SSH access as agent47
        |
        +-------------------------------+
        |                               |
        v                               v
Enumerate local groups            Inspect listening ports
        |                               |
        v                               v
LXD group membership              Webmin on localhost:10000
        |                               |
        v                               v
LXD-based root path               SSH local port forwarding
                                        |
                                        v
                                  Webmin 1.580
                                        |
                                        v
                                  CVE-2012-2982
                                        |
                                        v
                                      Root
```

## Walkthrough

### 1. Network Reconnaissance

Start with an Nmap scan to identify open ports, service versions, and default-script output. The report identifies SSH on port `22` and HTTP on port `80`.

**Nmap command:**

```bash
nmap -sC -sV -p- <TARGET_IP>
```

![GameZone evidence 01](assets/gamezone-step-01.png)

### 2. Web Directory Enumeration

Enumerate the web server for hidden directories and application endpoints. The report uses Gobuster and identifies `/images/` and `/server-status`.

**Gobuster command:**

```bash
gobuster dir -u http://<TARGET_IP>/ -w <WORDLIST_PATH>
```

![GameZone evidence 02](assets/gamezone-step-02.png)

### 3. SQL Injection Authentication Bypass

The Game Zone portal includes a login form. The report sends the login request to Burp Suite Intruder and tests SQL injection payloads against the authentication parameters. URL-encoding options are checked so the payload is transmitted as intended.

The successful test produces an HTTP `302` redirect, indicating that the authentication flow accepted the request and redirected the client.

![GameZone evidence 03](assets/gamezone-step-03.png)

Send the successful request to Burp Repeater and open the resulting session in a browser. The report shows that this reaches the Game Zone portal, including its game-review search field.

![GameZone evidence 04](assets/gamezone-step-04.png)

### 4. Identify SQL Injection in the Search Function

Submit a test payload through the game-review search field. The application returns a SQL error, indicating that the search value is being incorporated into a database query in an unsafe way.

Begin by determining the number of columns returned by the original query. The report tests `NULL` values and finds that three columns are required.

**Column-count test:**

```sql
' UNION SELECT NULL,NULL,NULL -- -
```

Then use numeric values to identify which columns are reflected in the page output:

```sql
' UNION SELECT 1,2,3 -- -
```

The report observes the numeric values in the rendered result. Changing the second and third values confirms that these positions are reflected and can be used to display extracted data.

![GameZone evidence 05](assets/gamezone-step-05.png)

### 5. Enumerate Database Tables

Use the reflected column to query `information_schema.tables` and enumerate database table names.

**Table enumeration payload:**

```sql
' UNION SELECT 1,table_name,5 FROM information_schema.tables -- -
```

The output includes an application table named `users`, which becomes the focus of the next step.

![GameZone evidence 06](assets/gamezone-step-06.png)

### 6. Enumerate the `users` Table

Query `information_schema.columns` to identify the columns in the `users` table.

**Column enumeration payload:**

```sql
' UNION SELECT 1,column_name,5 FROM information_schema.columns WHERE table_name='users'-- -
```

The report identifies the `username` and `pwd` fields.

![GameZone evidence 07](assets/gamezone-step-07.png)

Use `group_concat()` to return the username and password hash together in a single reflected result.

**Credential extraction payload:**

```sql
' UNION SELECT 1,group_concat(username,' ',pwd),5 FROM users-- -
```

The returned data contains the `agent47` account and its stored password hash.

![GameZone evidence 08](assets/gamezone-step-08.png)

### 7. Crack the Password Hash

The report submits the extracted hash to a password-hash cracking service and recovers the password used for the `agent47` account. Keep recovered lab credentials out of public write-ups where possible; the important security finding is that a weak password hash was recoverable through SQL injection.

![GameZone evidence 09](assets/gamezone-step-09.png)

### 8. SSH Initial Access

Use the recovered credentials to connect to the target over SSH.

```bash
ssh agent47@<TARGET_IP>
```

Verify the current account and system context after login:

```bash
whoami
id
```

The report confirms access as `agent47` on Ubuntu 16.04.6 LTS.

![GameZone evidence 10](assets/gamezone-step-10.png)

### 9. Retrieve the User Flag

List the files in the user's home directory and read `user.txt`.

```bash
ls -la
cat user.txt
```

![GameZone evidence 11](assets/gamezone-step-11.png)

### 10. Privilege Escalation Path One — LXD Group

The report runs LinPEAS to enumerate potential privilege-escalation paths. Its output identifies the `lxd` group as a relevant vector.

![GameZone evidence 12](assets/gamezone-step-12.png)

Users who belong to the `lxd` group may be able to control LXD containers. In a vulnerable or misconfigured setup, this can provide a route to mount host filesystems inside a privileged container and access host data. Validate the installed LXD configuration and group membership before attempting this path.

**Check group membership:**

```bash
id
groups
```

The report demonstrates an LXD-based privilege-escalation route and obtains a root context, then reads the root flag.

![GameZone evidence 13](assets/gamezone-step-13.png)

### 11. Identify the Internal Webmin Service

The report also investigates another route to root. It checks listening network sockets and finds a service listening on port `10000` on all local interfaces, while that port is not exposed through the target's external scan.

**Inspect listening services:**

```bash
netstat -ano
```

The report identifies the service as Webmin and uses SSH local port forwarding to access it from the attacking machine.

![GameZone evidence 14](assets/gamezone-step-14.png)

### 12. Forward Webmin Through SSH

Create a local SSH tunnel that forwards a port on the attacking machine to the target's loopback Webmin service.

**SSH local port forwarding:**

```bash
ssh -L 10000:127.0.0.1:10000 agent47@<TARGET_IP>
```

With the SSH session active, open the forwarded service locally:

```text
http://127.0.0.1:10000/
```

The report authenticates to Webmin using the recovered account credentials and identifies the installed version as **Webmin 1.580**.

![GameZone evidence 15](assets/gamezone-step-15.png)

### 13. Webmin 1.580 — CVE-2012-2982

The report references a proof of concept for **CVE-2012-2982**, a Webmin vulnerability affecting older versions. The cited exploit is from John Hammond's repository:

[JohnHammond/CVE-2012-2982](https://github.com/JohnHammond/CVE-2012-2982)

Confirm the target version and review the exploit's usage instructions before running it. The proof of concept and callback settings are specific to the lab environment.

![GameZone evidence 16](assets/gamezone-step-16.png)

### 14. Start the Listener and Run the Exploit

The report configures a Netcat listener on port `4444` before launching the Webmin exploit.

**Netcat listener:**

```bash
nc -nvlp 4444
```

Run the proof of concept using the target's forwarded Webmin endpoint, the recovered lab account, and your attacking machine's reachable callback address. Use the exact argument order documented by the checked-out exploit version rather than assuming that all copies use identical syntax.

```bash
python <CVE-2012-2982_SCRIPT> --help
```

![GameZone evidence 17](assets/gamezone-step-17.png)

The report shows the exploit being launched and a reverse-shell connection arriving at the listener.

![GameZone evidence 18](assets/gamezone-step-18.png)

### 15. Verify Root Access and Retrieve the Root Flag

Once the callback shell is established, verify the effective identity and read the root flag.

```bash
whoami
cat /root/root.txt
```

The final screenshot shows the shell running as `root` and the root flag being retrieved.

![GameZone evidence 19](assets/gamezone-step-19.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| SQL injection in the login flow | High | Allows authentication bypass or manipulation of the underlying query |
| UNION-based SQL injection in the search function | Critical | Exposes database metadata and user credential hashes |
| Weak password recoverable from the extracted hash | High | Enables SSH access using the compromised account |
| Membership in the `lxd` group | Critical | May allow a user to control privileged containers and access host resources |
| Internally exposed, outdated Webmin 1.580 | High | Provides an additional attack surface reachable through local access or tunnelling |
| CVE-2012-2982 in Webmin | Critical | Can allow privileged command execution in the affected configuration |

## Remediation Recommendations

- Use parameterized queries and prepared statements for every database operation.
- Validate and constrain user input; do not concatenate untrusted values into SQL statements.
- Apply least-privilege database accounts and prevent application users from querying unnecessary schema metadata.
- Store passwords using a modern, slow password-hashing algorithm such as Argon2id or bcrypt with appropriate parameters.
- Enforce strong, unique credentials and multi-factor authentication where supported.
- Review group membership and remove users from `lxd` unless container administration is required.
- Restrict LXD socket and group access to trusted administrators.
- Upgrade Webmin to a supported, patched version and remove vulnerable legacy services.
- Bind administrative services to the required interface only and protect them with network access controls.
- Monitor authentication activity, SQL errors, privileged container operations, and administrative service access.

## References

- [TryHackMe — GameZone](https://tryhackme.com/room/gamezone)
- [OWASP — SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster](https://github.com/OJ/gobuster)
- [LXD Documentation](https://documentation.ubuntu.com/lxd/)
- [John Hammond — CVE-2012-2982 Proof of Concept](https://github.com/JohnHammond/CVE-2012-2982)
- [NVD — CVE-2012-2982](https://nvd.nist.gov/vuln/detail/CVE-2012-2982)

---

*All 31 screenshots are embedded directly in this README using standard Markdown image syntax. Evidence images are stored in `assets/` and follow their order in the original DOCX. Commands and SQL payloads are provided as copyable code blocks where the report supports an accurate transcription; environment-specific values use placeholders.*
