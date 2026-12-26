
# Task 2: Software Process Improvement (Part 1)

## 2.1 SPI Strategic Plan: IDEAL and PDCA

The proposed SPI strategy for GrabCampus addresses two main process gaps:

- **Gap 1:** Insufficient quantitative monitoring of costs, schedules and defect thresholds.
- **Gap 2:** Frontend and QA dependency on backend slot-lock API availability.

IDEAL and Plan-Do-Check-Act (PDCA) guide systematic improvement.

### 2.1.1 Initiating

Define improvement objectives, obtain stakeholder commitment and assign responsibilities to the Product Owner and Tech Lead. The objectives are to reduce dependency delays and strengthen project monitoring and software quality.

### 2.1.2 Diagnosing

Review assessment findings, API dependencies, defect reports and sprint performance. Identify potential root causes and establish baselines for measuring improvement.

### 2.1.3 Establishing

Prioritise findings using the Recommendation Development Model (ReMo) and formulate two Improvement Packages:

- **IP1:** Automated API Contract Mocking & Dependency Sync.
- **IP2:** Agile EVM & Predictive Defect Threshold Dashboard.

### 2.1.4 Acting

Pilot automated API mocking, contract validation and Agile Earned Value Management (EVM) monitoring. Frontend developers and QA engineers can use mock responses while the backend slot-locking service is being implemented.

### 2.1.5 Learning

Compare pilot results against baseline measurements, conduct sprint retrospectives and document lessons learned. Incorporate effective practices into the Electronic Process Guide (EPG) and address remaining weaknesses in the next cycle.

### 2.1.6 Link to the PDCA Cycle

IDEAL provides the strategic framework, while PDCA supports iterative improvement during each sprint.

- **Plan:** Define API contracts, sprint objectives, defect thresholds and baseline indicators.
- **Do:** Implement API mocking, automated testing and Agile EVM monitoring.
- **Check:** Evaluate waiting time, integration defects, cost performance and schedule variance (SV).
- **Act:** Correct weaknesses, refine sprint planning and standardise effective practices.

## 2.2 ReMo Correlation Analysis

ReMo links related process weaknesses to coordinated improvement packages. The proposed findings are derived from the two gaps and require validation against Section 1.4.

| ID | Finding | Functional Area | Parent Gap |
|---|---|---|---|
| F1 | Late API contracts | Design | Gap 2 |
| F2 | Frontend dependency | Development | Gap 2 |
| F3 | Late integration defects | Testing | Gap 2 |
| F4 | Insufficient cost and schedule monitoring | Project Planning | Gap 1 |
| F5 | Insufficient defect threshold monitoring | Quality Assurance | Gap 1 |
| F6 | Limited measurement-based corrective actions | Project Planning and QA | Gap 1 |

### ReMo Correlation Matrix

Scoring scale:

- 0 = No relationship
- 1 = Weak relationship
- 2 = Moderate relationship
- 3 = Strong relationship

These scores are qualitative engineering judgements, not actual Grab statistics.

| Finding | F1 | F2 | F3 | F4 | F5 | F6 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| F1 | — | 3 | 3 | 2 | 2 | 1 | 11 |
| F2 | 3 | — | 3 | 2 | 1 | 2 | 11 |
| F3 | 3 | 3 | — | 2 | 3 | 2 | **13** |
| F4 | 2 | 2 | 2 | — | 2 | 3 | 11 |
| F5 | 2 | 1 | 3 | 2 | — | 3 | 11 |
| F6 | 1 | 2 | 2 | 3 | 3 | — | 11 |

The strongest relationships are:

- **F1–F2:** API readiness.
- **F1–F3:** Contract-based testing.
- **F2–F3:** Integration readiness.
- **F3–F5:** Test evidence for quality assurance.
- **F4–F6:** Performance-based planning.
- **F5–F6:** Defect-driven corrective actions.

F3 has the highest total (13/15), connecting technical coordination and quality governance. Accordingly, F1–F3 form IP1 and F4–F6 form IP2, which are refined in Section 3.

## 2.3 Finding Inputs, Outputs and Dependencies

| Area | Inputs | Outputs | Dependencies |
|---|---|---|---|
| Design | Business requirements and booking rules. | API contracts and system specifications. | Development and Testing depend on approved specifications. |
| Testing | API specifications, source code and acceptance criteria. | Test results and defect reports. | Depends on Design and Development outputs. |
| Quality Assurance | Test results, defect thresholds and Definition of Done. | Quality assessments and release recommendations. | Depends on Testing evidence. |
| Project Planning | Sprint backlog, effort records and quality reports. | Revised sprint plans, resource allocation and corrective actions. | Depends on QA and project performance measurements. |

**Process dependencies:**

Project Planning → Design → Development and Testing → Quality Assurance → Project Planning (feedback).

Delayed API contracts can block development and test preparation, increasing waiting waste, rework and schedule deviations. IP1 addresses technical dependencies, while IP2 monitors project performance and quality. Together, they aim to improve efficiency and predictability.
