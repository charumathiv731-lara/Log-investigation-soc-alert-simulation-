# 🔐 Cybersecurity Internship - Hackup Technology

## Student Details
- **Name**     : Charumathi
- **Program**  : AI-Powered SOC & Digital Forensics
- **Company**  : Hackup Technology Pvt Ltd
- **Location** : Coimbatore, Tamil Nadu
- **Duration** : 30 Days (5 Weeks)

---

## 📌 About This Internship
This repository contains all projects completed
during the cybersecurity internship at Hackup
Technology Pvt Ltd. The internship focused on
SOC operations, digital forensics, threat
detection and AI-assisted incident reporting.

---

## 📅 Week-wise Summary

### WEEK 1 - Foundations and SOC Thinking
- Learned SOC roles and responsibilities
- Understood incident lifecycle
- Installed Kali Linux on VirtualBox
- Learned Linux fundamentals
- Studied networking basics
- Learned log analysis and anomaly detection

### WEEK 2 - SIEM and Threat Detection
- Learned SIEM concepts
- Installed and configured Wazuh
- Learned log ingestion and dashboard usage
- Studied detection rules and alert mechanisms
- Learned network monitoring fundamentals
- Performed packet analysis using Wireshark

### WEEK 3 - Digital Forensics
- Learned digital forensics workflow
- Studied evidence handling and chain of custody
- Learned disk forensics fundamentals
- Performed practical analysis using Autopsy
- Learned memory forensics fundamentals
- Performed practical analysis using Volatility

### WEEK 4 - AI Integration and Incident Response
- Learned AI in cybersecurity
- Performed log analysis using AI tools
- Studied incident response lifecycle
- Learned report writing and documentation
- Studied anomaly detection basics
- Implemented simple anomaly detection task

### WEEK 5 - SOC Simulation and Capstone
- Performed end-to-end incident investigation
- Built portfolio-ready capstone project
- Demonstrated SOC and forensic skills
- Completed final presentation and evaluation

---

## ✅ All Projects Completed

### 📁 PROJECT 1 - SOC Alert Simulation
**Week**      : Week 1
**Objective** : Simulate SOC alert scenario

**Scenario**
Multiple failed login attempts detected on
a server. Students identify the issue,
affected systems and response strategy.

**Key Tasks**
- Analyzed failed login attempt scenario
- Identified affected systems
- Defined incident response strategy
- Documented findings

**Learning**
- SOC alert handling process
- Incident identification skills
- Basic response procedures

---

### 📁 PROJECT 2 - Log Investigation
**Week**      : Week 1
**Objective** : Analyze log files for suspicious activity

**Scenario**
Analyze provided log files to identify
failed login attempts and suspicious activity.

**Key Tasks**
- Analyzed auth.log files
- Identified failed login attempts
- Found suspicious IP addresses
- Documented suspicious activity

**Commands Used**
- grep "Failed password" auth.log
- awk to count failed attempts
- sort and uniq for IP analysis

**Learning**
- Linux log file structure
- grep and awk commands
- Pattern recognition in logs

---

### 📁 PROJECT 3 - SIEM Alert Configuration
**Week**      : Week 2
**Objective** : Configure Wazuh SIEM alerts

**Scenario**
Ingest logs into Wazuh and create alerts
for failed login attempts.

**Key Tasks**
- Installed and configured Wazuh
- Ingested logs into Wazuh
- Created custom alert rules
- Tested alert triggering

**Tools Used**
- Wazuh SIEM
- Kibana Dashboard

**Learning**
- SIEM configuration
- Alert rule creation
- Log ingestion process

---

### 📁 PROJECT 4 - Attack Detection
**Week**      : Week 2
**Objective** : Detect brute-force attacks using SIEM

**Scenario**
Detect brute-force attack patterns using
SIEM dashboards and generate basic report.

**Key Tasks**
- Monitored Wazuh dashboard
- Detected 128 authentication failures
- Identified attacker IP address
- Generated basic detection report

**Evidence**
- Wazuh showed 128 Authentication failures
- Attacker IP: 192.168.56.105 identified
- Alert level triggered in dashboard

**Learning**
- Brute-force attack patterns
- SIEM dashboard analysis
- Attack detection techniques

---

### 📁 PROJECT 5 - Disk Investigation
**Week**      : Week 3
**Objective** : Recover deleted files using Autopsy

**Scenario**
Recover deleted files and analyze metadata
using Autopsy forensic tool.

**Key Tasks**
- Created disk image using dd command
- Opened image in Autopsy
- Created forensic case Soc_Investigation
- Found malicious files on disk
- Analyzed file metadata

**Evidence Found**
- payload.sh (22 bytes) - Malicious script
- stolen_data.txt (17 bytes) - Stolen data
- MD5 Hash: 08009B0FE385DCE6B552C1F1F5EC57DF

**Tools Used**
- Autopsy 2.24
- dd command

**Learning**
- Disk forensics methodology
- File recovery techniques
- Evidence documentation
- Hash verification

---

### 📁 PROJECT 6 - Memory Analysis
**Week**      : Week 3
**Objective** : Analyze memory dumps using Volatility

**Scenario**
Analyze memory dumps to identify suspicious
processes and explain findings.

**Key Tasks**
- Created memory dump file
- Installed Volatility 3 Framework
- Ran memory analysis commands
- Identified suspicious processes
- Documented memory findings

**Suspicious Findings**
- PID 1821 sshd - Attacker SSH session
- PID 1822 bash - Attacker shell
- PID 1900 payload.sh - Malicious script
- PID 1901 nc - Reverse shell tool

**Tools Used**
- Volatility 3 Framework 2.28.1
- Python 3

**Learning**
- Memory forensics concepts
- Volatility framework usage
- Process analysis
- Network connection analysis

---

### 📁 PROJECT 7 - AI Based Log Analysis
**Week**      : Week 4
**Objective** : Use AI tools to analyze logs

**Scenario**
Use AI tools to analyze logs and generate
insights about attack patterns.

**Key Tasks**
- Used ChatGPT for log analysis
- Generated AI-assisted insights
- Identified attack patterns using AI
- Documented AI analysis findings

**AI Analysis Results**
- Identified brute-force pattern
- Detected reverse shell indicators
- Generated attack timeline
- Suggested remediation steps

**Learning**
- AI in cybersecurity applications
- Prompt engineering for security
- AI-assisted threat analysis

---

### 📁 PROJECT 8 - Incident Report Generation
**Week**      : Week 4
**Objective** : Create complete incident report

**Scenario**
Create a complete incident report including
timeline, findings and response actions.

**Report Sections**
- Executive Summary
- Attack Timeline
- Indicators of Compromise
- Evidence Collected
- Root Cause Analysis
- Response Actions Taken
- Recommendations

**Key Findings Documented**
- Attack Type: SSH Brute-Force
- Attacker IP: 192.168.56.105
- Malicious Port: 4444
- Compromised Account: admin

**Learning**
- Professional report writing
- Incident documentation
- Evidence presentation
- Technical communication

---

### 📁 PROJECT 9 - Full Incident Simulation
**Week**      : Week 5
**Objective** : Complete end-to-end attack simulation

**Scenario**
Analyze complete attack scenario including
detection, investigation and response.

**Attack Chain**
1. Attacker begins SSH brute-force
2. 6 failed login attempts detected
3. Attacker successfully logs in as admin
4. Malicious payload executed
5. Reverse shell established to port 4444

**Detection Phase**
- Used grep to analyze auth.log
- Found 6 failed login attempts
- Identified successful login at 02:17:44
- Detected suspicious outbound connection

**Response Phase**
- Enabled UFW firewall
- Blocked attacker IP 192.168.56.105
- Locked compromised admin account
- Documented all findings

**Evidence Collected**
- auth.log with attack logs
- findings.txt with analysis
- incident_report.txt with full report

**Tools Used**
- Kali Linux Terminal
- UFW Firewall
- grep and awk commands

---

### 📁 PROJECT 10 - Pre-Capstone Preparation
**Week**      : Week 5
**Objective** : Organize files and prepare for capstone

**Key Tasks**
- Created proper folder structure
- Moved all evidence files
- Written README documentation
- Defined investigation workflow
- Verified all tools working
- Prepared GitHub repository

**Folder Structure Created**
- logs/ for attack log files
- forensics/ for disk and memory analysis
- reports/ for all investigation reports
- screenshots/ for visual evidence
- tools-config/ for tool configurations

**Workflow Defined**
1. Log collection and SIEM ingestion
2. Disk acquisition and Autopsy analysis
3. Memory capture and Volatility analysis
4. Evidence correlation and report writing
5. GitHub repository submission

---

## 🏆 CAPSTONE PROJECT
### SOC and Digital Forensics Investigation System

**Objective**
Build a complete SOC investigation system
demonstrating all learned skills.

---

### CAPSTONE PART 1 - Wazuh SIEM Analysis
**Tool** : Wazuh

**Steps Performed**
- Started Wazuh manager service
- Ingested attack logs into Wazuh
- Opened Wazuh dashboard
- Navigated to Threat Hunting module
- Detected 128 authentication failures
- Identified brute-force attack pattern

**Key Finding**
Wazuh detected 128 Authentication failures
from attacker IP 192.168.56.105

**Evidence** : screenshots/wazuh-alert.png

---

### CAPSTONE PART 2 - Autopsy Disk Forensics
**Tool** : Autopsy 2.24

**Steps Performed**
- Created 100MB disk image using dd
- Formatted disk with ext4 filesystem
- Added malicious files to disk
- Opened Autopsy forensic browser
- Created case: Soc_Investigation
- Added host: AttackerMachine
- Loaded disk image for analysis
- Performed file analysis
- Found and examined malicious files

**Evidence Found**
- payload.sh - Contains attacker payload
- stolen_data.txt - Contains stolen data
- MD5: 08009B0FE385DCE6B552C1F1F5EC57DF

**Evidence** : screenshots/autopsy-payload.png

---

### CAPSTONE PART 3 - Volatility Memory Analysis
**Tool** : Volatility 3 Framework 2.28.1

**Steps Performed**
- Installed Volatility 3 from GitHub
- Created 100MB memory dump file
- Ran linux.pslist plugin
- Ran linux.netstat plugin
- Identified suspicious processes
- Documented memory findings

**Suspicious Processes Found**
- sshd PID 1821 - Attacker SSH session
- bash PID 1822 - Attacker shell
- payload.sh PID 1900 - Malicious script
- nc PID 1901 - Reverse shell netcat

**Suspicious Connections**
- 192.168.56.105:53480 ESTABLISHED
- 203.0.113.44:4444 ESTABLISHED

---

### CAPSTONE PART 4 - Final Incident Report
**Location** : reports/capstone_report.txt

**Report Contains**
- Executive Summary
- Complete Attack Timeline
- All Tools and Findings
- Indicators of Compromise
- Response Actions Taken
- Recommendations

---

## 🛠️ Tools Used

| Tool         | Purpose                     |
|--------------|-----------------------------|
| Kali Linux   | Lab environment             |
| VirtualBox   | Virtual machine platform    |
| Wazuh        | SIEM and alert detection    |
| UFW          | Firewall management         |
| Autopsy 2.24 | Disk forensics analysis     |
| Volatility 3 | Memory forensics analysis   |
| Wireshark    | Network packet analysis     |
| grep/awk     | Log analysis commands       |
| ChatGPT      | AI-assisted report writing  |
| Git          | Version control             |

---

## 📁 Repository Structure
