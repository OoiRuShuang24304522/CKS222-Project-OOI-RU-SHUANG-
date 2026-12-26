<img width="600" height="371" alt="GrabCampus Agile EVM Burn-Up Chart (Cumulative Story Points)" src="https://github.com/user-attachments/assets/b2b5e36b-2bd3-42ac-ac43-a2b55570c15d" />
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
- <img width="600" height="371" alt="GrabCampus Agile EVM Burn-Up Chart (Cumulative Story Points)" src="https://github.com/user-attachments/assets/840a6526-a81d-42ff-8166-96e6d93c9a4f" />


---

## 4.3 Matric-Numbered Sizing Algorithm (Defect Threshold, Sprint Velocity & Flow Baseline)

To establish a unique, team-specific baseline free from generic template values (Anti-AI Defense), this section executes a deterministic **Matric-Numbered Sizing Algorithm** using all five team members' USM matric numbers from Assignment 1, integrated directly with the **Week 12 Software Measurement formulas** (Defect Density, Defect Removal Efficiency, Sprint Velocity, and Little's Law).

### 1. Input Team Matric Numbers
| Member | Matric No. | Last Two Digits (`Mᵢ`) | Last Single Digit (`Dᵢ`) |
| :--- | :---: | :---: | :---: |
| Ooi Ru Shuang (Leader) | `24304522` | `22` | `2` |
| Ku Yun Shuang | `24304022` | `22` | `2` |
| Lim Bing Yi | `24304515` | `15` | `5` |
| Chiam Zhi Huai | `24303835` | `35` | `5` |
| Cheah Jinn Honn | `24303397` | `97` | `7` |

- **Sum of Last Two Digits (`S₂`):** `22 + 22 + 15 + 35 + 97 = 191`
- **Sum of Last Single Digits (`S₁`):** `2 + 2 + 5 + 5 + 7 = 21`
- **Mean of Last Two Digits (`M̄`):** `191 ÷ 5 = 38.2`[cite: 3]

---

### 2. Sprint Velocity Calculation (`V_target`)
Using the normalized single-digit sum (`S₁`) anchored to a 2-week (10-working-day) Scrum sprint for a 5-member team:

$$\text{Target Sprint Velocity } (V_{\text{target}}) = \left\lfloor \frac{S_1}{2} \right\rfloor = \left\lfloor \frac{21}{2} \right\rfloor = \mathbf{10\text{ Story Points / Sprint}}$$

- **Consistency Check with Section 4.2 (Agile EVM):**
  - Across **5 Sprints**, total planned scope = `5 × 10 SP = 50 SP` (exact alignment with the 4.2 EVM baseline).
  - **Acceptable Stability Band (±10%):** `9 SP` to `11 SP` per sprint.

---

### 3. Flow Baseline via Little's Law (Week 12)
Applying **Little's Law** (`Cycle Time = WIP ÷ Throughput`) to keep sprint flow predictable:

- **Throughput (`λ`):** `10 SP ÷ 10 working days = 1.0 SP / day`
- **Target WIP Cap:** Derived from team size (`5 developers`, capped at `WIP = 3` concurrent stories to prevent multitasking waste)
- **Expected Average Cycle Time (`W`):**
  $$\text{Cycle Time} = \frac{\text{WIP}}{\text{Throughput}} = \frac{3\text{ SP}}{1.0\text{ SP/day}} = \mathbf{3.0\text{ working days / story}}$$

---

### 4. Defect Threshold Calculation (`DT`)
Connecting our matric-seeded baseline to **Week 12 Defect Mathematics** (`Defect Density = Total Defects ÷ Software Size` and `DRE = D_pre ÷ (D_pre + D_post) × 100%`):

1. **Baseline Defect Density Ceiling (`DD_max`):**
   $$\text{DD}_{\max} = \frac{\bar{M}}{100} = \frac{38.2}{100} \approx \mathbf{0.38\text{ defects / Story Point}}$$
   *(Stricter than the general 0.5 defects/SP threshold, reflecting zero-tolerance financial reliability for GrabPay.)*

2. **Sprint Defect Threshold (`DT_sprint`):** `DT_sprint = V_target × DD_max = 10 × 0.382 = 3.82 ≈ 4 defects / Sprint (max)`

3. **Release Defect Threshold (`DT_release` across 50 SP):**
   $$\text{DT}_{\text{release}} = 50 \times 0.382 = 19.1 \approx \mathbf{19\text{ total defects pre-release}}$$
   - With a **target DRE ≥ 90%**, maximum allowable **post-release escaped defects (`D_post`)** is:
     $$D_{\text{post}} \le 19 \times (1 - 0.90) = 1.9 \approx \mathbf{1\text{ minor defect (0 critical payment/double-booking defects)}}$$

---

### 5. Summary of Matric-Derived Control Baselines
| Measurement Output | Derived Value | Operational Control Rule |
| :--- | :---: | :--- |
| **Target Sprint Velocity (`V_target`)** | **10 SP / sprint** | Re-plan scope if velocity drops below `9 SP` for 2 consecutive sprints. |
| **Target Cycle Time (Little's Law)** | **3.0 days / story** | Cap active `WIP` at 3 SP; investigate bottlenecks if cycle time exceeds 4 days. |
| **Defect Density Ceiling (`DD_max`)** | **0.38 defects / SP** | Triggers root-cause review if exceeded during QA/CI testing. |
| **Sprint Defect Threshold (`DT_sprint`)** | **≤ 4 defects / sprint** | Blocks sprint release sign-off if > 4 unresolved defects remain. |
| **Release Defect Threshold (`DT_release`)** | **≤ 19 pre-release / ≤ 1 post-release** | Aligns with G1 target (`DRE ≥ 90%`) and 0.00% double-booking rate. |


