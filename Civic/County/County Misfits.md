---
type: misfit-cluster
domain: county
title: County Misfits
context: "Deschutes County governance and operational interfaces impacting wildfire mitigation in Sisters, OR"
severity_average: 4
pattern: [interpretive, temporal]
status: under_review
linked_forms: ["Civic/County/Form - County-FireWise Bridge.md"]
---
> _"Bridges of governance are built from shared timing and shared trust."_ — _Prometheus Dossier_
> 
## Overview
Deschutes County functions as the hinge between state policy and city implementation.  
Misfits often arise from interpretation drift, timing gaps, or capacity limits within county departments.

---

## Identified Misfit Variables

| Misfit Variable | Description | Severity | Interaction |
|-----------------|--------------|-----------|--------------|
| Policy interpretation drift | County ordinances diverge from state intent | 4 | Legislative compliance |
| Zoning-code rigidity | FireWise retrofits conflict with land-use constraints | 5 | Property development, planning |
| Data-flow latency | County reports reach state agencies months late | 3 | Fire planning, grant renewal |
| Staff capacity shortfall | Limited personnel for inspection and outreach | 4 | Enforcement consistency |
| Budget misalignment | County fiscal year offsets grant timelines | 3 | Temporal lag with legislature |

---

## Cluster Notes
- **Primary pattern:** interpretive misalignment between county and state mandates  
- **Secondary pattern:** resource constraint within implementation channels  
- **Tertiary symptom:** citizen frustration due to inconsistent enforcement  

---

## Hypothesis for Relief
**Form:** `Form – County-FireWise Bridge`  
A joint operations protocol aligning county planning cycles with FireWise seasonal programs and state funding.

*Measure of Success:*  
Improved grant uptake and reduced variance in code enforcement across unincorporated areas.

---

## Links
```dataview
LIST FROM "Civic/County"
WHERE type = "form" OR type = "misfit"
SORT file.name ASC
