# 🛡️ Cybersecurity Portfolio | SOC Analyst & Blue Team

### Hello, I'm Dhani

Transitioning from a Bachelor of Science in Chemistry (Brawijaya University) into Cybersecurity, specifically focusing on Security Operations Center (SOC) analysis and threat detection. Relevant Skills Root-cause analysis, data interpretation, structured documentation, and attention to detail. This repository serves as a centralized portfolio showcasing my hands-on technical skills, home lab environments, security analysis write-ups, and custom automation tools.

---

### 🛠️ Technical Skills & Tools

| Domain                        | Tools & Technologies                                         |
| :---------------------------- | :----------------------------------------------------------- |
| **SIEM & Log Analysis**       | Wazuh (Manager & Agent), Alert Triage, Log Analysis          |
| **Network & Packet Analysis** | Wireshark, TCP/IP, HTTP/HTTPS, SSH                           |
| **Attack Simulation**         | Nmap, Hydra, DVWA (Damn Vulnerable Web Application)          |
| **Operating Systems**         | Ubuntu Desktop, Ubuntu Server, Kali Linux, Oracle VirtualBox |
| **Threat Intelligence**       | PhishTool, AbuseIPDB, VirusTotal, urlscan.io, CyberChef      |
| **Infrastructure & Web**      | Apache Web Server, MariaDB, SQL                              |

---

### 🛡️ Featured Project: Home SOC Lab & Attack Detection Simulation

To bridge the gap between theoretical knowledge and practical defense, I built an end-to-end virtualized SOC environment on my local machine to simulate real-world cyberattacks and practice threat detection.

#### Lab Architecture

- **SIEM Server (Blue Team):** Ubuntu Desktop running Wazuh Manager for centralized log collection, correlation, and dashboard monitoring.
- **Target Machine:** Ubuntu Server configured with Wazuh Agent, hosting a manually deployed DVWA stack (Apache + MariaDB)
- **Attacker Machine (Red Team):** Kali Linux used to execute reconnaissance, brute-force, and web application attacks.

#### Key Attack Simulations & Detection Scenarios

1. **Network Reconnaissance (Nmap)**
   - _Action:_ Executed port scanning and service enumeration from Kali Linux against the Ubuntu Server.
   - _Detection:_ Monitored network anomalies using Wireshark (analyzing SYN scans) and observed reconnaissance alerts on the Wazuh Dashboard.
2. **Brute-Force Attack (Hydra)**
   - _Action:_ Simulated SSH and web login brute-force attacks against the target server.
   - _Detection:_ Analyzed failed authentication logs (`auth.log`) and verified Wazuh's rule-based alert triggers for multiple failed login attempts.
3. **Web Application Attacks (SQL Injection & XSS)**
   - _Action:_ Exploited vulnerabilities on the self-hosted DVWA (SQLi and Cross-Site Scripting) to understand payload behavior.
   - _Detection:_ Captured HTTP traffic in Wireshark to inspect malicious payloads and correlated web server access/error logs within Wazuh.

---

### 🎓 Education

- **Bachelor of Science in Chemistry** – Brawijaya University, Malang, Indonesia

---

### 📚 Current Learning & Roadmap

- Strengthening fundamentals in Networking and Security concepts.
- Practicing alert triage, incident response playbooks, and custom Wazuh rule creation.
- Preparing for entry-level Blue Team certifications (e.g., ISC2 CC, CompTIA Security+, or Blue Team Level 1).
- Learning from JagoanSiber, TryHackMe, HackTheBox, LetsDefend.io, TCM Security and Blue Team Labs Online.

---

### 📫 Connect With Me

- **LinkedIn:** www.linkedin.com/in/dhanika-akbar
- **Email:** dhanikadwiakbar@gmail.com
