# Evidence Matrix

Summary of the case evidence used in the final report. Source details are in [source_register.csv](source_register.csv). Individual claims and evidence labels are in [evidence_records.csv](evidence_records.csv). Colonial hearing locators use printed page numbers.

| Dimension | Colonial Pipeline | Change Healthcare |
|---|---|---|
| Entry and MFA | Employee credentials used on a legacy VPN without a required one-time code (`houseColonial`, p. 17). | Compromised credentials used on a Citrix portal without MFA (`wittyChange`, p. 5). |
| Access oversight | Legacy profile was not intended for use and was later disabled (`houseColonial`, pp. 14, 21). | Reason MFA was missing remained under investigation (`houseChange`, Finding 1). |
| Event timing | April 29 access to May 7 ransom-note discovery: eight calendar days (`houseColonial`, pp. 12, 17). | February 12 access to February 21 ransomware deployment: nine calendar days (`wittyChange`, pp. 4-5). |
| Containment | Precautionary shutdown. No indications of OT compromise reported (`houseColonial`, pp. 12-13, 40). | Data-center connectivity severed. No evidence of spread beyond Change reported (`wittyChange`, p. 4). |
| Response capability | Training, stop-work authority, and some manual operations described (`houseColonial`, p. 12). | Response and reconstruction described. Pre-incident exercise details are not established in the cited account (`wittyChange`, pp. 4, 7). |
| Service effects | Fuel shortages and panic buying (`houseColonial`, p. 13; `cisaColonial`, opening paragraph). | Prescription-insurance difficulties and pharmacy cash-flow problems (`crsChange`, p. 1). |
| Recovery | Began returning pipelines to service May 12 (`houseColonial`, p. 13). | By March 7, 99% of pre-incident pharmacies could process claims. Payment processing was about 86% of its pre-incident level at the May 1 hearing (`wittyChange`, pp. 7-8). |

MFA findings concern the exploited access paths. Reported containment does not establish segmentation effectiveness. The timing intervals have different endpoints and do not support a detection-speed ranking. Recovery milestones measure different services and do not support a recovery-speed ranking.
