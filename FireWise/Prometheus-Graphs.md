# Prometheus — Graph Pack (Mermaid)

This file contains three ready-to-use Mermaid diagrams you can paste into Obsidian or publish online.

---

## 1) System Forces Map (Educational)

```mermaid
flowchart LR
    %% Central risk node
    R[Fire Risk]

    %% Domains as subgraphs
    subgraph PH[Physical Domain]
      PH1[Structures\n(decks, vents, roofs)]
      PH2[Vegetation\n(defensible space, ladder fuels)]
      PH3[Infrastructure\n(roads, hydrants, power)]
    end

    subgraph HU[Human Domain]
      HU1[Homeowners]
      HU2[Volunteers]
      HU3[Fire Professionals]
      HU4[Foresters]
      HU5[Contractors]
    end

    subgraph IN[Institutional Domain]
      IN1[Fire Department]
      IN2[County/State]
      IN3[Insurers]
      IN4[Utilities]
    end

    subgraph IF[Informational Domain]
      IF1[Education]
      IF2[Data Systems\n(GIS, CSV)]
      IF3[Communications]
      IF4[Feedback]
    end

    subgraph EC[Economic Domain]
      EC1[Labor Availability]
      EC2[Material Costs]
      EC3[Funding\n(grants, Stripe)]
      EC4[Opportunity Cost]
    end

    subgraph CU[Cultural Domain]
      CU1[Community Identity]
      CU2[Trust]
      CU3[Norms / Social Proof]
    end

    %% Primary influences into Risk
    PH1 --> R
    PH2 --> R
    PH3 --> R
    HU1 --> R
    HU2 --> R
    HU3 --> R
    HU4 --> R
    EC1 --> R
    EC2 --> R

    %% Cross-domain drivers
    IF1 --> HU1
    IF1 --> HU2
    IF2 --> IN1
    IF2 --> IN2
    IF3 --> HU1
    IF4 --> IN3

    IN1 --> EC3
    IN2 --> EC3
    IN3 --> EC2
    IN4 --> PH3

    CU2 <--> IF3
    CU3 --> HU1

    %% Feedback loops (stylized)
    classDef loop stroke-dasharray: 5 5;
    R -.data & stories.-> IF4:::loop
    IF4 -.policy & premiums.-> IN3:::loop
    IN3 -.incentives.-> HU1:::loop
    HU1 -.actions.-> PH1:::loop
    PH1 -.reduced ignition.-> R:::loop
```

---

## 2) Partnership Network (Operational Roles)

```mermaid
flowchart LR
    P[Prometheus Core]
    SFD[Sisters Fire Dept (Chief + POC)]
    D[Forester (Dave Elpi)]
    CO[County Exec (Ben Duda)]
    CC[City Council (Chang)]
    PSU[PSU Outreach]
    INS[Insurers]
    VOL[Volunteers]
    RES[Residents]
    SUP[Suppliers/Contractors]

    P --- SFD
    P --- D
    P --- RES
    P --- VOL
    P --- PSU
    P --- CO
    P --- CC
    P --- INS
    P --- SUP

    SFD --> P
    D --> P
    P --> RES
    P --> VOL
    P --> INS
    CO --> SFD
    CC --> SFD
    PSU --> P
```

---

## 3) Pilot Workflow (Two-Week Cycle)

```mermaid
flowchart TD
    A[Day 0: Confirm Block + Materials] --> B[Day 1-3: Door-to-Door + Consent + Checklists]
    B --> C[Day 4-6: Enter CSV + Top-3 Tasks per Home]
    C --> D[Day 7: 30-min Sync with FD POC]
    D --> E[Day 8-12: Community Workdays + Photo Proof]
    E --> F[Day 14: One-Page Outcomes Report]
    F -->|Expand or Repeat| A
```

---

**Usage Tips**
- You can split these into separate notes if you prefer; Obsidian will render them as-is.  
- For presentations, duplicate the *System Forces Map* and hide subgraphs progressively to teach the model in layers.