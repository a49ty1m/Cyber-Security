# 🛠️ Cyber-Security Project Guide

> **Master index of every major capstone, gate deliverable, numbered mini-project (`Project 1–23`), programming-track build, and specialized security tool across all Roadmap stages — mapped to its prerequisites and exact source location.**
>
> **Parent Hub:** [Cyber-Security Portfolio](../README.md) · [Master Roadmap](../Roadmap/README.md) · [Labs](../Lab/README.md) · [Tools Hub](../Roadmap/Tools/README.md)

---

## 🧭 How to Use This Guide

1. **Follow your current Roadmap window first.** Check [Current Focus](../Roadmap/README.md#-current-focus--6-month-window) before picking up Stage 2–5 builds.
2. **Never build before the prerequisites.** Each project exists to cement a specific module or earlier project — verify the **Prerequisites** column before starting.
3. **Commit every finished build here or in your portfolio repo** with: a `README.md` explaining *what it does*, *the security concept*, *usage*, and (for any offensive/scanning tool) an **authorized-use disclaimer**.

### Current Files in `Projects+Extras/`

| File | Purpose | Notes |
| --- | --- | --- |
| [Kali_Setup_in_KVM.md](Kali_Setup_in_KVM.md) | KVM virtual lab setup guide | Supports Stage 1 Lab Setup |
| [linux-Commands.md](linux-Commands.md) | Linux CLI reference | Supports Stage 1 Module 02 |
| [Linux_Knowledge.md](Linux_Knowledge.md) | Linux administration notes | Supports Stage 1 Module 02 |
| [key_Logger.py](key_Logger.py) | Python Educational Keylogger PoC *(stub — 0 bytes)* | Maps to Stage 1 M01 Python Phase 3 |

---

## 🏆 Major Projects — Capstones & Stage Gates

Major end-to-end projects, multi-module builds, and exit gates across Stages 1–5 and the Post-Hire Shelf.

| Major Project | Scope & Key Deliverables | Prerequisites | Where It Lies *(Stage · Module · Section)* |
| --- | --- | --- | --- |
| **Stage 1 Capstone Project** — *Small Enterprise Lab* | Virtual lab (Windows Server AD DC, Linux Server, Windows Workstation, Kali, pfSense/OPNsense) + topology diagram, reproducible build guide, security baseline report | Stage 1 Modules `01–06` (Hardware/VMs, Linux, Windows, Networking, Crypto, Auth) | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → Module 06 → `🏆 Stage 1 Capstone Project` *(L3572)* |
| **Foundation Proof Gate** *(Stage 1 Exit Bundle)* | 10 annotated PCAPs, hardened Linux & Windows baselines, 3 cold scripts (Python, Bash, PowerShell), 1 lab topology report | Stage 1 Modules `01–07` + Stage 1 Capstone | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → `🏁 Foundation Proof Gate` *(L4071)* |
| **Stage 2 Capstone Project** — *Full Lab Pentest* | Multi-machine pentest (recon, 2+ initial access vectors, privesc, lateral movement) + PTES report & attack-chain diagram | `Foundation Proof Gate` + Stage 2 Modules `08–13` | [Stage-2_Offense-I.md](../Roadmap/Stage-2_Offense-I.md) → `🏆 Stage 2 Capstone Project` *(L1964)* & `🏁 Stage Gate 1` *(L2102)* |
| **Project 23 — Web Vulnerability Scanner** *(Stage 3 Tool Capstone)* | Unified modular Python web scanner (`webscan`) orchestrating Projects 15–22 concurrently with scope enforcement & Jinja2 HTML report | Projects `15–22` complete, Python `asyncio` + `jinja2` | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `🛠️ Stage 3 Mini Projects` → `Project 23` *(L1256, maps to M18 T3)* |
| **Stage 3 Capstone Project** — *5 Web Vulnerabilities* | 5 distinct web vulnerabilities across 2+ targets, CVSS scoring, non-destructive PoCs, before/after code remediation | `Stage Gate 1` + Stage 3 Modules `14–18` | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → Module 18 → `🏆 Stage 3 Capstone Project` *(L1037)* |
| **Defensive Operations Capstone Project** — *SIEM & Detection Library* | Deploy Splunk Free/ELK/Wazuh, write 5 Sigma rules (MITRE ATT&CK), simulate 3 Atomic Red Team attacks, write 3 IR timelines | Stage 1 Enterprise Lab + Stage 3 Side-Track A (`Detection Engineering & SOC Ops`) | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `🛡️ Parallel Side-Track` → `🏆 Defensive Operations Capstone Project` *(L1960)* |
| **Stage Gate 3** — *Enterprise AD Compromise & Reporting* | Multi-forest AD compromise (`Kerberoasting/AS-REP → DCSync → Golden Ticket`), BloodHound graph, client-ready PTES report | `Stage Gate 2` + Stage 4 Modules `19`, `23`, `26` (plus `19A–25`) | [Stage-4_Enterprise.md](../Roadmap/Stage-4_Enterprise.md) → Module 26 Lab Progression *(L1946)* & `🏁 Stage Gate 3` *(L1976)* |
| **AI Red Teaming Capstone Project** — *LLM/RAG Security Assessment* | Local RAG stack (LangChain/LlamaIndex + local LLM + vector DB), 5+ OWASP LLM Top 10 PoCs, payload library, 1 GitHub AI security tool | Stage 5 Module `28` (`AI & LLM Red Teaming`) + Lab Progression Levels 1–3 | [Stage-5_Specialized.md](../Roadmap/Stage-5_Specialized.md) → Module 28 → `🏆 AI Red Teaming Capstone Project` *(L1103)* |
| **Stage 5 Capstone Project & Final Gate** — *Portfolio & Mastery* | 2–5 GitHub security tools, 5+ technical blog posts, 3 polished capstones, 3-audience executive summaries, custom C2 + redirector, OSCP/CRTO | Stages `1–4` complete + Stage 5 Modules `27–30` | [Stage-5_Specialized.md](../Roadmap/Stage-5_Specialized.md) → Module 30 → `🏆 Stage 5 Capstone Project` *(L1436)* & `🏁 Final Gate` *(L1667)* |
| **Wireless & Mobile Capstone Project** | Own-AP wireless audit (handshakes, evil twin, encryption) + DIVA/InsecureBankv2 static/dynamic/network mobile assessment (OWASP MSTG) | Shelf 01 (`Wireless`) + Shelf 02 (`Mobile`) / Stage 3 `17B` | [Stage-Last_Shelf_Post-Hire.md](../Roadmap/Stage-Last_Shelf_Post-Hire.md) → Shelf 02 → `🏆 Wireless & Mobile Capstone Project` *(L359)* |
| **OT/ICS Security Capstone Project** *(2-Domain AD + Purple Team)* | Build 2-domain AD forest, execute BloodHound/Kerberoast/ADCS attacks, harden (tiering, LAPS), validate with ATT&CK & MTTD/MTTR | Stage 4 `19` (`AD`), `22` (`Purple Teaming`) + Shelf 03 (`OT/ICS`) | [Stage-Last_Shelf_Post-Hire.md](../Roadmap/Stage-Last_Shelf_Post-Hire.md) → Shelf 03 → `🏆 OT/ICS Security Capstone Project` *(L530)* |
| **Advanced Exploitation & Low-Level Capstone Project** | Track A: Real-world malware static/dynamic/RE report + IOCs/YARA; OR Track B: 1-day CVE root-cause analysis + working PoC exploit | Stage 5 `27B` / `27C` and/or Shelf 05 (`RE & Malware`) / Shelf 06 (`Exploitation`) | [Stage-Last_Shelf_Post-Hire.md](../Roadmap/Stage-Last_Shelf_Post-Hire.md) → Shelf 10 → `🏆 Advanced Exploitation & Low-Level Capstone Project` *(L1365)* |
| **Security Architecture & Governance Capstone Project** | Zero Trust architecture (500-person hybrid enterprise), NIST CSF compliance matrix, SIEM+EDR+NDR+SOAR design, DR/BCP plan | Module `06` (ZTA), Shelf 11 (`GRC`), Shelf 15 (`Security Architecture`) | [Stage-Last_Shelf_Post-Hire.md](../Roadmap/Stage-Last_Shelf_Post-Hire.md) → Shelf 15 → `🏆 Security Architecture & Governance Capstone Project` *(L2005)* |

---

## 🧩 Numbered Mini-Projects (`Project 1–23`)

These 23 structured, numbered Python security tools span Stages 1–3 and the Post-Hire Shelf. Build each one *after* its mapped module.

| # | Project | What You Build | Prerequisites | Where It Lies *(File · Module · Line)* |
| :---: | --- | --- | --- | --- |
| **1** | **Password Strength Checker** | CLI scoring length, diversity, entropy, and `rockyou.txt` presence | Password entropy math, dictionary attacks, basic regex/strings | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → `Stage 1 Mini Projects` *(M05 T4, L3902)* |
| **2** | **Password Generator** | CSPRNG CLI password generator (`--length`, `--symbols`, `--digits`, `--uppercase`) | `secrets` vs `random`, charset entropy, **Project 1** complete | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → `Stage 1 Mini Projects` *(M05 T4, L3920)* |
| **3** | **Caesar Cipher Encryption Tool** | Encrypt, decrypt, and brute-force all 26 shifts to prove key-space weakness | Modular arithmetic, substitution vs transposition, frequency analysis | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → `Stage 1 Mini Projects` *(M05 T1, L3938)* |
| **4** | **AES File Encryptor** | AES-256-GCM file encrypt/decrypt (`salt + IV + ciphertext + tag`) with PBKDF2/Argon2 | Symmetric crypto, KDFs, IV uniqueness, CBC vs GCM, Python `cryptography` | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → `Stage 1 Mini Projects` *(M05 T1+T4, L3956)* |
| **5** | **RSA Key Pair Generator** | Generate RSA-2048/4096 PEM keys, OAEP encrypt/decrypt, PSS sign/verify | Asymmetric crypto, key-size history, PEM format, Python `cryptography` | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → `Stage 1 Mini Projects` *(M05 T2+T3, L3976)* |
| **6** | **File Encryption & Decryption Tool (Hybrid)** | RSA-encrypt random AES session key + AES-GCM-encrypt file payload | **Project 4** + **Project 5** complete, RSA payload-size limit & TLS model | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → `Stage 1 Mini Projects` *(M05 T2 Capstone, L3995)* |
| **7** | **Password Manager** | Local encrypted JSON vault (`add/get/list/delete/lock`) with Argon2 master key | **Project 4** complete, Argon2/bcrypt vs SHA-256, key stretching, memory clearing | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → `Stage 1 Mini Projects` *(M06 T1 + M05 T4, L4013)* |
| **8** | **Login System with MFA (TOTP)** | Registration (Argon2), constant-time check, RFC 6238 TOTP + QR, JWT/UUID sessions, lockout | **Module 06** complete, RFC 6238 TOTP, `pyotp`, `qrcode`, `hmac.compare_digest()` | [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) → `Stage 1 Mini Projects` *(M06 T6, L4032)* |
| **9** | **Keylogger Detector** *(Defensive)* | Host monitor scanning `/dev/input/`, `SetWindowsHookEx`, parent processes + allowlist | **Side-Track A** complete, `psutil`, Linux `/proc/<pid>/fd/`, Windows hooks, FP tuning | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Defensive Operations Mini Projects` *(Side-Track A, L2006)* |
| **10** | **Port Scanner** | Concurrent TCP connect & raw-socket SYN/UDP scanner with banner grabbing | TCP 3-way handshake, raw `socket`, `threading`/`asyncio`, Nmap SYN vs connect | [Stage-2_Offense-I.md](../Roadmap/Stage-2_Offense-I.md) → `Stage 2 Mini Projects` *(M09 T2, L2012)* |
| **11** | **Network Packet Sniffer** | Live lab sniffer parsing Ethernet/IP/TCP/UDP + plaintext HTTP/DNS payloads | OSI encapsulation, frame/IP/TCP headers, `scapy`, root privileges, DNS/HTTP format | [Stage-2_Offense-I.md](../Roadmap/Stage-2_Offense-I.md) → `Stage 2 Mini Projects` *(M23 & Stage 2 Recon, L2033)* |
| **12** | **Wi-Fi Network Scanner** | Monitor-mode 802.11 beacon/probe sniffer showing SSID, BSSID, channel, RSSI, encryption | 802.11 frames, monitor mode (`airmon-ng`), `scapy` `Dot11Beacon`/`RadioTap`, RSN IE | [Stage-Last_Shelf_Post-Hire.md](../Roadmap/Stage-Last_Shelf_Post-Hire.md) → `Wireless & Mobile Mini Projects` *(Shelf 01 T1, L397)* |
| **13** | **Subdomain Scanner** | Concurrent wordlist DNS brute-force + passive `crt.sh` CT log lookup + A/CNAME/MX | DNS resolution & record types, Certificate Transparency, `dnspython`/`aiodns`, SecLists | [Stage-2_Offense-I.md](../Roadmap/Stage-2_Offense-I.md) → `Stage 2 Mini Projects` *(M08 T2+T3, L2055)* |
| **14** | **Vulnerability Scanner** *(Stage 2 Capstone)* | Port scan + service banner fingerprint + NIST NVD API CVE lookup + CVSS report | **Project 10** complete, banner version parsing, NIST NVD API, CVSS scoring | [Stage-2_Offense-I.md](../Roadmap/Stage-2_Offense-I.md) → `Stage 2 Mini Projects` *(M09 & M10, L2076)* |
| **15** | **Website Security Header Checker** | Audits CSP, HSTS, X-Frame-Options, nosniff, Referrer/Permissions/COOP/CORP + grade | HTTP req/resp headers, risk of each missing header, `requests`, OWASP Secure Headers | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Stage 3 Mini Projects` *(M14 S1+S5, L1083)* |
| **16** | **SSL/TLS Certificate Checker** | Validates expiry, CN/SAN match, chain, SHA-1 deprecation, TLS 1.0/1.1 & weak ciphers | TLS handshake, X.509 SAN/chain, Python `ssl` + `pyOpenSSL` | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Stage 3 Mini Projects` *(M14 S1 + M16 S2, L1106)* |
| **17** | **SQL Injection Detection Tool** | Auto-extracts params; runs error-based, boolean-blind, and time-based SQLi probes | SQL syntax, 3 SQLi types, `BeautifulSoup` + `requests`, MySQL/PG/MSSQL/SQLite errors | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Stage 3 Mini Projects` *(M14 S3, L1126)* |
| **18** | **XSS Scanner** | Extracts inputs, probes reflected XSS payloads, optionally detects DOM XSS via Playwright | HTML parsing/contexts, Reflected vs Stored vs DOM XSS, `BeautifulSoup`, encoding | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Stage 3 Mini Projects` *(M14 S3, L1148)* |
| **19** | **Phishing URL Detector** | Scores URLs via lexical features, Cyrillic homoglyphs, WHOIS age, entropy, VT/GSB APIs | URL anatomy, Unicode homoglyphs, Levenshtein, `python-whois`, VT/GSB APIs, Shannon entropy | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Stage 3 Mini Projects` *(M24 S2 + M14 T3, L1171)* |
| **20** | **Command Injection Detector** | Injects Unix/Windows shell metacharacters & timing/OOB payloads into target params | Unix (`; \| && $()`) & Win (`& %0A`) operators, blind timing/OOB, `subprocess` risks | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Stage 3 Mini Projects` *(M14 S3, L1193)* |
| **21** | **SSRF Detection Tool** | Probes internal IPs & AWS/GCP/Azure metadata endpoints + Interactsh OOB callbacks | SSRF mechanics, cloud metadata endpoints, OOB webhooks (Interactsh), URL parser bypasses | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Stage 3 Mini Projects` *(M14 S3, L1213)* |
| **22** | **Directory Brute-Force Tool** | Async wordlist directory/file enumeration with catch-all false-positive length filtering | HTTP status codes, catch-all FP filtering, SecLists, `asyncio` + `aiohttp`, backoff | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Stage 3 Mini Projects` *(M14 S1, L1236)* |
| **23** | **Web Vulnerability Scanner** *(Stage 3 Capstone)* | Concurrent `webscan` CLI orchestrating Projects 15–22 + scope guard + HTML report | **Projects 15–22** complete, plugin interface, unified finding schema, `asyncio` + `jinja2` | [Stage-3_Web-and-App-Sec.md](../Roadmap/Stage-3_Web-and-App-Sec.md) → `Stage 3 Mini Projects` *(M18 T3, L1256)* |

---

## 💻 Programming Track Projects (`Stage 1 — Module 01`)

All language tracks live in [Stage-1_Foundation.md](../Roadmap/Stage-1_Foundation.md) under **Module 01: Fundamentals**.
> **Pacing note from [Master Roadmap](../Roadmap/README.md):** Topic 7A (`Python`, `Bash`, `JavaScript`, `PowerShell`, `Go`) runs on weekends/essentials during Stage 1; **Topic 7B (`C` & `C++`) is deferred to Stage 5 (`Module 27`)**.

### 🐍 Python Projects *(Topic 7A — Lines 377–554)*

| Phase | Project | Prerequisites | Source |
| :---: | --- | --- | --- |
| 🟢 Phase 2 *(Beginner)* | **Password Strength Checker** | Variables, strings, control flow *(Core Fundamentals)* | [L379](../Roadmap/Stage-1_Foundation.md#L379) |
| 🟢 Phase 2 | **Port Scanner & Banner Grabber** | Functions, error handling *(Core Fundamentals)* | [L386](../Roadmap/Stage-1_Foundation.md#L386) |
| 🟢 Phase 2 | **Simple Website Scraper** | File handling, loops *(Core Fundamentals)* | [L393](../Roadmap/Stage-1_Foundation.md#L393) |
| 🟢 Phase 2 | **System Info & Geolocation Extractor** | `requests` *(Port Scanner / Website Scraper)* | [L400](../Roadmap/Stage-1_Foundation.md#L400) |
| 🟡 Phase 3 *(Intermediate)* | **Subdomain Enumerator** | `threading`/`asyncio` *(Port Scanner)*, `requests` *(Website Scraper)* | [L409](../Roadmap/Stage-1_Foundation.md#L409) |
| 🟡 Phase 3 | **Log Analyzer & IOC Extractor** | File handling *(Core Fundamentals)* | [L415](../Roadmap/Stage-1_Foundation.md#L415) |
| 🟡 Phase 3 | **API Automation Tool & Vulnerability Checker** | `requests` *(Website Scraper)*, `json` *(Log Analyzer)* | [L425](../Roadmap/Stage-1_Foundation.md#L425) |
| 🟡 Phase 3 | **Packet Analyzer** | `socket`, `threading` *(Port Scanner)* | [L431](../Roadmap/Stage-1_Foundation.md#L431) |
| 🟡 Phase 3 | **Discord Bot** | `asyncio` *(Port Scanner)*, API integration *(API Automation Tool)* | [L438](../Roadmap/Stage-1_Foundation.md#L438) |
| 🟡 Phase 3 | **Simple Malware Analysis Tool** | `re` *(Log Analyzer)*, file I/O *(Core Fundamentals)* | [L444](../Roadmap/Stage-1_Foundation.md#L444) |
| 🟡 Phase 3 | **Web Crawler & Directory Brute Forcer** | `requests`, `BeautifulSoup` *(Website Scraper)*, `threading` *(Port Scanner)* | [L450](../Roadmap/Stage-1_Foundation.md#L450) |
| 🟡 Phase 3 | **Report Generator** | `csv`, `json` *(Log Analyzer)*, file writing *(Core Fundamentals)* | [L457](../Roadmap/Stage-1_Foundation.md#L457) |
| 🟡 Phase 3 | **Remote Automation & Secure Communication Tool** | SSL/TLS basics *(Web Crawler)* | [L463](../Roadmap/Stage-1_Foundation.md#L463) |
| 🟡 Phase 3 | **Educational Keylogger PoC** *(see [key_Logger.py](key_Logger.py))* | `getmac` *(System Info Extractor)*, `requests` *(Website Scraper)* | [L469](../Roadmap/Stage-1_Foundation.md#L469) |
| 🟡 Phase 3 | **Browser Autofill Attack Simulation** | HTML basics *(Web Crawler / general)* | [L477](../Roadmap/Stage-1_Foundation.md#L477) |
| 🟡 Phase 3 | **Phishing Page PoC (Offline Awareness)** | `Flask` *(Browser Autofill Simulation)* | [L483](../Roadmap/Stage-1_Foundation.md#L483) |
| 🟡 Phase 3 | **Python `.exe` Binder with Image** | `os`, file handling *(Core Fundamentals)* | [L490](../Roadmap/Stage-1_Foundation.md#L490) |
| 🔴 Phase 4 *(Advanced)* | **Web Crawler (Advanced)** | `requests`, `BeautifulSoup`, `Selenium`, `urllib.parse` *(Phase 3 Web Crawler)* | [L500](../Roadmap/Stage-1_Foundation.md#L500) |
| 🔴 Phase 4 | **OSINT Framework** | `requests`, `dnspython`, `BeautifulSoup`, `getmac` *(earlier projects)* | [L502](../Roadmap/Stage-1_Foundation.md#L502) |
| 🔴 Phase 4 | **Network Monitoring Dashboard** | `scapy`, `pyshark` *(Packet Analyzer)*, `Flask` *(Autofill Simulation)* | [L504](../Roadmap/Stage-1_Foundation.md#L504) |
| 🔴 Phase 4 | **Phishing Detection Tool** | `re`, `requests`, `BeautifulSoup` *(Log Analyzer, Website Scraper)* | [L506](../Roadmap/Stage-1_Foundation.md#L506) |
| 🔴 Phase 4 | **AI-Powered Security Assistant** | `requests`, REST APIs *(API Automation Tool)*, `Flask` *(Autofill Simulation)* | [L508](../Roadmap/Stage-1_Foundation.md#L508) |
| 🔴 Phase 4 | **Malware Sandbox** | Binary reading, IOC extraction *(Simple Malware Analysis Tool)*, `subprocess` | [L510](../Roadmap/Stage-1_Foundation.md#L510) |
| 🔴 Phase 4 | **Custom Vulnerability Scanner** | `socket` *(Port Scanner)*, `requests` *(API Tool)*, `dnspython` *(Subdomain Enum)* | [L512](../Roadmap/Stage-1_Foundation.md#L512) |
| 🔴 Phase 4 | **Packet Inspection Tool** | `scapy`, `pyshark` *(Packet Analyzer)* | [L514](../Roadmap/Stage-1_Foundation.md#L514) |
| 🔴 Phase 4 | **Firewall Evasion Script (Outbound Tester)** | `socket`, `threading` *(Port Scanner)* | [L517](../Roadmap/Stage-1_Foundation.md#L517) |
| 🏆 Phase 5 *(Portfolio)* | **Flask-Based Security Tools Dashboard** | `Flask`, `Jinja2` *(Phishing Page PoC)*, all previous PoC tools | [L525](../Roadmap/Stage-1_Foundation.md#L525) |
| 🏆 Phase 5 | **Personal Website for Tools & Reports** | Markdown, HTML *(general/fundamentals)* | [L531](../Roadmap/Stage-1_Foundation.md#L531) |
| 🏆 Phase 5 | **Markdown to Medium Sync Pipeline** | Markdown *(general)*, HTML *(Web Crawler / Phishing PoC)* | [L537](../Roadmap/Stage-1_Foundation.md#L537) |
| 🏆 Phase 5 | **Email Notification Bot** | `smtplib` *(Educational Keylogger PoC)* | [L543](../Roadmap/Stage-1_Foundation.md#L543) |
| 🏆 Phase 5 | **Proof of Concept Index Page** | HTML *(Autofill Simulation)*, `markdown` *(Markdown Sync Pipeline)* | [L549](../Roadmap/Stage-1_Foundation.md#L549) |

### 🐚 Bash Scripts *(Topic 7A — Lines 656–705)*

| Script | Prerequisites | Source |
| --- | --- | --- |
| **Host Enumeration** | `ping`, `ss`/`netstat` *(Networking CLI)*, variables, loops *(Shell Fundamentals)* | [L658](../Roadmap/Stage-1_Foundation.md#L658) |
| **Network Reconnaissance Wrapper (Nmap)** | Host enumeration logic, `grep`, `awk` *(File & Text Processing)* | [L664](../Roadmap/Stage-1_Foundation.md#L664) |
| **Subdomain Enumeration** | `dig`, `host`, `nslookup` *(Networking CLI)*, loops *(Shell Fundamentals)* | [L670](../Roadmap/Stage-1_Foundation.md#L670) |
| **Log Analyzer** | `grep`, `awk`, `sed`, `cut` *(Text Processing)*, file descriptors *(Shell Fundamentals)* | [L676](../Roadmap/Stage-1_Foundation.md#L676) |
| **IOC Extractor** | `grep`, `awk`, regex patterns *(Log Analyzer)*, `strings` | [L682](../Roadmap/Stage-1_Foundation.md#L682) |
| **File Processing & Backup Automation** | `find`, `tar`, `gzip`, `rsync` *(Filesystem Ops)*, `crontab` *(Sysadmin)* | [L688](../Roadmap/Stage-1_Foundation.md#L688) |
| **System Monitoring** | `ps`, `top`, `kill`, `journalctl` *(Sysadmin)*, `crontab` | [L694](../Roadmap/Stage-1_Foundation.md#L694) |
| **SSH Automation** | `ssh`, `scp` *(Networking CLI)*, functions *(Shell Fundamentals)* | [L700](../Roadmap/Stage-1_Foundation.md#L700) |
| **Report Generator** | `jq` *(Data Processing)*, file writing, IOC Extractor / Log Analyzer | [L706](../Roadmap/Stage-1_Foundation.md#L706) |

### 🌐 JavaScript & Node.js Projects *(Topic 7A — Lines 822–884)*

| Project | Prerequisites | Source |
| --- | --- | --- |
| **Web Crawler** | `fetch`/`axios` *(HTTP & API Comms)*, DOM parsing *(Browser Internals)* | [L824](../Roadmap/Stage-1_Foundation.md#L824) |
| **API Fuzzer** | `fetch`/`axios` *(Web Crawler)*, JSON *(Parsing & Data Handling)* | [L830](../Roadmap/Stage-1_Foundation.md#L830) |
| **Endpoint Enumerator** | `fetch`/`axios` *(API Fuzzer)*, `URL` & `URLSearchParams` | [L836](../Roadmap/Stage-1_Foundation.md#L836) |
| **JavaScript Endpoint Extractor** | `DOMParser` *(DOM Manipulation)*, `fetch` | [L842](../Roadmap/Stage-1_Foundation.md#L842) |
| **Secret / API Key Finder** | Regex patterns *(JS Endpoint Extractor)*, `fetch` | [L848](../Roadmap/Stage-1_Foundation.md#L848) |
| **Link & Route Discovery Tool** | `DOMParser` *(DOM Manipulation)*, crawl logic *(Web Crawler)* | [L854](../Roadmap/Stage-1_Foundation.md#L854) |
| **JWT Analyzer** | `jsonwebtoken` *(Security & Crypto)*, JSON *(Parsing & Data Handling)* | [L860](../Roadmap/Stage-1_Foundation.md#L860) |
| **CORS Testing Tool** | `fetch`, CORS knowledge *(Browser Internals / Security Context)* | [L866](../Roadmap/Stage-1_Foundation.md#L866) |
| **CSP Analyzer** | `fetch`, CSP knowledge *(Browser Internals / Security Context)* | [L872](../Roadmap/Stage-1_Foundation.md#L872) |
| **Browser Automation Script** | Core JS *(Language Fundamentals)*, DOM *(Browser Internals)*, Puppeteer/Playwright | [L878](../Roadmap/Stage-1_Foundation.md#L878) |

### 🪟 PowerShell Scripts *(Topic 7A — Lines 976–1036)*

| Script | Prerequisites | Source |
| --- | --- | --- |
| **Active Directory Inventory** | `ActiveDirectory` module, `Get-ADUser`, `Get-ADGroup`, `Get-ADComputer` | [L978](../Roadmap/Stage-1_Foundation.md#L978) |
| **User Audit Report** | AD inventory logic, `Select-Object`, `Where-Object` *(Core Concepts)* | [L984](../Roadmap/Stage-1_Foundation.md#L984) |
| **Event Log Collector** | `Get-WinEvent`, pipeline *(Core Concepts)*, `Invoke-Command` *(Enterprise)* | [L990](../Roadmap/Stage-1_Foundation.md#L990) |
| **Service Monitoring** | `Get-Service`, pipeline, scheduled tasks *(Windows Admin)* | [L996](../Roadmap/Stage-1_Foundation.md#L996) |
| **Registry Auditing Tool** | Registry operations *(Windows Admin)*, `Get-ItemProperty`, `Compare-Object` | [L1002](../Roadmap/Stage-1_Foundation.md#L1002) |
| **Windows Asset Inventory** | WMI/CIM *(Windows Admin)*, `Get-CimInstance`, pipeline | [L1008](../Roadmap/Stage-1_Foundation.md#L1008) |
| **Remote Administration Toolkit** | `Invoke-Command`, `Enter-PSSession`, WinRM *(Enterprise Automation)* | [L1014](../Roadmap/Stage-1_Foundation.md#L1014) |
| **File Integrity Checker** | `Get-FileHash`, file management *(Windows Admin)*, pipeline | [L1020](../Roadmap/Stage-1_Foundation.md#L1020) |
| **Enterprise Reporting Dashboard** | `ConvertTo-Json`, `Export-Csv`, all previous PowerShell scripts | [L1026](../Roadmap/Stage-1_Foundation.md#L1026) |

### 🐹 Go Projects *(Topic 7A — Lines 1075–1177)*

| Phase | Project | Prerequisites | Source |
| :---: | --- | --- | --- |
| 🟢 Phase 2 *(Beginner)* | **Concurrent Port Scanner** | Goroutines, channels, `sync.WaitGroup`, `net` package | [L1077](../Roadmap/Stage-1_Foundation.md#L1077) |
| 🟢 Phase 2 | **Banner Grabber** | `net.DialTimeout()` *(Port Scanner)* | [L1085](../Roadmap/Stage-1_Foundation.md#L1085) |
| 🟢 Phase 2 | **HTTP Directory Brute Forcer** | Goroutines/channels *(Port Scanner)*, `net/http` | [L1092](../Roadmap/Stage-1_Foundation.md#L1092) |
| 🟡 Phase 3 *(Intermediate)* | **Subdomain Enumerator** | Goroutines/WaitGroup *(Port Scanner)*, `bufio.Scanner` *(HTTP Brute Forcer)* | [L1101](../Roadmap/Stage-1_Foundation.md#L1101) |
| 🟡 Phase 3 | **Web Scraper & Link Extractor** | `net/http` *(HTTP Brute Forcer)*, `net/url` | [L1108](../Roadmap/Stage-1_Foundation.md#L1108) |
| 🟡 Phase 3 | **Log Analyzer & IOC Extractor** | `bufio.Scanner`, `os` I/O *(Subdomain Enum)*, `regexp` | [L1115](../Roadmap/Stage-1_Foundation.md#L1115) |
| 🟡 Phase 3 | **HTTP Fuzzer** | `net/http`, `http.Client` *(HTTP Brute Forcer)*, `encoding/json` *(Port Scanner)* | [L1122](../Roadmap/Stage-1_Foundation.md#L1122) |
| 🟡 Phase 3 | **TLS Certificate Inspector** | `net/http` *(HTTP Fuzzer)*, `crypto/tls` | [L1129](../Roadmap/Stage-1_Foundation.md#L1129) |
| 🟡 Phase 3 | **Simple Reverse Shell** | `net` *(Port Scanner)*, `os/exec` | [L1136](../Roadmap/Stage-1_Foundation.md#L1136) |
| 🟡 Phase 3 | **Gophish-Style Email Phishing Tracker** | `net/http` server *(HTTP Fuzzer)*, `encoding/json` *(Port Scanner)* | [L1143](../Roadmap/Stage-1_Foundation.md#L1143) |
| 🔴 Phase 4 *(Advanced)* | **Network Scanner & Service Fingerprinter** | Port Scanner + Banner Grabber + TLS Inspector | [L1152](../Roadmap/Stage-1_Foundation.md#L1152) |
| 🔴 Phase 4 | **Nuclei-Style Vulnerability Scanner** | HTTP Fuzzer, Log Analyzer, `encoding/json`, `regexp`, `yaml.v3` | [L1158](../Roadmap/Stage-1_Foundation.md#L1158) |
| 🔴 Phase 4 | **Basic C2 Skeleton (Implant + Server)** | Reverse Shell, `net/http` server, `encoding/json`, `crypto/tls` | [L1164](../Roadmap/Stage-1_Foundation.md#L1164) |
| 🔴 Phase 4 | **OSINT Aggregator** | Subdomain Enumerator, Web Scraper, TLS Inspector | [L1172](../Roadmap/Stage-1_Foundation.md#L1172) |

### ⚙️ C & C++ Projects *(Topic 7B — Deferred to Stage 5 / Module 27)*

| Lang | Project | Prerequisites | Source |
| :---: | --- | --- | --- |
| **C** | **TCP Client/Server** | TCP/UDP sockets, `fork()` *(System Programming)* | [L1329](../Roadmap/Stage-1_Foundation.md#L1329) |
| **C** | **Simple Shell** | `fork()`, `exec()`, `wait()/waitpid()`, FDs, pipes | [L1335](../Roadmap/Stage-1_Foundation.md#L1335) |
| **C** | **Mini HTTP Server** | TCP Client/Server project, file descriptors | [L1341](../Roadmap/Stage-1_Foundation.md#L1341) |
| **C** | **File Parser** | Structs, file I/O, pointers, `strings`/`nm` | [L1347](../Roadmap/Stage-1_Foundation.md#L1347) |
| **C** | **Process Monitor** | Processes, signals, `/proc` filesystem | [L1353](../Roadmap/Stage-1_Foundation.md#L1353) |
| **C** | **Memory Allocator (Mini `malloc`)** | Heap, `malloc`/`free`, memory alignment, `sbrk()` | [L1359](../Roadmap/Stage-1_Foundation.md#L1359) |
| **C** | **ELF Parser** | ELF format, `readelf`, `objdump`, File Parser project | [L1365](../Roadmap/Stage-1_Foundation.md#L1365) |
| **C** | **Simple Debugger** | `ptrace` awareness, `fork()`, signals, GDB basics | [L1371](../Roadmap/Stage-1_Foundation.md#L1371) |
| **C** | **Binary File Analyser** | ELF Parser project, `strings`, `nm`, `ltrace`, `strace` | [L1377](../Roadmap/Stage-1_Foundation.md#L1377) |
| **C++** | **ELF Parser (C++)** | ELF format, C ELF Parser, C++ classes/structs | [L1462](../Roadmap/Stage-1_Foundation.md#L1462) |
| **C++** | **PE Parser** | ELF Parser (C++), PE/COFF format awareness | [L1468](../Roadmap/Stage-1_Foundation.md#L1468) |
| **C++** | **Binary String Extractor** | Binary File Analyser (C), STL strings/iterators | [L1474](../Roadmap/Stage-1_Foundation.md#L1474) |
| **C++** | **Symbol Demangler** | Name mangling, symbol tables, `nm` | [L1480](../Roadmap/Stage-1_Foundation.md#L1480) |
| **C++** | **Mini Disassembler** | ELF/PE Parser, instruction encoding from GDB/`objdump` | [L1486](../Roadmap/Stage-1_Foundation.md#L1486) |
| **C++** | **Windows API Monitoring Tool (IAT Hook)** | Win32 API, COM awareness, PE Parser | [L1492](../Roadmap/Stage-1_Foundation.md#L1492) |
| **C++** | **Simple DLL Loader** | Windows API, static vs dynamic linking, shared libs | [L1498](../Roadmap/Stage-1_Foundation.md#L1498) |
| **C++** | **Basic Binary Patcher** | ELF/PE Parser, Mini Disassembler, Simple Debugger | [L1504](../Roadmap/Stage-1_Foundation.md#L1504) |

---

## 🔬 Specialized Stage 5 Build Projects

Concrete tool-building and research projects embedded inside [Stage-5_Specialized.md](../Roadmap/Stage-5_Specialized.md) *(beyond the capstones listed above)*.

| Domain / Module | Project / Tool | Prerequisites | Where It Lies *(Stage 5 · Section)* |
| --- | --- | --- | --- |
| **M27: Offensive Dev** | Stack Buffer Overflow Exploit, Custom x86 Shellcode, Python C2 Demo, Signature-Evading SharpHound/Rubeus, AMSI + In-Memory .NET Chain | Stages `1–4` + Stage 1 Topic 7B (`C/C++`) + Module 27 Topics | [Stage-5_Specialized.md](../Roadmap/Stage-5_Specialized.md) → Module 27 `Lab Progression` *(L227)* |
| **M27: Security Automation** *(13 Tools)* | Subdomain Pipeline (`Subfinder→httpx→Nuclei`), Nmap XML-to-JSON, OSINT Aggregator, `ffuf` Wrapper, JS API Discovery, JWT Checker, Custom Nuclei Templates (`3+`), CVE-to-Exploit Mapper, EVTX/Auth Log Parser, VT/AbuseIPDB/Shodan IOC Enricher, CTI Feed Aggregator, Static Malware Triage Script, Jinja2 Report Generator | Stages `1–4` experience + Python/Bash | [Stage-5_Specialized.md](../Roadmap/Stage-5_Specialized.md) → `Security Automation — Practical` *(L243–300)* |
| **M27B: Malware Analysis** | C2 Config Extraction Script, Custom Encryption Routine RE, YARA Rule Suite, Volatility 3 Memory Forensics Report | FLARE VM + REMnux + Module 27B static/dynamic/memory topics | [Stage-5_Specialized.md](../Roadmap/Stage-5_Specialized.md) → Module 27B `Lab Progression` *(L492)* |
| **M27C: Vuln Research & Fuzzing** | Python Mutation Fuzzer, Radamsa Parser Fuzzer, AFL++ Coverage Fuzzing Campaign, LibFuzzer Harness, Boofuzz Network Fuzzer, Crash RCA + CVE Disclosure | C/C++ (`Topic 7B`) + Module 27C fuzzing/triage topics | [Stage-5_Specialized.md](../Roadmap/Stage-5_Specialized.md) → Module 27C `Lab Progression` *(L662)* |
| **M28: AI & LLM Red Teaming** | RAG Poisoning PoC (LangChain/LlamaIndex), AI-Driven Fuzzer (ML-guided C/C++), Automated LLM Payload Obfuscator, 2–3 Integrated AI-Security GitHub Tools | Module 28 Topics 1–16 + local LLM/vector DB setup | [Stage-5_Specialized.md](../Roadmap/Stage-5_Specialized.md) → Module 28 `Topic 17` *(L1058)* & `Lab Progression` *(L1090)* |
| **M29: Red Team Ops** | Sliver/Mythic C2 + Apache/Nginx/Cloud Redirector Infrastructure + Full AD Campaign Report | Stage 4 AD (`19`) + Module 29 Topics 1–5 | [Stage-5_Specialized.md](../Roadmap/Stage-5_Specialized.md) → Module 29 `Lab Progression` *(L1227)* |
