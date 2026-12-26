# Task 1: Software Process Assessment

## 1.1 Formal Capability Rating (CMMI Maturity Level)

To ensure vertical alignment with Assignment 1, this assessment evaluates Grab Malaysia—specifically focusing on its mission-critical `On-Demand Booking Engine`, `Temporary Concurrency Slot Locking (Available → Locked → Booked)`, and `GrabPay Wallet Settlement Services`.

Rather than using ISO/IEC 15504 (SPICE)—which has been superseded by ISO/IEC 33001 and primarily targets rigid, hardware-heavy domains like automotive embedded systems—we selected **CMMI-DEV** (Capability Maturity Model Integration) as our evaluation baseline. CMMI aligns much better with Grab's modern microservices ecosystem (>250 services), Shift-Left CI/CD pipelines, and hybrid Agile/V-Model governance.

Based on Grab Malaysia's publicly documented engineering practices such as automated quality gates, chaos testing, and Bank Negara Malaysia e-money compliance, its core booking and settlement workflows operate at **CMMI Maturity Level 4 (Quantitatively Managed)**, with AI-driven dispatch optimization reaching **Level 5 (Optimizing)**.


## 1.2 Process Capability Profile Table
The table below maps Grab Malaysia's core booking and payment engineering practices against key CMMI Process Areas to establish a formal capability profile:

| CMMI Process Area | Target Domain Workflow | Assessed Level | Company Evidence & Engineering Justification |
| :--- | :--- | :--- | :--- |
| Requirements Management (REQM) & Development (RD) | On-Demand Booking & Checkout Flows | Level 3 (Defined) | Enforces standardized INVEST user stories, Definition of Ready (DoR), and pre-code Given-When-Then (GWT) acceptance scenarios (including edge-balance checks like RM 9.99 vs. RM 10.00) before any sprint coding begins. |
| Verification (VER) & Validation (VAL) | Concurrency Slot Locking (`Available → Locked → Booked`) | Level 4 (Quantitatively Managed) | Replaces manual end-of-cycle QA with automated Shift-Left TDD unit suites, SAST security scans, and peer concurrency audits in CI/CD. System performance is strictly governed against a &lt; 2.0s p99 checkout SLA under peak load simulations. |
| Quantitative Project Management (QPM) | Temporary Slot Locking (Redis TTL & Timeout Release) | Level 4 (Quantitatively Managed) | Manages lock contention and exact 180-second (3-minute) TTL auto-release using statistical latency budgets and real-time canary telemetry dashboards rather than guesswork. |
| Causal Analysis and Resolution (CAR) | GrabPay Wallet Settlement & Ledger Reconciliation | Level 4 (Quantitatively Managed) | Governed by strict BNM e-money regulations with zero tolerance for double-charging or race conditions. High-value settlements (&gt; RM 250) mandate hardware-backed Local Biometric MFA, backed by automated transaction idempotency and root-cause defect prevention. |
| Organizational Performance Management (OPM) | Real-Time Driver/Slot Dispatch & Dynamic Routing | Level 5 (Optimizing) | Beyond maintaining baseline stability, Grab continuously feeds live supply-demand telemetry and historical traffic data into machine learning models to dynamically optimize dispatch matching and reduce booking latency. |

## 1.3 Gap Analysis (Bottlenecks, Risks & Maturity Shortfalls)
Even though Grab Malaysia's core production engines operate at Level 4/5, benchmarking our expanded USM-to-GrabCampus Booking & Payment workflow against real-world operational constraints reveals four critical process gaps that require formal Software Process Improvement (SPI) in Task 2 and Task 3:

1. **Gap 1: Insufficient Quantitative Monitoring of Costs, Schedules, and Defect Thresholds** *(Measurement & Governance Bottleneck)*
   - **Current State vs. Target:** Although core engineering workflows track service latency and runtime SLAs, project-level metrics across sprints lack unified quantitative baselines for cost variance, schedule adherence, and pre-release defect density thresholds.
   - **Risk:** Without defined statistical control limits and Earned Value / defect-rate tracking, management cannot detect creeping budget overruns, sprint slippage, or rising rework costs early enough to trigger corrective action.

2. **Gap 2: Frontend and QA Dependency on Backend Slot-Lock API Availability** *(Design & Integration Bottleneck)*
   - **Current State vs. Target:** During rapid 2-week sprints, frontend checkout teams and QA engineers frequently experience "waiting waste" while waiting for backend booking and 180-second Redis TTL slot-lock APIs to be completed, stabilized, or updated in staging environments.
   - **Risk:** Without early API contract locking and reliable mock/stub services prior to parallel development, integration testing is delayed until late in the sprint, increasing the likelihood of handoff defects during slot-lock transitions (`Available → Locked → Booked`).
