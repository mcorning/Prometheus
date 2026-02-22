---
type: misfit-cluster
domain: legislative
title: Legislative Misfits
context: "State and federal governance interfaces affecting FireWise programs in Sisters, OR"
severity_average: 4
pattern: [temporal, structural]
status: under_review
linked_forms: ["Civic/Legislature/Form - Rolling Grant Schedule.md"]
---
> ##### _"The rhythm of law must learn the rhythm of fire."_ — _Prometheus Dossier_
## Overview
State and federal legislative processes define the temporal rhythm of all downstream mitigation work.  
When those cycles drift out of sync with seasonal or local hazard realities, safety becomes reactive instead of adaptive.

---



| Misfit Variable | Description | Severity | Interaction |
|-----------------|--------------|-----------|--------------|
| Grant cycle mismatch | Funding windows close before implementation periods end | 5 | FireWise project continuity |
| Reactive legislation | Policy responds to disasters, not forecasts | 4 | County emergency management, insurer models |
| Statutory fragmentation | Conflicting mandates between state agencies | 4 | Coordination and compliance cost |
| Procedural inertia | Slow legislative update cycles | 3 | Temporal lag; delays local adaptation |
| Federal–state mismatch | Different definitions of “mitigation” | 3 | Eligibility conflicts for funding |

---

## Cluster Notes
- Primary pattern: **temporal misalignment** between hazard seasons and fiscal calendars  
- Secondary pattern: **structural fragmentation** among overlapping statutes  
- Tertiary symptom: **policy fatigue** in local implementers

---

## Hypothesis for Relief
**Form:** `Form – Rolling Grant Schedule`  
Adaptive funding framework allowing grant windows to roll seasonally and update dynamically as hazard conditions evolve.

*Measure of Success:*  
Decrease in project abandonment due to expired funding; increase in year-round FireWise activity.

---

## Links
```dataview
LIST FROM "Civic/Legislature"
WHERE type = "form" OR type = "misfit"
SORT file.name ASC
