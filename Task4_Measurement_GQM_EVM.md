# Task 4: Software and Software Process Measurement

## 4.1 Goal-Question-Metric (GQM) Framework

Building on our Assignment 1 benchmark of **Grab Malaysia** (applied to the expanded **USM Campus Facility & Shuttle Booking System — GrabCampus** with GrabPay Wallet Checkout), the GQM framework below defines **2 Organizational Goals**, **4 Process Questions**, and **6 Quantitative Metrics** to track process stability, quality, and delivery efficiency.

### GQM Matrix

| Organizational Goal | Process Question | Quantitative Metric & Formula | Target Threshold |
| :--- | :--- | :--- | :--- |
| **G1: Ensure Reliable & Defect-Free Booking/Payment Transactions** (Eliminate double-bookings and payment discrepancies during peak campus registration.) | **Q1.1:** How effectively are concurrency and payment defects caught before production? | **M1: Defect Containment Effectiveness (DCE)** = `(Pre-release defects found in QA/CI ÷ Total defects found pre + post-release) × 100%` | ≥ 90% |
| | **Q1.1:** How effectively are concurrency and payment defects caught before production? | **M2: Defect Density** = `Confirmed Defects ÷ Story Points Delivered (or KLOC)` | ≤ 0.5 defects / SP (baseline calibrated in 4.3) |
| | **Q1.2:** Is the automated slot-locking and GrabPay checkout flow meeting our reliability & SLA targets? | **M3: Double-Booking / Race-Condition Incident Rate** = `(Duplicate slot locks ÷ Total booking attempts) × 100%` | 0.00% |
| | **Q1.2:** Is the automated slot-locking and GrabPay checkout flow meeting our reliability & SLA targets? | **M4: End-to-End Checkout p99 Response Time** = `99th percentile latency from Slot Lock → GrabPay settlement → QR Pass` | < 2.0 seconds |
| **G2: Improve Agile Delivery Predictability & CI/CD Speed** (Reduce waiting time and rework waste across 2-week Scrum sprints.) | **Q2.1:** Is the team delivering planned sprint commitments predictably? | **M5: Sprint Velocity Stability** = `Actual Story Points Completed per Sprint vs. Planned Velocity` | Within ±10% of target velocity |
| | **Q2.2:** How fast do automated CI/CD gates return feedback on Pull Requests? | **M6: Mean CI/CD Feedback Lead Time** = `Avg(Timestamp of Gate Pass/Fail − Timestamp of PR Push)` | ≤ 10 minutes |

### GQM Tree Overview
- **Goal 1 (G1):** Reliable, Defect-Free Transactions
  - **Q1.1:** Pre-release defect containment → **M1 (DCE)**, **M2 (Defect Density)**
  - **Q1.2:** Slot-lock & checkout SLA reliability → **M3 (Double-Booking Rate)**, **M4 (p99 Checkout Latency)**
- **Goal 2 (G2):** Agile Delivery Predictability & CI/CD Speed
  - **Q2.1:** Sprint commitment predictability → **M5 (Sprint Velocity Stability)**
  - **Q2.2:** Automated quality gate speed → **M6 (Mean CI/CD Feedback Lead Time)**

---

## 4.2 Agile Earned Value Management (Agile EVM) Tracking

To monitor schedule and cost performance across the **GrabCampus (Grab Malaysia benchmark)** release, we model a **5-Sprint (10-Week)** delivery plan covering the core booking engine, 3-minute Redis slot locking, GrabPay checkout, and automated CI/CD quality gates.

- **Budget at Completion (BAC):** RM 50,000 (RM 10,000 planned budget per 2-week sprint)
- **Total Planned Story Points (TSP):** 50 Story Points (10 SP planned per sprint)
- **Value per Story Point:** `RM 50,000 ÷ 50 SP = RM 1,000 / SP`

### Sprint-by-Sprint Agile EVM Table

| Sprint | Planned SP (Cum.) | Completed SP (Cum.) | Planned Value (PV) | Earned Value (EV) | Actual Cost (AC) | Schedule Variance (`SV = EV − PV`) | Cost Variance (`CV = EV − AC`) | Schedule Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Sprint 1** (Wk 1–2) | 10 | 8 | RM 10,000 | RM 8,000 | RM 9,500 | **−RM 2,000** | −RM 1,500 | Behind schedule (setup & Redis lock spikes) |
| **Sprint 2** (Wk 3–4) | 20 | 18 | RM 20,000 | RM 18,000 | RM 19,500 | **−RM 2,000** | −RM 1,500 | Behind schedule (GrabPay sandbox integration) |
| **Sprint 3** (Wk 5–6) | 30 | 29 | RM 30,000 | RM 29,000 | RM 29,000 | **−RM 1,000** | RM 0 | Recovering (CI/CD automation reduces rework) |
| **Sprint 4** (Wk 7–8) | 40 | 40 | RM 40,000 | RM 40,000 | RM 39,500 | **RM 0** | +RM 500 | On schedule |
| **Sprint 5** (Wk 9–10) | 50 | 50 | RM 50,000 | RM 50,000 | RM 49,000 | **RM 0** | +RM 1,000 | Completed on time & under budget |

### Burn-Up Chart Data (Cumulative Story Points)
- **Scope Baseline (Total Scope):** 50 SP flat across Sprints 1–5
- **Planned Burn-Up:** `10 → 20 → 30 → 40 → 50 SP`
- **Actual Earned Burn-Up:** `8 → 18 → 29 → 40 → 50 SP`

*(Note: Plot the Burn-Up chart in Excel/Google Sheets using the three series above and insert the image into the final PDF report under Section 5.2.)*
