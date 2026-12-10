# Detection Engineering with Sigma (SigHunt / DetectMare)

## Objective

Move from consuming detections to writing them. 
In SigHunt act as a Detection Engineer crafting Sigma rules from attack details collected by an Incident Response team. 
In DetectMare tune detections for a client (Meridian Defense Research Institute) after a silent incident where no detections fired.

## Environment and Tools

* Sigma rule format (YAML) and the TryHackMe Sigma Validator interface
* DetectMare lab: Splunk and SPL, detection-as-code workflow
* Windows Security Event Log (Event IDs 4624, 4625, 4688, 4720, 7045)
* MITRE ATT&CK for technique mapping

## Methodology

1. Reviewed the IR team's attack details and translated each observed behavior into a detection use case, defining malicious behavior and benign look-alikes up front
2. Identified the correct log source (product, service, category) and the minimum event fields required
3. Wrote the Sigma rule: selections, condition logic (including aggregation for threshold-based detections), false positives, level and ATT&CK tags
4. Validated each rule in the Sigma Validator against the attack logs until it matched the malicious activity and passed validation checks
5. In DetectMare, reviewed detections that failed to fire during the incident, tuned their logic and severity and verified the tuned rules against replayed telemetry

## Findings

* The initial rule set missed the incident because rules were written against generic indicators rather than the behaviors in the actual attack chain; tuning focused on behavior-based logic instead of static values
* Threshold-based aggregation logic (for example, one account authenticating across multiple hosts in a short window) proved the most reliable way to surface lateral movement without drowning in single-event noise
* Every rule that passed validation was mapped to its ATT&CK technique and paired with a documented triage response

## Lessons Learned

* The hardest part of a rule is not the syntax but defining false positives before tuning
* Log source selection determines everything: a rule is only as good as the telemetry behind it
* A silent incident is usually a detection engineering failure, not a visibility failure - the logs were there, the logic was not
