# Active Directory Attack Detection

## Objective

Investigate simulated Active Directory attack scenarios across the full kill chain - initial access, credential attacks, lateral movement and post-exploitation - and define detections for each phase.

## Environment and Tools

* Windows Domain Controller and endpoint telemetry (Security Event Log, Sysmon)
* AD attack behaviors: password spraying, Kerberos abuse, remote execution, directory replication
* SIEM for event correlation

## Approach by Phase

**Initial access:** reviewed authentication and service logs for signs of first foothold on domain-joined systems.

**Credential attacks:** hunted for password spraying patterns (one source, many accounts) and Kerberos attack indicators in 4768/4769/4776 ticket activity, distinguishing attack patterns from normal service authentication.

**Lateral movement:** correlated remote logons (4624 Type 3, 4648 explicit credentials) with remote execution artifacts (7045 service installs, WMI/PsExec-style process creation) to separate admin activity from attacker movement.

**Post-exploitation:** looked for directory replication and data access patterns outside the baseline, plus persistence artifacts such as new privileged accounts (4720).

## Findings

* Single events were never conclusive: every confirmed attack phase required correlating at least two event types (for example, explicit-credential logons plus service installs)
* Password spraying was reliably detectable through failure-to-success transitions across many accounts from one source, while remaining invisible at the single-account level
* The completed detections covered each kill-chain phase and are documented as reusable detection ideas with their Event ID sets

## Lessons Learned

* AD attacks generate normal-looking events; detection comes from relationships (who, from where, to how many hosts), not single events
* Baseline knowledge of legitimate admin behavior is essential to avoid drowning in false positives
* Credential attack detection must combine multiple Event IDs; any single one is too noisy
