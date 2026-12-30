# Lian_Yu — TryHackMe Walkthrough

A walkthrough of the **Lian_Yu** room on TryHackMe, covering network reconnaissance, web directory enumeration, source-code inspection, and discovery of a hidden directory and ticket file. The ticket contains an encoded clue that leads to FTP access as `vigilante`. After retrieving the exposed image files, one image is repaired by correcting its file signature and inspected with steganography tooling. The extracted archive contains credentials used to access the `slade` account over SSH. Finally, sudo enumeration reveals passwordless permission to run `pkexec`, which can be abused to obtain root access.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Test only systems you own or have explicit permission to assess. Target addresses, usernames, passwords, recovered files, and flags are lab-specific. Do not reuse credentials or expose recovered secrets outside the authorized exercise.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Lian_Yu |
| Difficulty | Easy |
| Operating System | Linux — Ubuntu (the SSH screenshot identifies an Ubuntu 16.04-era system) |
| Machine Type | Boot2Root |
| Primary Services | FTP (21), SSH (22), HTTP (80), RPCBind (111) |
| Web Application | Custom themed web page |
| Initial Access | Hidden web content → encoded ticket clue → FTP |
| User Access | `slade` |
| Privilege Escalation | Passwordless sudo permission for `pkexec` |
| Final Access | Root |

## Scope

The assessment covers the exposed FTP, SSH, HTTP, and RPCBind services; web content and source-code enumeration; discovery and decoding of a hidden ticket; FTP file retrieval; file-signature repair and steganographic extraction; SSH credential use; and local sudo privilege enumeration. The final escalation path uses the permitted `pkexec` binary through sudo.

## Objectives

- Enumerate exposed ports and identify the running services.
- Discover the `/island/` web directory.
- Inspect page source for hidden clues.
- Discover the `/island/2100/` directory and `green_arrow.ticket`.
- Decode the ticket content and identify the FTP access clue.
- Connect to FTP as the `vigilante` user and enumerate available files.
- Repair the malformed image file signature.
- Extract the embedded archive using `steghide`.
- Inspect the extracted notes and password material.
- Use the recovered password to identify the valid SSH account.
- Log in as `slade` and retrieve `user.txt`.
- Enumerate sudo permissions and identify `pkexec`.
- Use the permitted `pkexec` command to obtain root access and retrieve `/root/root.txt`.

## Skills & Tools

`Nmap` · `Gobuster` · `Browser Source Inspection` · `Base58` · `FTP` · `Hex Editor` · `Steghide` · `ZIP` · `Hydra` · `SSH` · `sudo` · `pkexec` · `GTFOBins`

## Attack Path

```text
Nmap reconnaissance
        |
        v
Gobuster web enumeration
        |
        v
Discover /island/
        |
        v
Inspect source code and hidden clue
        |
        v
Discover /island/2100/ and green_arrow.ticket
        |
        v
Decode ticket content (Base58 clue)
        |
        v
FTP access as vigilante
        |
        v
Download exposed image files
        |
        v
Repair malformed image signature
        |
        v
Steghide extraction → ss.zip
        |
        v
Extract notes and password material
        |
        v
SSH password testing / identify slade
        |
        v
SSH access as slade
        |
        v
Retrieve user.txt
        |
        v
sudo -l reveals NOPASSWD pkexec
        |
        v
GTFOBins pkexec technique
        |
        v
Root shell and /root/root.txt
```

## Walkthrough

### 1. Network Reconnaissance

Start with a full TCP port scan to identify exposed services and versions:

```bash
nmap -sC -sV -p- <TARGET_IP>
```

The report's Nmap output identifies FTP on port `21`, SSH on port `22`, HTTP on port `80`, and RPCBind on port `111`. The web service is Apache, while FTP and SSH provide the next enumeration paths.

![Lian_Yu walkthrough evidence 01](assets/lian-yu-stage-01.png)

### 2. Web Directory Enumeration

Enumerate the HTTP service with Gobuster:

```bash
gobuster dir -u http://<TARGET_IP>/ -w <WORDLIST_PATH>
```

The initial scan discovers the `/island/` directory.

![Lian_Yu walkthrough evidence 02](assets/lian-yu-stage-02.png)

Browse to the discovered path:

```text
http://<TARGET_IP>/island/
```

### 3. Inspect the Page and Source Code

The page contains a visible message and additional text that is not immediately obvious. Inspect the page source and look for HTML comments, hidden text, or other clues.

![Lian_Yu walkthrough evidence 03](assets/lian-yu-stage-03.png)

The source-code inspection reveals the word `vigilante`. The report notes that this value does not work directly as a password or as a directory name, so continue enumerating rather than treating it as a complete credential.

![Lian_Yu walkthrough evidence 04](assets/lian-yu-stage-04.png)

### 4. Enumerate the Hidden Directory

Run Gobuster against the discovered `/island/` path:

```bash
gobuster dir -u http://<TARGET_IP>/island/ -w <WORDLIST_PATH>
```

The report discovers another directory, `/island/2100/`.

![Lian_Yu walkthrough evidence 05](assets/lian-yu-stage-05.png)

Inspect the source of the new page:

```text
view-source:http://<TARGET_IP>/island/2100/
```

The source contains a hint that a `.ticket` file may be available. Fuzz for that extension:

```bash
gobuster dir -u http://<TARGET_IP>/island/2100/ \
  -w <WORDLIST_PATH> -x ticket
```

The report discovers `green_arrow.ticket`.

![Lian_Yu walkthrough evidence 06](assets/lian-yu-stage-06.png)

### 5. Decode `green_arrow.ticket`

Open the ticket file:

```text
http://<TARGET_IP>/island/2100/green_arrow.ticket
```

The file contains an encoded string and a clue that it is a token for the Queen's Gambit ship. The report investigates the encoding and identifies Base58 as the relevant decoding method.

![Lian_Yu walkthrough evidence 07](assets/lian-yu-stage-07.png)

Decode the value with a trusted offline decoder or CyberChef's Base58 operation. Preserve the exact decoded output for the FTP stage.

![Lian_Yu walkthrough evidence 08](assets/lian-yu-stage-08.png)

### 6. FTP Enumeration and File Retrieval

Connect to the FTP service using the username identified from the web clues:

```bash
ftp <TARGET_IP>
```

Authenticate as `vigilante` using the lab credential recovered from the ticket-decoding process. Once connected, enumerate the available files:

```text
ls
pwd
```

The report's FTP listing includes image files such as `Leave_me_alone.png`, `Queen's_Gambit.png`, and `aa.jpg`.

![Lian_Yu walkthrough evidence 09](assets/lian-yu-stage-09.png)

The report also attempts directory navigation from the FTP session and records the accessible remote directory structure.

![Lian_Yu walkthrough evidence 10](assets/lian-yu-stage-10.png)

Download the available image files for local inspection:

```text
get aa.jpg
get Leave_me_alone.png
get Queen's_Gambit.png
```

If the FTP client has difficulty with a filename containing an apostrophe or spaces, use the client's quoting or escaping syntax.

### 7. Repair the Malformed Image File

The report identifies that one downloaded image is malformed: its file extension and file signature do not agree. Open the file in a hex editor and inspect the initial bytes.

A PNG file begins with the eight-byte signature:

```text
89 50 4E 47 0D 0A 1A 0A
```

The report describes correcting the header beginning with `89 50 4E 47 0D 0A`. Use the complete PNG signature above when the file is intended to be a PNG, and preserve a copy of the original before editing.

![Lian_Yu walkthrough evidence 11](assets/lian-yu-stage-11.png)

After repairing the file signature, inspect the image again and proceed with steganography analysis.

![Lian_Yu walkthrough evidence 12](assets/lian-yu-stage-12.png)

### 8. Extract Hidden Data with Steghide

The report uses `steghide` against `aa.jpg` to extract embedded data:

```bash
steghide info aa.jpg
steghide extract -sf aa.jpg
```

Provide the passphrase recovered from the lab clues when prompted. The extraction produces an archive named `ss.zip`.

![Lian_Yu walkthrough evidence 13](assets/lian-yu-stage-13.png)

Inspect the extracted archive and its contents:

```bash
unzip -l ss.zip
unzip ss.zip -d extracted
find extracted -maxdepth 2 -type f -print
```

The report identifies two extracted files: one containing notes and another containing password material.

![Lian_Yu walkthrough evidence 14](assets/lian-yu-stage-14.png)

Treat the recovered password as sensitive lab evidence. Do not place it in the public README or commit it to the repository.

### 9. Identify the SSH User and Establish Initial Access

The report uses the recovered SSH password to test likely usernames against the SSH service. It identifies `slade` as the valid account.

For an authorized lab, the command pattern used for a targeted password check is:

```bash
hydra -l <USERNAME> -P <RECOVERED_PASSWORD_LIST> ssh://<TARGET_IP>
```

The report's screenshot shows the successful account discovery. The recovered password is deliberately omitted here.

![Lian_Yu walkthrough evidence 15](assets/lian-yu-stage-15.png)

Connect to the target over SSH:

```bash
ssh slade@<TARGET_IP>
```

The report shows a successful login and a themed welcome message.

![Lian_Yu walkthrough evidence 16](assets/lian-yu-stage-16.png)

### 10. Retrieve the User Flag

After logging in, verify the account and inspect the home directory:

```bash
whoami
pwd
ls -la
```

Read the user flag:

```bash
cat user.txt
```

The report's SSH screenshot shows the `slade` account and the user flag in the home directory.

### 11. Enumerate Sudo Permissions

Check the commands that the current user is allowed to run with elevated privileges:

```bash
sudo -l
```

The report shows that `slade` can run `/usr/bin/pkexec` as root without a password.

![Lian_Yu walkthrough evidence 17](assets/lian-yu-stage-17.png)

This is a critical privilege boundary issue: `pkexec` is a powerful program that can launch commands with elevated privileges. Allowing an unprivileged user to run it as root effectively grants a path to full root access.

### 12. Privilege Escalation with `pkexec`

The report references GTFOBins for the `pkexec` binary. The documented sudo technique is:

```bash
sudo pkexec /bin/sh
```

![Lian_Yu walkthrough evidence 18](assets/lian-yu-stage-18.png)

If the command succeeds, verify the effective identity:

```bash
whoami
id
```

The expected privileged context is `root`.

### 13. Retrieve the Root Flag

Once root access is confirmed, read the root flag:

```bash
cat /root/root.txt
```

The final screenshot shows successful root access and the contents of the root flag.

![Lian_Yu walkthrough evidence 19](assets/lian-yu-stage-19.png)

## Key Technical Findings

| Finding | Severity | Impact |
|---|---|---|
| Hidden web content and source-code clues disclose usernames and paths | Informational | Helps an attacker discover additional application resources |
| Exposed ticket file contains an encoded access clue | Medium | Enables discovery of FTP access details |
| FTP exposes image files containing steganographic data | High | Allows recovery of embedded credential material |
| SSH credentials recoverable from extracted archive | High | Enables authenticated access to the `slade` account |
| Passwordless sudo permission for `pkexec` | Critical | Allows the user to launch a privileged shell and obtain root access |

## Remediation Recommendations

- Avoid embedding usernames, credentials, or access hints in public HTML, source comments, or downloadable files.
- Remove unnecessary hidden directories and ticket files from the web root.
- Restrict FTP access and avoid storing sensitive files in publicly accessible FTP locations.
- Do not embed passwords or other secrets in image metadata or steganographic content.
- Use strong, unique credentials and disable password-based SSH authentication where practical.
- Restrict SSH access with network controls and rate limiting.
- Apply least privilege to sudo rules. Do not grant untrusted users unrestricted access to `pkexec`.
- Audit sudoers entries regularly and remove unnecessary `NOPASSWD` permissions.
- Monitor FTP downloads, SSH authentication attempts, and privileged process execution.
- Rotate credentials exposed during the assessment.

## References

- [TryHackMe — Lian_Yu](https://tryhackme.com/room/lianyu)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster](https://github.com/OJ/gobuster)
- [CyberChef](https://gchq.github.io/CyberChef/)
- [Steghide](https://steghide.sourceforge.net/)
- [Hydra](https://github.com/vanhauser-thc/thc-hydra)
- [GTFOBins — pkexec](https://gtfobins.github.io/gtfobins/pkexec/)

---

*All 22 screenshots are embedded directly in this README using standard Markdown image syntax. Images are stored in `assets/` and placed alongside the matching walkthrough stages from the original DOCX. Commands are copyable; target addresses and sensitive credentials use placeholders or are omitted.*
