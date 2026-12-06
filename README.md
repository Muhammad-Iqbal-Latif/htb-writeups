# HTB Writeups

Markdown walkthroughs for Hack The Box machines, challenges, Sherlocks, and fortresses.

![Terminal demo showing repository search and writeup preview](assets/demo.gif)

## Quick start

Clone the repo to browse or search all writeups locally:

```bash
git clone https://github.com/Muhammad-Iqbal-Latif/htb-writeups.git
cd htb-writeups
ls writeups/
```

Search across notes by CVE, service, or technique (or open the folder in Obsidian):

```bash
grep -rn "CVE-" writeups/
```

## Writeups (23)

| Writeup | Category | Focus |
| --- | --- | --- |
| [Akerva Fortress](writeups/akerva_fortress_writeup.md) | Fortress (Linux) | SNMP, Flask/Werkzeug PIN, sudo `CVE-2019-18634` |
| [Archetype](writeups/HTB_Archetype_Obsidian_Writeup.md) | Windows | SMB, MSSQL `xp_cmdshell`, PsExec |
| [Bedside](writeups/Bedside_HTB_Complete_Walkthrough.md) | Linux | `pdfminer.six` (`CVE-2025-64512`), LFI, PyTorch pickle |
| [Connected](writeups/connected_htb_writeup.md) | Linux | FreePBX SQLi (`CVE-2025-57819`), `incron` privesc |
| [DevHub](writeups/DevHub_HTB_Detailed_Writeup.md) | Linux | MCPJam (`CVE-2026-23744`), Jupyter token leak, local API |
| [Echoes in Orbit](writeups/Echoes_in_Orbit_Writeup.md) | Space Systems | CCSDS telecommand frames, CRC, stateful counters |
| [Enigma](writeups/HTB_Enigma_Complete_Writeup.md) | Linux | NFS, Roundcube, OpenSTAManager, OliveTin |
| [Espresso](writeups/Espresso_HTB_Writeup.md) | Reverse Engineering | ESP32 firmware dump, XOR decryption |
| [Helix](writeups/Helix_Complete_Writeup.md) | Linux | Apache NiFi, H2 JDBC injection, OPC UA |
| [Holmes 2025 1: The Card](writeups/Holmes_2025_1_The_Card_HTB_Sherlock_Writeup.md) | Sherlock (DFIR) | Web/WAF logs, CTI graph, malware hash analysis |
| [JobApplicant](writeups/JobApplicant_HTB_Sherlock_Writeup.md) | Sherlock (DFIR) | IIS webshell, Kerberoasting, AD CS, Golden Ticket |
| [Kobold](writeups/Kobold_HTB_Writeup.md) | Linux | MCPJam Inspector, PrivateBin, Docker socket |
| [Makesense](writeups/Makesense_HTB_Writeup.md) | Linux | SSH port forwarding, internal PHP OCR RCE |
| [Maze](writeups/HTB_Maze_Writeup.md) | Reversing / Forensics | PyInstaller, AES ZIP, PNG seed deobfuscation, ELF |
| [Nexus](writeups/Nexus_HTB_Writeup.md) | Linux | Gitea, Krayin CRM upload RCE, systemd timer traversal |
| [Paperwork](writeups/Paperwork_HTB_Writeup.md) | Linux | LPD injection, JetDirect PJL, `SCM_RIGHTS` FD passing |
| [Plug & Pray](writeups/Plug_and_Pray_HTB_Writeup.md) | Hardware / IoT | UPnP XML leak, SOAP diagnostic command injection |
| [Prison Escape](writeups/Prison_Escape_HTB_Writeup.md) | Hardware / RF | Omega RF protocol, CRC16 packet crafting |
| [Reactor](writeups/HTB_Reactor_Writeup.md) | Linux | Next.js React2Shell (`CVE-2025-55182`), Node.js Inspector |
| [Silentium](writeups/Silentium_HTB_Writeup.md) | Linux | Flowise 3.0.5 (`CVE-2025-58434`), Gogs (`CVE-2025-8110`) |
| [Stream](writeups/HTB_Stream_Walkthrough.md) | Linux | XXE, Spring Boot, ClickHouse, Kafka |
| [Survival of the Fittest](writeups/HTB_Survival_of_the_Fittest_Obsidian_FIXED%281%29.md) | Blockchain | Solidity missing access control, Foundry `cast` |
| [Window's Infinity Edge](writeups/Windows_Infinity_Edge_Writeup.md) | Forensics | PCAP analysis, SharPyShell ASPX, AES-CBC |
