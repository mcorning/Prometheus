---
type: form
title: ""
cluster: ""
purpose: ""
status: draft
created: "<% tp.date.now('YYYY-MM-DD HH:mm') %>"
last_reviewed: "<% tp.date.now('YYYY-MM-DD') %>"
fields:
  - ""
links:
  - ""
tags: [prometheus, form]
---

<%*
const TARGET = "Design/Forms";
const trim = s => String(s ?? "").replace(/^\/+|\/+$/g, "");

let base = tp.file.title;
if (!base.startsWith("form-")) {
  base = `form-${tp.date.now('YYYYMMDD-HHmmss')}`;
  await tp.file.rename(base);
}

const here = trim(tp.file.folder(true) ?? tp.file.folder());
if (here !== trim(TARGET)) {
  await tp.file.move(`${TARGET}/${base}.md`);
}
-%>

# <%* tR += base %>

> A lightweight worksheet to capture a misfit or request and spawn the right artifacts.

## Instructions
- Keep it short, objective, and link any evidence.

## Fields (example)
- What happened?
- Where?
- Who reported it?
- Evidence link(s):

## Links
- (Use the `links` list in frontmatter for related pages.)