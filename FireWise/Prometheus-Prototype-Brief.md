# Prometheus Pilot — Fire Chief Demo (Prototype)

**Purpose (today):** Show a working slice of a neighborhood-scale Firewise program we can run with the department's blessing, using lightweight tools we already have.

## What we’re demonstrating
- **Block model:** a small set of parcels (10–20 homes) with preliminary risk scoring.
- **Rapid assessment flow:** a one‑page checklist anyone can use; outputs to a CSV the department can ingest.
- **Mitigation queue:** prioritized, bite‑sized tasks residents can act on this week (screen vents, clear eaves, move woodpiles, etc.).
- **Comms + consent:** opt‑in door‑hanger script, QR to the checklist, minimal PII, simple privacy rules.

## Why it helps you (the Department)
- Turns **one-off site visits** into **repeatable block playbooks**.
- Surfaces **the 3 highest‑impact fixes** per parcel without waiting on full inspections.
- Produces **clean, shareable data** for planning, grants, and community engagement.
- Stays **simple**: CSV + Markdown + images; can later plug into ArcGIS or county systems.

## What’s in this prototype
- **Block risk mock** (PNG heat-like sketch) to visualize relative priorities.
- **Homeowner Checklist** (Markdown) that anyone can print or view on phone.
- **Pilot Playbook** (Markdown): roles, scripts, consent, data handling, and a 2‑week cadence.
- **Data Schema** (CSV): columns for assessments that the FD can adopt or amend.

## Minimal privacy posture
- Collect only **address block + consent**. No DOB/SSN/etc.
- Default is **publish aggregate, keep individual details private** unless explicitly consented.
- Residents can request removal at any time.

## Pilot ask (what we need from the FD)
1. A **point‑of‑contact** (one captain/engineer) for a 30‑minute weekly check-in during the pilot.
2. Permission to use **department name + logo** on door‑hanger/handout (optional).
3. Feedback on the **checklist and scoring rubric**.
4. A **go/no‑go** after the first two weeks to expand the block or repeat elsewhere.

## Success criteria (2 weeks)
- ≥70% of homes on the pilot block have a completed checklist.
- Each home has **top‑3 actions** identified; ≥50% complete at least one action.
- We can produce a **one‑page outcomes report** for your staff meeting.
- The POC says, “This made our next season easier.”

---

**Contact:** Holmes (Prometheus)  

**Live assets today:** checklist, playbook, mock map, CSV schema