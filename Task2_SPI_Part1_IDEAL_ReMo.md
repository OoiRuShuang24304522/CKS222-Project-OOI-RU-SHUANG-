
# Task 2: Software Process Improvement (Part 1)

## 2.1 Introduction

Software Process Improvement (SPI) aims to enhance software quality, development efficiency and project predictability through systematic process improvements.

Based on the process assessment of Grab Malaysia's GrabCampus checkout module, two key improvement areas are identified:

- **Gap 1:** Insufficient quantitative monitoring of project costs, schedule performance and defect thresholds.
- **Gap 2:** Dependency of frontend development and QA activities on backend slot-lock API availability, potentially causing waiting waste, integration delays and rework.

The IDEAL framework, Plan-Do-Check-Act (PDCA) cycle and Recommendation Development Model (ReMo) are applied to address these gaps and establish actionable improvement recommendations.

## 2.2 Strategic SPI Plan: IDEAL Framework

The IDEAL framework provides a structured approach to initiating, implementing and sustaining software process improvements.

| Phase | Proposed Activities | Expected Outcomes |
|---|---|---|
| **Initiating** | Define improvement objectives, obtain stakeholder commitment and assign responsibilities to the Product Owner and Tech Lead. | Clear improvement scope and management commitment. |
| **Diagnosing** | Analyse assessment findings, API dependencies, defect reports and sprint performance. | Validated process gaps, root causes and baseline measurements. |
| **Establishing** | Prioritise findings through ReMo and formulate candidate Improvement Packages (IPs). | Prioritised improvement plan with measurable success criteria. |
| **Acting** | Pilot automated API mocking, contract validation and Agile EVM monitoring. | Reduced dependency delays and improved project visibility. |
| **Learning** | Compare pilot results against baselines, conduct retrospectives and update the Electronic Process Guide (EPG). | Standardised practices and continuous process improvement. |

```mermaid
flowchart LR
    I[Initiating] --> D[Diagnosing]
    D --> E[Establishing]
    E --> A[Acting]
    A --> L[Learning]
    L -->|Continuous Improvement| I
```

The IDEAL framework ensures that improvement activities are driven by identified process weaknesses, measurable objectives and continuous feedback rather than isolated corrective actions.

## 2.3 PDCA Continuous Improvement Cycle

While IDEAL establishes the overall SPI strategy, PDCA supports iterative improvement at the operational and sprint levels.

| Phase | Application to GrabCampus |
|---|---|
| **Plan** | Define API contracts, sprint objectives, defect thresholds and baseline performance indicators. |
| **Do** | Implement API mocking, automated testing and Agile EVM monitoring. |
| **Check** | Evaluate dependency waiting time, integration defects, cost performance and schedule variance (SV). |
| **Act** | Implement corrective actions, refine sprint planning and standardise effective practices. |

For example, frontend developers can utilise mock API responses while backend developers implement the slot-locking service. QA subsequently verifies contract compatibility and actual concurrency behaviour. Identified defects and process inefficiencies are addressed in the next improvement cycle.

This iterative approach reduces waiting waste, promotes early defect detection and strengthens coordination between development and testing activities.

## 2.4 ReMo Correlation Analysis

The Recommendation Development Model (ReMo) transforms assessment findings into actionable improvement recommendations by identifying shared root causes, process relationships and cross-functional dependencies.

### 2.4.1 Assessment Findings

| ID | Finding | Functional Area | Parent Gap |
|---|---|---|---|
| F1 | Late availability of API contracts. | Design | Gap 2 |
| F2 | Frontend dependency on backend implementation. | Development | Gap 2 |
| F3 | Late detection of integration defects. | Testing | Gap 2 |
| F4 | Insufficient quantitative cost and schedule monitoring. | Project Planning | Gap 1 |
| F5 | Insufficient defect threshold monitoring. | Quality Assurance | Gap 1 |
| F6 | Limited measurement-based corrective actions. | Project Planning and QA | Gap 1 |

These findings represent diagnostic hypotheses derived from the two identified process gaps and require validation against relevant project evidence.

### 2.4.2 ReMo Correlation Matrix

A qualitative scoring scale is adopted to evaluate the strength of relationships between findings:

- **0:** No relationship
- **1:** Weak or indirect relationship
- **2:** Moderate relationship or shared dependency
- **3:** Strong relationship or direct dependency

| Finding | F1 | F2 | F3 | F4 | F5 | F6 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| F1 | — | 3 | 3 | 2 | 2 | 1 | 11 |
| F2 | 3 | — | 3 | 2 | 1 | 2 | 11 |
| F3 | 3 | 3 | — | 2 | 3 | 2 | **13** |
| F4 | 2 | 2 | 2 | — | 2 | 3 | 11 |
| F5 | 2 | 1 | 3 | 2 | — | 3 | 11 |
| F6 | 1 | 2 | 2 | 3 | 3 | — | 11 |

**Correlation Analysis:**

- **F1–F3 (Technical Coordination):** Strong relationships arise because incomplete API contracts directly affect frontend development and integration testing.
- **F4–F6 (Quantitative Governance):** These findings are interconnected through project performance monitoring, defect management and corrective decision-making.
- **F3–F5 (Cross-Functional Relationship):** Integration test results provide essential evidence for quality assurance and release decisions.
- **F3** achieves the highest correlation score (13/15), highlighting integration testing as a critical connection between technical coordination and quality governance.

The correlation scores represent qualitative engineering judgements rather than empirical statistical measurements from Grab Malaysia.

The analysis supports grouping the findings into two coordinated Improvement Packages instead of addressing each weakness independently.

## 2.5 Input-Output and Cross-Functional Dependency Analysis

Effective software process improvement requires coordination across functional areas, as the output of one process frequently becomes the input of another.

| Function | Required Inputs | Expected Outputs | Dependent Functions |
|---|---|---|---|
| **Design** | Business requirements and booking rules. | API contracts and system specifications. | Development and Testing |
| **Development** | API contracts and mock services. | Implemented features and Pull Requests. | Testing |
| **Testing** | API specifications, source code and acceptance criteria. | Test results and defect reports. | Quality Assurance |
| **Quality Assurance** | Test results, defect thresholds and Definition of Done (DoD). | Quality assessments and release recommendations. | Project Planning |
| **Project Planning** | Sprint backlog, effort records and quality reports. | Revised sprint plans, resource allocation and corrective actions. | Design, Development and Testing |

```mermaid
flowchart TD
    P[Project Planning] -->|Sprint requirements| D[Design]
    D -->|API contracts| DEV[Development]
    D -->|Specifications| T[Testing]
    DEV -->|Implemented features| T
    T -->|Test results| QA[Quality Assurance]
    QA -->|Quality feedback| P
    T -->|Defect feedback| D
```

For instance, delayed API contract preparation may prevent frontend development and test preparation from progressing efficiently. This increases waiting waste, rework effort and the risk of schedule deviations.

Therefore, technical coordination and quantitative project monitoring must be improved collectively to address both the causes and consequences of process inefficiencies.

## 2.6 Candidate Improvement Packages

Based on the ReMo correlation analysis, two candidate Improvement Packages are formulated.

| Component | IP1 | IP2 |
|---|---|---|
| **Package Name** | Automated API Contract Mocking & Dependency Sync | Agile EVM & Predictive Defect Threshold Dashboard |
| **Target Gap** | Gap 2 | Gap 1 |
| **Related Findings** | F1, F2, F3 | F4, F5, F6 |
| **Root Cause** | Insufficient contract-first coordination. | Insufficient integration of performance and quality measurements. |
| **Improvement Actions** | Define OpenAPI contracts, generate mock services and automate contract validation using GitHub Actions. | Monitor PV, EV, AC, SV and defect thresholds throughout each sprint. |
| **Responsible Roles** | Tech Lead, Backend Developer and QA Engineer. | Product Owner, Tech Lead and QA Engineer. |
| **Expected Benefits** | Reduced waiting waste, earlier defect detection and improved integration reliability. | Improved project predictability, cost visibility and quality governance. |
| **Proposed Success Criteria** | 30% reduction in dependency waiting time and 100% critical contract test pass rate before release. | 100% pilot sprint measurement coverage and documented corrective actions for threshold violations. |

IP1 addresses technical dependencies through contract-first development, while IP2 strengthens quantitative project governance through performance and quality monitoring.

Both packages are complementary because the waiting time, integration defects and rework effort associated with IP1 can be evaluated using the performance indicators established in IP2.

The proposed success criteria are preliminary targets that must be validated against baseline measurements during the Diagnosing phase.

## 2.7 Conclusion

The integration of IDEAL, PDCA and ReMo establishes a systematic and measurable approach to improving the GrabCampus checkout development process.

The two proposed Improvement Packages address shared root causes involving technical dependencies, integration risks and insufficient quantitative monitoring. Their combined implementation is expected to improve development efficiency, software quality and project predictability.

These packages will be further refined in Task 3 across ReMo's Organizational, Software Life Cycle, Assessment Model and Business Value views. Their effectiveness will subsequently be evaluated using the GQM framework and Agile EVM measurements established in Task 4.
