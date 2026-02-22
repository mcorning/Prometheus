---
type: misfit-cluster
domain: city
title: City Misfits
context: "City of Sisters administrative and community interfaces affecting local FireWise resilience"
severity_average: 3
pattern: [behavioral, structural]
status: under_review
linked_forms: ["Civic/City/Form - Rolling Grant Schedule.md"]
---

## Overview
The City of Sisters operates closest to residents, where sociocultural and procedural misfits converge.  
Here, safety depends on bandwidth, coordination, and the shared perception of civic legitimacy.

---

## Identified Misfit Variables

| Misfit Variable | Description | Severity | Interaction |
|-----------------|--------------|-----------|--------------|
| Volunteer fatigue | Repeated dependence on the same individuals | 4 | Sustainability of programs |
| Communication lag | Residents unaware of FireWise deadlines | 3 | Outreach channels |
| Procedural bottlenecks | Permit and inspection backlog | 4 | Project timing |
| Aesthetic conflict | Residents resist visible FireWise measures | 2 | Cultural perception, design |
| Coordination gap | City–County–Fire Dept. handoffs unclear | 5 | Institutional interface |

---

## Cluster Notes
- **Primary pattern:** behavioral fatigue and communication decay  
- **Secondary pattern:** structural bottlenecks between city and county systems  
- **Tertiary symptom:** civic morale erosion  

---

## Hypothesis for Relief
**Form:** `Form – Rolling Grant Schedule` (city implementation layer)  
A local scheduling mechanism tied to state rolling-grant data and automated resident notifications.

*Measure of Success:*  
Higher participation in FireWise actions and reduced volunteer burnout.

---

## Links
```dataview
LIST FROM "Civic/City"
WHERE type = "form" OR type = "misfit"
SORT file.name ASC
