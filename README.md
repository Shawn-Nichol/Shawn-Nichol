<!-- ============================================================
     Title Image
     ============================================================ -->
<img width="1774" height="600" alt="Shawn Nichol, SOC Analyst banner" src="https://github.com/user-attachments/assets/d93b4235-87b1-4d8e-9ce7-01a75e53c8dd" />

<!-- ═══════════════════════════════════════════════════════════ -->
<!--                           Text Animation                    -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div align="center">
<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&center=true&width=700&lines=%F0%9F%8E%93+B.S.+Cybersecurity+%26+Information+Assurance+%7C+WGU+%2727;%F0%9F%93%9C+SSCP+%7C+CySA%2B+%7C+BTL1+%7C+Security%2B+%7C+Network%2B+%7C+A%2B;%F0%9F%94%8D+Threat+Detection+%7C+Incident+Response+%7C+Threat+Hunting;%E2%9A%99%EF%B8%8F+Automating+Security+Ops+with+PowerShell+%26+Python" alt="Typing SVG" /></a>
</div>

<br>
<br>
<!-- ═══════════════════════════════════════════════════════════ -->
<!--                 Linkedin Button and Page Views              -->
<!-- ═══════════════════════════════════════════════════════════ -->
<p align="right">
  <a href="https://www.linkedin.com/in/shawn-nichol/">
    <img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&labelColor=2e2e2e&logo=linkedin&logoColor=white" />
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://tryhackme.com/p/m0refaster">
    <img src="https://img.shields.io/badge/TRYHACKME-PROFILE-C11111?style=for-the-badge&labelColor=2e2e2e&logo=tryhackme&logoColor=white" />
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://komarev.com/ghpvc/?username=shawn-nichol&style=for-the-badge&color=0A66C2" />
</p>
<br>

<!-- ═══════════════════════════════════════════════════════════ -->
<!--                           About Me                          -->
<!-- ═══════════════════════════════════════════════════════════ -->
<p align="center">
  <img src="./SVG_Title/About_Me.svg" width="1000" />
</p>

```yaml
NAME        : Shawn Nichol
TARGET_ROLE : SOC Analyst (Tier 1–2) · Incident Response · Threat Hunting
LOCATION    : Calgary, AB — open to Calgary or remote (Canada)
EDUCATION   : B.S. Cybersecurity & Information Assurance — WGU (expected Mar 2027)
CERTS       : SSCP · CySA+ · BTL1 · Security+ · Network+ · A+ · Data+ · Project+ · ITIL 4 · LPI Linux Essentials
              CCSP exam passed (Nov 2026), ISC2 endorsement in progress
EXPERIENCE  : 16 years in IT & infrastructure supporting 24/7 production environments
              Endpoint security · Patch management · Active Directory · Liaison to cybersecurity & risk teams
MISSION     : Mend & Defend.
FOCUS       : Threat Detection · Log Analysis · Incident Response · SIEM Investigations · Automation
PLATFORMS   : TryHackMe (peak Top 1%) · Blue Team Labs Online (peak Top 3%) · LetsDefend
```

I spent years keeping systems running that could never go down. Now I'm putting that to work defending them: building a segmented SOC lab, writing detections, and automating the repetitive parts of security operations so analysts can spend their time on the alerts that matter.

<br><br>

<!-- ═══════════════════════════════════════════════════════════ -->
<!--                 Labs and home Projects                      -->
<!-- ═══════════════════════════════════════════════════════════ -->
<p align="center">
  <img src="./SVG_Title/Labs_and_Projects.svg" width="1000" />
</p>

### 🏠 `CYBERSECURITY HOME LAB — SOC DETECTION & RESPONSE`
**⚡ Segmented Proxmox VE lab with an OPNsense firewall, Wazuh SIEM, Active Directory, and attack/detect exercises**

Four isolated zones (management, attacker, victim, SIEM) with every inter-zone connection forced through firewall rules I write and test. The lab is built in eight documented phases, ending in four portfolio projects: attack simulation and triage, a NIST 800-61 incident report, a Sigma threat hunt mapped to MITRE ATT&CK, and a CVSS/EPSS vulnerability management cycle. Mistakes included.

| Phase | Topic | Status |
|---|---|---|
| 01 | [Proxmox foundation and fault investigation](https://github.com/Shawn-Nichol/Cybersecurity-Homelab/tree/main/docs/01-proxmox-foundation) | ✅ Complete |
| 02 | [Network segmentation with OPNsense](https://github.com/Shawn-Nichol/Cybersecurity-Homelab/tree/main/docs/02-network-segmentation) | 🔄 Rules built, tests T01–T09 passed |
| 03–04 | Active Directory, endpoints, Sysmon → Wazuh SIEM | 🎯 Next |
| 05–08 | Detection & triage · IR case study · Threat hunt · Vuln management | 🎯 Planned |

`Proxmox VE` `OPNsense` `Wazuh` `Active Directory` `Sysmon` `MITRE ATT&CK` `Sigma`

[![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Shawn-Nichol/Cybersecurity-Homelab)

<br>

<table>
<tr>
<td width="50%" valign="top">

### 🔵 `BTL1 CAPSTONE — BREACH INVESTIGATION`
**⚡ Full-spectrum blue team analysis: host, network, and SIEM log correlation**

Investigated a simulated phishing-based enterprise compromise. Correlated attacker behaviour, tracked persistence through registry modification, and analyzed malicious command-and-control traffic.

`Splunk` `Wireshark` `Autopsy` `DeepBlueCLI` `Mandiant Redline`

<img width="1536" height="1024" alt="BTL1 capstone investigation" src="https://github.com/user-attachments/assets/70dad9b9-0fd1-4981-a2d0-7c57f6078a88" />

[![View Repository](https://img.shields.io/badge/▶%20VIEW%20REPOSITORY-0078D4?style=for-the-badge&logoColor=white)](https://github.com/Shawn-Nichol/BTL1-Capstone)

</td>
<td width="50%" valign="top">

### 🛡️ `POWERSHELL FOR CYBERSECURITY`
**⚡ Applying PowerShell to threat hunting, incident response, and security operations**

Hands-on PowerShell lab for investigation work: workflow automation, host analysis, evidence collection, and security-focused reporting, built toward SOC analyst and incident response tasks.

`PowerShell 7+` `Windows Security` `Automation` `Threat Hunting` `Investigation`

<img src="./pictures/PowerShell%20Thumbnail.png" alt="PowerShell for Cybersecurity lab" width="100%"/>

[![View Repository](https://img.shields.io/badge/▶%20VIEW%20REPOSITORY-0078D4?style=for-the-badge&logoColor=white)](https://github.com/Shawn-Nichol/PowerShell-Automation-Lab)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📡 `WIRELESS CLOCK TIME RECOVERY`
**⚡ Network-side investigation of an end-of-life device with no vendor support**

When a wireless clock transmitter kept applying outdated daylight-saving rules, I worked the problem from the network: isolated bench testing, Wireshark boot captures, nmap TCP/UDP discovery, NTP protocol analysis, and a hardened Ubuntu time/DNS server with a default-deny firewall. Every stage is documented, including the negative results.

`Wireshark` `Nmap` `NTP` `chrony` `dnsmasq` `ufw` `Network Segmentation`

[![View Repository](https://img.shields.io/badge/▶%20VIEW%20REPOSITORY-0078D4?style=for-the-badge&logoColor=white)](https://github.com/Shawn-Nichol/Wireless-Clock-Time-Recovery)

</td>
<td width="50%" valign="top">

### 🗂️ `POWERSHELL ASSET INVENTORY`
**⚡ Remote asset and software discovery across Windows environments**

Scans workstations and servers over WinRM/CIM and builds a one-row-per-application CSV: installed software and versions, licensing and dongle IDs, hardware and virtualization type, network details and service accounts. It also checks each system's online and WinRM status before scanning. Asset visibility is where vulnerability management and incident scoping start: you can't protect what you can't see.

`PowerShell` `WinRM` `CIM/WMI` `Registry` `Asset Management` `CSV Reporting`

[![View Repository](https://img.shields.io/badge/▶%20VIEW%20REPOSITORY-0078D4?style=for-the-badge&logoColor=white)](https://github.com/Shawn-Nichol/PowerShell-Asset-Inventory)

</td>
</tr>
</table>

<br/>

### 📂 `MORE FROM MY GITHUB`

| Repository | What it shows | Skills |
|---|---|---|
| [**TryHackMe Notes**](https://github.com/Shawn-Nichol/TryHackMe) | Write-ups from the SOC Level 1 and Cyber Defense paths: phishing analysis, network forensics, endpoint investigation, AD enumeration and vulnerability scanning | `Redline` `Velociraptor` `NetworkMiner` `Autopsy` `OpenVAS` |
| [**PowerShell TeamViewer Upgrade**](https://github.com/Shawn-Nichol/PowerShell-TeamViewer-Upgrade) | PowerShell module that checks the installer's signature, fully removes old versions and redeploys silently, with config secrets kept out of the repo and protected with Windows DPAPI | `PowerShell` `Code Signing` `DPAPI` `Deployment` |
| [**Manage Accounts in Active Directory**](https://github.com/Shawn-Nichol/Pluralsight-Manage-Accounts-in-Active-Directory) | Identity lab on Windows Server 2022: OU design, user and group provisioning with PowerShell, and delegated administration built on least privilege | `Active Directory` `PowerShell` `RBAC` `Least Privilege` |
| [**Cybersecurity Projects (2024, archived)**](https://github.com/Shawn-Nichol/Cybersecurity-Projects) | My first home lab: Wazuh SIEM with file integrity monitoring, OpenVAS and Nessus vulnerability scanning, and Pi-hole DNS filtering. The current home lab replaces it | `Wazuh` `FIM` `OpenVAS` `Nessus` `Pi-hole` |

<br/>

<!-- ═══════════════════════════════════════════════════════════ -->
<!--                         Certification                       -->
<!-- ═══════════════════════════════════════════════════════════ -->
<p align="center">
  <img src="./SVG_Title/Certification.svg" width="1000" />
</p>

<h3 align="center">🔐 ISC²</h3>

<p align="center">
  <img src="https://img.shields.io/badge/ISC2%20CCSP-EXAM%20PASSED-f1c40f?style=for-the-badge&logo=none&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/ISC2%20SSCP-CERTIFIED-2ecc71?style=for-the-badge&logo=none&labelColor=2e2e2e" />
</p>

<br>

<h3 align="center">🛡️ CompTIA</h3>

<p align="center">
  <img src="https://img.shields.io/badge/CySA+-CERTIFIED-red?style=for-the-badge&logo=none&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/SECURITY+-CERTIFIED-red?style=for-the-badge&logo=none&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/NETWORK+-CERTIFIED-red?style=for-the-badge&logo=none&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/Data+-CERTIFIED-red?style=for-the-badge&logo=none&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/A%2B-CERTIFIED-red?style=for-the-badge&logo=none&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/PROJECT%2B-CERTIFIED-red?style=for-the-badge&logo=none&labelColor=2e2e2e" />
</p>

<br>

<h3 align="center">🧠 Blue Team & MITRE Training</h3>

<p align="center">
  <img src="https://img.shields.io/badge/BTL1-CERTIFIED-2ecc71?style=for-the-badge&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/THM%20SOC%20LEVEL%201-COMPLETE-2ecc71?style=for-the-badge&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/THM%20CYBER%20DEFENSE-COMPLETE-2ecc71?style=for-the-badge&labelColor=2e2e2e" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ATT%26CK%20NAVIGATOR-ATTACKIQ-3498db?style=for-the-badge&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/OPERATIONALIZING%20ATT%26CK%20v13-ATTACKIQ-3498db?style=for-the-badge&labelColor=2e2e2e" />
</p>

<br>

<h3 align="center">⚙️ AXELOS • LPI</h3>

<p align="center">
  <img src="https://img.shields.io/badge/ITIL%204%20FOUNDATION-CERTIFIED-9b59b6?style=for-the-badge&logo=none&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/LINUX%20ESSENTIALS-CERTIFIED-f1c40f?style=for-the-badge&logo=none&labelColor=2e2e2e" />
</p>

<br>

<h3 align="center">🎯 CTF Rankings & Blue Team Performance</h3>

<p align="center">
  <img src="https://img.shields.io/badge/TRYHACKME-PEAK%20TOP%201%25-2ecc71?style=for-the-badge&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/BLUE%20TEAM%20LABS-PEAK%20TOP%203%25-2ecc71?style=for-the-badge&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/LETSDEFEND-ACTIVE%20INVESTIGATIONS-27ae60?style=for-the-badge&labelColor=2e2e2e" />
</p>

<p align="center">
Hands-on blue team training with top-percentile performance in threat detection, log analysis, and incident response scenarios.
</p>

<br><br>

<!-- ═══════════════════════════════════════════════════════════ -->
<!--                      Skills Section                         -->
<!-- ═══════════════════════════════════════════════════════════ -->
<p align="center">
<img src="./SVG_Title/Tech_Arsenal.svg" width="1000" />
</p>

<h2 align="center">📊 SIEM, Detection & Monitoring</h2>

<p align="center">
  <img src="https://img.shields.io/badge/WAZUH-SIEM-3595F9?style=for-the-badge&labelColor=2e2e2e&logo=wazuh&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/SPLUNK-SIEM-000000?style=for-the-badge&labelColor=2e2e2e&logo=splunk&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/SYSMON-TELEMETRY-0078D4?style=for-the-badge&labelColor=2e2e2e&logo=microsoft&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/WINDOWS%20SECURITY%20LOGS-MONITORING-0078D4?style=for-the-badge&labelColor=2e2e2e&logo=microsoft&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/SIGMA-DETECTION-2ecc71?style=for-the-badge&labelColor=2e2e2e" />
</p>

<br>

<h2 align="center">🔐 Investigation Tools</h2>

<p align="center">
  <img src="https://img.shields.io/badge/WIRESHARK-TOOL-1679A7?style=for-the-badge&labelColor=2e2e2e&logo=wireshark&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/NMAP-TOOL-4682B4?style=for-the-badge&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/VIRUSTOTAL-TOOL-394EFF?style=for-the-badge&labelColor=2e2e2e&logo=virustotal&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/SYSINTERNALS-TOOL-0078D4?style=for-the-badge&labelColor=2e2e2e&logo=microsoft&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-FRAMEWORK-FF6F00?style=for-the-badge&labelColor=2e2e2e" />
</p>

<br>

<h2 align="center">🧰 Endpoint Security</h2>

<p align="center">
  <img src="https://img.shields.io/badge/TRELLIX-ENDPOINT-2e2e2e?style=for-the-badge&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/FIREEYE-ENDPOINT-c0392b?style=for-the-badge&labelColor=2e2e2e" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/BEYONDTRUST-PAM-f39c12?style=for-the-badge&labelColor=2e2e2e" />
</p>

<br>

<h2 align="center">💻 Languages & Scripting</h2>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell%207+-0078D4?style=for-the-badge&logo=gnubash&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/SQL-00758F?style=for-the-badge&logo=mysql&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/CMD-2C2C2C?style=for-the-badge&logo=gnubash&logoColor=white" />
</p>

<br>

<h2 align="center">🖥️ Infrastructure & OS</h2>

<p align="center">
  <img src="https://img.shields.io/badge/PROXMOX%20VE-VIRTUALIZATION-E57000?style=for-the-badge&labelColor=2e2e2e&logo=proxmox&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/OPNSENSE-FIREWALL-D94F00?style=for-the-badge&labelColor=2e2e2e&logo=opnsense&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/ACTIVE%20DIRECTORY-IDENTITY-0078D4?style=for-the-badge&labelColor=2e2e2e&logo=microsoftazure&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/WINDOWS-OS-0078D4?style=for-the-badge&labelColor=2e2e2e&logo=microsoft&logoColor=white" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.shields.io/badge/LINUX-OS-FCC624?style=for-the-badge&labelColor=2e2e2e&logo=linux&logoColor=black" />
</p>

<br><br>

<!-- ═══════════════════════════════════════════════════════════ -->
<!--                         ROADMAP                             -->
<!-- ═══════════════════════════════════════════════════════════ -->
<p align="center">
  <img src="./SVG_Title/Roadmap.svg" width="1000" />
</p>

<p align="center"><b>Destination: SOC Analyst (Tier 1–2) → Incident Response → Threat Hunting & Detection Engineering</b></p>

```yaml
# ✅ done   🔄 in progress   🎯 planned

2023_FIRST_STEPS:                             # ✅
  - TryHackMe Cyber Defense path (Oct)

2024_BLUE_TEAM_CORE:                          # ✅
  - MITRE ATT&CK: Navigator + Operationalizing ATT&CK v13 (AttackIQ, Jan)
  - Security Blue Team BTL1 (Mar): phishing-to-C2 breach investigation capstone
  - CompTIA CySA+ (Jun)
  - Started B.S. Cybersecurity & Information Assurance at WGU (Oct)

2025_BROADEN_THE_BASE:                        # ✅
  - ITIL 4 Foundation (Mar)
  - CompTIA Project+ (Sep)
  - LPI Linux Essentials (Nov)

2026_BUILD_THE_LAB:                           # ✅
  - CompTIA Data+ (Sep) · Cisco AI Defense Workshop (Sep)
  - ISC2 CCSP exam passed (Nov)
  - Home lab Phase 01: Proxmox foundation & fault investigation
  - Home lab Phase 02: OPNsense segmentation, tests T01–T09 passed with log evidence
  - Wireless clock investigation: Wireshark/nmap recon, hardened NTP/DNS server
  - PowerShell toolkit: Asset Inventory and TeamViewer Upgrade module

Q1_2027_FINISH_LINE:                          # 🔄 Jan – Mar 2027
  - B.S. Cybersecurity & Information Assurance (final courses, graduate Mar 2027)
  - CompTIA PenTest+ (degree requirement; know how the attacker thinks)
  - ISC2 CCSP endorsement application
  - Home lab Phase 03: Active Directory, Windows/Linux endpoints, Sysmon
  - Home lab Phase 04: Wazuh SIEM and agent deployment
  - Wireless clock Stage 06: 24-hour observation and final write-up

Q2_2027_DETECT_AND_RESPOND:                   # 🎯 Apr – Jun 2027
  - Home lab Phase 05: attack simulation → ATT&CK-mapped detections + triage report
  - Home lab Phase 06: NIST 800-61 incident response case study
  - Microsoft SC-200 (Sentinel, Defender XDR, KQL)
  - BSides Calgary 2027: attend, play the CTF, meet local SOC teams
  - Job search: SOC Analyst / Incident Response, Calgary or remote (Canada)

H2_2027_HUNT_AND_AUTOMATE:                    # 🎯 Jul – Dec 2027
  - Home lab Phase 07: hypothesis-driven threat hunt + published Sigma rules
  - Home lab Phase 08: vulnerability management cycle (scan, CVSS/EPSS, remediate, rescan)
  - Detection-as-code repo: Sigma → Wazuh rules, tested in GitHub Actions
  - Python alert-enrichment tool (IOC lookups, triage summaries)
  - CyberDefenders Certified CyberDefender (CCD)

LONG_TERM:
  - CISSP
  - Detection engineering & threat hunting specialization
  - OT/ICS security: protecting uptime-critical industrial systems
  - Master's degree — Cybersecurity / Information Assurance
```
