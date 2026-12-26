# Task 3: Software Process Improvement (Part 2)

## 3.1 Refinement of Improvement Packages (ReMo Four Analytical Views)

Directly building upon the IDEAL/PDCA plan and ReMo correlation analysis in Task 2, the two prioritized Improvement Packages (**IP1** addressing **Gap 2 / F1–F3** and **IP2** addressing **Gap 1 / F4–F6**) are refined across ReMo’s four analytical views:

* **IP1: Automated API Contract Mocking & Dependency Sync** *(F1: Late API contracts, F2: Frontend dependency, F3: Late integration defects)*
* **IP2: Agile EVM & Predictive Defect Threshold Dashboard** *(F4: Insufficient cost & schedule monitoring, F5: Insufficient defect threshold monitoring, F6: Limited measurement-based corrective actions)*

| ReMo Analytical View | IP1: Automated API Contract Mocking & Dependency Sync | IP2: Agile EVM & Predictive Defect Threshold Dashboard |
| :--- | :--- | :--- |
| **1. Organizational View**<br>*(Roles, Resources & Ownership)* | - **Accountable Owner:** Tech Lead & Backend Microservice Developer (Design/Development)<br>- **Primary Consumers:** Frontend Developer & QA Engineer (Testing)<br>- **Resource Allocation:** ~4 hours/sprint to maintain OpenAPI/Swagger specifications and mock server stubs; no additional headcount required. | - **Accountable Owner:** Product Owner / Tech Lead (Project Planning)<br>- **Supporting Role:** QA & Acceptance Engineer (Quality Assurance)<br>- **Resource Allocation:** Lightweight automated dashboard updated during Sprint Reviews via existing GitHub/Jira data. |
| **2. Software Life Cycle View**<br>*(Phase Timing & Integration)* | - Embedded during the **Design** phase (V-Model Level 3: Microservice & API Architecture) on **Day 1 of Sprint Planning**.<br>- Unblocks parallel **Development** and **Testing** before the backend slot-lock service (`Available → Locked → Booked`) is finished. | - Operated continuously during **Acting / Do** (Sprint Execution) and evaluated at **Check / Act** checkpoints (Sprint Review & Retrospective).<br>- Feeds directly into **Project Planning** for the next sprint’s backlog adjustment. |
| **3. Assessment Model View**<br>*(CMMI-DEV v2.0 Alignment)* | - Resolves **Gap 2** (`F1–F3`, especially `F3` with the highest ReMo score of **13/15**).<br>- Strengthens **Requirements Development & Management (RDM)** and **Verification & Validation (VV)** by maintaining traceability between `WP1` (GWT specs) and `WP2` (PR tests). | - Resolves **Gap 1** (`F4–F6`).<br>- Elevates **Quantitative Project Management (QPM)** from **CL 1 (Initial)** toward **CL 3 (Defined)** through objective performance and defect thresholds. |
| **4. Business Value View**<br>*(ROI, Risk & Quality Impact)* | - Eliminates waiting waste (F2) and reduces late integration rework (F3), accelerating checkout feature delivery.<br>- Reduces production double-booking risks and stabilizes the GrabCampus booking flow. | - Enables early detection of Schedule Variance (`SV`), Cost Variance (`CV`), and defect spikes before release.<br>- Protects GrabPay transaction reliability and budget predictability. |

---

## 3.2 SPI Implementation Roadmap

Following Task 2’s **IDEAL (Acting & Learning)** phases and **PDCA** cycles, the two Improvement Packages are rolled out over an 8-week pilot window:

| Phase & Timeline | IDEAL / PDCA Mapping | Key Activities & Deliverables | Responsible Roles |
| :--- | :--- | :--- | :--- |
| **Phase 1: Preparation & Setup**<br>*(Weeks 1–2)* | **Establishing / Acting (Plan)** | - Publish OpenAPI contract templates & mock server setup in Notion SPEM 2.0 EPG.<br>- Configure Agile EVM (`PV, EV, AC, SV`) tracking sheet and defect thresholds (aligned with Task 4).<br>- Run a 1-hour briefing for the 5-role squad. | Product Owner, Tech Lead, QA Engineer |
| **Phase 2: Pilot Sprint 1**<br>*(Weeks 3–4)* | **Acting (Do & Check)** | - Pilot **IP1** on the GrabCampus slot-lock API so Frontend & QA work with mocks from Day 1.<br>- Start collecting baseline sprint cost, velocity, and defect logs for **IP2**. | Backend Dev, Frontend Dev, QA Engineer |
| **Phase 3: Pilot Sprint 2 & Adjustment**<br>*(Weeks 5–6)* | **Acting (Check & Act)** | - Enforce automated contract validation checks in GitHub Actions PR gates (`WP2`).<br>- Conduct mid-pilot EVM review; trigger corrective actions (`F6`) if `SV < 0` or defects exceed threshold. | Tech Lead, Senior Peer Reviewer / DevSecOps |
| **Phase 4: Evaluation & Standardization**<br>*(Weeks 7–8)* | **Learning (Act)** | - Compare pilot waiting time, integration defects (`F3`), and `SV` against Task 1 baselines.<br>- Update the Notion EPG with refined SOPs and prepare for wider Grab squad rollout. | Entire Squad & SEPG |

---

## 3.3 Risk Mitigation, Resistance Management & Process Change Governance

| Risk / Challenge | Impact | Mitigation & Management Strategy |
| :--- | :--- | :--- |
| **Developer Resistance**<br>*(“Extra API specs and EVM tracking slow down sprints”)* | Medium–High | - Automate OpenAPI linting and EVM data extraction inside GitHub Actions/Jira so developers avoid manual data entry.<br>- Apply **Fist-of-Five consensus voting** (from Assignment 1) before locking new workflow rules so concerns are addressed collaboratively. |
| **Outdated Mock Contracts**<br>*(Mock responses diverge from real backend code)* | High | - Require backend PRs (`WP2`) to pass automated contract-validation tests before merging into staging; reject PRs that modify API schemas without updating the OpenAPI contract. |
| **Metric Gaming**<br>*(Inflating story points to look on-schedule)* | Medium | - Pair **IP2** velocity tracking with quality gates: Story Points only count toward Earned Value (`EV`) once all `WP3` Definition of Done (DoD) and SAST checks pass 100%. |

### Process Change Governance
1. **Approval Gate:** Any change to API contract standards, defect thresholds, or EVM baseline formulas must be reviewed by the **Tech Lead / Senior Peer Reviewer & DevSecOps** and approved by the **Product Owner**.
2. **Single Source of Truth:** Approved updates are logged inside the relational **Notion SPEM 2.0 EPG** with version dates and linked to sprint retrospectives (closing the `Project Planning → Design → Development & Testing → QA → Project Planning` feedback loop from Task 2).
3. **Traceability:** Every process modification is tracked via GitHub Pull Requests using `@student.usm.my` commits to maintain auditability.
