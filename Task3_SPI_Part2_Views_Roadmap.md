# Task 3: Software Process Improvement (Part 2)

> **Status:** Draft v0.3 (Pre-Final Integration for Google Docs)  
> **Changelog:**  
> - `v0.1`: Initial draft of ReMo 4 Views & 8-week roadmap  
> - `v0.2`: Aligned IP1/IP2, F1–F6, and role mappings with Task 2  
> - `v0.3`: Added measurable exit criteria per phase, risk triggers, and Task 4 cross-check items  

---

## 3.1 Refinement of Improvement Packages (ReMo Four Analytical Views)

Building on Task 2’s IDEAL/PDCA plan and ReMo correlation matrix, we refine **IP1** (`Gap 2 / F1–F3`) and **IP2** (`Gap 1 / F4–F6`) across all four ReMo analytical views:

- **IP1:** Automated API Contract Mocking & Dependency Sync *(F1: Late API contracts, F2: Frontend dependency, F3: Late integration defects — ReMo total 13/15)*
- **IP2:** Agile EVM & Predictive Defect Threshold Dashboard *(F4: Insufficient cost/schedule monitoring, F5: Insufficient defect threshold monitoring, F6: Limited measurement-based corrective actions)*

| ReMo Analytical View | IP1: Automated API Contract Mocking & Dependency Sync | IP2: Agile EVM & Predictive Defect Threshold Dashboard |
| :--- | :--- | :--- |
| **1. Organizational View**<br>*(Roles & Resources)* | - **Accountable:** Tech Lead & Backend Microservice Developer (Design/Dev)<br>- **Consumers:** UI/Frontend Developer & QA & Acceptance Engineer (Testing)<br>- **Effort:** ~4 hrs/sprint to maintain OpenAPI specs & mock stubs; no extra headcount. | - **Accountable:** Product Owner / Tech Lead (Project Planning)<br>- **Supporting:** QA & Acceptance Engineer (QA)<br>- **Effort:** Automated pull from GitHub/Jira into a lightweight dashboard; reviewed during Sprint Reviews. |
| **2. Software Life Cycle View**<br>*(Phase Timing)* | - Triggered at **V-Model Level 3 (Design / API Architecture)** on **Day 1 of Sprint Planning**.<br>- Unblocks parallel **Development** & **Testing** before backend 3-min slot-lock code (`Available → Locked → Booked`) is complete. | - Active continuously during **Acting / Do** (Sprint Execution).<br>- Evaluated at **Check / Act** checkpoints (Sprint Review & Retrospective), feeding back into **Project Planning**. |
| **3. Assessment Model View**<br>*(CMMI-DEV v2.0)* | - Closes **Gap 2** (`F1–F3`).<br>- Reinforces **RDM** and **VV** via traceability from `WP1` (GWT specs) to `WP2` (PR tests). | - Closes **Gap 1** (`F4–F6`).<br>- Elevates **QPM** from **CL 1 (Initial)** toward **CL 3 (Defined)** using quantitative thresholds. |
| **4. Business Value View**<br>*(ROI & Quality)* | - Reduces waiting waste (`F2`) and late integration rework (`F3`).<br>- Faster checkout delivery and lower double-booking risk on GrabCampus. | - Early warning on Schedule Variance (`SV`), Cost Variance (`CV`), and defect spikes.<br>- Protects GrabPay reliability and BNM e-money compliance. |

---

## 3.2 SPI Implementation Roadmap (8-Week Pilot)

| Phase & Timeline | IDEAL / PDCA Stage | Key Activities & Deliverables | Owner(s) | Exit Criteria / Success Signal |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1: Setup**<br>*(Weeks 1–2)* | **Establishing / Acting (Plan)** | - Publish OpenAPI contract & mock templates in Notion SPEM 2.0 EPG.<br>- Configure Agile EVM (`PV, EV, AC, SV`) sheet & defect thresholds.<br>- Run 1-hr team briefing. | PO, Tech Lead, QA Eng. | Templates live in Notion; all 5 roles confirm access. |
| **Phase 2: Pilot Sprint 1**<br>*(Weeks 3–4)* | **Acting (Do & Check)** | - Pilot **IP1** on slot-lock API so Frontend/QA work off mocks from Day 1.<br>- Start baseline tracking of effort, velocity, and defects for **IP2**. | Backend Dev, Frontend Dev, QA Eng. | 0 days blocked waiting for backend API schema; baseline EVM logged. |
| **Phase 3: Pilot Sprint 2**<br>*(Weeks 5–6)* | **Acting (Check & Act)** | - Enforce automated contract-validation checks in GitHub Actions (`WP2`).<br>- Trigger corrective actions (`F6`) if `SV < 0` or defects breach threshold. | Tech Lead, Senior Peer Reviewer / DevSecOps | 100% PRs pass contract check; corrective actions documented. |
| **Phase 4: Evaluate & Scale**<br>*(Weeks 7–8)* | **Learning (Act)** | - Compare pilot waiting time, integration defects (`F3`), and `SV` vs. Task 1 baseline.<br>- Standardize winning SOPs into Notion EPG for wider Grab squads. | Entire Squad & SEPG | Final pilot summary approved for company-wide rollout. |

---

## 3.3 Risk Mitigation, Resistance Management & Change Governance

| Risk / Challenge | Trigger / Symptom | Mitigation Strategy |
| :--- | :--- | :--- |
| **Developer Resistance** | Team complains extra specs/EVM tracking slow down 2-week sprints. | Automate OpenAPI linting & EVM pulls inside GitHub Actions/Jira. Run **Fist-of-Five consensus voting** (from Assignment 1) before locking new workflow rules. |
| **Outdated Mock Contracts** | Mock responses differ from actual backend slot-lock code. | Block backend PR merges (`WP2`) in CI/CD if API schemas change without updating the corresponding OpenAPI contract. |
| **Metric Gaming** | Story points inflated to hide schedule lag under **IP2**. | Pair velocity with quality: Story Points count toward `EV` only after `WP3` DoD and SAST checks pass 100%. |

### Process Change Governance
1. **Approval Gate:** Changes to API contract standards, defect thresholds, or EVM baselines require review by **Tech Lead / DevSecOps** and sign-off by **Product Owner**.
2. **Single Source of Truth:** Approved updates are logged inside the **Notion SPEM 2.0 EPG** and linked to sprint retrospectives (`Project Planning → Design → Dev & Test → QA → Project Planning`).
3. **Audit Trail:** All template and policy edits are submitted via GitHub PRs using `@student.usm.my` emails.
