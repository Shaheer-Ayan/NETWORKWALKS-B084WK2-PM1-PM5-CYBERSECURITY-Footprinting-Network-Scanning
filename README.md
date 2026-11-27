# NETWORKWALKS-B084WK2-PM1-PM5-CYBERSECURITY-Footprinting-Network-Scanning
Week 2 Footprinting & Network Scanning Project (GHDB, Maltego, theHarvester, Zenmap)

# 🛡️ Week 2: Footprinting & Network Scanning (Penetration Testing)

## ⚠️ Disclaimer
**This repository is for educational purposes only.** All reconnaissance and scanning activities were performed on authorized targets (with explicit written permission from Networkwalks) or on my own local network. I am not responsible for the misuse of these techniques.

## 📌 Project Overview
This project covers Phase 1 and Phase 2 of a penetration test: Passive Reconnaissance and Active Network Scanning. The goal was to gather public intelligence (OSINT), map external infrastructure, identify compromised credentials, and discover open ports/services on authorized targets.

## 🛠️ Tools & Techniques Used
*   **OSINT & Footprinting:** Maltego, theHarvester, Google Hacking Database (GHDB), WHOIS, DNSRecon.
*   **Active Scanning:** Nmap / Zenmap, WhatWeb, Wafw00f.
*   **Environment:** Kali Linux & Windows.

## 🔍 Key Findings (Sanitized)
*   **Infrastructure Mapping:** Discovered the target is hosted on HostGator/Oracle infrastructure (ASN 31898). 
*   **Threat Intelligence (Critical):** theHarvester (via Hudson Rock) revealed **101 compromised endpoints** associated with the domain due to Infostealer malware.
*   **Network Exposure:** Zenmap scans revealed an exposed MySQL database (Port 3306) and an enabled Anonymous FTP login (Port 21).
*   **GHDB Discovery:** Utilized Google Dorks to identify unauthenticated IoT WebcamXP streams and open directory listings.

## 📂 Repository Structure
*   📄 `Shaheer_Ayan_Week2_PenTest_Report.pdf` - The full professional penetration testing report including risk analysis and remediation steps.
*   📸 `Screenshots/` - Sanitized evidence of the tools used (Maltego graph, Nmap outputs, etc.).

## 🧠 Key Takeaways
1. Passive reconnaissance (like GHDB and theHarvester) can reveal massive security gaps (like compromised credentials) without ever touching the target's server.
2. Active scanning is essential for identifying exposed services that should be restricted by firewalls (e.g., MySQL).
3. Professional documentation is just as important as the hacking tools used.
