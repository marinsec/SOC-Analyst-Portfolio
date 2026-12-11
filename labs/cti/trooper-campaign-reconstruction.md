# CTI Challenge - Trooper (Unmasking APT X)

## Objective

Use CTI skills to reconstruct a threat campaign from scattered indicators and unmask the hidden threat actor behind it ("APT X").

## Approach

1. Collected and normalized the campaign indicators provided in the scenario
2. Enriched each indicator class (hashes, domains, IPs, TTPs) and clustered overlapping evidence
3. Mapped observed behaviors to MITRE ATT&CK and compared the resulting TTP profile against known threat actor profiles
4. Concluded with an attribution assessment based on the combination of infrastructure overlap and behavioral fit, not on any single indicator

## Findings

* The campaign's TTP profile and infrastructure patterns converged on a known threat actor, demonstrating that attribution is achievable from behavioral evidence alone when structured correctly
* The ATT&CK mapping was the decisive analysis step: technique overlap separated the true actor from superficially similar candidates

## Lessons Learned

* Attribution is a process of elimination built on TTPs, not a guess based on one IOC
* Structured CTI tooling (OpenCTI-style modeling) makes campaign reconstruction repeatable rather than intuition-driven
