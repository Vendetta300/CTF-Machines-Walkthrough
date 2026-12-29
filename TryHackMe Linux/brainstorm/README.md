# Brainstorm — TryHackMe Walkthrough

A walkthrough of the **Brainstorm** room on TryHackMe, covering network reconnaissance, anonymous FTP enumeration, analysis of a Windows chat-server application, and development of a stack-based buffer overflow exploit. The walkthrough documents crash reproduction, EIP offset discovery, bad-character analysis, identifying a `JMP ESP` instruction with Mona, and generating a reverse-shell payload to obtain **NT AUTHORITY\\SYSTEM** access.

> **Disclaimer:** This write-up is for the intentionally vulnerable TryHackMe lab only. Perform testing only against systems you own or have explicit permission to assess. Target addresses, payloads, and other environment-specific values are lab-specific and should not be reused against systems without authorization.

## Machine Information

| Property | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Brainstorm |
| Difficulty | Medium |
| Operating System | Windows (the report shows Windows 7 / Windows 10 lab environments; exact target build should be verified) |
| Machine Type | Boot2Root |
| Primary Services | FTP, custom chat service |
| Main Vulnerability | Stack-based Buffer Overflow |
| Initial Access | Remote exploitation of the chat-server service |
| Privilege Escalation | Not separately required in the documented exploit path |
| Final Access | `NT AUTHORITY\\SYSTEM` |

## Scope

The assessment covers network and FTP enumeration, retrieval and analysis of the Windows chat-server application, and controlled exploit development against the vulnerable message-handling functionality. The exploit-development workflow includes identifying the crash offset, testing bad characters, locating a suitable `JMP ESP` instruction, and delivering a reverse shell in the authorized lab environment.

## Objectives

- Enumerate exposed services and identify the FTP and chat-server attack surface.
- Access the FTP service anonymously and retrieve the provided files.
- Transfer and run the chat-server application in a Windows debugging environment.
- Reproduce the crash using an oversized input.
- Determine the exact offset required to control EIP.
- Identify bad characters and locate a suitable return instruction.
- Validate the control-flow redirection in Immunity Debugger.
- Generate and deliver a lab-specific payload.
- Obtain and verify SYSTEM-level access.

## Skills & Tools

`Nmap` · `FTP` · `Python` · `Immunity Debugger` · `Mona` · `Metasploit Pattern Tools` · `MSFVenom` · `Netcat` · `Windows Exploit Development`

## Attack Path

```text
Network reconnaissance
        |
        v
Anonymous FTP access
        |
        v
Download chat-server files
        |
        v
Run server in Windows debugger
        |
        v
Trigger buffer overflow
        |
        v
Find EIP offset and bad characters
        |
        v
Locate JMP ESP with Mona
        |
        v
Generate and deliver payload
        |
        v
Reverse shell as NT AUTHORITY\\SYSTEM
```

## Walkthrough

### 1. Network Reconnaissance

Start with service discovery to identify the target's exposed ports and determine which services may provide an entry point.

![Brainstorm walkthrough evidence 01](assets/brainstorm-step-01.png)

### 2. FTP Enumeration and File Retrieval

The FTP service permits anonymous access. Connect to the service, enumerate the available files, and download the chat-server application and supporting file(s) for local analysis.

![Brainstorm walkthrough evidence 02](assets/brainstorm-step-02.png)

### 3. Transfer the Files to the Windows Test Environment

The report uses a temporary Python HTTP server to transfer the downloaded files to a Windows 10 analysis machine.

![Brainstorm walkthrough evidence 03](assets/brainstorm-step-03.png)

### 4. Load the Chat Server in Immunity Debugger

Start the chat-server executable under Immunity Debugger. This makes it possible to observe the process state when malformed input causes an exception.

![Brainstorm walkthrough evidence 04](assets/brainstorm-step-04.png)

### 5. Reproduce the Crash

Send an oversized sequence of characters to the chat service to check whether user-controlled input can crash the application.

![Brainstorm walkthrough evidence 05](assets/brainstorm-step-05.png)

The debugger shows that the application has paused and that EIP contains `0x41414141`, corresponding to the repeated `A` characters. This indicates that the input can overwrite the instruction pointer.

![Brainstorm walkthrough evidence 06](assets/brainstorm-step-06.png)

### 6. Identify the EIP Offset

Generate a unique cyclic pattern with Metasploit's `pattern_create` utility and send it to the application. The resulting EIP value can then be used to calculate the exact offset.

![Brainstorm walkthrough evidence 07](assets/brainstorm-step-07.png)

Restart the application and debugger, reconnect to the service, and submit the generated pattern.

![Brainstorm walkthrough evidence 08](assets/brainstorm-step-08.png)

The report records the overwritten EIP value as `31704330`.

![Brainstorm walkthrough evidence 09](assets/brainstorm-step-09.png)

Use `pattern_offset` to calculate the number of bytes required to reach EIP. The documented result is **2012 bytes**.

![Brainstorm walkthrough evidence 10](assets/brainstorm-step-10.png)

### 7. Confirm Control of EIP

Update the proof-of-concept so that the data after the 2012-byte offset is a recognizable marker. The debugger shows `0x42424242` (`BBBB`) in EIP, confirming control of the instruction pointer.

![Brainstorm walkthrough evidence 11](assets/brainstorm-step-11.png)

![Brainstorm walkthrough evidence 12](assets/brainstorm-step-12.png)

### 8. Identify Bad Characters

Construct a byte array and inspect how the application processes it in memory. Compare the received bytes with the expected sequence to identify any missing or altered values.

![Brainstorm walkthrough evidence 13](assets/brainstorm-step-13.png)

![Brainstorm walkthrough evidence 14](assets/brainstorm-step-14.png)

The report identifies `\\x00` (NULL) as a bad character. Exclude it from subsequent payloads.

![Brainstorm walkthrough evidence 15](assets/brainstorm-step-15.png)

Follow the ESP register into the dump to inspect the data placed in memory.

![Brainstorm walkthrough evidence 16](assets/brainstorm-step-16.png)

![Brainstorm walkthrough evidence 17](assets/brainstorm-step-17.png)

### 9. Find a Suitable Return Address with Mona

Use Mona to inspect the loaded modules and identify a suitable `JMP ESP` instruction. The report describes checking module protections and searching for the opcode `\\xff\\xe4`.

![Brainstorm walkthrough evidence 18](assets/brainstorm-step-18.png)

![Brainstorm walkthrough evidence 19](assets/brainstorm-step-19.png)

The selected return address in the report is `0x625014DF`. Treat this address as specific to the lab binary and its loaded module layout.

![Brainstorm walkthrough evidence 20](assets/brainstorm-step-20.png)

### 10. Validate the Return Address

Set a breakpoint at the selected address in Immunity Debugger and update the proof-of-concept to use that address. Re-run the test and confirm that execution reaches the breakpoint.

![Brainstorm walkthrough evidence 21](assets/brainstorm-step-21.png)

![Brainstorm walkthrough evidence 22](assets/brainstorm-step-22.png)

![Brainstorm walkthrough evidence 23](assets/brainstorm-step-23.png)

![Brainstorm walkthrough evidence 24](assets/brainstorm-step-24.png)

The breakpoint hit confirms that the chosen instruction address is reached during the controlled test.

![Brainstorm walkthrough evidence 25](assets/brainstorm-step-25.png)

### 11. Generate the Lab Payload

The report uses MSFVenom to generate a Windows reverse-shell payload, then incorporates the generated shellcode into the Python proof-of-concept. The payload must match the authorized target environment and the listener configuration.

![Brainstorm walkthrough evidence 26](assets/brainstorm-step-26.png)

![Brainstorm walkthrough evidence 27](assets/brainstorm-step-27.png)

### 12. Obtain a Reverse Shell

Restart the server and debugger, start a Netcat listener on the configured port, and trigger the proof-of-concept. The report first demonstrates the technique in a local Windows test environment.

![Brainstorm walkthrough evidence 28](assets/brainstorm-step-28.png)

![Brainstorm walkthrough evidence 29](assets/brainstorm-step-29.png)

The local test confirms that the payload can establish a shell. The report then adapts the callback settings for the TryHackMe target, using the target's lab network address rather than the local test address.

![Brainstorm walkthrough evidence 30](assets/brainstorm-step-30.png)

Update the payload and proof-of-concept for the authorized TryHackMe instance.

![Brainstorm walkthrough evidence 31](assets/brainstorm-step-31.png)

![Brainstorm walkthrough evidence 32](assets/brainstorm-step-32.png)

Start the listener and run the updated proof-of-concept against the lab target.

![Brainstorm walkthrough evidence 33](assets/brainstorm-step-33.png)

The final screenshot shows a Windows command shell and the result of `whoami` as `nt authority\\system`, confirming SYSTEM-level access. It also shows retrieval of the root flag.

![Brainstorm walkthrough evidence 34](assets/brainstorm-step-34.png)

## Key Technical Findings

| Finding | Impact | Evidence |
|---|---|---|
| Anonymous FTP access | Exposes files that may assist further enumeration | FTP login and file retrieval |
| Stack-based buffer overflow | Allows control of EIP and potential arbitrary code execution | EIP overwritten with `AAAA` and `BBBB` |
| Insufficient input validation | Oversized chat messages crash the service | Crash reproduced in Immunity Debugger |
| Exploitable control-flow redirection | A suitable `JMP ESP` instruction enables redirection to controlled data | Mona search and breakpoint validation |

## Remediation Recommendations

- Disable anonymous FTP access unless it is explicitly required; restrict file permissions and access to necessary users.
- Fix the underlying buffer overflow by validating message lengths and using memory-safe input handling.
- Replace unsafe string and buffer operations with bounded alternatives and enforce strict maximum message sizes.
- Compile native applications with modern exploit mitigations, including ASLR, DEP/NX, stack cookies, and Control Flow Guard where supported.
- Keep the application and its dependencies maintained, and perform security testing with fuzzing and static analysis.
- Monitor service crashes and unusual network input patterns.

## References

- [TryHackMe — Brainstorm](https://tryhackme.com/)
- [Metasploit Framework](https://www.metasploit.com/)
- [Mona](https://github.com/corelan/mona)
- [Immunity Debugger](https://www.immunityinc.com/products/debugger/)
- [Microsoft Security Development Lifecycle](https://www.microsoft.com/en-us/securityengineering/sdl)

---

*Screenshots are embedded directly in this README using standard Markdown image syntax. All evidence images are stored in the `assets/` directory.*
