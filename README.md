

This repository documents a collection of cybersecurity projects covering Threat Hunting, Malware Analysis, Vulnerability Management, Network Defense, Incident Response, and Risk Assessment.  
These projects are designed to simulate real-world SOC (Security Operations Center) scenarios using open-source tools.

Threat Hunting

Objective: Detect suspicious PowerShell activity using Elastic Security and Sigma rules.

Key Tools:  
• Elastic Security (SIEM)  
• Sigma (Detection rules)  
• Windows 11 VM  

Method:  
• Captured Event ID 4688 logs.
• Created a Sigma rule to identify PowerShell executions using -Command, Invoke-Expression, or EncodedCommand.
• Converted the rule into a KQL query for Elastic.

Results:  
Found PowerShell activities:
| Timestamp | Process | Command Line | Result |
|------------|----------|--------------|--------|
| 2026-04-26 10:00 | powershell.exe | -Command Write-Host Test | Safe |
| 2026-04-26 10:05 | powershell.exe | Get-Process | Normal |

MITRE Mapping:  
• T1059 (Command and Scripting Interpreter)  
• T1059.001 (PowerShell)

Malware Analysis Basics

Objective: Perform static and dynamic analysis on a safe executable (calc.exe).

Tools:  
• strings, grep  
• Ubuntu VM (REMnux style)  
• Hybrid Analysis

Findings:  
• Static: Only normal Windows DLLs detected (KERNEL32.dll, SHELL32.dll, etc.)  
• Dynamic: No network connections or persistence detected.  

Conclusion: calc.exe is benign.

Vulnerability Management

Objective: Identify and manage vulnerabilities in Metasploitable2 using OpenVAS and DefectDojo.

Workflow:
Scanned target using OpenVAS.
Exported an XML report.
Imported it into DefectDojo for categorization and tracking.

Critical Findings:
| Vulnerability | CVSS | Description |
|----------------|------|--------------|
| VSFTPD Backdoor | 9.8 | Remote root shell access |
| MySQL Default Credentials | 9.8 | Weak authentication |
| Apache Ghostcat AJP RCE | 9.8 | Remote code execution in Tomcat |

Remediation:
• Patch or remove vulnerable services.
• Harden MySQL and Tomcat configurations.
• Regular updates and firewall enablement.

Outcome: Complete vulnerability management lifecycle demonstrated.

Network Defense with Suricata

Objective: Use Suricata IDS to detect and log malicious traffic.

Setup:
• Suricata on Ubuntu IDS VM (192.168.59.146)
• Kali Linux attacker VM (192.168.59.129)

Custom Rules:
``c
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000002;)
alert ip 192.168.59.129 any -> any any (msg:"Kali Traffic Detected"; sid:1000003;)
`

Results:
Suricata detected ICMP and Kali-originating traffic in real-time logs.

MITRE Mapping:
| Alert | Tactic | Technique | ID |
|--------|---------|------------|----|
| ICMP Ping Detected | Discovery | Network Service Discovery | T1046 |
| Kali Traffic Detected | Command and Control | Application Layer Protocol | T1071 |

Incident Response Simulation

Title: Phishing Attack Simulation with Velociraptor & MITRE Caldera

Process:
Caldera simulated phishing via PowerShell payload (splunkd.exe).
Velociraptor collected artifacts from the compromised Windows machine.

Findings:
• Suspicious process C:\Users\Public\splunkd.exe
• Outbound connection to attacker IP 192.168.59.129

Conclusion:  
Confirmed successful compromise. Rapid detection and response through Velociraptor.

Risk Assessment

Scenario:  
• Single Loss Expectancy (SLE): $10,000  
• Annual Rate of Occurrence (ARO): 0.2

Annual Loss Expectancy (ALE):
$$
ALE = SLE × ARO = 10,000 × 0.2 = \$2,000
$$

Risk Matrix (5×5):  
Impact × Likelihood model used for qualitative assessment.

Incident Response Report

Summary:  
Phishing simulation detected and contained.  
No data loss occurred.

Timeline:
| Time | Action |
|------|---------|
| 10:00 | Email delivered |
| 10:05 | User clicked link |
| 10:06 | Alert triggered |
| 10:10 | Response started |
| 10:15 | Isolation done |
| 10:25 | Credentials reset |

Mitigation:  
• Block malicious domain  
• User awareness training  
• Reset credentials  

Capstone Project

Attack: VSFTPD 2.3.4 Backdoor exploited on Metasploitable2.  
Tool: Metasploit  
Result: Root shell access (UID 0).  
Detection: Wazuh alert (T1190 - Exploit Public-Facing Application).  
Containment: Blocked attacker IP via firewall (sudo ufw deny from 192.168.59.129).  

Recommendations:
• Patch vulnerabilities  
• Disable unused services  
• Introduce continuous SIEM monitoring  

Final Outcome

This compilation demonstrates:
• Threat detection engineering  
• Malware and vulnerability analysis  
• IDS rule creation and testing  
• Full incident response simulation  
• SOC-level reporting and risk management  

