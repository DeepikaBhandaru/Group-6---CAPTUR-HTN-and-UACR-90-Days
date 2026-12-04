**CAPTURING HTN: Recorded UACR Testing After Hypertension**

**Analytics use case:** Clinical characterization — proportion of eligible patients with a documented UACR result within 90 days of the qualifying index event.

**Study type:** Proposed retrospective observational cohort study; descriptive comparison before and after a preliminary calendar cutoff.

**Tags:** Hypertension; urine albumin-to-creatinine ratio (UACR); kidney health; laboratory testing; cohort characterization; OMOP CDM; phenotype evaluation.

**Study lead:** 

**Study team:** Group 6 — Leslie Trejo Mina, Deepika Bhandaru, Robert Nickl.

**Study lead OHDSI Forum tag:** 

**Study start date:** The preliminary plan is to review available historical data.

**Study end date:** Based on the participating data sources and follow-up availability.

**Protocol:** In development.

**Phenotype development:** Adapted from the CAPTURING-HTN parent cohort.

**Phenotype evaluation:** Preliminary ATLAS cohort generation and review are planned/in progress; validation and cross-site evaluation status to be confirmed.

**Study analysis package:** Not yet specified.

**Data partners:** Not yet specified.

**Publications:**

**Results explorer:** 

**Description**

CAPTURING HTN will examine how often adults with hypertension have a urine albumin-to-creatinine ratio (UACR) result recorded within 90 days of a qualifying index event, and whether the proportion differs before versus after a selected 2025 guideline cutoff. This descriptive analysis will adapt the parent CAPTURING-HTN cohort, review pregnancy and secondary-hypertension exclusions, and evaluate whether the available OMOP data support the intended definition of newly documented hypertension. The team will assess UACR measurement concepts, result availability, timing, observation periods, and variation in laboratory capture across data sources. A missing recorded UACR result will not be assumed to prove that testing did not occur. Results will describe observed patterns; a before-and-after difference alone will not establish that the guideline caused the difference.

**Preliminary research question**

Among adults with newly documented hypertension, what proportion have a qualifying UACR result recorded within 90 days of the index event, and how does that proportion differ before versus after the selected 2025 guideline cutoff?

**Preliminary phenotype and cohort definitions**

The following are working definitions:

| Element	| Preliminary definition or decision| 
| ---------| ----------------------------------| 
| Population |	Adults aged 18 years or older with hypertension.| 
| Parent cohort |	Existing CAPTURING-HTN parent definition.| 
| Index event |	The qualifying outpatient-coded event, hypertension diagnosis, or another event starts follow-up; the event date is not automatically the diagnosis date.| 
| Blood pressure |	Two elevated blood-pressure readings on separate visits.| 
| Prior history |	The preliminary project option specifies at least 12 months of prior observation without recorded hypertension.| 
| Exclusions |	Pregnancy and secondary hypertension.| 
| Outcome |	At least one qualifying UACR result recorded within 90 days of index.| 
| Observation |	The preliminary four cohorts require 90 days of post-index observation.| 
| Cutoff |	October 30, 2025 was used preliminarily.| 
| Follow-up and exit	|

**Preliminary ATLAS cohorts**
| Cohort ID |	Working label| 
| ----------| --------------| 
| 1544 |	Pre-cutoff — UACR result recorded| 
| 1545 | Pre-cutoff — no UACR result recorded| 
| 1546 | Post-cutoff — UACR result recorded| 
| 1547 |	Post-cutoff — no UACR result recorded| 

**Preliminary UACR concepts for review**
| OMOP | concept ID |	LOINC	Description | 
| ------| ----------| ----------------------| 
| 3034485 |	9318-7 | Albumin/Creatinine [Mass Ratio] in Urine | 
| 3022826	| 30000-4 | Microalbumin/Creatinine [Ratio] in Urine | 
| 3001802	| 14959-1	| Microalbumin/Creatinine [Mass Ratio] in Urine | 
| 3020682	| 32294-1	| Albumin/Creatinine [Ratio] in Urine | 

**Preliminary evaluation plan**

Document data availability, mapping, and UACR result/value/unit completeness at each participating source.
Generate the eligible hypertension cohort and inspect inclusion-rule attrition and index-event breakdowns.
Evaluate clinical plausibility, blood-pressure timing, and the distinction between newly documented and prevalent hypertension.
Check that UACR-recorded and no-result groups use the same concept set and window and do not overlap for the same person and index event.
Examine how the 90-day observation requirement affects inclusion, and how to handle incomplete follow-up and death.
Compare results across periods and sites, accounting for possible differences in patient mix, laboratory capture, and coding practices.
Document all decisions, versions, limitations, and any subsequent changes to the protocol.

**Privacy and governance**

Participating sites retain control of their data and follow their own approval and disclosure-review requirements. Share only results approved by the relevant data partner and follow site-specific small-cell and transmission rules.
