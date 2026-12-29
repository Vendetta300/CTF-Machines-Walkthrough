# Brainstorm — TryHackMe Walkthrough

A walkthrough of the **Brainstorm** room on TryHackMe, covering network reconnaissance, anonymous FTP enumeration, retrieval and analysis of a Windows chat-server application, and development of a stack-based buffer overflow exploit. The walkthrough documents crash reproduction, EIP offset discovery, bad-character analysis, identification of a `JMP ESP` instruction, shellcode generation, and obtaining a Windows SYSTEM-level shell.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, credentials, and payloads are lab-specific and should not be reused elsewhere.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Brainstorm |
| Difficulty | Medium |
| Operating System | Windows (the report's local test environment shows Windows 7 SP1; exact target build is not confirmed) |
| Machine Type | Boot2Root / Windows exploitation |
| Primary Services | FTP, custom chat service |
| Main Vulnerabilities | Anonymous FTP exposure, stack-based buffer overflow in the chat server |
| Initial Access | Remote buffer overflow against the chat service |
| Privilege Escalation | Not separately documented; the resulting shell runs as `NT AUTHORITY\\SYSTEM` |
| Final Access | Windows SYSTEM |

## Scope

The assessment covers externally exposed services, anonymous FTP access, retrieval of the chat-server executable, and analysis of the chat protocol for a remotely exploitable memory-corruption flaw. The exploit-development work includes determining the overwrite offset, checking bad characters, locating a suitable `JMP ESP` instruction, and delivering a reverse-shell payload in the authorized lab environment.

## Objectives

- Enumerate the target's network services.
- Identify and access the anonymous FTP service.
- Download and inspect the chat-server files.
- Reproduce the application crash with an oversized input.
- Determine the exact offset required to overwrite EIP.
- Identify bad characters and a suitable control-flow redirection address.
- Generate and deliver a compatible payload.
- Obtain and verify a SYSTEM-level shell and retrieve the root flag.

## Skills & Tools

`Nmap` · `FTP` · `Python` · `Immunity Debugger` · `Mona.py` · `Metasploit pattern_create` · `Metasploit pattern_offset` · `msfvenom` · `Netcat` · `Windows Buffer Overflow` · `Exploit Development`

## Attack Path

```text
Network reconnaissance
        |
        v
Anonymous FTP access
        |
        v
Download chat-server application
        |
        v
Fuzz chat input and reproduce crash
        |
        v
Find EIP offset and test bad characters
        |
        v
Locate JMP ESP and set breakpoint
        |
        v
Generate and deliver shellcode
        |
        v
Reverse shell as NT AUTHORITY\\SYSTEM
```

## Walkthrough

### 1. Network reconnaissance

Start with service and version detection to identify the exposed services and determine which ones warrant further enumeration.

![Nmap service enumeration](assets/01.png)

### 2. Anonymous FTP enumeration

The FTP service permits anonymous authentication. Enumerate the directory and download the available files, including the chat-server executable and its supporting DLL.

![Anonymous FTP access and file download](assets/02.png)

### 3. Transfer the application to the Windows test environment

A temporary Python HTTP server is used to transfer the downloaded application to the Windows environment for controlled debugging and exploit development.

![Temporary HTTP server](assets/03.png)

### 4. Load the chat server in Immunity Debugger

Start the chat-server application under Immunity Debugger. This makes it possible to observe the process when malformed or oversized input causes an exception.

![Chat server running in Immunity Debugger](assets/04.png)

### 5. Reproduce the crash

Send an oversized string to the chat service to test whether user-controlled input can crash the process.

![Initial oversized input](assets/05.png)

The debugger shows that the application has paused after the crash. The EIP register is overwritten with `0x41414141`, corresponding to the repeated `A` characters.

![EIP overwritten by test input](assets/06.png)

### 6. Determine the EIP offset

Generate a unique cyclic pattern and send it to the application. Use the value observed in EIP with `pattern_offset` to calculate the exact position of the instruction-pointer overwrite. In the supplied report, the offset is **2012 bytes**.

![Cyclic pattern and crash](assets/07.png)

![Pattern sent to the service](assets/08.png)

![EIP value after cyclic-pattern crash](assets/09.png)

![Calculated EIP offset](assets/10.png)

### 7. Verify control of EIP

Update the proof-of-concept so that the calculated offset is followed by a recognizable marker. The debugger confirms control of EIP when it contains `0x42424242` (`BBBB`).

![Proof-of-concept script](assets/11.png)

![Payload execution](assets/12.png)

![Debugger state during offset validation](assets/13.png)

### 8. Identify bad characters

Test the byte range and inspect the resulting memory in the debugger. The report identifies the null byte (`\\x00`) as the bad character. Exclude it from the generated payload and verify the remaining bytes in memory.

![Bad-character test payload](assets/14.png)

![Bad-character test execution](assets/15.png)

![Bad-character analysis in the debugger](assets/16.png)

![Byte sequence inspection](assets/17.png)

### 9. Find a suitable JMP ESP address

Use Mona to enumerate suitable instructions in the loaded modules. The report identifies `0x625014DF` as a `JMP ESP` address in `essfunc.dll`. This address is used to redirect execution to the payload buffer. Confirm the address in the debugger before using it in the proof-of-concept.

![Mona module analysis](assets/18.png)

![JMP ESP search results](assets/19.png)

![Selected return address in the debugger](assets/20.png)

### 10. Set a breakpoint and validate redirection

Set a breakpoint at the selected address and run the updated proof-of-concept. The debugger confirms that execution reaches the breakpoint, validating the control-flow redirection.

![Breakpoint and updated exploit script](assets/21.png)

![Exploit execution](assets/22.png)

![Breakpoint confirmation](assets/23.png)

### 11. Generate and deliver the payload

Generate a Windows reverse-shell payload with `msfvenom`, taking care to match the target architecture and listener configuration and to account for the identified bad character. Update the proof-of-concept with the generated payload.

![Generated shellcode](assets/24.png)

![Updated exploit script](assets/25.png)

Start the listener and execute the proof-of-concept against the authorized lab target. The report first demonstrates the technique in a local Windows test environment, then adapts the callback address and payload settings for the TryHackMe target.

![Payload execution](assets/26.png)

![Reverse-shell listener](assets/27.png)

![Local Windows shell verification](assets/28.png)

![Updated target payload configuration](assets/29.png)

![Final exploit script](assets/30.png)

![Final payload generation](assets/31.png)

![Exploit running against the lab target](assets/32.png)

![Final reverse-shell session](assets/33.png)

The final screenshot shows `whoami` returning `nt authority\\system`, confirming SYSTEM-level access. The root flag is then read from the target.

![SYSTEM shell and root flag](assets/34.png)

## Security Findings

| Finding | Impact | Severity |
|---|---|---|
| Anonymous FTP access exposes application files | Allows unauthenticated users to retrieve files that may aid further attacks | Medium |
| Chat service does not safely handle oversized input | A remotely reachable stack-based buffer overflow can lead to code execution | Critical |

*Severity ratings are qualitative assessments based on the behavior documented in this lab, not a formal CVSS calculation.*

## Remediation

- Disable anonymous FTP access unless it is explicitly required; otherwise restrict it to a read-only, isolated directory containing no sensitive or executable files.
- Apply secure bounds checking to all network input and reject messages exceeding the protocol's expected length.
- Use memory-safe languages or compiler and operating-system protections such as DEP, ASLR, stack canaries, and control-flow protections where supported.
- Run network-facing services with the minimum privileges necessary rather than as an administrative account.
- Keep third-party applications and dependencies patched, and monitor exposed services for unexpected crashes.

## References

- [TryHackMe — Brainstorm](https://tryhackme.com/room/brainstorm)
- [Immunity Debugger](https://www.immunityinc.com/products/debugger/)
- [Metasploit Framework](https://www.metasploit.com/)
- [Mona.py](https://github.com/corelan/mona)

---

**Note:** This walkthrough follows the supplied report and screenshots. The report does not establish the exact Windows build of the TryHackMe target, so the OS version is intentionally left unconfirmed.
