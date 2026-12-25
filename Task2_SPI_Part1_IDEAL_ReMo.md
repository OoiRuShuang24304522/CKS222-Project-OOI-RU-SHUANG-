
# Task 2: Software Process Improvement — Part 1 (IDEAL, PDCA & ReMo)

---

## 2.1 Introduction and Strategic SPI Objectives

Building upon the Software Process Assessment conducted in Task 1, this section establishes a strategic Software Process Improvement (SPI) plan for Grab Malaysia, focusing on the GrabCampus checkout module within the project's hybrid Agile/V-Model development environment.

The improvement initiative focuses on three mission-critical workflows:

- On-Demand Booking Engine.
- Temporary Concurrency Slot Locking (`Available → Locked → Booked`).
- GrabPay Wallet Settlement Services.

Although Grab's publicly documented engineering practices provide evidence of sophisticated software development capabilities, process maturity may vary across individual teams and workflows. Therefore, this improvement plan focuses specifically on the project-level processes rather than assuming that all Grab engineering teams operate at an identical maturity level.

Based on the project gaps identified in the group's assessment and the improvement direction established in Task 3, two primary improvement opportunities are prioritised:

| Gap ID | Identified Process Gap | Associated Process Area | Potential Business Impact |
|---|---|---|---|
| Gap 1 | Insufficient quantitative monitoring of project costs, schedule performance and defect thresholds. | Quantitative Project Management (QPM) and Measurement and Analysis (MA). | Delayed identification of project overruns, unreliable sprint forecasts and increased quality risks. |
| Gap 2 | Frontend and QA activities depend on the availability of backend slot-lock API contracts. | Requirements Development and Management (RDM), Process Management and Verification. | Waiting waste, integration delays, repeated testing and potential booking inconsistencies. |

These gaps represent project-level improvement hypotheses that should be validated through sprint records, engineering work products and process measurements.

### 2.1.1 Strategic Improvement Objectives

| Objective ID | Strategic Objective | Proposed Success Indicator |
|---|---|---|
| SO1 | Reduce cross-functional waiting waste. | Reduce API dependency waiting time by at least 30% from the established baseline. |
| SO2 | Strengthen requirements-to-implementation traceability. | Achieve 100% traceability for critical booking and payment requirements. |
| SO3 | Improve quantitative project monitoring. | Record PV, EV, AC and SV for every pilot sprint. |
| SO4 | Improve software quality and transaction reliability. | Maintain defect levels within the threshold established in Task 4. |
| SO5 | Institutionalise continuous process improvement. | Review and document improvement outcomes during every pilot sprint retrospective. |

The proposed targets are preliminary improvement criteria rather than verified historical performance figures from Grab Malaysia. Actual baselines must be established during the Diagnosing phase.

---

## 2.2 Strategic SPI Plan Using the IDEAL Framework

The IDEAL framework provides a structured approach to initiating, planning, implementing and sustaining organisational process improvements.

IDEAL consists of five interconnected phases:

1. Initiating
2. Diagnosing
3. Establishing
4. Acting
5. Learning

### 2.2.1 IDEAL Process Flow

```mermaid
flowchart TD
    I["Initiating<br/>Establish business context and sponsorship"]
    D["Diagnosing<br/>Assess current processes and identify gaps"]
    E["Establishing<br/>Prioritise findings and develop improvement packages"]
    A["Acting<br/>Implement and evaluate pilot improvements"]
    L["Learning<br/>Analyse outcomes and institutionalise improvements"]

    I --> D
    D --> E
    E --> A
    A --> L
    L -->|"Continuous improvement"| I
```

### 2.2.2 Application of IDEAL to Grab Malaysia

| IDEAL Phase | Proposed Activities | Responsible Roles | Expected Deliverables |
|---|---|---|---|
| Initiating | Define the improvement scope, establish business objectives, obtain stakeholder commitment and identify affected workflows. | Product Owner / Tech Lead | SPI charter, stakeholder register and improvement objectives. |
| Diagnosing | Review API specifications, sprint records, defect reports, CI/CD results and existing assessment findings. Identify process dependencies and establish quantitative baselines. | Tech Lead, Backend Developer and QA Engineer | Validated gap register, baseline measurements and ReMo correlation inputs. |
| Establishing | Prioritise process gaps, identify shared root causes, develop candidate Improvement Packages and define measurable acceptance criteria. | Product Owner, Tech Lead and QA Engineer | Prioritised improvement backlog, IP1, IP2 and pilot acceptance criteria. |
| Acting | Implement contract-first development, automated API mocking, CI/CD contract validation and Agile EVM monitoring during pilot sprints. | Backend Developer, Frontend Developer, QA Engineer and DevSecOps | API contracts, mock services, automated validation results and EVM dashboard. |
| Learning | Compare pilot results against baseline measurements, conduct retrospectives, document lessons learned and recommend process adjustments. | Product Owner, Tech Lead and Senior Peer Reviewer | Improvement evaluation report, lessons learned and updated Electronic Process Guide (EPG). |

### 2.2.3 Phase 1 — Initiating

The Initiating phase establishes the organisational foundation for the SPI initiative.

The primary motivation is to improve coordination between development, testing, quality assurance and project planning while protecting the reliability of booking and payment transactions.

#### Key Activities

- Define the GrabCampus checkout module as the initial improvement scope.
- Identify stakeholders involved in booking, slot locking and payment settlement.
- Establish management sponsorship through the Product Owner and Tech Lead.
- Communicate the expected benefits of reducing waiting waste and improving project predictability.
- Assign responsibilities for improvement implementation and evaluation.
- Establish an initial improvement charter.

#### Expected Outcome

A shared understanding of the improvement objectives, responsibilities, business priorities and expected outcomes is established before implementation begins.

This reduces the likelihood of introducing process changes without adequate stakeholder support.

### 2.2.4 Phase 2 — Diagnosing

The Diagnosing phase evaluates the current process against the desired future process.

The assessment findings from Task 1 are treated as inputs for further investigation rather than automatically assuming that every identified weakness has been conclusively verified.

| Assessment Input | Diagnostic Activity | Expected Finding |
|---|---|---|
| Sprint backlog and completion records | Examine planned versus completed work. | Identify weaknesses in schedule predictability. |
| Project cost and effort records | Compare planned effort against actual effort. | Identify insufficient quantitative cost monitoring. |
| API specifications and version history | Examine API availability and contract changes. | Identify frontend and backend dependency issues. |
| Defect reports and test results | Trace defects to requirements, design and implementation. | Identify recurring integration and concurrency risks. |
| Pull Requests and CI/CD records | Examine existing validation and approval mechanisms. | Identify opportunities for automated process controls. |

#### Current-State and Desired-State Analysis

| Process Dimension | Current-State Hypothesis | Desired Future State |
|---|---|---|
| API coordination | Frontend and QA may wait for backend API implementation. | Approved API contracts and mock services are available before parallel implementation begins. |
| Project monitoring | Progress may be tracked without integrated cost and schedule indicators. | Agile EVM indicators are updated consistently throughout each sprint. |
| Testing | Some integration defects may only become visible after backend integration. | Contract validation and concurrency testing are performed earlier. |
| Quality assurance | Defect information may not be consistently linked to project decisions. | Defect thresholds and quality indicators support release decisions. |

#### Expected Outcome

A validated set of process findings, root-cause hypotheses and baseline measurements is produced for the Establishing phase.

### 2.2.5 Phase 3 — Establishing

The Establishing phase translates assessment findings into actionable improvement priorities.

Rather than treating every process weakness as an independent issue, the ReMo framework is applied to identify relationships between findings and develop coordinated Improvement Packages.

Two candidate Improvement Packages are established:

| Package ID | Improvement Package | Primary Gap Addressed |
|---|---|---|
| IP1 | Automated API Contract Mocking & Dependency Sync | Gap 2 |
| IP2 | Agile EVM & Predictive Defect Threshold Dashboard | Gap 1 |

#### Prioritisation Principles

Improvement activities are prioritised according to:

- Potential impact on booking and payment reliability.
- Severity of cross-functional dependencies.
- Expected reduction in waiting and rework.
- Feasibility within the existing development environment.
- Availability of measurable improvement indicators.
- Alignment with the project's CMMI-based assessment.

#### Expected Outcome

A prioritised SPI action plan containing defined improvement packages, responsible roles, implementation requirements and measurable acceptance criteria.

### 2.2.6 Phase 4 — Acting

The Acting phase converts the improvement recommendations into operational practices through controlled pilot implementation.

#### IP1 Implementation Activities

- Establish an OpenAPI/Swagger specification for the slot-lock API.
- Define API request and response structures before implementation.
- Document valid and invalid slot-state transitions.
- Generate mock API responses for frontend development and early testing.
- Integrate automated contract validation into GitHub Actions.
- Require contract-related changes to undergo Pull Request review.
- Execute concurrency and integration tests for critical booking scenarios.

#### IP2 Implementation Activities

- Establish sprint-level Planned Value (PV).
- Record Earned Value (EV) for accepted work.
- Record Actual Cost (AC) using a consistent cost or effort unit.
- Calculate Schedule Variance (SV).
- Monitor defects against the threshold established in Task 4.
- Present project and quality indicators during Sprint Reviews.
- Escalate significant deviations to the Product Owner and Tech Lead.

#### Expected Outcome

Both improvement packages are piloted during the planned implementation period, producing measurable evidence of their effectiveness.

### 2.2.7 Phase 5 — Learning

The Learning phase evaluates whether the implemented improvements achieve their intended objectives.

| Evaluation Area | Evaluation Method |
|---|---|
| Dependency waiting time | Compare baseline and pilot waiting durations. |
| Requirements traceability | Review links between WP1 requirements and WP2 implementation. |
| Project predictability | Compare planned and earned value across pilot sprints. |
| Software quality | Compare defect measurements against the approved threshold. |
| Process adoption | Review stakeholder feedback and compliance with the revised workflow. |

If the pilot improvements achieve the agreed acceptance criteria, the updated practices should be incorporated into the Notion SPEM 2.0 Electronic Process Guide (EPG).

If the criteria are not achieved, the team should investigate the underlying causes, revise the improvement approach and conduct another improvement cycle.

This ensures that SPI becomes a continuous organisational learning activity rather than a one-time corrective exercise.

---

## 2.3 Integration of the PDCA Continuous Improvement Cycle

The Plan-Do-Check-Act (PDCA) cycle complements the IDEAL framework by providing an iterative mechanism for evaluating and refining improvements during sprint execution.

While IDEAL provides the overall strategic improvement structure, PDCA supports continuous operational improvement within individual pilot sprints.

### 2.3.1 Application of PDCA

| PDCA Phase | Application to IP1 | Application to IP2 |
|---|---|---|
| Plan | Identify API dependencies, define contract specifications and establish waiting-time baselines. | Define sprint objectives, planned value, cost measurement rules and defect thresholds. |
| Do | Implement API mocking, contract-first development and automated contract validation. | Collect PV, EV, AC and defect measurements during sprint execution. |
| Check | Evaluate waiting time, contract validation results and integration defects. | Calculate SV, compare actual performance against planned performance and evaluate defect levels. |
| Act | Refine API specifications, mocking practices and validation rules. | Revise estimation practices, resource allocation and corrective quality actions. |

### 2.3.2 Relationship Between IDEAL and PDCA

| IDEAL Phase | Corresponding PDCA Activity | Purpose |
|---|---|---|
| Initiating | Plan | Establish improvement objectives and stakeholder commitment. |
| Diagnosing | Plan | Identify process weaknesses and establish baselines. |
| Establishing | Plan | Select and prioritise improvement actions. |
| Acting | Do and Check | Implement pilot improvements and monitor results. |
| Learning | Check and Act | Evaluate outcomes, standardise successful practices and revise ineffective practices. |

```mermaid
flowchart LR
    P["PLAN<br/>Define improvements and baselines"]
    D["DO<br/>Execute pilot sprint"]
    C["CHECK<br/>Evaluate metrics and defects"]
    A["ACT<br/>Refine and standardise"]

    P --> D
    D --> C
    C --> A
    A --> P
```

### 2.3.3 Practical Application: Slot-Lock API

Consider a hypothetical sprint in which the frontend developer requires the backend slot-lock API to complete the booking interface.

Under the proposed PDCA approach:

- **Plan:** Agree on the API contract and expected slot-state transitions before implementation.
- **Do:** Generate mock responses so frontend development and QA preparation can proceed concurrently.
- **Check:** Measure dependency waiting time and execute automated contract tests.
- **Act:** Correct contract mismatches and incorporate successful validation rules into the standard development workflow.

This approach reduces the risk of late integration problems and supports continuous coordination between development and testing activities.

---

## 2.4 ReMo — Recommendation Development Model

The Recommendation Development Model (ReMo) transforms software process assessment findings into coordinated and actionable improvement recommendations.

Its purpose is to identify relationships between findings, examine their inputs and outputs, recognise cross-functional dependencies and consolidate related findings into candidate Improvement Packages.

Without correlation analysis, individual process weaknesses may be addressed independently even when they originate from shared process dependencies.

For the GrabCampus checkout module, ReMo is applied through the following analytical sequence:

1. Identify assessment findings.
2. Analyse finding inputs and outputs.
3. Identify relationships and dependencies between findings.
4. Correlate related findings.
5. Form candidate Improvement Packages.
6. Transfer the packages to Task 3 for refinement across ReMo's four analytical views.

### 2.4.1 ReMo Analytical Process

```mermaid
flowchart TD
    A["Task 1: Process Assessment"]
    B["Identify assessment findings"]
    C["Analyse inputs and outputs"]
    D["Identify cross-functional dependencies"]
    E["Construct correlation matrix"]
    F["Group related findings"]
    G["IP1: Automated API Contract Mocking & Dependency Sync"]
    H["IP2: Agile EVM & Predictive Defect Threshold Dashboard"]
    I["Task 3: Four Analytical Views and Implementation Roadmap"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    G --> I
    H --> I
```

---

## 2.5 Identification and Decomposition of Assessment Findings

To support detailed correlation analysis, the two primary assessment gaps are decomposed into six analytical findings.

The findings below represent derived process risks and improvement hypotheses associated with Gap 1 and Gap 2. They should be validated against the relevant project work products during the Diagnosing phase.

| Finding ID | Parent Gap | Functional Area | Finding / Process Risk | Potential Root Cause | Potential Consequence |
|---|---|---|---|---|---|
| F1 | Gap 2 | Design | API contracts may not be available sufficiently early for dependent activities. | Insufficient contract-first coordination. | Frontend and testing activities may be delayed. |
| F2 | Gap 2 | Development | Frontend implementation depends on backend API readiness. | Lack of synchronised API mocking and dependency management. | Waiting waste and reduced sprint efficiency. |
| F3 | Gap 2 | Testing | Integration and concurrency defects may be detected late. | Limited early contract-based testing. | Increased rework and potential booking inconsistencies. |
| F4 | Gap 1 | Project Planning | Planned and completed work may not be quantitatively integrated with project costs. | Insufficient Agile EVM monitoring. | Schedule and cost deviations may remain undetected. |
| F5 | Gap 1 | Quality Assurance | Defect measurements may not be consistently connected to release decisions. | Insufficient integration of defect thresholds with project monitoring. | Increased risk of releasing software with unresolved quality issues. |
| F6 | Gap 1 | Project Planning and QA | Process measurements may not be consistently incorporated into corrective decisions. | Fragmented measurement and feedback mechanisms. | Recurring process weaknesses and reduced project predictability. |

### 2.5.1 Root-Cause Analysis

The findings are grouped into two primary root-cause categories.

| Root Cause | Associated Findings | Explanation |
|---|---|---|
| RC1: Insufficient contract-first coordination | F1, F2 and F3 | When API specifications are unavailable or unstable, dependent development and testing activities cannot proceed efficiently. |
| RC2: Insufficient integrated quantitative monitoring | F4, F5 and F6 | When project performance and software quality measurements are disconnected, management may be unable to identify deviations and initiate corrective actions early. |

The two root causes are interconnected because unresolved API dependencies may reduce completed work, increase rework costs and contribute to defect-related schedule deviations.

---

## 2.6 ReMo Finding Input and Output Analysis

Input-output analysis identifies how the work products generated by one functional area become the required inputs of another functional area.

This is particularly important in a hybrid Agile/V-Model environment, where development activities must remain aligned with corresponding verification and validation activities.

| Finding | Required Inputs | Expected Outputs | Output Consumers | Dependency Risk |
|---|---|---|---|---|
| F1: API contract availability | WP1 Given-When-Then requirements, business rules and architecture specifications. | Approved OpenAPI contract and slot-state transition specification. | Backend Developer, Frontend Developer and QA Engineer. | Missing or unstable specifications delay implementation and test preparation. |
| F2: Frontend dependency | Approved API contract, mock responses and interface requirements. | Frontend booking interface and WP2 implementation Pull Requests. | QA Engineer and Senior Peer Reviewer. | Frontend development becomes blocked by backend readiness. |
| F3: Late integration testing | API contract, mock service, implementation code and acceptance criteria. | Contract test results, integration test results and defect reports. | Backend Developer, Frontend Developer and QA Engineer. | Late defect detection increases rework. |
| F4: Quantitative project monitoring | Sprint backlog, planned effort, accepted work and actual cost records. | PV, EV, AC and SV indicators. | Product Owner and Tech Lead. | Project deviations may not be identified promptly. |
| F5: Defect threshold governance | Test results, defect reports, WP3 Definition of Done and defect threshold. | Quality assessment and release recommendation. | Product Owner, Senior Peer Reviewer and DevSecOps. | Software may proceed without sufficient quality evidence. |
| F6: Corrective decision-making | EVM indicators, defect measurements and retrospective feedback. | Corrective actions, revised sprint plans and updated process guidance. | Project team and process owners. | Process weaknesses may recur across subsequent sprints. |

### 2.6.1 Critical Input-Output Dependency

The most important technical dependency is the availability of an approved API contract.

The API contract serves as a shared work product connecting:

- Design specifications.
- Backend implementation.
- Frontend implementation.
- Test case development.
- Quality assurance verification.

If this work product is incomplete, multiple downstream activities may be affected simultaneously.

Consequently, improving API contract availability provides broader process benefits than addressing individual frontend or testing delays independently.

---

## 2.7 ReMo Cross-Functional Dependency Analysis

The following analysis examines dependencies across the four functional areas required by the project brief: Design, Testing, Quality Assurance and Project Planning.

| Source Function | Dependent Function | Required Work Product | Dependency Type | Impact if Unresolved |
|---|---|---|---|---|
| Design | Testing | API contract and valid slot-state transitions. | Technical and information dependency. | Test cases cannot accurately represent expected system behaviour. |
| Design | Quality Assurance | Requirements traceability and acceptance criteria. | Quality dependency. | QA cannot verify whether implementation satisfies the intended requirements. |
| Design | Project Planning | Architecture constraints and estimated implementation effort. | Planning dependency. | Sprint commitments may underestimate technical complexity. |
| Testing | Design | Integration defects and contract mismatch reports. | Feedback dependency. | Design weaknesses may remain unresolved. |
| Testing | Quality Assurance | Test execution results and defect records. | Verification dependency. | Release readiness cannot be evaluated reliably. |
| Testing | Project Planning | Remaining testing effort and unresolved defects. | Schedule dependency. | Sprint forecasts may exclude necessary rework. |
| Quality Assurance | Design | Quality findings and approved corrective actions. | Feedback dependency. | Recurring design-related quality problems may persist. |
| Quality Assurance | Testing | Definition of Done and quality acceptance criteria. | Governance dependency. | Testing may not satisfy release requirements. |
| Quality Assurance | Project Planning | Defect thresholds and release readiness assessment. | Decision dependency. | Project planning may prioritise delivery speed over quality. |
| Project Planning | Design | Prioritised backlog and allocated resources. | Resource dependency. | Critical design activities may receive insufficient resources. |
| Project Planning | Testing | Sprint schedule and testing capacity. | Resource and schedule dependency. | Testing may be compressed or postponed. |
| Project Planning | Quality Assurance | Release milestones and project performance indicators. | Governance dependency. | Quality reviews may occur too late in the development cycle. |

### 2.7.1 Cross-Functional Dependency Diagram

```mermaid
flowchart TD
    PP["Project Planning<br/>Sprint backlog and resources"]
    D["Design<br/>WP1 requirements and API contracts"]
    BE["Backend Development"]
    FE["Frontend Development"]
    M["Mock API Service"]
    T["Testing<br/>Contract and concurrency tests"]
    QA["Quality Assurance<br/>WP3 DoD and defect threshold"]
    R["Release Decision"]
    EVM["Agile EVM Dashboard"]

    PP --> D
    D --> BE
    D --> M
    M --> FE
    M --> T
    BE --> T
    FE --> T
    T --> QA
    QA --> R

    PP --> EVM
    T --> EVM
    QA --> EVM
    EVM -->|"Corrective planning"| PP
    T -->|"Defect feedback"| D
```

### 2.7.2 Interpretation

The dependency analysis demonstrates that process improvement cannot be restricted to a single development role.

For example, a delayed API contract may cause frontend waiting, delayed testing, incomplete sprint deliverables and additional rework costs.

Similarly, insufficient project monitoring may prevent management from recognising that these technical dependencies are negatively affecting schedule performance.

Therefore, technical coordination and quantitative project governance must be improved together.

---

## 2.8 ReMo Correlation Analysis

### 2.8.1 Correlation Assessment Method

A qualitative correlation matrix is constructed to identify the strength of relationships between the six analytical findings.

The following scoring scale is adopted for this project:

| Score | Correlation Strength | Interpretation |
|---|---|---|
| 0 | None | No meaningful process relationship identified. |
| 1 | Weak | Indirect or limited relationship. |
| 2 | Moderate | Shared dependency or meaningful process interaction. |
| 3 | Strong | Direct dependency, shared root cause or substantial process interaction. |

The scores represent qualitative engineering judgement rather than statistically calculated correlation coefficients.

The matrix is symmetric because it measures the strength of association between findings. Directional dependencies are separately documented in the input-output and cross-functional dependency analyses.

### 2.8.2 ReMo Correlation Matrix

| Finding | F1 | F2 | F3 | F4 | F5 | F6 | Total Correlation Score |
|---|---:|---:|---:|---:|---:|---:|---:|
| F1: API contract availability | — | 3 | 3 | 2 | 2 | 1 | 11 |
| F2: Frontend dependency | 3 | — | 3 | 2 | 1 | 2 | 11 |
| F3: Late integration testing | 3 | 3 | — | 2 | 3 | 2 | 13 |
| F4: Quantitative project monitoring | 2 | 2 | 2 | — | 2 | 3 | 11 |
| F5: Defect threshold governance | 2 | 1 | 3 | 2 | — | 3 | 11 |
| F6: Corrective decision-making | 1 | 2 | 2 | 3 | 3 | — | 11 |

The total correlation score is calculated as:

Total Correlation Score = Sum of correlation scores with all other findings.

The maximum possible score for each finding is:

5 × 3 = 15.

### 2.8.3 Justification of Correlation Scores

| Finding Pair | Score | Justification |
|---|---:|---|
| F1–F2 | 3 | Frontend development directly depends on an available and stable API contract. |
| F1–F3 | 3 | Contract-based test cases require defined API behaviour. |
| F1–F4 | 2 | Delayed specifications can affect sprint completion and schedule performance. |
| F1–F5 | 2 | API specifications provide evidence for quality verification. |
| F1–F6 | 1 | API issues indirectly influence corrective management decisions. |
| F2–F3 | 3 | Frontend and backend integration readiness directly affects integration testing. |
| F2–F4 | 2 | Frontend waiting can reduce earned value and increase actual effort. |
| F2–F5 | 1 | Frontend dependency indirectly influences quality governance. |
| F2–F6 | 2 | Repeated frontend delays may require corrective sprint planning. |
| F3–F4 | 2 | Integration defects create rework that affects project performance. |
| F3–F5 | 3 | Test results and defect reports directly support quality decisions. |
| F3–F6 | 2 | Recurring integration defects require corrective process actions. |
| F4–F5 | 2 | Project performance and quality measurements jointly influence release decisions. |
| F4–F6 | 3 | EVM indicators provide direct inputs for corrective project planning. |
| F5–F6 | 3 | Defect threshold violations directly trigger corrective quality actions. |

### 2.8.4 Correlation Results and Interpretation

Finding F3 achieves the highest correlation score of 13 out of 15, indicating that integration testing represents an important connection between technical dependencies and quality governance.

However, correlation strength alone does not determine implementation priority. Root-cause severity, business impact and implementation feasibility must also be considered.

Two primary clusters are identified:

| Cluster | Associated Findings | Internal Correlation Score | Maximum Possible Score | Correlation Density |
|---|---|---:|---:|---:|
| Cluster A: Technical Coordination | F1, F2 and F3 | 9 | 9 | 100.00% |
| Cluster B: Quantitative Governance | F4, F5 and F6 | 8 | 9 | 88.89% |

Correlation density is calculated as:

Correlation Density = (Actual Internal Correlation Score / Maximum Possible Internal Score) × 100%

For Cluster A:

(3 + 3 + 3) / 9 × 100% = 100.00%

For Cluster B:

(2 + 3 + 3) / 9 × 100% = 88.89%

The high internal correlation densities support the grouping of related findings into two candidate Improvement Packages.

The correlation densities are descriptive results derived from the proposed scoring matrix and should not be interpreted as empirical statistical evidence.

### 2.8.5 ReMo Correlation Network

```mermaid
graph LR
    subgraph A["Cluster A: Technical Coordination"]
        F1["F1: API Contracts"]
        F2["F2: Frontend Dependency"]
        F3["F3: Integration Testing"]

        F1 ---|"3"| F2
        F1 ---|"3"| F3
        F2 ---|"3"| F3
    end

    subgraph B["Cluster B: Quantitative Governance"]
        F4["F4: Project Monitoring"]
        F5["F5: Defect Threshold"]
        F6["F6: Corrective Decisions"]

        F4 ---|"2"| F5
        F4 ---|"3"| F6
        F5 ---|"3"| F6
    end

    F3 ---|"3"| F5
    F2 ---|"2"| F4
    F3 ---|"2"| F4
```

The diagram highlights the internal relationships within both clusters and selected cross-cluster dependencies.

In particular, the strong relationship between F3 and F5 demonstrates that integration testing provides essential evidence for defect threshold governance.

---

## 2.9 Development of Candidate Improvement Packages

Based on the ReMo correlation analysis, related findings are consolidated into two coordinated Improvement Packages.

### 2.9.1 IP1 — Automated API Contract Mocking & Dependency Sync

| Component | Description |
|---|---|
| Primary Gap | Gap 2: Frontend and QA dependency on backend slot-lock API contracts. |
| Associated Findings | F1, F2 and F3. |
| Root Cause | Insufficient contract-first coordination and synchronisation between development and testing activities. |
| Primary Objective | Reduce dependency waiting waste and improve early integration verification. |
| Proposed Tools | OpenAPI/Swagger, mock API services and GitHub Actions. |
| Process Owner | Tech Lead and Backend Microservice Developer. |
| Process Consumers | Frontend Developer and QA Engineer. |
| Expected Deliverables | Approved API contract, mock API service, automated contract checks and traceable test results. |

#### Proposed Improvement Actions

1. Define the API contract before parallel development begins.
2. Specify valid and invalid slot-state transitions.
3. Generate mock API responses for frontend and QA activities.
4. Integrate contract validation into the CI/CD pipeline.
5. Maintain traceability between WP1 requirements and WP2 Pull Requests.
6. Perform early concurrency and integration testing.
7. Record dependency waiting time during pilot sprints.

#### Practical Booking Scenario

Consider a situation in which two users attempt to reserve the same available slot concurrently.

The expected behaviour should be specified in the API contract before implementation:

- Only one request should successfully obtain the slot lock.
- The competing request should receive an appropriate conflict or unavailability response.
- An expired or cancelled lock should be released according to the specified business rules.
- A successful booking should not create duplicate reservations.

By defining these behaviours in advance, frontend development and test preparation can proceed using mock responses.

However, mock testing alone cannot prove concurrency correctness. Actual backend concurrency and integration tests must also be performed before release.

#### Proposed Acceptance Criteria

| Indicator | Proposed Target |
|---|---|
| API dependency waiting time | At least 30% reduction from baseline. |
| Critical API contract availability | 100% before dependent implementation begins. |
| Critical contract test pass rate | 100% before release. |
| Requirements traceability | 100% for critical booking requirements. |
| Unresolved critical double-booking defects | Zero before release. |

#### Expected Benefits

- Reduced Lean waiting waste.
- Improved parallel development.
- Earlier detection of API inconsistencies.
- Reduced integration rework.
- Improved reliability of slot-locking and booking operations.

### 2.9.2 IP2 — Agile EVM & Predictive Defect Threshold Dashboard

| Component | Description |
|---|---|
| Primary Gap | Gap 1: Insufficient quantitative cost and schedule monitoring. |
| Associated Findings | F4, F5 and F6. |
| Root Cause | Insufficient integration of project performance, defect measurements and corrective decision-making. |
| Primary Objective | Improve project predictability and quality-based management decisions. |
| Proposed Tools | GitHub/Jira data, Agile EVM tracking sheet and quality dashboard. |
| Process Owner | Product Owner / Tech Lead. |
| Process Contributors | QA Engineer and Acceptance Engineer. |
| Expected Deliverables | Sprint performance dashboard, defect threshold indicators and corrective action records. |

#### Proposed Improvement Actions

1. Define the planned value of sprint deliverables.
2. Record earned value only for accepted work.
3. Record actual costs or effort using consistent units.
4. Calculate schedule variance throughout the sprint.
5. Monitor defects against the threshold established in Task 4.
6. Review project and quality indicators during Sprint Reviews.
7. Initiate corrective actions when performance deviations are identified.
8. Record lessons learned during Sprint Retrospectives.

#### Agile EVM Indicators

| Metric | Definition | Management Interpretation |
|---|---|---|
| Planned Value (PV) | Budgeted value of work scheduled for completion. | Indicates the expected progress at a given checkpoint. |
| Earned Value (EV) | Budgeted value of completed and accepted work. | Indicates the value of actual completed work. |
| Actual Cost (AC) | Actual cost incurred for the completed work. | Indicates the resources consumed during implementation. |
| Schedule Variance (SV) | SV = EV − PV. | Negative values indicate less work has been completed than planned. |
| Cost Variance (CV) | CV = EV − AC. | Negative values indicate unfavourable cost performance. |

PV, EV and AC must use a consistent measurement basis. If effort hours are used instead of monetary values, all three indicators must be expressed using compatible effort-based units.

#### Illustrative Management Scenario

Assume that a pilot sprint has the following illustrative values:

| Indicator | Illustrative Value |
|---|---:|
| PV | 100 effort-value units |
| EV | 80 effort-value units |
| AC | 95 effort-value units |

Schedule Variance:

SV = EV − PV

SV = 80 − 100 = −20 units

Cost Variance:

CV = EV − AC

CV = 80 − 95 = −15 units

The negative schedule variance indicates that less work has been completed than planned.

The negative cost variance indicates that the actual effort consumed exceeds the budgeted effort value of completed work.

The Product Owner and Tech Lead should investigate the causes of the deviations, including API dependency delays, integration defects and additional rework.

These figures are illustrative only and do not replace the actual Agile EVM calculations or matric-numbered algorithm required in Task 4.

#### Defect Threshold Governance

The dashboard should integrate the defect threshold calculated in Task 4 as an early-warning and corrective-action mechanism.

If the measured defect level exceeds the approved threshold:

- Investigate the affected requirements and implementation components.
- Prioritise defect resolution.
- Reassess sprint commitments and release readiness.
- Record corrective actions and verify their effectiveness.

A defect threshold provides a monitoring trigger rather than a validated predictive model. Predictive forecasting should only be introduced after sufficient historical defect data has been collected and evaluated.

#### Proposed Acceptance Criteria

| Indicator | Proposed Target |
|---|---|
| Sprint EVM measurement coverage | 100% of pilot sprints. |
| Weekly performance reporting | 100% of scheduled checkpoints. |
| Defect threshold monitoring | 100% of pilot sprints. |
| Critical quality gate compliance | 100% before release. |
| Unresolved threshold violations | Zero without documented corrective action. |

#### Expected Benefits

- Earlier identification of schedule deviations.
- Improved cost and effort visibility.
- More reliable sprint planning.
- Stronger quality-based release decisions.
- Improved evidence for quantitative process management.

---

## 2.10 Relationship Between IP1 and IP2

Although IP1 and IP2 address different primary assessment gaps, they are mutually supportive.

IP1 improves technical coordination by reducing API dependency delays and detecting integration problems earlier.

IP2 provides quantitative evidence of whether these technical improvements contribute to better project performance and software quality.

| IP1 Output | Corresponding IP2 Input | Combined Improvement |
|---|---|---|
| API dependency waiting-time records | Sprint performance analysis. | Improved identification of schedule delays. |
| Contract validation results | Quality monitoring. | Earlier identification of interface inconsistencies. |
| Integration defect reports | Defect threshold dashboard. | Improved quality governance. |
| Accepted implementation work | Earned Value calculation. | More reliable progress measurement. |
| Rework and corrective effort | Actual Cost monitoring. | Improved visibility of process inefficiencies. |

```mermaid
flowchart LR
    G2["Gap 2: API Dependency"]
    G1["Gap 1: Quantitative Monitoring"]

    IP1["IP1: API Contract Mocking & Dependency Sync"]
    IP2["IP2: Agile EVM & Predictive Defect Threshold Dashboard"]

    G2 --> IP1
    G1 --> IP2

    IP1 -->|"Waiting time, test results and defects"| IP2
    IP2 -->|"Performance feedback and corrective actions"| IP1

    IP1 --> O["Improved Process Performance"]
    IP2 --> O
```

The combined implementation prevents the organisation from improving development speed without considering quality, or monitoring project performance without addressing the technical causes of delays.

---

## 2.11 Strategic Implementation Alignment

The IDEAL framework is aligned with the eight-week implementation roadmap established in Task 3.

| Period | IDEAL Phase | Primary Activities | Expected Evidence |
|---|---|---|---|
| Week 1 | Initiating and Diagnosing | Confirm improvement scope, assign responsibilities and validate assessment findings. | SPI charter, gap register and baseline records. |
| Week 2 | Establishing | Finalise IP1 and IP2, prepare templates and conduct stakeholder training. | Approved improvement packages and pilot acceptance criteria. |
| Weeks 3–4 | Acting — Pilot Sprint 1 | Implement contract-first development and Agile EVM monitoring. | API specifications, test reports and sprint dashboard. |
| Weeks 5–6 | Acting — Pilot Sprint 2 | Refine the improvements using feedback from the first sprint. | Updated validation rules, measurements and corrective actions. |
| Week 7 | Learning | Compare pilot performance against the established baseline. | Improvement evaluation report. |
| Week 8 | Learning and Institutionalisation | Standardise successful practices and update the EPG. | Approved process updates and lessons learned. |

The detailed resource allocation, implementation risks, resistance management and governance mechanisms are further refined in Task 3.

---

## 2.12 Traceability to the Remaining Project Tasks

| Project Component | Relationship to Task 2 |
|---|---|
| Task 1: Software Process Assessment | Provides the initial assessment scope, capability gaps and process improvement inputs. |
| Task 2: SPI Part 1 | Establishes the IDEAL and PDCA strategy, performs ReMo correlation analysis and develops candidate Improvement Packages. |
| Task 3: SPI Part 2 | Refines IP1 and IP2 across the Organizational, Software Life Cycle, Assessment Model and Business Value views. |
| Task 4: Software Process Measurement | Provides the GQM metrics, Agile EVM calculations, defect threshold and sprint velocity measurements used to evaluate improvement effectiveness. |

```mermaid
flowchart LR
    T1["Task 1<br/>Process Assessment"]
    T2["Task 2<br/>IDEAL, PDCA & ReMo"]
    T3["Task 3<br/>Four Views & Roadmap"]
    T4["Task 4<br/>GQM & Agile EVM"]

    T1 -->|"Assessment findings"| T2
    T2 -->|"Candidate IP1 and IP2"| T3
    T3 -->|"Implementation requirements"| T4
    T4 -->|"Measurement feedback"| T2
```

---

## 2.13 Conclusion

The proposed Software Process Improvement strategy integrates the IDEAL framework, PDCA cycle and Recommendation Development Model to establish a systematic and measurable approach to process improvement for the GrabCampus checkout module.

The ReMo correlation analysis identifies two interconnected improvement clusters: technical coordination and quantitative project governance.

These findings are consolidated into two candidate Improvement Packages:

- **IP1: Automated API Contract Mocking & Dependency Sync.**
- **IP2: Agile EVM & Predictive Defect Threshold Dashboard.**

IP1 addresses technical dependencies, waiting waste and integration risks, while IP2 strengthens project monitoring, defect governance and corrective decision-making.

Their combined implementation is expected to improve development coordination, project predictability and booking reliability while supporting continuous process improvement.

The effectiveness of both packages must be evaluated using validated baseline measurements and pilot results rather than assumed improvements.

The candidate Improvement Packages are subsequently transferred to Task 3 for refinement across ReMo's four analytical views and the development of a detailed SPI implementation roadmap.

---

## References

1. McFeeley, B. (1996). *IDEAL: A user's guide for software process improvement* (CMU/SEI-96-HB-001). Software Engineering Institute, Carnegie Mellon University.

2. Universiti Sains Malaysia. (2026). *CKS222 Software Process and Life Cycle: Software Process Improvement, Part 1 and Part 2* [Course lecture materials].

3. Universiti Sains Malaysia. (2026). *CKS222 Software Process and Life Cycle: Group project assignment brief*.

4. CKS222 Project Team. (2026). [Task 1: Software Process Assessment](./Task1_Process_Assessment.md).

5. CKS222 Project Team. (2026). [Task 3: Software Process Improvement — Part 2](./Task3_SPI_Part2_Views_Roadmap.md).

6. CKS222 Project Team. (2026). [Task 4: Software and Software Process Measurement](./Task4_Measurement_GQM_EVM.md).

