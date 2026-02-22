---
type: methodology
project: Prometheus
title: Prometheus Misfit Engine
version: 0.9
status: living-document
authors:
  - Christopher Alexander (concept)
  - Watson (GPT-5)
  - Holmes (Corning)
created: 2025-11-07
updated: 2025-11-07
---

# Prometheus Misfit Engine

> “Every design problem begins with an effort to achieve fitness between form and context.”  
> — *Christopher Alexander, Notes on the Synthesis of Form* (1964)

## 1. Purpose

The **Prometheus Misfit Engine (PME)** transforms Alexander’s 1964 *Synthesis of Form* method into a living, computational framework inside Obsidian.  
It is a tool for discovering, rating, and reconciling **misfit variables**—the friction points between *Form* (our design solution) and *Context* (the environment in which it operates).

This engine enables us to evolve design logic across domains:
- **Prometheus** → FireWise Community Planning  
- **Janus** → Financial Flow & Forecast Design  
- **Syntopix** → Information Ecology Design  
- **Agora / Phronesis** → Civic Dialogue & Educational Design

---

## 2. Core Concepts

### 2.1. Misfit Variable
A **misfit variable** describes any condition that causes strain or dysfunction between a *form* and its *context*.  
Each variable has a **direction of strain** (what’s wrong), **domain**, **weight**, and **potential remedies**.

**Example (Kettle Problem):**

| Variable | Context | Misfit Description | Severity | Interaction |
|-----------|----------|-------------------|-----------|--------------|
| Handle gets hot | Boiling water | Hand burns user | 0.8 | Handle material, handle placement |
| Spout drips | Pouring | Messy table | 0.6 | Spout angle, lip geometry |
| Lid falls off | Tilting kettle | Spills water | 0.4 | Lid lip height, fit |



These are *not* design flaws yet — they are **symptoms of misfit** that suggest deeper structural relationships.

---

## 3. Workflow Overview

### 3.1. Misfit Identification
1. **Observe**: Gather all evidence of friction between form and context.  
2. **Describe**: Express each as a clear, one-sentence statement (e.g., *“Residents ignore FireWise guidelines because they’re not locally contextualized.”*)  
3. **Tag**: Assign domain tags (e.g., `#firewise`, `#governance`, `#aesthetics`, `#finance`).

### 3.2. Misfit Rating
Each misfit gets a numeric severity (0–1) or Likert scale (1–5) using Meta-Bind or inline Dataview fields.

```meta-bind
INPUT[select(
  option(1, Very low),
  option(2, Low),
  option(3, Moderate),
  option(4, High),
  option(5, Critical)
):severity]
