# Stage 1 — Foundation

---

### 🧭 Stage Navigation

| ◀ Previous Stage | 🏠 Master Hub | Next Stage ➔ | 📑 Quick Jump |
| :---: | :---: | :---: | :--- |
| *(Start of Curriculum)* | [[Cyber-Security/Roadmap/README\|MASTER_README]] | [[Cyber-Security/Roadmap/Stage-2_Offense-I\|Stage 2: Offense I ➔]] | [[#🗂️ Table of Contents\|🗂️ Table of Contents]] · [[#🛠️ Mandatory Tool Stack (Must Master in This Stage)\|🛠️ Mandatory Tools]] · [[#🧱 Stage 1 Pacing Checkpoints\|🧱 Pacing Checkpoints]] · [[#🎮 Concurrent CTF Practice — Stage 1\|🎮 CTF Practice]] · [[#🏁 Foundation Proof Gate\|🏁 Foundation Proof Gate]] |

---

> [!NOTE]
> **Stage Overview — Modules 01–07**
> - **⏱️ Estimated Time:** ~3–4 months of consistent daily sessions *(2–3 months if you have prior networking/Linux exposure; 4+ months if starting from scratch or pacing Topic 7A on weekends only)*
> - **🎯 Modules:** `01` Hardware & Architecture · `02` Linux · `03` Windows · `04` Networking · `05` Cryptography · `06` Authentication & Identity · `07` Web Technology Fundamentals
> - **📅 Programming Track:** Weekend-only — Python, Bash, PowerShell throughout this stage
> - **🔴 Gate:** 10 PCAPs · admin baselines · 3 scripts · lab report — before moving to Stage 2
> - **🎯 Primary Focus:** Master the TCP/IP stack, Linux & Windows administration, networking protocols, cryptographic primitives, authentication standards (JWT, OAuth, SAML), and web technology fundamentals (HTTP, CORS, CSP, REST).

> [!NOTE]
> ### 📝 Stage 1 Documentation Requirements
> Every topic I complete in this stage must be documented and committed to my private Git repository. Required artifacts:
> - **Markdown lab notes** for every lab completed (structured: objective → steps → output → lessons learned)
> - **Network diagrams** (draw.io/Excalidraw) of my home lab topology
> - **Screenshots** of completed labs, tool output, and configuration changes
> - **Shell command logs** — save terminal history for key sessions
> - **Git commits** — commit after every lab session with descriptive messages
> _This documentation becomes the foundation of my Stage 5 (Module 30) portfolio. Start building it now, not later._

---

> [!IMPORTANT]

### 🧱 Stage 1 Pacing Checkpoints
> Stage 1 is intentionally broad. Treat it as seven smaller milestones instead of one giant block:
> 1. **Lab setup complete:** Hypervisor installed, baseline VMs created, Git documentation repository active.
> 2. **Computer fundamentals complete:** Hardware, OS internals, memory, data representation, and basic scripting understood.
> 3. **Linux administration complete:** Users, permissions, services, networking, logs, storage, and hardening practiced.
> 4. **Windows administration complete:** Users, NTFS permissions, Event Viewer, PowerShell, registry, and AD basics practiced.
> 5. **Networking complete:** OSI/TCP-IP, subnetting, routing, DNS, DHCP, HTTP/S, packet capture, and troubleshooting demonstrated.
> 6. **Cryptography complete:** Hashing, symmetric/asymmetric crypto, TLS, PKI, certificates, password storage, and common failure modes demonstrated.
> Do not wait for the final capstone to feel progress. Commit evidence at each checkpoint.

> [!IMPORTANT]
### 🛠️ Mandatory Tool Stack (Must Master in This Stage)
> | Priority | Tool | Purpose & Core Skills | ✅ Complete By |
> | :--- | :--- | :--- | :--- |
> | **Tier 1 (Mandatory)** | [Linux CLI & Bash](#stage-7a-programming-scripting-fundamentals) | Process control (`ps`, `lsof`, `kill`), file manipulation (`awk`, `sed`, `grep`), basic administrative shell scripting. | **Module 01 — Topic 7A (Bash)** |
> | **Tier 1 (Mandatory)** | [PowerShell](#stage-4-powershell-administration-windows) | Object-based administration (`Get-Process`, `Get-Service`, `Get-NetTCPConnection`), script pipeline basics. | **Module 03 — Topic 4 (PowerShell Administration)** |
> | **Tier 1 (Mandatory)** | [[Wireshark]] & [[tcpdump]] | Packet sniffing, protocol decoding (TCP 3-way handshake, DNS, ARP, HTTP/TLS), display & capture filter crafting. | **Module 04 — Lab Progression (Networking)** |
> | **Tier 1 (Mandatory)** | [[OpenSSL]] | Generating key pairs, inspecting X.509 certs, testing TLS ciphers (`s_client`), LUKS full-disk encryption. | **Module 05 — Lab Progression (Cryptography)** |
> | **Tier 2 (Secondary)** | [[iperf3]] | Network throughput, latency, and bandwidth bottleneck benchmarking across lab subnets. | **Module 04 — Lab Progression (Networking)** |
> | **Tier 2 (Secondary)** | [[Scapy]] | Crafting custom Layer 2/3/4 packets in Python to test protocol boundaries and firewalls. | **Module 04 — Lab Progression (Networking)** |
> **Stage Exit Tool Gate:** I cannot pass Stage 1 until I can capture live network traffic with `tcpdump`, filter an unencrypted HTTP/DNS exchange, extract credentials/records, and independently inspect a remote server's TLS certificate chain using `openssl s_client`.

---

### 🗂️ Table of Contents

- [[#🛠️ Lab Baseline Setup|🛠️ Lab Baseline Setup]]
- [[#Module 01: Fundamentals|Module 01: Fundamentals]]
  - [[#Topic 1: Hardware, CPU & Pre-Boot Environment — 🧠 Conceptual|Topic 1: Hardware, CPU & Pre-Boot Environment]]
  - [[#Topic 2: Operating System Internals — 🧠 Conceptual|Topic 2: Operating System Internals]]
  - [[#Topic 3: Memory Management — 🧠 Conceptual|Topic 3: Memory Management]]
  - [[#Topic 4: Data Representation & Logic — 🧠 Conceptual|Topic 4: Data Representation & Logic]]
  - [[#Topic 5: Wireless & Physical Connections — 🧠 Conceptual|Topic 5: Wireless & Physical Connections]]
  - [[#Topic 6: Mobile Platform Awareness — 🧠 Conceptual|Topic 6: Mobile Platform Awareness]]
  - [[#Topic 7A: Programming & Scripting Fundamentals — 🔬 Practical|Topic 7A: Programming & Scripting Fundamentals]]
- [[#Stage Completion Criteria|Stage Completion Criteria]]
  - [[#Topic 7B: C & C++ Programming ← Deferred to Stage 5 (Module 27) — 🔬 Practical|Topic 7B: C & C++ Programming ← Deferred to Stage 5 (Module 27)]]
- [[#Module 02: Linux Administration|Module 02: Linux Administration]]
  - [[#Topic 1: User & Access Management (Linux) — 🔬 Practical|Topic 1: User & Access Management (Linux)]]
  - [[#Topic 2: Service & Process Management (Linux) — 🔬 Practical|Topic 2: Service & Process Management (Linux)]]
  - [[#Topic 3: Networking (Linux) — 🔬 Practical|Topic 3: Networking (Linux)]]
  - [[#Topic 4: Log Analysis & Monitoring (Linux) — 🔬 Practical|Topic 4: Log Analysis & Monitoring (Linux)]]
  - [[#Topic 5: Storage & Filesystem (Linux) — 🔬 Practical|Topic 5: Storage & Filesystem (Linux)]]
  - [[#Topic 6: Security Hardening (Linux) — 🔬 Practical|Topic 6: Security Hardening (Linux)]]
  - [[#Lab Progression (Linux)|Lab Progression (Linux)]]
  - [[#Linux Lab Practice Guidance|Linux Lab Practice Guidance]]
- [[#Module 03: Windows Administration|Module 03: Windows Administration]]
  - [[#Topic 1: User & Access Management (Windows) — 🔬 Practical|Topic 1: User & Access Management (Windows)]]
  - [[#Topic 2: System Management (Windows) — 🔬 Practical|Topic 2: System Management (Windows)]]
  - [[#Topic 3: Event Viewer & Auditing (Windows) — 🔬 Practical|Topic 3: Event Viewer & Auditing (Windows)]]
  - [[#Topic 4: PowerShell Administration (Windows) — 🔬 Practical|Topic 4: PowerShell Administration (Windows)]]
  - [[#Topic 5: Active Directory Concepts (Prerequisite for Module 19) — 🧠 Conceptual|Topic 5: Active Directory Concepts (Prerequisite for Module 19)]]
  - [[#Topic 6: Windows Identity & Kerberos Protocol Foundations (Critical Prerequisite for Module 19) — 🧠 Conceptual|Topic 6: Windows Identity & Kerberos Protocol Foundations (Critical Prerequisite for Module 19)]]
  - [[#Lab Progression (Windows)|Lab Progression (Windows)]]
  - [[#Windows Admin Lab Practice Guidance|Windows Admin Lab Practice Guidance]]
  - [[#macOS Security Awareness (Supplemental)|macOS Security Awareness (Supplemental)]]
- [[#Module 04: Networking Fundamentals|Module 04: Networking Fundamentals]]
  - [[#Layer 1: Physical (The Hardware Surface) — 🧠 Conceptual|Layer 1: Physical (The Hardware Surface)]]
  - [[#Layer 2: Data Link (The Local Target) — 🧠 Conceptual|Layer 2: Data Link (The Local Target)]]
  - [[#Layer 3: Network (The Routing Logic) — 🧠 Conceptual|Layer 3: Network (The Routing Logic)]]
  - [[#Layer 4: Transport (The Reliability Layer) — 🧠 Conceptual|Layer 4: Transport (The Reliability Layer)]]
  - [[#Layers 5-7: Application & Session (The Payload) — 🧠 Conceptual|Layers 5-7: Application & Session (The Payload)]]
  - [[#Lab Progression & Professional Development (2026 Red Team Focus)|Lab Progression & Professional Development (2026 Red Team Focus)]]
  - [[#Automation & Programmability|Automation & Programmability]]
  - [[#PCAP Analysis — Systematic Methodology|PCAP Analysis — Systematic Methodology]]
  - [[#Networking Lab Practice Guidance|Networking Lab Practice Guidance]]
- [[#Module 05: Cryptography|Module 05: Cryptography]]
  - [[#Topic 1: Core Concepts & Algorithms — 🧠 Conceptual|Topic 1: Core Concepts & Algorithms]]
  - [[#Topic 2: Secure Communication (Data in Transit) — 🧠 Conceptual|Topic 2: Secure Communication (Data in Transit)]]
  - [[#Topic 3: Identity & Trust (PKI) — 🧠 Conceptual|Topic 3: Identity & Trust (PKI)]]
  - [[#Topic 4: Data at Rest & Password Security — 🧠 Conceptual|Topic 4: Data at Rest & Password Security]]
  - [[#Topic 5: Cryptographic Attacks & Weaknesses — 🧠 Conceptual|Topic 5: Cryptographic Attacks & Weaknesses]]
  - [[#Topic 6: Post-Quantum Cryptography (PQC) — 🧠 Conceptual|Topic 6: Post-Quantum Cryptography (PQC)]]
  - [[#Lab Progression (Cryptography)|Lab Progression (Cryptography)]]
  - [[#Cryptography Lab Practice Guidance|Cryptography Lab Practice Guidance]]
- [[#Module 06: Authentication Standards|Module 06: Authentication Standards]]
  - [[#Topic 1: Session-Based Authentication — 🧠 Conceptual|Topic 1: Session-Based Authentication]]
  - [[#Topic 2: Token-Based Authentication & JWT — 🧠 Conceptual|Topic 2: Token-Based Authentication & JWT]]
  - [[#Topic 3: OAuth 2.0 — Delegated Authorization — 🧠 Conceptual|Topic 3: OAuth 2.0 — Delegated Authorization]]
  - [[#Topic 4: OpenID Connect (OIDC) — Federated Identity — 🧠 Conceptual|Topic 4: OpenID Connect (OIDC) — Federated Identity]]
  - [[#Topic 5: API Authentication Patterns — 🧠 Conceptual|Topic 5: API Authentication Patterns]]
  - [[#Topic 6: Multi-Factor Authentication (MFA) Types & Weaknesses — 🧠 Conceptual|Topic 6: Multi-Factor Authentication (MFA) Types & Weaknesses]]
  - [[#Topic 7: Zero Trust Architecture (ZTA) — 🧠 Conceptual|Topic 7: Zero Trust Architecture (ZTA)]]
  - [[#Lab Progression (Module 06: Authentication Standards)|Lab Progression (Module 06: Authentication Standards)]]
  - [[#Auth Standards Lab Practice Guidance|Auth Standards Lab Practice Guidance]]
  - [[#🏆 Stage 1 Capstone Project|🏆 Stage 1 Capstone Project]]
  - [[#🧭 Stage 1 Reflection & Competency Check|🧭 Stage 1 Reflection & Competency Check]]
- [[#Module 07: Web Technology Fundamentals|Module 07: Web Technology Fundamentals]]
  - [[#Topic 1: HTTP — The Protocol of the Web — 🧠 Conceptual|Topic 1: HTTP — The Protocol of the Web]]
  - [[#Topic 2: Cookies, Sessions & Tokens — 🧠 Conceptual|Topic 2: Cookies, Sessions & Tokens]]
  - [[#Topic 3: Same-Origin Policy, CORS & Web Security Headers — 🧠 Conceptual|Topic 3: Same-Origin Policy, CORS & Web Security Headers]]
  - [[#Topic 4: Web Authentication Patterns — 🧠 Conceptual|Topic 4: Web Authentication Patterns]]
  - [[#Topic 5: REST APIs, JSON & Modern Web Architecture — 🧠 Conceptual|Topic 5: REST APIs, JSON & Modern Web Architecture]]
  - [[#Lab Progression (Module 07: Web Technology Fundamentals)|Lab Progression (Module 07: Web Technology Fundamentals)]]
  - [[#Web Security Lab Practice Guidance|Web Security Lab Practice Guidance]]
- [[#🛠️ Stage 1 Mini Projects|🛠️ Stage 1 Mini Projects]]
  - [[#Project 1 — Password Strength Checker|Project 1 — Password Strength Checker]]
  - [[#Project 2 — Password Generator|Project 2 — Password Generator]]
  - [[#Project 3 — Caesar Cipher Encryption Tool|Project 3 — Caesar Cipher Encryption Tool]]
  - [[#Project 4 — AES File Encryptor|Project 4 — AES File Encryptor]]
  - [[#Project 5 — RSA Key Pair Generator|Project 5 — RSA Key Pair Generator]]
  - [[#Project 6 — File Encryption & Decryption Tool (Hybrid)|Project 6 — File Encryption & Decryption Tool (Hybrid)]]
  - [[#Project 7 — Password Manager|Project 7 — Password Manager]]
  - [[#Project 8 — Login System with Multi-Factor Authentication (TOTP)|Project 8 — Login System with Multi-Factor Authentication (TOTP)]]
  - [[#🎮 Concurrent CTF Practice — Stage 1|🎮 Concurrent CTF Practice — Stage 1]]
- [[#🏁 Foundation Proof Gate|🏁 Foundation Proof Gate]]

---

## 🛠️ Lab Baseline Setup

> [!NOTE]
> **Minimal Working Baseline:** Build this once, keep it reproducible, and start Module 01 immediately.

> [!TIP]
> ⏱️ **Time Bracket: 3–5 days** — Install hypervisor, create 3 VMs (Kali, Ubuntu Server, Windows), verify Wireshark packet capture on host-only interface, and initialize your Git documentation repo. Do not skip — every lab in Stage 1 depends on this being functional.

- [ ] **Hypervisor:** VirtualBox (free, lightweight) or Proxmox / VMware Workstation. Nested virtualization enabled in BIOS.
- [ ] **Attacker VM:** Kali Linux (64-bit, 4–8 GB RAM, 50 GB storage, host-only + NAT network adapter).
- [ ] **Target VM Baseline:** Ubuntu Server 22.04 LTS + Windows 10/11 Enterprise evaluation VM (in isolated lab host-only subnet).
- [ ] **Capture & Evidence:** Wireshark installed on host and Kali; verify promiscuous mode packet captures work on host-only interface.
- [ ] **Documentation Git Repo:** Initialize a private repository (`~/Cyber-Security_Notes`) to commit notes, scripts, and PCAPs after every lab session.

---

## Module 01: Fundamentals
[[Module-01_Fundamentals|📁]]

> [!NOTE]
> **📚 Recommended Books for This Module**
> - 🔴 `Foundations of Information Security - Jason Andress` — CIA triad, auth, access control basics
> - 🟡 `Security in Computing 5th Edition` — Authoritative reference for security concepts
> - 🟢 `The Linux Command Line - A Complete Introduction` — Quick command reference for CLI fundamentals

> [!TIP]
> ⏱️ **Module 01 Total Time Budget: 5–8 weeks**
> Topics 1–6 (conceptual) = ~2 weeks. Topic 7A (programming, 4 languages) = 3–5 weeks. Programming is weekend-only per the roadmap; if daily, compress to 3 weeks. Do not skip any language — all four appear in Stage 2 onward.
> ⚠️ **Scope risk — Topic 7A:** Python and JavaScript each carry a project list of 10+ deliverables. If you build *all* listed projects, add ~1 extra week per language. The stated time brackets assume foundation competency, not full project completion — hold to that boundary or Module 01 becomes a months-long sink.

### Topic 1: Hardware, CPU & Pre-Boot Environment — 🧠 Conceptual
[[Topic-1_Hardware-CPU-and-Pre-Boot-Environment|📁]]

> [!TIP]
> **Goal:** Master the machine before the Operating System initializes.

> [!NOTE]
> ⏱️ **Time Bracket: 3–5 days** — Read all bullet points, create a labelled diagram of the boot chain (UEFI → Bootloader → Kernel → systemd), and write a 1-page summary of 3 security angles (cold-boot, PCIe DMA, USB BadUSB). Goal: be able to explain any item in this list verbally without notes.

- [x] **CPU Operations:** Master the **Fetch-Decode-Execute** cycle to understand how code actually runs at the hardware level.

- [x] **Registers:** Command the "steering wheel" of the CPU: **EAX/RAX** (accumulator), **ESP/RSP** (stack pointer), and **EIP/RIP** (instruction pointer).

- [x] **Architecture Types:** Distinguish between **x86** (32-bit) and **x64** (64-bit) addressing and how they handle memory instructions differently.

- [x] **RAM (Random Access Memory):** Understand RAM as **volatile** working memory — loses content on power loss. RAM holds live credentials, keys, and TLS session state, making it a high-value forensic target. *Security angle: cold boot attacks (freeze DIMMs to read residual charge); live acquisition with `winpmem`/`LiME`. Mitigations: AMD SME/SEV, Intel TME.*

- [x] **Instruction Sets:** Develop a working familiarity with **Assembly** language (**MOV**, **PUSH**, **POP**, **CALL**, **JMP**).

- [x] **CPU Cache Hierarchy (L1/L2/L3):** Understand the three levels — L1 (per-core, ~32–64 KB), L2 (per-core, ~256 KB–1 MB), L3 (shared, several MB) — and that data moves in 64-byte **cache lines**. *Security angle: Spectre/Meltdown exploit cache-timing side channels (`rdtsc`); attack families: Flush+Reload, Prime+Probe, Evict+Time.*

- [x] **The Boot Chain:** Master the sequence from **UEFI/Secure Boot** $\rightarrow$ **Bootloader** $\rightarrow$ **Kernel Load** $\rightarrow$ **Init/Systemd**.

- [x] **TPM (Trusted Platform Module):** Understand TPM 2.0 as a hardware crypto co-processor for **key storage**, **remote attestation**, and **sealing** (binding data to a specific boot state via PCR hash chains). BitLocker seals the volume key to PCR values — tamper the boot chain and it demands a recovery key. *Security angle: PCIe bus sniffing on discrete TPMs (patched); CVE-2023-1017/1018 (buffer overflows in TPM2.0 reference impl).*

- [x] **PCIe (Peripheral Component Interconnect Express):** High-speed serial bus (x1/x4/x8/x16 lanes) connecting CPU to GPUs, NVMe, NICs. PCIe devices have **DMA capability** — they can read/write RAM directly without the CPU. *Security angle: Thunderbolt PCIe tunneling = DMA access before OS loads (Evil Maid, PCILeech); mitigation: IOMMU (Intel VT-d / AMD-Vi), disabled by default on consumer systems.*

- [x] **USB Architecture & Attack Surface:** Understand the host/device/hub hierarchy and USB descriptors (device, configuration, interface) — the OS trusts declared device class without authentication. *Security angle: BadUSB (reflash controller firmware to HID keyboard), Rubber Ducky, Juice Jacking, USBKill. Mitigations: USBGuard (Linux), Windows USB Device Control.*

- [x] **Hardware I/O & DMA:** Understand how **Direct Memory Access (DMA)** allows peripherals to read/write system RAM by bypassing the CPU.

- [x] **Embedded Controllers (EC) & BMC/IPMI:** Laptop ECs (ITE IT8xxx) manage power, fans, and keyboard — run own firmware, survive OS reinstalls. Server equivalent is the **BMC** running IPMI/Redfish for out-of-band remote management. *Security angle: EC persistence (ThinkPwn); IPMI attack surface — default creds (`ADMIN`/`ADMIN`), RAKP hash disclosure (offline-crackable), cipher 0 bypass. Compromised BMC = persistence that survives reimaging.*

- [x] **Storage Forensics:** Understand the physical data storage on **HDDs vs. SSDs** and why "deleting" is not "wiping" in a forensics context.

---

### Topic 2: Operating System Internals — 🧠 Conceptual
[[Topic-2_Operating-System-Internals|📁]]

> [!TIP]
> **Goal:** Understand the resource manager and its internal logic.

> [!NOTE]
> ⏱️ **Time Bracket: 3–4 days** — Read all items, then draw a diagram mapping Ring 0 vs Ring 3, annotate each item with its offensive/defensive implication. Write notes on Windows PEB and Linux namespace/cgroup structure. You cannot skip this — privilege escalation techniques in Stage 2 depend directly on this content.

- [x] **Privilege Levels:** Master the **"Ring" architecture**; specifically the separation between **Ring 0** (Kernel) and **Ring 3** (User).

- [x] **System Calls:** Trace syscall execution (e.g., **NtCreateFile** or **execve**) from user-space API calls through the Interrupt to the kernel handler.

- [ ] **Process & Thread Mechanics:** Understand the lifecycle of processes and threads, including scheduling and context switching.

- [ ] **Process Environment Block (PEB):** In Windows, master the **PEB structure** to find loaded DLLs or implement anti-debugging techniques.

- [ ] **Authorization & Tokens:** Master Windows **SIDs**, **Access Tokens**, and **Token Impersonation**; understand Linux **Namespaces** and **Cgroups** (the basis for containers).

- [ ] **File Systems (Linux):** Master the root directory structure, **Inodes**, and the **"Everything is a file"** philosophy.

- [ ] **File Systems (Windows):** Master **NTFS permissions**, **Registry hives**, and the usage of **Alternate Data Streams (ADS)** to hide payloads.

---

### Topic 3: Memory Management — 🧠 Conceptual
[[Topic-3_Memory-Management|📁]]

> [!TIP]
> **Goal:** Understand how memory is organized and managed.

> [!NOTE]
> ⏱️ **Time Bracket: 2–3 days** — Read all items, draw the stack/heap layout for a sample function call, and understand the LIFO behaviour with a real assembly example. This content is prerequisite for buffer overflow labs in Stage 2.

- [ ] **Virtual Memory:** Learn how the OS maps physical RAM to virtual addresses to provide process isolation.

- [ ] **The Stack:** Master the **LIFO** (Last-In, First-Out) structure and the **Function Prologue/Epilogue** to understand how return addresses are stored.

- [ ] **The Heap:** Understand **dynamic memory allocation** and how applications request memory at runtime.

- [ ] **Segmentation & Paging:** Understand **segment descriptors** and **page tables** for virtual address translation.

- [ ] **Memory Protection:** Learn about **page permissions (R/W/X)** and **privilege level separation**.

---

### Topic 4: Data Representation & Logic — 🧠 Conceptual
[[Topic-4_Data-Representation-and-Logic|📁]]

> [!TIP]
> **Goal:** Master binary representation and Boolean logic fundamentals.

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — Practice converting numbers (decimal ↔ binary ↔ hex) until you can do it mentally for common values. Do 20 conversion drills. Learn to read "magic bytes" (ELF: \x7fELF, PE: MZ, JPEG: FF D8 FF). XOR is the most important operator for crypto — make sure you understand why.

- [ ] **Number Systems:** Be able to convert between **Binary, Decimal, and Hexadecimal** mentally.

- [ ] **Boolean Logic:** Master **AND, OR, NOT, and XOR** (the foundation of encryption and obfuscation).

- [ ] **File Headers:** Identify file types (EXE, ELF, JPG) by their **"Magic Bytes"** instead of extensions.

---

### Topic 5: Wireless & Physical Connections — 🧠 Conceptual
[[Topic-5_Wireless-and-Physical-Connections|📁]]

> [!TIP]
> **Goal:** Understand wireless protocols and physical security infrastructure at a foundational level. Deep offensive techniques for each wireless protocol are covered in Shelf 01 (Wireless Network Security).

> [!NOTE]
> ⏱️ **Time Bracket: 2–3 days** — Read all items as awareness-level content. You are not going deep into 802.11 attacks here (that’s Shelf 01). Focus on: understanding which standard is used where, what authentication each WiFi generation uses, and being able to name the protocol when you see it in a Wireshark capture. Write a 1-page cheatsheet of all the protocols listed and their security relevance.

**WiFi Fundamentals:**

- [ ] **802.11 Standards:** Understand **802.11a/b/g/n/ac/ax**, frequency bands (**2.4GHz, 5GHz, 6GHz**), and channel allocation.

- [ ] **WiFi Authentication:** Learn **Open, WEP, WPA/WPA2/WPA3** handshakes and encryption methods (**TKIP, CCMP, GCMP**).

- [ ] **Enterprise WiFi:** Understand **EAP variants (PEAP, TTLS, TLS)** and **RADIUS** server architecture.

- [ ] **Regulatory:** Know **FCC/ETSI** regulations, **DFS**, and regional channel restrictions.

**RF Survey Fundamentals:**

- [ ] **Antennas & Gain:** Understand antenna types (omni/directional), **dBi gain**, **attenuation**, and **FSPL**.

- [ ] **Channel Planning:** Know **2.4/5/6 GHz** channel spacing, **overlap**, and interference concepts.

- [ ] **Tools Intro:** Basic understanding of **Kismet, iw, iwconfig** for monitoring networks.

**Wireless & IoT Protocol Awareness:**

- [ ] **Bluetooth/BLE Awareness:** Know that **Bluetooth Classic** (profiles, L2CAP, RFCOMM) and **BLE** (GAP, GATT, advertising, pairing) exist as distinct stacks with different security models. 📌 _Full BLE exploitation is covered in Shelf 01 Topic 4._

- [ ] **NFC/RFID Awareness:** Know that **NFC (ISO14443)** and **RFID (passive/active)** are used for access control, payments, and tracking. 📌 _Full NFC/RFID attacks are covered in Shelf 01 Topic 6._

- [ ] **IoT Protocol Awareness:** Know that **Zigbee** (mesh, 802.15.4), **Z-Wave**, and **LoRaWAN** (gateway-node, long-range) exist as IoT networking protocols with distinct security models. 📌 _Full IoT protocol exploitation is covered in Shelf 01 Topic 5._

**Physical Infrastructure:**

- [ ] **Cable Infrastructure:** Know **UTP/STP, fiber optics**, connector types, and physical plant organization.

- [ ] **Environmental & Physical Security Awareness:** Understand **electromagnetic shielding basics** and that **physical access control systems** (smart cards, RFID readers) and **TEMPEST concepts** exist. 📌 _Physical penetration testing is covered in Shelf 08. Hardware hacking is covered in Shelf 07._

---

### Topic 6: Mobile Platform Awareness — 🧠 Conceptual
[[Topic-6_Mobile-Platform-Awareness|📁]]

> [!TIP]
> **Goal:** Know that mobile platforms have distinct architectures and security models. Hands-on mobile hacking is covered in Shelf 02 (Mobile Platform Pentesting).

> [!NOTE]
> ⏱️ **Time Bracket: 1 day** — Read both bullet points, write 3 sentences each on Android vs iOS architecture differences and key security mechanisms. No labs here — this is pure awareness. Move on same day.

- [ ] **Android vs iOS Architecture:** Understand at a high level that **Android** (APK format, Linux kernel, sandboxing, SELinux) and **iOS** (IPA format, Mach-O binaries, Secure Enclave, code signing) have fundamentally different security models.

- [ ] **Mobile Security Concepts:** Know that **rooting/jailbreaking**, **certificate pinning**, **biometric authentication**, and **hardware-backed keystores** are key security mechanisms on mobile platforms.

> [!NOTE]
> **Cross-Reference:** Full mobile architecture details (APK/IPA structure, SELinux sandboxing, app permissions, Keychain/Keystore internals) and all exploitation techniques (Frida, SSL pinning bypass, runtime manipulation) are covered in **[[Cyber-Security/Roadmap/Stage-Last_Shelf_Post-Hire#Shelf 02: Mobile Platform Pentesting|Shelf 02: Mobile Platform Pentesting]]** (Shelf 02). Do not attempt until completing Stages 2–4.

---

### Topic 7A: Programming & Scripting Fundamentals — 🔬 Practical
[[Topic-7A_Programming-and-Scripting-Fundamentals|📁]]

> [!TIP]
> **Goal (Stage 7A):** Build a strong programming foundation for cybersecurity by learning to automate tasks, understand software internals, interact with operating systems and networks, and create custom security tooling. This stage covers Python, Bash, PowerShell, and JavaScript — the four languages with immediate utility from Stage 1. **C and C++ are deferred to Stage 5 (Module 27)**, where binary analysis context makes them immediately applicable.
> **C & C++ programming lives in Stage 5 (Module 27) and Shelf 05.** Do not attempt C or C++ now. They require debugger experience and binary analysis context to learn meaningfully.

> [!NOTE]
> ⏱️ **Topic 7A Total Time: 3–5 weeks (daily) or 6–8 weeks (weekends-only)**
> Broken down by language:
> - **Python:** ~6 months total — 2 weeks fundamentals → 1 month beginner projects → 2–3 months intermediate → advanced by month 6
> - **Bash:** 1 week — Shell fundamentals + CLI tool mastery + automation scripts
> - **JavaScript:** 1.5–2 weeks — Core JS + browser internals + security context (DOM XSS, CORS, JWT). Budget the upper end: the scope consistently runs longer than 1 week.
> - **PowerShell:** 1 week — Language + Windows admin + AD automation + 2 projects
> - **Go:** 2–3 months — Core syntax + concurrent network tools + security tooling projects
>
> Build foundation **competency**, not mastery. You need to be able to write scripts and read others’ code — not build production frameworks. Mastery comes during use in later stages.

---

#### Python (Automation, Networking & Security Scripting)
[[Module-01_Fundamentals/Topic-7A_Programming-and-Scripting-Fundamentals/PYTHON|📄]]

> [!NOTE]
> ⏱️ **Python Time Bracket: ~6 months total**
> **Phase 1 — Fundamentals (2 weeks):** Variables, loops, functions, lists, dictionaries, file handling, modules. Learn just enough to be dangerous — stop studying and start building immediately after.
> **Phase 2 — Beginner Projects (1 month):** Build 3 beginner projects. Each one teaches a specific skill cluster.
> **Phase 3 — Intermediate Projects (2–3 months):** Build projects that each open a new door and stop you feeling like a beginner.
> **Phase 4 — Advanced Projects (by month 6):** Build these not because you need them, but because building them forces you to understand exactly how they work.
> Milestone: Write a Python port scanner from scratch with banner grabbing — no tutorial, no copying.

> [!TIP]
> **Mindset:** Your first project is supposed to be terrible, messy, break, and crash — that is programming, not failure. Every good developer has a graveyard of terrible projects. Build, make mistakes, learn, and never stop building. You will never feel "ready" — the real skill is knowing how to figure things out, not memorizing syntax. Python rewards **action**, not perfection.
> 📚 Recommended books: *Python Crash Course* · *Automate the Boring Stuff with Python*

##### 1. Core Fundamentals
- [ ] **Core Language Fundamentals:** Master variables, data types, operators, strings, collections (lists, tuples, dictionaries, sets), control flow, loops, functions, modules, packages, decorators, generators, context managers, object-oriented programming (OOP), file handling, exception handling, virtual environments (venv), pip, and project structure.
- [ ] **Secure Coding Practices:** Learn input validation, error handling, logging, configuration management, secrets handling, dependency management, and code documentation.
- [ ] **Code Quality:** Understand debugging, profiling, testing (pytest), linting, formatting, and version control using Git.

##### 2. Project-Driven Learning

###### 🟢 Phase 2 — Beginner Projects (1 Month)

- [ ] **Project: Password Strength Checker**
  - **Prerequisites:** variables, strings, control flow *(from Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] User input handling (`input()`)
    - [ ] Conditions, logic, and software decision-making
    - [ ] String analysis and strength scoring

- [ ] **Project: Port Scanner & Banner Grabber**
  - **Prerequisites:** functions, error handling *(from Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] `socket` – TCP/UDP networking, client-server communication
    - [ ] Threading, multiprocessing, and `asyncio` – concurrent networking
    - [ ] Connection timeouts and banner grabbing logic

- [ ] **Project: Simple Website Scraper**
  - **Prerequisites:** file handling, loops *(from Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] `requests` – HTTP requests and sessions
    - [ ] `BeautifulSoup (bs4)` – HTML parsing and web scraping
    - [ ] Storing scraped data to file; foundation for OSINT automation

- [ ] **Project: System Info & Geolocation Extractor**
  - **Prerequisites:** `requests` *(Port Scanner / Website Scraper)*
  - **Topics to Learn:**
    - [ ] `platform` – OS version and system info
    - [ ] `uuid`, `getmac` – MAC address and unique identifiers
    - [ ] System fingerprinting and footprinting basics

###### 🟡 Phase 3 — Intermediate Projects (2–3 Months)

- [ ] **Project: Subdomain Enumerator**
  - **Prerequisites:** threading/asyncio *(Port Scanner)*, `requests` *(Website Scraper)*
  - **Topics to Learn:**
    - [ ] `dnspython` – DNS enumeration and record analysis
    - [ ] Wordlist-based brute forcing and DNS resolution logic

- [ ] **Project: Log Analyzer & IOC Extractor**
  - **Prerequisites:** file handling *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] `re` – Regular expressions for pattern matching
    - [ ] Stream processing large files line-by-line
    - [ ] `csv` – CSV file processing
    - [ ] `json` – JSON parsing and manipulation
    - [ ] `xml.etree.ElementTree / lxml` – XML parsing
    - [ ] `PyYAML` – YAML parsing and configuration handling

- [ ] **Project: API Automation Tool & Vulnerability Checker**
  - **Prerequisites:** `requests` *(Website Scraper)*, `json` *(Log Analyzer)*
  - **Topics to Learn:**
    - [ ] REST API authentication — headers, sessions, status verification
    - [ ] Input validation, secrets handling, and configuration management

- [ ] **Project: Packet Analyzer**
  - **Prerequisites:** `socket`, threading *(Port Scanner)*
  - **Topics to Learn:**
    - [ ] `scapy` – Packet crafting, sniffing, and network protocol analysis
    - [ ] `pyshark` – Packet capture (PCAP) analysis using Wireshark/TShark
    - [ ] Network protocol analysis and raw packet inspection

- [ ] **Project: Discord Bot**
  - **Prerequisites:** `asyncio` *(Port Scanner)*, API integration *(API Automation Tool)*
  - **Topics to Learn:**
    - [ ] `discord.py` – Bot creation, event handling, commands
    - [ ] Event-driven design and webhook usage

- [ ] **Project: Simple Malware Analysis Tool**
  - **Prerequisites:** `re` *(Log Analyzer)*, file I/O *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] Binary file reading and string extraction from suspicious files
    - [ ] Identifying indicators of compromise (IOCs) in file contents

- [ ] **Project: Web Crawler & Directory Brute Forcer**
  - **Prerequisites:** `requests`, `BeautifulSoup` *(Website Scraper)*, threading *(Port Scanner)*
  - **Topics to Learn:**
    - [ ] `Selenium` – Browser automation and dynamic web app testing
    - [ ] `urllib.parse` – URL parsing and encoding/decoding
    - [ ] SSL/TLS basics and concurrent request handling for fuzzing

- [ ] **Project: Report Generator**
  - **Prerequisites:** `csv`, `json` *(Log Analyzer)*, file writing *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] Structured data export formatting (CSV, JSON, formatted text)
    - [ ] Data processing pipeline design and logging

- [ ] **Project: Remote Automation & Secure Communication Tool**
  - **Prerequisites:** SSL/TLS basics *(Web Crawler)*
  - **Topics to Learn:**
    - [ ] `paramiko` – SSH automation, remote command execution, SFTP
    - [ ] `cryptography` – Encryption, hashing, digital signatures, certificates

- [ ] **Project: Educational Keylogger PoC**
  - **Prerequisites:** `getmac` *(System Info Extractor)*, `requests` *(Website Scraper)*
  - **Topics to Learn:**
    - [ ] `pynput` – Low-level keyboard and mouse input monitoring
    - [ ] `win32gui` – Active window detection (Windows)
    - [ ] `smtplib` – Email logs to self
    - [ ] ⚠️ *Ethical use only — test systems, always disclose*

- [ ] **Project: Browser Autofill Attack Simulation**
  - **Prerequisites:** HTML basics *(Web Crawler / general)*
  - **Topics to Learn:**
    - [ ] `Flask` – Local web server and routing
    - [ ] HTML form design and autofill behavior exploitation for security awareness

- [ ] **Project: Phishing Page PoC (Offline Awareness)**
  - **Prerequisites:** `Flask` *(Browser Autofill Simulation)*
  - **Topics to Learn:**
    - [ ] `Jinja2` – Templating for simulated credential capture pages
    - [ ] Static page cloning and local log capture
    - [ ] ⚠️ *Offline/local only — for security awareness training*

- [ ] **Project: Python .exe Binder with Image**
  - **Prerequisites:** `os`, file handling *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] `pyinstaller` – Compile Python scripts to executables
    - [ ] `zipfile` – Archive manipulation and file bundling
    - [ ] Steganography simulation — hiding payloads in plain sight
    - [ ] ⚠️ *Ethical use only — steganography education, not exploitation*

###### 🔴 Phase 4 — Advanced Projects (By Month 6)

- [ ] **Project: Web Crawler (Advanced)**
  - **Prerequisites:** `requests`, `BeautifulSoup`, `Selenium`, `urllib.parse` *(Web Crawler & Directory Brute Forcer)*
- [ ] **Project: OSINT Framework**
  - **Prerequisites:** `requests`, `dnspython`, `BeautifulSoup`, `getmac` *(all earlier projects)*
- [ ] **Project: Network Monitoring Dashboard**
  - **Prerequisites:** `scapy`, `pyshark` *(Packet Analyzer)*, `Flask` *(Browser Autofill Simulation)*
- [ ] **Project: Phishing Detection Tool**
  - **Prerequisites:** `re`, `requests`, `BeautifulSoup` *(Log Analyzer, Website Scraper)*
- [ ] **Project: AI-Powered Security Assistant**
  - **Prerequisites:** `requests`, REST APIs *(API Automation Tool)*, `Flask` *(Browser Autofill Simulation)*
- [ ] **Project: Malware Sandbox**
  - **Prerequisites:** binary reading, IOC extraction *(Simple Malware Analysis Tool)*, `subprocess`
- [ ] **Project: Custom Vulnerability Scanner**
  - **Prerequisites:** `socket` *(Port Scanner)*, `requests` *(API Automation Tool)*, `dnspython` *(Subdomain Enumerator)*
- [ ] **Project: Packet Inspection Tool**
  - **Prerequisites:** `scapy`, `pyshark` *(Packet Analyzer)*

- [ ] **Project: Firewall Evasion Script (Outbound Tester)**
  - **Prerequisites:** `socket`, threading *(Port Scanner)*
  - **Topics to Learn:**
    - [ ] `subprocess` – Spawning system processes and reading output
    - [ ] Testing outbound connections across ports and understanding filter bypass

###### 🏆 Phase 5 — Portfolio & Hosting Projects

- [ ] **Project: Flask-Based Security Tools Dashboard**
  - **Prerequisites:** `Flask`, `Jinja2` *(Phishing Page PoC)*, all previous PoC tools
  - **Topics to Learn:**
    - [ ] Bootstrap – Frontend styling and responsive layout
    - [ ] Integrating multiple tools into a single locally-hosted GUI

- [ ] **Project: Personal Website for Tools & Reports**
  - **Prerequisites:** Markdown, HTML *(general/fundamentals)*
  - **Topics to Learn:**
    - [ ] GitHub Pages / Netlify – Static site hosting and deployment
    - [ ] Publishing tool docs, blog posts, and downloadable project ZIPs

- [ ] **Project: Markdown to Medium Sync Pipeline**
  - **Prerequisites:** Markdown *(general)*, HTML *(Web Crawler / Phishing PoC)*
  - **Topics to Learn:**
    - [ ] `markdown`, `html2text` – Convert between Markdown and HTML formats
    - [ ] GitHub Actions *(optional)* – Automate sync on push

- [ ] **Project: Email Notification Bot**
  - **Prerequisites:** `smtplib` *(Educational Keylogger PoC)*
  - **Topics to Learn:**
    - [ ] `email`, `ssl` – Structured email composition and secure sending
    - [ ] Pattern-based alerting from logs or input events

- [ ] **Project: Proof of Concept Index Page**
  - **Prerequisites:** HTML *(Browser Autofill Simulation)*, `markdown` *(Markdown Sync Pipeline)*
  - **Topics to Learn:**
    - [ ] Building a clickable HTML table of contents linking all PoC projects
    - [ ] Python Markdown-to-HTML generation for interview/client demos

##### 3. Advanced / Exploit Development
- [ ] **pwntools** _(learn later)_ – Binary exploitation, CTFs, exploit development, ROP, shellcode

- [ ] **Learning Outcome:** Be capable of writing professional automation scripts and custom security tools without relying entirely on third-party utilities.

---

#### Bash (Linux Automation & Operations)
[[Module-01_Fundamentals/Topic-7A_Programming-and-Scripting-Fundamentals/BASH|📄]]

> [!NOTE]
> ⏱️ **Bash Time Bracket: 1 week**
> Day 1–2: Shell fundamentals — variables, quoting, loops, conditionals, functions, pipes, redirects.
> Day 3–4: CLI tool mastery — work through the File Processing, Filesystem, and Networking command lists. Run every command at least once in your lab.
> Day 5–6: Write 3 automation scripts: a host enumeration script, a log analyzer, and a network recon wrapper for Nmap.
> Day 7: Security automation — automate DNS enumeration, SSL cert inspection, and parsing recon results.
> Milestone: You should be able to write a working bash script from scratch for any listed automation use case without looking up basic syntax.

- [ ] **Shell Fundamentals:** Master variables, data types, quoting, command substitution, arithmetic operations, loops, conditionals, functions, arrays, pipes, redirection, file descriptors, environment variables, aliases, shell expansion, permissions, process management, exit codes, and shell scripting best practices.

- [ ] **Linux Command-Line Mastery:** Gain proficiency with:

  **📂 File & Text Processing**
  - [ ] grep
  - [ ] awk
  - [ ] sed
  - [ ] cut
  - [ ] tr
  - [ ] sort
  - [ ] uniq
  - [ ] xargs
  - [ ] tee
  - [ ] split
  - [ ] paste
  - [ ] wc
  - [ ] strings
  - [ ] file

  **📁 Filesystem Operations**
  - [ ] find
  - [ ] locate
  - [ ] ls
  - [ ] stat
  - [ ] chmod
  - [ ] chown
  - [ ] ln
  - [ ] tar
  - [ ] gzip
  - [ ] zip
  - [ ] rsync

  **🌐 Networking**
  - [ ] curl
  - [ ] wget
  - [ ] ssh
  - [ ] scp
  - [ ] nc (netcat)
  - [ ] socat
  - [ ] dig
  - [ ] host
  - [ ] nslookup
  - [ ] ping
  - [ ] traceroute
  - [ ] ss
  - [ ] netstat _(legacy awareness)_
  - [ ] tcpdump

  **⚙️ System Administration**
  - [ ] ps
  - [ ] top / htop
  - [ ] kill
  - [ ] systemctl
  - [ ] service
  - [ ] journalctl
  - [ ] crontab
  - [ ] env
  - [ ] export
  - [ ] history
  - [ ] sudo
  - [ ] tmux

  **📊 Data Processing**
  - [ ] jq (JSON)
  - [ ] yq (YAML)
  - [ ] base64
  - [ ] md5sum
  - [ ] sha256sum

- [ ] **Linux System Programming Basics:** Understand:
  - [ ] Processes
  - [ ] Background & foreground jobs
  - [ ] Signals
  - [ ] Environment variables
  - [ ] Permissions & ownership
  - [ ] File descriptors
  - [ ] Pipes & named pipes
  - [ ] Cron jobs
  - [ ] System logging
  - [ ] Package management
  - [ ] Bash startup files (.bashrc, .profile)

- [ ] **Automation Projects:** Build scripts for:

  - [ ] **Script: Host Enumeration**
    - **Prerequisites:** `ping`, `ss` / `netstat` *(Networking CLI)*, variables, loops *(Shell Fundamentals)*
    - **Topics to Learn:**
      - [ ] Iterating over IP ranges with loops and `ping` sweeps
      - [ ] Parsing `ss` / `netstat` output for open ports

  - [ ] **Script: Network Reconnaissance Wrapper (Nmap)**
    - **Prerequisites:** Host enumeration logic *(Host Enumeration script)*, `grep`, `awk` *(File & Text Processing)*
    - **Topics to Learn:**
      - [ ] Calling `nmap` via Bash, capturing and parsing XML output
      - [ ] Formatting scan results into readable reports

  - [ ] **Script: Subdomain Enumeration**
    - **Prerequisites:** `dig`, `host`, `nslookup` *(Networking CLI)*, loops *(Shell Fundamentals)*
    - **Topics to Learn:**
      - [ ] Wordlist-driven DNS brute forcing in Bash
      - [ ] Filtering valid vs non-resolving subdomains

  - [ ] **Script: Log Analyzer**
    - **Prerequisites:** `grep`, `awk`, `sed`, `cut` *(File & Text Processing)*, file descriptors *(Shell Fundamentals)*
    - **Topics to Learn:**
      - [ ] Pattern matching failed logins, error codes, and anomalies in log files
      - [ ] Counting, sorting, and deduplicating with `sort` / `uniq`

  - [ ] **Script: IOC Extractor**
    - **Prerequisites:** `grep`, `awk`, `re` patterns *(Log Analyzer)*, `strings` *(File & Text Processing)*
    - **Topics to Learn:**
      - [ ] Extracting IPs, domains, hashes, and URLs from raw text using regex
      - [ ] Exporting extracted IOCs to structured files

  - [ ] **Script: File Processing & Backup Automation**
    - **Prerequisites:** `find`, `tar`, `gzip`, `rsync` *(Filesystem Operations)*, `crontab` *(System Administration)*
    - **Topics to Learn:**
      - [ ] Automating file archival, rotation, and remote sync
      - [ ] Scheduling backups with cron

  - [ ] **Script: System Monitoring**
    - **Prerequisites:** `ps`, `top`, `kill`, `journalctl` *(System Administration)*, `crontab` *(Filesystem)*
    - **Topics to Learn:**
      - [ ] Polling process and resource states on a schedule
      - [ ] Triggering alerts when thresholds are exceeded

  - [ ] **Script: SSH Automation**
    - **Prerequisites:** `ssh`, `scp` *(Networking CLI)*, functions *(Shell Fundamentals)*
    - **Topics to Learn:**
      - [ ] Key-based SSH automation and remote command execution
      - [ ] Looping over host lists for batch remote tasks

  - [ ] **Script: Report Generator**
    - **Prerequisites:** `jq` *(Data Processing)*, file writing *(Shell Fundamentals)*, IOC Extractor / Log Analyzer
    - **Topics to Learn:**
      - [ ] Assembling structured reports from parsed data in Bash
      - [ ] Outputting to plain text, CSV, or HTML format

- [ ] **Security & Pentesting Automation:** Learn to automate:
  - [ ] Nmap scanning
  - [ ] HTTP requests using curl
  - [ ] DNS enumeration
  - [ ] SSL/TLS certificate inspection
  - [ ] Whois lookups
  - [ ] Log parsing
  - [ ] Directory brute-forcing workflows
  - [ ] Batch vulnerability scanning
  - [ ] Parsing reconnaissance results
  - [ ] Linux privilege enumeration

- [ ] **Debugging & Best Practices:** Learn:
  - [ ] ShellCheck
  - [ ] Bash debugging (`set -x`, `set -e`, `set -u`)
  - [ ] Error handling
  - [ ] Logging
  - [ ] Input validation
  - [ ] Portable shell scripting
  - [ ] Modular script design
  - [ ] Git for script version control

- [ ] **Learning Outcome:** Automate Linux administration, reconnaissance, enumeration, log processing, system operations, and penetration testing workflows efficiently using professional, reusable, and maintainable Bash scripts.

---

#### JavaScript & Node.js (Web, Browser & API Security)
[[Module-01_Fundamentals/Topic-7A_Programming-and-Scripting-Fundamentals/JAVA_SCRIPT|📄]]

> [!NOTE]
> ⏱️ **JavaScript Time Bracket: 1.5–2 weeks**
> Day 1–2: Core language (closures, prototypes, async/await, event loop).
> Day 3–4: Browser internals — cookies, localStorage, fetch, XHR, WebSockets, Service Workers, DevTools.
> Day 5–6: Security context — DOM XSS, prototype pollution, CORS misconfiguration, CSP bypasses, JWT misuse. These items are not optional.
> Day 7–10: Node.js basics + build 2 automation projects (web crawler + JWT analyzer).
> Day 11–14: Review security context gaps, finish any incomplete automation projects, consolidate notes.
> Scope note: Do NOT try to master React/Angular/Vue frameworks now. Awareness-level only.

> [!NOTE]
> **JavaScript Scope in Stage 1:** The functional minimum for Stage 1 is: core language syntax, browser APIs, DOM basics, the fetch/axios communication layer, and the Security Context section (XSS, prototype pollution, CSRF, CORS misconfig). The Node.js/Express, Service Worker, SSE, and modern framework awareness content is intentionally brief and awareness-level — revisit it in Stage 3 with web application testing context where it becomes immediately applicable. Do not stall Stage 1 attempting to master React, Angular, or Express.js depth before moving forward.

- [ ] **Core JavaScript:** Master variables, data types, operators, scope, hoisting, closures, prototypes, prototype chain, objects, arrays, functions, asynchronous programming, callbacks, Promises, async/await, ES6+ features, modules, classes, the event loop, memory model, DOM manipulation, BOM, and browser APIs.

- [ ] **Node.js Fundamentals:** Learn npm, package management, Express.js, middleware, routing, filesystem APIs, child processes, streams, buffers, environment variables, authentication, session management, JWT handling, server-side JavaScript, and REST API development.

- [ ] **Browser Internals:** Understand:
  - [ ] Cookies (attributes: `HttpOnly`, `Secure`, `SameSite`) — _security reasoning for each attribute is covered in full in **Module 07 (Web Technology Fundamentals): Cookies, Sessions & Tokens**_
  - [ ] localStorage
  - [ ] sessionStorage
  - [ ] IndexedDB
  - [ ] Cache Storage API
  - [ ] Service Workers
  - [ ] Fetch API
  - [ ] XMLHttpRequest (XHR)
  - [ ] WebSockets
  - [ ] Server-Sent Events (SSE)
  - [ ] Cross-Origin Resource Sharing (CORS) _(canonical full treatment in Module 07 (Web Technology Fundamentals): Same-Origin Policy, CORS & Web Security Headers)_
  - [ ] Content Security Policy (CSP)
  - [ ] Same-Origin Policy (SOP)
  - [ ] postMessage API
  - [ ] Browser rendering pipeline
  - [ ] DevTools for debugging and network analysis

- [ ] **JavaScript Security APIs & Libraries:** Gain practical experience with:

  **🌐 HTTP & API Communication**
  - [ ] **fetch** – Modern HTTP requests
  - [ ] **axios** – API requests and interceptors
  - [ ] **WebSocket API** – Real-time communication
  - [ ] **EventSource (SSE)** – Server-Sent Events

  **🧩 DOM Manipulation**
  - [ ] **DOM API** – querySelector, events, element manipulation
  - [ ] **DOMParser** – HTML/XML parsing
  - [ ] **MutationObserver** – Detecting DOM changes

  **🔍 Parsing & Data Handling**
  - [ ] **JSON** – Serialization and parsing
  - [ ] **URL & URLSearchParams** – URL parsing and manipulation
  - [ ] **FormData** – Multipart form handling
  - [ ] **TextEncoder / TextDecoder** – Encoding and decoding

  **🔐 Security & Cryptography**
  - [ ] **Web Crypto API** – Hashing, encryption, key generation
  - [ ] **jsonwebtoken** – JWT creation and verification
  - [ ] **crypto (Node.js)** – Server-side cryptography

  **⚙️ Automation & Testing**
  - [ ] **Puppeteer** – Chrome automation
  - [ ] **Playwright** – Cross-browser automation
  - [ ] **jsdom** – DOM emulation for testing

- [ ] **Security Context:** Study:
  - [ ] DOM XSS
  - [ ] Reflected, Stored & DOM-based XSS
  - [ ] Prototype Pollution
  - [ ] Client-side Injection
  - [ ] Open Redirects
  - [ ] CSRF
  - [ ] CORS Misconfiguration
  - [ ] postMessage abuse
  - [ ] Clickjacking
  - [ ] JWT misuse
  - [ ] WebSocket security
  - [ ] CSP bypasses
  - [ ] Cookie security
  - [ ] LocalStorage & SessionStorage abuse
  - [ ] Service Worker abuse
  - [ ] Client-side request smuggling (awareness)

- [ ] **Automation Projects:** Build custom:

  - [ ] **Project: Web Crawler**
    - **Prerequisites:** `fetch` / `axios` *(HTTP & API Communication)*, DOM parsing *(Browser Internals)*
    - **Topics to Learn:**
      - [ ] Recursive link discovery and crawl depth control
      - [ ] Respecting `robots.txt` and rate limiting

  - [ ] **Project: API Fuzzer**
    - **Prerequisites:** `fetch` / `axios` *(Web Crawler)*, JSON *(Parsing & Data Handling)*
    - **Topics to Learn:**
      - [ ] Sending malformed/boundary inputs to API endpoints
      - [ ] Response diffing to detect anomalies

  - [ ] **Project: Endpoint Enumerator**
    - **Prerequisites:** `fetch` / `axios` *(API Fuzzer)*, URL & URLSearchParams *(Parsing & Data Handling)*
    - **Topics to Learn:**
      - [ ] Brute-forcing API routes from wordlists
      - [ ] Detecting hidden or undocumented endpoints

  - [ ] **Project: JavaScript Endpoint Extractor**
    - **Prerequisites:** `DOMParser` *(DOM Manipulation)*, `fetch` *(HTTP Communication)*
    - **Topics to Learn:**
      - [ ] Regex-based extraction of API paths from JS source files
      - [ ] Parsing bundled/minified JS for route discovery

  - [ ] **Project: Secret / API Key Finder**
    - **Prerequisites:** Regex patterns *(JS Endpoint Extractor)*, `fetch` *(HTTP Communication)*
    - **Topics to Learn:**
      - [ ] Pattern matching for common secret formats (AWS keys, tokens, credentials)
      - [ ] Scanning JS files and HTML responses for exposed secrets

  - [ ] **Project: Link & Route Discovery Tool**
    - **Prerequisites:** `DOMParser` *(DOM Manipulation)*, crawl logic *(Web Crawler)*
    - **Topics to Learn:**
      - [ ] Extracting `href`, `src`, `action` attributes from parsed HTML
      - [ ] Building a site map from discovered links

  - [ ] **Project: JWT Analyzer**
    - **Prerequisites:** `jsonwebtoken` *(Security & Cryptography)*, JSON *(Parsing & Data Handling)*
    - **Topics to Learn:**
      - [ ] Decoding JWT header/payload/signature
      - [ ] Detecting weak algorithms (`alg: none`, HS256 with weak secret)

  - [ ] **Project: CORS Testing Tool**
    - **Prerequisites:** `fetch` *(HTTP & API Communication)*, CORS knowledge *(Browser Internals / Security Context)*
    - **Topics to Learn:**
      - [ ] Sending cross-origin requests with crafted `Origin` headers
      - [ ] Parsing and evaluating CORS response headers for misconfigurations

  - [ ] **Project: CSP Analyzer**
    - **Prerequisites:** `fetch` *(HTTP & API Communication)*, CSP knowledge *(Browser Internals / Security Context)*
    - **Topics to Learn:**
      - [ ] Parsing `Content-Security-Policy` headers
      - [ ] Identifying weak directives (`unsafe-inline`, `unsafe-eval`, wildcard sources)

  - [ ] **Project: Browser Automation Script**
    - **Prerequisites:** Core JS *(Language Fundamentals)*, DOM *(Browser Internals)*
    - **Topics to Learn:**
      - [ ] `Puppeteer` / `Playwright` – Headless browser control, form submission, screenshot capture
      - [ ] Automating login flows and authenticated crawls

- [ ] **Modern Framework Awareness:** Learn how React, Angular, Vue, Svelte, Next.js, Nuxt.js, and Electron influence modern attack surfaces without becoming a frontend developer.

- [ ] **AI Web Applications:** Understand how AI platforms such as ChatGPT, Claude, Gemini, Microsoft Copilot, and similar LLM applications operate as JavaScript frontends communicating with backend APIs, including streaming responses, authentication flows, and browser-based security considerations.

- [ ] **Code Quality:** Learn debugging with Chrome DevTools, Node.js Inspector, ESLint, Prettier, testing (Jest/Vitest), dependency auditing (npm audit), package security, and version control using Git.

- [ ] **Learning Outcome:** Confidently inspect, analyse, automate, and test modern JavaScript applications, SPAs, APIs, browser behaviour, and client-side security during professional web application penetration testing.

---

#### PowerShell (Windows Automation & Enterprise Administration)
[[Module-01_Fundamentals/Topic-7A_Programming-and-Scripting-Fundamentals/POWERSHELL|📄]]

> [!NOTE]
> ⏱️ **PowerShell Time Bracket: 1 week**
> Day 1–2: Language fundamentals — cmdlets, pipeline, objects vs text, error handling, execution policies.
> Day 3–4: Windows administration automation — process, service, event log, registry, scheduled tasks. Run every cmdlet group in a lab VM.
> Day 5–6: Active Directory module — enumerate users, groups, computers, GPOs, ACLs. Write an AD inventory script.
> Day 7: Enterprise automation — PowerShell Remoting (WinRM), Invoke-Command, remote event log collection.
> Milestone: Write a PowerShell script that: lists all local admins, finds stale AD accounts (no login > 90 days), and exports the result to CSV.

- [ ] **Language Fundamentals:** Master variables, data types, objects, pipelines, cmdlets, aliases, functions, modules, providers, scripting, execution policies, remoting, error handling, classes, background jobs, and PowerShell best practices.

- [ ] **PowerShell Core Concepts:** Understand:
  - [ ] Objects vs Text
  - [ ] Pipeline Processing
  - [ ] Get-Member
  - [ ] Select-Object
  - [ ] Where-Object
  - [ ] ForEach-Object
  - [ ] Sort-Object
  - [ ] Group-Object
  - [ ] Measure-Object
  - [ ] Out-File
  - [ ] Export-Csv
  - [ ] ConvertTo-Json / ConvertFrom-Json
  - [ ] XML Processing

- [ ] **Windows Administration:** Automate:
  - [ ] Active Directory enumeration
  - [ ] User & Group management
  - [ ] Registry operations
  - [ ] Service management
  - [ ] Process management
  - [ ] Event log collection
  - [ ] WMI queries
  - [ ] CIM
  - [ ] Scheduled Tasks
  - [ ] Windows Services
  - [ ] File & Directory management
  - [ ] SMB share management
  - [ ] Firewall configuration
  - [ ] Windows Defender management
  - [ ] Certificate management

- [ ] **Enterprise Automation:** Learn:
  - [ ] WinRM
  - [ ] PowerShell Remoting
  - [ ] Invoke-Command
  - [ ] Enter-PSSession
  - [ ] New-PSSession
  - [ ] CIM Sessions
  - [ ] Remote Event Log collection
  - [ ] Group Policy automation _(awareness)_
  - [ ] Desired State Configuration (DSC) _(awareness)_

- [ ] **Active Directory Automation:** Learn:
  - [ ] ActiveDirectory PowerShell Module
  - [ ] User enumeration
  - [ ] Group enumeration
  - [ ] Computer enumeration
  - [ ] OU management
  - [ ] GPO enumeration
  - [ ] ACL inspection
  - [ ] Trust enumeration
  - [ ] Domain information gathering

- [ ] **Essential Modules & APIs:** Gain practical experience with:
  - [ ] Microsoft.PowerShell.Management
  - [ ] Microsoft.PowerShell.Utility
  - [ ] ActiveDirectory Module
  - [ ] NetTCPIP
  - [ ] ScheduledTasks
  - [ ] CimCmdlets
  - [ ] PSReadLine
  - [ ] PowerShellGet

- [ ] **Automation Projects:** Build:

  - [ ] **Script: Active Directory Inventory**
    - **Prerequisites:** `ActiveDirectory` module, `Get-ADUser`, `Get-ADGroup`, `Get-ADComputer` *(Active Directory Automation)*
    - **Topics to Learn:**
      - [ ] Enumerating all users, groups, computers, and OUs into structured output
      - [ ] Exporting results to CSV with `Export-Csv`

  - [ ] **Script: User Audit Report**
    - **Prerequisites:** AD inventory logic *(AD Inventory script)*, `Select-Object`, `Where-Object` *(PowerShell Core Concepts)*
    - **Topics to Learn:**
      - [ ] Filtering stale accounts (no login > 90 days), disabled accounts, locked users
      - [ ] Generating formatted HTML or CSV audit reports

  - [ ] **Script: Event Log Collector**
    - **Prerequisites:** `Get-WinEvent`, `journalctl` awareness, pipeline *(PowerShell Core Concepts)*
    - **Topics to Learn:**
      - [ ] Querying Windows Event Logs by ID, source, and time range
      - [ ] Remote log collection with `Invoke-Command` *(Enterprise Automation)*

  - [ ] **Script: Service Monitoring**
    - **Prerequisites:** `Get-Service`, pipeline *(PowerShell Core Concepts)*, `crontab` / scheduled tasks *(Windows Administration)*
    - **Topics to Learn:**
      - [ ] Polling service states and restarting failed services automatically
      - [ ] Logging state changes with timestamps

  - [ ] **Script: Registry Auditing Tool**
    - **Prerequisites:** Registry operations *(Windows Administration)*, `Get-ItemProperty`, `Compare-Object`
    - **Topics to Learn:**
      - [ ] Reading and comparing registry hives for unauthorized changes
      - [ ] Exporting baseline vs current registry snapshots

  - [ ] **Script: Windows Asset Inventory**
    - **Prerequisites:** WMI / CIM *(Windows Administration)*, `Get-CimInstance`, pipeline *(PowerShell Core Concepts)*
    - **Topics to Learn:**
      - [ ] Collecting hardware, software, OS, and patch info via CIM
      - [ ] Exporting a full machine inventory to CSV / JSON

  - [ ] **Script: Remote Administration Toolkit**
    - **Prerequisites:** `Invoke-Command`, `Enter-PSSession`, WinRM *(Enterprise Automation)*
    - **Topics to Learn:**
      - [ ] Running commands across multiple remote hosts in parallel
      - [ ] Managing sessions and handling remote errors gracefully

  - [ ] **Script: File Integrity Checker**
    - **Prerequisites:** `Get-FileHash`, file management *(Windows Administration)*, pipeline *(Core Concepts)*
    - **Topics to Learn:**
      - [ ] Hashing files and comparing against a known-good baseline
      - [ ] Alerting on hash mismatches (potential tampering)

  - [ ] **Script: Enterprise Reporting Dashboard**
    - **Prerequisites:** `ConvertTo-Json`, `Export-Csv` *(PowerShell Core Concepts)*, all previous scripts
    - **Topics to Learn:**
      - [ ] Aggregating output from multiple scripts into a unified report
      - [ ] Generating HTML reports with `ConvertTo-Html`

- [ ] **Security & Defensive Automation:** Learn to automate:
  - [ ] Windows system enumeration
  - [ ] Active Directory auditing
  - [ ] Windows Defender status checks
  - [ ] Event log analysis
  - [ ] IOC hunting
  - [ ] Security baseline verification
  - [ ] Windows update auditing
  - [ ] Local administrator auditing
  - [ ] Scheduled Task auditing
  - [ ] Service permission auditing

- [ ] **Debugging & Best Practices:** Learn:
  - [ ] PowerShell ISE / VS Code
  - [ ] PowerShell Debugger
  - [ ] Error handling
  - [ ] Logging
  - [ ] Script signing
  - [ ] Secure credential handling
  - [ ] SecretManagement module _(awareness)_
  - [ ] PSScriptAnalyzer
  - [ ] Git for version control

- [ ] **Learning Outcome:** Confidently automate Windows administration, Active Directory management, enterprise enumeration, system auditing, incident response, and security operations using professional, reusable, and maintainable PowerShell scripts.

---

#### Go (Network Tools & Security Tooling)
[[Module-01_Fundamentals/Topic-7A_Programming-and-Scripting-Fundamentals/GO|📄]]

> [!NOTE]
> ⏱️ **Go Time Bracket: ~2–3 months total**
> **Phase 1 — Fundamentals (1–2 weeks):** Core syntax, goroutines, channels, error handling, standard library. Go compiles to static binaries — no runtime dependency on the target.
> **Phase 2 — Beginner Projects (2–3 weeks):** Fast networking tools leveraging goroutines for concurrency.
> **Phase 3 — Intermediate Projects (1–2 months):** Real security tooling — fuzzers, scanners, C2 skeletons.
> **Phase 4 — Advanced Projects (by month 3):** Production-grade security tools and frameworks.
> Milestone: Write a concurrent port scanner in Go that outputs results to JSON — no tutorial, no copying.

> [!TIP]
> **Why Go for security?** Most modern offensive/defensive tools are written in Go: Gobuster, ffuf, Nuclei, Sliver C2, Gophish. Go produces small, static, cross-compiled binaries with no dependencies — ideal for deploying tools on target systems. Goroutines make concurrency trivial for network scanners.

##### 1. Core Fundamentals
- [ ] **Core Language:** Variables, data types, constants, arrays, slices, maps, structs, pointers, functions, variadic functions, closures, interfaces, type assertions, type embedding, error handling (`error` interface, `errors.New`, `fmt.Errorf`, `%w` wrapping), goroutines, channels (buffered/unbuffered), `select`, `sync` (Mutex, WaitGroup), `defer`, `panic`/`recover`, packages, modules (`go.mod`, `go.sum`), and project structure.
- [ ] **Standard Library:** `net`, `net/http`, `net/url`, `crypto/tls`, `crypto/rand`, `crypto/sha256`, `os`, `os/exec`, `bufio`, `io`, `regexp`, `encoding/json`, `encoding/base64`, `flag`, `log`, `time`, `sync`, `context`.
- [ ] **Code Quality:** `go fmt`, `go vet`, `golangci-lint`, `go test`, table-driven tests, benchmarks, build tags, cross-compilation (`GOOS`/`GOARCH`), and Git.

##### 2. Project-Driven Learning

###### 🟢 Phase 2 — Beginner Projects (2–3 Weeks)

- [ ] **Project: Concurrent Port Scanner**
  - **Prerequisites:** Core Language (goroutines, channels, WaitGroup), `net` package *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] `net.DialTimeout()` for TCP connection probing
    - [ ] Worker pool pattern with goroutines + `sync.WaitGroup`
    - [ ] Collecting and sorting results via buffered channels
    - [ ] Exporting scan results to JSON with `encoding/json`

- [ ] **Project: Banner Grabber**
  - **Prerequisites:** `net.DialTimeout()` *(Port Scanner)*
  - **Topics to Learn:**
    - [ ] Reading raw service banners with `bufio.NewReader` after TCP connect
    - [ ] Timeout handling with `conn.SetDeadline()`
    - [ ] Fingerprinting services from banner strings with `regexp`

- [ ] **Project: HTTP Directory Brute Forcer**
  - **Prerequisites:** Goroutines/channels *(Port Scanner)*, `net/http` *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] Sending concurrent GET requests with `http.Client` and custom timeouts
    - [ ] Reading wordlists line-by-line with `bufio.Scanner`
    - [ ] Filtering responses by status code and content length

###### 🟡 Phase 3 — Intermediate Projects (1–2 Months)

- [ ] **Project: Subdomain Enumerator**
  - **Prerequisites:** Goroutines/WaitGroup *(Port Scanner)*, `bufio.Scanner` *(HTTP Brute Forcer)*
  - **Topics to Learn:**
    - [ ] `net.LookupHost()` / `net.LookupCNAME()` for DNS resolution
    - [ ] Rate limiting goroutines with a semaphore channel (`make(chan struct{}, N)`)
    - [ ] Writing results to file with `os.Create` and `bufio.Writer`

- [ ] **Project: Web Scraper & Link Extractor**
  - **Prerequisites:** `net/http` *(HTTP Brute Forcer)*, `net/url` *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] `golang.org/x/net/html` – HTML token parsing and tree traversal
    - [ ] Resolving relative URLs to absolute with `url.Parse` + `ResolveReference`
    - [ ] Respecting crawl depth and deduplicating visited URLs with a `map`

- [ ] **Project: Log Analyzer & IOC Extractor**
  - **Prerequisites:** `bufio.Scanner`, `os` file I/O *(Subdomain Enumerator)*, `regexp` *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] Streaming large log files line-by-line without loading into memory
    - [ ] Compiling regex patterns once (`regexp.MustCompile`) and reusing across lines
    - [ ] Extracting IPs, domains, hashes, and URLs; writing structured output to JSON

- [ ] **Project: HTTP Fuzzer**
  - **Prerequisites:** `net/http`, `http.Client` *(HTTP Brute Forcer)*, `encoding/json` *(Port Scanner)*
  - **Topics to Learn:**
    - [ ] Constructing custom HTTP requests with `http.NewRequest` and injecting payloads
    - [ ] Diffing responses (status, length, body) to identify anomalies
    - [ ] Persistent connections and `http.Transport` tuning for speed

- [ ] **Project: TLS Certificate Inspector**
  - **Prerequisites:** `net/http` *(HTTP Fuzzer)*, `crypto/tls` *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] Dialing TLS with `tls.Dial()` and extracting `ConnectionState`
    - [ ] Parsing certificate fields: SANs, issuer, expiry, cipher suite
    - [ ] Detecting expired, self-signed, or weak-cipher certificates

- [ ] **Project: Simple Reverse Shell**
  - **Prerequisites:** `net` *(Port Scanner)*, `os/exec` *(Core Fundamentals)*
  - **Topics to Learn:**
    - [ ] Connecting back to a listener with `net.Dial("tcp", ...)`
    - [ ] Wiring `stdin`/`stdout`/`stderr` of `exec.Cmd` to the network connection
    - [ ] ⚠️ *Lab/CTF environments only — ethical use*

- [ ] **Project: Gophish-Style Email Phishing Tracker (Awareness)**
  - **Prerequisites:** `net/http` server *(HTTP Fuzzer)*, `encoding/json` *(Port Scanner)*
  - **Topics to Learn:**
    - [ ] Building an HTTP server with `net/http` to serve tracking pixels and landing pages
    - [ ] Logging click events (IP, timestamp, User-Agent) to JSON
    - [ ] ⚠️ *Security awareness training use only*

###### 🔴 Phase 4 — Advanced Projects (By Month 3)

- [ ] **Project: Network Scanner & Service Fingerprinter**
  - **Prerequisites:** Port Scanner + Banner Grabber + TLS Inspector *(all beginner/intermediate projects)*
  - **Topics to Learn:**
    - [ ] Combining TCP probing, banner grabbing, and TLS inspection into one unified scanner
    - [ ] CIDR range expansion with `net.ParseCIDR` and iterating over all IPs

- [ ] **Project: Nuclei-Style Vulnerability Scanner**
  - **Prerequisites:** HTTP Fuzzer, Log Analyzer *(intermediate projects)*, `encoding/json`, `regexp`
  - **Topics to Learn:**
    - [ ] Loading YAML-based templates with `gopkg.in/yaml.v3`
    - [ ] Matching HTTP responses against template conditions (status, body regex, headers)

- [ ] **Project: Basic C2 Skeleton (Implant + Server)**
  - **Prerequisites:** Reverse Shell *(intermediate)*, `net/http` server, `encoding/json`, `crypto/tls`
  - **Topics to Learn:**
    - [ ] Beacon loop — periodic HTTP check-in with `time.Ticker`
    - [ ] JSON-encoded task queue: server issues tasks, implant polls and returns output
    - [ ] mTLS authentication between implant and server
    - [ ] ⚠️ *Lab environments only — offensive security research*

- [ ] **Project: OSINT Aggregator**
  - **Prerequisites:** Subdomain Enumerator, Web Scraper, TLS Inspector *(intermediate projects)*
  - **Topics to Learn:**
    - [ ] Chaining multiple recon modules (DNS, HTTP, TLS, WHOIS) into a single pipeline
    - [ ] Structured JSON reporting across all data sources

##### 3. Advanced / Exploit Development
- [ ] **pwntools equivalent:** `github.com/Binject/go-donut` *(shellcode generation)*, `github.com/bishopfox/sliver` _(study source)_ – Binary exploitation, C2 framework patterns, shellcode injection in Go

- [ ] **Learning Outcome:** Write fast, concurrent, statically-compiled security tools in Go — port scanners, fuzzers, scrapers, and C2 skeletons — and read/understand the source of modern open-source offensive tools like Gobuster, ffuf, Nuclei, and Sliver.

---

#### Cross-Platform Development

- [ ] Choose the appropriate language for each task:
  - [ ] Python → Automation, APIs, cross-platform tooling
  - [ ] Bash → Linux administration and automation
  - [ ] JavaScript → Web application and browser security
  - [ ] PowerShell → Windows administration and Active Directory
  - [ ] Go → Concurrent network tools, static binaries, modern offensive tooling
  - [ ] C → Low-level programming and exploit foundations
  - [ ] C++ → Reverse engineering and malware analysis

- [ ] **Additional Languages — Security Awareness:**

  **Java:** Java is the dominant language in enterprise backends (Spring Boot, Jakarta EE), Android development, and many legacy security tools (Burp Suite extensions, Metasploit auxiliary modules, OWASP tooling). Security relevance: **Java deserialization** (`ObjectInputStream.readObject()`) is one of the most exploited vulnerability classes — `ysoserial` generates gadget chains that achieve RCE by exploiting unsafe deserialization of attacker-controlled bytes. **SSRF** via `java.net.URL` fetches any URI including `file://`, `jar://`, `ftp://`. Know how Java class loading works (ClassLoader hierarchy, classpath, JAR files) — relevant for understanding exploitation and for writing Burp extensions. Tools: `jd-gui` (decompiler), `jadx` (Android RE). I do not need to master Java — I need to read it, understand deserialization gadget chains, and write basic Burp Suite extensions (`IBurpExtender` interface).

  **PHP:** PHP powers a significant portion of the web (WordPress, Drupal, Laravel, Magento, legacy custom apps). Security relevance: PHP's loose type comparison (`==` vs `===`) enables **type juggling** attacks — `"0e12345" == "0e67890"` evaluates to `true` because both are treated as scientific notation zero. **PHP deserialization** via `unserialize()` with magic methods (`__wakeup`, `__destruct`, `__toString`) enables RCE gadget chains. **File inclusion**: `include $_GET['page']` with no sanitisation → LFI/RFI. **`eval()` and `system()` injection**. Know how to read PHP source for these patterns during whitebox assessments and CTFs. Tools: `phpggc` (PHP deserialization gadget chain generator, equivalent of ysoserial for PHP).

- [ ] Learn to combine multiple languages into complete security workflows rather than treating each language in isolation.

---

### Stage Completion Criteria

Before moving to the next stage, I should be able to:

- [ ] Write custom automation tools from scratch.
- [ ] Read and modify existing security scripts.
- [ ] Debug programs in multiple languages.
- [ ] Interact directly with networks and operating systems using code.
- [ ] Build complete command-line utilities.
- [ ] Parse logs, APIs, packets, and structured data automatically.
- [ ] Select the most appropriate programming language for a given security task.
- [ ] Understand how programming knowledge supports penetration testing, malware analysis, reverse engineering, digital forensics, and detection engineering.

> **📌 Cross-Reference:** Offensive programming is covered in dedicated Parts:
> - **Module 27: Offensive Development & Tooling** (Stage 5) — Exploit prototyping with pwntools, custom C2 implant logic, buffer overflow exploits, shellcode writing, Win32 API process injection, DLL loading, token manipulation, .NET offensive tooling (P/Invoke, D/Invoke, SharpHound, Rubeus), AMSI/ETW bypass, in-memory execution, offensive PowerShell (download cradles, constrained language mode escape).
> - **Shelf 06: Modern Exploitation** — Advanced memory exploitation, kernel exploits, browser exploitation.
> - **Module 25: Malware & Weaponization** (Stage 4) — Document weaponization (VBA macros, DDE template abuse, OneNote/PDF weaponization), email client abuse, OAuth consent phishing, cloud persistence, data exfiltration, and covert channels.

---

### Topic 7B: C & C++ Programming ← Deferred to Stage 5 (Module 27) — 🔬 Practical
[[Topic-7B_C-and-Cpp_Deferred-to-Stage-5|📁]]

> [!IMPORTANT]
> **Do not start Stage 7B now.** This stage is placed here as a structural marker only. C and C++ are the languages of OS internals, exploit primitives, shellcode, and reverse engineering targets — but they require meaningful context to learn effectively:
> - I need to have seen a stack frame in a debugger before C memory layout makes sense.
> - I need to have read disassembly before C++ vtables mean anything.
> - I need to have written at least one exploit before custom shellcode has purpose.
> **Return here when reaching Stage 5, before starting Module 27 (Offensive Development) and Shelf 05 (Reverse Engineering).** At that point, C and C++ become immediately applicable rather than abstract theory.
> **Stage 5 location:** Stage-5_Specialized.md — C/C++ Foundation before Module 27.

_The full curriculum below is what I will complete when I return. Read it now for scope awareness, then close this section and proceed to Module 02._

---

#### C (Operating Systems & Memory Fundamentals)

- [ ] **Language Fundamentals:** Master variables, data types, operators, pointers, pointer arithmetic, arrays, strings, structs, unions, enums, typedefs, functions, recursion, bitwise operations, macros, preprocessing, header files, static vs dynamic variables, dynamic memory allocation, compilation, linking, and debugging.

- [ ] **Memory Management:** Understand:
  - [ ] Stack
  - [ ] Heap
  - [ ] Text Segment (.text)
  - [ ] Data Segment (.data)
  - [ ] BSS (.bss)
  - [ ] Memory Alignment
  - [ ] Padding
  - [ ] Stack Frames
  - [ ] Calling Conventions (cdecl, stdcall, fastcall, System V ABI)
  - [ ] Process Memory Layout
  - [ ] Buffer Boundaries
  - [ ] Memory Allocation (malloc, calloc, realloc, free)

- [ ] **System Programming:** Learn:
  - [ ] File descriptors
  - [ ] Processes
  - [ ] Threads (POSIX Threads)
  - [ ] Signals
  - [ ] Pipes
  - [ ] Named Pipes (FIFO)
  - [ ] TCP/UDP Sockets
  - [ ] Shared Memory
  - [ ] Semaphores
  - [ ] Message Queues
  - [ ] IPC mechanisms
  - [ ] fork()
  - [ ] exec() family
  - [ ] wait()/waitpid()
  - [ ] system() and execve()
  - [ ] Linux system calls
  - [ ] File permissions
  - [ ] Linux APIs (unistd, fcntl, syscalls)

- [ ] **Compiler & Binary Fundamentals:** Understand:
  - [ ] GCC
  - [ ] Clang
  - [ ] Makefiles
  - [ ] Static vs Dynamic Linking
  - [ ] Object Files (.o)
  - [ ] ELF Binary Format
  - [ ] Symbols
  - [ ] Libraries (.a / .so)
  - [ ] Compiler Optimisations
  - [ ] Debugging with GDB
  - [ ] objdump
  - [ ] readelf
  - [ ] nm
  - [ ] strings
  - [ ] ldd

- [ ] **Memory Exploitation Fundamentals:** Learn:
  - [ ] Buffer Overflows (Stack & Heap)
  - [ ] Integer Overflows
  - [ ] Format String Vulnerabilities
  - [ ] Use-After-Free (UAF)
  - [ ] Double Free
  - [ ] Heap Corruption
  - [ ] Null Pointer Dereference
  - [ ] Race Conditions
  - [ ] TOCTOU (Time-of-Check to Time-of-Use)
  - [ ] Off-by-One Errors
  - [ ] Stack Canaries
  - [ ] DEP / NX
  - [ ] ASLR
  - [ ] PIE
  - [ ] RELRO
  - [ ] Safe Memory Management Practices

- [ ] **Essential Tools:** Gain practical experience with:
  - [ ] GDB
  - [ ] GEF or pwndbg
  - [ ] Valgrind
  - [ ] AddressSanitizer (ASan)
  - [ ] objdump
  - [ ] readelf
  - [ ] strings
  - [ ] nm
  - [ ] ltrace
  - [ ] strace
  - [ ] checksec

- [ ] **Automation & Mini Projects:** Build:

  - [ ] **Project: TCP Client/Server**
    - **Prerequisites:** TCP/UDP Sockets, `fork()` *(System Programming)*
    - **Topics to Learn:**
      - [ ] `socket()`, `bind()`, `listen()`, `accept()`, `connect()` syscall flow
      - [ ] Handling multiple clients with `fork()` or threads (POSIX Threads)

  - [ ] **Project: Simple Shell**
    - **Prerequisites:** `fork()`, `exec()` family, `wait()/waitpid()` *(System Programming)*, file descriptors, pipes *(System Programming)*
    - **Topics to Learn:**
      - [ ] Tokenizing user input and constructing `argv[]` arrays
      - [ ] Implementing piping (`|`), redirection (`>`, `<`), and built-in commands

  - [ ] **Project: Mini HTTP Server**
    - **Prerequisites:** TCP client/server *(TCP Client/Server project)*, file descriptors *(System Programming)*
    - **Topics to Learn:**
      - [ ] Parsing raw HTTP request lines and headers in C
      - [ ] Sending HTTP responses with correct status codes and content types

  - [ ] **Project: File Parser**
    - **Prerequisites:** Language Fundamentals (structs, file I/O, pointers), `strings` / `nm` *(Compiler & Binary Fundamentals)*
    - **Topics to Learn:**
      - [ ] Reading binary file formats byte-by-byte using `fread()` and struct mapping
      - [ ] Parsing magic bytes and structured headers

  - [ ] **Project: Process Monitor**
    - **Prerequisites:** Processes, signals, `ps` awareness *(System Programming)*, `/proc` filesystem
    - **Topics to Learn:**
      - [ ] Reading `/proc/<pid>/status`, `/proc/<pid>/maps` for live process info
      - [ ] Polling process state changes at intervals using `waitpid()` with `WNOHANG`

  - [ ] **Project: Memory Allocator (Mini malloc)**
    - **Prerequisites:** Memory Management (heap, `malloc`/`free`, memory alignment) *(Memory Management)*
    - **Topics to Learn:**
      - [ ] Implementing `sbrk()`-based heap management
      - [ ] Free list design, block coalescing, and fragmentation handling

  - [ ] **Project: ELF Parser**
    - **Prerequisites:** ELF Binary Format, `readelf`, `objdump` *(Compiler & Binary Fundamentals)*, File Parser project
    - **Topics to Learn:**
      - [ ] Parsing ELF header, section headers, program headers, and symbol tables in C
      - [ ] Extracting section names, entry points, and segment mappings

  - [ ] **Project: Simple Debugger**
    - **Prerequisites:** `ptrace` syscall awareness, `fork()`, signals *(System Programming)*, GDB familiarity *(Essential Tools)*
    - **Topics to Learn:**
      - [ ] Using `ptrace(PTRACE_ATTACH/PEEKDATA/CONT)` to control a traced process
      - [ ] Setting software breakpoints by patching `int3` (0xCC) into the instruction stream

  - [ ] **Project: Binary File Analyser**
    - **Prerequisites:** ELF Parser project, `strings`, `nm`, `ltrace`, `strace` *(Essential Tools)*
    - **Topics to Learn:**
      - [ ] Extracting printable strings, imported symbols, and section entropy from a binary
      - [ ] Detecting suspicious patterns (packed sections, unusual entry points)

- [ ] **Learning Outcome:** Develop a deep understanding of C programming, Linux internals, process execution, memory management, binary structure, and how memory corruption vulnerabilities occur—forming the foundation for reverse engineering, exploit development, binary exploitation, and operating system security.

---

#### C++ (Reverse Engineering & Software Analysis)

- [ ] **Core Language:** Master classes, objects, inheritance, polymorphism, encapsulation, abstraction, constructors, destructors, namespaces, templates, the Standard Template Library (STL), operator overloading, exception handling, smart pointers, RAII, move semantics, object lifecycles, and modern C++ (C++11/14/17) features.

- [ ] **Object-Oriented Internals:** Understand:
  - [ ] Classes & Objects
  - [ ] Constructors
  - [ ] Destructors
  - [ ] Inheritance
  - [ ] Multiple Inheritance
  - [ ] Virtual Functions
  - [ ] Pure Virtual Functions
  - [ ] VTables
  - [ ] VPointers (vptr)
  - [ ] Runtime Type Information (RTTI)
  - [ ] Dynamic Casting
  - [ ] Object Memory Layout
  - [ ] Name Mangling
  - [ ] Template Expansion
  - [ ] Inline Functions

- [ ] **Compiler & Binary Fundamentals:** Learn:
  - [ ] C++ Compilation Process
  - [ ] Name Demangling
  - [ ] Symbol Tables
  - [ ] Static vs Dynamic Linking
  - [ ] ELF (Linux)
  - [ ] PE (Windows)
  - [ ] Shared Libraries (.so / DLL)
  - [ ] Import & Export Tables
  - [ ] Exception Handling Internals
  - [ ] Debug Symbols

- [ ] **Reverse Engineering:** Learn how C++ applications appear inside:
  - [ ] Ghidra
  - [ ] IDA Pro
  - [ ] Binary Ninja
  - [ ] Radare2 / Cutter
  - [ ] x64dbg
  - [ ] WinDbg
  - [ ] GDB

- [ ] **Reverse Engineering Concepts:** Study:
  - [ ] Function Identification
  - [ ] Class Reconstruction
  - [ ] VTable Recovery
  - [ ] RTTI Analysis
  - [ ] Object Reconstruction
  - [ ] Constructor & Destructor Identification
  - [ ] Virtual Function Resolution
  - [ ] Control Flow Graphs (CFG)
  - [ ] Cross References (XREFs)
  - [ ] Strings Analysis
  - [ ] Import/Export Analysis
  - [ ] Symbol Recovery
  - [ ] Manual Decompilation

- [ ] **Malware Analysis Context:** Understand how C++ is commonly used in:
  - [ ] Malware loaders
  - [ ] Packers
  - [ ] Ransomware
  - [ ] Trojans
  - [ ] Remote Access Trojans (RATs)
  - [ ] Command & Control (C2) clients
  - [ ] Windows API-heavy applications

- [ ] **Essential Libraries & APIs:** Gain familiarity with:
  - [ ] Standard Template Library (STL)
  - [ ] Windows API (Win32)
  - [ ] C Runtime Library (CRT)
  - [ ] Boost _(awareness)_
  - [ ] COM (Component Object Model) — understand COM as the Windows binary interface standard for inter-process communication and component reuse. Every COM object has a **CLSID** (Class ID, a GUID) registered in `HKCR\CLSID\`. Clients instantiate objects via `CoCreateInstance()`. COM objects run **in-process** (DLL loaded into caller), **out-of-process** (separate EXE via DCOM), or in a **surrogate process**. Security relevance for RE: COM is ubiquitous in Windows — shell extensions, Office automation, WMI providers, and security products all use COM. When reversing a Windows binary, COM call patterns (`QueryInterface`, `AddRef`, `Release`, vtable dispatch) are a key pattern to recognise. **COM hijacking** (a persistence/privilege escalation technique) works by placing a malicious DLL at a HKCU registry path that Windows searches before HKLM — no admin rights required; the malicious COM object loads whenever a privileged process instantiates the targeted CLSID. Detect via Procmon (`RegQueryValue` on CLSID paths returning `NAME NOT FOUND`) and Sysmon Event ID 7.

- [ ] **Practical Projects:**

  - [ ] **Project: ELF Parser (C++)**
    - **Prerequisites:** ELF Binary Format *(C — Compiler & Binary Fundamentals)*, C ELF Parser *(C mini projects)*, Core Language (classes, structs) *(C++ Core Language)*
    - **Topics to Learn:**
      - [ ] Mapping ELF structures to C++ classes with clean encapsulation
      - [ ] Walking section and program header tables with iterators

  - [ ] **Project: PE Parser**
    - **Prerequisites:** ELF Parser (C++) *(above)*, PE format awareness *(Compiler & Binary Fundamentals — PE)*
    - **Topics to Learn:**
      - [ ] Parsing PE/COFF headers: DOS stub, NT headers, section table, import/export directories
      - [ ] Extracting imported DLLs, function names, and RVA-to-offset conversions

  - [ ] **Project: Binary String Extractor**
    - **Prerequisites:** Binary File Analyser *(C mini projects)*, STL strings/iterators *(C++ Core Language)*
    - **Topics to Learn:**
      - [ ] Scanning raw binary buffers for printable ASCII and wide-character strings
      - [ ] Filtering by minimum length and encoding type (ASCII, UTF-16LE)

  - [ ] **Project: Symbol Demangler**
    - **Prerequisites:** Name Mangling, Symbol Tables *(Compiler & Binary Fundamentals — C++)*, `nm` *(C Essential Tools)*
    - **Topics to Learn:**
      - [ ] Parsing Itanium ABI-mangled names (`_Z` prefix rules)
      - [ ] Using `abi::__cxa_demangle()` and implementing a manual partial parser

  - [ ] **Project: Mini Disassembler**
    - **Prerequisites:** ELF/PE Parser *(above)*, instruction encoding awareness from GDB/objdump usage *(C Essential Tools)*
    - **Topics to Learn:**
      - [ ] Decoding x86-64 instruction opcodes and ModRM bytes
      - [ ] Linear sweep vs recursive descent disassembly strategies

  - [ ] **Project: Windows API Monitoring Tool**
    - **Prerequisites:** Win32 API, COM awareness *(Essential Libraries & APIs)*, PE Parser *(above)*
    - **Topics to Learn:**
      - [ ] IAT (Import Address Table) hooking — patching function pointers to redirect calls
      - [ ] Using `WriteProcessMemory` / `VirtualProtect` to modify a live process's IAT

  - [ ] **Project: Simple DLL Loader**
    - **Prerequisites:** Windows API *(Essential Libraries & APIs)*, Static vs Dynamic Linking, Shared Libraries *(Compiler & Binary Fundamentals — C++)*
    - **Topics to Learn:**
      - [ ] `LoadLibrary()` / `GetProcAddress()` for manual DLL loading
      - [ ] Reflective DLL loading concept — mapping a DLL from memory without `LoadLibrary`

  - [ ] **Project: Basic Binary Patcher**
    - **Prerequisites:** ELF/PE Parser *(above)*, Mini Disassembler *(above)*, Simple Debugger *(C mini projects)*
    - **Topics to Learn:**
      - [ ] Locating target bytes/instructions in a binary and overwriting them on disk
      - [ ] Recalculating checksums and fixing up section headers after patching

- [ ] **Learning Outcome:** Read, analyse, reconstruct, and understand modern C++ binaries by recognising compiler-generated patterns, object-oriented structures, Windows/Linux APIs, and binary internals during malware analysis, reverse engineering, exploit research, and advanced penetration testing.

---

---

## Module 02: Linux Administration
[[Module-02_Linux-Administration|📁]]

> [!NOTE]
> **📚 Recommended Books for This Module**
> - 🔴 `The Linux Command Line - A Complete Introduction` — Primary CLI and admin reference
> - 🟡 `Using And Administering Linux Volume 1 Zero To SysAdmin Getting Started` — systemctl, user management, /etc/ configs
> - 🟡 `Using And Administering Linux Volume 2 Zero To SysAdmin Advanced` — Advanced admin and service configuration
> - 🟢 `Using And Administering Linux Volume 3 Zero To SysAdmin Network` — Network services on Linux

> [!TIP]
> ⏱️ **Module 02 Total Time Budget: 1.5–2 weeks**
> 6 practical topics (2 days each) + 7 structured labs (3–4 days). Every single topic requires hands-on practice in a running Ubuntu VM. If you are only reading and not executing commands, you are not doing this module.

_Stage 1 — Foundation | Prerequisite: OS Internals | This module teaches the Linux administration skills required by the Foundation Proof Gate and used throughout every subsequent Stage._

### Topic 1: User & Access Management (Linux) — 🔬 Practical
[[Module-02_Linux-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: Users/groups (useradd, usermod, /etc/passwd, /etc/shadow), password policy (chage, PAM). Day 2: File permissions (chmod octal + symbolic, SUID/SGID/sticky), sudo rules (visudo), ACLs (setfacl/getfacl). Deliverable: create 5 users with different permission profiles and verify access works as expected.

- [x] **User Accounts:** Create, modify, and delete users with **useradd/usermod/userdel**. Understand **/etc/passwd**, **/etc/shadow**, and **/etc/group** file structures.

- [x] **Group Management:** Create groups, assign users to primary and supplementary groups, understand **newgrp** and group-based access control.

- [x] **Password Policy:** Configure password aging with **chage**, set complexity requirements via **PAM (pam_pwquality)**, and understand **/etc/login.defs**.

- [x] **Sudo Configuration:** Understand **/etc/sudoers** syntax, use **visudo**, configure per-user and per-group sudo rules, and understand **NOPASSWD** risks.

- [x] **File Permissions:** Master **rwx**, **chmod** (symbolic and octal), **chown**, **chgrp**. Understand **SUID, SGID, sticky bit** and their security implications.

- [x] **ACLs:** Configure **POSIX ACLs** with **getfacl/setfacl** for fine-grained access control beyond standard permissions.

### Topic 2: Service & Process Management (Linux) — 🔬 Practical
[[Module-02_Linux-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: systemd (systemctl start/stop/enable/mask, unit files, targets). Day 2: Process management (ps, top, kill, nice, zombie processes), cron/systemd timers, and package management (apt/dnf). Boot sequence drill: trace GRUB2 → systemd → target from cold boot in your VM.

- [x] **systemd:** Manage services with **systemctl** (start, stop, enable, disable, status, mask). Understand **unit files**, **targets**, and **dependencies**.

- [x] **Process Management:** Use **ps, top, htop, kill, killall, nice, renice**. Understand **PID, PPID, process states, zombie processes**, and **signal handling**.

- [x] **Cron & Timers:** Schedule tasks with **crontab** and **systemd timers**. Understand cron syntax, **/etc/cron.d/**, and security implications of cron jobs.

- [x] **Package Management:** Install, update, and remove software with **apt (Debian/Ubuntu)** and **dnf/yum (RHEL/Fedora)**. Understand **repositories, GPG signing, and dependency resolution**.

- [x] **Boot Process:** Understand **GRUB2 → systemd → target** boot sequence, **runlevels/targets**, and **single-user mode** for recovery.

### Topic 3: Networking (Linux) — 🔬 Practical
[[Module-02_Linux-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: Interface config (ip addr, ip route, nmcli), DNS resolution (/etc/resolv.conf, dig, systemd-resolved), socket inspection (ss). Day 2: Firewall config (iptables/nftables/ufw) with working rules, SSH hardening (/etc/ssh/sshd_config: disable root login, key-only auth, fail2ban). Deliverable: working SSH key-only setup with firewall blocking all except port 22.

- [ ] **Network Configuration:** Configure interfaces with **ip addr, ip link, ip route**. Understand **DHCP vs. static**, **/etc/netplan/**, **/etc/network/interfaces**, and **NetworkManager (nmcli)**.

- [ ] **DNS Resolution:** Understand **/etc/resolv.conf**, **/etc/hosts**, **systemd-resolved**, and **dig/nslookup/host** for troubleshooting.

- [ ] **Socket Inspection:** Use **ss** and **netstat** to identify listening services, active connections, and process-socket bindings.

- [ ] **Firewall (iptables/nftables/ufw):** Configure basic packet filtering rules. Understand **chains (INPUT, OUTPUT, FORWARD)**, **default policies**, **stateful tracking**, and **logging**.

- [ ] **SSH Hardening:** Configure **/etc/ssh/sshd_config** — disable root login, enforce key-based auth, change default port, configure **fail2ban**, and understand **SSH tunneling (local, remote, dynamic)**.

### Topic 4: Log Analysis & Monitoring (Linux) — 🔬 Practical
[[Module-02_Linux-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — journalctl (filter by unit, priority, time range), syslog (/var/log/auth.log, /var/log/syslog), logrotate config, dmesg reading, system health commands (uptime, free, df, iostat). Deliverable: find and annotate 3 suspicious events in /var/log/auth.log from your own SSH/sudo activity.

- [ ] **journalctl:** Query systemd journal logs — filter by **unit, priority, time range, boot**. Understand **persistent vs. volatile** journaling.

- [ ] **Syslog:** Understand **/var/log/syslog**, **/var/log/auth.log**, **/var/log/kern.log**, **/var/log/secure**. Configure **rsyslog** for remote forwarding.

- [ ] **Log Rotation:** Configure **logrotate** to prevent disk exhaustion. Understand **rotation frequency, compression, retention policies**.

- [ ] **dmesg:** Read kernel ring buffer for **hardware errors, driver issues, and boot diagnostics**.

- [ ] **Monitoring Tools:** Use **uptime, free, df, du, iostat, vmstat** for system health monitoring. Understand when to investigate further.

### Topic 5: Storage & Filesystem (Linux) — 🔬 Practical
[[Module-02_Linux-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — Disk mgmt (fdisk, lsblk, blkid), filesystem creation (mkfs, mount, fstab), LVM (create PV/VG/LV, extend without downtime), LUKS encryption (cryptsetup luksFormat, luksOpen). Deliverable: create an LVM volume, add a LUKS-encrypted partition, and mount it at boot via /etc/crypttab and fstab.

- [ ] **Disk Management:** Use **fdisk, parted, lsblk, blkid** to manage partitions. Understand **MBR vs. GPT**.

- [ ] **Filesystem Operations:** Create filesystems with **mkfs**, mount with **mount/fstab**, understand **ext4, XFS, Btrfs** differences.

- [ ] **LVM:** Create and manage **Physical Volumes, Volume Groups, Logical Volumes**. Extend and resize volumes without downtime.

- [ ] **Disk Encryption:** Encrypt partitions with **LUKS (cryptsetup)**. Understand **dm-crypt**, key slots, and unlock-at-boot configuration.

### Topic 6: Security Hardening (Linux) — 🔬 Practical
[[Module-02_Linux-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: SELinux (getenforce, setenforce, audit.log denials, audit2allow) or AppArmor (aa-status, aa-genprof). Day 2: System auditing (auditd rules, ausearch, aureport) and kernel hardening (sysctl params: ASLR, ip_forward, protected_hardlinks). Deliverable: write a custom auditd rule, trigger it, find it in ausearch output.

- [ ] **SELinux:** Understand **enforcing, permissive, disabled** modes. Use **getenforce, setenforce, sestatus**. Read **audit.log** denials and create custom policies with **audit2allow**.

- [ ] **AppArmor:** Understand **profiles, complain vs. enforce mode**. Use **aa-status, aa-genprof** for profile creation.

- [ ] **System Auditing:** Configure **auditd** rules to monitor file access, user commands, and privilege escalation. Use **ausearch** and **aureport**.

- [ ] **Kernel Hardening:** Understand **sysctl** parameters (**net.ipv4.ip_forward**, **kernel.randomize_va_space**, **fs.protected_hardlinks**) and how to persist them.

### Lab Progression (Linux)

| Level | Task | Deliverable |
| ----- | ---------------------------------------------------------------------- | ------------------------------------------ |
| 1 | Set up a fresh Ubuntu/Debian VM from ISO | Working VM with SSH access |
| 2 | Create 5 users with different group memberships and sudo rules | Screenshot of /etc/sudoers and group files |
| 3 | Configure SSH key-only auth + fail2ban | SSH hardening checklist document |
| 4 | Set up iptables/nftables firewall rules allowing only SSH, HTTP, HTTPS | Firewall ruleset export |
| 5 | Analyze auth.log to identify failed login patterns | 1-page log analysis report |
| 6 | Set up LVM, create/extend logical volumes | Screenshot of lvm commands and df output |
| 7 | Enable SELinux/AppArmor, troubleshoot a denied operation | Audit log analysis + policy fix document |

### Linux Lab Practice Guidance

> [!NOTE]
> **Two Corrections Before Starting:**
> - **`pwn.college` Linux Luminarium** is not the deepest option — the platform itself says it's very introductory and tells people already comfortable in Linux to skip it. Use **only** the `permissions`, `processes`, and `shenanigans` parts.
> - **SadServers** has paid scenarios as well as free ones. The free ones require an email signup, and each scenario shows its access level.

**Order to work through:**
1. **[THM Linux Fundamentals 1–3](https://tryhackme.com/module/linux-fundamentals)** — Quick and fills any gaps. Do it in **week 1**.
2. **[OverTheWire Bandit](https://overthewire.org/wargames/bandit/) 0–25** — Daily filler through **weeks 1–3**. After each level, write down which concept it used.
3. **[cmdchallenge.com](https://cmdchallenge.com/)** — Optional drills for pipes, `grep`, `find`, and `awk`. Do it only if Bandit feels shaky on text processing.
4. **`pwn.college` (pick only these three modules, weeks 2–3 — skim or skip the basics):**
   - [Permissions](https://pwn.college/linux-luminarium/permissions)
   - [Processes and jobs](https://pwn.college/linux-luminarium/processes/)
   - [Shenanigans](https://pwn.college/linux-luminarium/shenanigans)
5. **[SadServers scenarios](https://sadservers.com/scenarios)** — Main administration practice from **weeks 3–4 onward**. Filter by *Linux & Bash*, *systemd*, *networking*, *storage*, *SSH*, and *cron*, and pick the free ones. Aim for **2 a week**.
6. **[OverTheWire Leviathan](https://overthewire.org/wargames/leviathan/)** — Do it right after Bandit 25. It teaches `ltrace` and `strace` thinking.
7. **HTB Academy Linux Fundamentals** — Optional structured text and lab. Search for it on Academy, since some modules are paywalled and free coverage should be checked first.
8. **RHCSA exam objectives (`redhat.com`)** — Don't take the exam. Use the objectives as a *"can I do this blind?"* checklist. Search for `"RHCSA EX200 exam objectives"`.

> [!WARNING]
> **Don't touch these yet:**
> - **[THM Linux PrivEsc](https://tryhackme.com/room/linuxprivesc)** belongs to **Module 13**, not now.
> - **Natas** is a web module, so save it for **Module 07**.

> [!TIP]
> **Treat steps 1–6 as a menu, not a checklist.** Your [[Cyber-Security/Roadmap/README#⏱️ Daily Protocol\|Daily Protocol]] still decides the order: THM room first, Bandit if time is left, SadServers on a lab-heavy day.

> [!IMPORTANT]
> **Move-On Gate:** I can create users, manage services, configure networking, read logs, and harden a Linux system from scratch without referring to documentation for basic commands.

---

---

## Module 03: Windows Administration
[[Module-03_Windows-Administration|📁]]

> [!NOTE]
> **📚 Recommended Books for This Module**
> - 🔴 `EA - Windows Security Internals with PowerShell` — Deep Windows internals + PowerShell scripting (also critical in Stage 4)
> - 🟡 `Windows PowerShell Cookbook` — PowerShell command reference for admin tasks

> [!TIP]
> ⏱️ **Module 03 Total Time Budget: 2–2.5 weeks**
> 6 practical topics + 7 structured labs. This module is heavier than it looks — Topic 6 (Kerberos) alone needs 3–4 days, and realistically 5–6 days for learners without prior Windows identity background. Budget the upper end. Run a Windows Server 2022 VM for every topic. Do not do this module on a Linux-only machine.

_Stage 1 — Foundation | Prerequisite: OS Internals | This module teaches Windows administration skills required by the Foundation Proof Gate and used throughout Active Directory (Module 19), Cloud (Module 20), and Defensive modules._

### Topic 1: User & Access Management (Windows) — 🔬 Practical
[[Module-03_Windows-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — Local users/groups (lusrmgr.msc, net user), NTFS permissions (inheritance, explicit vs inherited), share permissions (SMB, Everyone vs Authenticated Users), UAC integrity levels, and Local Security Policy. Deliverable: configure a shared folder with NTFS + share permissions and document effective access for 3 different user types.

- [ ] **Local Users & Groups:** Create and manage local accounts with **lusrmgr.msc** and **net user/net localgroup** commands. Understand **built-in accounts (Administrator, Guest, SYSTEM)**.

- [ ] **NTFS Permissions:** Configure **read, write, modify, full control** on files/folders. Understand **inheritance, explicit vs. inherited permissions**, and **effective permissions**.

- [ ] **Share Permissions:** Distinguish between **NTFS and share permissions**. Configure **SMB shares** and understand **Everyone vs. Authenticated Users** security implications.

- [ ] **User Account Control (UAC):** Understand **UAC prompts, integrity levels (low, medium, high, system)**, and how UAC affects administrative operations.

- [ ] **Local Security Policy:** Configure **password policy, account lockout policy, user rights assignments** via **secpol.msc** and **gpedit.msc**.

### Topic 2: System Management (Windows) — 🔬 Practical
[[Module-03_Windows-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — Windows services (services.msc, sc.exe, service accounts), Registry (hive navigation, Run/RunOnce keys, malware persistence patterns), Task Scheduler (SYSTEM-run tasks), Windows Firewall (wf.msc, netsh, profiles). Deliverable: identify all auto-start registry keys on your VM and document which could be used for persistence.

- [ ] **Windows Services:** Manage services with **services.msc** and **sc.exe/Get-Service**. Understand **service accounts (LocalSystem, LocalService, NetworkService)**, startup types, and recovery options.

- [ ] **Registry:** Navigate **HKLM, HKCU, HKCR, HKU** hives. Understand **Run/RunOnce keys**, **service configurations**, and how malware uses the registry for persistence.

- [ ] **Task Scheduler:** Create and manage scheduled tasks. Understand **triggers, actions, conditions**, and security implications of tasks running as SYSTEM.

- [ ] **Windows Firewall:** Configure **inbound/outbound rules** with **Windows Defender Firewall with Advanced Security (wf.msc)** and **netsh**. Understand **profiles (Domain, Private, Public)**.

- [ ] **Windows Update:** Understand **WSUS, Windows Update for Business**, and **patch management** concepts. Know how to check update history and roll back problematic updates.

### Topic 3: Event Viewer & Auditing (Windows) — 🔬 Practical
[[Module-03_Windows-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: Event log structure (eventvwr.msc), all key Event IDs listed — generate each one yourself (failed logon, process creation, group membership change) and find it in the log. Day 2: Audit Policy (auditpol.exe), Sysmon install + config (SwiftOnSecurity template), PowerShell Script Block Logging. Deliverable: a Sysmon + audit policy baseline document.

- [ ] **Event Log Structure:** Navigate **Application, System, Security, Setup** logs in **Event Viewer (eventvwr.msc)**. Understand **Event IDs, sources, levels (Information, Warning, Error, Critical)**.

- [ ] **Key Security Event IDs:** Know the critical Event IDs:
  - **4624** — Successful logon (with logon types: 2=Interactive, 3=Network, 10=RemoteInteractive)
  - **4625** — Failed logon (track brute force attempts)
  - **4634/4647** — Logoff
  - **4672** — Special privileges assigned (admin logon)
  - **4688** — Process creation (critical for detecting malware execution)
  - **4720** — User account created
  - **4732** — Member added to security-enabled local group
  - **1102** — Audit log cleared (indicator of cover-up)
  - **7045** — Service installed (persistence indicator)

- [ ] **Audit Policy:** Configure **Advanced Audit Policy** via **Group Policy** or **auditpol.exe**. Enable auditing for **logon events, object access, privilege use, process tracking**.

- [ ] **Sysmon:** Install and configure **Sysmon** with a baseline configuration (e.g., SwiftOnSecurity/Olaf Hartong config). Understand **Event IDs 1 (Process Create), 3 (Network Connect), 7 (Image Loaded), 11 (File Created), 13 (Registry Value Set)**.

- [ ] **PowerShell Logging:** Enable **Script Block Logging (Event ID 4104)**, **Module Logging**, and **Transcription Logging**. Understand why these are critical for detecting fileless attacks.

### Topic 4: PowerShell Administration (Windows) — 🔬 Practical
[[Module-03_Windows-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Core cmdlets (Get-Process, Get-WinEvent, Get-CimInstance), pipeline/filtering, PowerShell Remoting (Enable-PSRemoting, Invoke-Command, double-hop auth), WMI/CIM queries (Win32_Process, Win32_Service), and AD module basics (Get-ADUser, Get-ADGroup). Deliverable: write a script that collects process list + open network connections and exports to CSV.

- [ ] **Core Cmdlets:** Master **Get-Process, Get-Service, Get-EventLog, Get-WinEvent, Get-ChildItem, Get-Content, Set-Item, New-Item, Remove-Item, Test-NetConnection**.

- [ ] **Pipeline & Filtering:** Use **Where-Object, Select-Object, Sort-Object, Group-Object, Measure-Object, ForEach-Object, Export-Csv, ConvertTo-Json**.

- [ ] **Remote Management:** Configure and use **PowerShell Remoting (Enable-PSRemoting, Invoke-Command, Enter-PSSession, New-PSSession)**. Understand **WinRM** configuration and **double-hop** authentication issues.

- [ ] **WMI/CIM:** Query system information with **Get-CimInstance** (Win32_Process, Win32_Service, Win32_OperatingSystem). Understand WMI as both an administration and attack tool.

- [ ] **Active Directory Basics:** Use **RSAT tools** and **Active Directory PowerShell module** (Get-ADUser, Get-ADGroup, Get-ADComputer). Understand **OU structure, GPO basics, DNS integration with AD**.

### Topic 5: Active Directory Concepts (Prerequisite for Module 19) — 🧠 Conceptual
[[Module-03_Windows-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — AD architecture (domains, forests, OUs, trusts, replication, DC vs member server), GPO creation and linking (computer vs user config, gpupdate, rsop.msc, inheritance/blocking), DNS in AD (SRV records, forward/reverse zones, dynamic registration), DHCP authorization. Deliverable: draw a full AD topology diagram from scratch with domains, OUs, DCs, trust types.

- [ ] **AD Architecture:** Understand **domains, forests, trusts, OUs, sites**, and **replication**. Know the difference between a **domain controller** and a **member server**.

- [ ] **Group Policy Basics:** Create and link **GPOs**. Understand **computer vs. user configuration**, **gpupdate /force**, **rsop.msc**, and **GPO inheritance/blocking**.

- [ ] **DNS in AD:** Understand why **AD-integrated DNS** is critical. Know **SRV records (\_ldap.\_tcp)**, **forward/reverse lookup zones**, and **dynamic DNS registration**.

- [ ] **DHCP in AD:** Understand **DHCP server authorization**, **scopes, reservations, options**, and how DHCP integrates with DNS.

> [!NOTE]
> **Stage 5 → Stage 6 Transition:** Stage 5 gives me the conceptual map of Active Directory — the structure, objects, and administrative mechanisms. Stage 6 gives me the protocol mechanics — _why_ these structures exist and _how_ authentication flows through them. The overlap you may notice on account types and trust architecture is intentional: Stage 5 names them, Stage 6 explains how they are exploited. Both topics are required before Stage 4 Module 19 (Active Directory attacks). Do not skip Topic 6 even if Topic 5 felt complete.

### Topic 6: Windows Identity & Kerberos Protocol Foundations (Critical Prerequisite for Module 19) — 🧠 Conceptual
[[Module-03_Windows-Administration|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 3–4 days (5–6 days if new to Windows identity)** — This is the hardest conceptual topic in Module 03. Do NOT rush it.
> Day 1: Kerberos flow (AS-REQ → AS-REP → TGS-REQ → TGS-REP → AP-REQ). Draw it from memory.
> Day 2: SPNs, LDAP directory structure, DN format, LDAP filters, anonymous bind risks.
> Day 3: Forest/domain/trust architecture (types, direction, SID history), LSDOU policy processing, account types and privilege tiers.
> Day 4: Delegation types (Unconstrained/Constrained/RBCD), AD ACLs (DACLs, dangerous ACE types), ADCS awareness, DPAPI, Windows Hello.
> Deliverable: From a lab DC, run `klist`, `setspn -T domain -Q */*`, and `ldapsearch`. Annotate every field you see.

> [!NOTE]
> **Prerequisite: Stage 5 Required.** This stage explains the authentication protocols and cryptographic mechanisms behind the Active Directory concepts introduced in Stage 5. Where Stage 5 told you that SPNs, service accounts, and delegation exist — Stage 6 explains _how they work at the protocol level_ and _why that makes them exploitable_. Read Stage 5 first, then return here.

> [!IMPORTANT]
> **Why This Exists Here:** Module 19 (Active Directory attacks in Stage 4) immediately begins with Kerberoasting, AS-REP Roasting, ADCS abuse, and ACL exploitation. These techniques are impossible to understand deeply without knowing the underlying Kerberos protocol, LDAP structure, and trust architecture. This topic provides that foundation **before** I reach Stage 4 — not during it. Do not skip this topic even if it feels abstract now; it will crystallize completely when I reach the AD attacks.

- [ ] **Kerberos Authentication Flow:** Trace the full authentication lifecycle step-by-step:
  - **AS-REQ:** Client sends authentication request to the KDC (Key Distribution Center) on the DC, encrypted with user's password hash
  - **AS-REP:** KDC returns a **TGT (Ticket-Granting Ticket)** encrypted with the `krbtgt` account hash — this is what AS-REP Roasting steals
  - **TGS-REQ:** Client presents TGT to request a service ticket for a specific service (identified by its **SPN**)
  - **TGS-REP:** KDC returns a **TGS (Ticket-Granting Service)** ticket encrypted with the **service account's hash** — this is what Kerberoasting steals
  - **AP-REQ:** Client presents TGS to the target service for authentication
  - Understand why the `krbtgt` hash is the most valuable domain credential (Golden Ticket uses it)

- [ ] **Service Principal Names (SPNs):** Understand how SPNs (e.g., `MSSQLSvc/sqlserver.corp.local:1433`) link a service to a user/computer account. Know that **any account with an SPN is Kerberoastable** — this is why monitoring SPNs is a security control.

- [ ] **LDAP Directory Structure:** Understand the **Lightweight Directory Access Protocol** as the query language for Active Directory:
  - **Distinguished Names (DNs):** `CN=John Smith,OU=Finance,DC=corp,DC=local` — how AD objects are addressed
  - **Attributes:** `sAMAccountName`, `userPrincipalName`, `memberOf`, `servicePrincipalName`, `pwdLastSet`, `userAccountControl`
  - **LDAP Filters:** `(&(objectClass=user)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))` — how BloodHound and tools like `ldapsearch` query the directory
  - **Anonymous LDAP Bind:** Understand that misconfigured DCs allow unauthenticated LDAP enumeration — the root cause of many BloodHound discoveries

- [ ] **Forest, Domain, and Trust Architecture:**
  - **Domain:** Single namespace boundary (corp.local); has one or more Domain Controllers
  - **Forest:** Collection of domains sharing a schema, config, and Global Catalog; the security boundary (not the domain)
  - **Trust Types:** Parent-child (automatic, transitive), tree-root (automatic, transitive), external (manual, non-transitive), forest trust (manual, transitive with caveats), shortcut trust (manual optimization)
  - **Trust Direction:** One-way vs bidirectional; understand that trust direction and access direction are opposite — if Domain A trusts Domain B, users **in B** can access resources **in A**
  - **SID History:** How migrated accounts carry old SIDs and why this is an attack vector (SID History injection)

- [ ] **Group Policy Processing Order (LSDOU):**
  - **LSDOU:** Local → Site → Domain → Organizational Unit — later policies override earlier ones by default
  - **Block Inheritance / Enforce:** How to break and restore the processing chain
  - **Group Policy Filtering:** Security filtering (who the GPO applies to) vs WMI filtering (what systems it applies to)
  - **gpresult /R and /H:** How to audit effective policy on a target system — critical for understanding privilege gaps

- [ ] **Account Types and Privilege Tiers:**
  - **Standard User Accounts:** Interactive logon, default domain users
  - **Service Accounts:** Run services; often have excessive privileges; Kerberoastable if SPN is set
  - **Managed Service Accounts (MSA/gMSA):** Auto-rotating passwords; not Kerberoastable (key defensive control)
  - **Computer Accounts:** Machine identity in the domain; end with `$` (e.g., `WORKSTATION01$`); have passwords that auto-rotate every 30 days
  - **Built-in Groups:** Domain Admins, Enterprise Admins, Schema Admins, Account Operators, Backup Operators — understand which grant what level of access
  - **Protected Users Group:** Removes NTLM, DES, RC4 Kerberos, and credential caching — the strongest built-in hardening group

- [ ] **Windows Hello & Modern Authentication:** WHfB replaces passwords with a TPM-backed **public/private key pair** — the private key never leaves the device. Consumer Hello PIN is local-only (unlocks TPM key, not sent over the network). *Security angle: defeats password spraying and NTLM relay; attackers pivot to ADCS certificate attacks (ESC14) or TPM compromise instead.*

- [ ] **Windows Credential Providers & DPAPI:** Logon UI (winlogon.exe) loads **Credential Provider DLLs** that collect auth input and pass it to the LSA. **DPAPI** seals browser passwords, WiFi PSKs, and RDP creds using a master key derived from the user's password hash. *Security angle: rogue Credential Provider DLL = credential harvester (detect with Sysmon EID 7); DPAPI master key extraction via LSASS or domain backup key (`DPAPI_SYSTEM`). Tools: `mimikatz dpapi::`, `pypykatz`.*

- [ ] **Delegation Types:**
  - **Unconstrained Delegation:** Any service on a machine set with unconstrained delegation receives the user's TGT — extremely dangerous; classic target for the "Printer Bug" attack
  - **Constrained Delegation:** Service can only impersonate to specific target SPNs; still abusable with S4U2Self/S4U2Proxy techniques
  - **Resource-Based Constrained Delegation (RBCD):** Defined on the resource, not the caller; abusable when I have `WriteProperty` on a computer object

- [ ] **Access Control Lists (ACLs) in Active Directory:**
  - **DACLs:** Discretionary Access Control Lists — who can do what to an AD object
  - **Dangerous ACE types:** `GenericAll`, `GenericWrite`, `WriteOwner`, `WriteDACL`, `AllExtendedRights`, `ForceChangePassword`, `Self-Membership`
  - Understand that these ACEs — not just group membership — define the attack paths BloodHound discovers
  - Practice reading an AD object's Security tab and correlating it to BloodHound edges

- [ ] **Active Directory Certificate Services (ADCS) — Awareness:**
  - Understand that ADCS is the PKI infrastructure for issuing certificates to users, machines, and services
  - Know that certificates can be used for authentication (PKINIT) and that misconfigured certificate templates are the root cause of ESC1–ESC8 vulnerabilities
  - I do not need to exploit these now — I need to know they exist so the Module 19 coverage makes sense

> [!TIP]
> **Lab Exercise:** Build a Windows Server 2022 Domain Controller lab (if not already done from Stage 3–5 labs). Run `ldapsearch -x -H ldap://DC_IP -b "DC=corp,DC=local"` from a Linux host. Run `klist` on a domain-joined Windows machine after logon to see my TGT. Run `setspn -T corp.local -Q */*` to list all SPNs. These three commands will make everything above concrete.

### Lab Progression (Windows)

| Level | Task | Deliverable |
| ----- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| 1 | Install Windows Server 2022 in VM | Working VM with RDP access |
| 2 | Create local users, configure NTFS permissions on shared folder | Permission matrix document |
| 3 | Promote to Domain Controller, create OU structure with 10+ users | AD topology screenshot |
| 4 | Configure Group Policy (password policy, software restriction) | GPO summary document |
| 5 | Enable Advanced Audit Policy + Sysmon, generate logon events | Event log analysis (identify 4624, 4625, 4688 events) |
| 6 | Configure Windows Firewall rules via PowerShell | Exported firewall ruleset |
| 7 | Write PowerShell script to audit AD: list all admins, find stale accounts, export report | Working .ps1 script + CSV output |

### Windows Admin Lab Practice Guidance

> [!NOTE]
> Labs are ordered **easiest first**. Check the lock icon on TryHackMe rooms, since free and premium status changes.

#### Hosted Labs *(No Setup)*

| Topic | Where to practice |
| --- | --- |
| Windows basics, CLI, PowerShell | **TryHackMe**: *Windows Fundamentals 1–3*, *Windows PowerShell*, *Windows Command Line* *(skip any that are locked)*. |
| Active Directory basics | **TryHackMe**: *Active Directory Basics*, Windows Server fundamentals-style rooms, then *Windows Internals* *(skip locked ones)*. |
| PowerShell as a language | **[PowerShell Practice on Microsoft Learn](https://learn.microsoft.com/training/paths/get-started-windows-powershell/)**: free modules with a sandbox in the browser. |
| Server admin (AD, DNS, DHCP, GPO) | **Microsoft Learn** training paths for Windows Server, plus a free Azure account sandbox where offered. |
| Wargame style | [OverTheWire](https://overthewire.org/wargames/) is Linux-only, so skip it here. Use **TryHackMe** and **HTB Academy** (*Windows Fundamentals*, *Introduction to Active Directory*; check free sections). |
| Windows security basics | **Blue Team Labs Online** and **CyberDefenders** *(free Windows event log and forensics challenges)*. |

#### Local Tools on Your Fedora Machine

Windows can't run natively on Fedora, so use VMs:

```bash
# KVM/libvirt stack for Windows guests
sudo dnf install @virtualization virt-manager
```

- **Free Windows VMs:** download the **Windows 11** or **Windows Server 2022** evaluation ISO from the Microsoft Evaluation Center (180-day trial, legal and free). Install it in KVM with the `virtio` drivers.
- **Build an Active Directory lab:**
  - **VM 1:** Windows Server, promoted to Domain Controller (AD DS, DNS).
  - **VM 2:** Windows 11, joined to the domain.
  - Put both on the same KVM virtual network from your **Module 04** lab.
- **Practice in the lab:**
  - Create users, groups, and OUs.
  - Set a GPO (password policy, a mapped drive).
  - Configure DHCP and DNS records.
  - Share a folder and set NTFS and share permissions.
- **PowerShell:** do the same tasks with `New-ADUser`, `Get-ADGroupMember`, `Get-EventLog`, and `Get-Service`. PowerShell also runs on Fedora (`dnf install powershell` via Microsoft's repo) for syntax practice.
- **Event logs:** break something on purpose (wrong password logins) and find the Event IDs (`4624`, `4625`, `4720`) in Event Viewer.
- **Snapshots:** take a snapshot before each experiment so you can roll back.

#### Suggested Order

1. **TryHackMe Windows Fundamentals 1–3** and the **Command Line** room.
2. **PowerShell basics on Microsoft Learn**, then repeat the tasks in a **Windows 11 VM**.
3. Build the **Windows Server VM**, promote it to a **DC**, and join the **Windows 11 VM**.
4. **Users, groups, GPO, DHCP, DNS, and permissions** in your lab.
5. **TryHackMe Active Directory Basics**, then event log challenges on **CyberDefenders** as a gap check.

#### Per Lab

- Write a short note: what you configured, the command or GUI path, and how you verified it.
- Keep your PowerShell scripts (bulk user creation, log queries) in the repo as **Proof Gate** material.

> [!WARNING]
> **Don't do these yet:**
> - Skip **AD attacks** (Kerberoasting, BloodHound, pass-the-hash) until the admin side feels natural.
> - **Don't use cracked or unlicensed Windows ISOs.** The evaluation ISOs are free and enough.
> - Only test in your own VMs and the labs above — **never** real company networks.

> [!IMPORTANT]
> **Move-On Gate:** I can set up a Windows domain from scratch, create users/groups/GPOs, read Event Viewer logs to identify suspicious activity, and write basic PowerShell automation scripts without referring to documentation for core tasks.

---

### macOS Security Awareness (Supplemental)

> macOS endpoints are present in most enterprises, especially in development, design, and executive teams. This sidebar provides enough context to avoid a knowledge gap when encountering macOS in the field. Full macOS exploitation is an advanced specialization.

- [ ] **macOS Security Architecture:** Understand **Gatekeeper** (app signing verification), **System Integrity Protection (SIP)** (restricts root from modifying system files), and **Transparency, Consent, and Control (TCC)** (permission prompts for camera, mic, files).

- [ ] **macOS Filesystem & Users:** Know **APFS (encrypted by default), /System, /Library, /Users, /Applications** directory structure. Understand **dscl** for user management and **sudo/admin** vs standard user roles.

- [ ] **macOS Logging:** Understand **Unified Logging (log show/log stream)**, **Console.app**, and how macOS logs differ from Windows Event Viewer and Linux syslog. Know how to query logs for suspicious activity.

- [ ] **macOS Endpoint Security:** Know that **XProtect** (built-in malware detection), **MRT (Malware Removal Tool)**, **Notarization** (Apple's pre-distribution scanning), and **MDM (Mobile Device Management)** profiles are key enterprise controls.

- [ ] **macOS for Pentesters:** Understand that **Objective-See tools (KnockKnock, BlockBlock, LuLu, OverSight)** are the open-source equivalent of EDR for macOS, and that **osascript, Automator, LaunchAgents/LaunchDaemons** are macOS persistence mechanisms.

---

---

## Module 04: Networking Fundamentals
[[Module-04_Networking-Fundamentals|📁]]

> [!NOTE]
> **📚 Recommended Books for This Module**
> - 🔴 `Data Communications and Networking with TCPIP Protocol Suite - Behrouz A. Forouzan (2022)` — The definitive networking reference; read per-chapter as needed (TCP, DNS, subnetting)
> - 🟡 `Wireshark Cheat Sheet` — Keep open during all packet analysis labs
> - 🟢 `Computer Networking Principles, Protocols, and Practice` — Lighter alternative for readable second opinions

> [!TIP]
> ⏱️ **Module 04 Total Time Budget: 2.5–4 weeks** — This is the biggest conceptual module in Stage 1.
> L1 Physical: 3–4 days | L2 Data Link: 4–5 days | L3 Network: 5–6 days | L4 Transport: 3–4 days | L5–7 Application: 3–4 days | Labs + PCAP: 3–5 days.
> Do NOT compress this module. Every layer has protocols that appear as attack surfaces in Stage 2 onward. Run Wireshark captures in parallel with each layer — don’t save packet capture work for the end.
> ⚠️ **Floor warning:** The 2.5-week floor assumes prior networking exposure. If starting from scratch (no subnetting, no TCP/IP, no Wireshark), plan for 3.5–4 weeks. The PCAP lab estimate (3–5 days) is accurate only if Wireshark has been run in parallel with each layer — if saved for the end, add 1 extra week.

### Layer 1: Physical (The Hardware Surface) — 🧠 Conceptual
[[Topic-1_Layer-1-Physical|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 3–4 days** — Transmission media (UTP/STP/fiber, attenuation, crosstalk), wireless standards (NFC/Bluetooth/WiFi/cellular), hardware components (NICs, MAC addresses, promiscuous mode, transceivers), network topologies (star/ring/mesh), and architecture designs (2-tier, 3-tier, spine-leaf). Physical layer attacks (cable tapping, signal jamming, rogue APs). Deliverable: draw a 3-tier network topology diagram with labeled L1 components.

**Transmission Media & Cabling:**

- [ ] **Copper Cables:** Master **UTP, STP, and Coaxial** cables; understand **crosstalk**, **attenuation**, and **impedance**.

- [ ] **Fiber Optics:** Learn **Single-Mode (SMF)** vs. **Multi-Mode (MMF)**; understand **signal decay** and **dispersion**.

- [ ] **Wireless Transmission:** Master **RF propagation**, **antenna types**, **dBm measurements**, and **signal strength (RSSI)**.

- [ ] **Cable Standards:** Know **Cat5e, Cat6, Cat6A, Cat7** specifications and maximum distances.

**Network Topologies & Layout:**

- [ ] **Star Topology:** Central switch/hub; understand single point of failure and ease of management.

- [ ] **Ring Topology:** Sequential device connections; understand token-passing mechanisms (Token Ring).

- [ ] **Mesh Topology:** Full or partial redundancy; understand high availability and bandwidth costs.

- [ ] **Bus Topology:** Shared medium (legacy); understand collision domains and termination requirements.

- [ ] **Hybrid Topologies:** Understand modern mixed approaches combining multiple topology types.

**Wireless Standards & Frequencies:**

- [ ] **NFC (Near Field Communication):** 13.56 MHz, short range; understand **Type 1, 2, 3, 4 tags**.

- [ ] **Bluetooth:** 2.4 GHz ISM band; master **BLE (1 Mbps), Classic (3 Mbps), and Bluetooth 5.x speeds**.

- [ ] **WiFi (802.11):** Master **802.11a/b/g/n/ac/ax/be**; understand channel widths (20/40/80/160 MHz).

- [ ] **Cellular (4G/5G):** Understand **frequency bands**, **spectrum allocation**, and **base station architecture**.

- [ ] **Infrared (IR):** Understand line-of-sight requirements and usage in IoT/remote controls.

**Hardware Components & Connectors:**

- [ ] **RJ45 Connectors:** Understand **T568A/T568B wiring standards** and pin assignments.

- [ ] **Network Interface Cards (NICs):** Master **MAC addresses**, **promiscuous mode**, and **driver attacks**.

- [ ] **Repeaters & Hubs:** Understand Layer 1 devices and collision domain expansion.

- [ ] **Transceivers & Converters:** Master **SFP, QSFP, and media converters** for heterogeneous networks.

- [ ] **Power over Ethernet (PoE):** Understand **PoE (802.3af - 15.4W), PoE+ (802.3at - 25.5W), PoE++ (802.3bt - 51-71W)** standards for powering **IP phones, APs, cameras** over Ethernet.

**Network Architecture & Topology Designs:**

- [ ] **Two-Tier (Collapsed Core):** Understand **Access + Distribution/Core** combined design for small-to-medium networks.

- [ ] **Three-Tier (Hierarchical):** Master **Access, Distribution, Core** layers for scalable enterprise networks.

- [ ] **Spine-Leaf Architecture:** Understand modern **data center topology** with **equal-cost paths, low latency, east-west traffic optimization**.

- [ ] **SOHO (Small Office/Home Office):** Know typical **single router/switch** setups with integrated wireless.

- [ ] **On-Premises vs Cloud:** Understand **physical datacenter vs cloud-hosted** infrastructure trade-offs.

- [ ] **WAN Architecture:** Master **hub-and-spoke, partial mesh, full mesh** WAN designs.

**Physical Layer Security & Attacks:**

- [ ] **Cable Interception:** Understand **fiber tapping**, **copper snooping**, and physical plant security.

- [ ] **Signal Jamming:** Learn frequency jamming techniques for wireless networks.

- [ ] **Rogue Access Points:** Understand **evil twin attacks** and hardware spoofing.

- [ ] **Physical Tampering:** Master detection of splitters, taps, and modifications.

---

### Layer 2: Data Link (The Local Target) — 🧠 Conceptual
[[Topic-2_Layer-2-Data-Link|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 4–5 days** — MAC addressing (unicast/multicast/broadcast, frame structure, MTU), ARP (cache mechanics, DAI defense), VLAN tagging (802.1Q, VLAN hopping, double-tagging), switch architecture (CAM tables, MAC flooding, STP/BPDU), L2 security features (port security, DHCP snooping, DAI, IP Source Guard), and Rapid PVST+ (port states, PortFast, BPDU Guard). Deliverable: configure VLANs with inter-VLAN routing in your lab and capture an ARP exchange in Wireshark.

**MAC Addressing & Frame Structure:**

- [ ] **MAC Address Format:** Understand **OUI (Organizationally Unique Identifier)** and manufacturer identification.

- [ ] **Unicast vs. Multicast:** Master **FF:FF:FF:FF:FF:FF** (broadcast) and multicast MAC ranges.

- [ ] **Frame Structure:** Understand **Ethernet frames**, **VLAN tags (802.1Q)**, and **frame size (MTU)** constraints.

- [ ] **MTU & IP Fragmentation:** Standard Ethernet MTU = **1500 bytes**. Packets exceeding the path MTU are fragmented by routers unless the **DF (Don't Fragment) bit** is set. Destination reassembles using Fragment Offset and MF bit. PMTUD uses ICMP Type 3 Code 4 — breaks when ICMP is blocked. *Security angle: overlapping fragments evade older IDS/NIDS; Tiny Fragment Attack hides TCP ports from stateless filters; Nmap `-f` for firewall evasion.*

- [ ] **MAC Address Spoofing:** Learn tools like **macchanger** and implications for network security.

**ARP Protocol & Attacks:**

- [ ] **ARP Cache Mechanics:** Understand how **ARP tables** map IP addresses to MAC addresses and why ARP is inherently trust-based.

- [ ] **ARP Defense:** Understand **static ARP entries**, **ARP inspection (DAI)**, and detection mechanisms.

> **📌 Cross-Reference:** Hands-on ARP spoofing, poisoning, and MITM via ARP are taught in **Module 23: Sniffing & Spoofing** (Stage 4).

**VLAN & Virtual Networks:**

- [ ] **VLAN Tagging (802.1Q):** Master the 12-bit VLAN ID and priority bits.

- [ ] **VLAN Hopping:** Execute **double-tagging attacks** via trunk misconfigurations.

- [ ] **VLAN Segmentation:** Design and bypass network segmentation strategies.

- [ ] **Management VLANs:** Understand dangers of misconfigured management interfaces.

- [ ] **Private VLANs:** Learn secondary VLAN restrictions and bypass techniques.

**Switch Architecture & Attacks:**

- [ ] **CAM Tables:** Understand **Content Addressable Memory** and port learning mechanisms.

- [ ] **CAM Table Flooding:** Learn to force a switch into "hub mode" and flood traffic.

- [ ] **MAC Flooding Tools:** Master **macof** and similar attack tools.

- [ ] **Port Security:** Understand **sticky MAC**, **MAC aging**, and bypass vectors.

- [ ] **Spanning Tree Protocol (STP):** Understand BPDU manipulation and loop prevention bypass.

**Layer 2 Security Features:**

- [ ] **Port Security:** Configure **maximum MAC addresses, violation modes (protect/restrict/shutdown)**, and **sticky MAC learning**.

- [ ] **DHCP Snooping:** Enable **DHCP snooping** to build a trusted **IP-MAC binding table** and block rogue DHCP servers.

- [ ] **Dynamic ARP Inspection (DAI):** Configure **DAI** to validate **ARP packets** against the DHCP snooping database; prevent ARP spoofing.

- [ ] **IP Source Guard:** Understand **IPSG** to prevent **IP spoofing** by filtering traffic based on DHCP snooping bindings.

**Rapid PVST+ Spanning Tree Protocol:**

- [ ] **Root Bridge Election:** Understand **primary/secondary root bridge** configuration using **priority values (0-61440 in 4096 increments)**.

- [ ] **Port States:** Master **Discarding, Learning, Forwarding** states in Rapid PVST+.

- [ ] **Port Roles:** Understand **Root Port, Designated Port, Alternate Port, Backup Port**.

- [ ] **PortFast:** Configure **PortFast** on access ports to bypass **listening/learning** states; skip on trunk ports.

- [ ] **BPDU Guard:** Enable **BPDU Guard** to shutdown ports receiving **BPDUs** (protects against rogue switches).

- [ ] **BPDU Filter:** Understand **BPDU Filter** to suppress **BPDU transmission/reception** on ports.

- [ ] **Root Guard:** Configure **Root Guard** to prevent **unauthorized root bridge** takeover.

- [ ] **Loop Guard:** Enable **Loop Guard** to prevent **alternate/root ports** from becoming designated due to **unidirectional link failure**.

**Network Scope & Physical Reach:**

- [ ] **PAN (Personal Area Network):** Bluetooth/NFC range (meters); personal device networks.

- [ ] **LAN (Local Area Network):** Ethernet/WiFi; typically single building or campus.

- [ ] **WLAN (Wireless LAN):** 802.11 networks; understand coverage, roaming, and handoff.

- [ ] **MAN (Metropolitan Area Network):** City-level coverage; typically WiMAX or leased lines.

- [ ] **WAN (Wide Area Network):** Global reach via ISP connections, VPNs, and dedicated circuits.

**Layer 2 Protocols & Analysis:**

- [ ] **Spanning Tree Protocol (STP):** Understand topology changes and BPDU manipulation.

- [ ] **Link Aggregation (802.3ad):** Master **EtherChannel** and multi-link trunking.

- [ ] **LLDP (Link Layer Discovery Protocol):** Learn device discovery and topology mapping.

- [ ] **Packet Capture & Analysis:** Master **Wireshark** for Layer 2 frame analysis.

**Cisco Discovery Protocols:**

- [ ] **CDP (Cisco Discovery Protocol):** Configure and verify **CDP** for discovering **directly connected Cisco devices**; understand security risks.

- [ ] **LLDP (Link Layer Discovery Protocol):** Configure **LLDP** as vendor-neutral alternative to CDP; understand **LLDP-MED** for VoIP.

- [ ] **CDP/LLDP Security:** Understand **information disclosure** risks and when to **disable on edge ports**.

**EtherChannel & Link Aggregation:** _(Optional — Network Engineering Depth)_

> ⚠️ _EtherChannel/LACP is a network engineering topic. Security practitioners should know link aggregation exists but detailed configuration of PAgP/LACP modes is not a security prerequisite._

- [ ] **LACP (802.3ad):** Configure **Link Aggregation Control Protocol** with **active/passive** modes for dynamic bundling.

- [ ] **PAgP (Port Aggregation Protocol):** Understand Cisco proprietary **PAgP** with **desirable/auto** modes.

- [ ] **EtherChannel Load Balancing:** Configure **src-mac, dst-mac, src-dst-ip, src-dst-port** load distribution algorithms.

- [ ] **Layer 2 vs Layer 3 EtherChannel:** Understand **L2 EtherChannel (switch ports)** vs **L3 EtherChannel (routed ports)**.

**Cisco Wireless Architecture:** _(Optional — Network Engineering Depth)_

> ⚠️ _Cisco-specific wireless architecture (WLC, CAPWAP, FlexConnect) is relevant for enterprise network roles. Security practitioners should understand that centralized wireless management exists, but Cisco-specific deployment models are not a security prerequisite. Wireless security attacks are covered in Shelf 01._

- [ ] **Autonomous AP Mode:** Understand **standalone APs** with individual management (legacy).

- [ ] **Lightweight AP (LAP) Mode:** Master **CAPWAP tunneling** to **Wireless LAN Controller (WLC)** for centralized management.

- [ ] **FlexConnect (H-REAP):** Understand **hybrid mode** allowing **local switching** at branch sites with **central authentication**.

- [ ] **WLC Deployment:** Know **centralized, distributed, cloud-based** WLC architectures.

- [ ] **WLAN Physical Infrastructure:** Understand **AP connections (access/trunk ports), WLC uplinks, LAG (Link Aggregation)** for redundancy.

---

### Layer 3: Network (The Routing Logic) — 🧠 Conceptual
[[Topic-3_Layer-3-Network|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 5–6 days** — This is the most important networking layer for security. Day 1–2: IPv4/IPv6 addressing, CIDR subnetting (calculate host ranges mentally for /24, /25, /26, /30), private/public space. Day 3: Routing (static, default route, longest-prefix match, OSPF basics). Day 4: BGP awareness (hijacking, RPKI), NAT/PAT mechanics. Day 5: ICMP (ping, traceroute, redirect, tunneling). Day 6: Gateway security (ICMP redirects, gateway impersonation, firewall positioning). Deliverable: subnet a /20 into 4 usable /22 subnets without a calculator and configure static routes between 3 subnets in your lab.

**IP Addressing & Subnetting:**

- [ ] **IPv4 Addressing:** Master **dotted-decimal notation** and **binary conversion** for IP blocks.

- [ ] **Public vs. Private Space:** Know **10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16** and reserved ranges.

- [ ] **Subnet Masks:** Calculate **CIDR notation** (/8, /16, /24, /25, /26, /30, /31, /32).

- [ ] **Wildcard Masks:** Understand inverse notation for **ACL and routing** configurations.

- [ ] **Host Boundaries:** Calculate first host, last host, and broadcast address in any subnet.

- [ ] **IPv6 Addressing:** Master **IPv6 compression**, **link-local**, **ULA**, and **multicast** addressing.

- [ ] **IPv6 Shorthand:** Understand **::1, ::/128, fe80::/10** and common IPv6 patterns.

**Routing & Path Selection:**

- [ ] **Routing Tables:** Understand **route entries**, **metric**, and **next-hop** selection.

- [ ] **Static Routing:** Configure and exploit hardcoded route entries.

- [ ] **Default Route (0.0.0.0/0):** Understand the catch-all and its role in exfiltration.

- [ ] **Route Summarization:** Aggregate multiple subnets into single routing entries.

- [ ] **Longest Prefix Match:** Understand how routers select the most specific route.

**Dynamic Routing Protocols:**

- [ ] **OSPF (Open Shortest Path First):** Master **Areas, LSA, SPF algorithm**, and DR/BDR election.

- [ ] **OSPFv2 Configuration:** Configure **single-area OSPF**, understand **neighbor adjacencies, point-to-point vs broadcast networks**.

- [ ] **OSPF DR/BDR Election:** Understand **Designated Router/Backup DR** election on **broadcast/NBMA networks** based on **priority and Router ID**.

- [ ] **OSPF Router ID:** Configure and verify **Router ID** selection (manual > loopback > highest IP).

- [ ] **BGP (Border Gateway Protocol):** Understand **AS numbers, path vectors, and route redistribution**.

> [!NOTE]
> **BGP Security Sidebar:** BGP is the routing protocol of the internet — every ISP, cloud provider, and large enterprise peers via BGP. Unlike internal routing protocols, BGP has no built-in authentication or route validation. Key security concepts:
> - **BGP Hijacking:** An AS announces prefixes it does not own, attracting traffic that should route elsewhere. Historical examples: Pakistan Telecom (2008, YouTube blackhole), BGP hijacks targeting cryptocurrency exchanges (2018). State-level actors use BGP hijacking for traffic interception.
> - **Route Leaks:** An AS accidentally re-advertises routes it should not, causing traffic rerouting. Leaks differ from hijacks in intent but have the same network impact.
> - **RPKI (Resource Public Key Infrastructure):** The primary mitigation. Certificate authority binds IP prefixes to AS numbers via **Route Origin Authorizations (ROAs)**. BGP routers can validate ROAs and drop **RPKI-invalid** routes. Cloudflare, ARIN, and most large ISPs have adopted RPKI. Cloud providers deploying BGP peering are expected to understand RPKI. Check status: `https://stats.labs.apnic.net/rpki`.
> - **Monitoring:** BGPStream (`bgpstream.caida.org`) and Cloudflare Radar provide real-time BGP anomaly detection. Security engineers at cloud-adjacent companies use these to detect supply-chain routing attacks against their infrastructure.
> - **AS Path Manipulation:** Understanding AS path prepending, MED, and local preference is prerequisite for reasoning about which routes my organisation's traffic will take — relevant when assessing traffic interception risk for specific adversary threat models.

- [ ] **EIGRP (Enhanced Interior Gateway Routing Protocol):** Master Cisco proprietary **DUAL algorithm** and metrics.

- [ ] **RIP (Routing Information Protocol):** Understand legacy distance-vector protocol and 15-hop limit.

- [ ] **Routing Protocol Vulnerabilities:** Learn **route injection, spoofing, and redistribution attacks**.

**First Hop Redundancy Protocols (FHRP):** _(Optional — Network Engineering Depth)_

> ⚠️ _FHRP (HSRP/VRRP/GLBP) is relevant for network infrastructure roles. Security practitioners should know FHRP exists and that it can be attacked (e.g., HSRP/VRRP hijacking), but detailed protocol mechanics are not a security prerequisite._

- [ ] **HSRP (Hot Standby Router Protocol):** Understand Cisco proprietary **virtual IP/MAC**, **active/standby routers**, and **priority/preemption**.

- [ ] **VRRP (Virtual Router Redundancy Protocol):** Learn industry-standard **VRRP** with **master/backup** election.

- [ ] **GLBP (Gateway Load Balancing Protocol):** Understand Cisco **GLBP** for **load sharing** across multiple gateways.

- [ ] **FHRP Purpose:** Know FHRP provides **default gateway redundancy** to prevent **single point of failure** for end hosts.

**NAT & PAT Mechanics:**

- [ ] **Static NAT:** Understand 1:1 IP mapping for incoming connections.

- [ ] **Dynamic NAT:** Learn pool-based translation with overloading.

- [ ] **PAT (Port Address Translation):** Master how thousands of internal hosts share one public IP.

- [ ] **NAT Bypass:** Use **port forwarding, UPnP, and SSDP** to bypass internal restrictions.

- [ ] **NAT Traversal:** Understand **STUN, TURN**, and techniques for P2P across NAT boundaries.

- [ ] **NAT Vulnerabilities:** Learn **ARP spoofing behind NAT** and dual-stack exploitation.

**Gateway & Border Security:**

- [ ] **Default Gateway:** Master the primary exit point for all non-local traffic.

- [ ] **Gateway Discovery:** Use **DHCP analysis** and **traceroute** to identify gateways.

- [ ] **Gateway Vulnerabilities:** Exploit **ICMP redirects** and **gateway impersonation**.

- [ ] **Firewall Positioning:** Understand **edge protection** and **DMZ** designs.

- [ ] **Exit Points:** Identify alternative exfiltration paths (secondary gateways, VPNs, proxies).

**ICMP & Diagnostics:**

- [ ] **Ping (Echo Request/Reply):** Understand ICMP type 8/0 and reachability testing.

- [ ] **Traceroute (TTL Exceeded):** Master hop-by-hop path discovery and **UDP/TCP variants**.

- [ ] **ICMP Redirects:** Learn type 5 redirects used in **MITM attacks**.

- [ ] **ICMP Tunneling:** Master data exfiltration via ICMP payloads.

- [ ] **ICMP Filtering:** Understand **ping blocking** and defensive implications.

---

### Layer 4: Transport (The Reliability Layer) — 🧠 Conceptual
[[Topic-4_Layer-4-Transport|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 3–4 days** — Day 1: TCP header structure (flags, sequence numbers, acknowledgments), 3-way handshake, TCP state machine (LISTEN → SYN_SENT → ESTABLISHED → CLOSE_WAIT). Day 2: UDP protocol, common port memorization (SSH 22, DNS 53, HTTP 80, HTTPS 443, RDP 3389, LDAP 389, Kerberos 88, SMB 445). Day 3: Nmap scan types (-sS, -sT, -sU, -sA, -sF) — run each against your lab. Day 4: TCP/UDP attacks (SYN flood, sequence prediction, RST injection) and transport layer filtering (stateless vs stateful firewalls, IDS evasion). Deliverable: capture a full TCP 3-way handshake in Wireshark and label every flag.

**TCP Protocol Mechanics:**

- [ ] **TCP Header Structure:** Master **source/destination ports, sequence numbers, acknowledgments**.

- [ ] **TCP Flags:** Understand **SYN, ACK, FIN, RST, PSH, URG** and their roles in connection states.

- [ ] **Three-Way Handshake:** Master **SYN, SYN-ACK, ACK** sequence for connection establishment.

- [ ] **TCP State Machine:** Understand **LISTEN, SYN_SENT, SYN_RECEIVED, ESTABLISHED, FIN_WAIT, CLOSE_WAIT, CLOSED**.

- [ ] **Window Scaling:** Master **TCP window size** and **flow control** mechanisms.

- [ ] **TCP Options:** Understand **MSS, SACK, Timestamps, and Window Scaling** negotiation.

**UDP Protocol & Characteristics:**

- [ ] **UDP Header:** Understand lightweight **source port, destination port, length, checksum**.

- [ ] **Connectionless Nature:** Learn stateless operation and lack of delivery guarantees.

- [ ] **UDP Use Cases:** Master applications for **DNS, DHCP, NTP, SNMP, RTP** (real-time media).

- [ ] **UDP Flooding:** Understand **bandwidth attacks** and amplification vectors.

**Port & Service Enumeration:**

- [ ] **Common Ports:** Memorize **SSH (22), RDP (3389), DNS (53), HTTP (80), HTTPS (443)**.

- [ ] **Mail Services:** Master **SMTP (25), POP3 (110), IMAP (143)** and secure variants.

- [ ] **Directory Services:** Understand **LDAP (389), Kerberos (88)** and **Active Directory** implications.

- [ ] **Database Ports:** Know **MySQL (3306), MSSQL (1433), PostgreSQL (5432), Oracle (1521)**.

- [ ] **Application Ports:** Understand **RPC (135), NetBIOS (139,445), VNC (5900)** and exploitation risks.

**Network Scanning & Reconnaissance:**

- [ ] **Nmap TCP Scan:** Master **-sS (SYN), -sT (connect), -sA (ACK)** scan types.

- [ ] **Nmap UDP Scan:** Understand **-sU** and **ICMP unreachable** responses.

- [ ] **FIN, NULL, Xmas Scans:** Learn **stealth techniques** and firewall evasion via flag combinations.

- [ ] **ACK Scan:** Understand mapping of **filtered vs. unfiltered** ports (firewall rules).

- [ ] **Idle/Zombie Scan:** Master source IP spoofing using **idle hosts** as proxy.

- [ ] **Timing Templates:** Understand **-T0 (paranoid) through -T5 (insane)** for evasion vs. speed.

**TCP/UDP Vulnerabilities & Attacks:**

- [ ] **SYN Flood:** Understand **half-open connections** and resource exhaustion.

- [ ] **TCP Sequence Prediction:** Learn **session hijacking** via predicted sequence numbers.

- [ ] **RST Injection:** Master connection termination attacks.

- [ ] **ACK Flooding:** Understand **bandwidth amplification** and detection evasion.

- [ ] **Port Knocking:** Learn **knock-based firewall bypass** sequences.

- [ ] **Source Port Spoofing:** Understand **DNS amplification** and **NTP reflection** attacks.

**Transport Layer Filtering:**

- [ ] **Stateless Firewalls:** Understand **ACL-based blocking** and bypass via fragmentation.

- [ ] **Stateful Firewalls:** Learn **connection state tracking** and evasion techniques.

- [ ] **IDS/IPS Evasion:** Master **packet fragmentation, timing delays, and payload obfuscation**.

---

### Layers 5-7: Application & Session (The Payload) — 🧠 Conceptual
[[Topic-5_Layers-5-to-7-Application|📁]]

> [!NOTE]
> ⏱️ **Time Bracket: 3–4 days** — Day 1: DNS (record types, query process, caching, poisoning, amplification, exfiltration, DNSSEC, tools: dig/nslookup/host) + DHCP (DORA sequence, starvation, rogue server). Day 2: NTP/SNMP/Syslog (architecture, vulnerabilities, community strings). Day 3: TLS/HTTPS (handshake, cipher suites, certificate validation, HSTS, SSL stripping, Heartbleed/POODLE awareness) + HTTP (methods, headers, status codes, REST). Day 4: VPN/tunneling protocols (IPsec, WireGuard, OpenVPN, GRE), authentication protocols (Kerberos, RADIUS, TACACS+, NTLM, OAuth). Deliverable: use `openssl s_client -connect example.com:443` and annotate the full TLS handshake output.

**DNS Protocol & Exploitation:**

- [ ] **DNS Record Types:** Master **A, AAAA, MX, CNAME, NS, SOA, TXT, SPF, DKIM**.

- [ ] **DNS Query Process:** Understand **recursive vs. iterative** queries and resolver chain.

- [ ] **DNS Caching:** Learn **TTL (Time-To-Live)** and cache timing implications.

- [ ] **DNS Poisoning:** Master **cache poisoning** to redirect traffic to attacker IPs.

- [ ] **DNS Amplification:** Understand **reflection attacks** using open resolvers.

- [ ] **DNS Exfiltration:** Learn data extraction via **DNS queries** (stealth covert channel).

- [ ] **DNSSEC:** Understand digital signing and validation of DNS responses.

- [ ] **DNS Tools:** Master **nslookup, dig, host** for reconnaissance and manipulation.

**DHCP Protocol & Attacks:**

- [ ] **DHCP Lease Cycle:** Understand **DISCOVER, OFFER, REQUEST, ACK** sequence.

- [ ] **DHCP Options:** Master **Option 3 (gateway), Option 6 (DNS), Option 15 (domain)**.

- [ ] **DHCP Starvation:** Learn **DHCP exhaustion** attacks to kill availability.

- [ ] **Rogue DHCP Server:** Understand **DHCP spoofing** to distribute attacker IPs as gateway.

- [ ] **DHCP Snooping:** Learn **DHCP filtering** and detection of rogue servers.

- [ ] **DHCP Relay:** Understand across-subnet DHCP and manipulation vectors.

**IP Services Configuration:**

- [ ] **DHCP Server Configuration:** Configure **Cisco IOS DHCP server** with **pools, exclusions, default-router, dns-server, lease time**.

- [ ] **DHCP Client Configuration:** Configure interfaces as **DHCP clients** using **ip address dhcp**.

- [ ] **DHCP Relay Agent:** Configure **ip helper-address** to relay **DHCP requests** across subnets to remote DHCP server.

- [ ] **DNS Role in Networks:** Understand **DNS resolution process**, **forward/reverse lookups**, and **recursive vs iterative queries**.

- [ ] **DNS Configuration:** Configure **ip name-server** and **ip domain-lookup** for hostname resolution on network devices.

**NTP (Network Time Protocol):**

- [ ] **NTP Purpose:** Understand **time synchronization** importance for **logging, authentication, certificates, troubleshooting**.

- [ ] **NTP Hierarchy:** Master **Stratum levels** (0-15), where **Stratum 0 = atomic clock**, **Stratum 1 = primary**, etc.

- [ ] **NTP Client Configuration:** Configure devices as **NTP clients** using to sync time.

- [ ] **NTP Server Configuration:** Configure router as **NTP server** using **ntp master** for internal time distribution.

- [ ] **NTP Authentication:** Implement **NTP authentication** using **keys** to prevent time manipulation attacks.

**SNMP (Simple Network Management Protocol):**

- [ ] **SNMP Architecture:** Understand **Manager-Agent** model, **MIB (Management Information Base)**, and **OID** hierarchy.

- [ ] **SNMP Versions:** Know **SNMPv1 (insecure), SNMPv2c (community strings), SNMPv3 (authentication & encryption)**.

- [ ] **SNMP Operations:** Master **GET, GET-NEXT, GET-BULK, SET, TRAP, INFORM** message types.

- [ ] **SNMP Community Strings:** Understand **read-only (RO)** and **read-write (RW)** community strings as passwords.

- [ ] **SNMP in Network Operations:** Use SNMP for **monitoring interface status, bandwidth utilization, CPU/memory, configuration backup**.

- [ ] **SNMP Security Risks:** Understand **community string exposure, SNMP enumeration, unauthorized config changes**.

**Syslog (System Logging):**

- [ ] **Syslog Facilities:** Understand **facility codes** (local0-7, kern, user, mail, daemon, auth, etc.) for message categorization.

- [ ] **Syslog Severity Levels:** Master **0-7 severity** (0=Emergency, 1=Alert, 2=Critical, 3=Error, 4=Warning, 5=Notice, 6=Informational, 7=Debug).

- [ ] **Syslog Configuration:** Configure `logging host <ip>`, `logging trap <level>`, and `logging source-interface`.

- [ ] **Syslog vs Local Logging:** Understand **logging buffer, console, monitor** vs **centralized syslog server**.

- [ ] **Syslog for Security:** Use syslog for **incident response, forensics, compliance, anomaly detection**.

**TFTP/FTP File Transfer:**

- [ ] **TFTP (Trivial File Transfer Protocol):** Understand **UDP port 69**, **no authentication**, simple operation.

- [ ] **TFTP Use Cases:** Use for **IOS upgrades, config backup/restore, boot image loading** on Cisco devices.

- [ ] **TFTP Commands:** Master **copy running-config tftp:**, **copy tftp: flash:**, **boot system tftp:**.

- [ ] **FTP (File Transfer Protocol):** Understand **TCP ports 20/21**, **authentication**, **active vs passive mode**.

- [ ] **FTP vs TFTP:** Know **TFTP = simple, no auth, UDP** vs **FTP = complex, authenticated, TCP**.

- [ ] **Secure Alternatives:** Prefer **SCP, SFTP** over **TFTP/FTP** for secure file transfers.

**NAT Configuration:**

- [ ] **Static NAT Configuration:** Configure `ip nat inside source static <local-ip> <global-ip>` for 1:1 mapping.

- [ ] **Dynamic NAT with Pools:** Configure `ip nat pool` and `ip nat inside source list <acl> pool <name>`.

- [ ] **PAT (NAT Overload):** Configure `ip nat inside source list <acl> interface <outside-int> overload`.

- [ ] **NAT Inside/Outside:** Apply **ip nat inside** and **ip nat outside** to appropriate interfaces.

- [ ] **NAT Verification:** Use **show ip nat translations**, **show ip nat statistics** for troubleshooting.

**QoS (Quality of Service) Fundamentals:** _(Optional — Network Engineering Depth)_

> ⚠️ _QoS is primarily relevant for network engineering roles. Security practitioners should understand that QoS exists and can be abused (e.g., traffic prioritization manipulation), but detailed configuration is not a prerequisite for security work._

- [ ] **QoS Purpose:** Understand managing **bandwidth, latency, jitter, packet loss** for critical applications (VoIP, video).

- [ ] **Classification:** Identify and **mark traffic** based on **Layer 2 (CoS), Layer 3 (DSCP/ToS), Layer 4 (ports), Layer 7 (application)**.

- [ ] **Marking:** Apply **DSCP values (0-63)**, **IP Precedence (0-7)**, or **802.1p CoS (0-7)** to packets for priority signaling.

- [ ] **Queuing:** Understand **FIFO, Priority Queuing (PQ), Weighted Fair Queuing (WFQ), Class-Based WFQ (CBWFQ), Low Latency Queuing (LLQ)**.

- [ ] **Congestion Management:** Use queuing to **schedule packet transmission** during congestion based on priority.

- [ ] **Congestion Avoidance:** Implement **Random Early Detection (RED/WRED)** to **drop lower-priority packets** before buffers fill.

- [ ] **Policing:** Enforce **rate limits** by **dropping or remarking** excess traffic immediately.

- [ ] **Shaping:** **Buffer excess traffic** and send later to smooth bursty traffic patterns.

- [ ] **Per-Hop Behavior (PHB):** Understand QoS actions applied at **each network device** along the path.

- [ ] **Trust Boundaries:** Know where to **trust/classify** markings (access layer) vs where to **enforce** (distribution/core).

**Authentication Protocols:**

- [ ] **Kerberos (Port 88):** Master **TGT, TGS, and mutual authentication** with Windows AD.

- [ ] **LDAP (Port 389):** Understand **directory queries** and **credential validation** against AD.

- [ ] **RADIUS (Port 1812):** Learn **shared secret** based remote authentication for dial-up/wireless.

- [ ] **TACACS+ (Port 49):** Understand **Cisco AAA** protocol with better encryption than RADIUS.

- [ ] **NTLM:** Master **challenge-response** authentication and hash passing attacks.

- [ ] **OAuth 2.0:** Understand **authorization code flow, tokens**, and **token theft** risks.

- [ ] **SAML:** Learn **XML-based** federated authentication and **assertion forgery**.

- [ ] **Identity Protection (NHI):** Hunt **service principals, app registrations, API keys, OAuth tokens**; classify **non-human identities** and guard **least privilege/rotation**.

**SSL/TLS & Encryption:**

- [ ] **TLS Handshake:** Master **ClientHello, ServerHello, key exchange, finished messages**.

- [ ] **Certificate Chain:** Understand **root, intermediate, end-entity** certificates and validation.

- [ ] **Cipher Suites:** Master **key exchange (RSA, DH, ECDH), encryption (AES, 3DES), hash (SHA)**.

- [ ] **SSL Stripping:** Learn **downgrade attacks** to force HTTP over HTTPS.

- [ ] **HSTS (HTTP Strict-Transport-Security):** Understand pinning to prevent SSL stripping.

- [ ] **Certificate Pinning:** Learn **public key / certificate pinning** in applications.

- [ ] **TLS Vulnerabilities:** Understand **Heartbleed, POODLE, BEAST, CRIME** and mitigation.

- [ ] **Perfect Forward Secrecy (PFS):** Master **ephemeral key exchange** to limit past compromise.

**HTTP Protocol & Web Attacks:**

- [ ] **HTTP Methods:** Understand **GET, POST, PUT, DELETE, PATCH, OPTIONS, HEAD**.

- [ ] **HTTP Headers:** Master **Host, User-Agent, Authorization, Cookie, X-Forwarded-For**.

- [ ] **Status Codes:** Know **2xx (success), 3xx (redirect), 4xx (client), 5xx (server)**.

- [ ] **Session Cookies:** Understand `HttpOnly`, `Secure`, `SameSite` flags and cookie theft. _(Security attribute security reasoning is in **Module 07 (Web Technology Fundamentals): Cookies, Sessions & Tokens** — the canonical treatment with exploitation context.)_

- [ ] **HTTP/2 & HTTP/3:** Master **multiplexing, server push**, and new vulnerability surfaces.

- [ ] **REST APIs:** Understand **resource endpoints, authentication, rate limiting** bypass.

- [ ] **CORS (Cross-Origin Resource Sharing):** Master **preflight requests (OPTIONS), Access-Control-Allow-Origin headers, credentialed requests**, and how **CORS misconfigurations** enable **cross-origin data theft** from APIs and AI model endpoints.

- [ ] **WebSockets:** Understand **WebSocket handshake (HTTP Upgrade), persistent bidirectional channels**, and security implications — **cross-site WebSocket hijacking, origin validation bypass**, and use in **real-time AI streaming interfaces**.

**Session & Application Layer Attacks:**

- [ ] **Session Hijacking:** Steal cookies via **network sniffing, XSS, malware**.

- [ ] **Session Fixation:** Force victim into attacker-known session ID.

- [ ] **CSRF (Cross-Site Request Forgery):** Exploit **state-changing actions** without user knowledge.

- [ ] **SSRF (Server-Side Request Forgery):** Abuse **server trust** to access internal resources.

- [ ] **XXE (XML External Entity):** Parse **malicious XML** to read files or launch DOS.

- [ ] **Injection Attacks:** Understand **SQL, command, LDAP** injection for backend compromise.

- [ ] **Deserialization:** Learn **unsafe object unmarshaling** leading to RCE.

**VPN & Tunneling Protocols:**

- [ ] **IPSec (Layer 3):** Master **AH, ESP**, tunnel vs. transport modes, and key exchange.

- [ ] **GRE (Generic Routing Encapsulation):** Understand **stateless tunneling** and encapsulation.

- [ ] **OpenVPN (Layer 3/4):** Learn **SSL/TLS-based** VPN with UDP/TCP.

- [ ] **WireGuard:** Understand **lightweight, kernel-space** modern VPN protocol.

- [ ] **VPN Bypass:** Learn **DNS leaks, IPv6 leaks**, and split-tunneling exploitation.

**Network Device Management Access:**

- [ ] **Console Access:** Connect via **console cable (RJ45/USB)** using **9600 baud, 8N1** for out-of-band management.

- [ ] **Telnet (Port 23):** Understand **unencrypted** remote CLI access; avoid in production.

- [ ] **SSH (Port 22):** Configure **SSH version 2** for **encrypted** remote management; generate **RSA keys**, set **domain name**.

- [ ] **HTTP/HTTPS Management:** Access **web GUI** via **HTTP (80)** or **HTTPS (443)**; understand certificate warnings.

- [ ] **TACACS+ (Port 49):** Implement **centralized AAA** for **granular command authorization** and **full packet encryption**.

- [ ] **RADIUS (Port 1812/1813):** Use for **network access authentication** (802.1X, VPN, wireless); encrypts only password.

- [ ] **Cloud-Managed Networking:** Understand **Cisco Meraki, Cisco DNA Center** for **centralized cloud management** of distributed devices.

- [ ] **Local Password Security:** Configure **enable secret** (MD5), **username/password** (encrypted with **service password-encryption**).

- [ ] **Privilege Levels:** Understand **privilege levels 0-15** and **exec-timeout** for security.

**Wireless LAN GUI Configuration:**

- [ ] **WLAN Creation:** Create **SSID/WLAN** profiles via **WLC GUI** or standalone AP interface.

- [ ] **WLAN Security Settings:** Configure **WPA2-Personal (PSK)**, **WPA2-Enterprise (802.1X/RADIUS)**, **WPA3** authentication.

- [ ] **Pre-Shared Key (PSK):** Set **WPA2-PSK passphrase** (8-63 characters) for personal/small office WLANs.

- [ ] **QoS Profiles for WLAN:** Apply **QoS profiles** (Platinum, Gold, Silver, Bronze) to prioritize **voice, video, best-effort, background**.

- [ ] **Advanced WLAN Settings:** Configure **broadcast SSID, radio policies (802.11a/b/g/n/ac), client limits, session timeout**.

- [ ] **VLAN Assignment:** Map **WLAN to VLAN** for segmentation; configure **interface groups**.

- [ ] **FlexConnect Local Switching:** Enable for **local data switching** at branch APs with **central authentication**.

**Network Monitoring & Analysis:**

- [ ] **Packet Capture (tcpdump/Wireshark):** Master **filter syntax** and protocol dissection.

- [ ] **NetFlow/sFlow:** Understand **flow-based monitoring** for traffic patterns without full capture.

- [ ] **Proxy Servers:** Master **transparent, forward** proxies and **man-in-the-middle** positioning.

- [ ] **IDS/IPS Systems:** Understand **signature-based detection** and evasion techniques.

- [ ] **SIEM Concepts:** Learn **log aggregation, correlation**, and **alert tuning**.

---

### Lab Progression & Professional Development (2026 Red Team Focus)

> [!TIP]
> **Goal:** Move from local simulation to cloud-native networks using a "hack to root" mindset.

**Level 1: Foundations (Simulation)** — Tools: **Cisco Packet Tracer, IP Calculator**

- [ ] Simple Connectivity: Two PCs + switch; verify **ping/basic reachability**.

- [ ] The "Phonebook": Stand up **local DNS**; resolve custom hostnames.

- [ ] Automatic Addressing: Configure **DHCP** to hand out IPs to multiple hosts.

- [ ] Subnetting Drills: Design **/24, /25, /26** subnets without online aids.

- [ ] VLAN Creation: Segment by department (e.g., HR, Sales) with **VLANs**.

**Level 2: Tactical (Emulation & Packets)** — Tools: **GNS3, Wireshark, Nmap**

- [ ] Packet Analysis: Capture **TCP 3-way handshake + HTTP** in Wireshark.

- [ ] Routing: Build **static routes**, then **OSPF** for auto path discovery.

- [ ] Filtering: Apply **ACLs** to permit/deny specific traffic.

- [ ] NAT: Enable **source NAT** to exit a lab via one public IP.

- [ ] Inter-VLAN Routing: Use **router-on-a-stick** for isolated VLAN comms.

**Level 3: Linux Muscle Memory**

- [ ] Discovery: Use **ip a, ss -tulpn, arp -a** to map interfaces/listeners/peers.

- [ ] Connectivity & Routing: Troubleshoot with **traceroute, nslookup, dig**.

- [ ] Remote Management: Practice **ssh user@host** and **scp** file moves.

- [ ] Firewall Basics: Block ports with **iptables/ufw**.

**Level 4: Red Team Edge (Kali/Battle Tests)** — Tools: **Kali, Bettercap, Metasploit**

- [ ] Recon: Run **Nmap stealth scans (SYN) + version detection** on lab targets.

- [ ] MITM: Perform **ARP spoof** with **Bettercap/Ettercap** in a controlled lab.

- [ ] Protocol Exploitation: Enumerate/exploit **SMB/FTP/SSH** via **Metasploit** modules.

- [ ] VPN & Tunneling: Stand up **OpenVPN/IPsec**; practice **SSH tunnels** to bypass local firewalls.

**Level 5: Cloud Networking (2026 Standard)** — Tools: **AWS/Azure Free Tier, Terraform**

- [ ] VPC Design: Build **public + private subnets** in **AWS or Azure**.

- [ ] IaC: Use **Terraform** to deploy web server + security group/NACL.

- [ ] Cloud Security: Configure **SGs/NACLs**, then adjust rules to test bypass paths.

- [ ] Scaling: Add a **load balancer** and spread traffic across multiple instances.

---

### Automation & Programmability

> [!TIP]
> **Goal:** Understand how automation transforms network operations and software-defined architectures.

**Automation Impact on Network Management:**

- [ ] **Why Automation:** Understand benefits of **consistency, speed, scale, reduced human error, version control** in network operations.

- [ ] **Traditional vs Modern:** Compare **manual CLI configuration** vs **API-driven automation, Infrastructure as Code (IaC)**.

- [ ] **Use Cases:** Master **bulk configuration, compliance auditing, automated backup/restore, zero-touch provisioning (ZTP)**.

- [ ] **DevOps for NetOps:** Understand **CI/CD pipelines, Git version control, testing** applied to network configs.

**Controller-Based & Software-Defined Networking:**

- [ ] **Traditional Networks:** Understand **distributed control plane** where each device makes forwarding decisions independently.

- [ ] **Controller-Based Networks:** Master **centralized control plane** with **Cisco DNA Center, SD-WAN, Meraki Dashboard**.

- [ ] **Software-Defined Architecture Components:**
  - [ ] **Control Plane:** Centralized **routing decisions, policy management** (moved to controller).
  - [ ] **Data Plane:** Distributed **packet forwarding** (remains on network devices).
  - [ ] **Separation Benefits:** Understand **policy abstraction, simplified management, rapid deployment**.

- [ ] **Underlay Network:** Physical infrastructure providing **IP connectivity** between devices.

- [ ] **Overlay Network:** Logical **tunnels (VXLAN, GRE, IPsec)** built over underlay for **segmentation and abstraction**.

- [ ] **Fabric Architecture:** Understand **SD-Access fabric** with **control, data, policy** planes unified.

**Northbound vs Southbound APIs:**

- [ ] **Southbound APIs:** Controller-to-device communication using **OpenFlow, NETCONF, RESTCONF, SNMP** to **program forwarding behavior**.

- [ ] **Northbound APIs:** Application-to-controller communication using **REST APIs** for **orchestration, management apps, custom automation**.

- [ ] **API Direction:** Remember **Southbound = down to devices**, **Northbound = up to applications**.

**AI & Machine Learning in Network Operations:**

- [ ] **Predictive AI:** Understand ML for **capacity planning, failure prediction, anomaly detection, traffic forecasting**.

- [ ] **Generative AI:** Use AI for **network design suggestions, configuration generation, natural language troubleshooting**.

- [ ] **AI-Driven Insights:** Leverage **Cisco DNA Assurance, ThousandEyes** for **proactive issue detection, root cause analysis**.

- [ ] **ML Use Cases:** Master **security threat detection, user experience monitoring, wireless optimization**.

**REST APIs & Data Encoding:**

- [ ] **REST (Representational State Transfer):** Understand stateless **client-server** architecture over **HTTP/HTTPS**.

- [ ] **HTTP Verbs/CRUD:** Master mapping:
  - [ ] **GET = Read** (retrieve resource)
  - [ ] **POST = Create** (add new resource)
  - [ ] **PUT/PATCH = Update** (modify existing resource)
  - [ ] **DELETE = Delete** (remove resource)

- [ ] **RESTful API Authentication:** Understand **Basic Auth, Token-based (Bearer), OAuth 2.0, API Keys**.

- [ ] **Response Codes:** Know **200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 404 Not Found, 500 Server Error**.

- [ ] **JSON Data Encoding:** Understand **JSON structure** (objects, arrays, key-value pairs) as primary REST API data format.

- [ ] **JSON Components:** Recognize **{} = object, [] = array, "key": "value"** pairs, data types (string, number, boolean, null).

- [ ] **JSON vs XML:** Understand **JSON** is more lightweight and preferred for modern APIs.

**Configuration Management Tools:**

- [ ] **Ansible Capabilities:** Understand **agentless, YAML playbooks, SSH-based** automation for **network device configuration**.

- [ ] **Ansible Modules:** Recognize `ios_command`, `ios_config`, `nxos_*`, `eos_*` modules for vendor-specific automation.

- [ ] **Terraform Capabilities:** Understand **Infrastructure as Code (IaC)** with **declarative HCL syntax, state management**.

- [ ] **Terraform Providers:** Recognize **Cisco ACI, NSX, AWS VPC, Azure VNET** providers for network infrastructure.

- [ ] **Idempotency:** Understand both tools ensure **desired state** without duplicate changes on re-run.

- [ ] **Version Control Integration:** Know both integrate with **Git** for **configuration versioning and rollback**.

**Python for Network Automation (Foundation):**

- [ ] **Python Libraries:** Recognize **Netmiko, NAPALM, Paramiko** for SSH-based device management.

- [ ] **API Libraries:** Understand **requests library** for REST API interactions.

- [ ] **Data Parsing:** Use **json module** to parse API responses and **jinja2** for config templating.

- [ ] **Scripting Use Cases:** Automate **config backups, bulk changes, compliance checks, inventory collection**.

---

### PCAP Analysis — Systematic Methodology

> [!IMPORTANT]
> **Why This Exists Here:** PCAP analysis is referenced as a prerequisite or required skill in Stage 2/4 (Sniffing/Spoofing), Stage 3 (traffic analysis), and Shelf 01/04 (Wireless/DFIR) — but is never taught as a standalone systematic skill anywhere. This stage fills that gap. After completing this stage, I will be able to approach any PCAP file with a structured methodology rather than random scrolling.

_Purpose: Develop a repeatable, professional workflow for capturing, filtering, dissecting, and documenting network evidence from PCAP files. This is one of the most high-leverage skills in both offensive (recon, credential capture, MITM validation) and defensive (incident response, network forensics) security._

**Wireshark,tcpdump,Tshark Fundamentals:**

- [ ] **Display Filter Syntax (BPF vs Wireshark):** Understand that Wireshark uses its own display filter language separate from BPF (Berkeley Packet Filter) capture filters. Key display filters:
  - `ip.addr == 192.168.1.1` — filter by IP
  - `tcp.port == 443` — filter by port
  - `http.request.method == "POST"` — filter by HTTP method
  - `dns.qry.name contains "evil"` — substring match in DNS query
  - `!(arp or dns or icmp)` — exclude noisy broadcast traffic
  - `tcp.flags.syn == 1 && tcp.flags.ack == 0` — show only SYN packets (new connections)
  - `frame.time_delta > 3` — show frames with >3 second gap (detect timeouts/retransmits)
  - `tls.handshake.type == 1` — show TLS ClientHello
  - `smb2 || ntlmssp` — catch SMB/NTLM traffic
  - `http.authheader || ftp.request.command == "PASS"` — catch cleartext credentials

- [ ] **Capture Filters (tcpdump):** Use BPF syntax at capture time to reduce file size:
  - `tcpdump -i eth0 -w capture.pcap` — capture all traffic
  - `tcpdump -i eth0 port 80 or port 443 -w web.pcap` — web traffic only
  - `tcpdump -i eth0 host 192.168.1.100 -w target.pcap` — single host
  - `tcpdump -i eth0 not arp -w noarp.pcap` — exclude ARP noise

- [ ] **Tshark (Command-Line Wireshark):** Use `tshark` for scripting and automation:
  - `tshark -r file.pcap -T fields -e ip.src -e ip.dst -e tcp.dstport` — extract fields as CSV
  - `tshark -r file.pcap -Y "http.request.method==POST" -T fields -e http.file_data` — extract POST bodies
  - `tshark -r file.pcap -z conv,tcp` — conversation statistics (who talked to whom)
  - `tshark -r file.pcap -z io,phs` — protocol hierarchy statistics

**Protocol Dissection:**

- [ ] **TCP State Machine Analysis:** Understand every TCP flag combination and what it means in a capture:
  - `SYN` — connection initiation
  - `SYN-ACK` — server accepting connection
  - `ACK` — acknowledgment
  - `FIN` — graceful termination
  - `RST` — abrupt rejection or termination
  - `PSH` — push data immediately to application layer
  - Know that a port is **open** if SYN receives SYN-ACK; **closed** if SYN receives RST; **filtered** if SYN gets no response (dropped by firewall)

- [ ] **HTTP Analysis:** Use `File → Export Objects → HTTP` in Wireshark to extract transferred files. Inspect request/response headers. Look for: cleartext passwords in POST bodies, session cookies in Cookie/Set-Cookie headers, redirect chains, and 401/403 responses indicating authorization gates.

- [ ] **DNS Analysis:** Follow DNS queries end-to-end — request to response. Identify: non-standard DNS servers (potential DNS hijack), high-volume DNS queries (potential data exfiltration via DNS), NX-domain responses (C2 DGA detection), and unusual record types (TXT records used for exfil).

- [ ] **TLS/HTTPS Analysis:** A TLS-encrypted session cannot be decrypted without keys — but the handshake is visible. From the handshake, extract:
  - **SNI (Server Name Indication)** — hostname the client is connecting to (visible in ClientHello even for HTTPS)
  - **Certificate Subject/SAN** — who the server claims to be
  - **Cipher suite negotiated** — check for weak ciphers (RC4, DES, TLS 1.0/1.1)
  - **JA3 fingerprint** — client TLS fingerprint for client identification
  - **JA3S fingerprint** — server TLS fingerprint for server/malware identification
  - Filter: `tls.handshake.type == 1` for all ClientHellos; `ssl.handshake.certificate` for certificate chain

- [ ] **SMB/NTLM Analysis:** `smb2.cmd == 0x0003` (SMB Tree Connect), `ntlmssp` (NTLM auth), `smb2.filename` (files accessed). Capture and extract NetNTLMv2 challenge-response for offline cracking using `smb2` filter and `Responder`.

- [ ] **ARP Analysis:** `arp.opcode == 2` (ARP replies) — look for multiple replies to the same request (ARP spoofing indicator), gratuitous ARP (IP claiming), or ARP requests for gateway from unexpected sources.

**PCAP Workflow for Security Analysis:**

- [ ] **Step 1 — Protocol Hierarchy Statistics:** First view is always `Statistics → Protocol Hierarchy` — understand what protocols are present and in what proportion. Unexpected protocols (IRC, BitTorrent, non-standard ports) are the first anomaly signal.

- [ ] **Step 2 — Conversation Map:** `Statistics → Conversations` (TCP tab) — identify the top talkers and most active connections by byte volume and duration. Beaconing C2 traffic will often appear as many small connections at regular intervals.

- [ ] **Step 3 — Export Credentials:** For cleartext protocols (HTTP POST with `password`, FTP PASS, SMTP AUTH, LDAP bind), use `tshark` field extraction or Wireshark's search to pull credential material.

- [ ] **Step 4 — File Extraction:** `File → Export Objects` — extract HTTP/FTP/SMB objects (executables, scripts, documents) transferred in the capture for further analysis.

- [ ] **Step 5 — Timeline Reconstruction:** Sort by time; identify the first connection, first DNS query, first executable download, first outbound beacon. Build a timeline connecting cause and effect.

- [ ] **Step 6 — IOC Documentation:** For every anomaly found, document: timestamp, source IP:port, destination IP:port, protocol, finding summary, and recommendation. This is my network forensics artifact.

**PCAP Lab Progression:**

> [!NOTE]
> Complete all 10 PCAP exercises below. These become the 10 named `.pcap` deliverables required for the **Networking Packet Proof** gate earlier in this phase.

| # | Capture Scenario | Primary Filter | Deliverable |
| --- | ---------------------------------------------- | --------------------------- | ---------------------------------------------- |
| 1 | ARP request/reply cycle | `arp` | Annotated ARP exchange explanation |
| 2 | DNS query + response (A record and NXDOMAIN) | `dns` | Annotated DNS exchange + negative response |
| 3 | TCP 3-way handshake + FIN/RST | `tcp.flags` | TCP state diagram with timestamps |
| 4 | TLS handshake (ClientHello → Finished) | `tls.handshake` | SNI, cipher suite, certificate chain extracted |
| 5 | HTTP GET request + 200 response with body | `http` | HTTP header analysis + object export |
| 6 | HTTP POST with form data (credentials visible) | `http.request.method==POST` | Credential extraction writeup |
| 7 | ICMP ping sweep + traceroute | `icmp` | Network path reconstruction |
| 8 | DHCP DORA (Discover/Offer/Request/Acknowledge) | `bootp` | DORA sequence diagram |
| 9 | NAT in action (pre/post translation addresses) | `ip.addr` | Before/after NAT IP comparison |
| 10 | Firewall drop (no response to SYN) | `tcp.flags.syn==1` | Open vs filtered vs closed port evidence |

### Networking Lab Practice Guidance

#### Lab Sites by Step

| Step | Where to practice |
| :--- | --- |
| **Subnetting** | [subnetipv4.pages.dev](https://subnetipv4.pages.dev/) (drills), plus the Practical Networking videos |
| **Traffic analysis** | TryHackMe Wireshark 101, Wireshark Sample Captures, Malware-Traffic-Analysis |
| **Blue team PCAPs** | CyberDefenders and Blue Team Labs Online *(both have free network forensics challenges)* |
| **Cleartext credentials** | picoCTF forensics *(packet capture challenges)*, plus the FTP/Telnet/HTTP captures in the Wireshark samples |
| **Hosted learning** | Hack The Box Academy — *"Network Traffic Analysis"* is a good module *(check which sections are free)* |

#### Free Labs You Can Run on Your Own Fedora Machine

- **KVM virtual networks + `ip netns`** *(already in your plan)* — This is the best one.
- **Containerlab or Kathara** — Container-based network emulators for building multi-router topologies, with no VM overhead.
- **Mininet** — Quick virtual networks, good for watching traffic with `tcpdump`.
- **GNS3** — Heavier, but runs real router images if you ever want Cisco-like labs.

> [!IMPORTANT]
> **Move-On Gate:** I can open any unknown PCAP file and within 5 minutes identify: the top protocols present, the most active conversations, whether cleartext credentials are visible, and whether any anomalous patterns exist. I can write a 1-page network event summary from a PCAP without assistance.

---

---

## Module 05: Cryptography
[[Module-05_Cryptography|📁]]

> [!NOTE]
> **📚 Recommended Books for This Module**
> - 🔴 `Security in Computing 5th Edition` — Crypto primitives, hashing, PKI reference chapters
> - 🟡 `Foundations of Information Security - Jason Andress` — Readable crypto foundations without academic abstraction

> [!TIP]
> ⏱️ **Module 05 Total Time Budget: 1.5–2 weeks**
> Topic 1 (algorithms): 2–3 days | Topic 2 (TLS): 2 days | Topic 3 (PKI): 2 days | Topic 4 (data at rest): 1–2 days | Topic 5 (attacks): 2 days | Topic 6 (PQC): 1 day | Labs: 2–3 days.
> Crypto is conceptual-heavy but lab-reinforced. Don’t skip the labs — seeing AES-ECB mode encrypt an image and watching the pattern remain visible is worth more than reading about it for an hour.

### Topic 1: Core Concepts & Algorithms — 🧠 Conceptual
[[Topic-1_Core-Concepts-and-Algorithms|📁]]

> [!TIP]
> **Goal:** Build a working mental model of every cryptographic primitive used in security — symmetric ciphers, asymmetric key operations, hash functions, MACs, and key derivation. Stage 5 teaches how these break. You need this stage first or Stage 5 will be memorisation without understanding.

> [!NOTE]
> ⏱️ **Time Bracket: 2–3 days** — Day 1: Symmetric crypto (AES block cipher modes ECB/CBC/CTR/GCM — know what makes each fail), ChaCha20-Poly1305. Day 2: Asymmetric (RSA padding — PKCS#1v1.5 vs OAEP vs PSS, ECC/ECDSA/ECDHE, Curve25519). Day 3: Hash functions (SHA-2, SHA-3, BLAKE3 — know collision resistance vs preimage resistance), HMAC, KDFs (PBKDF2/bcrypt/scrypt/Argon2id), CSPRNG vs PRNG, encoding vs encryption vs hashing. Deliverable: explain from memory why ECB is insecure and why nonce reuse in GCM is catastrophic.

- [ ] **CIA Alignment:** Map cryptographic tools to security goals: **Confidentiality** = encryption prevents unauthorised reading; **Integrity** = hashing/MAC detects modification; **Authenticity** = digital signatures prove origin; **Non-repudiation** = signed artefacts cannot be disowned. Not every algorithm provides all four — know which provides which.

- [ ] **Symmetric Encryption — How It Works:**
  - A **single shared key** encrypts and decrypts. Sender and receiver must both have the key; key distribution is the hard problem.
  - **AES (Advanced Encryption Standard):** Block cipher operating on 128-bit blocks with 128/192/256-bit keys. The algorithm itself is secure — attacks target the *mode of operation*, not AES directly. Know this distinction.
  - **Block Cipher Modes — This Is Where Security Lives or Dies:**
    - **ECB (Electronic Codebook):** Each block encrypted independently with the same key. **Identical plaintext blocks → identical ciphertext blocks.** Leaks data structure. Never use for anything beyond a single block. The AES-ECB encrypted Tux image is the canonical demonstration.
    - **CBC (Cipher Block Chaining):** Each plaintext block is XORed with the previous ciphertext block before encryption. Requires an **Initialization Vector (IV)** for the first block. IV must be **unpredictable** — a predictable IV enables chosen-plaintext attacks. Requires **padding** to fill the last block — padding validation is the source of padding oracle attacks (Stage 5).
    - **CTR (Counter):** Turns the block cipher into a stream cipher. Encrypts a counter value, XORs the result with plaintext. **No padding needed.** Nonce + counter must never repeat with the same key — nonce reuse reveals XOR of plaintexts.
    - **GCM (Galois/Counter Mode):** CTR mode + authentication tag (GHASH). Provides both confidentiality and integrity in one operation (AEAD — Authenticated Encryption with Associated Data). The authentication key is derived from the encryption key — **nonce reuse in GCM is catastrophic** (exposes authentication key, allows forgery).
  - **ChaCha20-Poly1305:** Stream cipher (ChaCha20) + MAC (Poly1305). AEAD, like GCM. Preferred over AES-GCM on systems without hardware AES acceleration (mobile, IoT). Used in TLS 1.3.

- [ ] **Asymmetric Encryption — Public/Private Key Pairs:**
  - **Key pair properties:** Public key encrypts / verifies signatures; Private key decrypts / creates signatures. Public key can be distributed freely; private key never leaves the owner's control.
  - **RSA:** Security relies on the difficulty of factoring the product of two large primes (n = p × q). Key operations: encryption uses public exponent e, decryption uses private exponent d. **Padding is mandatory** — unpadded RSA is deterministic and malleable:
    - **PKCS#1 v1.5 padding** (legacy, still widespread): vulnerable to Bleichenbacher's attack (padding oracle — see Stage 5).
    - **OAEP (Optimal Asymmetric Encryption Padding):** randomised, secure for encryption.
    - **PSS (Probabilistic Signature Scheme):** randomised, secure for signatures.
  - **ECC (Elliptic Curve Cryptography):** Security relies on the elliptic curve discrete logarithm problem — much harder than integer factorisation for equivalent key sizes. A 256-bit ECC key ≈ 3072-bit RSA in security level.
    - **ECDSA (Elliptic Curve Digital Signature Algorithm):** Signatures. Used in TLS certificates. Requires a unique random nonce per signature — nonce reuse allows private key recovery (the PS3 hack).
    - **ECDH / ECDHE (Elliptic Curve Diffie-Hellman):** Key exchange. Both parties compute the same shared secret without transmitting it. The **E** (Ephemeral) variant generates a new key pair per session — this is what provides **Perfect Forward Secrecy** in TLS 1.3.
    - **Common curves:** P-256 (NIST, widely used), P-384, Curve25519 (modern, high-performance, used in Signal/WireGuard/TLS 1.3).

- [ ] **Hash Functions — One-Way Transformation:**
  - Input of any length → fixed-length digest. **Cannot be reversed.** Identical inputs always produce identical outputs (deterministic). A one-bit change in input produces a completely different output (avalanche effect).
  - **SHA-2 family (SHA-256, SHA-384, SHA-512):** Based on Merkle-Damgård construction — processes input in blocks, chaining intermediate state. Widely used, currently secure for all purposes. SHA-256 produces a 32-byte digest.
  - **SHA-3 / Keccak:** Sponge construction — fundamentally different from SHA-2. Immune to length extension attacks that affect Merkle-Damgård hashes. Not a replacement for SHA-2 in most contexts, but the approved alternative.
  - **BLAKE3:** Modern, parallelisable, faster than SHA-2. Used in some password managers, version control systems, and new protocols.
  - **Common misuses:** Using MD5 or SHA-1 for integrity checks (both are collision-broken). Using an unsalted SHA-256 to store passwords (fast = attackable with GPU rainbow tables).

- [ ] **HMAC — Authenticated Hashing:**
  - HMAC(key, message) = H(key ⊕ opad ∥ H(key ⊕ ipad ∥ message)). Proves the message was produced by someone with the key. Not vulnerable to length extension attacks (unlike raw H(secret ∥ message)). Used in JWT signatures (HS256), API authentication, TLS MAC in older versions.

- [ ] **Key Derivation Functions (KDFs):**
  - **PBKDF2:** Password-based KDF. Applies HMAC iteratively (e.g., 600,000× for SHA-256). Configurable iterations, but parallelisable — GPU cracking is feasible at low iteration counts.
  - **bcrypt:** Memory-expensive by design. Uses the Blowfish key schedule. Work factor is a logarithmic cost parameter. Truncates passwords at 72 bytes — a known limitation.
  - **scrypt:** Memory-hard (requires large RAM, not just CPU cycles). Harder to parallelise on ASICs/GPUs than bcrypt.
  - **Argon2id:** Winner of the Password Hashing Competition (2015). Combines memory-hardness (Argon2i) and GPU resistance (Argon2d). Current OWASP recommendation for new systems. Parameters: memory cost (≥64 MB), time cost (iterations), parallelism.
  - **HKDF (HMAC-based Key Derivation Function):** Not for passwords — for deriving multiple keys from a single shared secret (e.g., deriving TLS session keys from the ECDHE shared secret). RFC 5869.

- [ ] **Cryptographic Randomness — CSPRNG vs PRNG:**
  - A regular PRNG (e.g., `rand()`, `Math.random()`) is deterministic and seeded — an attacker who knows the seed can predict all outputs. **Never use for cryptographic material.**
  - A CSPRNG (Cryptographically Secure PRNG) is seeded from hardware entropy (CPU timing jitter, device interrupts, `/dev/urandom`, `getrandom()` syscall). Outputs are computationally indistinguishable from random.
  - **In practice:** Use `os.urandom()` in Python, `crypto.getRandomValues()` in JS, `SecureRandom` in Java. Avoid seeding with timestamps, process IDs, or predictable values.
  - **IV/nonce generation:** Always generated with a CSPRNG. A predictable IV in CBC or a repeated nonce in GCM/CTR is a critical vulnerability (see Topic 5).

- [ ] **Encoding vs Encryption vs Hashing — The Foundational Confusion:**
  - **Encoding** (Base64, URL encoding, hex): Transforms data format for transmission/storage. **Reversible with no key.** Provides zero security. Seeing Base64 in a field does not mean it is encrypted.
  - **Encryption:** Transforms data using a key. Reversible only with the correct key. Provides confidentiality.
  - **Hashing:** One-way transformation. Not reversible. Provides integrity verification and password storage (with KDFs).
  - Why this matters: developers frequently mistake Base64-encoded data for encrypted data, store Base64-encoded passwords thinking they are "hashed," or confuse a fast hash (SHA-256) with a password KDF (Argon2).

---

### Topic 2: Secure Communication (Data in Transit) — 🧠 Conceptual
[[Topic-2_Secure-Communication|📁]]

> [!TIP]
> **Goal:** Understand exactly how TLS secures a connection — every step of the handshake, every field in the cipher suite string, and why forward secrecy matters.

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: TLS 1.3 handshake step-by-step (ClientHello, ServerHello, KeyShare, {Certificate}, {CertificateVerify}, {Finished}), cipher suite anatomy (AEAD + KDF hash), Perfect Forward Secrecy (why ECDHE, why PFS), protocol version history (SSLv3 → TLS 1.3, what’s deprecated and why). Day 2: Certificate validation during handshake (chain to root, SAN check, OCSP), mTLS, DTLS, protocol hardening checklist (testssl.sh, sslyze). Deliverable: capture TLS 1.3 in Wireshark and annotate every handshake message.

- [ ] **TLS 1.3 Handshake — Step by Step:**
  TLS 1.3 reduced the handshake from 2 round-trips (TLS 1.2) to 1 round-trip. Know every message:
  1. **ClientHello:** Client sends supported cipher suites, TLS version, random nonce, and — critically — one or more **KeyShare** entries (client's ECDHE public key for the preferred group, e.g., X25519). The client starts key negotiation immediately rather than waiting for the server to pick parameters.
  2. **ServerHello:** Server selects the cipher suite and returns its own **KeyShare** (ECDHE public key). Both sides can now derive the **shared secret** using ECDH — the connection is encrypted from this point forward.
  3. **{EncryptedExtensions}:** Server sends extensions (ALPN, server name) — now encrypted.
  4. **{Certificate}:** Server's X.509 certificate — encrypted.
  5. **{CertificateVerify}:** Server signs the handshake transcript with its private key — proves it owns the certificate.
  6. **{Finished}:** HMAC over the entire handshake transcript — detects tampering.
  7. **{Finished} (client):** Client verifies and responds. Handshake complete — application data flows.
  - **Key insight:** In TLS 1.3, the server's certificate private key is only used for authentication (CertificateVerify), not for key exchange. The session key comes entirely from ECDHE. This is what provides **Perfect Forward Secrecy** — compromise of the server's private key does not decrypt past sessions.

- [ ] **Cipher Suite Anatomy — Read It Left to Right:**
  A TLS 1.3 cipher suite like `TLS_AES_256_GCM_SHA384` means:
  - `TLS` — protocol
  - `AES_256_GCM` — AEAD algorithm for bulk encryption (AES-256 in GCM mode)
  - `SHA384` — hash algorithm used in HKDF for key derivation
  - TLS 1.3 removed the key exchange and authentication fields from the cipher suite name because ECDHE is mandatory and the cert algorithm is specified separately.
  - A TLS 1.2 suite like `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` breaks into: key exchange (ECDHE), authentication (RSA certificate), bulk cipher (AES-128-GCM), MAC hash (SHA-256).

- [ ] **Perfect Forward Secrecy (PFS):**
  With static RSA key exchange (pre-TLS 1.3 option): the server's private key encrypts the session key directly. Capture traffic today, obtain the private key later → decrypt all past sessions.
  With ECDHE: each session generates a **fresh ephemeral key pair**. The ECDHE private key is discarded after the handshake. No long-term key can decrypt past sessions. This is PFS. TLS 1.3 makes ECDHE mandatory — PFS is no longer optional.

- [ ] **Protocol Version History & Deprecation:**
  - **SSL 2.0 / SSL 3.0:** Broken (POODLE, DROWN). Must be disabled. Any server still advertising SSLv3 is a critical finding.
  - **TLS 1.0 / TLS 1.1:** Deprecated (RFC 8996, 2021). Vulnerable to BEAST (TLS 1.0), POODLE-over-TLS. PCI-DSS requires disablement. Disable on all servers.
  - **TLS 1.2:** Still acceptable, widely deployed, requires proper cipher suite configuration (disable RC4, export ciphers, NULL ciphers, anonymous DH).
  - **TLS 1.3:** Current standard. Mandatory ECDHE, mandatory AEAD ciphers, removed renegotiation, removed compression (CRIME mitigation).

- [ ] **Certificate Validation During the Handshake:**
  When the client receives the server's certificate, it validates: (1) signature chain to a trusted root CA; (2) certificate not expired; (3) hostname matches Subject Alternative Name (SAN) or Common Name (CN); (4) certificate not revoked (OCSP check or CRL). **Any failure should abort the handshake.** TLS clients that skip validation (e.g., `verify=False` in Python requests) are vulnerable to MITM attacks.

- [ ] **Mutual TLS (mTLS):**
  Standard TLS authenticates only the server. mTLS requires the client to also present a certificate — the server verifies it against a trusted CA. Used in: microservice-to-microservice authentication, zero trust networks, client certificate authentication portals. Attack surface: stolen client certificates enable impersonation; CA compromise enables mTLS bypass.

- [ ] **Secure Protocol Alternatives — Know When to Use Each:**
  - **SFTP / SCP** (SSH-based file transfer) — replaces FTP (cleartext). SSH provides both authentication and encryption.
  - **FTPS** (FTP over TLS) — not the same as SFTP. Uses TLS, but firewall-unfriendly (data channel on dynamic port). Prefer SFTP.
  - **IPsec (IKEv2)** — network-layer encryption for VPNs. Operates below the application layer; encrypts all IP traffic between endpoints. Two modes: **Transport** (encrypts payload only) and **Tunnel** (encrypts entire IP packet — used in site-to-site VPNs).
  - **WireGuard** — modern VPN protocol. Uses ChaCha20-Poly1305 + Curve25519. Simpler than IPsec, faster, and the codebase is orders of magnitude smaller (easier to audit).
  - **SSH** — encrypts terminal sessions, file transfer, and port forwarding. The server's host key should be verified on first connection — a key fingerprint mismatch indicates a MITM or server change.

- [ ] **DTLS (Datagram TLS):**
  TLS runs over TCP. DTLS adapts TLS to run over UDP — used in WebRTC (video/audio), QUIC (underlying HTTP/3), VoIP. Key difference: DTLS must handle out-of-order and dropped datagrams. Attack surface: replay attacks (DTLS has a sliding window replay protection mechanism).

- [ ] **Protocol Hardening Checklist (Practical):**
  On any TLS-enabled service you control or assess:
  - [ ] Disable SSLv2, SSLv3, TLS 1.0, TLS 1.1
  - [ ] Disable weak ciphers: RC4, NULL, EXPORT, anonymous DH (ADH/AECDH), DES/3DES
  - [ ] Enable only AEAD ciphers in TLS 1.2: AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305
  - [ ] Require TLS 1.3 where possible
  - [ ] Set `HSTS` header (HTTP Strict Transport Security) with `max-age` ≥ 1 year
  - [ ] Verify with: `testssl.sh`, `sslyze`, `nmap --script ssl-enum-ciphers`

---

### Topic 3: Identity & Trust (PKI) — 🧠 Conceptual
[[Topic-3_Identity-and-Trust-PKI|📁]]

> [!TIP]
> **Goal:** Understand how the internet decides to trust a server’s public key — and how that trust infrastructure is attacked.

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: X.509 certificate anatomy (Subject, Issuer, Validity, Key Usage, Extended Key Usage, Basic Constraints CA:true, SKI/AKI), certificate lifecycle (CSR → CA validation → issuance → deployment → renewal → revocation). Day 2: CA hierarchy (root/intermediate/leaf, chain of trust, trust stores), OCSP vs CRL vs OCSP Stapling, Certificate Transparency (crt.sh for recon), certificate pinning (HPKP deprecated, in-app pinning, SSL inspection bypass). PKI attack surface (ADCS ESC1–8, CA compromise, wildcard abuse). Deliverable: use crt.sh to enumerate subdomains for a target domain and run openssl s_client to inspect the full certificate chain.

- [ ] **X.509 Certificate Anatomy — Read a Certificate Field by Field:**
  A certificate is a signed data structure that binds a public key to an identity. Open any certificate in a browser or with `openssl x509 -text -noout -in cert.pem` and locate:
  - **Subject:** Who the certificate identifies. Modern certs use **Subject Alternative Names (SANs)** for hostnames — the CN field is largely legacy but still parsed by some clients.
  - **Issuer:** The CA that signed this certificate.
  - **Validity (Not Before / Not After):** The certificate's lifetime. After `Not After`, the certificate is expired and must be replaced — expired certs cause outages and are a common pentest finding.
  - **Public Key + Algorithm:** The subject's public key and algorithm (RSA-2048, EC P-256, etc.).
  - **Key Usage / Extended Key Usage:** Constrains what the key can do. `Digital Signature` + `Key Encipherment` for TLS server auth; `Code Signing` for binaries; `Certificate Sign` for CA certs. A cert with `Certificate Sign` but without `CA:true` in Basic Constraints should be rejected as a CA — this is the basis of some ADCS escalation paths.
  - **Subject Key Identifier (SKI) / Authority Key Identifier (AKI):** Used to chain certificates. AKI identifies which CA key signed this cert.
  - **Basic Constraints — CA:true / pathLenConstraint:** Marks whether this cert can sign other certificates and how many intermediate CAs are permitted in the chain.

- [ ] **Certificate Lifecycle — From CSR to Revocation:**
  1. **Key generation:** Subject generates a key pair (private key never leaves the subject).
  2. **CSR (Certificate Signing Request):** Subject creates a CSR containing their public key and requested attributes (CN, SANs, key usage). Signed with the private key to prove possession.
  3. **CA validation:** The CA verifies the requestor controls the domain/identity (DV = domain validation via DNS/HTTP challenge; OV = organisation validation with manual checks; EV = extended validation).
  4. **Issuance:** CA signs the certificate with its private key. The certificate is now trusted by anyone who trusts the CA.
  5. **Deployment:** Certificate installed on the server alongside the private key.
  6. **Renewal:** Before expiry, repeat from step 1 (or reuse the existing key pair with a new CSR). **Let's Encrypt automates this with ACME protocol (Certbot).**
  7. **Revocation:** If the private key is compromised or the cert is mis-issued, the CA revokes it — publishing the serial number in a CRL or making it queryable via OCSP.

- [ ] **CA Hierarchy — Root, Intermediate, and Leaf Certificates:**
  - **Root CA:** Self-signed; embedded in OS/browser trust stores. Root CA private keys are kept **offline in HSMs** — compromise of a root CA is catastrophic (all certs it issued become untrustable). About 150 root CAs are trusted by default in modern browsers.
  - **Intermediate CA:** Signed by the root CA. Issues end-entity (leaf) certificates. Used to isolate the root CA from daily issuance operations. Most TLS certs are issued by intermediates.
  - **Leaf certificate:** The TLS certificate you install on my server. Trusted because: leaf is signed by intermediate → intermediate is signed by root → root is in the trust store.
  - **Chain of trust:** A TLS server must present the full chain (leaf + intermediates) — the client should not need to fetch intermediates. A missing intermediate causes "incomplete chain" errors even if the leaf cert itself is valid.

- [ ] **OCSP (Online Certificate Status Protocol) and CRL (Certificate Revocation List):**
  - **CRL:** A file published by the CA containing a list of revoked serial numbers. Client downloads the CRL and checks the serial. Problems: CRLs can be large, are updated periodically (not real-time), and clients often fail open (accept the cert) if the CRL cannot be fetched.
  - **OCSP:** Client queries the CA's OCSP responder with a specific serial number and receives a signed "good/revoked/unknown" response. Real-time, but leaks to the CA which sites users visit.
  - **OCSP Stapling:** Server pre-fetches its own OCSP response, caches it, and includes ("staples") it in the TLS handshake. Client gets revocation status without contacting the CA directly. No privacy leak, no latency. Enable with `ssl_stapling on` (nginx) or `SSLUseStapling On` (Apache).
  - **Revocation failure modes:** Most browsers **fail open** — if revocation checking fails (CRL unreachable, OCSP timeout), the cert is accepted. Hard-fail revocation (reject if check fails) is rarely deployed because it causes availability issues.

- [ ] **Certificate Transparency (CT):**
  - Every publicly-trusted TLS certificate must be logged to a **CT log** (an append-only, cryptographically verifiable log of all issued certs). Browsers enforce this.
  - **Why it matters offensively:** CT logs are public — [crt.sh](https://crt.sh) and [censys.io](https://search.censys.io) allow me to enumerate all certificates ever issued for a domain, revealing subdomains, internal staging hostnames, and historical infrastructure. This is a primary recon tool in Module 08.
  - **Why it matters defensively:** My organisation can monitor CT logs for certificates issued for my domain by unauthorised CAs (mis-issuance detection). Tools: `certspotter`, Cloudflare's CT monitor.

- [ ] **Certificate Pinning:**
  - An application hardcodes the expected certificate (or its public key hash) instead of trusting the full CA chain. If the server presents a different certificate — even one signed by a trusted CA — the connection is rejected.
  - **HTTP Public Key Pinning (HPKP):** Browser-level pinning via response header. Deprecated — too easy to permanently brick a site if pins are set incorrectly.
  - **In-app pinning (mobile/desktop):** The app's code contains the expected certificate or SPKI hash. Hardened apps (banking, VPN clients) use this. Bypass techniques are in Shelf 02 (Frida, Objection, `ssl-kill-switch`).
  - **Security implication:** Corporate SSL inspection proxies (Zscaler, Forcepoint) intercept HTTPS by replacing certificates with corporate CA-signed ones. Apps with cert pinning break under SSL inspection — this is a common enterprise compatibility issue.

- [ ] **S/MIME and Email Encryption:**
  - S/MIME signs and/or encrypts email using the sender's certificate. Signing proves authenticity (recipient validates signature against sender's public key cert); encryption uses the recipient's public key cert.
  - Requires both parties to have certificates issued by mutually trusted CAs — historically a barrier to adoption. Enterprise deployments use an internal CA.
  - **Security relevance:** Understanding S/MIME is prerequisite for understanding email-based attacks (Module 24): why DMARC prevents *domain spoofing* but not *content forgery*, and why digitally signed emails from a phishing actor with their own valid cert still pass S/MIME validation.

- [ ] **PKI Attack Surface (Forward Reference):**
  - **ADCS (Active Directory Certificate Services):** Microsoft's enterprise CA. Misconfigurations (ESC1–ESC8) allow attackers to request certificates for arbitrary users, including domain admins. Covered in depth in Module 19.
  - **CA compromise:** If a CA's private key is stolen, all certs it issued can be forged. Notable historical example: DigiNotar (2011) — CA compromised, fraudulent Google certs issued, CA removed from all trust stores.
  - **Mis-issued certificates:** CAs have issued certs for domains they shouldn't have (e.g., Symantec issuing google.com test certs). CT logs are the primary detection mechanism.
  - **Wildcard certificate abuse:** A `*.domain.com` cert is valid for any single-level subdomain. If stolen or extracted from one server, it can impersonate any subdomain.

---

### Topic 4: Data at Rest & Password Security — 🧠 Conceptual
[[Topic-4_Data-at-Rest-and-Password-Security|📁]]

> [!TIP]
> **Goal:** Secure stored data.

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — Disk encryption (BitLocker, LUKS2, FileVault — understand key slot architecture and envelope encryption), password storage (Argon2id > bcrypt > scrypt > PBKDF2, salting mechanics, why fast hashes are wrong for passwords), key management (HSM, AWS KMS, Azure Key Vault, key rotation: automatic vs full re-encryption). Deliverable: compare crack times for unsalted SHA-256, bcrypt cost=12, and Argon2id using hashcat on a known wordlist. Document why work factor matters.

- [ ] **Disk Encryption:** Deploy **BitLocker, LUKS, FileVault** for full-disk encryption.

- [ ] **Password Storage:** Never store plaintext passwords; use **bcrypt, scrypt, Argon2** with **salting** to defeat rainbow tables.

- [ ] **Key Management:** Use **HSM, KMS (AWS KMS, Azure Key Vault)** for secure key storage and rotation.

- [ ] **Modern Hashing Profiles:** Standardize **Argon2id** (memory-hard) with tuned **memory (e.g., 64–256 MB), iterations, parallelism**, or **bcrypt** with current cost; prefer **password peppering** server-side and enforce **per-user salts**. Deprecate **MD5/SHA-1/SHA-256 for password storage** and legacy **PBKDF2-low-iteration** configs.

- [ ] **LUKS (Linux Unified Key Setup) Internals:** LUKS2 uses up to 32 key slots — each encrypts the volume's master key with a separate passphrase (Argon2/PBKDF2). Key rotation: add new slot → verify → kill old slot (data is never re-encrypted). Detached headers make ciphertext indistinguishable from random bytes. Tools: `cryptsetup luksOpen/luksAddKey/luksKillSlot/luksDump`.

- [ ] **Envelope Encryption Pattern:** DEK encrypts data; KEK (stored in HSM/KMS) encrypts the DEK. Rotating the KEK re-wraps only the DEK — not terabytes of data. Used by AWS SSE-KMS, Azure SSE, and GCP CMEK.

- [ ] **Key Rotation Lifecycle:** Automatic rotation (e.g., AWS KMS annual) creates a new backing key version — old versions kept for decryption, new data uses new version. Full re-encryption rotation decrypts and re-encrypts all data. *Critical distinction: automatic rotation protects future data after compromise; it does NOT protect already-encrypted data.*

---

### Topic 5: Cryptographic Attacks & Weaknesses — 🧠 Conceptual
[[Topic-5_Cryptographic-Attacks|📁]]

> [!TIP]
> **Goal:** Understand how crypto fails at the mechanism level — not just which algorithms are “weak”, but WHY they break.

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: Weak algorithms (MD5/SHA-1 collision, DES key length, RC4 bias), padding oracle attacks (CBC+POODLE+BEAST+ASP.NET VIEWSTATE), length extension attacks (Merkle-Damgård — not HMAC), timing attacks (constant-time comparison). Day 2: ECB structural leakage, IV/nonce reuse (GCM catastrophe, CTR XOR, CBC predictable IV), key management failures (hardcoded keys, weak KDF), downgrade attacks (POODLE/DROWN), CRIME/BREACH, adversary models (ciphertext-only, known-plaintext, CPA, CCA). Deliverable: write a script that demonstrates padding oracle attack concept against a local toy CBC implementation.

- [ ] **Weak Algorithms — What "Broken" Actually Means:**
  - **MD5:** Collision attacks are practical (two different inputs with identical MD5 hash in seconds). SHA-1 collided in SHAttered (2017). Never use either for integrity or digital signatures.
  - **DES:** 56-bit key — exhaustive search takes hours on modern hardware. Triple-DES (3DES) has meet-in-the-middle and SWEET32 vulnerabilities.
  - **RC4:** Statistical keystream biases allow plaintext recovery after enough ciphertext collection. Broken in WEP, early TLS, TKIP.

- [ ] **Padding Oracle Attacks:** CBC mode requires padding to block boundaries. If a server leaks whether decryption produced valid padding (via error message or timing), an attacker can decrypt arbitrary ciphertext one byte at a time — no key material needed. Practical impact: **POODLE** (SSLv3), **BEAST** (TLS 1.0), ASP.NET `__VIEWSTATE` oracles.

- [ ] **Length Extension Attacks:** Hash functions built on Merkle-Damgård (MD5, SHA-1, SHA-256) are vulnerable to `H(secret || message)` authentication schemes. An attacker knowing the hash and message length can extend the message and forge a valid hash without the secret. Not applicable to HMAC.

- [ ] **Timing Attacks:** Early-exit string comparison leaks secrets via response time differences. Defense: constant-time comparison (`hmac.compare_digest()`). Relevant to: API token validation, cookie comparison.

- [ ] **ECB Mode — Structural Leakage:** Identical plaintext blocks → identical ciphertext blocks. Leaks data structure. Classic: AES-ECB encrypted bitmap still shows the image outline. Enables block rearrangement attacks in cookies/sessions.

- [ ] **IV/Nonce Reuse:** AES-GCM nonce reuse allows recovery of the authentication key and forgery of ciphertext. AES-CTR nonce reuse reveals XOR of plaintexts. CBC predictable IV enables chosen-plaintext attacks.

- [ ] **Key Management Failures:**
  - Hardcoded keys in source code (GitHub dorking for `AES_KEY`, `api_secret` with actual values)
  - Weak KDF: deriving encryption keys from passwords with MD5 instead of PBKDF2/scrypt/Argon2
  - Keys stored alongside encrypted data; no forward secrecy in symmetric key transport

- [ ] **Downgrade Attacks:** TLS negotiation can be forced to weaker options:
  - **POODLE:** Force TLS 1.0 fallback → SSL 3.0 padding oracle
  - **DROWN:** Exploit SSLv2 on a server sharing RSA key with a TLS server → decrypt TLS traffic
  - Defense: reject TLS < 1.2, disable RC4, enforce TLS 1.3 where possible

- [ ] **CRIME / BREACH — Compression + Encryption Side Channel:** TLS that compresses HTTP headers before encrypting allows length-based plaintext extraction. CRIME disabled TLS-level compression. BREACH exploits HTTP gzip compression. Mitigation: disable response compression for pages containing secrets.

- [ ] **Cryptanalysis Basics — Adversary Models:**
  - **Ciphertext-only:** Attacker has only ciphertext. Statistical analysis.
  - **Known-plaintext:** Attacker has plaintext/ciphertext pairs.
  - **Chosen-plaintext (CPA):** Attacker chooses plaintext and observes ciphertext. Breaks ECB, CBC with predictable IV.
  - **Chosen-ciphertext (CCA):** Attacker can decrypt chosen ciphertexts. Breaks unpadded RSA, padding oracles.

---

### Topic 6: Post-Quantum Cryptography (PQC) — 🧠 Conceptual
[[Topic-6_Post-Quantum-Cryptography|📁]]

> [!TIP]
> **Goal:** Understand the quantum threat to current public-key cryptography and the NIST-standardised replacements being deployed in production now.

> [!NOTE]
> ⏱️ **Time Bracket: 1 day** — Understand why quantum computers threaten RSA/ECC/DH through Shor's Algorithm (solves factoring and discrete log in polynomial time), while symmetric algorithms like AES-256 remain quantum-resistant (Grover's Algorithm only halves key strength). Explore the "Harvest Now, Decrypt Later" threat where adversaries collect encrypted traffic today to decrypt when quantum computers arrive. Study the three NIST PQC standards (ML-KEM for key exchange, ML-DSA for signatures, SLH-DSA for hash-based signatures) and current hybrid deployment strategies like X25519MLKEM768 used in Chrome/Firefox. Learn crypto-agility principles for algorithm migration, review the 2022 SIKE failure showing classical cryptanalysis still matters, and gain awareness of Zero-Knowledge Proofs (zk-SNARKs/STARKs) as emerging primitives. Deliverable: document the 3 NIST PQC standards with their use case and security assumption; verify hybrid PQC support using `openssl s_client` against a modern TLS server.

- [ ] **Why Quantum Breaks Current Public-Key Crypto:** RSA/ECC/DH/DSA rely on factoring and discrete log hardness — **Shor's Algorithm** solves both in polynomial time on a CRQC (Cryptographically Relevant Quantum Computer). Symmetric algorithms are weakened but survive: Grover's Algorithm halves key strength, so AES-256 retains ~128-bit security post-quantum. *Security angle: AES-256 and SHA-384+ are safe; RSA/ECC/DH are not.*
- [ ] **"Harvest Now, Decrypt Later" (HNDL) Threat:** Adversaries collect encrypted TLS traffic today to decrypt later with a CRQC. Data with long sensitivity periods (classified communications, medical records, financial contracts) is already at risk. *Security angle: PQC migration is urgent before a CRQC exists — the clock starts now, not when quantum computers are publicly available.*
- [ ] **NIST PQC Standards (August 2024):** Master the three FIPS-standardized algorithms: **ML-KEM (FIPS 203)** replaces RSA/ECDH for key exchange (also called Kyber, based on Module-LWE lattice problem); **ML-DSA (FIPS 204)** replaces RSA/ECDSA for signatures (also called Dilithium); **SLH-DSA (FIPS 205)** is a hash-based signature algorithm providing algorithm diversity as complement to ML-DSA.
- [ ] **Hybrid Deployment (Current Best Practice):** Combine classical (X25519) with PQC (ML-KEM) in a single TLS handshake (`X25519MLKEM768`). If either is broken, the session remains secure. *Security angle: Chrome and Firefox enabled hybrid PQC key exchange by default in 2024 — this is production reality now, not future speculation.*
- [ ] **Crypto-Agility:** Design systems so cryptographic algorithms can be swapped without re-engineering. Use libraries with algorithm abstraction (OpenSSL 3.x, BouncyCastle) rather than hardcoding algorithm identifiers. *Security angle: systems lacking crypto-agility cannot migrate to PQC without complete rewrites.*
- [ ] **SIKE Broken Classically (2022):** SIKE — a NIST PQC finalist — was broken by a classical computer in 62 minutes in 2022. *Security lesson: "post-quantum" does not mean "quantum-only threat" — novel constructions can be broken by classical cryptanalysis. Algorithm diversity (multiple independent approaches) is essential.*
- [ ] **Zero-Knowledge Proofs (ZKP) — Awareness:** A zero-knowledge proof allows one party (the prover) to convince another (the verifier) that a statement is true without revealing any information beyond the truth of the statement. **zk-SNARKs** (Succinct Non-Interactive Argument of Knowledge) are used in Zcash and Ethereum's zkEVM — prover demonstrates knowledge of a secret satisfying a circuit without revealing the secret. **zk-STARKs** are transparent (no trusted setup) alternatives with larger proofs but post-quantum security. **ZKP-based authentication** proves knowledge of a password without sending the password. *Security angle: ZKP systems introduce new attack surfaces (circuit under-constrained bugs, trusted setup compromise in pairing-based SNARKs). Full ZKP security is covered in Shelf 10 (Blockchain & Web3 Security). Awareness here is sufficient for Stage 1.*

### Lab Progression (Cryptography)

> [!TIP]
> **Goal:** Turn crypto from vocabulary into observable behavior.

- [ ] **Symmetric Modes Lab:** Using Python's `cryptography` library, encrypt the same 48-byte plaintext with AES in ECB mode, then CBC mode (random IV), then GCM mode (random nonce). Compare ciphertext outputs. For ECB: encrypt an image (use a raw pixel bitmap) and observe structural leakage. For CBC: reuse the same IV for two encryptions and document what the first block reveals. For GCM: reuse the nonce twice and observe the authentication tag difference. Document exactly what fails and why.
- [ ] **Hashing Lab:** Generate hashes for files, modify a single byte, and prove integrity failure with SHA-256. Compare hash output lengths for SHA-256, SHA-384, SHA-512, and BLAKE3.
- [ ] **Password Storage Lab:** Compare unsalted SHA-256, salted SHA-256, bcrypt (cost=12), and Argon2id (m=65536, t=3) — measure cracking cost for each using `hashcat` against a known wordlist. Document why speed is the enemy of password security.
- [ ] **TLS Handshake Lab:** Capture TLS 1.3 in Wireshark against a local HTTPS server. Identify: ClientHello (cipher suites offered, KeyShare groups), ServerHello (selected cipher, server KeyShare), Finished messages. Annotate the transition from cleartext to encrypted. Verify PFS by confirming no RSA key exchange occurred.
- [ ] **PKI Chain Lab:** Using `openssl`, create a 3-tier PKI: (1) self-signed root CA, (2) intermediate CA signed by root, (3) leaf certificate signed by intermediate. Install the root CA in a local browser trust store. Serve the leaf cert with `openssl s_server`. Verify the chain validates successfully. Then: revoke the leaf cert (generate a CRL), serve the CRL, and confirm the browser rejects the revoked cert. Deliverable: annotated OpenSSL commands + chain diagram.
- [ ] **Certificate Transparency Lab:** Use `crt.sh` to enumerate all certificates ever issued for a domain you own or a lab domain. Identify: subdomain patterns, issuing CAs, historical certificates that reveal old infrastructure. Document 3 subdomains found exclusively via CT logs that are not discoverable via DNS brute-force.
- [ ] **Post-Quantum Awareness:** Document NIST PQC primitives (ML-KEM, ML-DSA, SLH-DSA), hybrid deployment model, and crypto-agility migration risk. Run `openssl s_client -connect` against a modern server and identify whether `X25519MLKEM768` appears in the KeyShare group list.

### Cryptography Lab Practice Guidance

> [!NOTE]
> Labs are ordered **easiest first**. Check the lock icon on TryHackMe rooms, since free and premium status changes.

#### Hosted Labs *(No Setup)*

| Topic | Where to practice |
| --- | --- |
| Everything, as a game | **[CryptoHack](https://cryptohack.org/)**: free, and the best crypto lab site. Structured courses (General, Mathematics, Symmetric Ciphers, RSA, Hash Functions, Diffie-Hellman) with auto-checked flags. Make this your main lab. |
| Classical ciphers, wargame style | **[OverTheWire Krypton](https://overthewire.org/wargames/krypton/)**: 8 levels (Caesar, Vigenère and more). Works like Bandit and Natas, so it's a gentle start. |
| Attacking real implementations | **[Cryptopals](https://cryptopals.com/)**: 8 sets of coding challenges. Set 1 and 2 (XOR, AES-ECB, CBC, padding oracle) are the most useful. Harder than CryptoHack, so start it after the first CryptoHack courses. |
| Mixed CTF crypto | **picoCTF** (Cryptography category), **Root-Me** (Cryptanalysis), and **CTFlearn**. |
| Guided rooms | **TryHackMe**: *Crypto 101*, *Hashing - Crypto 101*, *John The Ripper*, *Public Key Cryptography Basics* *(skip any that are locked)*. |

#### Local Tools on Your Fedora Machine

```bash
# Python libraries
pip install --user pycryptodome cryptography gmpy2 sympy

# Hash cracking
sudo dnf install john hashcat

# Encoding, XOR, and a lot more in the browser: https://gchq.github.io/CyberChef
```

- **OpenSSL practice:** generate keys, make a self-signed cert, encrypt a file with AES, and sign and verify a file:
  ```bash
  openssl genrsa -out key.pem 2048
  openssl req -x509 -new -key key.pem -out cert.pem -days 30
  openssl enc -aes-256-cbc -pbkdf2 -in msg.txt -out msg.enc
  ```
- **Hash cracking lab:** make your own MD5, SHA-1, and bcrypt hashes of weak passwords, then crack them with `john` or `hashcat` and `rockyou.txt`. This shows why hash choice matters.
- **TLS in Wireshark:** in your Module 04 lab, capture a TLS handshake and find the `ClientHello`, the chosen cipher suite, and the certificate exchange. This connects networking and crypto.
- **RsaCtfTool ([GitHub](https://github.com/RsaCtfTool/RsaCtfTool)):** run it against weak RSA keys *after* you've done the CryptoHack RSA course, so you understand what it automates.

#### Suggested Order

1. **Krypton levels 1–4**, then **CryptoHack's General and Mathematics** courses.
2. **CryptoHack Symmetric Ciphers and Hash Functions**, with **Cryptopals Set 1** on the side.
3. **TryHackMe Hashing and John The Ripper**, then your own hash-cracking lab.
4. **CryptoHack RSA and Diffie-Hellman**, then the **TLS capture in Wireshark**.
5. **Cryptopals Set 2** (CBC, padding oracle) once you're comfortable with Python.

#### Per Lab

- Write a short note: the weakness, how the attack works, and the fix.
- Keep your solver scripts in the repo as **Proof Gate** material. **Don't commit actual flags.**

> [!WARNING]
> **Don't do these yet:**
> - Skip elliptic curves and lattice attacks until the RSA and AES basics are solid.
> - **Don't implement your own crypto** for anything real. Use these labs to break things, not to build production code.
> - Only crack hashes and attack keys that you made yourself or that belong to a lab.

> [!IMPORTANT]
> **Move-On Gate:** I can explain what was encrypted, what was authenticated, what was signed, and what failed when trust broke. I can read a TLS cipher suite string and explain each component. I can create a local CA, issue a signed certificate, and verify the chain. I can explain why AES-ECB is insecure without looking it up.

---

---

## Module 06: Authentication Standards
[[Module-06_Authentication-Standards|📁]]

> [!IMPORTANT]
> **Why This Exists Here:** Modules 15, 17, 19, and 25 all reference OAuth, OIDC, JWT, and session tokens as attack surfaces. Students routinely hit JWT attacks and OAuth consent phishing without understanding how token issuance actually works. This primer fills that conceptual gap now — before I hit the attack techniques. Deep exploitation and protocol abuse are covered in Module 17 (API Security, Stage 3) and Module 19 (Entra ID, Stage 4). This module is concepts only.

> [!TIP]
> ⏱️ **Module 06 Total Time Budget: 1.5–2 weeks**
> Topic 1 (sessions): 1 day | Topic 2 (JWT): 2 days | Topic 3 (OAuth): 2 days | Topic 4 (OIDC): 1–2 days | Topic 5 (API auth): 1 day | Topic 6 (MFA): 1–2 days | Topic 7 (Zero Trust): 1–2 days | Labs: 2 days.
> This is concepts-only. No deep exploitation yet. The payoff comes in Module 17 (Stage 3) where you attack OAuth flows and JWT implementations. Build the mental model here.

_Purpose: Understand how modern applications establish and maintain identity. Understand what tokens ARE, how they are issued, and how they are validated — before I learn to forge or steal them._

### Topic 1: Session-Based Authentication — 🧠 Conceptual
[[Topic-1_Session-Based-Authentication|📁]]

> [!TIP]
> **Goal:** Understand the original web identity model — the one most legacy applications still use.

> [!NOTE]
> ⏱️ **Time Bracket: 1 day** — Session lifecycle (credential submit → session record → Set-Cookie → lookup), session ID security requirements (128-bit entropy, opaque, short-lived, TLS-only, invalidated on logout), cookie security attributes (HttpOnly, Secure, SameSite — know what each absence enables), session fixation vs session hijacking (difference + attack vector), common weaknesses (sequential IDs, no TTL, session not rotated on privilege change). Deliverable: inspect session cookies on 3 real websites using DevTools and evaluate their security attributes.

- [ ] **How Sessions Work:** Understand the full lifecycle: user submits credentials → server validates → server creates session record in database or memory → server sets a `Set-Cookie: session_id=...` response header → browser stores and resends cookie on every subsequent request → server looks up session_id to identify user.

- [ ] **Session ID Properties:** Know that secure session IDs must be **cryptographically random (≥128 bits), opaque (no encoded data), short-lived, invalidated on logout and privilege change**, and transmitted only over TLS.

- [ ] **Cookie Security Attributes:** Know the five attributes by name — `HttpOnly`, `Secure`, `SameSite`, `Domain`/`Path`, `Expires`/`Max-Age`. The full security reasoning for each (what its absence allows an attacker to do and why) is in **Module 07 (Web Technology Fundamentals): Cookies, Sessions & Tokens** — the canonical treatment. Review it there rather than here.

- [ ] **Session Fixation vs Session Hijacking:** Understand the difference:
  - **Fixation:** Attacker sets the session ID before authentication; victim authenticates and server doesn't rotate the session ID
  - **Hijacking:** Attacker steals an existing valid session ID post-authentication (via XSS, network interception, etc.)

- [ ] **Common Weaknesses:** Sequential/predictable IDs, server-side session stores without TTL, session not invalidated on logout, session not rotated on privilege change, session transmitted over HTTP.

---

### Topic 2: Token-Based Authentication & JWT — 🧠 Conceptual
[[Topic-2_Token-Based-Authentication-and-JWT|📁]]

> [!TIP]
> **Goal:** Understand stateless authentication tokens — how they are structured, signed, validated, and abused.

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: Why tokens exist (stateless APIs), JWT structure (Header.Payload.Signature — all Base64url, payload is readable), JWT validation checklist (signature, algorithm, issuer, audience, expiry, nbf), signing algorithms (HS256/HS512 symmetric vs RS256/ES256 asymmetric). Day 2: JWT weaknesses (alg:none attack, RS256→HS256 confusion, weak secret brute-force, missing audience/issuer validation), opaque tokens vs JWTs (stateless vs round-trip, revocation trade-off). Deliverable: decode a real JWT from any login session on jwt.io and annotate every claim.

- [ ] **Why Tokens:** Understand the architectural motivation — stateless APIs cannot use server-side session stores; the client must carry all identity information in a signed token.

- [ ] **JWT Structure:** Understand the three parts of a JSON Web Token (`Header.Payload.Signature`):
  - **Header:** `{"alg": "RS256", "typ": "JWT"}` — declares the signing algorithm
  - **Payload:** Claims — `{"sub": "user123", "iss": "https://auth.example.com", "exp": 1729000000, "roles": ["admin"]}` — user identity + permissions
  - **Signature:** Cryptographic proof that the header and payload were not modified after issuance
  - All three parts are **Base64Url-encoded** (not encrypted by default — the payload is readable by anyone)

- [ ] **JWT Validation:** Understand what a correct recipient must verify:
  1. Signature is valid using the expected key
  2. Algorithm matches expected (`alg` header cannot be trusted at face value)
  3. Issuer (`iss`) matches expected
  4. Audience (`aud`) includes the current service
  5. Token is not expired (`exp`)
  6. Token is not used before `nbf` (not-before)

- [ ] **JWT Signing Algorithms:** Know the difference:
  - **HS256/HS512 (HMAC):** Symmetric — same secret used to sign and verify; both parties share the secret
  - **RS256/RS512 (RSA) / ES256 (ECDSA):** Asymmetric — private key signs, public key verifies; parties only share the public key

- [ ] **JWT Common Weaknesses (Awareness):** Know these exist — exploitation is in Module 17:
  - `alg: none` attack — token with no signature accepted if library doesn't enforce algorithm
  - RS256→HS256 confusion — attacker signs with the public key (treated as HMAC secret)
  - Weak secret brute-forcing — HMAC secrets guessable offline
  - Missing audience/issuer validation — token accepted by unintended service

- [ ] **Opaque Tokens vs JWTs:** Understand that many systems use **opaque tokens** (random strings that reference a server-side record) rather than self-contained JWTs. Know that introspection is required to validate opaque tokens. Know the trade-offs: JWTs are stateless and fast but cannot be revoked without a denylist; opaque tokens require a round-trip but can be instantly invalidated.

---

### Topic 3: OAuth 2.0 — Delegated Authorization — 🧠 Conceptual
[[Topic-3_OAuth2-Delegated-Authorization|📁]]

> [!TIP]
> **Goal:** Understand what OAuth is, what problem it solves, and how the authorization code flow works — before I attack it in Stage 3.

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: OAuth 2.0 purpose (authorization delegation, not authentication), 4 roles (Resource Owner, Client, Authorization Server, Resource Server), Authorization Code Flow step-by-step (code → back-channel token exchange — trace every redirect), PKCE extension (code_verifier/code_challenge, why it replaces client_secret for public clients). Day 2: Common flows (Client Credentials for M2M, Device Code for TV/CLI, Implicit deprecated and why), OAuth scopes (offline_access grants refresh token), state parameter as anti-CSRF. Deliverable: draw the full Authorization Code + PKCE flow from memory with all 6 steps and all parameters.

- [ ] **OAuth 2.0 Purpose:** Understand that OAuth 2.0 is an **authorization delegation framework** — it allows a user to grant an application (the client) access to a resource (e.g., their Google Drive) without sharing their password. The user delegates a limited set of permissions (scopes).

- [ ] **Roles:** Know the four OAuth actors:
  - **Resource Owner:** The user who owns the data and can grant permission
  - **Client:** The application requesting access (e.g., a third-party app)
  - **Authorization Server (AS):** Issues tokens after verifying the user's consent (e.g., Google Identity, Azure AD, Okta)
  - **Resource Server:** Holds the protected resource (e.g., Google Drive API); validates access tokens

- [ ] **Authorization Code Flow (Primary Flow):** Trace each step:
  1. Client redirects user to AS with `response_type=code`, `client_id`, `redirect_uri`, `scope`, `state` (CSRF protection)
  2. User authenticates at the AS and grants consent
  3. AS redirects user back to `redirect_uri` with an authorization `code`
  4. Client exchanges code for tokens via a **back-channel server-to-server POST** to the AS `/token` endpoint, including `client_secret`
  5. AS responds with `access_token`, optionally `refresh_token`, and optionally `id_token` (if OIDC)
  6. Client uses `access_token` (Bearer header) to call the Resource Server

- [ ] **PKCE Extension (Proof Key for Code Exchange):** Understand that PKCE replaces `client_secret` for public clients (mobile apps, SPAs) that cannot securely store secrets. A `code_verifier` is generated; its hash (`code_challenge`) is sent with the initial request; the verifier is sent at exchange time. This prevents authorization code interception attacks.

- [ ] **Common OAuth Flows (Awareness):**
  - **Client Credentials:** Machine-to-machine authentication; no user involvement; client authenticates with its own ID and secret
  - **Device Code:** For devices without a browser (Smart TVs, CLI tools); user authorizes on a secondary device — this flow is abused in Device Code phishing
  - **Implicit Flow (Deprecated):** Access token returned directly in URL fragment; do not use; tokens exposed in browser history and referrer headers

- [ ] **OAuth Scopes:** Understand that scopes limit what the access token can do (e.g., `read:email`, `offline_access`, `openid`). Understand that `offline_access` grants a refresh token (persistent access). Know that consent screens show scopes — and that users routinely ignore them.

- [ ] **State Parameter:** Understand that the `state` parameter is an anti-CSRF mechanism — the client generates it, the AS reflects it back, and the client verifies it matches before accepting the code. Missing or predictable `state` is exploitable.

---

### Topic 4: OpenID Connect (OIDC) — Federated Identity — 🧠 Conceptual
[[Topic-4_OpenID-Connect|📁]]

> [!TIP]
> **Goal:** Understand how OIDC extends OAuth 2.0 to provide authentication (identity), not just authorization.

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — OIDC vs OAuth 2.0 (authorization vs authentication distinction, openid scope, ID Token, /userinfo endpoint), ID token claims (sub, iss, aud, exp, iat, nonce — know what each does and why it’s there), IdP discovery (/.well-known/openid-configuration as recon target), SSO model (IdP session vs application session), SAML vs OIDC (XML/enterprise vs JSON/modern, both are SSO, both are attacked differently). Deliverable: fetch the openid-configuration document from Google (accounts.google.com/.well-known/openid-configuration) and annotate each field.

- [ ] **OIDC vs OAuth 2.0:** Understand the critical distinction:
  - **OAuth 2.0** answers: _"Can this application access this resource on my behalf?"_ — it is about authorization
  - **OIDC** answers: _"Who is this user?"_ — it adds an authentication layer on top of OAuth 2.0
  - OIDC adds the `openid` scope, the **ID Token** (a JWT containing user identity claims), and the `/userinfo` endpoint

- [ ] **ID Token Claims:** Know the standard OIDC claims in the ID token:
  - `sub` — subject identifier (user's unique ID at the IdP)
  - `iss` — issuer (the Identity Provider's URL)
  - `aud` — audience (the client_id of the requesting application)
  - `exp` — expiration time
  - `iat` — issued at time
  - `nonce` — replay attack protection (client-generated, validated by client after receiving token)

- [ ] **Identity Provider (IdP) Discovery:** Understand the `/.well-known/openid-configuration` endpoint — a JSON document advertising all AS endpoints, supported algorithms, and public keys (JWKS URI). This is the first target in an OIDC reconnaissance.

- [ ] **Single Sign-On (SSO) Model:** Understand that OIDC enables SSO — a user authenticates once at the IdP (e.g., Azure AD, Google, Okta) and can access multiple applications (relying parties) without re-entering credentials. Understand how session management at the IdP level works (IdP session vs application session).

- [ ] **SAML vs OIDC:** Know that SAML (Security Assertion Markup Language) is the older XML-based SSO standard used in enterprise environments (Okta, ADFS). OIDC is the modern JSON/REST equivalent. Both are SSO protocols. Both are abused in different ways (SAML Response forgery vs JWT attacks).

---

### Topic 5: API Authentication Patterns — 🧠 Conceptual
[[Topic-5_API-Authentication-Patterns|📁]]

> [!TIP]
> **Goal:** Identify how different API authentication mechanisms work and where each fails.

> [!NOTE]
> ⏱️ **Time Bracket: 1 day** — API keys (authenticates the app not the person, risks: client-side JS exposure, Git commits, URL logging), Basic Auth (Base64 ≠ encrypted, only safe over TLS, legacy), Bearer tokens (whoever holds it wins — stolen token = stolen identity for its lifetime), mTLS (client cert + TLS, M2M authentication, complex to operate), service account keys vs OIDC workload identity (static key = critical finding vs ephemeral token = best practice). Deliverable: find an API key exposed in a public GitHub repo using a GitHub dork (educational exercise only).

- [ ] **API Keys:** Random strings passed in headers (`X-API-Key: ...`) or query parameters. Understand that API keys are **not user-authenticated** — they authenticate the application, not the person. Understand risks: keys embedded in client-side JS, mobile app binaries, or public Git repositories.

- [ ] **Basic Authentication:** Base64-encoded `username:password` in the `Authorization: Basic` header. Understand that Base64 is not encryption — the credentials are trivially decoded. Only safe over TLS. Legacy — avoid in modern APIs.

- [ ] **Bearer Tokens:** Tokens (JWTs or opaque) passed in `Authorization: Bearer <token>` header. The server trusts whoever holds the token — no additional proof of identity required. Understand the implication: a stolen Bearer token is as good as the user's credentials for its lifetime.

- [ ] **mTLS (Mutual TLS):** Client presents a certificate alongside the standard TLS handshake. The server validates the client certificate. Used in service-to-service APIs where both parties must prove identity. High-security, complex to operate.

- [ ] **Service Account Keys vs OIDC Workload Identity:** Understand that cloud service accounts can authenticate via static key files (risky — key can be stolen from disk, memory, or source) or via workload identity federation (ephemeral tokens, no long-lived secrets). Understand why static service account keys are a critical finding in cloud security assessments.

---

### Topic 6: Multi-Factor Authentication (MFA) Types & Weaknesses — 🧠 Conceptual
[[Topic-6_MFA-Types-and-Weaknesses|📁]]

> [!TIP]
> **Goal:** Understand MFA mechanisms and their security properties before encountering MFA bypass attacks.

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — MFA factor categories (know/have/are), TOTP (RFC 6238: HMAC-SHA1 + 30s window, phishable via AiTM relay — Evilginx2/Modlishka defeat it), FIDO2/WebAuthn/Passkeys (phishing-resistant: origin binding means a proxy domain fails the challenge — the ONLY MFA that defeats AiTM), SMS OTP weaknesses (SIM swapping, SS7 interception, malware stealers), MFA Fatigue/Push Bombing (repeated Approve prompts — mitigated by number matching). Deliverable: set up a TOTP account (Google Authenticator), extract the TOTP secret QR code URI, and document the HMAC-SHA1 calculation that generates a code.

- [ ] **MFA Factors:** Understand the three categories:
  - **Something I know:** Password, PIN, security question
  - **Something I have:** TOTP app (Authenticator), hardware key (YubiKey, FIDO2), SMS OTP, email OTP
  - **Something I am:** Biometrics (fingerprint, FaceID, iris scan)

- [ ] **TOTP (Time-Based One-Time Password):** Understand RFC 6238 — a shared secret + current 30-second time window is hashed (HMAC-SHA1) to generate a 6-digit code. Know that TOTP codes are **phishable** — an attacker can relay them in real time (AiTM attack). Know that TOTP is defeated by phishing proxies like Evilginx2/Modlishka.

- [ ] **FIDO2 / WebAuthn / Passkeys:** Understand that hardware keys and passkeys are **phishing-resistant** — they cryptographically bind the credential to the origin domain. An attacker who proxies the user to a fake domain cannot steal the FIDO2 assertion because the origin check fails. Understand why FIDO2/Passkeys are the only form of MFA that defeats AiTM phishing.

- [ ] **SMS OTP Weaknesses:** Understand that SMS is the weakest MFA:
  - SIM swapping — attacker social-engineers carrier into porting number
  - SS7 interception — telecom-level attack redirecting SMS
  - OTP phishing — user is tricked into reading the code to an attacker
  - Malware — SMS stealer apps on Android

- [ ] **MFA Fatigue (Push Bombing):** Understand that push-based MFA (Authenticator app showing Approve/Deny) is defeated by repeatedly sending push notifications until the user approves to stop the alerts. Mitigated by number matching (app asks user to match number from screen to push notification).

> [!NOTE]
> **Cross-Reference:** MFA bypass attacks (Evilginx2, push bombing, device code phishing) are covered in **Module 13** (System Hacking), **Module 20/25** (Cloud & Weaponization), and **Module 19** (Entra ID MFA conditional access bypass). The mechanism explains above make those attack descriptions immediately actionable.

---

### Topic 7: Zero Trust Architecture (ZTA) — 🧠 Conceptual
[[Topic-7_Zero-Trust-Architecture|📁]]

> [!TIP]
> **Goal:** Understand Zero Trust principles and how they fundamentally change security architecture from perimeter-based to identity-centric continuous verification.

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — Study the foundational Zero Trust principles that replace perimeter-based security: "Never Trust, Always Verify" (no implicit trust from network location), "Assume Breach" (design as if attackers are already inside), least privilege access (minimum permissions for minimum duration), explicit verification (authenticate/authorize using all available signals: user, device, location, behavior), and micro-segmentation (contain lateral movement through granular network boundaries). Understand NIST SP 800-207's three-component architecture: Policy Engine (makes access decisions), Policy Administrator (establishes communication paths), and Policy Enforcement Point (enforces connections at every access point). Explore the shift from network-centric security (firewalls, VLANs, "inside" vs "outside") to identity-centric continuous authentication where every request is individually verified. Compare Zero Trust Network Access (ZTNA) vs traditional VPNs, study Software-Defined Perimeter (SDP) patterns, and examine Google's BeyondCorp model. Deliverable: diagram a traditional perimeter model versus a Zero Trust model, annotating where each attack vector exists and how threat containment differs.
- [ ] **Never Trust, Always Verify:** Master the core principle — no implicit trust based on network location (internal ≠ trusted). Every access attempt requires explicit verification regardless of origin. *Security angle: eliminates the traditional "castle-and-moat" assumption where lateral movement is easy once inside.*
- [ ] **Assume Breach:** Design as if attackers are already inside the perimeter. Architecture must contain damage and prevent persistence even after initial compromise. *Security angle: shifts defensive posture from "prevent entry" to "contain impact and detect anomalies."*
- [ ] **Least Privilege Access:** Grant minimum necessary permissions for minimum necessary duration. Time-bound access tokens replace persistent credentials. *Security angle: reduces credential theft value — stolen tokens expire quickly and have narrow scope.*
- [ ] **Verify Explicitly:** Authenticate and authorize based on all available data points (user identity, device health, location, behavior anomalies, real-time threat intel) — not just username/password. *Security angle: stolen credentials alone insufficient for access; device posture and context also required.*
- [ ] **Micro-Segmentation:** Segment networks and applications at granular levels (per-workload, per-application) to contain lateral movement. *Security angle: compromised workstation cannot pivot freely; each connection requires fresh authentication through Policy Enforcement Points (PEPs).*
- [ ] **NIST SP 800-207 Zero Trust Architecture:** Understand the three-component model: **Policy Engine (PE)** makes access decisions based on policy and trust signals; **Policy Administrator (PA)** establishes/shuts down communication paths between subjects and resources; **Policy Enforcement Point (PEP)** enables, monitors, and terminates connections (deployed at every access point). *Security angle: centralized policy engine prevents inconsistent enforcement; PEPs cannot be bypassed without detection.*
- [ ] **Identity as the New Perimeter:** Understand that ZTA shifts security from **network-centric** (firewalls, VLANs, "inside" vs "outside") to **identity-centric** (who you are, what device you're using, what you're trying to access, from where, and when). Every request is authenticated and authorized individually. *Security angle: network location no longer conveys trust — VPN access does not equal "trusted" status.*
- [ ] **Continuous Assessment & Adaptive Trust:** ZTA continuously evaluates user identity strength, device health/compliance posture, location/network context, behavioral anomalies (impossible travel, unusual access patterns), and real-time threat intelligence. Trust scores adjust dynamically — access can be revoked mid-session. *Security angle: compromised session detected and terminated when behavior deviates from baseline.*
- [ ] **Zero Trust vs Traditional Perimeter Security:** Master the architectural shift: Traditional perimeter trusts anything inside (easy lateral movement, network-based access control, VPN grants broad network access). Zero Trust trusts nothing by default (identity-based per-request authorization, heavily restricted lateral movement through micro-segmentation, ZTNA grants app-level access only with no network visibility). *Security angle: breach of perimeter ≠ breach of all systems; containment is architectural, not procedural.*
- [ ] **Software-Defined Perimeter (SDP):** Pre-authentication isolation where resources remain invisible until identity is verified. Single Packet Authorization (SPA) reveals services only after cryptographic proof of identity. *Security angle: port scanning reveals nothing; services respond only to authenticated clients.*
- [ ] **Zero Trust Network Access (ZTNA) vs VPN:** **VPN** grants broad network access (once in, you're "inside" the trusted zone). **ZTNA** grants application-level access only with no network visibility or lateral movement capability. ZTNA brokers include Zscaler Private Access (ZPA), Cloudflare Access, Palo Alto Prisma Access. *Security angle: ZTNA-connected compromised device cannot pivot to other systems; access limited to explicitly granted applications.*
- [ ] **BeyondCorp Model (Google):** No privileged corporate network; all access via identity-aware proxies; device inventory and posture checks enforced; context-aware access policies adjust dynamically. *Security angle: employee laptop on coffee shop WiFi receives same zero-trust treatment as one on corporate network — location conveys no privilege.*
- [ ] **ZTA Components in Practice:** **Identity Provider (IdP)** (Okta, Azure AD, Ping Identity) provides central authentication. **Device Management (MDM/UEM)** (Intune, Jamf, Workspace ONE) enforces device compliance. **Conditional Access Policies** enforce dynamic rules (e.g., MFA required from unknown locations, block unmanaged devices). **Micro-Segmentation Tools** (Illumio, VMware NSX, Guardicore) prevent lateral movement at network level. **SIEM/SOAR Integration** feeds continuous monitoring into trust decisions. *Security angle: defense-in-depth through policy orchestration across identity, device, network, and monitoring layers.*
- [ ] **Practical Red Team Implications of Zero Trust:** No "internal network" assumption (compromised workstation ≠ network access; every connection requires fresh authentication). Lateral movement harder (micro-segmentation blocks RDP/SMB pivots; must use application access paths). API calls authenticated (no "trusted service account" bypass). Device posture matters (unmanaged/non-compliant devices blocked even with valid credentials). Session hijacking limited (continuous verification detects location change/impossible travel). Attack surface shifts to identity compromise (phishing-resistant MFA bypass, token theft, consent grants, API abuse). *Security lesson: ZTA doesn't prevent initial compromise — it prevents lateral movement, privilege escalation, and persistence.*
- [ ] **Zero Trust Maturity Awareness:** Traditional (perimeter-based, flat networks, implicit trust) → Initial (basic identity/device management, some segmentation) → Advanced (comprehensive ZTNA, continuous monitoring, adaptive policies) → Optimal (fully automated policy enforcement, AI-driven anomaly detection, assumed breach posture). *Security angle: understand where current environment sits on maturity spectrum to identify trust boundaries attackers can exploit.*
- [ ] **Common Zero Trust Myths:** Zero Trust is not a single product (it's an architecture); does not eliminate VPNs entirely (hybrid approaches common during transition); does not make systems unhackable (reduces attack surface and blast radius, doesn't eliminate risk); applies at any scale (not enterprise-only). *Security lesson: ZTA is a design principle, not a checklist — implementations vary widely in rigor.*

> [!NOTE]
> **Attacker Perspective:** Zero Trust doesn't prevent initial compromise (phishing, stolen credentials still work). It prevents **lateral movement, privilege escalation, and persistence**. As a red teamer, you must understand ZTA controls to identify where they fail:
> - Weak conditional access policies (MFA not enforced everywhere)
> - Over-privileged service principals (cloud workload identities with excessive permissions)
> - Trust boundaries that still exist (admin jump boxes, legacy systems exempt from ZTA)
> - API tokens with long lifetimes and broad scopes (bearer tokens cached in memory/disk)
> - Device compliance bypass (rooted/jailbroken devices not detected)

> [!NOTE]
> **Cross-Reference:**
> - **Module 19 (Entra ID & M365 Security):** Covers Conditional Access policies, device compliance, privileged identity management — Zero Trust implementation in Azure
> - **Module 20 (AWS Security):** IAM policies, service control policies, VPC endpoints — Zero Trust in AWS
> - **Module 25 (Cloud Red Team Ops):** Covers attacking Zero Trust implementations (token theft, device compliance bypass, conditional access evasion)

---

### Lab Progression (Module 06: Authentication Standards)

| Level | Task | Deliverable |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| 1 | Decode a JWT from any login response using jwt.io — identify all claims and algorithm | Annotated JWT breakdown document |
| 2 | Set up a local OAuth 2.0 lab using Keycloak — complete the Authorization Code flow and capture every HTTP exchange | HTTP exchange log with step-by-step annotations |
| 3 | Configure a TOTP-enabled account; extract the TOTP secret; simulate OTP theft in a lab MFA relay scenario | Lab notes documenting the attack surface |
| 4 | Generate and examine an ID token — verify issuer, audience, expiry, and signature using the JWKS URI | Validation script + analysis notes |
| 5 | Build a local Flask API secured with JWT — intentionally break it three ways (alg:none, expired token accepted, weak HMAC secret) and document each | Broken API code + analysis report |

### Auth Standards Lab Practice Guidance

> [!NOTE]
> Labs are ordered **easiest first**. Check the lock icon on TryHackMe rooms, since free and premium status changes.

#### Hosted Labs *(No Setup)*

| Topic | Where to practice |
| --- | --- |
| Passwords, brute force, 2FA, session bugs | **[PortSwigger Authentication labs](https://portswigger.net/web-security/authentication)**: free, with Apprentice and Practitioner levels. Start here. |
| OAuth 2.0 and OIDC flaws | **[PortSwigger OAuth labs](https://portswigger.net/web-security/oauth)**: covers `redirect_uri` abuse, missing `state`, and implicit-flow mistakes. |
| JWT attacks | **[PortSwigger JWT labs](https://portswigger.net/web-security/jwt)**: `alg: none`, weak secrets, header injection, and key confusion. |
| Understanding the flows | **[OAuth 2.0 Playground](https://www.oauth.com/playground/)** and **[jwt.io](https://jwt.io/)**: step through a real authorization code flow and decode tokens by hand. |
| Mixed CTF auth challenges | **Root-Me** (JSON Web Token challenges), **picoCTF** (Web Exploitation), and **Hacker101 CTF**. |
| Guided rooms | **TryHackMe**: *Authentication Bypass*, *Broken Authentication*, *JWT Security*, *OAuth Vulnerabilities* *(skip any that are locked)*. |
| Extra practice | **PentesterLab** (free JWT exercises) and **HTB Academy** (authentication-related modules; check which sections are free). |

#### Local Tools on Your Fedora Machine

```bash
# Juice Shop: has JWT, broken auth and password challenges
podman run -d --name juice -p 3000:3000 docker.io/bkimminich/juice-shop

# WebGoat: includes JWT lessons
podman run -d --name webgoat -p 8080:8080 docker.io/webgoat/webgoat

# JWT tooling
pip install --user pyjwt jwt_tool
sudo dnf install hashcat john
```

- **Burp JWT Editor extension:** install it from the BApp Store to edit and re-sign tokens in Repeater.
- **Crack a weak JWT secret:** make your own HS256 token with a weak secret, then crack it with `hashcat -m 16500` and `rockyou.txt`.
- **Build a mini auth app:** write a small Flask or Node app with login, cookie sessions, and JWT. Break it with Burp, then fix it — this is the lab that makes it stick.
- **Run your own identity provider:** start **Keycloak** with `podman` and put a test app behind it, so you can watch a real OAuth/OIDC flow in Burp and Wireshark.
- **Cookie flags:** check `HttpOnly`, `Secure`, and `SameSite` in DevTools on your own apps.

#### Suggested Order

1. **PortSwigger Authentication Apprentice labs**, with the **OAuth 2.0 Playground** to learn the flow.
2. Decode tokens in **jwt.io** and **CyberChef**, then do the **PortSwigger JWT Apprentice labs**.
3. **PortSwigger OAuth labs**, following `redirect_uri`, `state`, and `code` in Burp.
4. **Juice Shop** auth and JWT challenges, then the **TryHackMe** rooms as a gap check.
5. Build and break your own **Flask or Keycloak** lab, then do the **Practitioner** labs.

#### Per Lab

- Write a short note: the flaw, the payload, and the fix.
- Keep your scripts (JWT forging, brute force against your own app) in the repo as **Proof Gate** material. **Don't commit real tokens or secrets.**

> [!WARNING]
> **Don't do these yet:**
> - Skip **SAML** and **Kerberos** attacks until the web-based ones feel easy.
> - **Don't build your own auth system** for anything real. Use these labs to break things and learn the fixes.
> - Only test your own apps and the labs above — **never** real login systems.

> [!IMPORTANT]
> **Move-On Gate:** I can explain the difference between a session cookie, an opaque access token, and a JWT. I can trace the OAuth 2.0 Authorization Code flow step-by-step. I can decode a JWT and identify what is and is not protected. I can explain why FIDO2 defeats phishing but TOTP does not.

> [!TIP]
> **Next Step — Theory to Practice:** Module 06 is the concepts layer. **Module 07 & Module 15** are where I apply these concepts live: intercepting session cookies in Burp Suite, analyzing JWT security attributes, and testing cookie flags against OWASP Juice Shop. Complete Module 06 first, then subsequent modules will feel like applying knowledge I already have rather than learning new material.

---

### 🏆 Stage 1 Capstone Project

**Build a Small Enterprise Lab and Document the Full Architecture**

Using my virtualization platform, build a lab environment containing:

- [ ] **1 Windows Server** (Domain Controller with Active Directory)
- [ ] **1 Linux Server** (web server or DNS server)
- [ ] **1 Windows Workstation** (domain-joined)
- [ ] **1 Kali Linux** attack machine
- [ ] **1 pfSense/OPNsense firewall** segmenting the network

**Deliverables:**

- [ ] Network topology diagram (draw.io/Excalidraw) showing all VMs, IPs, subnets, and firewall rules
- [ ] Build guide documenting every installation and configuration step (reproducible by someone else)
- [ ] Security baseline report: what services are running, what ports are open, what logging is enabled
- [ ] All documentation committed to my private Git repository

> [!IMPORTANT]
> **Capstone Gate:** My lab must be fully operational, documented, and reproducible. A peer should be able to rebuild it from my guide alone.

---

### 🧭 Stage 1 Reflection & Competency Check

- [ ] **Reflection:** What foundational concept felt weakest: OS internals, Linux, Windows, networking, programming, or cryptography?
- [ ] **Reflection:** Which lab failure taught you the most, and how did I debug it?
- [ ] **Competency:** Can I rebuild the lab from documentation without relying on memory?
- [ ] **Competency:** Can I explain the network path, authentication flow, and logging sources in my lab?
- [ ] **Competency:** Can I troubleshoot a broken service using logs, packet captures, and command-line tools?

> [!IMPORTANT]
> **Stage Completion Gate:** Move to Stage 2 only when I can operate my lab independently, explain each major component, and produce professional notes for every configuration decision.

---

---

## Module 07: Web Technology Fundamentals
[[Module-07_Web-Technology-Fundamentals|📁]]

> [!NOTE]
> **📚 Recommended Books for This Module**
> - 🔴 `The Tangled Web` — Deep dive into how browsers and HTTP work; directly explains why web vulnerabilities exist
> - 🟡 `Foundations of Information Security - Jason Andress` — Session, cookie, and auth fundamentals chapter

> [!IMPORTANT]
> **Why This Exists Here:** Stage 3 teaches session hijacking (Module 15), while Stage 2/4 teaches sniffing HTTP credentials (Module 23) and web-based pretexting (Module 24) — all requiring solid web fundamentals. I cannot understand session hijacking or web exploitation without first understanding what a session IS. This module bridges that gap. Complete it before proceeding to Stage 2.

> [!NOTE]
> **Prerequisite: Module 06 Required for Lab Work.** Module 07 (Cookies, Sessions & Tokens) applies the concepts taught in Module 06 (Authentication Standards). If I skipped Module 06, return to it before starting hands-on labs — cookie security attributes, session fixation mechanics, and JWT structure require that foundation.

> [!TIP]
> ⏱️ **Module 07 Total Time Budget: 1–1.5 weeks**
> Topic 1 (HTTP): 2 days | Topic 2 (Cookies/Sessions/Tokens): 2 days | Topic 3 (SOP/CORS/Headers): 1–2 days | Topic 4 (Web Auth Patterns): 1 day | Topic 5 (REST/Modern Web): 2 days | Labs (Burp Suite + Juice Shop): 3–4 days.
> The labs are non-negotiable. You cannot learn Burp Suite by reading about it. Intercept every request type, modify a cookie, replay a JWT, and test CSP headers before you call this module complete.

_Understand the web from the ground up — how browsers communicate with servers, how state is maintained, how identity is established, and where attackers look for weaknesses. This is the “what is being attacked” context that makes Stage 2 make sense._

> [!IMPORTANT]
> **⚡ Pre-Flight Checklist — Complete BEFORE Topic 1:**
> - [ ] Install **[Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)** and configure my browser to proxy through `127.0.0.1:8080`. Intercept one HTTP request before reading any further.
> - [ ] Install **Docker** (`sudo apt install docker.io`) and run OWASP Juice Shop: `docker run -d -p 3000:3000 bkimminich/juice-shop`. Verify I can access `http://localhost:3000`.
> - [ ] Install the **Wappalyzer** browser extension (Firefox/Chrome) to fingerprint technology stacks on any site.
> These tools are not optional. Every lab in Module 07 requires Burp Suite. I am not learning concepts to describe them — I am learning to observe them in live traffic.

### Topic 1: HTTP — The Protocol of the Web — 🧠 Conceptual
[[Topic-1_HTTP-The-Protocol-of-the-Web|📁]]

> [!TIP]
> **Goal:** Understand every component of an HTTP request and response before I attempt to intercept or manipulate one.

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: HTTP request anatomy (request line, headers, body), HTTP methods (GET/POST/PUT/PATCH/DELETE/OPTIONS/HEAD — security implication of each), status codes (200/201/204/301-302/400/401/403/404/500 — what each reveals), HTTPS=HTTP+TLS (what TLS protects vs doesn’t). Day 2: HTTP headers as attack surface (Host header injection, X-Forwarded-For spoofing, Referer leakage, Content-Type sniffing), HTTP/2 and HTTP/3/QUIC (0-RTT replayability, proxy blind spots), SIP/VoIP and MQTT awareness. Deliverable: capture and fully annotate 10 different HTTP requests from real sites in Burp Suite.

- [ ] **HTTP Request Anatomy:** Understand the structure of an HTTP request — **request line (method, URI, HTTP version)**, **headers (Host, User-Agent, Content-Type, Authorization, Cookie)**, and **body** (for POST/PUT). Know that HTTP is a **stateless, text-based, application-layer protocol** running over TCP (port 80) or TLS (port 443).

- [ ] **HTTP Methods:** Know the semantic purpose and security implications of each method:
  - **`GET`** — Retrieves data from a server; parameters are often visible in the URL; should not modify server state (no side effects).
  - **`HEAD`** — Similar to `GET` but returns only response headers, without the response body; useful for checking resource availability, server information, and reconnaissance.
  - **`POST`** — Submits data to a server, typically through the request body; commonly used to create resources, submit forms, or trigger server-side actions.
  - **`PUT`** — Creates or completely replaces a resource at a specified URL; generally replaces the entire resource representation.
  - **`PATCH`** — Partially updates an existing resource without replacing the entire resource.
  - **`DELETE`** — Requests the removal of a specified resource; requires proper authorization controls.
  - **`OPTIONS`** — Requests information about the communication options supported by a server or resource; can reveal allowed HTTP methods and is commonly used for CORS preflight requests.
  - **`TRACE`** — Performs a diagnostic loopback test; the server echoes the received request back to the client. Can potentially expose sensitive information in request headers and may contribute to Cross-Site Tracing (XST) risks.
  - **`CONNECT`** — Establishes a tunnel between the client and server, commonly used by HTTP proxies to create HTTPS connections. Misconfigured proxies may allow unauthorized tunneling to internal services.
  - **`QUERY`** — Allows clients to send a query to a resource using a request body. Defined in RFC 9660; useful when a query is too complex or large to fit conveniently in a `GET` URL. Not widely supported by traditional web servers.

- [ ] **HTTP Status Codes:** Learn the security-relevant status codes:
  - `200 OK`, `201 Created`, `204 No Content` — success states
  - `301/302 Redirect` — redirect chains (relevant to open redirect attacks)
  - `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` — access control indicators
  - `500 Internal Server Error` — error disclosure (stack traces, paths, tech stack)

- [ ] **HTTPS and TLS:** Understand that HTTPS = HTTP over TLS. Know that TLS provides **confidentiality (encryption), integrity (MAC), and authentication (certificates)**. Understand that HTTPS does NOT prevent XSS, SQLi, CSRF, or business logic flaws — it only protects data in transit.

- [ ] **HTTP Headers as Attack Surface:** Understand security-relevant headers:
  - **Host header injection** — attacker-controlled host header can redirect password reset links
  - **X-Forwarded-For** — used for IP tracking; easily spoofed
  - **Referer** — leaks navigation history; can expose sensitive URLs
  - **Content-Type** — server trust in declared MIME type leads to content sniffing attacks

- [ ] **HTTP/2 and HTTP/3 / QUIC:** HTTP/2 uses **multiplexed binary frames over TCP**. HTTP/3 runs over **QUIC** (UDP 443) with mandatory TLS 1.3 and **0-RTT resumption**. *Security angle: 0-RTT data is replayable (re-executes non-idempotent requests); most proxies fall back silently and miss HTTP/3 endpoints. Wireshark shows QUIC on UDP 443 — needs SSLKEYLOGFILE to decrypt.*

- [ ] **SIP & VoIP Fundamentals:** Application-layer signaling protocol for voice/video sessions. User Agents communicate via a SIP Proxy/Registrar (UDP/TCP 5060, TLS 5061); RTP carries media. Key methods: `REGISTER`, `INVITE`, `ACK`, `BYE`. *Security angle: unauthenticated deployments = enumeration, registration hijacking, toll fraud, RTP injection. Tools: SIPVicious, `sippts`. Full: Shelf S09.*

- [ ] **MQTT (Message Queuing Telemetry Transport):** Lightweight **pub/sub** IoT messaging protocol. Broker (Mosquitto, HiveMQ, AWS IoT Core) routes messages by topic. Runs TCP 1883 (plaintext) or TCP 8883 (TLS). *Security angle: many brokers allow anonymous connect with no TLS — `mosquitto_sub -h <target> -t '#' -v` dumps all device telemetry; wildcard publish = command injection to field devices. Tools: `mqtt-pwn`, MQTT Explorer. Full exploitation: Stage-5 Module 28.*

---

### Topic 2: Cookies, Sessions & Tokens — 🧠 Conceptual
[[Topic-2_Cookies-Sessions-and-Tokens|📁]]

> [!TIP]
> **Goal:** Understand how web applications maintain state — because this is exactly what session hijacking attacks target.

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — The statelessness problem (why cookies exist), cookie mechanics (Set-Cookie header, key-value pair, cookie attributes: Secure/HttpOnly/SameSite/Domain/Path/Max-Age — know what each absence enables an attacker to do), server-side session management (session record in DB/Redis, session ID lookup flow, attacker goal = steal or predict), session ID security requirements (128-bit, cryptographically random, HTTPS-only, HttpOnly, invalidated on logout), JWTs (Header.Payload.Signature, payload is readable, signature validates integrity, alg:none and weak secret flaws), token storage trade-offs (localStorage = XSS-vulnerable, HttpOnly cookies = CSRF-risk, best practice = HttpOnly + SameSite). Deliverable: inspect session cookies in Burp Suite on OWASP Juice Shop and document every attribute gap.

- [ ] **The Statelessness Problem:** Understand that HTTP is inherently stateless — each request is independent. Web applications use cookies, sessions, or tokens to "remember" authenticated users across requests.

- [ ] **Cookies:**
  - A cookie is a **key-value pair** set by the server via the `Set-Cookie` header, stored in the browser, and automatically sent back in every subsequent request via the `Cookie` header
  - **Cookie Attributes** (critical for security):
    - `Secure` — cookie only transmitted over HTTPS; prevents cleartext interception
    - `HttpOnly` — cookie not accessible from JavaScript; prevents XSS-based theft
    - `SameSite=Strict/Lax/None` — controls cross-site sending; prevents CSRF
    - `Domain` and `Path` — scoping controls for which requests the cookie accompanies
    - `Expires/Max-Age` — persistence duration

- [ ] **Session Management:** Understand the server-side session model:
  1. User authenticates; server creates a **session record** (stored in memory, database, or Redis)
  2. Server sends a **session ID cookie** (random, unpredictable value) to the browser
  3. Browser sends session ID with every request; server looks up the session record
  4. **Attacker goal:** steal or predict the session ID to impersonate the user (session hijacking)

- [ ] **Session ID Security Requirements:** A secure session ID must be:
  - **Cryptographically random** — not predictable from sequence numbers or timestamps
  - **Sufficiently long** — at least 128 bits of entropy
  - **Transmitted only over HTTPS** (Secure flag)
  - **Inaccessible to JavaScript** (HttpOnly flag)
  - **Invalidated on logout** — server must destroy the session record

- [ ] **JSON Web Tokens (JWTs):** Understand the stateless alternative to sessions:
  - JWT = **Header.Payload.Signature** (Base64url-encoded, dot-separated)
  - The **payload** contains **claims** (user ID, roles, expiry time) — readable by anyone
  - The **signature** proves the token was issued by the server (using HMAC-SHA256 or RSA)
  - **Security flaws:** `alg: none` attack (server accepts unsigned tokens), weak secret keys, missing expiry validation, sensitive data in payload (readable in cleartext)

- [ ] **Token Storage Trade-offs:** Understand where tokens/sessions can be stored and the implications:
  - `localStorage` / `sessionStorage` — accessible to JavaScript → vulnerable to XSS
  - `HttpOnly cookies` — not accessible to JavaScript → XSS-safe, but CSRF risk
  - **Best practice:** HttpOnly + SameSite cookies for session storage

---

### Topic 3: Same-Origin Policy, CORS & Web Security Headers — 🧠 Conceptual
[[Topic-3_SOP-CORS-and-Security-Headers|📁]]

> [!TIP]
> **Goal:** Understand the browser's core security boundary — and why attackers work so hard to bypass it.

> [!NOTE]
> ⏱️ **Time Bracket: 1–2 days** — Same-Origin Policy (scheme+hostname+port all must match, blocks JS from reading cross-origin responses, allows sending cross-origin requests), CORS (Access-Control-Allow-Origin, wildcard + credentials danger, OPTIONS preflight, Origin reflection misconfig), Security headers table (CSP/X-Frame-Options/HSTS/X-Content-Type-Options/Referrer-Policy/Permissions-Policy — know what each missing header enables), CSP deep-dive (default-src, nonce-based scripts, unsafe-inline/unsafe-eval weaknesses, bypass techniques: JSONP/open redirects/CDN). Deliverable: run securityheaders.com on 5 real websites and score their header configurations.

- [ ] **Same-Origin Policy (SOP):** The SOP is the browser's foundational security boundary. It prevents JavaScript from one origin reading responses from a different origin. An **origin** is defined as: `scheme + hostname + port` (e.g., `https://example.com:443`). Any difference = different origin.
  - SOP **allows** cross-origin _requests_ to be sent (e.g., forms, image loads)
  - SOP **blocks** JavaScript from _reading_ cross-origin responses
  - **Impact:** Without SOP, a malicious site could read my banking portal's response using my session cookie

- [ ] **Cross-Origin Resource Sharing (CORS):** CORS is a server-side mechanism that **relaxes SOP** for specific trusted origins. Understand:
  - `Access-Control-Allow-Origin: https://trusted.com` — explicitly permits a specific origin
  - `Access-Control-Allow-Origin: *` — permits any origin (dangerous with credentials)
  - `Access-Control-Allow-Credentials: true` — must NOT be combined with wildcard origin
  - **Pre-flight requests** — browser sends `OPTIONS` first for non-simple requests to check CORS policy
  - **Misconfiguration:** Reflecting the `Origin` header without validation, or trusting `null` origin

- [ ] **Security Response Headers:** Know what each header does and how its absence creates vulnerabilities:

| Header | Purpose | Missing = Risk |
| ---------------------------------- | ----------------------------------- | ---------------------------- |
| `Content-Security-Policy (CSP)` | Restricts which scripts can execute | XSS attacks succeed |
| `X-Frame-Options: DENY` | Prevents iframe embedding | Clickjacking attacks |
| `Strict-Transport-Security (HSTS)` | Forces HTTPS | SSL stripping MITM |
| `X-Content-Type-Options: nosniff` | Prevents MIME sniffing | Content injection |
| `Referrer-Policy` | Controls Referer header leakage | URL parameter leakage |
| `Permissions-Policy` | Restricts browser API access | Fingerprinting, camera abuse |

- [ ] **CSP Deep-Dive:** Content Security Policy is the most powerful XSS defense available. Know:
  - `default-src 'self'` — only load resources from same origin
  - `script-src 'nonce-xyz'` — only execute scripts with a specific nonce value
  - `unsafe-inline` and `unsafe-eval` — dangerous directives that weaken CSP significantly
  - CSP bypass techniques: JSONP callbacks, open redirects, trusted CDN abuse

---

### Topic 4: Web Authentication Patterns — 🧠 Conceptual
[[Topic-4_Web-Authentication-Patterns|📁]]

> [!TIP]
> **Goal:** Know how web applications prove identity — attackers break authentication by understanding exactly how these mechanisms work.

> [!NOTE]
> ⏱️ **Time Bracket: 1 day** — HTTP Basic Auth (Base64 is not encryption, cleartext over HTTP), form-based auth lifecycle (POST → bcrypt compare → session → cookie, attack vectors: credential stuffing/SQLi/timing), MFA factor categories and TOTP mechanics (HMAC-SHA1 + 30s window), OAuth 2.0 flow awareness (full treatment in Module 06 Topic 3), API keys/Bearer tokens (hardcoded in source, logged in URL, stolen = impersonation), password storage (full treatment in Module 05 Topic 4). Deliverable: log into OWASP Juice Shop and trace the full POST request → session cookie flow in Burp Suite.

- [ ] **HTTP Basic Authentication:** Username:password encoded in Base64, sent in `Authorization: Basic` header. No encryption by default — completely insecure without HTTPS. Server validates against stored credentials.

- [ ] **Form-Based Authentication (Username + Password):** The dominant web pattern:
  1. User submits credentials via HTML form (POST request)
  2. Server validates credentials against database (bcrypt/scrypt/Argon2 hash comparison)
  3. Server creates session, sets session cookie
  4. All subsequent requests authenticated via session cookie
  - Attack vectors: password spraying, credential stuffing, SQL injection in login form, session fixation, timing attacks on hash comparison

- [ ] **Multi-Factor Authentication (MFA):** Know the three factor categories — something you **know** (password), something you **have** (TOTP app, SMS, hardware key), something you **are** (biometrics). Know that SMS-based MFA is vulnerable to SIM swapping. Understand TOTP (Time-based One-Time Password) — HMAC of shared secret + timestamp truncated to 6 digits.

- [ ] **OAuth 2.0 Flow Awareness (Foundational):** OAuth 2.0 Authorization Code Flow is covered in full depth in **Module 06 Topic 3: OAuth 2.0 — Delegated Authorization**. Review it before proceeding to Stage 3 API Security (Module 17) where it is exploited.

- [ ] **API Keys & Bearer Tokens:** Used in API authentication. Sent in `Authorization: Bearer <token>` header or as URL parameters. Key risks: hardcoded in source code, committed to Git repositories, logged in access logs, transmitted in URL (logged by proxies).

- [ ] **Password Storage (Server Side):** bcrypt, scrypt, and Argon2id password hashing — including salt, work factor, and rainbow table resistance — are covered in full in **Module 05 Topic 4: Data at Rest & Password Security**. Review that section for the complete treatment.

---

### Topic 5: REST APIs, JSON & Modern Web Architecture — 🧠 Conceptual
[[Topic-5_REST-APIs-JSON-and-Modern-Architecture|📁]]

> [!TIP]
> **Goal:** Understand the modern web architecture that most applications are built on — critical for Stage 2 enumeration and Stage 3 API security.

> [!NOTE]
> ⏱️ **Time Bracket: 2 days** — Day 1: REST API principles (CRUD operations, stateless request/response, resource URLs), JSON structure (objects, arrays, nesting, type confusion relevance), API versioning (/api/v1/ vs /api/v2/ — older versions = weaker controls), content negotiation (Content-Type/Accept header differences revealing different server behavior). Day 2: Modern web architecture patterns (SPAs, microservices, API gateways — bypass by targeting internal service endpoints directly, reverse proxies vs forward proxies, service mesh and mTLS east-west traffic, zero trust architecture and why inside ≠ trusted), proxy tools (Burp Suite/OWASP ZAP as HTTP MITM). Deliverable: write a Python script that authenticates to OWASP Juice Shop via the REST API and makes an authenticated API call.

- [ ] **REST API Principles:** Representational State Transfer uses standard HTTP methods to perform CRUD operations on resources. Resources are identified by URLs. REST APIs are stateless — each request must contain full authentication context. Understand:
  - `GET /api/users/42` — retrieve user 42
  - `POST /api/users` — create a new user
  - `PUT /api/users/42` — replace user 42 entirely
  - `PATCH /api/users/42` — update specific fields of user 42
  - `DELETE /api/users/42` — delete user 42

- [ ] **JSON Structure:** JSON (JavaScript Object Notation) is the dominant data format for APIs. Know:
  - Objects: `{"key": "value", "number": 42, "bool": true}`
  - Arrays: `["item1", "item2", {"nested": "object"}]`
  - Null values, nesting, and data types (string, number, boolean, null, array, object)
  - Security relevance: JSON injection, prototype pollution, type confusion attacks

- [ ] **API Versioning & Endpoints:** APIs use versioning (`/api/v1/`, `/api/v2/`) — older versions may have weaker controls. Understand that endpoint enumeration (discovering hidden API paths) is a core Stage 2 recon technique.

- [ ] **Content Negotiation:** APIs declare content types via `Content-Type` and `Accept` headers. A server may respond differently to `application/json` vs `text/html` requests — useful for recon and for bypassing input validation that only applies to web form submissions.

- [ ] **Modern Web Architecture Patterns:**
  - **Single Page Applications (SPAs):** React/Vue/Angular apps that handle routing client-side. Authentication uses tokens (JWTs) stored in localStorage or cookies.
  - **Microservices:** Applications split into small services communicating via internal APIs — internal APIs may have weaker authentication than external-facing ones
  - **API Gateways:** Proxy all external API traffic — rate limiting, authentication, and input validation applied here. Bypass = directly targeting internal service endpoints
  - **Reverse Proxy:** Sits in front of backend servers — the client sees only the proxy's IP. Used for load balancing, SSL termination, WAF, and caching (nginx, HAProxy, AWS ALB). **Security implication:** The real backend IP is hidden, but misconfigurations (exposed `/server-status`, `X-Forwarded-For` trust) can leak it or allow IP spoofing.
  - **Forward Proxy:** Sits in front of **clients**, proxying outbound requests on their behalf — clients are configured to route through it. Corporate environments use forward proxies for content filtering, logging, and TLS inspection (MITM with a trusted internal CA cert installed on endpoints). **Security implication:** Forward proxies see all employee traffic including decrypted HTTPS — a compromised proxy is a full network MITM position. Attackers abuse misconfigured forward proxies to pivot (`CONNECT` method abuse), bypass firewall egress controls, or exfiltrate data via allowed outbound ports (TCP 80/443).
  - **Service Mesh:** A dedicated infrastructure layer that handles **service-to-service communication** in microservice environments (Istio, Linkerd, Consul Connect). Every service gets a **sidecar proxy** (Envoy) that intercepts all inbound and outbound traffic. Provides: mTLS between services (zero-trust east-west encryption), observability (traces, metrics, access logs), and policy enforcement (which service can call which). **Security implications:** A compromised sidecar or misconfigured mesh policy allows lateral movement between services that appears as legitimate internal traffic. Service mesh audit logs are a detection source for container-level lateral movement. Attack surface: mesh control plane (Istiod API server), mTLS certificate issuance, and RBAC policies that allow service impersonation.
  - **Zero Trust Architecture:** A security model where **no network location is inherently trusted** — every access request is authenticated, authorized, and encrypted regardless of whether it originates inside or outside the corporate network perimeter. Core principles: **verify explicitly** (authenticate and authorize every request using all available signals — identity, device health, location, risk), **use least privilege** (just-in-time and just-enough-access), **assume breach** (minimize blast radius, segment access, monitor everything). Implementation components: Identity Provider (IdP), device compliance enforcement (MDM), network micro-segmentation, and continuous access evaluation. **Why it matters offensively:** Zero trust environments eliminate the "inside = trusted" assumption that lateral movement relies on — an attacker who gains a foothold cannot freely access other services. Attackers must compromise valid identity tokens or device certificates rather than just pivoting via IP connectivity. Common bypass: steal a valid access token with broad scope, abuse a misconfigured policy exception, or compromise an IdP.

- [ ] **Proxy Tools Awareness:** Understand that tools like **Burp Suite** and **OWASP ZAP** act as HTTP proxies sitting between my browser and the web server, capturing and allowing modification of every request and response. This is the primary tool for Stage 3 web security work.

---

### Lab Progression (Module 07: Web Technology Fundamentals)

> [!TIP]
> **Goal:** Build practical web layer familiarity before any offensive work begins.

| Level | Task | Deliverable |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| 1 | Install Burp Suite Community; configure browser proxy; capture 10 different HTTP requests from real websites and annotate each request/response with method, headers, status code, and body | Annotated HTTP capture log in Markdown |
| 2 | Using Burp Repeater, manually modify a cookie value and observe the server response; replay a GET request as a POST and document the difference | Lab notes with screenshots showing request modification |
| 3 | Set up OWASP Juice Shop (Docker); use browser DevTools to inspect session cookies; identify HttpOnly/Secure/SameSite flags on each cookie; document what each flag's absence allows | Cookie security analysis report |
| 4 | Write a Python script using the `requests` library that: logs into Juice Shop, captures the session cookie, and makes an authenticated API call to retrieve a resource | Working Python script committed to Git |
| 5 | Using Burp, capture a JWT from Juice Shop; decode the payload (base64); document what claims it contains; attempt the `alg: none` bypass and document whether it succeeds | JWT analysis notes with decoded payload and bypass attempt |

### Web Security Lab Practice Guidance

> [!NOTE]
> All labs below are **free** unless noted otherwise. TryHackMe rotates which rooms are premium, so check the lock icon before starting.

#### Hosted Labs *(No Setup)*

| Topic | Where to practice |
| --- | --- |
| SQLi, auth, access control/IDOR, XSS, CSRF, path traversal, file upload, SSRF | **PortSwigger Web Security Academy**: every topic has its own labs, so start with **Apprentice** labs. This is your main lab site. |
| All of the above, as a game | **Hacker101 CTF** (`hacker101.com/ctf`): free, beginner-friendly, and gives hints when you're stuck. |
| Web basics, *"type and get points"* | **OverTheWire Natas**: 34 levels, like Bandit but for web. |
| Mixed web challenges | **picoCTF** (Web Exploitation category) and **Root-Me** (Web Client and Web Server categories). |
| Guided rooms | **TryHackMe**: *OWASP Top 10*, *Burp Suite: The Basics*, *SQL Injection Lab*, *Upload Vulnerabilities*, *Authentication Bypass* *(skip any that are locked)*. |
| Deeper theory plus labs | **HTB Academy** (*SQL Injection Fundamentals*, *XSS*, *File Upload Attacks*; some sections are free) and **PentesterLab** (free tier). |

#### Local Labs on Your Linux Machine

These are the best ones for watching traffic directly in Burp Suite and Wireshark:

```bash
# OWASP Juice Shop: modern app, built-in scoreboard (http://localhost:3000)
podman run -d --name juice -p 3000:3000 docker.io/bkimminich/juice-shop

# WebGoat: guided lessons (http://localhost:8080/WebGoat)
podman run -d --name webgoat -p 8080:8080 docker.io/webgoat/webgoat
```

- **DVWA:** The official repo has a compose setup. It has difficulty levels (`low`, `medium`, `high`), so you can practice the same bug against stronger filters.
- **bWAPP** and **Mutillidae II:** Older, but cover many bug types in one app.
- Put these in a **KVM VM** on your lab network, so you attack them from another VM and capture the traffic — tying directly back to **Module 04**.

#### Suggested Order

1. **PortSwigger SQLi and Auth Apprentice labs**, then **Natas levels 0–10** on the side.
2. **Juice Shop:** start with the 1-star and 2-star challenges.
3. **DVWA** at `low` difficulty for each bug type, then move up a level.
4. **Hacker101 CTF** once you can solve PortSwigger Apprentice labs without hints.

> [!WARNING]
> - **Per lab:** Keep your write-up (vulnerability, payload, fix) and commit it to your repo, since those count toward your **Proof Gate**.
> - **Scope rule:** Only attack these labs and your own local apps — **never** real sites.

> [!IMPORTANT]
> **Move-On Gate (Module 07):** I can explain the full HTTP request-response cycle, decode and analyze a session cookie, identify its security attributes, decode a JWT payload, and intercept/modify requests in Burp Suite. Only proceed to Stage 2 when I can explain WHY session hijacking works at the protocol level.

---

## 🛠️ Stage 1 Mini Projects

> [!TIP]
> **Why these projects are here:** Stage 1 covers cryptography, password security, and authentication fundamentals. These 8 projects directly reinforce those concepts by building working tools rather than just reading about them. Each one maps to a specific Module in this stage — build them *after* completing the relevant Module, not before.

> [!NOTE]
> **How to use this section:** Each project lists the Stage 1 Module it belongs to, what prerequisite knowledge is needed, and what I should be able to explain after completing it. All code must be committed to my Git repository with a proper README covering: what the tool does, the vulnerability/concept it demonstrates, and how to run it.

---

### Project 1 — Password Strength Checker

**Maps to:** Module 05 (Cryptography) → Topic 4: Data at Rest & Password Security

**What it is:** A tool that analyzes a given password and scores it based on length, character diversity (uppercase, lowercase, digits, symbols), entropy, and presence in common password blacklists (e.g., `rockyou.txt` top 10,000).

**What I need before building it:**
- Understanding of password entropy (bits of entropy = log₂(character set size) × length)
- Knowledge of dictionary attacks and why common passwords are catastrophically weak
- Basic regex and string manipulation

**Why build it:**
It forces me to internalize the *math* behind password strength — not just "use 12 characters," but *why* that matters. The blacklist check introduces you to real-world breach datasets that attackers use. This is the minimum viable "I understand the human layer of security" project.

**Deliverable:** Python CLI tool — input a password, output a strength score with detailed reasoning. README must explain what entropy is and what `rockyou.txt` is.

---

### Project 2 — Password Generator

**Maps to:** Module 05 (Cryptography) → Topic 4: Data at Rest & Password Security

**What it is:** A configurable password generator that produces cryptographically random passwords based on user-specified length, character set requirements, and optionally checks the output against common-password lists.

**What I need before building it:**
- Know the difference between `random` (pseudorandom, seedable, predictable) and `secrets` (CSPRNG — cryptographically secure pseudorandom number generator)
- Understand character set composition (pool size determines entropy)
- Have completed Project 1 (Password Strength Checker) — use it to validate my generator's output

**Why build it:**
This teaches the single most important distinction a security-aware developer must know: **never use `random` for anything security-sensitive**. `random` in Python is seeded from system time and is trivially predictable. `secrets` uses OS entropy sources. If I can't explain this in an interview, I cannot be trusted to write secure code.

**Deliverable:** Python CLI tool with flags for `--length`, `--symbols`, `--digits`, `--uppercase`. Must use `secrets.choice()` — not `random.choice()`. README must explain why.

---

### Project 3 — Caesar Cipher Encryption Tool

**Maps to:** Module 05 (Cryptography) → Topic 1: Core Concepts & Algorithms

**What it is:** An implementation of the Caesar cipher (a shift substitution cipher) that encrypts and decrypts text, and includes a brute-force cracker that demonstrates why 26 possible keys provides zero real security.

**What I need before building it:**
- Modular arithmetic (`(char + shift) % 26`)
- Understanding of substitution ciphers vs transposition ciphers
- Frequency analysis concept (English letter frequency: E, T, A, O, I, N...)

**Why build it:**
Caesar cipher is *intentionally broken* — that's the point. Building it and then cracking my own output via brute force (only 26 keys exist) makes the concept of *key space* visceral. My README should explain why 26 possible keys is computationally trivial, what frequency analysis is, and why modern ciphers (AES) have key spaces of 2¹²⁸ or 2²⁵⁶. This project tells a story that leads directly into Project 4.

**Deliverable:** Python CLI that encrypts, decrypts, and brute-forces Caesar-encrypted text. README must document the brute-force output and explain why this cipher fails.

---

### Project 4 — AES File Encryptor

**Maps to:** Module 05 (Cryptography) → Topic 1: Core Concepts & Algorithms + Topic 4: Data at Rest

**What it is:** A tool that encrypts and decrypts files using AES-256 in GCM mode. Takes a user-supplied password, derives an AES key using PBKDF2 (or Argon2), generates a random IV, encrypts the file, and stores the IV + salt + ciphertext together. Decryption reverses the process and validates the GCM authentication tag.

**What I need before building it:**
- Understand symmetric encryption: same key encrypts and decrypts
- Know why I must **never** use raw passwords as keys — always derive via PBKDF2/scrypt/Argon2
- Understand what an IV (Initialization Vector) is and why reusing it is catastrophic
- Know the difference between AES-CBC (no authentication) and AES-GCM (authenticated encryption)
- Library: `cryptography` (Python) — **not** `pycrypto` or `pycryptodome`, which have known issues

**Why build it:**
AES-GCM is the standard for symmetric encryption in TLS 1.3, disk encryption, and secure messaging. Building this myself forces me to encounter every common implementation mistake — ECB mode, reused IVs, raw passwords as keys, no integrity check — and understand *why* each one is a real CVE. The GCM authentication tag also introduces you to authenticated encryption, which is non-negotiable in production systems.

**Deliverable:** Python CLI — `encrypt <file> --password <pass>` and `decrypt <file.enc> --password <pass>`. The encrypted file must contain: salt (16B) + IV (12B) + ciphertext + GCM tag. README must explain what happens if the IV is reused (hint: complete plaintext recovery is possible).

---

### Project 5 — RSA Key Pair Generator

**Maps to:** Module 05 (Cryptography) → Topic 2: Secure Communication + Topic 3: Identity & Trust (PKI)

**What it is:** A tool that generates RSA-2048 or RSA-4096 public/private key pairs, exports them in PEM format, demonstrates signing a message with the private key and verifying it with the public key, and optionally demonstrates encrypting a small payload with the public key and decrypting with the private key.

**What I need before building it:**
- Conceptual understanding of asymmetric cryptography: public key is shareable, private key is secret
- Why RSA key size matters: RSA-512 was broken in 1999, RSA-1024 is considered deprecated, RSA-2048 is the current minimum
- Understand what PEM format is (base64-encoded DER with `-----BEGIN...-----` headers)
- Library: `cryptography` (Python) — use `rsa.generate_private_key()` with proper padding (OAEP for encryption, PSS for signing)

**Why build it:**
RSA is the foundation of TLS certificates, SSH keys, code signing, and JWT RS256 tokens. Without building this, TLS handshakes and SSH authentication are black boxes. This project also introduces you to *why* RSA is only used for small payloads (key exchange) and not bulk encryption — it's computationally expensive. That asymmetry explains why hybrid encryption (Project 6) is universally used.

**Deliverable:** Python CLI that generates a key pair, saves `private.pem` and `public.pem`, signs a test message, and verifies the signature. README must explain what happens if I lose the private key and why I should never share it.

---

### Project 6 — File Encryption & Decryption Tool (Hybrid)

**Maps to:** Module 05 (Cryptography) → Topic 2: Secure Communication (Capstone of the crypto section)

**What it is:** A hybrid encryption tool — uses RSA (Project 5) to encrypt a randomly generated AES key, and uses AES-GCM (Project 4) to encrypt the actual file. The encrypted output contains: RSA-encrypted AES key + AES IV + AES-GCM ciphertext. Decryption uses the RSA private key to recover the AES key, then decrypts the file.

**What I need before building it:**
- Both Project 4 (AES File Encryptor) and Project 5 (RSA Key Pair Generator) must be complete
- Understand *why* hybrid encryption exists: RSA can only encrypt data up to its key size minus padding (~214 bytes for RSA-2048 with OAEP) — it cannot encrypt large files directly
- Know that this is exactly how TLS works: RSA/ECDH negotiates a session key, AES/ChaCha20 encrypts the actual traffic

**Why build it:**
This is the capstone of all Stage 1 crypto projects. It mirrors the architecture of TLS, PGP, and Signal. If I can implement and explain hybrid encryption from scratch, I can reason about any secure communication protocol. In an interview, being able to say "I built a tool that works like TLS at the crypto layer" and then *explain it correctly* puts you in a different tier from candidates who just read about it.

**Deliverable:** Python CLI with `encrypt <file> --pubkey public.pem` and `decrypt <file.enc> --privkey private.pem`. README must contain a diagram showing the hybrid model: `AES_key → RSA_encrypt(pubkey) → stored; File → AES_GCM(AES_key) → stored`.

---

### Project 7 — Password Manager

**Maps to:** Module 06 (Authentication Standards) → Topic 1: Session-Based Authentication + Module 05 Topic 4: Data at Rest

**What it is:** A local CLI password manager that stores encrypted credentials (service, username, password) using AES-256-GCM, with a master password that is hashed using Argon2 and never stored in plaintext. Supports add, retrieve, list, and delete operations. The vault is a single encrypted file.

**What I need before building it:**
- Project 4 (AES File Encryptor) completed — the vault storage mechanism is the same principle
- Understanding of *slow* hashing algorithms: Argon2 (winner of the Password Hashing Competition), bcrypt — these are intentionally slow to resist brute force. SHA-256 for password hashing is **catastrophically wrong** — document why
- Key stretching: how to derive a strong AES key from a weak master password using Argon2 + salt
- Session locking: clear decrypted passwords from memory after timeout

**Why build it:**
A password manager is one of the highest-impact security tools in daily use, and building one forces me to confront every bad password storage decision that real applications make. The core insight: I must use a *slow* KDF (Argon2/bcrypt) for the master password, not SHA-256. This is the same reason why database breaches of bcrypt-hashed passwords are recoverable only slowly, while SHA-256-hashed breaches are cracked in hours with a GPU. This knowledge transfers directly to secure backend development.

**Deliverable:** Python CLI with commands: `add`, `get`, `list`, `delete`, `lock`. Vault stored as an encrypted JSON file. README must explain *why* Argon2 is used instead of SHA-256 with a concrete timing comparison.

---

### Project 8 — Login System with Multi-Factor Authentication (TOTP)

**Maps to:** Module 06 (Authentication Standards) → Topic 6: MFA Types & Weaknesses

**What it is:** A functional login system (CLI or basic web) that implements: user registration with Argon2-hashed password storage, login with password verification (constant-time comparison), TOTP-based 2FA using RFC 6238 (the same standard as Google Authenticator), session token generation (JWT or UUID token), rate limiting after failed attempts, and account lockout.

**What I need before building it:**
- Module 06 fully completed — I need to understand sessions, tokens, and MFA types before building this
- TOTP standard (RFC 6238): a TOTP code = HOTP(secret, floor(unix_time / 30)) — time-divided into 30-second windows, HMAC-SHA1 truncated to 6 digits
- Libraries: `pyotp` (Python) for TOTP generation/verification
- Constant-time string comparison (`hmac.compare_digest()`) — prevents timing attacks on password verification
- JWT structure (header.payload.signature) if using token-based sessions

**Why build it:**
Authentication is the #1 attack surface in web applications. Building it myself — rather than using an off-the-shelf library blindly — forces me to understand *why* certain implementation choices exist: why `==` comparison leaks timing information, why TOTP codes expire every 30 seconds, why rate limiting must happen *before* password hashing (not after), and why session tokens must be unpredictable. Every web application developer should be able to implement this, and every security engineer must be able to audit it.

**Deliverable:** Python application with working user registration, login with TOTP, and session management. Include a QR code output (using `qrcode` library) that can be scanned into Google Authenticator. README must explain what a timing attack is and how `hmac.compare_digest()` prevents it.

---

> [!IMPORTANT]
> **Stage 1 Project Completion Gate:** I should be able to explain the cryptographic choices in every project above without looking at the code. If someone asks "why Argon2 and not SHA-256?" or "why AES-GCM and not AES-CBC?" or "why CSPRNG and not random?" — I must answer from understanding, not memory. If I cannot, revisit the relevant Module before moving to Stage 2.

---

> [!TIP]

### 🎮 Concurrent CTF Practice — Stage 1
> Don't wait until Module 30 to touch CTF platforms. Start now, in parallel with my module work.
> | Platform | What to do during Stage 1 | Why |
> |---|---|---|
> | [TryHackMe](https://tryhackme.com) | Complete the **Pre-Security** and **Linux Fundamentals** (Parts 1–3) learning paths | Reinforces Modules 02–04 with guided labs |
> | [OverTheWire: Bandit](https://overthewire.org/wargames/bandit) | Work through Bandit levels 0–20 | Builds Linux CLI muscle memory I will need constantly |
> | [PortSwigger Web Security Academy](https://portswigger.net/web-security) | Read the **HTTP** and **Web app** intro sections | Sets you up for Stage 3 — no exploitation yet |
> | [PicoCTF](https://picoctf.org) | Solve 5–10 beginner challenges (General Skills, Cryptography) | Reinforces Module 05 Cryptography and scripting |
> **Rule:** 1 CTF challenge per day minimum. Document every solve: what the challenge was, my approach, what I learned.

---

## 🏁 Foundation Proof Gate

> [!IMPORTANT]
> **Exit Gate Verification:** Before advancing to **Stage 2 (Offense I)**, I must verify and demonstrate:
> 1. **10 Annotated PCAPs** (DNS, TCP 3-way, ARP poisoning, TLS handshake, HTTP GET/POST, ICMP, DHCP, SSH, SMB, FTP).
> 2. **Baseline Hardened Configurations** for both Linux (SSH keys, firewall, disabled root) and Windows (Local Security Policy, disabled LLMNR/NBT-NS).
> 3. **3 Custom Automation Scripts** written cold in Python, Bash, and PowerShell.
> 4. **1 Comprehensive Lab Topology Report** committed to my notes Git repository.

---

### 🧭 Stage Navigation

| ◀ Previous Stage | 🏠 Master Hub | Next Stage ➔ | ⬆ Top |
| :---: | :---: | :---: | :---: |
| *(Start of Curriculum)* | [[Cyber-Security/Roadmap/README\|MASTER_README]] | [[Cyber-Security/Roadmap/Stage-2_Offense-I\|Stage 2: Offense I ➔]] | [[#Stage 1 — Foundation\|⬆ Return to Top]] |

> 💡 **Obsidian Tip:** Press `Ctrl + Click` (or `Cmd + Click`) on `[[Cyber-Security/Roadmap/Stage-2_Offense-I|Stage 2: Offense I]]` to open the next stage in a split tab, or hover to preview.
