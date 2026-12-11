# Threat Intelligence with MISP and OpenCTI

## Objective

Operate a working threat intelligence workflow: ingest and manage IOCs in MISP, build relationship-aware knowledge in OpenCTI and apply both to daily SOC triage instead of treating CTI as a separate silo.

## Environment and Tools

* MISP: events, attributes, objects, tags, galaxies, feeds, taxonomies (live lab instance with pre-ingested events)
* OpenCTI: intelligence pipeline, entity relationships, ATT&CK integration
* MITRE ATT&CK as the shared analysis framework

## Approach

1. Explored MISP data structures and the difference between an indicator, an object and a report
2. Worked a scenario event: started from a single file hash and pivoted through MISP attributes, objects and galaxies into the full campaign picture
3. Evaluated feed quality (confidence, age, relevance) before operational use
4. In OpenCTI, walked the intelligence pipeline from raw data to cold knowledge, navigating entities and relationships to build context around a threat
5. Applied both workflows to triage: enriching an alert's IOCs against MISP data and using OpenCTI context to judge severity and scope

## Findings

* Starting from one hash, MISP pivoting connected it to the wider campaign: related hashes, infrastructure, and threat actor attribution through galaxies and taxonomy tags
* OpenCTI's relationship model turned flat IOC lists into a navigable picture of actor, infrastructure and victims, which materially changed the assessment of scope
* High-confidence, recent attributes from curated feeds were operationally useful; stale bulk feeds produced mostly noise

## Lessons Learned

* Raw IOC feeds have limited value without context; relationships and confidence levels are what make intel operational
* MISP and OpenCTI solve different problems: sharing and distribution versus knowledge and analysis
* CTI is most useful inside the triage and hunt loop, not as a separate report
