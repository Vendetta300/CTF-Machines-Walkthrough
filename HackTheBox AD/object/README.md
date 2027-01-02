# Object — Hack The Box Walkthrough

A walkthrough of the **Object** machine on Hack The Box, covering web reconnaissance, Jenkins enumeration, authenticated Jenkins job creation, Windows command execution through a Freestyle project, recovery of Jenkins credential-store material, offline credential decryption, WinRM access, and Active Directory privilege escalation through a sequence of delegated rights.

The initial Nmap scan identifies two web services. Port 80 hosts a “Mega Engines” website, while port 8080 exposes a Jenkins instance. The Jenkins registration page allows a user account to be created. The installed Jenkins version is not exploited through a known version-specific vulnerability; instead, the walkthrough creates a Freestyle project and configures a Windows batch build. Because the build runs with the Jenkins service's privileges, it provides command execution on the host.

The Jenkins workspace and user directories expose credential-store artifacts. The walkthrough retrieves the Jenkins credential data and the required key files (`credentials.xml`, `master.key`, `hudson.util.Secret` and `config.xml`) and uses the `jenkins-credentials-decryptor` project to recover a stored credential. This provides an initial WinRM session as `oliver`.

Active Directory enumeration with SharpHound and BloodHound reveals a privilege path: Oliver has `ForceChangePassword` over Smith; Smith has `GenericWrite` over Maria; and Maria has `WriteOwner` over the `Domain Admins` group. The walkthrough changes Smith's password, uses the GenericWrite relationship to run a command in Maria's context and inspect Maria's files, and discovers `Engines.xls` containing Maria's credentials. After authenticating as Maria, the `WriteOwner` relationship is used to take ownership of the `Domain Admins` group, grant the required rights, and add Maria to the group. A fresh WinRM session then provides Administrator-level access and the root flag.

> **Disclaimer:** This walkthrough is for the intentionally vulnerable Hack The Box lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, usernames, passwords, hashes, credential-store files and flags are lab-specific. Sensitive values are represented by placeholders and should never be committed to a public repository.

## Machine Information

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Object |
| Difficulty | Medium |
| Operating System | Windows Server 2019 |
| Initial Services | HTTP (80), Jenkins (8080) |
| Initial Access | Jenkins Freestyle build command execution |
| Initial User | `oliver` |
| Credential Recovery | Jenkins credential-store decryption |
| Active Directory | `OBJECT.LOCAL` |
| Privilege Escalation | `ForceChangePassword` → `GenericWrite` → `WriteOwner` |
| Tools | Nmap, Feroxbuster, Jenkins, Evil-WinRM, SharpHound, BloodHound, PowerView, Jenkins Credentials Decryptor |
| Final Access | Domain Administrator |

## Scope

The assessment covers port and service discovery, web enumeration, Jenkins registration, Jenkins project and build configuration, Windows command execution through Jenkins, discovery and extraction of Jenkins credential-store files, offline credential decryption, WinRM access, local and domain enumeration, BloodHound collection and analysis, delegated Active Directory permissions, user password modification, access to Maria's files, credential discovery in an Excel workbook, ownership modification of the Domain Admins group, group membership modification, and final administrative access.

## Objectives

- Identify the exposed web services.
- Enumerate the Jenkins instance on port 8080.
- Create a Jenkins account and a Freestyle project.
- Configure a build that runs a Windows command.
- Enumerate Jenkins workspace and user data.
- Locate Jenkins credential-store files and key material.
- Decrypt the stored credential using the referenced tool.
- Establish WinRM access as Oliver.
- Collect Active Directory data with SharpHound and analyse it in BloodHound.
- Identify the `ForceChangePassword`, `GenericWrite` and `WriteOwner` relationships.
- Change Smith's password using the delegated permission.
- Use Smith's rights over Maria to inspect Maria's files.
- Find Maria's credentials in `Engines.xls`.
- Authenticate as Maria.
- Take ownership of the `Domain Admins` group and add Maria to it.
- Reconnect and retrieve the root flag.

## Skills & Tools

`Nmap` · `Feroxbuster` · `Jenkins` · `Freestyle Project` · `Windows Batch` · `Jenkins Credential Store` · `jenkins-credentials-decryptor` · `Evil-WinRM` · `PowerShell` · `SharpHound` · `BloodHound` · `PowerView` · `Active Directory ACLs` · `ForceChangePassword` · `GenericWrite` · `WriteOwner`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Discover HTTP (80) and Jenkins (8080)
        |
        v
Create Jenkins account
        |
        v
Create Freestyle project and configure Windows build
        |
        v
Execute commands as Jenkins service identity
        |
        v
Enumerate Jenkins user / credential-store files
        |
        v
Retrieve credentials.xml, master.key,
hudson.util.Secret and config.xml
        |
        v
Decrypt stored Jenkins credential offline
        |
        v
WinRM access as oliver
        |
        v
SharpHound collection and BloodHound analysis
        |
        v
Oliver --ForceChangePassword--> Smith
        |
        v
Smith --GenericWrite--> Maria
        |
        v
Inspect Maria's files and discover Engines.xls
        |
        v
Recover Maria's credential
        |
        v
WinRM access as Maria
        |
        v
Maria --WriteOwner--> Domain Admins
        |
        v
Take ownership / grant group-management rights
        |
        v
Add Maria to Domain Admins
        |
        v
Reconnect and obtain Administrator access
        |
        v
Retrieve root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan and service/version detection:

```bash
nmap -p- -T4 -A <TARGET_IP>
```

The scan identifies two HTTP services. Port 80 hosts the Mega Engines website, and port 8080 runs Jenkins. The Nmap output also fingerprints the target as a Windows Server host.

![Object evidence 01 — Nmap service and version scan](assets/object-stage-01.png)

### 2. Web Enumeration

Enumerate the exposed web services and inspect the site content:

```bash
feroxbuster -u http://<TARGET_IP>/
```

The source evidence combines web enumeration output with the discovered web content. The main website on port 80 displays the Mega Engines landing page.

![Object evidence 02 — Web enumeration results](assets/object-stage-02.png)

### 3. Inspect Port 80

Browse to the HTTP service:

```text
http://<TARGET_IP>/
```

The page displays the Mega Engines website. No direct administrative functionality is identified on this landing page, so continue with the Jenkins service.

![Object evidence 03 — Mega Engines website on port 80](assets/object-stage-03.png)

### 4. Inspect Jenkins on Port 8080

Browse to the Jenkins service:

```text
http://<TARGET_IP>:8080/
```

The Jenkins login page provides a registration link. The walkthrough uses the available registration flow to create an account.

![Object evidence 04 — Jenkins login page on port 8080](assets/object-stage-04.png)

## Jenkins Access and Command Execution

### 5. Open the Jenkins Registration Page

Select the account-creation option from the Jenkins login page.

![Object evidence 05 — Jenkins account registration page](assets/object-stage-05.png)

### 6. Create a Jenkins Account

Complete the registration form with a lab account. The original screenshot shows the account details entered into the form; personal and credential values are not repeated here.

![Object evidence 06 — Jenkins registration form populated](assets/object-stage-06.png)

### 7. Confirm Jenkins Account Creation

After registration, Jenkins displays a successful account-creation result and opens the Jenkins interface.

![Object evidence 07 — Successful Jenkins registration](assets/object-stage-07.png)

### 8. Create a New Jenkins Project

Create a new item and select a **Freestyle project**. The walkthrough uses a Freestyle project because it supports a build step that executes a Windows command.

![Object evidence 08 — Creating a new Jenkins item](assets/object-stage-08.png)

### 9. Select the Freestyle Project Type

Choose the Freestyle project option and provide a project name.

![Object evidence 09 — Selecting the Jenkins project type](assets/object-stage-09.png)

### 10. Configure a Windows Build Step

In the project configuration, add an **Execute Windows batch command** build step. The source screenshot shows the command field. In the authorised lab, the build step is used to verify command execution under the Jenkins service context.

```bat
whoami
```

![Object evidence 10 — Windows batch build configuration](assets/object-stage-10.png)

### 11. Review the New Project

Save the configuration and open the project page. The source screenshot shows the created project and its build controls.

![Object evidence 11 — Jenkins project page](assets/object-stage-11.png)

### 12. Configure the Build Trigger

The walkthrough configures a scheduled build trigger, similar to a cron schedule. The screenshot shows the schedule field in the Jenkins build configuration. A scheduled trigger is not required for one-off execution, but it is part of the documented setup.

![Object evidence 12 — Jenkins scheduled build configuration](assets/object-stage-12.png)

### 13. Confirm the Build

Return to the project page and confirm that the build has run successfully.

![Object evidence 13 — Jenkins project and build status](assets/object-stage-13.png)

### 14. Review the Build Console Output

Open **Console Output** to inspect the result. The output confirms that the command ran under the Jenkins service context and that the build completed successfully.

![Object evidence 14 — Jenkins build console output](assets/object-stage-14.png)

### 15. Enumerate Jenkins Workspace Data

Use the Jenkins build step to inspect the relevant workspace and user directories. The original walkthrough uses PowerShell commands to list directories and identify the Jenkins service user's data.

Example read-only enumeration:

```powershell
Get-ChildItem C:\Users
```

![Object evidence 15 — Jenkins command configuration for directory enumeration](assets/object-stage-15.png)

### 16. Identify the Jenkins User Data

The console output shows the Jenkins service user's directory contents, including an `admin_*` directory and other user-related files. The directory names and account data are evidence for locating the Jenkins credential-store material.

![Object evidence 16 — Jenkins console output showing user-directory enumeration](assets/object-stage-16.png)

### 17. Inspect the Jenkins Admin Directory

Continue inspecting the Jenkins user data and identify the relevant configuration directory.

![Object evidence 17 — Jenkins build command used to inspect credential-related files](assets/object-stage-17.png)

![Object evidence 18 — Jenkins console output for credential-file enumeration](assets/object-stage-18.png)

### 18. Read Jenkins Configuration Data

The walkthrough reads Jenkins configuration data from the service user's directory. The screenshot shows XML content from the Jenkins user configuration. Treat this file as sensitive because it can contain account and credential metadata.

![Object evidence 19 — Jenkins configuration file read command](assets/object-stage-19.png)

![Object evidence 20 — Jenkins user configuration XML output](assets/object-stage-20.png)

## Jenkins Credential Recovery

### 19. Identify Stored Credentials

The configuration output reveals a stored credential entry, including a username and encrypted password representation. Jenkins protects stored credentials using its credential-store files and key material.

Do not copy the encrypted value or recovered password into a public report.

![Object evidence 21 — Jenkins stored credential entry](assets/object-stage-21.png)

### 20. Locate the Jenkins Secrets Directory

The credential-decryption workflow requires the Jenkins credential data and its associated key files. The source walkthrough enumerates the Jenkins `secrets` directory.

The relevant files identified in the report are:

- `credentials.xml`
- `master.key`
- `hudson.util.Secret`
- `config.xml`

![Object evidence 22 — Jenkins secrets directory enumeration command](assets/object-stage-22.png)

![Object evidence 23 — Jenkins secrets directory listing](assets/object-stage-23.png)

### 21. Export the Required Secret Material

The source walkthrough exports the required file contents and converts the data to Base64 so it can be transferred and reconstructed without corrupting binary content. Keep the exported material private; it is equivalent to sensitive authentication data.

![Object evidence 24 — Exporting Jenkins secret material as Base64](assets/object-stage-24.png)

![Object evidence 25 — Jenkins secret material export output](assets/object-stage-25.png)

### 22. Retrieve the Master Key

The walkthrough separately retrieves the Jenkins master key:

![Object evidence 26 — Retrieving the Jenkins master key](assets/object-stage-26.png)

![Object evidence 27 — Master key output](assets/object-stage-27.png)

### 23. Reconstruct and Decrypt the Credential Store

Save the Base64-decoded material into the corresponding files and use the referenced Jenkins credential-decryption project:

[ hoto/jenkins-credentials-decryptor ](https://github.com/hoto/jenkins-credentials-decryptor)

The source walkthrough runs its Python decryption script with the master key, `hudson.util.Secret` and `credentials.xml`. The exact recovered credential is intentionally omitted.

![Object evidence 28 — Preparing the credential-decryption inputs](assets/object-stage-28.png)

![Object evidence 29 — Credential material and decryption preparation](assets/object-stage-29.png)

![Object evidence 30 — Running the Jenkins credential decryption script](assets/object-stage-30.png)

## Initial WinRM Access

### 24. Connect as Oliver

Use the recovered lab credential to establish a WinRM session:

```bash
evil-winrm -i <TARGET_IP> \
  -u 'oliver' \
  -p '<OLIVER_PASSWORD>'
```

Verify the current identity:

```powershell
whoami
```

The screenshot confirms an interactive session as Oliver.

![Object evidence 31 — Evil-WinRM session as Oliver](assets/object-stage-31.png)

### 25. Retrieve the User Flag

Navigate to Oliver's Desktop:

```powershell
cd C:\Users\oliver\Desktop
dir
type user.txt
```

The screenshot confirms the presence and retrieval of `user.txt`. The flag value is omitted from this README.

![Object evidence 32 — User flag retrieval](assets/object-stage-32.png)

## Active Directory Enumeration

### 26. Enumerate Internal Listening Services

Inspect listening TCP ports from the Windows host:

```powershell
netstat -ano | findstr LISTENING
```

The output reveals additional internal services, including ports associated with Active Directory and domain-controller functionality. This motivates further domain enumeration.

![Object evidence 33 — Internal listening-port enumeration](assets/object-stage-33.png)

### 27. Upload and Run SharpHound

Upload SharpHound to the host and run the collector to gather Active Directory relationship data. The source screenshot shows the executable being uploaded and the collection process.

Use the collector version appropriate to the lab and keep the resulting archive private because it contains sensitive directory information.

![Object evidence 34 — SharpHound upload and collection](assets/object-stage-34.png)

### 28. Import the Collection into BloodHound

Download the SharpHound collection archive and import it into BloodHound. Review the graph for delegated permissions and paths between users and privileged groups.

![Object evidence 35 — BloodHound relationship graph](assets/object-stage-35.png)

## Active Directory Privilege Escalation

### 29. Oliver Has ForceChangePassword over Smith

BloodHound identifies a `ForceChangePassword` relationship from Oliver to Smith. This means Oliver can change Smith's password without knowing the existing password.

The source screenshot shows the BloodHound edge and its help panel. This is the first step in the privilege path.

![Object evidence 36 — BloodHound ForceChangePassword relationship](assets/object-stage-36.png)

### 30. Change Smith's Password

The walkthrough uses PowerView to change Smith's password through the delegated permission. The new password is supplied as a secure string in the lab session.

```powershell
$newPassword = ConvertTo-SecureString '<NEW_SMITH_PASSWORD>' -AsPlainText -Force
Set-DomainUserPassword -Identity 'smith' -AccountPassword $newPassword
```

The PowerView script is uploaded and imported in the source walkthrough.

![Object evidence 37 — PowerView upload and password-change operation](assets/object-stage-37.png)

### 31. Establish a WinRM Session as Smith

Authenticate using the new lab password:

```bash
evil-winrm -i <TARGET_IP> \
  -u 'smith' \
  -p '<NEW_SMITH_PASSWORD>'
```

Verify the session identity:

```powershell
whoami
```

![Object evidence 38 — Evil-WinRM session as Smith](assets/object-stage-38.png)

### 32. Smith Has GenericWrite over Maria

BloodHound identifies a `GenericWrite` relationship from Smith to Maria. The source walkthrough uses this relationship to influence Maria's user object and execute a command in Maria's context, allowing inspection of Maria's files.

![Object evidence 39 — GenericWrite relationship and delegated access evidence](assets/object-stage-39.png)

### 33. Inspect Maria's Files

The walkthrough uses the delegated relationship to run a command as Maria that lists her user directory and writes the output to a file accessible to the current session. The source screenshot shows the resulting directory contents.

![Object evidence 40 — BloodHound permission details for the Maria relationship](assets/object-stage-40.png)

![Object evidence 41 — Command configured to enumerate Maria's files](assets/object-stage-41.png)

![Object evidence 42 — Output showing Maria's directory contents](assets/object-stage-42.png)

### 34. Locate Maria's Desktop Files

Further enumeration identifies `Engines.xls` in Maria's Desktop directory. The source walkthrough copies the workbook to a location from which it can be downloaded for inspection.

![Object evidence 43 — Maria Desktop file enumeration](assets/object-stage-43.png)

![Object evidence 44 — Copying and retrieving Engines.xls](assets/object-stage-44.png)

### 35. Extract Maria's Credentials from Engines.xls

The Excel workbook contains a “Machines Information” table with machine names, owners, chamber usernames and passwords. The source screenshot shows credentials associated with Maria. Treat all workbook contents as sensitive and do not reproduce the passwords in this README.

![Object evidence 45 — Engines.xls credential evidence](assets/object-stage-45.png)

### 36. Connect as Maria

Use the recovered lab credential to establish a new WinRM session:

```bash
evil-winrm -i <TARGET_IP> \
  -u 'maria' \
  -p '<MARIA_PASSWORD>'
```

Verify the current identity:

```powershell
whoami
```

![Object evidence 46 — Evil-WinRM session as Maria](assets/object-stage-46.png)

### 37. Maria Has WriteOwner over Domain Admins

BloodHound identifies that Maria has `WriteOwner` over the `Domain Admins` group. This permission allows the owner of the object to be changed, which can then be used to obtain the rights needed to modify group membership.

The source screenshot shows the PowerView operations used to take ownership of the group, grant the required rights and add Maria to the group. These actions are highly privileged and should only be performed in the assigned lab.

![Object evidence 47 — WriteOwner abuse and Domain Admins membership modification](assets/object-stage-47.png)

### 38. Reconnect and Retrieve the Root Flag

After the group membership change has taken effect, establish a fresh session and verify administrative access. Navigate to the Administrator Desktop:

```powershell
whoami
cd C:\Users\Administrator\Desktop
dir
type root.txt
```

The final screenshot confirms access to the Administrator Desktop and retrieval of `root.txt`. The flag value is omitted.

![Object evidence 48 — Administrator access and root flag retrieval](assets/object-stage-48.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Jenkins registration is available | Medium | Allows an external user to obtain an application account |
| Jenkins project permissions allow Windows build execution | Critical | Provides command execution under the Jenkins service identity |
| Jenkins credential-store files are accessible to the service context | Critical | Enables offline recovery of stored credentials when key material is also exposed |
| Recovered Jenkins credential enables WinRM access | High | Provides an initial Windows foothold |
| Oliver has `ForceChangePassword` over Smith | High | Allows Smith's password to be reset |
| Smith has `GenericWrite` over Maria | High | Allows modification of Maria's directory object and abuse of its permissions |
| Maria's files expose credentials in an Excel workbook | Critical | Enables authentication as Maria |
| Maria has `WriteOwner` over Domain Admins | Critical | Enables ownership and subsequent control of a privileged group |
| Maria is added to Domain Admins | Critical | Results in domain-level administrative access |

## Remediation Recommendations

- Disable open Jenkins registration or restrict it to approved administrators.
- Enforce least privilege for Jenkins users and project creation.
- Do not allow untrusted users to configure jobs that execute commands on the controller or privileged agents.
- Run Jenkins agents with dedicated, low-privilege identities and isolate them from domain administration.
- Restrict access to Jenkins workspaces, user directories and credential-store files.
- Protect `master.key`, `hudson.util.Secret`, `credentials.xml` and other Jenkins secrets with strict file-system permissions.
- Rotate all credentials stored in Jenkins if the credential store or its key material may have been exposed.
- Avoid storing plaintext or reusable credentials in Excel workbooks and shared directories.
- Audit Active Directory ACLs for `ForceChangePassword`, `GenericWrite`, `WriteOwner`, `GenericAll` and related delegated rights.
- Remove unnecessary user-to-user password-reset permissions.
- Review all `GenericWrite` permissions on user objects, especially privileged users.
- Restrict ownership changes on privileged groups.
- Protect the `Domain Admins` group and alert on owner changes or membership changes.
- Use privileged access workstations and separate administrative accounts.
- Monitor Jenkins build execution, credential-store access and unusual process creation.
- Monitor PowerShell activity and suspicious access to user profile data.
- Review BloodHound attack paths regularly and remediate excessive delegated permissions.

## References

- [Hack The Box](https://www.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Feroxbuster](https://github.com/epi052/feroxbuster)
- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Jenkins Credentials Decryptor](https://github.com/hoto/jenkins-credentials-decryptor)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [SharpHound](https://github.com/SpecterOps/SharpHound)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
- [PowerView — PowerSploit](https://github.com/PowerShellMafia/PowerSploit)
- [Microsoft — Active Directory Security Best Practices](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/)

---

*All 48 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and preserve their original DOCX relationship order. They cover Nmap and web enumeration; the port 80 site and Jenkins login; registration; project creation and configuration; scheduled build and console output; Jenkins user and credential-file enumeration; credential-store and key export; decryption preparation; Oliver's WinRM session and user flag; internal port enumeration; SharpHound and BloodHound; the ForceChangePassword, GenericWrite and WriteOwner relationships; Smith and Maria access; Maria's file listing and Engines.xls; and final Administrator/root-flag evidence. Passwords, hashes, secret keys and flag values are not reproduced in this README.*
