# SOC Analyst Portfolio

## Portfolio Overview

This repository contains hands-on SOC analyst labs, detection projects and investigation writeups focused on log analysis, threat detection, phishing analysis, incident response, threat hunting and network traffic investigation.

The goal of this portfolio is to demonstrate practical defensive security skills using real-world SOC workflows and controlled lab environments.

## About Me

SOC Analyst focused on threat detection, log analysis, threat hunting, and incident response.

I build hands-on defensive security skills through practical labs, detection engineering projects and security tool usage in controlled environments such as TryHackMe. My work spans the full SOC workflow: alert triage, investigation, threat hunting, incident documentation and detection rule development.

* * *

## Featured Projects

### Phishing Email Analysis

Performed analysis of a suspicious phishing email, extracted indicators of compromise, inspected URLs and documented recommended defensive actions.

**Skills:** Email analysis, URL inspection, IOC extraction, phishing investigation  
**Mapped MITRE Technique:** T1566 - Phishing  
**Status:** Completed

* * *

### Brute Force Detection

Created a detection workflow for failed login attempts and suspicious authentication behavior, including alert logic and triage recommendations.

**Skills:** Log analysis, failed login detection, alert logic, SIEM fundamentals  
**Mapped MITRE Technique:** T1110 - Brute Force  
**Status:** Completed

* * *

### Windows Exploitation Awareness - Blue

Analyzed MS17-010/EternalBlue activity in a controlled TryHackMe lab environment and documented defensive lessons learned.

**Skills:** Windows security, vulnerability awareness, incident investigation  
**Mapped MITRE Technique:** T1210 - Exploitation of Remote Services  
**Status:** Completed

* * *

### Detection Engineering with Sigma

Developed detection rules in Sigma for suspicious authentication and process activity, validated them against lab telemetry and mapped each rule to MITRE ATT&CK.

**Skills:** Detection engineering, Sigma rule development, log source mapping, ATT&CK coverage  
**Mapped MITRE Technique:** T1059 - Command and Scripting Interpreter  
**Status:** Completed

* * *

### Threat Hunting - Hunt Me I: Payment Collectors

Executed a hypothesis-driven threat hunt starting from a phished Finance Director: pivoted across authentication, process, and network telemetry in the SIEM to uncover attacker foothold, persistence, and impact.

**Skills:** Threat hunting methodology, SIEM log pivoting, hypothesis development, anomaly triage  
**Mapped MITRE Technique:** T1566 - Phishing (initial access), full hunt chain  
**Status:** Completed

* * *

### Active Directory Attack Detection

Investigated simulated AD attack scenarios (initial access, credential attacks, lateral movement, post-exploitation) and built detections for each phase of the kill chain.

**Skills:** AD security monitoring, Kerberos/NTLM attack detection, lateral movement analysis, detection tuning  
**Mapped MITRE Techniques:** Multiple (credential attacks, lateral movement, post-exploitation)  
**Status:** Completed

* * *

### Threat Intelligence with MISP and OpenCTI

Operated a threat intelligence workflow: ingested IOC feeds into MISP, enriched and correlated events in OpenCTI and applied CTI to alert triage and hunt pivoting.

**Skills:** CTI lifecycle, IOC management, threat intel platforms, intelligence-driven triage  
**Framework:** ATT&CK-informed threat intelligence workflows  
**Status:** Completed

* * *

### Static Malware Analysis with YARA

Performed static analysis of malicious documents and binaries, wrote YARA rules for malware identification and threat hunting and documented behavioral indicators.

**Skills:** Static malware analysis, YARA rule writing, malicious document triage, IOC extraction  
**Mapped MITRE Technique:** T1204 - User Execution  
**Status:** Completed

* * *

### Capstone - Volt Typhoon Intrusion Investigation

Worked a full capstone intrusion case end-to-end: alert triage across multiple log sources, timeline reconstruction, ATT&CK mapping, impact assessment and a written incident report with remediation recommendations.

**Skills:** Full investigation lifecycle, multi-source SIEM analysis, incident reporting, remediation planning  
**Mapped MITRE Techniques:** T1047 - Windows Management Instrumentation, T1003.003 - NTDS, T1505.003 - Web Shell (full attack chain)  
**Status:** Completed

* * *

## Skills

* Log Analysis
* Threat Detection
* Threat Hunting
* Incident Response
* Network Traffic Analysis
* SIEM (Splunk, ELK, Wazuh)
* Detection Engineering (Sigma, Snort)
* Threat Intelligence (MISP, OpenCTI)
* Static Malware Analysis (YARA)
* Active Directory and Cloud Monitoring (AD, M365, AWS)

* * *

## Labs & Writeups

| Category                    | Lab / Project                                    | Skills Demonstrated                                                                                 | Status    |
| --------------------------- | ------------------------------------------------ | --------------------------------------------------------------------------------------------------- | --------- |
| TryHackMe                   | [SOC Level 1](labs/tryhackme/soc-level-1.md)     | SOC fundamentals, alert triage, investigation workflow                                              | Completed |
| TryHackMe                   | [SOC Level 2](labs/tryhackme/soc-level-2.md)     | Threat hunting, detection engineering, CTI, AD/M365/AWS monitoring, malware analysis, IR lifecycle  | Completed |
| TryHackMe                   | [Blue](labs/tryhackme/blue.md)                   | Windows exploitation awareness, MS17-010 analysis, incident investigation                           | Completed |
| Detection Engineering       | [Sigma Rule Development (SigHunt / DetectMare)](labs/detection-engineering/sigma-rule-development.md) | Sigma rules, detection validation, ATT&CK mapping                                          | Completed |
| Threat Hunting Project      | [Hunt Me I: Payment Collectors](labs/threat-hunting/hunt-me-1-payment-collectors.md) | Hunt hypothesis, SIEM log pivoting, anomaly triage                                          | Completed |
| Threat Hunting Project      | [Hunt Me II: Typo Squatters](labs/threat-hunting/hunt-me-2-typo-squatters.md) | Domain threat hunting, DNS analysis, infrastructure analysis                                | Completed |
| AD Detection Project        | [Active Directory Attack Detection](labs/ad-detection/active-directory-attack-detection.md) | Credential attack and lateral movement detection                                       | Completed |
| CTI Project                 | [Threat Intelligence with MISP and OpenCTI](labs/cti/misp-opencti-threat-intelligence.md) | IOC management, intel enrichment, intelligence-driven triage                            | Completed |
| CTI Project                 | [Trooper - Campaign Reconstruction](labs/cti/trooper-campaign-reconstruction.md) | Campaign reconstruction, ATT&CK profiling, attribution analysis                                   | Completed |
| Malware Analysis Project    | [Static Malware Analysis with YARA (MalBuster)](labs/malware-analysis/yara-static-malware-analysis.md) | Static analysis, YARA rules, malicious document triage                              | Completed |
| Network Detection Project   | [Detection Engineering with Snort / Zeek](labs/network-detection/snort-zeek-traffic-analysis.md) | IDS rule writing, network monitoring, packet analysis                                 | Completed |
| SIEM Project                | [Wazuh Rules and Osquery (Monday Monitor)](labs/siem/wazuh-rules-osquery.md) | Wazuh rule building, endpoint telemetry, osquery queries                                     | Completed |
| Capstone Project            | [Volt Typhoon Intrusion Investigation](labs/capstones/volt-typhoon-investigation.md) | End-to-end investigation, multi-source triage, incident reporting                            | Completed |
| Detection Project           | [Brute Force Detection](labs/brute-force-detection/) | Log analysis, failed login detection, basic alert logic                                         | Completed |
| Detection Project           | [Phishing Analysis](labs/phishing-analysis.md)   | Email analysis, URL inspection, IOC extraction                                                      | Completed |
| Social Engineering Analysis | [Suspicious Data Entry Job Advertisement Analysis](labs/Suspicious-Data-Entry-Job-Advertisement-Analysis.md) | Scam detection, social engineering analysis, OSINT mindset, risk assessment, incident documentation | Completed |

* * *

## SOC Investigation Methodology

For each investigation or detection project, I follow a structured SOC workflow:

1.  Identify the alert or suspicious activity
2.  Collect relevant logs, artifacts, and indicators
3.  Analyze suspicious behavior and possible impact
4.  Extract indicators of compromise where applicable
5.  Map findings to MITRE ATT&CK when possible
6.  Document findings, lessons learned, and defensive recommendations

For proactive work, I apply a threat hunting loop: define a hypothesis, query telemetry, analyze results and convert confirmed findings into new detections.

* * *

## Detection Logic Examples

### Brute Force Detection Logic

Possible indicators:

*   Multiple failed login attempts from the same source IP
*   Failed logins against multiple user accounts
*   High number of authentication failures in a short time window
*   Successful login shortly after repeated failures

Example Splunk-style query:

```
index=windows EventCode=4625
| stats count by src_ip, user
| where count > 5
```

Recommended response:

*   Review source IP reputation
*   Check affected user accounts
*   Look for successful login events after failed attempts
*   Escalate if activity appears suspicious

* * *

### Phishing Investigation Logic

Key checks:

*   Sender domain reputation
*   Reply-To mismatch
*   Suspicious URLs or shortened links
*   Attachment type and behavior
*   Urgency or credential-harvesting language
*   Extracted indicators of compromise such as sender, domain, URL, IP address and file hash

Recommended response:

*   Do not interact with suspicious links or attachments
*   Extract and document IOCs
*   Check whether similar emails were received by other users
*   Block malicious domains or URLs where applicable
*   Report and escalate according to incident response procedures

* * *

### Threat Hunting Example Logic

Hunt hypothesis example: an attacker with valid credentials performs reconnaissance followed by lateral movement within a short time window.

Possible indicators:

*   Rare account logons on unusual hosts
*   Enumeration activity (net commands, directory queries) following a new logon
*   Authentication across multiple hosts from a single source in a short window

Example Sigma-style rule:

```yaml
title: Suspicious Interactive Logons Across Multiple Hosts
status: experimental
description: Detects an account authenticating interactively on several hosts in a short window, possible lateral movement.
logsource:
    product: windows
    service: security
detection:
    selection:
        EventID: 4624
        LogonType: 2
    condition: selection | count(DeviceName) by AccountName > 3
falsepositives:
    - Service accounts used interactively by administrators
level: high
tags:
    - attack.lateral_movement
    - attack.t1078
```

Recommended response:

*   Validate whether the account behavior matches the user's role
*   Correlate with process creation events on the involved hosts
*   Check for persistence mechanisms on affected endpoints
*   Escalate to IR if activity cannot be attributed to normal behavior

* * *

## Investigation Report Format

Each investigation follows this structure:

1.  Alert or suspicious activity summary
2.  Initial indicators
3.  Log/source analysis
4.  Timeline of activity
5.  MITRE ATT&CK mapping
6.  Impact assessment
7.  Recommended remediation
8.  Lessons learned

* * *

## MITRE ATT&CK Coverage

This portfolio includes mapping to MITRE ATT&CK techniques where applicable:

| Technique                            | ID        | Related Lab / Project                             |
| ------------------------------------ | --------- | ------------------------------------------------- |
| Phishing                             | T1566     | Phishing Analysis / Hunt Me I: Payment Collectors |
| Brute Force                          | T1110     | Brute Force Detection                             |
| Exploitation of Remote Services      | T1210     | Blue                                              |
| Command and Scripting Interpreter    | T1059     | Sigma Rule Development                            |
| Account Discovery                    | T1087     | SOC Level 1 / Windows Investigation               |
| User Execution                       | T1204     | Static Malware Analysis with YARA                 |
| Windows Management Instrumentation   | T1047     | Volt Typhoon Capstone                             |
| OS Credential Dumping (NTDS)         | T1003.003 | Volt Typhoon Capstone                             |
| Server Software Component: Web Shell | T1505.003 | Volt Typhoon Capstone                             |

* * *

## Windows Event IDs Covered

| Event ID | Description          | Related Project                           |
| -------- | -------------------- | ----------------------------------------- |
| 4624     | Successful logon     | Brute Force Detection                     |
| 4625     | Failed logon         | Brute Force Detection                     |
| 4688     | Process creation     | Windows Investigation                     |
| 4720     | User account created | Account Discovery / Windows Investigation |
| 7045     | Service installed    | Windows Investigation / IR Case           |

* * *

## Tools

* Splunk
* Elastic Stack (Elasticsearch, Logstash, Kibana, Elastic Defend)
* Sigma
* YARA
* Wazuh
* Osquery
* MISP
* OpenCTI
* Snort
* Zeek
* Zui
* Atomic Red Team
* Wireshark
* tcpdump
* Linux

* * *

## Focus Areas

* Brute Force Detection
* Phishing Analysis
* Threat Hunting
* Detection Engineering (Sigma)
* Active Directory Security Monitoring
* Threat Intelligence
* Static Malware Analysis
* Incident Response Workflow
* Suspicious Network Activity
* Log Investigation

* * *

## Currently Improving

* Advanced Sigma rule development and tuning
* Detection-as-code workflows
* AI and automation in detection engineering
* Cloud detection beyond AWS (Azure, Microsoft Sentinel)
* M365 and Entra ID detection coverage
* Purple team exercises and adversary emulation with Atomic Red Team

* * *

## Contact

* [LinkedIn](https://www.linkedin.com/in/marin-jozanovich/)

* * *

## Disclaimer

All labs, writeups and detection projects in this repository were completed in legal and controlled environments such as TryHackMe, Hack The Box or a personal home lab.

This repository is created for educational, defensive and portfolio purposes only.
