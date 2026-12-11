# Wazuh Rules and Osquery (Monday Monitor)

## Objective

Test and improve endpoint monitoring with Wazuh for the Swiftspend environment: understand the manager-agent architecture and rule pipeline, write custom detection rules and use Osquery as a state-based investigation layer.

## Environment and Tools

* Wazuh: manager, agents, decoders, custom rules, alert dashboard
* Osquery: SQL queries against endpoint state
* Monday Monitor capstone environment (Swiftspend endpoint telemetry)

## Approach

1. Navigated the Wazuh dashboard and traced how endpoint logs flow from agent through decoding to rule matching and alerting
2. Analyzed existing rules and alert levels to find coverage gaps against the scenario activity
3. Wrote custom rules for the uncovered behaviors and tuned severity levels to keep the alert queue clean
4. Used Osquery to ask state-based questions of the endpoints (running processes, users, services, listening ports) that log-based rules cannot answer

## Findings

* The default rule set produced coverage gaps on the scenario activity; custom rules written for those behaviors restored detection, confirmed by alerts firing on replayed activity
* Osquery investigations resolved questions the Wazuh alerts raised but could not answer, such as current process and service state on the affected endpoints
* Severity tuning reduced noise on benign system activity without losing the true positives

## Lessons Learned

* Wazuh rule quality determines analyst experience: wrong severity levels bury real alerts
* Osquery and log rules are complementary: logs show what happened, Osquery shows what is true right now
* Open-source SIEM stacks make detection engineering accessible in a home lab with zero licensing cost
