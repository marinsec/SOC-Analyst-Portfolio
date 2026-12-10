# Threat Hunting - Hunt Me I: Payment Collectors

## Objective

A Finance Director was recently phished. 
Hunt through the provided logs to determine what damage was done: where the attacker got in, what they did afterwards and whether any payment fraud was attempted. 
Work proactively from a hypothesis instead of waiting for alerts.

## Environment and Tools

* SIEM with authentication, process, and network telemetry
* Threat hunting methodology: hypothesis, query, pivot, conclude
* MITRE ATT&CK for structuring findings

## Approach

1. Started from the confirmed initial access (phishing directed at the Finance Director) and formed hypotheses for each next attacker step: execution, credential access, persistence, and payment-related fraud activity
2. Queried authentication telemetry for logons tied to the compromised user outside their normal pattern
3. Pivoted into process and network logs to follow the attacker's activity chain, correlating timestamps across sources
4. Reconstructed the intrusion timeline and separated confirmed malicious activity from legitimate finance-department behavior

## Findings

* The phishing led to compromise of the Finance Director's account, which the attacker then used for follow-on activity aimed at payment redirection
* The attack chain confirmed the hunt hypothesis: the initial phishing alert was only the entry point and the real damage happened in the steps after the click
* Key evidence came from correlating authentication events with process and network activity rather than from any single log source

## MITRE ATT&CK Mapping

* T1566 - Phishing (initial access)
* T1078 - Valid Accounts (account misuse after compromise)

## Lessons Learned

* A phishing alert is only the beginning: the real question is what happened after the click
* Pivoting between log sources (auth, process, network) is where the hunt produces value
* Finance-role mailboxes justify priority hunting: they are the direct target for fraud, not just a stepping stone
