# Detection Engineering with Snort and Zeek

## Objective

Work network detection from both sides: write IDS rules in Snort for known-bad patterns and use Zeek with Zui for protocol-aware visibility into traffic that does not match any signature.

## Environment and Tools

* Snort 3: rule structure (header, options, alerting)
* Zeek logs (conn, dns, http, files) and Zui for log exploration
* Lab pcaps

## Approach

1. Analyzed traffic in Zui/Zeek logs to establish the normal protocol patterns of the lab network
2. Wrote Snort rules for specific malicious patterns (suspicious ports, payload content, protocol anomalies) and tuned them against the baseline
3. Used Zeek logs to answer questions Snort is not built for: file transfers, DNS behavior, HTTP object analysis
4. Combined both views for incident context: what alerted, and what the full session looked like

## Findings

* Signature-based alerts and Zeek session logs corroborated each other: each Snort match could be expanded into the full connection context in Zui, which is what makes the alert verifiable
* Zeek's structured logs turned network traffic into queryable data, enabling the same hypothesis-driven workflow used in endpoint hunting
* Tuned rules used content and context constraints from the baseline, cutting the false positive rate to near zero in the lab

## Lessons Learned

* Snort answers "is this pattern present?"; Zeek answers "what actually happened in this session?" - SOC teams need both
* IDS rules tuned without a baseline generate alert fatigue, which is worse than a missed rule
* The Silent Transfer-style file exfiltration scenarios show why file and DNS logs deserve standing monitoring, not just port-based rules
