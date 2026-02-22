---
type: dashboard
title: Prometheus Design Dashboard
project: Prometheus
updated: 2025-11-07
---
%%  %%
# Prometheus Design Dashboard

A live control center for the Prometheus Misfit Engine — aligns **Misfits → Clusters → Forms** across **Civic (Legislature/County/City)** and **Design** layers.

> Tip: put this file at `Design/Index.md`. Embed the cluster canvas with `![[Design/Views/cluster-graph.canvas]]`.

---
## 0) Quick Actions

```meta-bind-button
label: New Misfit
style: primary
forMode: both
action:
  type: templaterCreateNote
  fileName: "_template"                 # <- no folder prefix
  templateFile: "Design/Misfits/_template.md"
  openNote: true


```

```meta-bind-button
label: New Cluster
style: default
forMode: preview
action:
  type: templaterCreateNote
  fileName: "_template"                 # <- no folder prefix
  templateFile: "Design/Clusters/_template.md"
  openNote: true

```

```meta-bind-button
label: New Form
style: plain
forMode: preview
action:
  type: templaterCreateNote
  fileName: "_template"                 # <- no folder prefix
  templateFile: "Design/Forms/_template.md"
  openNote: true

```

---

## 1) System Map (Canvas)

\![[Design/Views/cluster-graph.canvas]]

---

## 2) KPI Snapshot

```dataviewjs
// Counts & severity aggregation for atomic misfits
const misfits = dv.pages('"Design/Misfits"').where(p => p.type === "misfit");
const unresolved = misfits.where(p => (p.status ?? 'unresolved') === 'unresolved');
const byDomain = Object.groupBy(misfits, p => p.domain ?? 'unspecified');
function avg(arr, key){ if(!arr.length) return 0; return arr.reduce((s,p)=>s+(+p.severity||0),0)/arr.length; }

dv.paragraph(`**Total misfits:** ${misfits.length} | **Unresolved:** ${unresolved.length}`);
dv.table(["Domain","Count","Unresolved","Avg Severity"],
  Object.entries(byDomain).map(([k,v]) => [
    k, v.length, v.filter(p => (p.status ?? 'unresolved')==='unresolved').length, avg(v,'severity').toFixed(2)
  ])
);
```

---

## 3) External (Civic) Misfit Clusters

```dataview
TABLE domain, pattern, severity_average, status
FROM "Civic"
WHERE type = "misfit-cluster"
SORT domain ASC, severity_average DESC
```

**Legislature**
```dataview
TABLE file.link as Cluster, severity_average, pattern, linked_forms
FROM "Civic/Legislature"
WHERE type = "misfit-cluster"
SORT severity_average DESC
```

**County**
```dataview
TABLE file.link as Cluster, severity_average, pattern, linked_forms
FROM "Civic/County"
WHERE type = "misfit-cluster"
SORT severity_average DESC
```

**City**
```dataview
TABLE file.link as Cluster, severity_average, pattern, linked_forms
FROM "Civic/City"
WHERE type = "misfit-cluster"
SORT severity_average DESC
```

---

## 4) Atomic Misfits (Design layer)

```dataview
TABLE domain, category, pattern, severity, status, cluster
FROM "Design/Misfits"
WHERE type = "misfit"
SORT severity DESC, file.name ASC
```

---

## 5) Forms (Proposed / Active Resolutions)

```dataview
TABLE domain, status, targets, effectiveness
FROM "Design/Forms"
WHERE type = "form"
SORT status ASC, file.name ASC
```

> **targets**: list the misfit IDs this form intends to relieve.  
> **effectiveness**: fill after trials (e.g., low/med/high or 0–1).

---

## 6) Sanity Checks (Data Hygiene)

**Missing severity**
```dataview
LIST FROM "Design/Misfits"
WHERE type = "misfit" AND !severity
```

**Unlinked misfits (no cluster)**
```dataview
LIST FROM "Design/Misfits"
WHERE type = "misfit" AND !cluster
```

**Dangling clusters (no linked forms)**
```dataview
LIST FROM "Design" AND type = "misfit-cluster"
WHERE !linked_forms
```

---

## 7) Reference: YAML Templates

### Misfit (`Design/Misfits/_template.md`)
```markdown
---
type: misfit
domain: external | firewise | finance | usability
category: insurance | legislative | economic | institutional | cultural | physical
title: 
context: 
pattern: temporal | informational | behavioral | structural
severity: 1
status: unresolved
cluster:
linked_misfits: []
targets: []
---

**Description**  
What is the misfit (one sentence)?

**Evidence**  
- source / observation

**Interactions**  
- relates to: [[<other misfit>]]
```

### Cluster (`Design/Clusters/_template.md`)
```markdown
---
type: misfit-cluster
domain: 
title: 
pattern: [ ]
severity_average: 0
status: under_review
linked_forms: []
---

**Constituent misfits**
```dataview
LIST FROM "Design/Misfits" WHERE contains(cluster, this.file.name) OR cluster = this.file.name
```
```

### Form (`Design/Forms/_template.md`)
```markdown
---
type: form
domain: 
title: 
status: proposed
targets: []     # misfit ids or links
effectiveness: 0
evidence: []
---

**Hypothesis**  
How does this form relieve the cluster’s tensions simultaneously?

**Measures of Success**  
- metric → expected change
```
