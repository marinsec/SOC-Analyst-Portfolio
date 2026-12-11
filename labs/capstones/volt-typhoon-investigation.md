# Capstone - Volt Typhoon Intrusion Investigation

## Objective

Investigate a suspected intrusion by the APT group Volt Typhoon: retrace the attacker's steps across a two-week timeframe using multiple log sources in Splunkand produce a full investigation report.

## Scenario

The SOC detected activity consistent with Volt Typhoon, an APT known for targeting high-value organizations with living-off-the-land techniques. Public reporting documents the group's use of LOLBins (notably WMIC), web shell persistence and credential dumping. The environment provides ADSelfService Plus logs, Windows event logs and additional sources covering the two-week attack window.

## Environment and Tools

* Splunk (SPL, multiple indexes)
* MITRE ATT&CK for structuring the attack chain
* Public threat intelligence on Volt Typhoon TTPs

## Investigation Approach

1. **Initial access:** combed the ADSelfService Plus logs and retraced the attacker's exploitation of the self-service password management solution, identifying the account takeover through password manipulation
2. **Persistence:** confirmed creation of a new administrator account shortly after the takeover, used as a fallback foothold
3. **Execution:** traced LOLBin activity, including WMIC commands used for host information gathering across servers, characteristic of Volt Typhoon's living-off-the-land approach
4. **Credential access and staging:** identified the use of ntdsutil to create a copy of the AD database, followed by staging of the copied database onto a web server and archive compression
5. **Persistence (web):** identified web shells disguised as legitimate files maintaining remote access to the server
6. **Correlation:** joined findings across all log sources into a single timeline and validated each step against public Volt Typhoon TTP reporting

## Key Findings

* The intrusion followed the documented Volt Typhoon playbook end to end: exploit of a public-facing enterprise service, LOLBin execution, NTDS extraction and web shell persistence
* The two-week dwell time was possible because each individual step looked like legitimate administrative activity; only the chain was malicious
* Administrator-level credential compromise plus AD database exposure imply a full domain trust reset scenario, not just single-host remediation

## MITRE ATT&CK Mapping

| Technique                             | ID        | Phase             |
| ------------------------------------- | --------- | ----------------- |
| Exploitation of Public-Facing Application | T1190 | Initial access    |
| Account Manipulation                  | T1098     | Persistence       |
| Windows Management Instrumentation    | T1047     | Execution         |
| OS Credential Dumping (NTDS)          | T1003.003 | Credential access |
| Server Software Component: Web Shell  | T1505.003 | Persistence       |

## Impact Assessment and Remediation

* Domain-wide credential resets, including the compromised and attacker-created accounts
* Patching and exposure review of the exploited edge service
* Web shell hunting across all web-facing servers (the same persistence class is likely re-attempted)
* Standing detections for LOLBin execution chains and ntdsutil usage, mapped to the ATT&CK table above

## Lessons Learned

* APT investigations reward TTP research as much as query skill: knowing Volt Typhoon's habits told me where to look before writing a single query
* LOLBin abuse means defenders must detect on behavior chains, not on rare binaries
* A two-week dwell time shows why retroactive hunting matters: the evidence was in the logs the whole time; nobody connected it until the hunt
