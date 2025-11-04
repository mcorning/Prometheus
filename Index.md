---
title: Prometheus Index
subtitle: Structural Overview
category: Phronesis Expansion
status: active
tags:
  - Prometheus
  - index
  - mermaid
---

# 🌐 Prometheus Index  
### *Document and Graph Structure*

The Prometheus Vault is organized as a **living holon** under the Phronesis Project.  
The following nodes represent its structural and conceptual topology.

---

## I. Core Documents

| Level | File | Purpose |
|-------|------|----------|
| 🏛 | [[Prometheus Civic Charter]] | Constitutional document — defines mission, ethics, and partnerships |
| 📘 | [[Prometheus Dossier]] | Evidence annex — receipts, photos, and field data |
| 🌱 | [[FireWise Community Plan]] | Local operations plan — neighbor coordination and FD standards |
| 📨 | [[Insurance Correspondence Log]] | Procedural timeline — insurer interactions and FAIR Plan process |
| 🧭 | [[The Whitepaper]] | Legislative policy brief — public-facing synthesis |
| 🎓 | [[PSU Collaboration]] | Academic bridge — connects Prometheus to PSU research ecosystem |

---

## II. Hierarchical Relationship

```mermaid
graph TD
    A["Prometheus Civic Charter"]:::charter --> B["Prometheus Dossier"]:::branch
    A --> C["FireWise Community Plan"]:::branch
    A --> D["Insurance Correspondence Log"]:::branch
    A --> E["The Whitepaper"]:::leaf
    A --> F["PSU Research Alignment"]:::leaf
    classDef charter fill:#282,stroke:#0f0,stroke-width:1px,color:#fff;
    classDef branch fill:#444,stroke:#999,stroke-width:1px,color:#fff;
    classDef leaf fill:#333,stroke:#666,stroke-width:1px,color:#eee;
