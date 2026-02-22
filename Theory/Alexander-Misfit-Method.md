# Alexander Misfit Variables — Method Kit (Prometheus)

Goal: capture *misfit variables* and their pairwise tensions so we can infer higher-order structure (clusters/centers) and redesign the system with fewer conflicts.

## Core Artifacts
- `misfit-variables.csv` — catalog of variables
- `misfit-pairs.csv` — pairwise misfit ratings (0–3) with sign and rationale
- `misfit-graph.mmd` — Mermaid graph auto-generated from pairs
- `misfit-matrix.csv` — square adjacency (for heatmap or external tools)

## Ratings
- **misfit**: 0 (none), 1 (low), 2 (medium), 3 (high)
- **sign**: `+` = reinforcing (the pair increases good or bad together), `-` = antagonistic (trade-off)
- **rationale**: one sentence explaining *why*

## Workflow (loop weekly)
1. Add/edit variables (unique `id`, human `name`, and short `description`). Link sources via wiki-links in `sources`.
2. Log pairwise ratings in `misfit-pairs.csv`. Only add pairs where misfit > 0.
3. Open `misfit-graph.mmd` in Obsidian to view the network; thick labels = higher misfit.
4. Sort `misfit-matrix.csv` by row/col to spot clusters (areas of high mutual misfit).
5. Propose **design moves** that dissolve the hottest clusters (e.g., “standardize 1/8\" vent mesh”).
6. Record outcomes and re-rate pairs next cycle.

## Field Guide
- Names should be *atomic*: change one thing at a time.
- Use `class` to group (e.g., **House**, **Yard**, **Community**, **Institution**).
- Use `owner` for who can act (Resident, FD, County, PSU).
- Keep pair coverage sparse at first: focus on obvious tensions.
- Clusters usually reveal candidate “centers” (Alexander) for redesign.

## Mermaid Legend
- Edge label = `misfit:sign` (e.g., `3-` means high antagonism; `2+` means medium reinforcing).
- You can add `classDef` rules to style by misfit score if desired.