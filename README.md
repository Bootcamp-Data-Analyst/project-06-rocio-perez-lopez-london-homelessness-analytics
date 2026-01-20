<h1 align="center">Homelessness in London</h1>
<h3 align="center">Socio-Economic Drivers, System Failures, and What Local Authorities Can Actually Do</h3>

<p align="center">
  <em>A data-led literature review + Power BI dashboard that refuses to blame individuals for structural problems.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/40c51d65-c947-43a0-8b77-cd0bf2fc5124" 
       alt="Structural drivers of homelessness in London" 
       width="650">
</p>

## 1. Overview

This project answers one question:

> **How have socio-economic factors affected patterns of homelessness in London, and how can local authorities address the issue?**

Using GLA CHAIN data (2020/21–2024/25) and a focused evidence base, I built a Power BI dashboard that moves beyond “headline counts” and exposes the **pipeline producing rough sleeping**:

- **Scale and trend:** post-pandemic rebound is not a blip — it looks structural.
- **Flows and returners:** the system isn’t “solving” homelessness; it’s often cycling it.
- **Demographics + vulnerability:** who is exposed, who gets assessed, and who gets missed.
- **Mechanisms:** eviction pressure, informal housing breakdown, time-limited stays ending, asylum/institutional cliff-edges.

---

## 2. Project Objectives

- Quantify and map how rough sleeping has changed across London (time + borough concentration).

- Explain mechanisms linking socio-economic stress (PRS insecurity, cost pressures, benefit friction, migration/eligibility barriers) to rough sleeping patterns using CHAIN flow/cause tables.

- Critically appraise data limitations (contacts vs individuals, detection effects, missingness, recording variation) and how they shape conclusions.

- Translate evidence into operational recommendations local authorities can implement (48–72 hour prevention logic, move-on capacity, integrated health + housing).

- Identify gaps where current policy and evidence don’t fully meet the problem (women’s hidden homelessness, assessment gaps, unstable exits).

## 3. Repository Structure

```
project-06-rocio-perez-lopez-london-homelessness-analytics/
├── london_rough_sleeping_analysis.pbix   # Main Power BI dashboard file
├── README.md                            # Project documentation
└── .gitignore                           # Git ignore rules
```

## 4. Technologies Used

- **Microsoft Power BI Desktop** — dashboard development and reporting
- **Power Query (M)** — data ingestion, cleaning, and transformation
- **DAX** — analytical logic, KPIs, and calculated measures
- **Power BI native & custom visuals** — interactive data storytelling
- **Git / GitHub** — versioning, documentation, and project tracking

## 5. How to Run the Project

This project was developed entirely in Power BI Desktop. To reproduce or explore the dashboard:

1. Download the `.pbix` file from this repository.
2. Open the file using Power BI Desktop.
3. If prompted, update the file paths to match the local location of the data folder.
4. Refresh all queries to load the datasets.
5. Navigate between report pages using the built-in page tabs.
6. Use the slicers (Year, Area, GLA classification) to explore different views of the data.
7. Hover over visuals to access tooltips and contextual information.
No external dependencies or scripts are required.

---

## 6. Data Cleaning and Transformation Process

All data preparation was carried out using Power Query. The goal was to standardise formats, reduce redundancy, and create a clean analytical structure suitable for a star-schema model.

### Column removal

- Removed duplicated descriptive columns (e.g., repeated Area and Year text fields across fact tables).
- Dropped internal or administrative fields not relevant for analysis.
- Eliminated helper columns used only during intermediate transformations.


### Data type corrections

- Converted all Year fields to a consistent text format (e.g., 2020/21) to avoid relationship issues.
- Standardised numeric fields to whole numbers.
- Ensured categorical variables were stored as text.


### Handling missing values

- Replaced inconsistent blank values with standardised labels where appropriate.
- Preserved genuine missingness when it was analytically meaningful.
- Excluded empty categories from visuals to avoid misleading interpretations.


### New columns created

- Created a unified Year format to ensure consistent relationships across tables.
- Generated ordering columns for categorical variables (e.g., age bands, groups).
- Added flags such as GLA vs borough classification in the area dimension.


### Filtering and standardisation

- Harmonised category names across tables (e.g., gender labels, ethnicity groups).
- Removed leading/trailing spaces and inconsistent capitalisation.
- Filtered out technical artefacts generated during data import.


### Deduplication

- Removed duplicated rows caused by repeated exports.
- Ensured each fact table represented one observation per unit of analysis.

## 7. Analysis & Visualisations

This analysis is built around a simple claim:

> Rough sleeping in London is not mainly an “individual crisis.”  
> It’s a housing market + policy design outcome — with vulnerability acting as a multiplier.


### What I analysed (and why)

#### A) Scale + geography

- Total people seen sleeping rough (2020/21–2024/25)
- Borough concentrations and diffusion into outer London

**Why:** if growth spreads geographically, it’s less likely to be a single “local failure” and more likely to be system-wide pressure.


#### B) Pipeline dynamics

- Flow vs stock vs returners

**Why:** if new inflows rise faster than stock, prevention is failing upstream; if returners rise, exits are unstable.


#### C) Housing outcomes

- Emergency vs temporary vs long-term outcomes

**Why:** if “outcomes” rise while rough sleeping rises, the system may be processing people rather than housing them.


#### D) Socio-demographics + vulnerability

- Gender, age, ethnicity, nationality / region
- Assessed vs not assessed (mental health, drugs, alcohol, multiple disadvantage)

**Why:** who is counted and who is assessed shapes the story authorities tell — and the services they build.


#### E) Mechanisms

- “Last settled base”, “departure reasons”, and “causes” tables (F1–F3)

**Why:** this is the closest thing in CHAIN to a causal map: it doesn’t just show the street; it shows the trapdoor.


## 8. Final Dashboard
Page 1 — Scale, Trends, and Spatial Patterns

This page establishes the overall shape of the problem.

It shows:

The total number of people seen sleeping rough across London

The scale of new inflows into homelessness

The gap between recorded and unrecorded/hidden homelessness

Time trends since 2020/21

Borough-level concentration

Its purpose is to answer one core question:
Is rough sleeping stabilising, declining, or structurally expanding — and where is it concentrating?

<p align="center"> <img src="https://github.com/user-attachments/assets/c172da83-9aaf-4a6a-bada-3fc0a8dc72ab" alt="Homelessness in London: Scale, Trends and Spatial Patterns" width="750"> </p>
Page 2 — Pathways Out and Housing Outcomes

This page focuses on system performance rather than headline numbers.

It shows:

How many people are newly identified

Where people are being placed (long-term vs short- and medium-term)

Institutional and armed forces placements

The main exit routes from rough sleeping

The structural and personal causes shaping those exits

Its purpose is to answer:
Is the system producing stable exits — or just cycling people through temporary solutions?

<p align="center"> <img src="https://github.com/user-attachments/assets/b1154863-7c58-43dd-a2e2-858e5621e68e" alt="Pathways out of rough sleeping and housing outcomes" width="750"> </p>
Page 3 — Socio-demographics and Vulnerability Patterns

This page shows who is most exposed — and how vulnerability is distributed.

It includes:

Gender and age profiles

Nationality and region of origin

Ethnic inequalities in homelessness prevalence

The scale of assessed vs not assessed mental health, substance use, and multiple disadvantage

Its purpose is to move the analysis beyond stereotypes and show how homelessness reflects broader social and economic inequalities.

<p align="center"> <img src="https://github.com/user-attachments/assets/c15b0826-a4b3-41ab-a770-21b74cade821" alt="Socio-demographics and vulnerability patterns among people sleeping rough" width="750"> </p>
How to Read the Dashboard (in one line)

If rough sleeping is rising and recorded “outcomes” are rising, the system may not be reducing homelessness — it may simply be moving people through temporary stages faster.


## 9. Conclusions

- Rough sleeping growth post-2021/22 looks **structural**: it spreads geographically and is driven by **new inflows**, not only entrenched street homelessness.

- Westminster is a **visibility and throughput hub**, but outer borough increases suggest **displacement and wider housing stress**, not “local failure” alone.

- The main socio-economic **trapdoors** are PRS insecurity, family/friends breakdown under rent pressure, and temporary accommodation **cliff edges**.

- Rising numbers of **returners** imply that exits are often unstable: a “housing outcome” can still be a future rough sleeping episode with better paperwork.

- Women’s rising presence is a **warning signal**: hidden homelessness becomes visible only when options collapse, making interventions harder and costlier.

- Mental health needs are widespread among assessed cases, but the **assessment gap is large** and likely hides the highest complexity.

- Data quality (not recorded / not known / refused) is not a footnote — it **shapes what the system thinks it’s seeing**.

- Local authorities can reduce rough sleeping faster by attacking the **feeder pipes**: PRS eviction prevention, early family mediation, move-on capacity, integrated health + housing, and status-sensitive pathways.


## 10. Learnings

### Methodological & analytical thinking

- How to turn counts into a causal argument without pretending correlation is magic. The move is: use **patterns + pathways + mechanisms** (who enters, from where, why, and who returns) instead of “numbers went up, therefore X”.

- Why missingness is political. “Not recorded / not assessed” isn’t a boring data flaw — it often means the system is under strain, the hardest-to-reach people are being missed, and your “truth” is biased towards whoever is easiest to document.

- How to build dashboards that don’t just visualise homelessness, but expose the **pipeline producing it**. Trends matter, but flows and failure points are the real story (PRS exits, sofa-surfing breakdown, time-limited stay cliff edges).

- How to translate evidence into interventions that actually run in the real world. If an action can’t work in a **48–72 hour window** with clear ownership and measurable indicators, it’s basically a wish.


### Power BI + data modelling lessons (learned the hard way)

- **Design for schema volatility, not stability.** Raw ingestion exposed how easily field names, structures, and data types can shift between loads. That forced iterative rebuilding and standardisation — treating modelling like engineering, not a one-off setup.

- **Cloud-synced folders are not “data pipelines.”** OneDrive file locking and refresh conflicts caused intermittent “file in use” errors and stuck queries (“Evaluating…”). I moved all sources to a local, versioned folder, re-pointed query paths, and validated refresh stability step-by-step. When the model got inconsistent, I restarted from a clean build to protect reproducibility, documentation quality, and long-term maintainability.

- **Relationships aren’t a technical detail — they decide what questions your model can answer.** I enforced consistent one-to-many relationships from shared dimensions (Dim_Area, Dim_Year) into all fact tables, so every visual slices predictably. That avoided ambiguous joins, broken slicers, and silent aggregation errors. End result: true star-schema behaviour and a model that scales without breaking logic.

- **Semantic model hygiene isn’t cosmetic, it’s defensive design.** I hid duplicated and technical fields (e.g., Area, Year_Start, Is_GLA) inside fact tables to prevent accidental misuse in visuals, force correct use of dimension tables, and reduce user cognitive load. The fields still work for relationships, but they don’t clutter the UI — protecting analytical integrity by design, not by “please don’t click this”.


<h2 align="center">11. Recommendations for Local Authorities</h2>
<h4 align="center"><em>(specific, feasible, evidence-linked)</em></h4>

<p align="center">
  <img src="https://github.com/user-attachments/assets/512acb57-f2ef-4acf-b5de-93c8f95ad0df" 
       alt="Urban context of rough sleeping in London" 
       width="600">
</p>



### 1) Eviction prevention that moves at crisis speed (48–72 hours)

- Rapid arrears triage + mediation + legal support
- Target discretionary housing payments to prevent street entry
- PRS access / sustainment schemes with real landlord incentives

**Why:** eviction and PRS failure show up as major feeder mechanisms (F1–F3), and prevention is cheaper than temporary accommodation churn (Hurst, Teixeira and Davies, 2025).


### 2) Treat sofa surfing as homelessness-in-waiting

- Fast family mediation
- Small flexible funds (deposit top-ups, travel to safe networks, short-term rent support)
- Youth and women-focused pathways that don’t require “proof of rough sleeping”

**Why:** relationship breakdown and “asked to leave” are top drivers; women are undercounted until crisis is extreme (Bretherton and Pleace, 2024).


### 3) Kill “time-limited stay → street” as an acceptable outcome

- Move-on quotas and planned exits
- Step-down housing supply (not just more hostels)
- Stop using “housing readiness” as a gate when the real issue is housing scarcity

**Why:** time-limited stays ending are a major mechanism of new rough sleeping (F2/F3).


### 4) Integrated health + housing as the default model, not a pandemic exception

- Co-located outreach: housing + mental health + substance use + welfare/benefits
- Data sharing protocols and named accountability across agencies
- Harm reduction + mental health provision embedded in accommodation pathways

**Why:** Everyone In showed integration works when barriers are removed — but collapses when treated as temporary (Jain et al., 2025).


### 5) Build a status-sensitive route for excluded groups (including NRPF risk)

- Specialist advice partners embedded early
- Safe interim accommodation linked to casework
- Clear referral routes via trusted NGOs

**Why:** rising “no settled base since arriving” signals structural exclusion, not moral failure (F1–F3).


### 6) Make data quality a performance metric

- Track “not recorded / not assessed” by borough and over time
- Audit “Other” monthly and force reclassification where possible
- Use assessment coverage as a service capacity signal

**Why:** when recording collapses, policy becomes vibes — and returners rise.


---

## 12. Future research

- Which borough prevention models reduce returner rates (stability) rather than increasing throughput?

- How does missingness (refused / not known / not assessed) vary by demographic group and borough — and what does that imply about service accessibility and trust?

- What interventions reduce women’s hidden homelessness before street contact occurs (especially DV-linked routes)?

- Which “time-limited stays” are most likely to end in rough sleeping — and what move-on capacity is required to stop it?

## 13. References

### Dataset

Greater London Authority (2025a) *CHAIN annual data tables 2024–25* [ODS]. London Datastore. (Accessed: Jan 2026). Available at: https://data.london.gov.uk/dataset/rough-sleeping-in-london-chain-reports-2n88x/

Greater London Authority (2025) *CHAIN Quarterly and Annual Data Tables – Explanatory Notes* [PDF]. London Datastore. (Accessed: Jan 2026). Available at: https://bit.ly/chain-data-explanatory-notes


### Peer-reviewed / evidence base

Bretherton, J. and Pleace, N. (2024) ‘The needs of women using homelessness services: the results of collaborative research in London’, *Social Sciences*, 13(7), article number 347. Available at: https://doi.org/10.3390/socsci13070347

Jain, N., Adams, E.A., Haddow, K., Brown, J., Bleksley, D., Morrison, S., Kesten, J., Howells, K., Sanders, C., Adamson, A.J., Kaner, E., and Ramsay, S.E. (2025) ‘Learnings from providing integrated health, housing and wider care for people rough sleeping during the COVID-19 pandemic: a national qualitative study of the “Everyone In” policy initiative’, *BMC Health Services Research*, 25, article number 549. Available at: https://doi.org/10.1186/s12913-025-12713-w


### Policy / systems analysis

Greater London Authority (GLA) (2025) *Mayor’s Rough Sleeping Plan of Action 2025*. London: Greater London Authority. Available at: https://www.london.gov.uk/programmes-strategies/housing-and-land/housing-and-land-publications/mayors-rough-sleeping-plan-action-2025 (Accessed: 10 July 2025).

Hurst, G., Teixeira, L. and Davies, N. (2025) *A smarter approach to homelessness: prioritising prevention in the 2025 spending review* [PDF]. London: Centre for Homelessness Impact. Available at: https://www.homelessnessimpact.org/publication/a-smarter-approach-to-homelessness-prioritising-prevention-in-the-2025-spending-review (Accessed: 10 July 2025).
