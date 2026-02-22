# Prometheus System Forces — Compatibility Render

```mermaid
flowchart LR
  R["Fire Risk"]

  PH1["Structures (decks, vents, roofs)"]
  PH2["Vegetation (defensible space, ladder fuels)"]
  PH3["Infrastructure (roads, hydrants, power)"]

  HU1["Homeowners"]
  HU2["Volunteers"]
  HU3["Fire Professionals"]
  HU4["Foresters"]
  HU5["Contractors"]

  IN1["Fire Department"]
  IN2["County or State"]
  IN3["Insurers"]
  IN4["Utilities"]

  IF1["Education"]
  IF2["Data Systems (GIS, CSV)"]
  IF3["Communications"]
  IF4["Feedback"]

  EC1["Labor Availability"]
  EC2["Material Costs"]
  EC3["Funding (grants, Stripe)"]
  EC4["Opportunity Cost"]

  CU1["Community Identity"]
  CU2["Trust"]
  CU3["Norms and Social Proof"]

  %% connections
  PH1 --> R
  PH2 --> R
  PH3 --> R
  HU1 --> R
  HU2 --> R
  HU3 --> R
  HU4 --> R
  EC1 --> R
  EC2 --> R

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

  CU2 --> IF3
  IF3 --> CU2
  CU3 --> HU1

  R --> IF4
  IF4 --> IN3
  IN3 --> HU1
  HU1 --> PH1
  PH1 --> R
```
