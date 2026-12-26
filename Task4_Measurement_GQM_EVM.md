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
