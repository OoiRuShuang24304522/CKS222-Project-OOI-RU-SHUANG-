# Task 3: Software Process Improvement — Part 2 (ReMo Four Analytical Views & Implementation Roadmap)
---

## 1. Refinement of Improvement Packages (IPs) Using ReMo's Four Views

Building on the assessment findings from Task 1 and the IDEAL/ReMo correlation analysis from Task 2, we refine two candidate Improvement Packages (**IP1** and **IP2**) across ReMo's four analytical views:

* **IP1:** Automated API Contract Mocking & Dependency Sync (addresses *Gap 2: Frontend/QA waiting for slot-lock API contracts*).
* **IP2:** Agile EVM & Predictive Defect Threshold Dashboard (addresses *Gap 1: Lack of quantitative cost & schedule tracking*).

| ReMo Analytical View | IP1: Automated API Contract & Mock Sync | IP2: Agile EVM & Defect Threshold Governance |
| :--- | :--- | :--- |
| **1. Organizational View**<br>*(Resources, Roles & Ownership)* | - **Owner:** Tech Lead & Backend Microservice Developer<br>- **Consumers:** UI/Frontend Developer & QA Engineer<br>- **Effort:** ~4 hours/sprint to maintain OpenAPI/Swagger specs.<br>- No extra headcount required. | - **Owner:** Product Owner / Tech Lead<br>- **Contributor:** QA & Acceptance Engineer<br>- **Effort:** Automated data sync via GitHub/Jira; minimal manual overhead during Sprint Review. |
| **2. Software Life Cycle View**<br>*(Phase Timing & Integration)* | - Integrated at **V-Model Level 3 (Microservice & API Architecture)**.<br>- Completed on Day 1 of Sprint Planning before parallel frontend/backend coding starts. | - Tracked continuously during **Sprint Execution (Apex)**.<br>- Reviewed at **V-Model Level 1/2** checkpoints and Sprint Retrospectives. |
| **3. Assessment Model View**<br>*(CMMI-DEV v2.0 Alignment)* | - Strengthens **RDM** and **PCM**.<br>- Enforces bi-directional traceability between `WP1` (GWT specs) and `WP2` (PR code). | - Directly closes **Gap 1**, moving **Quantitative Project Management (QPM)** from **CL 1 (Initial)** toward **CL 3 (Defined)**. |
| **4. Business Value View**<br>*(ROI, Risk & Quality Impact)* | - Reduces waiting waste identified in Assignment 1 (Lean Waste 2).<br>- Speeds up feature delivery and lowers double-booking bugs (`Available -> Locked -> Booked`). | - Catches schedule/budget overruns early.<br>- Protects GrabPay transactions and BNM compliance by capping production defects. |

---

## 2. SPI Implementation Roadmap (8-Week Draft Plan)

* **Phase 1: Setup & Training (Weeks 1–2)**
  * Publish OpenAPI mocking templates and the Agile EVM tracking sheet in the Notion SPEM 2.0 EPG.
  * Hold a 1-hour walkthrough session for the 5-role squad.
* **Phase 2: Pilot Execution (Weeks 3–6 — Sprints 1 & 2)**
  * Enforce contract-first checks on every Pull Request (`WP2`) for the GrabCampus checkout module.
  * Record weekly `PV`, `EV`, `AC`, and `SV` metrics and monitor defect escape rates.
* **Phase 3: Evaluation & Rollout (Weeks 7–8)**
  * Compare pilot metrics against the Task 1 baseline.
  * Finalize working templates into Grab's standard CI/CD pipeline and update the EPG.

---

## 3. Risk Mitigation, Resistance Management & Change Governance

* **Developer Resistance ("Too much process slows sprints"):**
  * *Mitigation:* Automate contract validation and EVM data pulls directly inside GitHub Actions so developers avoid manual spreadsheets. Use **Fist-of-Five consensus voting** (carried over from Assignment 1) before locking new workflow rules.
* **Metric Gaming (Inflating Velocity):**
  * *Mitigation:* Enforce paired metrics—Story Points only count toward velocity when all `WP3` Definition of Done (DoD) and SAST checks pass 100%.
* **Change Governance:**
  * All process updates must be approved by the Senior Peer Reviewer & DevSecOps and logged in the Notion EPG.

---

## TODO / Next Steps for v0.2
- [ ] Align exact naming of IP1 and IP2 with Task 2 teammate once their ReMo correlation matrix is committed.
- [ ] Cross-check Task 4's exact GQM metrics & Matric sizing numbers to ensure consistency in the Business Value & QPM sections.
- [ ] Add a clean Mermaid or image diagram of the 8-week SPI Implementation Roadmap for the final PDF report.

