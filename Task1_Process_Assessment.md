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

## 1.3 Gap Analysis (Bottlenecks, Risks & Maturity Shortfalls)
Even though Grab Malaysia's core production engines operate at Level 4/5, benchmarking our expanded USM-to-GrabCampus Booking & Payment workflow against real-world operational constraints reveals four critical process gaps that require formal Software Process Improvement (SPI) in Task 2 and Task 3:

1. **Gap 1: Cross-Microservice Contract Drift & Integration Waiting** *(Design & Planning Bottleneck)*
   - **Current State vs. Target:** While individual microservices have strong CI gates, rapid 2-week sprint iterations across >250 distributed services still create dependency bottlenecks. Frontend checkout teams and QA engineers frequently experience "waiting waste" when backend booking APIs or GrabPay response contracts are updated mid-sprint.
   - **Risk:** Without synchronized API contract locking prior to parallel coding, mock responses diverge from staging reality, causing late integration failures during slot-lock handoffs.

2. **Gap 2: Manual Governance Overhead vs. Agile Velocity** *(Process Tailoring Shortfall)*
   - **Current State vs. Target:** Enforcing heavy V-Model verification gates and manual Senior Peer Reviewer sign-offs on every pull request protects financial safety, but creates a throughput bottleneck for low-risk UI or promotional updates.
   - **Risk:** Treating low-risk UI changes with the same heavy compliance gate as core payment logic slows down time-to-market, risking "extra processing" waste and developer friction.
