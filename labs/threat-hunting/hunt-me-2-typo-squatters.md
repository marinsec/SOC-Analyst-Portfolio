# Threat Hunting - Hunt Me II: Typo Squatters

## Objective

Hunt for typo-squatting infrastructure: attacker-controlled domains imitating legitimate company or vendor domains to harvest credentials or deliver malware. 
This hunt focuses on DNS and web proxy telemetry instead of endpoint logs.

## Environment and Tools

* DNS and proxy/network telemetry in the SIEM
* Domain analysis: string similarity, registration signals, reputation checks
* Threat hunting methodology: hypothesis, query, pivot, conclude

## Approach

1. Formed a hypothesis that users had interacted with look-alike domains of known legitimate domains
2. Queried DNS and proxy logs for requested domains and compared them against known-good domains (edit distance, character swaps, similar TLDs)
3. Enriched candidate domains with registration and reputation signals to separate benign typos from malicious infrastructure
4. Correlated hits back to the requesting user, host and timestamp to assess exposure: whether credentials were submitted or payloads downloaded

## Findings

* Look-alike domain activity was confirmed in the DNS/proxy telemetry, with the fraudulent domains closely imitating legitimate ones - the classic typo-squatting pattern
* The exposure assessment tied specific internal hosts to the malicious domains, making the finding actionable for blocking and for user-level follow-up
* The confirmed indicators were packaged as IOC outputs suitable for feeding into blocking controls and threat intelligence platforms

## Lessons Learned

* Domain-based hunts need a systematic similarity approach, not eyeballing logs
* DNS and proxy telemetry is often the earliest and cheapest signal for this attack class
* Confirmed look-alike domains should feed straight into blocking and into MISP, closing the loop between hunting and detection
