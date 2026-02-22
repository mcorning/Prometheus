---
type: misfit
title: ""
domains:
  - homeowners
  - fire_district
  - insurers
  - county
  - state
  - city
  - community
  - media
cluster: ""
scope: ""
source: ""
status: open
severity: medium
priority: normal
likelihood: high
created: <% tp.date.now('YYYY-MM-DD HH:mm') %>
last_reviewed: <% tp.date.now('YYYY-MM-DD') %>
next_review: 2026-03-01
owner: ""
kpi:
links:
tags:
  - prometheus
  - misfit
---

<%*
/* canonical folder */
const TARGET = "Design/Misfits";
const trim = s => String(s ?? "").replace(/^\/+|\/+$/g, "");

/* current base name */
let base = tp.file.title;

/* rename to timestamped misfit-* if needed */
if (!base.startsWith("misfit-")) {
  base = `misfit-${tp.date.now('YYYYMMDD-HHmmss')}`;
  await tp.file.rename(base);
}

/* move into canonical folder if needed */
const here = trim(tp.file.folder(true) ?? tp.file.folder());
if (here !== trim(TARGET)) {
  await tp.file.move(`${TARGET}/${base}.md`);
}
-%>

# <%* tR += base %>

> Safety is a living ecology. Misfit is its language of learning.

## Context
- **Cluster:** `<% tp.frontmatter.cluster ?? '' %>`
- **Scope:** `<% tp.frontmatter.scope ?? '' %>`
- **Source Form:** `<% tp.frontmatter.source ?? '' %>`

## Problem Statement
- What flow broke? What signal showed it?

## Evidence & Signals
- [ ] Observation
- [ ] Data point
- [ ] Stakeholder report

## Proposed Interventions
- [ ] Action 1
- [ ] Action 2

## Dependencies / Interfaces
- Upstream:
- Downstream:

## Review Notes
- Next review: `<% tp.date.now('YYYY-MM-DD') %>`
- Reviewer: 

---

```dataview
TABLE severity, status, scope, cluster, source AS "Source Form", file.mtime AS "Updated"
WHERE file.path = this.file.path
