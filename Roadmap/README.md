# 🛡️ Cybersecurity Master Roadmap

> **Career Target:** Penetration Testing → Red Team Operations → Advanced Offensive Security → AI Red Teaming

---

### 🧭 Roadmap Navigation

| 🏠 Root | 🔵 Stage 1 | 🟠 Stage 2 | 🟣 Stage 3 | 🏢 Stage 4 | 🔬 Stage 5 | 📦 Shelf | 🛠️ Tools |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **YOU ARE HERE** | [[Cyber-Security/Roadmap/Stage-1_Foundation\|Foundation]] | [[Cyber-Security/Roadmap/Stage-2_Offense-I\|Offense I]] | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec\|Web & App Sec]] | [[Cyber-Security/Roadmap/Stage-4_Enterprise\|Enterprise]] | [[Cyber-Security/Roadmap/Stage-5_Specialized\|Specialized]] | [[Cyber-Security/Roadmap/Shelf_Post-Hire\|Post-Hire]] | [[Cyber-Security/Roadmap/Tools/README\|Tools Hub]] |

> [!TIP]
> Best navigated in **[Obsidian](https://obsidian.md/)**. Stage files are linked with wikilinks (`[[Stage-X#Heading|Title]]`). Open the repo as a vault for previews and graph view. On GitHub the wikilinks won't render, but the tables still read fine.

---

## 📍 Current Focus — 6-Month Window

> [!IMPORTANT]
> This is the **only** section that drives day-to-day work. Everything below it is reference. The roadmap is frozen for the window: no new modules, no new scope. New ideas go in the [[#🅿️ Parking Lot|Parking Lot]] and get looked at on review day, not mid-month.

- **Window start:** `2026-12-15` · **Window end:** start + 26 weeks
- **Goal (must):** pass the **🏁 Foundation Proof Gate** with evidence committed to this repo.
- **Stretch:** Footprinting (08) and Scanning (09) on real targets with writeups.
- **Not in this window:** everything from Module 10 onward. That is not failure, it is the plan.

| Month | Focus                                | Proof (commit it)                                                                                   |
| :---: | ------------------------------------ | --------------------------------------------------------------------------------------------------- |
|   1   | 02 Linux Administration              | Bandit 0–25, THM Linux Fundamentals, Linux admin baseline notes                                     |
|   2   | 04 Networking                        | 10 analysed PCAPs, one Scapy/socket port scanner                                                    |
|   3   | 07 Web Tech + 05 Cryptography        | HTTP/Burp notes, CryptoHack General 20+, script #3                                                  |
|   4   | 06 Auth Standards + 03 Windows Admin | JWT/OAuth lab notes, Windows admin baseline (needs a Windows VM, see [[#🛠️ Lab Setup\|Lab Setup]]) |
|   5   | 🏁 Foundation Proof Gate             | Lab report, 3 scripts, gaps closed                                                                  |
|   6   | 🟡 08 Recon + 09 Scanning            | THM Red Team Recon, Nmap room, 3 easy boxes with writeups                                           |

- **Module 01** runs in the background next to college (data structures and logic design already cover part of it). Only the essentials: memory layout, stack/heap, syscalls, hex/endianness, Python. It is not a 5–8 week block.
- **Cut from the window:** PQC, Zero Trust, Wireless/IoT scanning, "200+ OSINT techniques", *Windows Internals* book, mobile, SOC/SIEM, everything in Stage 3+.

### Monthly Review *(30 minutes, last day of the month)*

- Did the proof artifacts get committed? If not, that month is not done.
- Compute your real multiplier: `actual weeks ÷ roadmap weeks` for what you finished. Update the pace table below.
- Behind? Cut scope. Do not extend the deadline.
- Exam weeks get a reduced target decided in advance, not discovered afterwards.

---

## 🚀 Start Here & How To Use This Roadmap

1. **Orient:** Start at [[#📍 Current Focus — 6-Month Window|Current Focus]] above, verify [[#🛠️ Lab Setup|Lab Setup]], then open your active Stage file and follow the [[#⏱️ Daily Protocol|Daily Protocol]].
2. **One module at a time:** Follow Current Focus. Don't pick modules by mood or try to add everything at once.
3. **Quality over speed:** Hands-on labs and proof artifacts are mandatory; reading is the fallback, not the plan. Don't skip Stage 1 foundations (deferred Stage 1 topics like PQC and Zero Trust return after the 6-month window).
4. **Reference, not a checklist to cram:** The Execution Order, Learning Matrix, and Stage files are a knowledge base — look things up as needed, and track progress via Monthly Reviews and repo commits.
5. **Targeted jumps** (e.g., Web Security first for a specific goal) are allowed only on a review day, never mid-month.

> [!info]- 📦 2025–2026 Expansion Additions & Target Outcomes *(merged from legacy `START_HERE`)*
> **7 Additions Integrated (55–60% → 85%+ modern threat coverage):**
> - **Post-Quantum Cryptography (PQC)** → Stage 1, Module `05` (Topic 6) *(after 6-month window)*
> - **Zero Trust Architecture (ZTA)** → Stage 1, Module `06` (Topic 7) *(after 6-month window)*
> - **Advanced OSINT** → Stage 2, Module `08`
> - **Mobile Application Security** → Stage 3, Module `17B` *(high-demand specialty)*
> - **Supply Chain Security** → Stage 4, Module `21` *(SBOM, Cosign, SLSA)*
> - **SOC & SIEM Engineering** → Stage 4, Module `19A` *(purple-team / IR versatility)*
> - **Hands-On Malware Analysis** → Stage 5, Module `27B` *(practical RE & memory forensics)*
>
> **What You'll Achieve:**
> - **Mobile & AppSec:** Analyze Android APKs with MobSF + Frida and bypass iOS SSL pinning (`17B`), alongside core web/API/network pentesting.
> - **Purple Team & Detection:** Write Sigma and KQL detection rules across Splunk, Elastic, and Sentinel (`19A`, `22`).
> - **Malware & Supply Chain:** Perform static/dynamic malware analysis and memory forensics with FLARE VM, REMnux, Ghidra, and Volatility 3 (`25`, `27B`), and assess CI/CD and container supply chain risks (`21`).
> - **Modern Architecture:** Understand quantum-resistant cryptography (`05`) and Zero Trust identity-centric controls (`06`).

---

## 🎯 Execution Order — 5 Stages

> [!NOTE]
> - 🔴 Master before moving on · 🟡 Learn solid, keep moving · 🔵 Conceptual (hands-on later)
> - **Window:** 🎯 Must · 🟡 Stretch · 🔬 Background · ⏭️ After the window
> - **Follow the table order, not the module numbers.** Numbers are IDs and stay fixed so your stage files and links don't break.
> - Time estimates are roadmap pace (4–6 h/day of hands-on work). See the pace table below for the real number.

> [!info]- 🧭 Why this order? (Ordering Guidance)
> - **Stage 1 (`02 → 04 → 07 → 05 → 06 → 03`):** `07` moves ahead of `06` because sessions, JWT, and OAuth rest on HTTP, cookies, and headers — learning auth before web basics makes it harder. Windows (`03`) stays last in Stage 1: lowest priority of the six, but needed before Stage Gate 1.
> - **Stage 2 & 3 (`11` moves to Stage 3):** Module `11` (Database Security) is mostly SQLi, so it leads straight into `14` (Web App Hacking). Stage Gate 1 doesn't need it.
> - **Stage 4 (`19 → 23 → 26 → Gate 3 → 24 → 20 → 21 → 17B → 19A → 22 → 25`):** `23` (Sniffing/Responder/NTLM relay) feeds directly into AD attacks, and `26` (Reporting) is required to pass Stage Gate 3. `17B` (Mobile) and `19A` (SOC) drop to 🟡 and move later — Mobile is a specialty, and SOC only matters before Purple Teaming (`22`), not before offense.
> - **Stage 5 (`27B → 27 → 29 → 27C → 28 → 30`):** `27B` (Malware Analysis) comes before `27` (Offensive Dev) so you analyse malware before writing evasion code. `29` (Red Team Ops) comes before `28` (AI Red Teaming) to match the career target chain.

| # | Module | Depth | Roadmap est. | Window |
| :---: | --- | :---: | :---: | :---: |
| 01 | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 01: Fundamentals\|Fundamentals]], hardware, OS, memory, data representation, programming | 🔴 | 5–8 wks | 🔬 essentials only |
| 02 | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 02: Linux Administration\|Linux Administration]] | 🔴 | 1.5–2 wks | 🎯 |
| 04 | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 04: Networking Fundamentals\|Networking Fundamentals]] | 🔴 | 2.5–4 wks | 🎯 |
| 07 | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 07: Web Technology Fundamentals\|Web Technology Fundamentals]], HTTP, cookies, CORS, REST | 🔴 | 1–1.5 wks | 🎯 |
| 05 | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 05: Cryptography\|Cryptography]], core concepts, attacks + PQC 🆕 | 🔴 | 1.5–2 wks | 🎯 *(PQC after window)* |
| 06 | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 06: Authentication Standards\|Authentication Standards]], sessions, JWT, OAuth, MFA + Zero Trust 🆕 | 🔴 | 1.5–2 wks | 🎯 *(ZTA after window)* |
| 03 | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 03: Windows Administration\|Windows Administration]] | 🟡 | 2–2.5 wks | 🎯 |
| 🏁 | [[Cyber-Security/Roadmap/Stage-1_Foundation#🏁 Foundation Proof Gate\|Foundation Proof Gate]]: 10 PCAPs, admin baselines, 3 scripts, lab report | — | — | 🎯 |
| 08 | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 08: Footprinting & Reconnaissance\|Footprinting & Reconnaissance]] + Advanced OSINT 🆕 | 🔴 | 1.5–2 wks | 🟡 |
| 09 | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 09: Scanning\|Scanning]] + Wireless & IoT 🆕 | 🔴 | 1.5 wks | 🟡 |
| 10 | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 10: Enumeration\|Enumeration]] | 🔴 | 1.5 wks | ⏭️ first up |
| 12 | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 12: Password Cracking & Hash Analysis\|Password Cracking & Hash Analysis]] | 🔴 | 1 wk | ⏭️ |
| 13 | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 13: System Hacking & Initial Compromise\|System Hacking & Initial Compromise]] | 🔴 | 4–5 wks | ⏭️ |
| 🏁 | [[Cyber-Security/Roadmap/Stage-2_Offense-I#🏁 Stage Gate 1 — Host Dominance & Privilege Escalation\|Stage Gate 1]]: root a box, dump and crack a hash, escalate privileges | — | — | ⏭️ |
| 11 | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 11: Database Security\|Database Security]] (moved here: it is SQLi, so it leads into web hacking) | 🟡 | 1.5–2 wks | ⏭️ |
| 14 | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 14: Web Application Hacking\|Web Application Hacking]], SQLi, XSS, SSRF, IDOR, XXE | 🔴 | 2–3 wks | ⏭️ |
| 15 | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 15: Session Hijacking & Token Attacks\|Session Hijacking & Token Attacks]] | 🔴 | 1 wk | ⏭️ |
| 16 | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 16: Web Server Hacking\|Web Server Hacking]] | 🔴 | 1 wk | ⏭️ |
| 17 | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 17: API Security\|API Security]] | 🔴 | 1 wk | ⏭️ |
| 18 | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 18: Bug Bounty Methodology\|Bug Bounty Methodology]] | 🔴 | 1–2 wks | ⏭️ |
| ∥ | Parallel tracks, absorb, never block: [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Side-Track A: Detection Engineering & SOC Operations\|Detection]], [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Side-Track B: IDS, Firewalls, and Honeypots\|IDS/Honeypots]], [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Side-Track C: Cyber Threat Intelligence (CTI) & Attack Surface Management\|CTI/OSINT]] | 🟡 | ongoing | ⏭️ |
| 🏁 | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#🏁 Stage Gate 2 — Web Application Security Gate\|Stage Gate 2]]: 3+ writeups, OWASP Top 10, privesc demonstrated | — | — | ⏭️ |
| 19 | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 19: Active Directory & Entra ID\|Active Directory & Entra ID]] | 🔴 | 2–3 wks | ⏭️ |
| 23 | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 23: Sniffing & Spoofing\|Sniffing & Spoofing]] (moved up: Responder and NTLM relay feed straight into AD attacks) | 🟡 | 1 wk | ⏭️ |
| 26 | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 26: Pentest Methodologies & Report Writing\|Pentest Methodologies & Report Writing]] (moved up: Gate 3 needs a professional report) | 🔴 | 1 wk | ⏭️ |
| 🏁 | [[Cyber-Security/Roadmap/Stage-4_Enterprise#🏁 Stage Gate 3 — Enterprise Domain Compromise & Reporting\|Stage Gate 3]]: AD domain attack, BloodHound exports, professional report | — | — | ⏭️ |
| 24 | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 24: Social Engineering\|Social Engineering]] | 🟡 | 1 wk | ⏭️ |
| 20 | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 20: Cloud Computing\|Cloud Computing]] | 🔴 | 2–3 wks | ⏭️ |
| 21 | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 21: Container & Orchestration Security\|Container & Orchestration Security]] + Supply Chain 🆕 | 🔴 | 1 wk | ⏭️ |
| 17B | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 17B: Mobile Application Security\|Mobile Application Security]] 🆕 (moved back: specialty, not core for entry-level pentest) | 🟡 | 1–1.5 wks | ⏭️ |
| 19A | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 19A: SOC & Security Operations\|SOC & Security Operations]] 🆕 (moved back: needed before purple teaming, not before offense) | 🟡 | 2–3 wks | ⏭️ |
| 22 | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 22: Adversary Emulation & Purple Teaming\|Adversary Emulation & Purple Teaming]] | 🔴 | 1 wk | ⏭️ |
| 25 | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 25: Malware & Weaponization (Conceptual)\|Malware & Weaponization]] (conceptual) | 🔵 | 1 wk | ⏭️ |
| 27B | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 27B: Hands-On Malware Analysis & Reverse Engineering\|Malware Analysis]] 🆕 (before 27: understand malware before building evasion) | 🔴 | 3–4 wks | ⏭️ |
| 27 | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 27: Offensive Development & Tooling\|Offensive Development & Tooling]] | 🔴 | 4–6 wks | ⏭️ |
| 29 | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 29: Red Team Operations & Tradecraft\|Red Team Operations & Tradecraft]] | 🔴 | 2–3 wks | ⏭️ |
| 27C | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 27C: Vulnerability Research & Fuzzing\|Vulnerability Research & Fuzzing]] 🆕 | 🔴 | 2–3 wks | ⏭️ |
| 28 | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 28: AI & LLM Red Teaming\|AI & LLM Red Teaming]] | 🔴 | 4–6 wks | ⏭️ |
| 30 | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 30: Proof of Work & Career Portfolio\|Proof of Work & Career Portfolio]] | 🔴 | ongoing | ⏭️ |
| 🏁 | [[Cyber-Security/Roadmap/Stage-5_Specialized#🏁 Final Gate — Mastery & Career Validation\|Final Gate]]: custom C2, published research, reports, OSCP | — | — | ⏭️ |

---

## ⏳ Time Reality Check

The stage totals below are the sums of the module estimates above. The previous version quoted different totals in different places (Stage 1 as "3–4 months" when its modules add up to 15–22 weeks, Stage 2 as 7–9, 11–13 and 10–14 weeks in three spots), so this table replaces them.

| Stage | Modules | Roadmap pace (4–6 h/day) | Current pace (×1.5–2) |
| --- | --- | :---: | :---: |
| 1 Foundation | 01–07 | 15–22 wks (3.5–5 mo) | 5–10 mo |
| 2 Offense I | 08–13 | 11–13 wks (2.5–3 mo) | 4–6 mo |
| 3 Web & App | 14–18 (+17B) | 7–9.5 wks (~2 mo) | 2.5–4.5 mo |
| 4 Enterprise | 19–26 (+19A) | 12–15 wks (3–3.5 mo) | 4–7 mo |
| 5 Specialized | 27–29 (+27B, 27C) | 15–22 wks (3.5–5 mo) | 5–10 mo |
| **Total** | **33 modules** | **~14–19 months** | **~21–38 months** |

> [!WARNING]
> Current pace assumes 3–4 h on weekdays, a little more on weekends, and college taking the rest. The ×1.5–2 multiplier is an estimate. Replace it with your measured number after Month 1. It drops when hours go up (breaks, after graduation). Skipping labs, passive watching, and ignoring gates make it worse.

---

## ⏱️ Daily Protocol

This replaces the old 4-phase loop. It matches how the work actually gets done.

**Core rule:** pick 2–3 points from the stage-file checkboxes (e.g. *"Master the Fetch-Decode-Execute cycle"*), time-box them to the time you actually have, then work in this order:

1. **Points**, hardest first, while energy is high. Default ~30 min per point; lab-heavy points (e.g. Nmap) get longer.
2. **The matching lab** for those points.
3. **Books**, only if the lab left a gap. Reading is the fallback, not the plan.
4. **TryHackMe**, 1 room. Mandatory daily anchor.
5. **OverTheWire**, only if time is left (30–45 min, target 1 Bandit + 1 Natas level).
6. **Anything else**, only if time is left.

- **Daily goal:** at least 3 points done, or the scheduled points if they're bigger.
- **Writeup:** write up each point right after finishing it in the running note, including anything worth mentioning. No batched writeup block at the end.

### Session Tiers

| Tier | Time | Minimum |
| :--- | :---: | --- |
| 🟢 Full | 3–4 h | 3 points + lab + 1 THM room (+ OverTheWire if time) |
| 🟡 Light | 1.5–2 h | 2 points + 1 THM room |
| 🔴 Floor | 45 min | 1 point + its writeup |

A Floor day still counts. A zero day doesn't. When focus dies halfway through a Full session, drop a tier instead of drifting on social media.

### Weekly Rhythm

- **Weekdays:** protocol above, inside whatever time is left after college. Lectures don't count as study hours.
- **Weekend:** programming track (scripts, socket tools, log parsers per Module 01–07 list), plus catch-up on missed points.
- **Review (once a week, 15 min):** points done vs planned, THM rooms done, writeups committed.

### Platform Pools

| Pool | Platforms | Use |
| :--- | --- | --- |
| Anchor | TryHackMe | Every day, 1 room |
| Short *(fits in 30–45 min)* | OverTheWire, Root Me, picoCTF, SadServers | Filler when time is left |
| Long *(a real session)* | HTB Academy, PortSwigger Web Academy, VulnHub, Metasploitable / DVWA / Juice Shop | Weekend and lab-heavy points |

---

## 🛠️ Lab Setup

| Layer | Setup |
| :--- | --- |
| Host | Fedora (primary system) |
| Attack box | Kali Linux in a KVM VM |
| Windows | Used for gaming today. No Windows lab VM yet. |
| Remote access | OpenSSH, Tailscale |

- **Comfortable with:** Kali CLI, Nmap, Wireshark, Gobuster, KVM, OpenSSH, John the Ripper, Python, Bash, PowerShell, Tailscale.
- **Used a little:** tcpdump, ffuf, Nikto, WhatWeb.
- **Not yet touched:** Burp Suite, Metasploit, Hashcat, Impacket, BloodHound (first needed in Stage 2–4).

> [!WARNING]
> **Gap to close before Month 4:** Module 03 and later Stage Gate 1 need a Windows target. Set up a Windows evaluation VM in KVM, snapshotted, on an isolated network. Don't practise attacks on your gaming install.

**Rules:** snapshot before every lab, isolated virtual network for anything offensive, only attack what you own or are explicitly authorised to test.

> [!note]- 📦 Specialized Lab VMs & Free Tools *(Stages 3–5 — defer until needed)*
> All specialized stacks below are free or offer free/dev tiers:
> - **Mobile Security (`17B`):** Frida + Objection, MobSF, Drozer, Android Studio, Genymotion (free tier)
> - **SOC / SIEM (`19A`):** Splunk (free dev license), Elastic Stack, Microsoft Sentinel (Azure free trial)
> - **Malware Analysis (`25` / `27B`):** FLARE VM (Windows VM), REMnux (Linux VM), Ghidra, Volatility 3, x64dbg

---

## 📚 Module Learning Matrix

Tools, reading and checkpoints per module. Open the stage you're in.

> [!info]+ 🔵 Stage 1: Foundation (01–07)
> | Module | Core Tools | Required Reading | CTF / Lab Checkpoints |
> | :---: | --- | --- | --- |
> | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 01: Fundamentals\|01 Fundamentals]] | Python, GCC/Clang, `gdb`, hex editors, `strace` | *Hacking: The Art of Exploitation* Ch.1-3; *Computer Systems: A Programmer's Perspective* Ch.2-3 | [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) 0–10 |
> | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 02: Linux Administration\|02 Linux Admin]] | `bash`, `systemctl`, `iptables`, `ssh`, `ps/top`, `journalctl` | *The Linux Command Line* (full); RTFM §Linux Admin; *Linux Basics for Hackers* Ch.1-8 | [Bandit](https://overthewire.org/wargames/bandit/) 11–25; [THM: Linux Fundamentals](https://tryhackme.com/module/linux-fundamentals) 1–3 |
> | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 03: Windows Administration\|03 Windows Admin]] | PowerShell, Sysinternals, Event Viewer, `whoami /all`, Registry Editor | *PowerShell for Sysadmins* Ch.1-6; Operator Handbook §Windows; *Windows Internals Part 1* Ch.1-5 (⏭️ after window) | [THM: Windows Fundamentals](https://tryhackme.com/module/windows-fundamentals) 1–3; [HTB Academy: Windows Fundamentals](https://academy.hackthebox.com/module/details/49) |
> | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 04: Networking Fundamentals\|04 Networking]] | Wireshark, `tcpdump`, `nmap`, `ping`, `traceroute`, `dig`, `netcat` | *TCP/IP Illustrated Vol.1* Ch.1-4, 17-18; *The Tangled Web* Ch.1-2; BTFM §Networking | [Wireshark Sample Captures](https://wiki.wireshark.org/SampleCaptures) (10 PCAPs); [THM: Network Services](https://tryhackme.com/room/networkservices) 1–2; [PortSwigger: HTTP basics](https://portswigger.net/web-security/learning-path) |
> | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 05: Cryptography\|05 Cryptography]] | `openssl`, `hashcat`, `john`, Python `cryptography`, CyberChef | *Serious Cryptography* Ch.1-9; *Cryptography Engineering* Ch.1-5; RTFM §Crypto | [CryptoHack](https://cryptohack.org/challenges/) General (20+); [THM: Crypto 101](https://tryhackme.com/room/encryptioncrypto101) |
> | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 06: Authentication Standards\|06 Auth Standards]] | Burp Suite, `jwt_tool`, DevTools, Postman, `jwt.io` | *OAuth 2.0 Simplified*; *Web Application Hacker's Handbook* Ch.6-7; PortSwigger Auth guide | [PortSwigger: Authentication](https://portswigger.net/web-security/authentication); [THM: Authenticate](https://tryhackme.com/room/authenticatethm); [THM: OWASP Top 10](https://tryhackme.com/room/owasptop10) |
> | [[Cyber-Security/Roadmap/Stage-1_Foundation#Module 07: Web Technology Fundamentals\|07 Web Tech]] | `curl`, Postman, Burp Suite, DevTools (Network/Console) | *HTTP: The Definitive Guide* Ch.1-6; *The Tangled Web* Ch.3-9; PortSwigger HTTP guide | [THM: Web Fundamentals](https://tryhackme.com/module/web-fundamentals). (Request smuggling moved to Module 14, it is advanced.) |

> [!warning]- 🟠 Stage 2: Offense I (08–13)
> | Module | Core Tools | Required Reading | CTF / Lab Checkpoints |
> | :---: | --- | --- | --- |
> | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 08: Footprinting & Reconnaissance\|08 Footprinting]] | `subfinder`, `amass`, `assetfinder`, `httpx`, `theHarvester`, `shodan-cli` | *Open Source Intelligence Techniques* (Bazzell) Ch.1-5; RTFM §Recon; Operator Handbook §OSINT | [THM: Red Team Recon](https://tryhackme.com/room/redteamrecon); [HTB Challenges](https://app.hackthebox.com/challenges); OSINT CTF exercises |
> | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 09: Scanning\|09 Scanning]] | `nmap`, `masscan`, `rustscan`, NSE scripts, `nuclei` | *Nmap Network Scanning* Ch.1-8; RTFM §Scanning; Operator Handbook Ch.2 | [HTB Machines](https://app.hackthebox.com/machines) (Lame, Legacy, Blue); [THM: Nmap](https://tryhackme.com/room/furthernmap); [THM: Network Services](https://tryhackme.com/room/networkservices); [PentesterLab](https://pentesterlab.com/) |
> | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 10: Enumeration\|10 Enumeration]] | `enum4linux-ng`, `smbclient`, `netexec`, `ldapsearch`, `snmpwalk`, `gobuster` | *The Hacker Playbook 3* Ch.3; RTFM §Enumeration; *Penetration Testing* (Weidman) Ch.5 | [HTB Machines](https://app.hackthebox.com/machines) (Jerry, Nibbles, Networked); [THM: SMB](https://tryhackme.com/room/smb); [THM: Active Directory](https://tryhackme.com/room/winadbasics) |
> | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 11: Database Security\|11 Database Security]] | `sqlmap`, MySQL/PostgreSQL/MSSQL clients, `nosqlmap`, `redis-cli` | WAHH Ch.9; *SQL Injection Attacks and Defense* Ch.1-6 | [PortSwigger: SQL Injection](https://portswigger.net/web-security/sql-injection); [HTB: Popcorn](https://app.hackthebox.com/machines/Popcorn); [THM: SQL Injection](https://tryhackme.com/room/sqlinjectionlm) |
> | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 12: Password Cracking & Hash Analysis\|12 Password Cracking]] | `hashcat`, `john`, `hydra`, `cewl`, `crunch`, `secretsdump.py` | *Hash Crack* (Picolet); RTFM §Passwords; Operator Handbook §Cracking | [THM: Password Attacks](https://tryhackme.com/room/passwordattacks); [THM: Crack the Hash](https://tryhackme.com/room/crackthehash); [HTB Challenges](https://app.hackthebox.com/challenges) |
> | [[Cyber-Security/Roadmap/Stage-2_Offense-I#Module 13: System Hacking & Initial Compromise\|13 System Hacking]] | Metasploit, `msfvenom`, `nc`/`socat`, LinPEAS/WinPEAS, GTFOBins, PowerUp | *Metasploit: The Penetration Tester's Guide* Ch.1-9; *The Hacker Playbook 3* Ch.4-5; RTFM §PrivEsc | [HTB Machines](https://app.hackthebox.com/machines) (Shocker, Beep, Devel, Optimum, Grandpa, Granny); [THM: Linux PrivEsc](https://tryhackme.com/room/linuxprivesc); [THM: Windows PrivEsc](https://tryhackme.com/room/windows10privesc) |

> [!abstract]- 🟣 Stage 3: Web & App Sec (14–18)
> | Module | Core Tools | Required Reading | CTF / Lab Checkpoints |
> | :---: | --- | --- | --- |
> | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 14: Web Application Hacking\|14 Web App Hacking]] | Burp Suite Pro, `sqlmap`, `ffuf`, `commix`, `xsstrike`, `dalfox` | WAHH Ch.8-13; *Real-World Bug Hunting* Ch.1-8 | [PortSwigger Academy](https://portswigger.net/web-security) (SQLi, XSS, SSRF, XXE, path traversal, [request smuggling](https://portswigger.net/web-security/request-smuggling)); [HTB](https://app.hackthebox.com/machines) (Markup, Driver) |
> | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 15: Session Hijacking & Token Attacks\|15 Session & Tokens]] | Burp (Sequencer/Repeater), `jwt_tool`, Cookie Editor, DevTools | WAHH Ch.7; PortSwigger JWT guide | [PortSwigger: JWT](https://portswigger.net/web-security/jwt); [THM: Post Request Box](https://tryhackme.com/room/postrequestbox); [HTB: Pikaboo](https://app.hackthebox.com/machines/Pikaboo) |
> | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 16: Web Server Hacking\|16 Web Server Hacking]] | `nikto`, `whatweb`, `ffuf`, `git-dumper`, `davtest` | *The Hacker Playbook 3* Ch.6; RTFM §Web Servers | [HTB](https://app.hackthebox.com/machines) (Mirai, Shocker); [PortSwigger: Directory Traversal](https://portswigger.net/web-security/file-path-traversal) |
> | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 17: API Security\|17 API Security]] | Postman, `kiterunner`, `arjun`, `ffuf`, Altair, `grpc_cli` | *Hacking APIs* (Corey Ball); OWASP API Top 10; PortSwigger API guide | [PortSwigger: API Testing](https://portswigger.net/web-security/api-testing); [HTB](https://app.hackthebox.com/machines) (JSON, DevOops); [THM: API Hacking](https://tryhackme.com/room/apihacking) |
> | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 17B: Mobile Application Security\|17B Mobile]] 🆕 | Android Studio, ADB, Frida, Objection, MobSF, JADX, APKTool, drozer, Genymotion | *Mobile Application Hacker's Handbook*; OWASP MSTG; *Android Hacker's Handbook*; *iOS Application Security* | [OWASP UnCrackable Apps](https://github.com/OWASP/owasp-mstg); [InsecureBankv2](https://github.com/dineshshetty/Android-InsecureBankv2); [DVIA-v2](https://github.com/prateek147/DVIA-v2) |
> | [[Cyber-Security/Roadmap/Stage-3_Web-and-App-Sec#Module 18: Bug Bounty Methodology\|18 Bug Bounty]] | `subfinder`, `nuclei`, `subjack`, `trufflehog`, GitHub dorking | *Real-World Bug Hunting*; *Bug Bounty Bootcamp* (Vickie Li) Ch.1-15 | 3+ public report writeups; [HTB Academy: Bug Bounty Hunter](https://academy.hackthebox.com/path/preview/bug-bounty-hunter); [HackerOne Hacktivity](https://hackerone.com/hacktivity) |

> [!example]- 🏢 Stage 4: Enterprise (19–26)
> | Module | Core Tools | Required Reading | CTF / Lab Checkpoints |
> | :---: | --- | --- | --- |
> | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 19: Active Directory & Entra ID\|19 Active Directory]] | BloodHound/SharpHound, Rubeus, Mimikatz, Impacket, PowerView, Certify | *Active Directory Security* (Schroeder); *Attacking Active Directory* (Mayfly); RTFM §AD | [HTB](https://app.hackthebox.com/machines) (Forest, Sauna, Cascade, Resolute, Blackfield); [THM: Attacking Kerberos](https://tryhackme.com/room/attackingkerberos); [THM: Breaching AD](https://tryhackme.com/room/breachingad); [THM: Attacktive Directory](https://tryhackme.com/room/attacktivedirectory) |
> | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 19A: SOC & Security Operations\|19A SOC Ops]] 🆕 | Splunk (free dev), Elastic Stack, Sentinel (free trial), Sysmon, Sigma (KQL/SPL), YARA, Velociraptor | *Applied Incident Response* (Anson); *Blue Team Handbook*; vendor docs | [Boss of the SOC](https://cyberdefenders.org/blueteam-ctf-challenges/); [Splunk Attack Range](https://github.com/splunk/attack_range); build a Sysmon + SIEM detection lab |
> | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 20: Cloud Computing\|20 Cloud Security]] | AWS CLI, Azure CLI, `gcloud`, Pacu, ScoutSuite, Prowler, `s3scanner` | *Hands-On AWS Penetration Testing* (Gilbert); *Cloud Security Handbook* Ch.1-8 | [THM: Cloud Security](https://tryhackme.com/module/cloud-security); [HTB Cloud Labs](https://app.hackthebox.com/machines); [flAWS.cloud](http://flaws.cloud/) |
> | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 21: Container & Orchestration Security\|21 Containers & K8s]] | Docker, `kubectl`, `kube-hunter`, `kube-bench`, `deepce`, `cdk-go` | *Container Security* (Liz Rice); *Kubernetes Security* Ch.1-6; RTFM §Containers | [THM: Intro to Docker](https://tryhackme.com/room/introtodocker); [HTB](https://app.hackthebox.com/machines) (Pit, Epsilon); [Kubernetes Goat](https://madhuakula.com/kubernetes-goat/) |
> | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 22: Adversary Emulation & Purple Teaming\|22 Adversary Emulation]] | ATT&CK Navigator, Atomic Red Team, Caldera, Sigma | *Adversarial Tradecraft in Cybersecurity* (Borges); MITRE ATT&CK docs | [MITRE ATT&CK](https://attack.mitre.org/) run 10+ techniques; [Atomic Red Team](https://atomicredteam.io/); build detections in the lab SIEM |
> | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 23: Sniffing & Spoofing\|23 Sniffing & Spoofing]] | Wireshark, `responder`, `bettercap`, `ntlmrelayx.py`, `ettercap`, `mitmproxy` | *The Hacker Playbook 3* Ch.3; RTFM §MITM; Operator Handbook §Lateral Movement | [THM: Wireshark 101](https://tryhackme.com/room/wireshark101); [THM: Responder](https://tryhackme.com/room/responder); [HTB](https://app.hackthebox.com/machines) (Access, Active); MITM lab on an isolated network |
> | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 24: Social Engineering\|24 Social Engineering]] | GoPhish, Evilginx2, SET, Hunter.io, Maltego | *Social Engineering: The Science of Human Hacking* (Hadnagy); *The Art of Deception* (Mitnick) | Phishing campaign in the lab; [THM: Phishing Analysis](https://tryhackme.com/room/phishingemails1); pretexting practice |
> | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 25: Malware & Weaponization (Conceptual)\|25 Malware (conceptual)]] | `x64dbg`, Ghidra, Process Hacker, Volatility 3, OLETools, CyberChef | *Practical Malware Analysis* Ch.1-12; *Malware Analyst's Cookbook* Ch.1-8 | Analyse 5 samples in [FLARE VM](https://github.com/mandiant/flare-vm); [THM: Malware Analysis](https://tryhackme.com/room/malmalintrooverview); [HTB Reverse Engineering](https://app.hackthebox.com/challenges) |
> | [[Cyber-Security/Roadmap/Stage-4_Enterprise#Module 26: Pentest Methodologies & Report Writing\|26 Pentest Reporting]] | Markdown/LaTeX, Typora, Obsidian, Git, CVSS calculator, templates | *The Art of Network Penetration Testing* (Royce Davis) Ch.10; public sample reports | 3 full reports to the [PTES standard](http://www.pentest-standard.org/); peer review; portfolio-ready format |

> [!tip]- 🔬 Stage 5: Specialized (27–30)
> | Module | Core Tools | Required Reading | CTF / Lab Checkpoints |
> | :---: | --- | --- | --- |
> | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 27: Offensive Development & Tooling\|27 Offensive Dev]] | Visual Studio, C/C++, Go, Rust, `x64dbg`, `msfvenom`, BOF compilers | *Red Team Development and Operations* Ch.1-12; *Black Hat Go* Ch.1-9; *Offensive Rust* | Custom shellcode loader; AMSI/ETW bypass PoC; [HTB Offensive Development](https://app.hackthebox.com/challenges) |
> | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 27B: Hands-On Malware Analysis & Reverse Engineering\|27B Malware Analysis]] 🆕 | Ghidra, IDA Pro, `x64dbg`, Volatility 3, Cuckoo, YARA, ProcMon | *Practical Malware Analysis*; *Malware Analyst's Cookbook*; *The Art of Memory Forensics* | 10+ samples in [FLARE VM](https://github.com/mandiant/flare-vm) / [REMnux](https://remnux.org/); [Malware Traffic Analysis](https://www.malware-traffic-analysis.net/); write YARA rules |
> | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 27C: Vulnerability Research & Fuzzing\|27C Vuln Research]] 🆕 | AFL++, LibFuzzer, honggfuzz, Ghidra, BinDiff, `pwntools`, CodeQL | *The Fuzzing Book*; *A Bug Hunter's Diary*; *The Art of Software Security Assessment* | Fuzz 5+ targets; find 1+ CVE-worthy bug; exploit PoC; [Fuzzing101](https://github.com/antonio-morales/Fuzzing101) |
> | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 28: AI & LLM Red Teaming\|28 AI Red Teaming]] | Python, OpenAI/Anthropic APIs, LangChain, HuggingFace, prompt-injection frameworks | *AI Security* (Emily Fox); arXiv LLM security papers; OWASP LLM Top 10 | [Gandalf](https://gandalf.lakera.ai/) all levels; prompt-injection CTF; RAG poisoning PoC; document 3 novel attacks |
> | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 29: Red Team Operations & Tradecraft\|29 Red Team Ops]] | Sliver/Mythic C2, Cobalt Strike (conceptual), OPSEC tooling | *Red Team Development and Operations* Ch.13-20; *Operator Handbook*; MITRE ATT&CK | Design a campaign plan; multi-stage lab attack with [Sliver](https://github.com/BishopFox/sliver); document OPSEC |
> | [[Cyber-Security/Roadmap/Stage-5_Specialized#Module 30: Proof of Work & Career Portfolio\|30 Portfolio & Career]] | GitHub, LinkedIn, blog, OSCP/CRTO study, bounty platforms | *The Hacker Playbook 3* Ch.9; career guides; OSCP syllabus | [OSCP](https://www.offsec.com/courses/pen-200/); 5+ GitHub repos; 3 technical blog posts; 1 CVE or bounty submission |

---

### 🎯 Practice Platforms — Tiered List

#### Beginner

| Platform | Notes |
| ---------- | ------- |
| [TryHackMe](https://tryhackme.com) ✓ | Daily anchor — guided rooms, good for concept introduction |
| [OverTheWire: Bandit → Natas](https://overthewire.org/wargames/) ✓ | Linux fundamentals and web basics via wargames |
| [picoCTF / picoGym](https://picoctf.org) ✓ | Small, accessible CTF challenges across categories |
| [Hacker101 CTF](https://ctf.hacker101.com) ✓ | Good first web-hacking flags, HackerOne-linked |
| [CTFlearn](https://ctflearn.com) | Small easy challenges across categories — low friction entry |

#### Intermediate

| Platform | Notes |
| ---------- | ------- |
| [HTB Starting Point → easy/medium retired boxes](https://hackthebox.com) ✓ | Unguided boxes, closer to real work |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) ✓ | Best web training that exists — free, lab-driven, no hand-holding |
| [Root-Me](https://root-me.org) ✓ | Broad category coverage, good for gaps |
| [CryptoHack](https://cryptohack.org) ✓ | Crypto fundamentals via practical challenges |
| [pwn.college](https://pwn.college) ✓ | Binary exploitation — structured belt progression |
| [PentesterLab](https://pentesterlab.com) ✓ | Web + code review focus |
| [Proving Grounds Play (OffSec)](https://www.offsec.com/labs/) | OSCP-style boxes, a few free per day |
| [HackMyVM / Vulnyx](https://hackmyvm.eu) | VulnHub-style downloadable VMs, newer stock |
| [CyberDefenders](https://cyberdefenders.org) ✓ | Blue team and forensics labs |

#### Advanced

| Platform | Notes |
| ---------- | ------- |
| [HTB hard/insane boxes + Pro Labs](https://hackthebox.com) ✓ | Pro Labs for full AD attack chains |
| [ROP Emporium](https://ropemporium.com) / [Exploit Education](https://exploit.education) / [pwnable.kr](https://pwnable.kr) ✓ | Binary exploitation depth |
| [pwnable.tw](https://pwnable.tw) | Hard pwn — no hints, no scaffolding |
| [Crackmes.one](https://crackmes.one) | Reverse engineering challenges |
| [Live CTFs via CTFtime](https://ctftime.org) ✓ | The real test — no hints, real competition |
| [Google CTF and Hackropole archives](https://goo.gle/ctf) | Past hard CTF challenges with writeups |


## 🗂️ Reference Material

- **Stage topic breakdown** (full technical scope per module): [[Cyber-Security/Roadmap/Topic-Breakdown|Topic Breakdown]]. Moved out of this file so the README stays a dashboard.
- **Shelf** (off-sequence electives, post-hire): [[Cyber-Security/Roadmap/Shelf_Post-Hire|Shelf: Post-Hire]]
- **Tools:** [[Cyber-Security/Roadmap/Tools/README|Tools Hub]]

---

## 🅿️ Parking Lot

New topics, tools and "this would be cool" ideas go here. Reviewed on monthly review day only.

- [ ] *(empty)*
---
