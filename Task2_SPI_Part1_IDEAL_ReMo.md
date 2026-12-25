
# Task 2: Software Process Improvement (Part 1)

## 2.1 Introduction

Software Process Improvement (SPI) aims to improve software quality, development efficiency and project predictability. For Grab Malaysia's GrabCampus checkout module, two main process gaps are addressed:

- **Gap 1:** Insufficient quantitative monitoring of project costs, schedules and defect thresholds.
- **Gap 2:** Frontend and QA activities depend on backend slot-lock API availability, resulting in potential waiting waste and integration delays.

The IDEAL framework, PDCA cycle and Recommendation Development Model (ReMo) are applied to develop suitable improvement recommendations.

## 2.2 Strategic SPI Plan: IDEAL Framework

The IDEAL framework provides a systematic approach to planning, implementing and sustaining software process improvements.

| Phase | Proposed Activities | Expected Outcomes |
|---|---|---|
| **Initiating** | Identify process improvement objectives, obtain stakeholder support and assign responsibilities to the Product Owner and Tech Lead. | Clear improvement scope and management commitment. |
| **Diagnosing** | Review assessment findings, API dependencies, defect reports and sprint performance. | Validated process gaps, root causes and baseline measurements. |
| **Establishing** | Prioritise findings using ReMo and develop candidate Improvement Packages (IPs). | Structured improvement plan with measurable objectives. |
| **Acting** | Implement automated API mocking, contract validation and Agile EVM monitoring during pilot sprints. | Reduced dependency delays and improved project monitoring. |
| **Learning** | Evaluate pilot results, conduct sprint retrospectives and update the Electronic Process Guide (EPG). | Continuous improvement and standardised practices. |

```mermaid
flowchart LR
    I[Initiating] --> D[Diagnosing]
    D --> E[Establishing]
    E --> A[Acting]
    A --> L[Learning]
    L --> I
```

## 2.3 PDCA Continuous Improvement Cycle

The PDCA cycle complements IDEAL by supporting continuous improvement during sprint execution.

| Phase | Application to GrabCampus |
|---|---|
| **Plan** | Define API contracts, sprint objectives, defect thresholds and performance indicators. |
| **Do** | Implement API mocking, automated testing and Agile EVM monitoring. |
| **Check** | Evaluate dependency waiting time, defect levels and schedule variance (SV). |
| **Act** | Resolve identified weaknesses, revise sprint planning and standardise successful practices. |

For example, frontend developers can use mock API responses while backend developers implement the slot-locking service. During the Check phase, QA evaluates contract compatibility and actual concurrency behaviour. Any identified defects are addressed in the subsequent improvement cycle.

## 2.4 ReMo Correlation Analysis

The Recommendation Development Model (ReMo) identifies relationships between assessment findings and groups related weaknesses into coordinated Improvement Packages.

### 2.4.1 Assessment Findings

| ID | Finding | Functional Area |
|---|---|---|
| F1 | Late availability of API contracts. | Design |
| F2 | Frontend dependency on backend implementation. | Development |
| F3 | Late detection of integration defects. | Testing |
| F4 | Insufficient quantitative cost and schedule monitoring. | Project Planning |
| F5 | Insufficient defect threshold monitoring. | Quality Assurance |
| F6 | Limited measurement-based corrective actions. | Project Planning and QA |

F1–F3 are derived from Gap 2, while F4–F6 are derived from Gap 1. These findings represent proposed diagnostic hypotheses requiring validation.

### 2.4.2 ReMo Correlation Matrix

The following qualitative scoring scale is adopted:

- 0 = No relationship
- 1 = Weak relationship
- 2 = Moderate relationship
- 3 = Strong relationship

| Finding | F1 | F2 | F3 | F4 | F5 | F6 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| F1 | — | 3 | 3 | 2 | 2 | 1 | 11 |
| F2 | 3 | — | 3 | 2 | 1 | 2 | 11 |
| F3 | 3 | 3 | — | 2 | 3 | 2 | 13 |
| F4 | 2 | 2 | 2 | — | 2 | 3 | 11 |
| F5 | 2 | 1 | 3 | 2 | — | 3 | 11 |
| F6 | 1 | 2 | 2 | 3 | 3 | — | 11 |

**Analysis:**

- **F1–F3:** Strongly related because incomplete API contracts delay frontend development and integration testing.
- **F4–F6:** Related through quantitative project monitoring, defect management and corrective decision-making.
- **F3–F5:** Strongly related because testing results directly support quality assurance decisions.
- **F3** records the highest correlation score (13/15), indicating that integration testing connects technical dependencies with quality management.

The scores represent proposed qualitative engineering judgements, not actual statistical measurements from Grab.

## 2.5 Input-Output and Cross-Functional Dependency Analysis

| Function | Required Inputs | Expected Outputs | Dependent Function |
|---|---|---|---|
| Design | Business requirements and booking rules. | API contracts and system specifications. | Development and Testing |
| Development | API contracts and mock services. | Implemented features and Pull Requests. | Testing |
| Testing | API specifications, source code and acceptance criteria. | Test results and defect reports. | Quality Assurance |
| Quality Assurance | Test results, defect thresholds and Definition of Done. | Quality assessment and release recommendations. | Project Planning |
| Project Planning | Sprint backlog, effort records and quality reports. | Revised sprint plans, resource allocation and corrective actions. | Design, Development and Testing |

```mermaid
flowchart TD
    P[Project Planning] --> D[Design]
    D --> DEV[Development]
    D --> T[Testing]
    DEV --> T
    T --> QA[Quality Assurance]
    QA -->|Quality feedback| P
    T -->|Defect feedback| D
```

A delay in API contract preparation affects development and testing, potentially increasing rework costs and causing schedule deviations. Therefore, technical coordination and quantitative project monitoring must be improved together.

## 2.6 Candidate Improvement Packages

Based on the ReMo correlation analysis, two candidate Improvement Packages are proposed.

| Component | IP1 | IP2 |
|---|---|---|
| **Package Name** | Automated API Contract Mocking & Dependency Sync | Agile EVM & Predictive Defect Threshold Dashboard |
| **Target Gap** | Gap 2 | Gap 1 |
| **Related Findings** | F1, F2, F3 | F4, F5, F6 |
| **Improvement Actions** | Define OpenAPI contracts, generate mock services and automate contract validation using GitHub Actions. | Monitor PV, EV, AC, SV and defect thresholds throughout each sprint. |
| **Responsible Roles** | Tech Lead, Backend Developer and QA Engineer. | Product Owner, Tech Lead and QA Engineer. |
| **Expected Benefits** | Reduced waiting waste, earlier defect detection and improved integration. | Improved project predictability, cost visibility and quality management. |
| **Proposed Success Criteria** | 30% reduction in dependency waiting time and 100% critical contract test pass rate before release. | 100% pilot sprint measurement coverage and documented corrective actions for threshold violations. |

IP1 addresses technical coordination, while IP2 strengthens quantitative project governance. Both packages complement each other because technical improvements can be evaluated using the performance indicators established in IP2.

The proposed targets must be validated against actual baseline measurements.

## 2.7 Conclusion

The integration of IDEAL, PDCA and ReMo provides a systematic approach to improving the GrabCampus checkout development process. The two proposed Improvement Packages address cross-functional dependencies, integration risks and quantitative monitoring weaknesses.

These packages will be further refined in Task 3 across ReMo's Organizational, Software Life Cycle, Assessment Model and Business Value views, while their effectiveness will be evaluated using the GQM and Agile EVM measurements established in Task 4.

