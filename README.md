# Factory-Gate-to-Dock-Door Digital Twin

**NLDSL DigiTwin Grand Challenge — Sector 2: Industrial Corridor, Parks & Warehousing**

| Field | Details |
| :--- | :--- |
| **Team Name** | Team Delta |
| **Team Lead** | Rushil Shitut |
| **Solution Title** | Factory-Gate-to-Dock-Door Digital Twin |
| **Reference Domain** | Corrugated Box & Industrial Packaging Plant (Paper Roll Intake to Outbound Truck) |
| **Current Stage** | Detailed Idea & Architecture Stage (Pre-Prototype Build) |
| **Prototype Data Mode** | Labelled synthetic event streams + public external datasets (ULIP API access planned) |

> **Repository Status Notice:** Coding has not started yet. This repository currently hosts the project specification, 13-agent system architecture, and target data schemas required for the **Detailed Idea Submission**. Source code, the synthetic event generator, and live demos will be committed during the 21-day prototype build phase.

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Supporting Evidence](#2-supporting-evidence)
3. [Expected Benefits & Target KPIs](#3-expected-benefits--target-kpis)
4. [Solution Overview & Innovation](#4-solution-overview--innovation)
5. [Comparable Solutions & Differentiation](#5-comparable-solutions--differentiation)
6. [What Makes It a DigiTwin](#6-what-makes-it-a-digitwin)
7. [Layered 13-Agent Architecture](#7-layered-13-agent-architecture)
8. [Data Ecosystem & Schemas](#8-data-ecosystem--schemas)
9. [Planned Prototype Features & Demo Scenarios](#9-planned-prototype-features--demo-scenarios)
10. [Pre-Existing Open-Source Components](#10-pre-existing-open-source-components)
11. [Key Risks & Mitigations](#11-key-risks--mitigations)
12. [21-Day Build Roadmap & Planned Repository Layout](#12-21-day-build-roadmap--planned-repository-layout)
13. [Users, Business Model & Scale-Up](#13-users-business-model--scale-up)
14. [Supplemental Verified References](#14-supplemental-verified-references)

---

## 1. Problem Statement

In industrial parks, production, warehousing, internal transport, and docks often run on separate systems or manual registers. A die-cutter or flexo press slowing down, a kraft paper roll that does not match the order, a quality reject, or a pallet left idle is known locally, but the dock team learns of it only when an outbound truck is already waiting.

The effects chain together:
- Missed dispatch dates and truck detention charges
- Idle or double-booked dock doors and congested floor lanes
- Unplanned production line stops
- Trucks queuing on shared industrial park gates and roads

Indian plant studies show that loading is only part of a truck's stay. At a Nestlé India plant, average turnaround was about 238 minutes, of which loading took about 45 minutes. At a large petrochemical complex, turnaround averaged about 165 minutes against an 82-minute design.

Current tools cover isolated slices: ERP plans orders, maintenance systems track machines, and yard management systems schedule docks. In a typical small or mid-size plant, a machine fault does not automatically update the dispatch plan.

**Why this needs a Digital Twin:** The operational question is predictive and connected: *if this machine degrades now, which orders slip, which pallets will be missing, and which truck and dock slot should change?* A dashboard only shows current status. A Digital Twin maintains a synchronised model of machines, batches, storage, and docks, simulates what happens next, and recommends an action.

Our solution fills the gap from **raw material intake at the factory gate through the production line to the outbound dock door**, using a corrugated box plant as the reference case.

---

## 2. Supporting Evidence

| # | Source | Scope & Key Findings | Limitations / Context |
| :-: | :--- | :--- | :--- |
| **1** | **Nestlé India Outbound Study** — SDMIMD Mysore ([SIP 2013 PDF](https://www.sdmimd.ac.in/SDMRCMS/reports/SIP2013/15.pdf)) | 50 trucks over 10 days (42 open trucks, 8 containers) at Nanjangud plant. Average turnaround: **238.18 min** (`76.98` docs/processing, `52.76` idle before loading, `44.64` loading, `14.68` idle after loading, `~49` tarpaulin/other exit steps). Causes included pick slips out of step with truck availability and no free loading slots. Pilot process fixes cut turnaround to **~125.5 min** (~47% drop): docs to `6 min`, pre-loading idle to `10.5 min`, loading to `38.75 min`, post-loading idle to `9.5 min`. | Student project report; data from about 2012–13. Demonstrates that coordination gaps—not loading alone—drive waiting. |
| **2** | **IIM Ahmedabad Working Paper** — N. Ravichandran, 2003 ([PDF](https://www.iima.ac.in/sites/default/files/rnpfiles/2003-09-02nravichandran.pdf)) | Large petrochemical complex in western India. Average truck turnaround was **~165 min** against an **82 min** design; loading took **~26 min** (vs. 20 min target). Planned and actual dispatches varied widely. Concluded extra resources or isolated automation yield only marginal gains in segments of processing time, and that process and information flow need redesign. | Academic study from 2003 in process manufacturing (petrochemical), cited for flow-coordination principles. |
| **3** | **Clean Solutions Group Benchmark** ([Webpage](https://www.cleansolutionsgroup.eu/en/the-invisible-cause-of-stagnation/)) | Corrugated cardboard plant benchmark: **~10%** of planned production time lost to unplanned downtime — roughly **600 hours/year** (75 eight-hour shifts) for a one- or two-line plant. Supports linking machine health directly to dispatch planning. | European supplier/vendor figure, not Indian plant telemetry. |

---

## 3. Expected Benefits & Target KPIs

Baselines are published proxies or stated team assumptions. All baselines will be replaced with a **4-week measured baseline** at a pilot site.

| Metric | Baseline | Y1 Target | Y2 Target | Key Assumptions |
| :--- | :--- | :--- | :--- | :--- |
| **Truck turnaround at plant** | 238 min *(Nestlé India study)* | 190 min (-48 min) | 160 min (-78 min) | Combines 18 min (Y1) / 28 min (Y2) from lower pre-loading idle time with 30 min (Y1) / 50 min (Y2) targeted from pre-staging QR manifests and dispatch paperwork using truck ETAs (full invoicing & e-Way Bill digitisation is pilot-phase scope). |
| **Truck idle time before loading** | 53 min *(Nestlé India study)* | 35 min | 25 min | Batches are staged and a dock door assigned before truck arrival. |
| **Unplanned downtime** | 10% of planned production time *(vendor benchmark)* | 8.5% | 7.5% | Critical machines have sensors and maintenance acts on warnings. |
| **Pallets stored > 24 hours** | 20% of pallets *(team assumption)* | 14% | 10% | Storage slotting and dock schedule share one coordinated plan. |

**Secondary metrics tracked (not yet quantified):** late orders, truck detention charges, scrap dispatched, and Dock Door 1–4 utilisation.

---

## 4. Solution Overview & Innovation

**Core Idea:** One Digital Twin that follows every order from incoming paper roll to outbound truck. **Thirteen software agents across four layers** each own one decision: Orchestrator (1), Planning & Risk (2), Machine Health (1), six shop-floor production stages (6), Internal Transport (1), Storage (1), and Docks (1). All agents communicate through one **Shared Event Log and Batch Registry**, with a human **Shift Supervisor** approving major changes.

**Walkthrough Example:** Vibration rises on the **flexo press**.
1. The **Machine Health Agent** detects the anomaly and estimates a failure window.
2. The **Production Risk Agent** re-scores affected **Type B (Branded Retail)** orders from *Producible* to *At Risk*.
3. The **Orchestrator Agent** runs what-if simulations—such as prioritizing **Type A (Plain Brown)** cartons first, since they skip flexo printing—and compares late orders, truck wait time, and dock utilisation.
4. The **Dock Agent** proposes moving the affected Type B outbound truck slot.
5. The **Shift Supervisor** reviews the plain-language rationale and before/after KPIs, then approves.

### What Is Non-Obvious
- Machine health and quality defect trends directly trigger **dock and fleet rescheduling**, not just isolated maintenance alerts.
- **Adaptive SKU pipelines with a mandatory quality gate:** Type A plain cartons automatically skip flexographic printing, but **no batch skips Quality Control**. Camera inspection is used where fitted (`cv_enabled = true`), with recorded manual inspection otherwise (`cv_enabled = false`).
- **End-to-end lineage:** One Master Batch ID links incoming paper roll, glue/ink lot, machine run, 3D rack slot, and outbound dock door.
- **Explainable recommendations:** Every agent decision logs its trigger, rule, KPI delta, and rationale per Batch ID.

### Possible IP
Method for propagating machine-health and quality risk into 3D storage-slot and dock rescheduling, cross-layer orchestration rules, and the reusable plant data model. We expect software copyright and know-how; we have not conducted a patent search and make no patentability claim.

### Digital Twin Capability Snapshot
- [x] Real-time monitoring
- [x] Predictive analytics
- [x] Scenario / simulation capability
- [x] Optimisations / prescriptive recommendations
- [x] Data integration and interoperability
- [ ] Security and Data Privacy *(future production hardening scope)*

---

## 5. Comparable Solutions & Differentiation

**Existing comparable solutions exist (`Yes`).** We do not claim to replace them or to be the first twin of a yard or a machine.

| Comparable Product | Published Focus |
| :--- | :--- |
| **[FourKites Facility Twin](https://www.fourkites.ai/platform/digital-twins/facility-twin)** | Real-time digital replica of plants, yards, and docks with Dynamic Yard Management, AutoGate CV check-in, Dock Optimization, and AI scheduling agent **Alan** for appointments and conflict resolution. |
| **[ABB Logistic Insight](https://www.abb.com/global/en/areas/automation/solutions/industrial-software/autonomous-operations/logistic-insight)** | Automated yard operations including license-plate check-in, intelligent bay allocation, and ERP/TMS/WMS integration. |
| **[Corrugated Samadhan ERP](https://samadhanindia.com/how-corrugated-samadhan-streamlines-your-manufacturing-process/)** | Dynamics 365 Business Central-based ERP covering reel/deckle planning, converting schedules, WIP quality checks, palletization/bundling, and dispatch trip planning. |

In the vendor pages reviewed, we did not find a single closed loop propagating **PLC machine condition and quality-defect results through batch storage into dock re-planning**.

### How Our Solution Differs
- **Starts inside the factory:** Dock schedules react to whether goods will actually be ready—not only to when the truck will arrive.
- **Explains trade-offs before acting:** What-if runs compare candidate plans on late orders, truck waiting, and dock use with supervisor sign-off.
- **Sized for smaller plants:** Can start with barcode scans and a few sensors, adding camera inspection later (`cv_enabled` toggle).
- **Extends to the industrial park:** Multiple factories can later share arrival and dock-slot data to reduce queuing at common gates.

---

## 6. What Makes It a DigiTwin

| Pillar | Definition in This System |
| :--- | :--- |
| **1. Physical Entity Represented** | Factory-to-dock system of a corrugated box plant: corrugator, slitter-scorer, die-cutter, and flexo press; raw material rolls and active batches; quality station; floor trolleys and heavy-duty pallet lifting equipment (labelled **"hook lift"** in the architecture diagram); a **48-slot warehouse rack**; **Dock Doors 1–4**; and **outbound trucks arriving for loading**. Each holds live state (machine health, batch stage/location, slot occupancy, door schedule). The prototype mirrors a simulated plant; a pilot connects the real one. |
| **2. Behaviour Model** | Discrete-event simulation (**SimPy**) models queues, processing times, breakdowns, transport, and dock occupancy. Agent rules represent ownership decisions and conflict resolution. ML models detect sensor anomalies and demonstrate Remaining Useful Life (RUL) estimates. A **0–100 Risk Score** combines order quantity, due date, capacity, and machine health. What-if runs execute from the current state; PLC, sensor, and scan events keep the twin synchronised. |
| **3. Decision / Feedback Loop** | The shift supervisor approves major recommendations; routine slotting and routing run within policy rules. Approved actions update job sequence, maintenance timing, carrier tasks, rack slot, and dock door. Operators confirm execution via scans at intake, stage completion, and dispatch (with rack put-away scans planned for the pilot). Scans and new sensor streams update the twin, comparing predicted vs. actual results and logging error for threshold tuning and future retraining. |

---

## 7. Layered 13-Agent Architecture

Full diagrams are stored in `docs/` (`architecture-diagram.jpeg` and `13-agent-architecture-specifications.pdf`).

### Reference Plant SKUs (Corrugated Box Plant)
- **Type A — Plain Brown Shipping Cartons (`custom_printing_required: false`):** Automatically **skips Agent 8 (Finishing / Flexo Printing)** via an arched bypass from Assembly directly to mandatory QC.
- **Type B — Custom Branded Retail Cartons (`custom_printing_required: true`):** Runs the **full pipeline**, including flexographic logo, icon, and barcode printing.

### Complete Agent Registry (4 Layers, 13 Software Agents + Human-in-the-Loop)

| Layer | Agent # & Name | Core Responsibility |
| :--- | :--- | :--- |
| **Layer 0: Orchestration** | **Agent 1: Orchestrator Agent** | Subscribes to Shared Event Log; detects cross-layer clashes (rush e-commerce orders vs. press backlog, machine degradation, fleet/dock contention); runs what-if KPI evaluations; resolves conflicts (e.g., prioritizing Type A plain batches, reallocating floor trolleys); escalates major calls to the human **Operator (Plant/Shift Supervisor)**; logs explainable rationales per Batch ID. |
| **Layer 1: Planning & Risk** | **Agent 2: Production Risk Agent** | Evaluates new orders from **Order Intake** (external ERP/sales/e-commerce feed) against active WIP, due dates, and machine health/RUL; outputs a **Risk Score (0–100)** classifying each order as *Producible*, *At Risk*, or *Not Producible*. |
| **Layer 1: Planning & Risk** | **Agent 3: Production Planner Agent** | Sequences orders by Orchestrator priority and risk score; assigns adaptive `pipeline_stages` per batch (Type A skips Finishing; Type B keeps full line; **QC is never skipped**); binds BOM and Batch ID. |
| **Layer 2: Predictive Maintenance** | **Agent 4: Machine Health Agent** | Ingests high-frequency **PLC readings** (vibration, temperature, motor current, speed, cycle count from corrugator, slitter-scorer, die-cutter, flexo press) plus upstream QC defect trends; runs anomaly detection & RUL estimation to emit Health Scores and Failure Windows. |
| **Layer 2: Shop-Floor** | **Agent 5: Inbound & Materials Agent** | Scans barcodes on incoming paper rolls (`ROLL-KRAFT-884`, `ROLL-MED-114`), starch glue (`GLUE-STARCH-05`), and ink tubs (`INK-BLK-09`); validates against Batch BOM, raises mismatch alerts, and binds GSM/flute grade (B/C/E-flute) & lot IDs to the Batch ID. |
| **Layer 2: Shop-Floor** | **Agent 6: Preparation Agent** | Monitors heated corrugator lamination and slitter-scorer cutting into flat corrugated blank sheets; tracks qty in/out, trim scrap, cycle time, and streams PLC telemetry upward. |
| **Layer 2: Shop-Floor** | **Agent 7: Assembly & Forming Agent** | Monitors die-cutting, creasing, flap slotting, and gluing/stitching into flat-packed Regular Slotted Containers (RSC); merges incoming rework units; operates the adaptive post-assembly gate (Type B → Finishing; Type A → directly to QC). |
| **Layer 2: Shop-Floor** | **Agent 8: Finishing Agent** *(Skippable)* | Executes flexographic printing of logos, handling icons, and shipping barcodes for **Type B only**; tracks ink usage and press backlog depth; alerts Orchestrator when the flexo queue clogs. |
| **Layer 2: Shop-Floor** | **Agent 9: Quality Control Agent** *(Mandatory)* | Never skipped. Uses optional Computer Vision (`cv_enabled = true/false`, or recorded manual inspection) to detect crushed fluted edges, torn flaps, glue seam misalignment, and smudged prints. Passed cartons proceed to Packaging; rejected units enter the **Rework / Scrap** loop (deducting yield); recurring defect trends feed upstream to Agent 4. |
| **Layer 2: Shop-Floor** | **Agent 10: Packaging & Batching Agent** | Consolidates approved cartons into **25-unit strapped bundles (< 150 kg)** or **500-unit shrink-wrapped pallets (500–800 kg)**; computes `gross_weight_kg`; assigns Master Batch ID and QR/barcode label; emits `batch ready`. |
| **Layer 3: Outbound Logistics** | **Agent 11: Routing Agent** | Applies deterministic weight-based fleet allocation: **Floor Trolleys (< 150 kg)** for strapped bundles vs. **Heavy-Duty Pallet Lifting Equipment / Hook Lifts (500–800 kg)** for bulk pallets; requests optimal 3D slot from Agent 12 and plans floor transport paths. |
| **Layer 3: Outbound Logistics** | **Agent 12: Storage Agent** | Owns the live **48-slot 3D Warehouse Rack Grid (`4 Zones × 4 Racks × 3 Tiers`)**. Color-codes slots: **Green** (Empty), **Blue** (Plain Cartons), **Purple** (Branded Cartons), **Amber** (Dwell > 24 hrs), and **Pulsing Red** on Operator Batch ID lookup. Emits `slot ready` to Agent 13. |
| **Layer 3: Outbound Logistics** | **Agent 13: Dock Agent** | Combines `slot ready` signals with outbound truck schedules and Gate/ULIP ETA feeds; assigns open **Dock Doors 1–4**; binds QR manifests to scheduled box trucks/containers; triggers pallet loading; logs dock turnaround and truck wait KPIs. |

**Shared Infrastructure:** Every agent publishes to and reads from the **Shared Event Log and Batch Registry** (bidirectional pub/sub bus + lineage store linking `paper roll / glue & ink lot → Master Batch ID → 3D storage slot → dock door`).

---

## 8. Data Ecosystem & Schemas

### Portal Data Sources (8 Registered Entries)

| # | Source / Location | Type | Status | Purpose & Caveats |
| :-: | :--- | :--- | :--- | :--- |
| **1** | This repository (`schemas/batch_event_schema.json`) | Real-time, private *(planned pilot schema)* | Simulated in prototype | PLC & machine sensors: vibration, temperature, motor current, speed, and cycle count for health scoring. |
| **2** | This repository (`schemas/batch_event_schema.json`) | Real-time, private *(planned pilot schema)* | Simulated in prototype | Barcode & QR scans: material checks, batch stage completion, dispatch confirmation, and pilot rack put-away scans. |
| **3** | This repository (`schemas/batch_event_schema.json`) | Transactional, private *(planned pilot schema)* | Simulated in prototype | Orders & bill of materials (ERP or CSV): quantity, SKU type, and due date for planning and risk scoring. |
| **4** | This repository (`schemas/batch_event_schema.json`) | Operational, private *(planned pilot schema)* | Simulated in prototype | Quality inspection records: defect trends, rework, and scrap (from CV or manual check). |
| **5** | This repository *(synthetic generator planned)* | Synthetic | Planned (prototype core) | Our own synthetic plant event generator feeding all prototype flows, clearly labelled as synthetic. |
| **6** | [ULIP Portal — `https://www.goulip.in`](https://www.goulip.in) | Government API | Access to be requested | FASTag and vehicle data to estimate outbound truck arrivals. Mock feed with identical interface serves as fallback. *(FASTag yields discrete toll-event estimates, not continuous GPS.)* |
| **7** | [UCI AI4I 2020 Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) | Public, synthetic (CC BY 4.0) | Ready for dev | 10,000 rows, 6 core input features (`Type`, air/process temperature, rotational speed, torque, tool wear — **no vibration or motor-current columns**). Used separately to train/test failure classification; RUL estimates are demonstrated on synthetic degradation data. |
| **8** | [DefectAtlas-20 (Zenodo)](https://doi.org/10.5281/zenodo.21719370) | Public images | Ready for dev | 13,233 RGB smartphone photos across 20 classes (10 materials × defect/no-defect, incl. **cardboard**) with image-level labels ([PMC13571519](https://pmc.ncbi.nlm.nih.gov/articles/PMC13571519/)). Box-specific images (crushed edges, smudged prints) are still needed. |

### Sample Batch Event Schema (`schemas/batch_event_schema.json`)

> Note: `"HOOK_LIFT"` in `allocated_carrier.carrier_type` corresponds to the heavy-duty pallet lifting equipment labelled `"hook lift"` in the architecture diagram.

```json
{
  "batch_id": "BATCH-2026-1042",
  "order_id": "ORD-ECOM-889",
  "sku_type": "PLAIN_RSC_C_FLUTE",
  "custom_printing_required": false,
  "raw_material_barcodes": ["ROLL-KRAFT-201", "ROLL-MED-114", "GLUE-STARCH-05"],
  "pipeline_stages": [
    "INBOUND_BARCODE",
    "PREPARATION_CORRUGATE",
    "ASSEMBLY_FOLD_GLUE",
    "QC_CV_CHECK",
    "PACKAGING_PALLETIZE"
  ],
  "qc_cv_result": {
    "cv_enabled": true,
    "status": "PASS",
    "defect_detected": null,
    "confidence": 0.98
  },
  "packaging_unit": "SHRINK_WRAPPED_PALLET",
  "gross_weight_kg": 620,
  "allocated_carrier": {
    "carrier_type": "HOOK_LIFT",
    "carrier_id": "HL-03"
  },
  "storage_3d_location": {
    "zone": "Z-B",
    "rack": "R-02",
    "tier": "T-01",
    "coordinates": [2, 1, 0]
  },
  "dock_assignment": {
    "dock_door": "DOCK-02",
    "truck_id": "TRK-MH04-9921",
    "status": "READY_FOR_LOADING"
  }
}
```

---

## 9. Planned Prototype Features & Demo Scenarios

| # | Feature Name | Status | Demo Walkthrough |
| :-: | :--- | :--- | :--- |
| **1** | **Live order-to-dock twin with 3D rack** | Planned | Simulated events stream in. An inbound barcode scan binds raw paper rolls and glue/ink lots to a Batch ID. We track one Type A and one Type B order through each stage; Type A skips printing. QC (CV tested on DefectAtlas-20 cardboard images, or recorded manual inspection) logs defects and deducts scrap before packing. Searching a Batch ID pulses its 3D rack slot red. |
| **2** | **Machine health to order risk** | Planned | We inject a **flexo press vibration fault**. The demo surfaces the anomaly, an estimated failure window, and affected Type B orders flipping from *Producible* to *At Risk*, while Type A orders remain unaffected by the press constraint. |
| **3** | **What-if and supervisor approval** | Planned | A rush order arrives during a flexo press backlog. The twin compares two or three candidate plans across late orders, truck wait time, and dock utilisation. The supervisor approves one plan and the schedule updates with its rationale logged. |
| **4** | **Transport and dock scheduling** | Planned | Bundles under 150 kg route to floor trolleys and 500–800 kg pallets route to heavy-duty pallet lifting equipment (labelled "hook lift" in the architecture diagram). A delayed outbound truck ETA triggers dock-door reassignment. |

---

## 10. Pre-Existing Open-Source Components

All listed components have status **`Planned reuse`**.

| Component | Owner / License | Role in Prototype |
| :--- | :--- | :--- |
| **Python & FastAPI** | Open source | Backend REST/WebSocket API, agent orchestration & event loop |
| **SimPy** | Open source | Discrete-event simulation engine (queues, breakdowns, dock occupancy) |
| **Eclipse Mosquitto (MQTT)** | Open source | Lightweight pub/sub broker for simulated PLC & scan events |
| **scikit-learn** | Open source | Anomaly detection & failure classification (tested on AI4I 2020) |
| **OpenCV** | Open source | Optional Computer Vision QC pipeline (tested on DefectAtlas-20) |
| **React & Three.js** | Open source | Floor console, live KPI dashboard & 48-slot 3D warehouse twin |
| **PostgreSQL** | Open source | Shared Event Log, Batch Registry & historical KPI storage |

---

## 11. Key Risks & Mitigations

| # | Impact | Risk | Mitigation |
| :-: | :--- | :--- | :--- |
| **1** | **High** | Scope: 13 agents in 21 days | Keep agents as lightweight modules on one event bus. Build one complete end-to-end flow by Day 10; share one reusable template across the six shop-floor stage agents. |
| **2** | **High** | No real plant data | Use a clearly labelled synthetic generator with explicit assumptions; calibrate with plant inputs if site access is secured. |
| **3** | **Medium** | ULIP access delayed | Apply early and develop against a mock feed with the same interface *(third-party guides report ~7–14 working days for sandbox onboarding post approval/NDA)*. Treat FASTag events as discrete ETA estimates, not continuous GPS. |
| **4** | **Medium** | Predictive model unreliable on unfamiliar machines | Maintain rule-based threshold fallbacks. Frame RUL curves strictly as demonstrations, not validated field accuracy. |
| **5** | **Medium** | 3D view or integration overruns | Freeze the JSON event/schema contract in Week 1 and maintain a 2D rack grid view as a fallback. |

---

## 12. 21-Day Build Roadmap & Planned Repository Layout

### Planned Build Milestones
- **Days 1–5:** Freeze JSON schema, deploy PostgreSQL Event Log + Mosquitto broker, scaffold reusable stage-agent template & synthetic batch generator.
- **Days 6–10:** Complete one end-to-end flow (Type A & Type B routing, QC toggle, trolley/pallet allocation, Dock Door assignment).
- **Days 11–16:** Integrate SimPy what-if evaluator, flexo-press anomaly/RUL demo (AI4I 2020 classification test), OpenCV DefectAtlas-20 check, and 48-slot Three.js rack twin.
- **Days 17–21:** Supervisor approval workflow, KPI comparison cards, mock ULIP ETA feed test, and demo recording.

### Repository Layout
```text
factory-gate-to-dock-door-digitwin/
├── README.md                                        # Project overview & idea submission mirror (present)
├── docs/
│   ├── architecture-diagram.jpeg                    # 4-layer, 13-agent system architecture (present)
│   └── 13-agent-architecture-specifications.pdf     # Per-agent internal block diagrams (present)
├── schemas/
│   └── batch_event_schema.json                      # Master batch/event contract (present)
├── backend/                                         # Planned: FastAPI, SimPy, MQTT & 13 agents
├── simulator/                                       # Planned: Labelled synthetic plant event generator
├── ml/                                              # Planned: scikit-learn (AI4I) & OpenCV QC (DefectAtlas-20)
└── frontend/                                        # Planned: React floor console, KPI cards & Three.js 3D rack
```

---

## 13. Users, Business Model & Scale-Up

- **Target Users:** Manufacturers managing their own dispatch, warehouse operators, and industrial park operators.
- **Model:** Per-site subscriptions for individual plants/warehouses and park-level licensing for multi-tenant industrial parks.
- **Scale-Up Path:**
  1. Single corrugated box plant (reference case, barcode + minimal sensors)
  2. Additional batch-manufactured products & multi-line plants (using generic stage-agent templates)
  3. Park-level Digital Twin coordinating outbound trucks and shared gate capacity across multiple factories via live **ULIP** truck and cargo ETAs

---

## 14. Supplemental Verified References

Additional background sources collected during submission validation (kept separate from the three primary evidence entries in Section 2):

- **Indian Logistics Cost & Policy:**
  - [DPIIT — Report on Logistics Cost Assessment in India (2025 PDF)](https://www.dpiit.gov.in/static/uploads/2025/09/c0d7c33f0b737ed71728ff6c2a35f1e7.pdf) *(16.9% of output for SMEs <= Rs 5 cr vs. 7.6% for large firms > Rs 250 cr; warehousing ~Rs 30/sq ft/month)*
  - [DPIIT — National Logistics Policy Deck (Aug 2025 PDF)](https://www.dpiit.gov.in/static/uploads/2025/08/82f0accb14e4f8f64996812374d08c70.pdf) *(official ULIP scale: 44 systems, 11 Ministries, 135 APIs, 2,000+ fields)*
  - [DPIIT — LEADS 2024 Report (Jul 2025 PDF)](https://www.dpiit.gov.in/static/uploads/2025/07/e50ba34b20da11cb5b4086fa1cdf3ad7.pdf) *(25.21 km/hr avg approach-road speed to terminals)*
  - [WAI & DPIIT — e-Handbook on Warehousing Standards (Jun 2025 PDF)](https://warehousingindia.org/wp-content/uploads/2025/06/e-Handbook-warehousing-standards-2025.pdf) & [2022 DPIIT Edition PDF](https://www.dpiit.gov.in/static/uploads/2025/07/f23f3b86829e598f17f5bb52335d1e0a.pdf)
- **ULIP Context & Onboarding:**
  - [PIB Press Release — ULIP FASTag/Gate Automation (PRID 1910298)](https://www.pib.gov.in/PressReleasePage.aspx?PRID=1910298&reg=3&lang=2)
  - [Nirmankit — ULIP API Integration Guide (Jun 2026)](https://www.nirmankit.in/learn/ulip-api-integration-how-to) *(third-party walkthrough)*
- **Corrugated Box Industry & Yard Benchmarks:**
  - [Packwares — Corrugation Production Bottlenecks Explained (Aug 2025)](https://www.packwares.com/blogs/corrugation-production-bottlenecks-explained/)
  - [Credence Research — Corrugated Box Manufacturing Plant Report (Nov 2026)](https://www.credenceresearch.com/plant-projects/corrugated-box-manufacturing-plant-project-report)
  - [DataDocks — Yard Management Software Options (Dec 2026)](https://datadocks.com/posts/best-yard-management-options)
- **Optional Future Datasets:**
  - [Roboflow Universe — Corrugated Box Defect Dataset (CC BY 4.0)](https://universe.roboflow.com/kardus/corrugated-box-defect/dataset/13) *(1,213 community-uploaded source images; audit labels before training)*
  - [NASA Ames PCoE Prognostics Data Repository](https://www.nasa.gov/ames/intelligent-systems/pcoe-2/pcoe-data-set-repository/) & [Kaggle C-MAPSS Mirror](https://www.kaggle.com/datasets/behrad3d/nasa-cmaps) *(public run-to-failure RUL benchmarks)*

---

*Built by **Team Delta** (Lead: **Rushil Shitut**) for the NLDSL DigiTwin Grand Challenge.*
