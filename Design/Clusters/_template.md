---
type: cluster
title: ""
status: open
owner: ""
created: "<% tp.date.now('YYYY-MM-DD HH:mm') %>"
last_reviewed: "<% tp.date.now('YYYY-MM-DD') %>"
kpi:
  - ""
links:
  - ""
tags: [prometheus, cluster]
---

<%*
const TARGET = "Design/Clusters";
const trim = s => String(s ?? "").replace(/^\/+|\/+$/g, "");

let base = tp.file.title;
if (!base.startsWith("cluster-")) {
  base = `cluster-${tp.date.now('YYYYMMDD-HHmmss')}`;
  await tp.file.rename(base);
}

const here = trim(tp.file.folder(true) ?? tp.file.folder());
if (here !== trim(TARGET)) {
  await tp.file.move(`${TARGET}/${base}.md`);
}
-%>

# <%* tR += base %>

> Define the problem-space this cluster stewards. Keep scope crisp and interfaces explicit.

## Purpose
- What this cluster is responsible for.

## Interfaces
- Upstream:
- Downstream:

## Operating Notes
- Cadence:
- Conventions:

## KPIs
- (Use the `kpi` list in frontmatter for top-level metrics.)

## Links
- (Use the `links` list in frontmatter for related pages.)