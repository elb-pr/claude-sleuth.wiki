# Phase 1 — Operational Direction & Strategic Foundation (oppstrat)

The following files were used as context for generating this wiki page:

- [skills/claude-sleuth/references/oppstrat/direction-foundation.md](skills/claude-sleuth/references/oppstrat/direction-foundation.md)
- [skills/claude-sleuth/references/oppstrat/t1.1.md](skills/claude-sleuth/references/oppstrat/t1.1.md)
- [skills/claude-sleuth/references/oppstrat/t1.2.md](skills/claude-sleuth/references/oppstrat/t1.2.md)
- [skills/claude-sleuth/references/oppstrat/t1.3.md](skills/claude-sleuth/references/oppstrat/t1.3.md)
- [skills/claude-sleuth/references/oppstrat/t1.4.md](skills/claude-sleuth/references/oppstrat/t1.4.md)
- [skills/claude-sleuth/references/oppstrat/t2.1.md](skills/claude-sleuth/references/oppstrat/t2.1.md)
- [skills/claude-sleuth/references/oppstrat/t2.2.md](skills/claude-sleuth/references/oppstrat/t2.2.md)
- [skills/claude-sleuth/references/oppstrat/t2.3.md](skills/claude-sleuth/references/oppstrat/t2.3.md)
- [skills/claude-sleuth/references/oppstrat/t2.4.md](skills/claude-sleuth/references/oppstrat/t2.4.md)
- [skills/claude-sleuth/references/oppstrat/t2.5.md](skills/claude-sleuth/references/oppstrat/t2.5.md)
- [skills/claude-sleuth/references/oppstrat/t3.1a.md](skills/claude-sleuth/references/oppstrat/t3.1a.md)
- [skills/claude-sleuth/references/oppstrat/t3.2a.md](skills/claude-sleuth/references/oppstrat/t3.2a.md)
- [skills/claude-sleuth/references/oppstrat/t3.3a.md](skills/claude-sleuth/references/oppstrat/t3.3a.md)
- [skills/claude-sleuth/references/oppstrat/t3.4a.md](skills/claude-sleuth/references/oppstrat/t3.4a.md)





Phase 1, designated as `oppstrat`, constitutes the "Direction" stage of the Intelligence Cycle. Its primary purpose is to establish a rigorous, auditable, and legally defensible foundation for the investigation before any data collection occurs [skills/claude-sleuth/references/oppstrat/direction-foundation.md:1-4](). This phase is designed to prevent "scope creep" and ensure that all investigative actions are proportionate and necessary [skills/claude-sleuth/references/oppstrat/direction-foundation.md:25-30]().

## Strategic Frameworks and Implementation

Phase 1 is governed by two primary analytical frameworks: **STEEPLES** for environmental assessment and **PLAN** for legal/ethical justification. These frameworks are operationalized through specific Markdown templates that serve as the investigation's "state of mind" record.

### 1. Environmental Assessment (STEEPLES)
The investigator must evaluate eight factors to identify influencing conditions and knowledge gaps [skills/claude-sleuth/references/oppstrat/direction-foundation.md:14-23]():
*   **Social:** Mapping identity structures and power hierarchies using `cultural-context.md` [skills/claude-sleuth/references/oppstrat/t1.2.md:7-8]().
*   **Technical:** Evaluating digital footprints and collection barriers (encryption, VPNs) [skills/claude-sleuth/references/oppstrat/t1.2.md:9-10]().
*   **Economic:** Analyzing financial environments and ownership structures [skills/claude-sleuth/references/oppstrat/t1.2.md:11-12]().
*   **Environmental:** Geospatial coordinate confirmation using `geolocation.py` [skills/claude-sleuth/references/oppstrat/t1.2.md:13-14]().
*   **Political:** Identifying Politically Exposed Persons (PEPs) [skills/claude-sleuth/references/oppstrat/t1.2.md:15-16]().
*   **Legal:** Mapping jurisdictions and compliance obligations (GDPR, CPIA) [skills/claude-sleuth/references/oppstrat/t1.2.md:17-18]().
*   **Ethical:** Documenting data minimization and proportionality [skills/claude-sleuth/references/oppstrat/t1.2.md:19-20]().
*   **Safety:** Assessing OPSEC risks and investigator protection [skills/claude-sleuth/references/oppstrat/t1.2.md:21-22]().

### 2. Justification Framework (PLAN)
Every investigative vector must be justified against four criteria in the `case-decision-log.md` [skills/claude-sleuth/references/oppstrat/t1.3.md:3-15]():
*   **Proportionality:** Weighing intrusion against the seriousness of the matter.
*   **Legality:** Citing statutory authority (e.g., GDPR Article 6).
*   **Accountability:** Identifying the decision-maker and information available at the time.
*   **Necessity:** Proving the action is required to answer a specific Intelligence Requirement (IR).

**Strategic Foundation Data Flow**
The diagram below illustrates the flow from initial scoping to the establishment of an authorized collection plan.

**Phase 1 Logical Flow**
```mermaid
graph TD
    subgraph "Natural Language Space (Strategy)"
        A["Operational Goals"] --> B["Gap Analysis"]
        B --> C["Intelligence Requirements (IRs)"]
        C --> D["Intelligence Collection Plan (ICP)"]
    end

    subgraph "Code Entity Space (Templates & Scripts)"
        E["research/case-decision-log.md"]
        F["research/investigation-strategy.md"]
        G["scripts/geolocation.py"]
        H["templates/database/task-log.md"]
    end

    A -.->|Defined in| E
    C -.->|Stored in| F
    D -.->|Tasks mapped to| H
    B -.->|Informs| G
```
Sources: [skills/claude-sleuth/references/oppstrat/direction-foundation.md:6-57](), [skills/claude-sleuth/references/oppstrat/t1.1.md:3-17](), [skills/claude-sleuth/references/oppstrat/t2.1.md:3-13](), [skills/claude-sleuth/references/oppstrat/t2.4.md:3-9]()

## Step 1: Operational Goals and Justification
This step focuses on situation scoping and the contemporaneous recording of investigative decisions.

### Key Tasks
*   **t1.1 Situation Scoping:** Defining success criteria and performing Gap Analysis to identify what is unknown [skills/claude-sleuth/references/oppstrat/t1.1.md:9-11]().
*   **t1.2 STEEPLES Assessment:** Mapping the eight factors. It is forbidden to skip a factor; empty factors must be recorded as confirmed gaps [skills/claude-sleuth/references/oppstrat/t1.2.md:25-26]().
*   **t1.3 PLAN Justification:** Compiling an "Assessment of Choices" matrix. No collection vector may be executed without a completed PLAN entry [skills/claude-sleuth/references/oppstrat/t1.3.md:15-19]().
*   **t1.4 Negative Decision Logging:** Recording why certain leads were abandoned. This is critical for proving that all reasonable lines of inquiry were pursued [skills/claude-sleuth/references/oppstrat/direction-foundation.md:32-33]().

Sources: [skills/claude-sleuth/references/oppstrat/t1.1.md:1-18](), [skills/claude-sleuth/references/oppstrat/t1.2.md:1-26](), [skills/claude-sleuth/references/oppstrat/t1.3.md:1-20](), [skills/claude-sleuth/references/oppstrat/t1.4.md:1-18]()

## Step 2: Strategic Planning and Resource Allocation
Transitioning from justification to a dynamic, living **Investigation Plan / Strategy Document** [skills/claude-sleuth/references/oppstrat/direction-foundation.md:37-38]().

### Intelligence Requirements (IRs) and Collection
Operational goals are decomposed into specific, falsifiable questions (IRs) [skills/claude-sleuth/references/oppstrat/t2.1.md:7-8](). These IRs are assigned a **diagnostic value rating**, prioritizing resources toward the most impactful leads [skills/claude-sleuth/references/oppstrat/t2.1.md:9-10]().

The **Intelligence Collection Plan (ICP)** maps IRs to collection actions using a **Parallel Sourcing Mandate**: critical IRs must span at least two independent source tiers (e.g., Tier 1 Government Records vs. Tier 3 OSINT) [skills/claude-sleuth/references/oppstrat/t2.2.md:7-11]().

### Operational Ontology (POLE)
Before extraction, the investigator defines the **POLE** schema (Person, Object, Location, Event) [skills/claude-sleuth/references/oppstrat/t2.5.md:9-10](). This ensures data can be resolved into the structured database without retrospective schema changes, which are considered a systematic failure [skills/claude-sleuth/references/oppstrat/t2.5.md:7-8]().

**Resource Allocation and Ontology Mapping**
```mermaid
graph LR
    subgraph "Planning Phase"
        IR["t2.1: Intelligence Requirements"]
        ICP["t2.2: Collection Plan"]
        ONT["t2.5: POLE Ontology"]
    end

    subgraph "Entity Resolution Targets"
        P["Person"]
        O["Object"]
        L["Location"]
        E["Event"]
    end

    IR --> ICP
    ICP --> ONT
    ONT --> P
    ONT --> O
    ONT --> L
    ONT --> E

    style ONT stroke-width:4px
```
Sources: [skills/claude-sleuth/references/oppstrat/t2.1.md:1-16](), [skills/claude-sleuth/references/oppstrat/t2.2.md:1-16](), [skills/claude-sleuth/references/oppstrat/t2.5.md:1-16]()

## Administrative Checkpoints
Before Phase 1 concludes, specific administrative gates must be cleared to ensure an unassailable audit trail:

| Task | Requirement | Reference |
| :--- | :--- | :--- |
| **t3.1a** | **Case Summary Record:** Initiation with unique ref number, title, and UTC timestamp. | [skills/claude-sleuth/references/oppstrat/t3.1a.md:9-10]() |
| **t3.2a** | **Terms of Reference (ToR):** Defining temporal, geographic, and methodological boundaries. | [skills/claude-sleuth/references/oppstrat/t3.2a.md:7-9]() |
| **t3.3a** | **Supervisory Review:** Strategy certification within 24–96 hours. | [skills/claude-sleuth/references/oppstrat/direction-foundation.md:65]() |
| **t3.4a** | **Meta-Log Setup:** Configuring digital chain-of-custody for SHA-256 hashing. | [skills/claude-sleuth/references/oppstrat/direction-foundation.md:66]() |

Sources: [skills/claude-sleuth/references/oppstrat/t3.1a.md:1-16](), [skills/claude-sleuth/references/oppstrat/t3.2a.md:1-16](), [skills/claude-sleuth/references/oppstrat/direction-foundation.md:60-67]()

---
