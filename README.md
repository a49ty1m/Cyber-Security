<p align="center">
  <h1 align="center">🛡️ Cyber-Security Lab & Learning Portfolio</h1>
  <p align="center">
    <strong>An end-to-end, highly structured offensive & defensive security engineering system</strong><br>
    5 Execution Stages · 30 Core Modules · 17 Post-Hire Specializations · 88 Tool Checklists · 4,800+ Practical Tasks
  </p>
  <p align="center">
    <img src="https://img.shields.io/badge/Files-150%2B-blue" alt="Files">
    <img src="https://img.shields.io/badge/Tasks-4%2C800%2B-green" alt="Tasks">
    <img src="https://img.shields.io/badge/Tools-88-orange" alt="Tools">
    <img src="https://img.shields.io/badge/Stages-5%20%2B%20Shelf-purple" alt="Stages">
    <img src="https://img.shields.io/badge/Status-Active-brightgreen" alt="Status">
  </p>

---

**Author:** Aditya Mishra  
**Started:** October 2025  
**Core Directive:** Understand systems deeply enough to break them, analyze them, and remediate them at the packet and kernel level. Never run a tool I cannot explain.

> *"The goal is not to memorize tools — it's to understand systems deeply enough to break them and, more importantly, to fix them."*

---

## 🚀 Repository Architecture

This repository is an **active cyber-security engineering system** built around structured vulnerability research, rigorous methodology, and isolated lab environments. Every module pairs deep engineering fundamentals with hands-on lab tasks and verified command proofs.

> [!TIP]
> ### 💎 Best Navigated in Obsidian (Interactive Knowledge Graph & Seamless Traversal)
> This entire engineering curriculum is specifically structured and optimized for **[Obsidian](https://obsidian.md/)**.
>
> - **Interactive Bi-Directional Links:** The **Master Roadmap** (`Roadmap/`) and **Tool Mastery** (`Tools/`) guides leverage native Obsidian wikilinks (`[[Stage-1_Foundation]]`, `[[Nmap]]`, `[[Module#Topic]]`) enabling frictionless jumping across prerequisite concepts, tool mechanics, and proof gates.
> - **Interactive Graph View:** Visualize relationships, attack vectors, and cross-stage dependencies visually on Obsidian's local and global graph.
> - **Hover Previews:** Hover over any tool or stage link to inspect prerequisites, checklists, or command syntax without losing your place.
> - **Native Callouts & Task Checklists:** Interactive checkboxes (`- [ ]`) and styled operational callouts (`[!IMPORTANT]`, `[!NOTE]`, `[!CAUTION]`) render natively for a focused study terminal.
>
> ⚡ **Quick Setup:** Launch Obsidian ➔ Click **"Open folder as vault"** ➔ Select this repository's root `Cyber-Security/` folder.

### System Overview

| Area                           | Scope & Breakdown                                                                                                      | Primary Hub                                                                 |
| :----------------------------- | :--------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| 🗺️ **Master Roadmap**         | 5 sequential execution stages covering 30 core modules + proof gates *(Optimized for Obsidian)*                        | [Roadmap/README.md](Roadmap/README.md)                                      |
| 🛠️ **Tool Mastery Directory** | 88 comprehensive tool checklists arranged into a 4-tier operational hierarchy                                          | [Roadmap/Tools/README.md](Roadmap/Tools/README.md)                          |
| 🧪 **Hands-On Labs**           | Network exploitation, web security, Linux privilege escalation, and AD testing                                         | [Lab/README.md](Lab/README.md)                                              |
| 📦 **Post-Hire Shelf**         | 21 situational specializations (ICS/SCADA, Mobile, Web3, Forensics, Hardware, Automotive, Telecom, Advanced Internals) | [Roadmap/Stage-Last_Shelf_Post-Hire](Roadmap/Stage-Last_Shelf_Post-Hire.md) |
| 📚 **Literature Mapping**      | Exhaustive topic-by-topic cross-reference to primary security textbooks                                                | [Roadmap/book_to_phase_map.md](Roadmap/book_to_phase_map.md)                |

---

## 🧭 The 5-Stage Execution Framework

The curriculum follows a strict, dependency-driven execution order. Do not skip ahead without passing the designated **Stage Proof Gates**.

| Stage | Focus & Scope | Modules | Key Milestone / Gate |
| :-----: | :-------------- | :-------: | :--------------------- |
| 🔵 **[Stage 1: Foundation](Roadmap/Stage-1_Foundation.md)** | Hardware architecture, Linux/Windows internals, 7-layer networking, Cryptography, Auth & Web fundamentals | `01–07` | **Foundation Proof Gate** (10 PCAPs, admin baselines, 3 scripts, lab report) |
| 🟠 **[Stage 2: Offense I](Roadmap/Stage-2_Offense-I.md)** | OSINT, Port/Service Scanning, Service Enumeration, Database exploitation, Hash cracking, Initial compromise & PrivEsc | `08–13` | **Stage Gate 1** (Cold root on target, password hash extraction & cracking, PrivEsc) |
| 🟣 **[Stage 3: Web & App Sec](Roadmap/Stage-3_Web-and-App-Sec.md)** | OWASP Top 10, modern web attacks, session hijacking, Web server hacking, API security, Bug bounty methodology, SOC/IDS/CTI | `14–18` | **Stage Gate 2** (3+ HTB/THM writeups, full OWASP coverage, Linux+Windows privesc) |
| 🏢 **[Stage 4: Enterprise](Roadmap/Stage-4_Enterprise.md)** | Active Directory, Kerberos attacks, Cloud IAM, Kubernetes/Containers, Adversary Emulation, MITM, Social Engineering, Reporting | `19–26` | **Stage Gate 3** (End-to-end AD domain compromise, BloodHound graph analysis, 1 full report) |
| 🔬 **[Stage 5: Specialized](Roadmap/Stage-5_Specialized.md)** | Offensive C/C++ Dev, Custom C2 implants, AI/LLM Red Teaming, Red Team operations, Portfolio & CVE discovery | `27–30` | **Final Gate** (Custom C2 in lab, published AI security research, 3+ professional reports) |
| 📦 **[Post-Hire Shelf](Roadmap/Shelf_Post-Hire.md)** | Off-sequence electives (Wireless, Mobile, ICS/SCADA, Digital Forensics, Exploit Dev, GRC, Hardware Hacking, Automotive, Telecom, Advanced Internals) | `S01–S21` | *Unclaimed until operational on the job* |

---

## 🛠️ Tool Mastery Guides (88 Tools)

The repository features **88 structured tool guides** organized by tier in [Roadmap/Tools/README.md](Roadmap/Tools/README.md). Each guide includes core concepts, syntax, progressive lab exercises, expected outputs, common failure modes, and interview questions.

### Tier 1 — Core Engagement Essentials (10 Tools)
*Must be mastered before entering client or enterprise engagements.*

| Tool | Focus & Purpose | Guide |
| :----- | :---------------- | :-----: |
| 🔌 **Netcat** | TCP/UDP swiss-army knife, port scanning, raw connections, reverse/bind shells | [Open Guide](Roadmap/Tools/Tier-1_Core/Netcat.md) |
| 🦈 **Wireshark** | Deep packet inspection, protocol analysis, credential extraction, PCAP forensics | [Open Guide](Roadmap/Tools/Tier-1_Core/Wireshark.md) |
| 🗺️ **Nmap** | Host discovery, port scanning, service versioning, OS detection, NSE scripts | [Open Guide](Roadmap/Tools/Tier-1_Core/Nmap.md) |
| 🔥 **Hashcat** | GPU-accelerated hash cracking, wordlist mutations, rule-based attacks, masks | [Open Guide](Roadmap/Tools/Tier-1_Core/Hashcat.md) |
| 🔓 **Hydra** | High-speed network logon cracking (SSH, FTP, SMB, RDP, HTTP, Form-based) | [Open Guide](Roadmap/Tools/Tier-1_Core/Hydra.md) |
| 🐉 **LinPEAS** | Automated Linux privilege escalation enumeration and configuration audit | [Open Guide](Roadmap/Tools/Tier-1_Core/LinPEAS.md) |
| 💀 **Metasploit** | Full-scale penetration testing framework, exploit execution, Meterpreter handlers | [Open Guide](Roadmap/Tools/Tier-1_Core/Metasploit_Framework.md) |
| 🕷️ **Burp Suite** | Web application proxy, Repeater, Intruder, vulnerability scanner, custom extensions | [Open Guide](Roadmap/Tools/Tier-1_Core/Burp_Suite.md) |
| 🩸 **BloodHound** | Active Directory attack path discovery, Six Degrees of Domain Admin, cypher queries | [Open Guide](Roadmap/Tools/Tier-1_Core/BloodHound.md) |
| 🐍 **Impacket** | Python AD offensive tooling (`secretsdump`, `GetUserSPNs`, `wmiexec`, `ntlmrelayx`) | [Open Guide](Roadmap/Tools/Tier-1_Core/Impacket.md) |

> **Explore all 88 tools:** See [Roadmap/Tools/README.md](Roadmap/Tools/README.md) for **Tier 2 (Frequent — 44 tools)**, **Tier 3 (Situational — 26 tools)**, and **Tier 4 (Niche / Reference — 8 tools)**.

---

## 🧪 Hands-On Lab Environments

Theory without execution is dead weight. All knowledge is validated against isolated virtual machine environments and targets.

| Environment                   | Focus Area                                                                     |                       Entry Point                        |
| :---------------------------- | :----------------------------------------------------------------------------- | :------------------------------------------------------: |
| 🐧 **Metasploitable 2**       | Service enumeration, network-level exploitation, Linux post-exploitation       |  [53-Task Lab Guide](Lab/Metasploitable_2/TASK_LIST.md)  |
| 🌐 **OWASP Broken WebApps**   | OWASP Top 10 hands-on practice, Burp Suite testing, web vulnerability analysis | [50-Task Web Lab](Lab/OWASP_Broken_WebApps/TASK_LIST.md) |
| 🏰 **OverTheWire Bandit**     | Command line fluency, SSH configuration, Linux permissions, pipeline mastery   | [Bandit 0–34 Tracker](Lab/OverTheWire/Bandit/README.md)  |
| 🕸️ **OverTheWire Natas**     | Web security, HTTP, PHP source review, cookies, injection                      |  [Natas 0–34 Tracker](Lab/OverTheWire/Natas/README.md)   |
| 🎯 **TryHackMe / Enterprise** | Network architectures, Windows incident investigation, target challenge rooms  |            [THM Notes & Scenarios](Lab/THM/)             |
| 📖 **Lab Methodology Guide**  | Standardized lab workflow, capture requirements, and documentation rules       |              [Lab Guide](Lab/LAB_GUIDE.md)               |

---

## 📂 Repository Directory Layout

```
Cyber-Security/
├── Lab/                                      # Isolated practice environments & challenge writeups
│   ├── README.md                             # Lab hub & recommended execution order
│   ├── LAB_GUIDE.md                          # Standardized lab execution & writeup methodology
│   ├── Metasploitable_2/                     # Network exploitation lab (53 core tasks)
│   ├── OWASP_Broken_WebApps/                 # Web application vulnerability curriculum (50 core tasks)
│   ├── OverTheWire/                          # OverTheWire wargames index & tracks
│   │   ├── README.md                         # Wargames hub
│   │   ├── Bandit/                           # Linux CLI wargame (Levels 0–34; 0–18 complete)
│   │   └── Natas/                            # Web security wargame (Levels 0–34)
│   └── THM/                                  # TryHackMe machines, Hacker Holiday & Windows Incident Surface
│
├── Projects+Extras/                          # Builds, setup guides & Linux references
│   ├── README.md                             # Master project guide & mini-project index
│   ├── Kali_Setup_in_KVM.md                  # KVM virtual lab setup guide
│   ├── linux-Commands.md                     # Linux CLI reference
│   ├── Linux_Knowledge.md                    # Linux administration notes
│   ├── Key_logger/                           # Educational keylogger PoC (stub)
│   ├── password-checker/                     # Password checker data & tests
│   └── Password_Strength_Checker/            # Password strength checker project
│
├── Roadmap/                                  # Master Roadmap & Curriculum Engine
│   ├── README.md                             # Execution order, stage timelines & topic mapping
│   ├── Topic-Breakdown.md                    # Detailed curriculum topic breakdown
│   ├── Stage-1_Foundation.md                 # Modules 01–07: Architecture, OS, Network, Crypto
│   ├── Stage-2_Offense-I.md                  # Modules 08–13: Recon, Scanning, Enum, Exploitation
│   ├── Stage-3_Web-and-App-Sec.md            # Modules 14–18: Web/API Security & Defensive Tracks
│   ├── Stage-4_Enterprise.md                 # Modules 19–26: Active Directory, Cloud, Containers
│   ├── Stage-5_Specialized.md                # Modules 27–30: Exploit Dev, AI Red Team, Tradecraft
│   ├── Stage-Last_Shelf_Post-Hire.md         # Modules S01–S21: Post-hire specialization library
│   ├── book_to_phase_map.md                  # Comprehensive textbook-to-stage study crosswalk
│   ├── Prompt_to_Learn.md                    # Self-prompting and active recall framework
│   └── Tools/                                # 88 Tool Mastery Guides (Tiers 1–4)
│       ├── README.md                         # Tool directory index & tier matrix
│       ├── Tier-1_Core/                      # 10 core tools (Nmap.md, Wireshark.md, ...)
│       ├── Tier-2_Frequent/                  # 44 frequent tools + notes (Amass.md, Gobuster.md, ...)
│       ├── Tier-3_Situational/               # 26 situational tools + notes (Sysmon.md, OWASP_ZAP.md, ...)
│       └── Tier-4_Niche/                     # 8 niche & reference tools + notes (hping3.md, Ettercap.md, ...)
│
└── README.md                                 # ← Main portfolio hub
```

---

## ⏱️ Daily Engineering Protocol

Every single study and lab session adheres to a strict 3-step loop:

1. **Mechanism Before Tool:** Never launch a tool without understanding the RFC, protocol, or operating system mechanic it targets. Write technical notes first.
2. **Terminal Execution:** Wireshark running, tcpdump capturing, commands executed methodically with flags understood at the byte level.
3. **Proof Artifact:** Save the PCAP, log, or exploit output. Commit the lab writeup to Git. If it isn't documented with proof, the skill was not learned.

---

> ⚠️ **Disclaimer:** All tooling, methodologies, and technical documentation in this repository are maintained exclusively for **authorized educational research, defensive hardening, and authorized penetration testing** within isolated, owned lab environments. Unauthorized testing against systems without explicit, written permission is illegal.
