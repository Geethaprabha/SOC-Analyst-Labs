# SOC-Analyst-Labs
first repository
# SOC Analyst Home Lab Projects

## About Me

I am building practical cybersecurity skills with a focus on Security Operations Center (SOC) analysis, security monitoring, threat detection, and incident investigation.

This repository documents my hands-on SOC lab exercises using Splunk, simulated security logs, and common attack scenarios.

## Projects and Investigations

### 1. Brute Force Attack Investigation

**Objective:** Identify repeated failed login attempts and suspicious authentication activity.

**Activities:**
- Analysed Windows Security Event Logs.
- Identified repeated failed login attempts (Event ID 4625).
- Correlated successful login events (4624).
- Investigated account lockout events (4740).
- Reviewed privileged logon activity (4672).
- Identified suspicious activity after authentication.

**MITRE ATT&CK:** T1110 – Brute Force.

### 2. Phishing Email Investigation

**Objective:** Investigate suspicious emails and identify possible credential compromise.

**Activities:**
- Analysed sender email addresses and domains.
- Checked SPF, DKIM, and DMARC authentication results.
- Reviewed suspicious URLs and domain reputation using threat intelligence.
- Identified phishing email indicators.
- Correlated email gateway and proxy logs to determine whether users clicked suspicious links.
- Considered whether credentials were submitted.

**Phishing types studied:**
1.**Email Phishing** – Fake emails used to steal information.
2.**Spear Phishing** – Fake emails targeting a specific person.
3.**Whaling – Phishing**- targeting senior executives.
4.**Smishing** – Fake messages sent through SMS.
5.**Vishing** – Fraudulent phone calls to steal information.
6.**Clone Phishing** – Copying a genuine email and replacing its link or attachment with a malicious one

**Common Types of Malware:**
1. **Virus** – Attaches to files and spreads when executed.
2. **Worm** – Spreads automatically across systems and networks.
3. **Trojan** – Pretends to be legitimate software but performs malicious activities.
4. **Ransomware** – Encrypts files and demands payment.
5. **Spyware** – Secretly monitors user activities and collects information.
6. **Adware** – Displays unwanted advertisements.
7. **Rootkit** – Hides malicious activities and provides unauthorized access.
8. **Keylogger** – Records keyboard keystrokes to steal information.
9. **Botnet** – A group of compromised devices controlled by an attacker.
    
**MITRE ATT&CK:** T1566 – Phishing.

### 3. Proxy Log Analysis

**Objective:** Identify suspicious web access and investigate potentially malicious URLs.

**Activities:**
- Analysed proxy logs for suspicious domains and URLs.
- Reviewed source IP, destination IP, timestamps, and HTTP status codes.
- Identified blocked and allowed web requests.
- Correlated proxy activity with phishing incidents.
- Investigated whether users accessed suspicious websites.

### 4. Suspicious PowerShell Execution

**Objective:** Investigate potentially malicious PowerShell activity on Windows endpoints.

**Activities:**
- Analysed Windows Event ID 4688 (Process Creation).
- Reviewed process command-line arguments.
- Identified suspicious encoded or hidden PowerShell commands.
- Investigated parent-child process relationships.
- Checked whether PowerShell was launched by unusual applications such as Microsoft Word.
- Correlated endpoint activity with network connections.

**MITRE ATT&CK:** T1059.001 – PowerShell.

### 5. Persistence Investigation

**Objective:** Identify suspicious activities that may allow an attacker to maintain access to a compromised system.

**Activities:**
- Investigated suspicious scheduled task creation.
- Reviewed startup folder and autostart activity.
- Analysed suspicious executable activity.
- Correlated process creation and network connections.
- Identified potential persistence indicators.

**MITRE ATT&CK:** T1547 – Boot or Logon Autostart Execution.

### 6. Firewall Log Analysis

**Objective:** Monitor network traffic and identify suspicious or blocked connections.

**Activities:**
- Analysed firewall allow and block events.
- Reviewed source and destination IP addresses.
- Investigated source and destination ports.
- Identified repeated blocked connection attempts.
- Practised IP enrichment and geolocation analysis where applicable.

## MITRE ATT&CK Framework – All 14 Tactics

MITRE ATT&CK is a knowledge base of adversary tactics and techniques. It helps SOC analysts understand attacker behaviour, map security events, and investigate potential threats.

The 14 Enterprise ATT&CK tactics are:

1. **Reconnaissance** – Gathering information about the target before an attack.
2. **Resource Development** – Preparing infrastructure, accounts, and resources for an attack.
3. **Initial Access** – Gaining initial entry into the target environment.
4. **Execution** – Running malicious commands, scripts, or code.
5. **Persistence** – Maintaining access to a compromised system.
6. **Privilege Escalation** – Obtaining higher-level permissions.
7. **Defense Evasion** – Avoiding or bypassing security detection.
8. **Credential Access** – Stealing passwords, credentials, or authentication tokens.
9. **Discovery** – Gathering information about systems, accounts, and networks.
10. **Lateral Movement** – Moving from one compromised system to another.
11. **Collection** – Gathering data of interest to the attacker.
12. **Command and Control** – Communicating with compromised systems.
13. **Exfiltration** – Transferring stolen data outside the organization.
14. **Impact** – Disrupting systems, services, or data.

### MITRE ATT&CK Techniques Practised / Studied

| Technique ID | Technique | Description |
|---|---|---|
| T1110 | Brute Force | Attempting to obtain credentials through repeated guesses |
| T1566 | Phishing | Using phishing messages to gain access |
| T1059.001 | PowerShell | Executing commands through PowerShell |
| T1547 | Boot or Logon Autostart Execution | Maintaining persistence through startup mechanisms |

## Cyber Kill Chain – 7 Stages

The Cyber Kill Chain is a seven-stage model developed by Lockheed Martin to describe the progression of a cyberattack.

1. **Reconnaissance** – The attacker gathers information about the target.
2. **Weaponization** – The attacker prepares a malicious payload.
3. **Delivery** – The malicious payload is delivered through email, websites, or other methods.
4. **Exploitation** – A vulnerability or user action triggers the attack.
5. **Installation** – Malware or other malicious components are installed.
6. **Command and Control (C2)** – The attacker establishes communication with the compromised system.
7. **Actions on Objectives** – The attacker performs the intended activity, such as data theft or disruption.

### MITRE ATT&CK vs Cyber Kill Chain

- **MITRE ATT&CK:** Provides detailed adversary tactics and techniques to understand and detect attacker behaviour.
- **Cyber Kill Chain:** Describes seven stages through which a cyberattack may progress.

Both frameworks help SOC analysts understand, investigate, and respond to security incidents.

## Tools and Technologies

- Splunk Enterprise
- Splunk Cloud
- Search Processing Language (SPL)
- Windows Security Event Logs
- Firewall Logs
- Proxy Logs
- Threat Intelligence
- MITRE ATT&CK Framework
- Cyber Kill Chain

## Skills Practised

- Security monitoring and log analysis
- SIEM searches and SPL queries
- Brute force detection
- Phishing investigation
- Suspicious URL and domain analysis
- PowerShell process investigation
- Persistence detection
- Firewall and proxy log analysis
- Event correlation
- Incident documentation and escalation

## Learning Goals
Continuously improving practical SOC Analyst skills through hands-on security investigations, SPL queries and simulated incident scenarios.



