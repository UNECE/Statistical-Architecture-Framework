# Statistical Data Value Chain

## Value Chains Introduction

### Purpose of this chapter

This chapter describes how the statistical value chain works in practice. The Strategy chapter introduced the ten value streams, their stages, and the value they create. The Steady-State Architecture describes the results the chain hands over: the states, their quality gates, and their metadata. This chapter describes the work between those results: the stages, the processes that realize them, the roles that carry them out, and the events that connect them. Every value stream is described with the same structure, so that NSIs can compare them and map their own organization onto them. **[VC1]**

### Where to find what

| Question | Answered in |
|---|---|
| Which value streams exist, and what value do they create? | Strategy, *Value Streams* |
| What must data satisfy at each handover point? | Steady-State Architecture, per state |
| How is the work in each value stream organized? | This chapter |
| Which actors, roles, processes, and functions exist? | Business Architecture, reference content |
| How mature is an NSI, and how does it apply a value stream? | SAF Toolkit |

The division of work between states and value streams is deliberate. A state describes the **result**: what the data looks like, which gate it passed, and how it is protected. A value stream describes the **work**: who does what, in which order, and with which controls. Gate criteria and minimum metadata sets are therefore not repeated in this chapter. Each value stream refers to the state it produces.

**Key concepts — if you are new to architecture documents**
This documentation uses a handful of architecture terms. Here is what they mean in plain language:

- **Value stream** — a sequence of steps that together create a statistical output. Think of it as a production line: VS-01 to VS-06 each add a specific kind of value to the data.
- **Value stream stage vs. business process** — the stage (`VS-0x.y`) says *what value* is added; the business process describes *how* your office actually does it. The numbering maps one-to-one.[^archimate]
- **Steady state** — a fixed handover point: a versioned, quality-assured dataset that one stream produces and the next one consumes. The framework defines five numbered steady states, #1 to #5; data still at the external provider (#0) and data in users' hands (#6) sit outside the NSI's control and are boundary positions, not numbered states.
- **The four process types** — every domain is described through the same four groups: **Design** (decide how it should work), **Implementation** (build and test it), **Execution** (run it each production cycle), **Management** (check quality and feed improvements back).
- **Business service / object / event** — what a domain offers to others / the data artefacts it works on / the signals streams send each other (e.g. *"Raw Data Registered"* tells the next stream new data is ready).
- **NSI** — National Statistical Office.
- **GSBPM** — the *Generic Statistical Business Process Model*: the standard, internationally agreed description of the phases of statistical production (specify needs, design, build, collect, process, analyse, disseminate, evaluate).
- **GAMSO** — the *Generic Activity Model for Statistical Organizations*: the companion standard describing management and support activities (strategy, capability development, corporate support).
- **SAF-P01 … SAF-P11** — the eleven SAF architecture **p**rinciples, defined in the SAF Framework document and referenced throughout.

### The chain at a glance

Six primary value streams form the production chain. Each one consumes a registered state version and produces the next. They are loosely coupled (SAF-P07): a value stream needs no knowledge of the internal work of its neighbors, only of the state it receives and the state it delivers. The handover is triggered by a registration event. Four supporting value streams run continuously across the whole chain. They set the rules, develop new methods, provide the platforms, and keep the chain connected to its users and data providers.


<img width="1706" height="533" alt="image" src="https://github.com/user-attachments/assets/be1cec93-f7e9-4d01-9088-b6ff85ce80a2" />
Figure x: Value Stream Context Map


| VS | Value stream | Type | State in → out | Event out |
|---|---|---|---|---|
| VS-01 | Data Acquisition and Ingestion | Primary | #0 → #1 | *Raw Data Registered* |
| VS-02 | Data Standardization and Integration | Primary | #1 → #2 | *Standardized Data Registered* |
| VS-03 | Data Editing and Enrichment | Primary | #2 → #3 | *Processed Data Registered* |
| VS-04 | Estimation, Analysis and Statistical Modeling | Primary | #3 → #4 (analytical) | *Output Data Registered* |
| VS-05 | Statistical Product Composition | Primary | #4 (analytical) → #4 (approved) | *Statistical Product Registered* |
| VS-06 | Dissemination and Service Delivery | Primary | #4 (approved) → #5 | *Statistics Released* |
| VS-07 | Governance and Compliance | Supporting | Across the chain | n/a |
| VS-08 | Innovation and Methodological Development | Supporting | Across the chain | n/a |
| VS-09 | Infrastructure and Platform Enablement | Supporting | Across the chain | n/a |
| VS-10 | Customer and Stakeholder Engagement | Supporting | Across the chain; feedback from #5 and #6 | n/a |

Not every statistical product passes through every primary value stream. A macro statistic, for example, often starts from statistics another domain has already registered. Such a product enters the chain downstream and its lineage points to the state it consumed (see *Applying the steady states pragmatically*). Data that comes from outside the NSI always enters through VS-01.

### The four process types

Every business domain, and therefore every primary value stream, runs the same four process types. **Design** decides how the work is done and delivers metadata: designs, rules, and specifications. **Implementation** builds and tests the solution and delivers the execution process. **Execution** runs the work in each production cycle and delivers the statistical data; the stages of a value stream describe this execution. **Management** monitors the work, assesses quality, and feeds improvements back to design. Design and implementation only run when something changes, execution runs every cycle, and management runs continuously.

The supporting value streams do not follow a production cycle. They run the same pattern as a continuous cycle of plan, build, operate, and improve.

| Process type | Provides | GSBPM phases | Equivalent in supporting streams |
|---|---|---|---|
| Design | Metadata: designs, rules, specifications | 1 Specify Needs, 2 Design | Plan |
| Implementation | The execution process: instruments, components, configured workflows | 3 Build | Build |
| Execution | Statistical data, registered in a state | 4 Collect, 5 Process, 6 Analyze, 7 Disseminate | Operate |
| Management | Quality reports and improvements | 8 Evaluate; overarching quality and metadata management | Improve |


<img width="1886" height="310" alt="image" src="https://github.com/user-attachments/assets/5867d5fe-9ccc-4f4d-ba09-50a24f95fefd" />
Figure x: The Four-Process Governance Pattern


### How each value stream is described

Each primary value stream is described with the same ten attributes. The supporting value streams use the same attributes, with two differences: attribute 2 describes the relation to the chain instead of a state transition, and attribute 4 follows the cycle of plan, build, operate, and improve.

| # | Attribute | Question it answers |
|---|---|---|
| 1 | Purpose and value created | Why does this value stream exist, and what value does it add? |
| 2 | Position and state transition | Which state does it consume, and which does it produce? |
| 3 | Stages | Which stages create the value, and what happens in each? |
| 4 | The four process types | How is the value stream designed, built, and managed? |
| 5 | Actors and roles | Who is involved, and with which responsibility? |
| 6 | Capabilities, processes, and functions | Which SAF capabilities, processes, and functions realize the stages? |
| 7 | Principles | Which architecture principles weigh most, and how are they applied? |
| 8 | Interfaces, services, and events | What does the value stream offer and exchange, and what triggers it? |
| 9 | Key performance indicators | How is the performance of the value stream measured? |
| 10 | Examples | What does the value stream look like in practice? |

Each value stream has three ArchiMate views: (a) the value stream with its stages and the capabilities that serve them, (b) the stages and the processes and functions that realize them, and (c) the state handover and its events. Maturity checklists and detailed end-to-end scenarios for each value stream are part of the SAF Toolkit. **[VC2]**

### Identifiers used in this chapter

| Identifier | Refers to | Defined in |
|---|---|---|
| VS-01 to VS-10, VS-01.1, … | Value streams and their stages | Strategy, *Value Streams* |
| 1.2.1, 2.1.2, … | Capabilities | Strategy, *Capability Model* |
| ACT, ROL, COL | Business actors, roles, and collaborations | Business Architecture |
| PRD, OVA, DLM, MDS, DSP | Business processes | Business Architecture, *Business Processes* |
| FUN | Business functions | Business Architecture, *Business Functions* |
| #0 to #6 | Steady states and boundary positions | Steady-State Architecture |
| SAF-P01 to SAF-P11 | Architecture principles | Motivation, *Architecture Principles* |

### Steady States of Data

The streams work independently of each other (in architecture terms: they are **loosely coupled**). They exchange data only at defined **steady states** — points where a high-quality, versioned dataset is handed over. In the usual case each primary stream consumes one steady state and produces the next, so a stream needs no knowledge of its neighbors' internals (SAF-P07). The handover works through events: when a stream registers a finished dataset, a notification tells the next stream that new data is ready. Not every process has to pass through every state; see [Applying the steady states pragmatically](#applying-the-steady-states-pragmatically).

Of the five, **processed data (#3) is the only steady state mandatory for all production** — it is the microdata on which everything downstream is verifiably built. **Raw Data (#1)** is also mandatory when a product collects its own data, but not for a macro statistic that starts entirely from another domain's data. **Standardized data (#2)** is always optional, and **Statistics (#4)** may share its artefact with **Released data (#5)** when the two are identical.

### Applying the steady states pragmatically

A steady state is an agreement about data: the quality it has reached, who owns it, how it is identified and what metadata comes with it. It does not require a separate physical copy at every state, and it does not require every process to pass through all six. An office may depart from the usual sequence in the three cases below, provided it records the choice (which state was shared or skipped, and why) in the catalogue entry. In other words, the rule is "comply or explain".

1. **Two states can share one artefact.** If nothing happens between State #4 and State #5 (no transformation and no further disclosure control), the #4 artefact does not have to be registered again as a new dataset; it is marked as released instead. The release steps still take place: release authorisation is obtained and the final disclosure check is carried out, and both are recorded even when the check changes nothing.
2. **A process can start downstream.** Not every production process begins at VS-01. Macro statistics, for example, are often built on Processed Data (#3) or Statistics (#4) that another team has already registered, and State #4 above can already be "shared internally for use as input data in other statistical processes". Such a process starts from the registered artefact and its lineage points to it; there is no need to create placeholder #1 or #2 artefacts. Data that comes from outside the office still enters through VS-01 and State #1.
3. **Lineage is about traceability, not duplication.** SAF-P09 requires that every value can be traced back to where it came from. When a stream uses an artefact without changing any values, a logged process event that refers to the existing artefact version meets this requirement, and no identical copy needs to be registered. As soon as a value changes, a new version is registered.

One limit applies to all three cases. States must not be merged where this would hide a change of values (for example, standardisation at #2 and editing at #3 carried out as a single undocumented step) or a disclosure-control step (for example, #4 and #5 when additional disclosure control is applied before release).

## Principles to Apply
The SAF defines eleven architecture principles, labeled SAF-P01 to SAF-P11. The six **primary** streams actively apply six of them (marked ★ below); the four **supporting** streams foreground the other five (marked †). The table shows each principle with practical guidance on how to apply it; VS-07 in particular **enforces** the data principles (P09/P10/P11) across the whole chain.

| Principle | Statement | How to apply across the value chain |
|---|---|---|
| **SAF-P01** ★ | Actively participate in open source to maintain collective control over statistical processes | Build statistical capabilities on shared, open tooling; contribute back, so NSIs keep collective control of critical methods rather than depending on vendors. |
| **SAF-P07** ★ | Implement loosely coupled processes and systems | Exchange data only at steady-state interfaces; each stream consumes one state and produces the next without knowing the others' internals. |
| **SAF-P08** ★ | Data is shared property | Once an artefact is registered at a steady state, make it available to all authorized consumers; avoid duplicating collection, processing, or analysis. |
| **SAF-P09** ★ | No data without metadata and classification | Every artefact carries provenance (origin), methodology, accuracy, classification, and lineage (the trace back to its inputs) — captured at the point each value is created or changed. |
| **SAF-P10** ★ | Security By Design | Embed access control, integrity verification, and tamper-evident audit trails in every pipeline from the start. |
| **SAF-P11** ★ | Privacy By Design | Remove/pseudonymize identifiers during standardization; assess disclosure risk on enrichment and apply statistical disclosure control before release. |
| **SAF-P02** † | Active support | Operate and support capabilities as living services, not one-off builds (VS-09 platforms, VS-10 services). |
| **SAF-P03** † | Active Life Cycle management | Version and govern rules, methods, models, and products across their life cycle; retire what is obsolete (VS-07, VS-08). |
| **SAF-P04** † | Maximize the benefits for the organization | Prefer solutions that serve the whole organization and real user value over local optimizations (VS-10, VS-07). |
| **SAF-P05** † | IT and technology is everyone's business | Treat methodology, data, and technology as a shared responsibility across business and IT (VS-08, VS-09). |
| **SAF-P06** † | Business Continuity | Keep the chain running reliably and able to recover from disruption (VS-09). |
: SAF Principles {tbl-colwidths="[10,30,60]"}

★ = actively applied by the six primary value streams. † = foregrounded by the four supporting value streams (VS-07–VS-10).

**Metadata everywhere (SAF-P09):**
value is only added once its context is captured — what was done, by which rule/method, with what accuracy, and traceable to its inputs.

**Confidentiality progressively applied (SAF-P11):**
identifiers are removed/pseudonymized at standardization (#2) at the latest, or earlier where that suits the process; disclosure risk is assessed on enrichment (#3), disclosure control is applied to outputs (#4), and a final disclosure check gates release (#5).


## Primary value streams

### VS-01 Data Acquisition and Ingestion

#### 1. Purpose and value created

VS-01 is the entry point of the statistical value chain. It brings data from outside the NSI under NSI custody: survey responses, administrative registers, exchanges in data spaces, and new sources such as web or sensor data. It does not change the content of the data. It makes sure the data is obtained lawfully, received securely, checked for integrity, and registered with its provenance. The value created is **trust and readiness**: trust that the data was acquired correctly, and readiness for use in the rest of the chain. Everything downstream depends on this. If the acquisition of a source cannot be traced, no statistic built on it can be fully defended.

VS-01 corresponds to the business domain **Observation/Collection** (see *Steady-State Architecture, Business domains*). This section describes the business layer of that domain for all four process types: Design, Implementation, Execution, and Management.

- **Data collection manager or operations staff:** the stages in attribute 3, which describe what happens in each production cycle.
- **Methodologist or statistical designer:** the Design processes in attribute 4.
- **System builder or IT staff:** the Implementation processes in attribute 4.
- **Quality or compliance manager:** the Management processes in attribute 4.
- **Manager who wants the big picture:** attributes 1, 2, and 10. End-to-end scenarios are part of the SAF Toolkit.

|**PLACEHOLDER: ArchiMate view VS-01 (a) value stream and capabilities**|
|---|



#### 2. Position and state transition

VS-01 is the first primary value stream. All data from outside the NSI enters the statistical system through it, before any downstream processing takes place.

VS-01 takes data from boundary position #0 to State #1. Before VS-01, the data is held by a provider or respondent, outside the NSI's control. After VS-01, it is a registered, immutable version of raw data, in NSI custody, in its original form, with provenance metadata recorded and basic quality verification completed. The quality gate, the minimum metadata set, and the protection of State #1 are described in *State #1: Raw Data* and are not repeated here. **[VC10]** VS-01 is the only entrance for data from outside the NSI: there is no side door into the chain. A product that starts from data already registered by another domain does not pass VS-01; it enters the chain downstream.

| From | To | Gate | Event out |
|---|---|---|---|
| #0 Source Data | #1 Raw Data | Gate of State #1 (legal basis, authenticity, integrity, security, structure, completeness, timeliness, metadata) | *Raw Data Registered* |

|**PLACEHOLDER: ArchiMate view VS-01 (c) state handover and events: Source Data (#0) outside the NSI boundary, the ingestion service at the boundary (metadata addition, quality and schema check), Raw Data (#1) inside the NSI**|
|---|



#### 3. Stages

The stages describe the value that VS-01 adds in every production cycle. Together they form the execution process type of VS-01. In a mature steady state, most of the work has been designed and built in advance (see attribute 4). Execution then focuses on running the cycle, capturing data and metadata, and making sure the quality gate is passed.

| Stage | Name | Value added |
|---|---|---|
| VS-01.1 | Identify Data Needs and Sources | The information need is clear, and suitable sources are known |
| VS-01.2 | Establish Data Agreements and Access Rights | Data can be obtained lawfully, under agreed conditions |
| VS-01.3 | Collect or Receive Data | Data and its metadata are in NSI custody |
| VS-01.4 | Validate and Log Data Intake | The delivery is complete, intact, and traceable |
| VS-01.5 | Store and Register Raw Data Artifacts | Raw data is registered and available for reuse (State #1) |

Each stage below is described with its activities. The column *SAF process* shows the business process from *Business Processes* that the activity belongs to. The column *Other reference* shows the principles, capabilities, or external frameworks that the activity applies. **[VC9]**



##### VS-01.1 Identify Data Needs and Sources

**Value created:** *Clear understanding of what data is needed and where it can be obtained.*

This stage starts from the information need set in the design of the statistical product. In a mature steady state, the Design process *Design Data Requirements and Source Strategy* has already defined the data requirements and the source strategy. Execution in each cycle therefore focuses on confirmation rather than re-creation. The team confirms or updates the data requirements for the current production cycle. It verifies that the identified sources remain available and accessible, and checks that source metadata is current: contact persons, data formats, and delivery schedules. Before any new collection, it checks whether the data already exists as a registered state version, in line with SAF-P08. It also identifies new sources that may have become available since the last cycle. A significant change in requirements or source availability goes back to design instead of being solved during the cycle.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Confirm or update data requirements for this production cycle | Confirmed requirements for the cycle | PRD-1.1 Identify needs | |
| Check whether the data already exists as a registered state version | Reuse decision | PRD-1.5 Check data availability and suitability | SAF-P08 |
| Verify data source availability and accessibility | Source availability confirmation | PRD-1.5 Check data availability and suitability | |
| Check that source metadata is current (contacts, formats, schedules) | Updated source metadata | PRD-1.5 Check data availability and suitability; OVA-6 Data Supplier Management | |
| Identify new sources available since the last cycle | New source assessment (if any) | PRD-1.5 Check data availability and suitability | |



##### VS-01.2 Establish Data Agreements and Access Rights

**Value created:** *Legal, ethical, and transparent access to data under controlled conditions.*

Before data flows, legal and operational access must be confirmed for the current production cycle. For each source, the legal basis is established: a statutory obligation, a data provision agreement, or a usage policy in a data space. The team activates or renews data sharing agreements. It verifies compliance with data protection law for the current data scope, for example by checking that the records of processing activities (GDPR Article 30) are up to date. It confirms that access credentials and security certificates are valid and have not expired. For sources that are new in this cycle, the full agreement process is carried out. The active agreement status is recorded and linked to the upcoming deliveries. This creates a traceable chain from legal authorization to received data, so the legal basis of each version can be shown in an audit.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Activate or renew data sharing agreements for the current cycle | Active agreement record (per source) | OVA-6 Data Supplier Management; DSP-3 Agree data use conditions | 3.4.3 Service agreement |
| Verify data protection compliance: records of processing up to date | Compliance confirmation log | DLM-4 Classify and protect data | SAF-P11 |
| Confirm that access credentials and security certificates are valid | Verified access credentials | PRD-4.2 Set up collection | SAF-P10 |
| For new sources: carry out the full agreement process | New source agreement | OVA-6 Data Supplier Management; DSP-1 Join a data space; DSP-3 Agree data use conditions | SAF-P11 |
| Record the active agreement status, linked to upcoming deliveries | Agreement-delivery link | PRD-4.2 Set up collection | |



##### VS-01.3 Collect or Receive Data

**Value created:** *Secure and verifiable transfer of authentic data into the organization.*

This stage is the operational heart of the value stream, where data physically enters NSI custody. Primary data collection runs surveys through the designed and built instruments. Web questionnaires (CAWI) open, invitation links are sent, and response rates are monitored. Field interviewers (CAPI) are deployed with managed assignments, and telephone interview schedules (CATI) are carried out with callback management. Non-response is followed up within the agreed strategy. Secondary data collection receives administrative data through agreed channels. Secure file transfer (SFTP) accepts scheduled deliveries, APIs pull data on agreed schedules, and data space connectors support federated exchange. Emerging sources, such as web scraping, sensor data, and commercial feeds, are extracted according to their specification.

Equally critical is the metadata captured at the moment of receipt. For every dataset received, the ingestion process records the fields in the table below. This obligation follows from SAF-P09. It makes sure that no data enters the NSI without the context needed to understand its provenance and quality. At the end of this stage, the data is held by the NSI, but it has not yet been accepted.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Create the frame and select the sample for this cycle (surveys) | Frame and sample | PRD-4.1 Create frame and select sample | 1.2.1 Primary data collection |
| Prepare instruments, field staff, and channels; plan the collection period | Collection ready to start | PRD-4.2 Set up collection | |
| Run survey collection and follow up non-response | Survey responses, paradata | PRD-4.3 Run collection | 1.2.1 Primary data collection |
| Receive administrative data and data space deliveries through agreed channels | Received deliveries | PRD-4.3 Run collection; DSP-4 Exchange data under usage control | 1.2.2 Secondary data collection |
| Extract data from emerging sources according to specification | Extracted data | PRD-4.3 Run collection | |
| Capture ingestion metadata and paradata at the point of receipt | Ingestion metadata record | PRD-4.3 Run collection; OVA-4 Process Data Management | SAF-P09 |

| Ingestion metadata field | Description |
|---|---|
| Source identifier and organization | Who provided the data |
| Timestamp of receipt | When it was received |
| Transfer method and channel | How it was delivered (SFTP, API, CAWI, and so on) |
| File hash (SHA-256) and format | Integrity verification and format record |
| Volume (record count, file size) | Scale of the delivery |
| Agreement reference | Legal basis for the data |
| Collection mode and instrument version | Survey-specific provenance |



|**PLACEHOLDER: VS-01 collection channel architecture: survey, administrative, and emerging-source channels arriving at one ingestion point, each adding its own metadata (source, timestamp, transfer method, file hash, volume, agreement reference), followed by VS-01.4**|
|---|



##### VS-01.4 Validate and Log Data Intake

**Value created:** *Confidence that received data is complete, structured, and fully traceable.*

Once data has been received, it must pass the quality gate of State #1 before it can be accepted. The validation checks completeness: expected record counts are present, required fields are populated, and the delivery matches the service level agreement. It checks structure and format against the raw data schema from *Design Data Model and Metadata Schema*. It checks security and integrity: virus scan, checksum verification (SHA-256), and digital signature validation, in line with SAF-P10. A quality assessment is carried out against the criteria from *Design Validation Rules and Quality Criteria*, producing a completeness rate, a timeliness score, and a conformance rating.

Every validation result, exception, and decision is logged in an audit trail. The trail captures data metadata (what was validated, what passed, what failed) and process metadata (who validated, when, which rules were applied, which tool version). The outcome is one of two business events. *Data Intake Validated* starts storage and registration. *Data Intake Rejected* starts exception handling according to the designed rules: notify the provider through the relationship manager, queue the delivery for manual review, or accept it conditionally with a quality flag.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Verify completeness: record counts, required fields, conformance with the service level agreement | Completeness assessment | PRD-4.4 Finalize collection | |
| Validate structure and format against the raw data schema | Structural validation result | PRD-4.4 Finalize collection; DLM-2 Promote data through a quality gate | |
| Perform security and integrity checks: virus scan, checksum, signature | Security verification result | PRD-4.4 Finalize collection | SAF-P10 |
| Carry out the quality assessment against the designed criteria | Quality assessment scores | DLM-2 Promote data through a quality gate | |
| Create the audit trail: log all validation results, exceptions, and decisions | Audit trail record | OVA-4 Process Data Management | GAMSO Quality Management |




##### VS-01.5 Store and Register Raw Data Artifacts

**Value created:** *Secure, organized, and traceable storage of raw data.*

This stage persists validated data and makes it findable for the rest of the statistical system. Each dataset version receives a unique persistent identifier (URI or UUID). It is stored in the raw data repository in its original format, in line with the loose coupling of SAF-P07. Its metadata is registered in the data catalog, in line with SAF-P09. Each dataset is linked to its provenance record (source, method, timing), its quality assessment from VS-01.4, the governing data sharing agreement, and the classification and coding schemes it uses. Lineage from Source Data (#0) to Raw Data (#1) is recorded. Access permissions are applied according to the access control and privacy design and the decisions of the data owner. A redelivery or correction by the provider always creates a new version; it never overwrites an earlier one. The stage ends by publishing the *Raw Data Registered* event, which tells VS-02 that new raw data is available for standardization.

**Output:** **Raw Data (State #1)**, the official handover artifact to the rest of the statistical value chain. Its structure and minimum metadata set are described in *State #1: Raw Data*. **[VC10]**

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Assign a unique persistent identifier (URI or UUID) to the dataset version | Dataset ID | DLM-3 Register and catalog data | |
| Store the data in the raw data repository in its original format | Stored raw data artifact | DLM-5 Store and version data | SAF-P07 |
| Register metadata in the data catalog: provenance, quality, agreement, classification, lineage | Catalog registration | DLM-3 Register and catalog data; OVA-2 Metadata Management | SAF-P09 |
| Apply access permissions according to the designed framework | Access-controlled dataset | DLM-4 Classify and protect data | SAF-P10, SAF-P11 |
| Publish the *Raw Data Registered* event to notify VS-02 | Event notification | DLM-3 Register and catalog data | SAF-P07 |

#### 4. The four process types

VS-01 runs through four process types. They do not form a linear sequence but a governance cycle: each process type produces its own output, and that output feeds the others. Design produces metadata, Implementation produces the execution process, Execution produces the statistical data, and Management produces quality reports that feed back into Design. The generic pattern is described in the Overview of this chapter.

The sub-processes below are specific to VS-01. Their names describe the work in the context of data acquisition. Each sub-process refines one or more SAF business processes, which are listed under its heading as *Refines*. This keeps every VS-01 sub-process traceable to the reference process model in *Business Processes*.

##### Design: provides metadata

The design process type produces the **metadata artifacts** that govern all other process types. Without a well-designed acquisition process, execution becomes ad hoc, implementation becomes inconsistent, and management has nothing to measure against. Design runs when a new product or source is introduced, or when Management feeds back an improvement.

| Design sub-process | Refines | Main outputs |
|---|---|---|
| Design Data Requirements and Source Strategy | PRD-1.1 Identify needs; PRD-1.2 Consult and confirm needs; PRD-1.3 Establish output objectives; PRD-1.5 Check data availability and suitability; PRD-1.6 Prepare and submit business case; PRD-2.3 Design collection | Data requirements specification, source assessment, collection strategy |
| Design Collection Methodology and Instruments | PRD-2.2 Design variables; PRD-2.3 Design collection; PRD-2.4 Design frame and sample | Collection methodology, questionnaire design, sample design, communication plan |
| Design Data Model and Metadata Schema | PRD-2.2 Design variables; DLM-1 Plan and design data assets; OVA-2 Metadata Management | Raw data schema, ingestion metadata model, catalog template |
| Design Validation Rules and Quality Criteria | PRD-2.5 Design processing and analysis; DLM-2 Promote data through a quality gate; OVA-1 Quality Management | Validation rule set, quality criteria, exception handling policy |
| Design Access Control and Privacy Framework | DLM-1 Plan and design data assets; DLM-4 Classify and protect data | Data classification, access control design, privacy impact assessment |

###### Design Data Requirements and Source Strategy

*Refines:* PRD-1.1 Identify needs; PRD-1.2 Consult and confirm needs; PRD-1.3 Establish output objectives; PRD-1.5 Check data availability and suitability; PRD-1.6 Prepare and submit business case; PRD-2.3 Design collection.

The starting point of any data acquisition effort is understanding what data is needed and where it can be obtained. This sub-process translates statistical objectives into a concrete source strategy: target populations, required variables, reference periods, and quality expectations. The team inventories and evaluates potential sources across the full spectrum: surveys, administrative registers, APIs, web sources, sensors, data spaces, and commercial data. Each source is assessed for relevance, quality, accessibility, cost, timeliness, and legal availability. Reuse of existing data comes before new collection, in line with SAF-P08. The outcome is a decision on the collection approach: primary collection (run a survey), secondary collection (reuse administrative data), or a combination of sources. The trade-offs behind that decision are documented.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Define statistical needs: target population, variables, reference period, quality expectations | Data requirements specification | PRD-1.1 Identify needs; PRD-1.2 Consult and confirm needs; PRD-1.3 Establish output objectives | 1.1.1 Needs inventory |
| Inventory and evaluate potential data sources of all types | Source assessment report | PRD-1.5 Check data availability and suitability | SAF-P08 |
| Assess each source for relevance, quality, accessibility, cost, timeliness, legal availability | Source assessment report | PRD-1.5 Check data availability and suitability | |
| Decide the collection strategy: primary, secondary, or multi-source | Collection strategy decision record | PRD-2.3 Design collection | |
| Document the trade-offs between source options | Collection strategy decision record; business case | PRD-1.6 Prepare and submit business case | |

###### Design Collection Methodology and Instruments

*Refines:* PRD-2.2 Design variables; PRD-2.3 Design collection; PRD-2.4 Design frame and sample.

Once the source strategy is set, the methodology team designs how data will actually be collected. This involves selecting collection modes and defining how each mode works within the overall design. Examples are web, face-to-face, or telephone interviewing (CAWI, CAPI, CATI), secure file transfer (SFTP), automated machine-to-machine interfaces (API), data space connectors, and web scraping. For survey-based collection, the design includes the questionnaire: variable definitions, question wording, skip logic, and code lists. The sampling frame and sample selection method are designed to make the sample statistically representative. Where several modes are used, the team specifies which respondents receive which mode and the fallback sequence for non-response. A respondent communication strategy completes the design: invitation letters, reminders, and help desk scripts. Respondent burden is kept as low as possible.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Design collection modes (CAWI, CAPI, CATI, SFTP, API, data space connector, web scraping) | Collection methodology document | PRD-2.3 Design collection | 1.2.1 Primary data collection; 1.2.2 Secondary data collection |
| Design questionnaire content: variable definitions, question wording, skip logic, code lists | Questionnaire design (per mode) | PRD-2.2 Design variables; PRD-2.3 Design collection | |
| Design the sampling frame and sample selection method | Sample design and selection criteria | PRD-2.4 Design frame and sample | |
| Define the multi-mode strategy and fallback sequences | Collection methodology document | PRD-2.3 Design collection | |
| Design the respondent communication strategy | Respondent communication plan | PRD-2.3 Design collection | 3.4.2 Contact management |

###### Design Data Model and Metadata Schema

*Refines:* PRD-2.2 Design variables; DLM-1 Plan and design data assets; DLM-9 Manage reference and master data; OVA-2 Metadata Management.

This sub-process defines the target data structure of Raw Data (State #1) and the metadata that must accompany every dataset at the point of ingestion. The data model specifies fields, types, formats, and constraints for the storage area where incoming data first lands, the landing zone. Equally important is the ingestion metadata model. It prescribes what must be captured at each point of receipt: provenance (source organization, contact, agreement reference), method (collection mode, instrument version, sampling parameters), timing (collection period, delivery and processing timestamps), and quality indicators (completeness rate, delivery timeliness, format conformance). Classification and coding schemes are defined, consistent with national and international standards. Finally, the structure of the metadata catalog is designed so that datasets are findable, linked, and traceable. This makes active metadata a foundation for automation downstream, as emphasized by the Metadata Management capability of CSDA (Common Statistical Data Architecture).

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Define the target data structure of Raw Data (State #1): fields, types, formats, constraints | Raw data schema definition | PRD-2.2 Design variables; DLM-1 Plan and design data assets | |
| Define the ingestion metadata model: provenance, method, timing, quality indicators | Ingestion metadata model | OVA-2 Metadata Management | SAF-P09 |
| Define classification and coding schemes | Classification mapping rules | DLM-9 Manage reference and master data | SAF-P09 |
| Design the metadata catalog structure for registration and discovery | Catalog registration template | DLM-1 Plan and design data assets; OVA-2 Metadata Management | CSDA Metadata Management |

###### Design Validation Rules and Quality Criteria

*Refines:* PRD-2.5 Design processing and analysis; DLM-2 Promote data through a quality gate; OVA-1 Quality Management; OVA-6 Data Supplier Management.

Before any data enters the NSI, the acceptance criteria and the rules for handling exceptions must be clear. This sub-process sets completeness thresholds, such as minimum record counts and required field coverage. It sets the parameters of service level agreements: delivery windows, response times, and format specifications. It defines structural validation rules: field types, value ranges, referential integrity, and format conformance. Security and integrity checks are specified in line with SAF-P10: virus scan requirements, checksum algorithms, and encryption standards. The quality dimensions to track are agreed: completeness, timeliness, conformance, and integrity. Exception handling rules distinguish between rejection, conditional acceptance with quality flags, and routing to manual review. Together, these rules make up the VS-01 part of the quality gate of State #1. The Quality Management capability of GAMSO provides the overall control framework.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Define completeness thresholds and service level parameters | Quality criteria document, service level template | PRD-2.5 Design processing and analysis; OVA-6 Data Supplier Management | 3.4.3 Service agreement |
| Define structural validation rules: field types, value ranges, referential integrity | Validation rule set | PRD-2.5 Design processing and analysis | |
| Define security and integrity check specifications | Validation rule set | PRD-2.5 Design processing and analysis | SAF-P10 |
| Define the quality dimensions to track | Quality criteria document | OVA-1 Quality Management | GAMSO Quality Management |
| Design exception handling rules: rejection, conditional acceptance, manual review | Exception handling policy | DLM-2 Promote data through a quality gate | |

###### Design Access Control and Privacy Framework

*Refines:* DLM-1 Plan and design data assets; DLM-4 Classify and protect data; OVA-4 Process Data Management.

This last design sub-process makes sure that security and privacy are built in from the start, not added afterwards. Each data source receives a classification for availability, integrity, and confidentiality, in line with SAF-P09. Role-based access controls for the raw data repository are designed in line with SAF-P10: who can read, write, and administer. Privacy protection follows SAF-P11. It covers the moment of pseudonymization (when direct identifiers are removed or replaced), purpose limitation (which uses each agreement allows), the legal basis for processing (for example, which ground of GDPR Article 6 applies to each source), and data minimization (only necessary data is collected). Audit logging requirements, which define the access events that must be recorded, complete the design.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Define the data classification (availability, integrity, confidentiality) per source | Data classification policy | DLM-4 Classify and protect data | SAF-P09 |
| Design role-based access control for the raw data repository | Access control design | DLM-1 Plan and design data assets; DLM-4 Classify and protect data | SAF-P10; 3.3.4 Logical identity and access control |
| Design privacy protection: moment of pseudonymization, purpose limitation, legal basis, data minimization | Privacy impact assessment | DLM-4 Classify and protect data | SAF-P11; 3.3.1 Privacy management |
| Design audit logging requirements | Audit logging specification | OVA-4 Process Data Management | SAF-P10 |

|**PLACEHOLDER: VS-01 design process decomposition: inputs (statistical needs, data sources, framework standards, legal and privacy requirements), the five design sub-processes in order, and the design document each produces, which together govern Implementation, Execution, and Management**|
|---|

##### Implementation: provides the execution process

The implementation process type takes the metadata artifacts from Design and **builds, configures, and tests** the acquisition process until it is ready for production. Nothing runs operationally until this process type is complete. Components are reused where possible and built only where needed, in line with SAF-P01.

| Implementation sub-process | Refines | Main outputs |
|---|---|---|
| Build Collection Instruments and Channels | PRD-3.1 Reuse or build collection instruments; DSP-1 Join a data space | Production-ready instruments and channels |
| Configure Data Ingestion Workflows | PRD-3.2 Reuse or build processing and analysis components; PRD-3.4 Configure workflows | Automated validation, metadata capture, exception routing, events |
| Build Metadata Registration and Cataloging | PRD-3.4 Configure workflows; DLM-3 Register and catalog data; OVA-2 Metadata Management | Catalog, automated metadata propagation, discovery |
| Test and Validate the Pipeline | PRD-3.5 Test production systems; PRD-3.6 Test statistical business process; PRD-3.7 Finalize production systems | Test reports, production-ready process, operational procedures |

###### Build Collection Instruments and Channels

*Refines:* PRD-3.1 Reuse or build collection instruments; DSP-1 Join a data space.

This sub-process turns the collection methodology into operational tools and channels. For survey-based collection, it builds or configures the instruments. A CAWI portal gets the designed question logic, support for several languages, and a layout that works on any device. A CAPI application gets offline capability and the designed questionnaire. CATI scripts get the designed routing logic. Paper forms are laid out for automated scanning (OCR) or manual data entry. For secondary and emerging sources, the receiving channels are configured. SFTP endpoints get the designed encryption and authentication, API connections get rate limiting and error handling, and data space connectors are set up according to their specifications. Secure transfer channels with end-to-end encryption are set up in line with SAF-P10. A respondent management system handles invitations, reminders, and tracking.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Build or configure survey instruments per mode (CAWI, CAPI, CATI, paper) | Production-ready instruments | PRD-3.1 Reuse or build collection instruments | 1.1.3 Build statistics product |
| Configure data receipt channels (SFTP, API, data space connectors) | Configured channel endpoints | PRD-3.1 Reuse or build collection instruments; DSP-1 Join a data space | |
| Set up secure transfer channels with end-to-end encryption | Secure channel configuration | PRD-3.1 Reuse or build collection instruments | SAF-P10 |
| Configure the respondent management system (invitations, reminders, tracking) | Respondent management system | PRD-3.1 Reuse or build collection instruments | 3.4.2 Contact management |

###### Configure Data Ingestion Workflows

*Refines:* PRD-3.2 Reuse or build processing and analysis components; PRD-3.4 Configure workflows; DLM-2 Promote data through a quality gate.

This sub-process translates the designed validation rules and metadata capture requirements into automated workflows. Structural validation is implemented first: schema conformance, field types, and required fields. Alongside it come integrity checks (checksum verification, virus scanning, digital signature validation), completeness checks (record counts, field coverage thresholds), and service level checks (delivery timeliness, format conformance). Metadata capture at each ingestion point is automated, so that provenance, format, timestamps, and file hashes are extracted without manual work. The landing zone for raw data is set up with the designed access controls and storage policies. Event notifications are configured, so that VS-02 is alerted when raw data is registered. Exception handling workflows route rejected data to the right queue: provider notification, manual review, or conditional acceptance.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Implement validation rules as automated checks (structural, integrity, completeness, service level) | Automated validation pipeline | PRD-3.2 Reuse or build processing and analysis components | |
| Configure metadata capture at each ingestion point | Automated metadata extraction | PRD-3.4 Configure workflows | SAF-P09 |
| Set up the raw data landing zone with access controls and storage policies | Configured repository | PRD-3.4 Configure workflows; DLM-4 Classify and protect data | |
| Configure event notifications for downstream consumers | Publication of the *Raw Data Registered* event | PRD-3.4 Configure workflows | SAF-P07 |
| Configure exception handling workflows | Rejection routing and manual review queues | PRD-3.4 Configure workflows; DLM-2 Promote data through a quality gate | |

###### Build Metadata Registration and Cataloging

*Refines:* PRD-3.4 Configure workflows; DLM-3 Register and catalog data; DLM-6 Provide data for reuse; OVA-2 Metadata Management.

This sub-process implements the metadata catalog and the automated registration that make every dataset findable and traceable. Catalog entries are built from the metadata model of *Design Data Model and Metadata Schema*. Metadata is propagated automatically into the catalog from three sources: the collection instruments (variables, code lists, question wording), the transfer channels (source, method, timing), and the validation workflow (validation results, completeness scores). Metadata quality validation makes sure that every registered dataset has all required metadata fields. Search and discovery functions let downstream consumers find raw data and its metadata. As CSDA emphasizes, the ultimate goal is active metadata: metadata that can generate collection instruments, validation rules, and processing specifications automatically.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Implement catalog entries based on the designed metadata model | Populated metadata catalog | DLM-3 Register and catalog data; OVA-2 Metadata Management | |
| Configure automatic metadata propagation from instruments, channels, and validation | Automated metadata pipelines | PRD-3.4 Configure workflows | CSDA Metadata Management |
| Set up metadata quality validation | Metadata completeness checks | OVA-2 Metadata Management | SAF-P09 |
| Implement metadata search and discovery for downstream consumers | Discovery interface | DLM-6 Provide data for reuse | CSDA Metadata Management |

###### Test and Validate the Pipeline

*Refines:* PRD-3.5 Test production systems; PRD-3.6 Test statistical business process; PRD-3.7 Finalize production systems.

Before the acquisition process goes into production, it must be thoroughly verified. Technical testing covers all individual components: instruments, channels, validators, and catalog. Integration testing checks the end-to-end flow from receipt through validation to catalog registration. A field test or pilot with real or synthetic data runs on a small scale with actual data providers. It verifies that metadata is captured and propagated correctly, that quality criteria are enforced at each checkpoint, and that exception handling works as designed. Performance testing confirms that the process can handle the expected volumes within the agreed delivery windows. Security testing, such as penetration testing of transfer channels and verification of access controls, makes sure the process meets SAF-P10. The sub-process ends with putting the production system into use and documenting the operational procedures.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Test all individual components | Unit test reports | PRD-3.5 Test production systems | |
| Test integration: end-to-end flow from receipt to registration | Integration test report | PRD-3.5 Test production systems | |
| Run a field test or pilot with real or synthetic data | Field test report, validated metadata propagation | PRD-3.6 Test statistical business process | |
| Test performance against expected volumes | Performance test report | PRD-3.5 Test production systems | |
| Test security: penetration testing, access control verification | Security test report | PRD-3.5 Test production systems | SAF-P10; 3.3.2 Security planning |
| Finalize the production system and document operational procedures | Operational procedures manual, production-ready process | PRD-3.7 Finalize production systems | |

|**PLACEHOLDER: VS-01 implementation pipeline: the five design artifacts feeding the three build sub-processes, followed by technical testing, field test, and security and performance testing, resulting in a production-ready acquisition process and operational procedures**|
|---|

##### Execution: provides the statistical data

Execution runs the stages of VS-01 in every production cycle. The stages and their activities are described in attribute 3. A cycle starts when a collection period opens or when a provider's delivery arrives. The stages then run in order, but for continuous sources, such as daily web data, VS-01.3 to VS-01.5 repeat for every delivery. Execution applies the designs and the solution as they are; anything that needs a new rule or a new channel goes back to Design. Every delivery ends in one of three outcomes: registered, registered with quality flags, or returned to the provider.

| Aspect | VS-01 |
|---|---|
| Trigger | *Collection period opened*; *Delivery received* |
| Cadence | Per survey cycle; per delivery for administrative and web data |
| Performed by | ROL-13 Data collection manager, ROL-14 Data quality analyst, ROL-03 Data steward |
| Input | Source data (#0), active agreements, production-ready instruments |
| Output | Registered raw data version (#1) and its intake log |
| Control point | Gate of State #1 in VS-01.4 |
| Exception path | Rejection to the provider via ROL-23 Relationship manager; structural change at the source back to Design |

##### Management: provides quality reports

The management process type runs alongside and after execution. It monitors the performance of the acquisition process, assesses the quality of the ingested data, makes sure the domain complies with the rules, and feeds improvements back into Design. This closes the governance cycle.

| Management sub-process | Refines | Main outputs |
|---|---|---|
| Monitor Process Performance | OVA-4 Process Data Management; OVA-6 Data Supplier Management; PRD-8.1 Gather evaluation inputs | Process performance dashboard, service level compliance report |
| Assess Data Quality | OVA-1 Quality Management; DLM-8 Monitor data quality, lineage and use | Data quality report, quality scorecards, trend analysis |
| Manage Metadata Lifecycle | OVA-2 Metadata Management; DLM-8 Monitor data quality, lineage and use | Metadata quality report, catalog maintenance log, lineage audit |
| Audit and Compliance Reporting | OVA-1 Quality Management; OVA-4 Process Data Management; DLM-8 Monitor data quality, lineage and use | Audit trail summary, compliance reports to VS-07 |
| Continuous Improvement | PRD-8.2 Conduct evaluation; PRD-8.3 Agree an action plan | Improvement recommendations, improvement tracking log |

###### Monitor Process Performance

*Refines:* OVA-4 Process Data Management; OVA-6 Data Supplier Management; PRD-8.1 Gather evaluation inputs.

The operational performance of VS-01 must be tracked systematically across production cycles. The process owner and the quality manager collect and aggregate the key performance indicators (see attribute 9). They monitor compliance with the service level agreements of all data providers. They track paradata: who performed each step, when, how long it took, which tools were used, and which errors occurred. This information feeds dashboards that give the process owner a current view of the health of the domain. The approach follows the Quality Management capability of GAMSO for monitoring performance across the production cycle.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Collect and aggregate the key performance indicators per production cycle | Process performance dashboard | OVA-4 Process Data Management; PRD-8.1 Gather evaluation inputs | GAMSO Quality Management |
| Monitor service level compliance of all data providers | Service level compliance report | OVA-6 Data Supplier Management | 3.4.3 Service agreement |
| Track paradata: operator, timing, tools, errors | Paradata records | OVA-4 Process Data Management | |
| Produce process performance dashboards | Dashboard for the process owner | OVA-4 Process Data Management | |

###### Assess Data Quality

*Refines:* OVA-1 Quality Management; DLM-8 Monitor data quality, lineage and use.

Beyond process performance, the quality of the ingested data itself is evaluated against the criteria set in *Design Validation Rules and Quality Criteria*. Each dataset is assessed on several quality dimensions. Completeness covers record counts against expectations and field coverage. Timeliness compares the delivery date with the agreed deadline. Structural accuracy covers format conformance and valid value ranges. Consistency covers consistency between fields and with earlier deliveries. Conformance covers alignment with the designed schema and classification schemes. Quality indicators are produced per dataset, per source, and per production cycle. Quality trends are tracked to detect declining sources or modes with consistently lower quality. This follows the Data Quality capability of CSDA and SAF capability 2.1.3 *Statistical quality management*.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Evaluate the quality dimensions per dataset: completeness, timeliness, accuracy, consistency, conformance | Data quality report (per cycle) | OVA-1 Quality Management | CSDA Data Quality |
| Compare the results with the designed quality criteria | Quality assessment against baseline | OVA-1 Quality Management | 2.1.3 Statistical quality management |
| Produce quality indicators per dataset, per source, per cycle | Quality scorecards (per source, per mode) | DLM-8 Monitor data quality, lineage and use | CSDA Data Quality |
| Identify quality trends across sources and modes | Quality trend analysis | DLM-8 Monitor data quality, lineage and use | 2.1.3 Statistical quality management |

###### Manage Metadata Lifecycle

*Refines:* OVA-2 Metadata Management; DLM-8 Monitor data quality, lineage and use.

The metadata that supports data acquisition must stay complete, accurate, and current throughout the data life cycle. This sub-process verifies metadata completeness: every registered dataset must have all required metadata fields, as a compliance check on SAF-P09. It assesses metadata quality: are provenance records accurate, are classifications applied correctly, and are agreement references current? The metadata catalog is actively maintained. Outdated entries are retired, schemas are updated for new source formats, and metadata models are versioned. Lineage from source through ingestion to raw data is tracked. Reconciliation across systems makes sure that catalog entries match the artifacts actually stored. As CSDA emphasizes, metadata carries all the context needed to understand and reuse data; without it, data is effectively useless.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Verify metadata completeness for all registered datasets | Metadata quality report | OVA-2 Metadata Management | SAF-P09 |
| Assess metadata quality: accuracy, currency, correct classification | Metadata quality report | OVA-2 Metadata Management | CSDA Metadata Management |
| Maintain the metadata catalog: retire entries, update schemas, version models | Catalog maintenance log | OVA-2 Metadata Management | CSDA Metadata Management |
| Track metadata lineage from source through ingestion to raw data | Metadata lineage audit | DLM-8 Monitor data quality, lineage and use | CSDA Metadata Management |
| Reconcile metadata across systems | Catalog-artifact reconciliation | OVA-2 Metadata Management | SAF-P09 |

###### Audit and Compliance Reporting

*Refines:* OVA-1 Quality Management; OVA-4 Process Data Management; DLM-8 Monitor data quality, lineage and use.

This sub-process produces the evidence that VS-01 operates within legal, regulatory, and organizational requirements. Audit trail reports show the full traceability of every dataset, from the external source to the raw data repository. Data protection reporting covers the records of processing activities (GDPR Article 30), reviews of data protection impact assessments for high-risk processing, and the ability to show which data the NSI holds and why. Agreement compliance reporting confirms that all use of data stays within the terms of the governing agreements. Security compliance reporting verifies that all designed security measures have been applied and documents any breaches or incidents. These reports meet the obligation of SAF capability 4.1.5 *Accountability* and feed VS-07.5 *Audit, Certify and Report Compliance*.

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Produce audit trail reports: full traceability from source to raw data | Audit trail summary | OVA-4 Process Data Management; DLM-8 Monitor data quality, lineage and use | 4.1.5 Accountability |
| Report on data protection compliance: records of processing, impact assessments, data subject rights | Records of processing activities | OVA-1 Quality Management | SAF-P11; 3.3.1 Privacy management |
| Report on agreement compliance | Agreement compliance report | OVA-1 Quality Management | 4.1.5 Accountability |
| Report on security compliance: measures applied, breaches, incidents | Security compliance report (per cycle) | OVA-1 Quality Management | SAF-P10; 3.3.3 Security incident management |

###### Continuous Improvement

*Refines:* PRD-8.2 Conduct evaluation; PRD-8.3 Agree an action plan.

This last management sub-process closes the governance cycle by analyzing performance and quality data and driving improvements. Quality trends across production cycles are examined: are rejection rates decreasing, is metadata completeness improving, and are processing times getting shorter? Improvement opportunities are identified. Examples are new sources that could replace sources of lower quality, collection modes that reduce burden or increase response, automation of manual ingestion steps, and simplification of validation rules that produce too many false alarms. Recommendations are fed back to the design sub-processes, prioritized by impact and feasibility, and tracked through the following cycles. Where a new method or source is needed, the recommendation goes to VS-08. This is SAF capability 4.1.4 *Improvement management* in practice. It also connects to the GAMSO idea of transferring mature results of innovation to production. **[VC11]**

| Activity | Key outputs | SAF process | Other reference |
|---|---|---|---|
| Analyze quality trends across production cycles | Improvement recommendations report | PRD-8.2 Conduct evaluation | 4.1.4 Improvement management |
| Identify improvement opportunities: new sources, better modes, automation, simpler rules | Updated design inputs | PRD-8.2 Conduct evaluation | 4.1.4 Improvement management |
| Feed recommendations back to the design sub-processes or to VS-08 | Design feedback (closing the cycle) | PRD-8.3 Agree an action plan | 4.1.4 Improvement management |
| Prioritize improvements by impact and feasibility | Improvement tracking log | PRD-8.3 Agree an action plan | GAMSO Capability Management |
| Track the implementation of accepted improvements | Improvement tracking log | PRD-8.3 Agree an action plan | GAMSO Capability Management |

|**PLACEHOLDER: VS-01 management feedback loop: data and paradata from Execution flowing through the five management sub-processes, with dashboards to the process owner, quality reports to the quality manager, compliance reports to VS-07, and improvement recommendations back to Design**|
|---|

##### Metadata and paradata per process type

Metadata is produced in every process type, not only in Design. The table shows what each process type contributes. Data metadata describes the datasets. Process metadata, also called paradata, describes how the process itself ran: who, when, and with which tools.

| Process type | Data metadata produced | Process metadata (paradata) produced |
|---|---|---|
| Design | Data models, variable definitions, classification schemes, expected formats, quality thresholds | Log of design decisions, methodology version, review and approval records |
| Implementation | Schema configurations, parameters of validation rules, catalog templates, mappings from instruments to metadata | Build log, test results, records of configuration changes, deployment approvals |
| Execution | Provenance, source, timestamp, file hash, volume, quality indicator values, and agreement reference per dataset | Operator identity, timing, volumes, errors, collection mode, instrument version |
| Management | Quality scores, lineage assessments, completeness reports, life cycle status, trend analyses | Dashboards of key performance indicators, quality trend analyses, improvement decisions, audit findings |

|**PLACEHOLDER: VS-01 business object lifecycle: design artifacts govern implementation assets, which produce the process that turns Source Data (#0) into Raw Data (#1), generating provenance, quality, and audit records that management assesses and feeds back to design**|
|---|

#### 5. Actors and roles

VS-01 involves more external actors than any other value stream, because it is where the NSI meets its data providers. The table shows the actors and the reference roles involved. Specialized role names used in an NSI map onto these reference roles (see *Role names in the value streams*); for example, the system configurator in the original VS-01 description is ROL-11 Platform engineer. The long-term relationship with each provider is organized in the collaboration COL-01 *Data provision partnership*.

| Actor or role | ID | Process type | Responsibility in VS-01 |
|---|---|---|---|
| Data provider | ACT-03 | External | Supplies data under a data sharing agreement: a government agency, a business, or an individual |
| Respondent | ACT-04 | External | Provides data through survey instruments: web (CAWI), face-to-face (CAPI), telephone (CATI), or paper |
| Supervisory and legal authority | ACT-08 | External | Grants or oversees the legal basis for collection, for example under the statistics law or data protection law |
| Process owner | ROL-01 | Management | Accountable for the end-to-end performance of VS-01 |
| Data owner | ROL-02 | Management | Accountable for State #1; decides on access and retention |
| Data steward | ROL-03 | Execution | Registers datasets in the catalog, manages metadata entries, applies access controls, resolves gate exceptions |
| Data custodian | ROL-04 | Execution | Operates storage, access control, and retention |
| Statistical designer | ROL-06 | Design | Translates statistical needs into data requirements and process specifications |
| Methodologist | ROL-07 | Design | Designs collection methodology, sampling strategies, and questionnaire content |
| Metadata and data architect | ROL-08 | Design | Designs data models, metadata schemas, and classification mappings |
| Data engineer | ROL-10 | Implementation | Builds and configures ingestion workflows, collection instruments, and data channels |
| Platform engineer | ROL-11 | Implementation | Configures platforms, SFTP endpoints, API connectors, and access controls |
| Test manager | ROL-12 | Implementation | Plans and carries out testing of the acquisition process: technical tests, field tests, integration tests |
| Data collection manager | ROL-13 | Execution | Oversees collection campaigns, coordinates collection teams, and monitors response |
| Data quality analyst | ROL-14 | Execution | Performs validation checks, assesses data quality at intake, and logs exceptions |
| Quality manager | ROL-18 | Management | Monitors key performance indicators, produces quality reports, and drives continuous improvement |
| Compliance officer | ROL-19 | Management | Ensures legal and regulatory compliance and produces audit reports |
| Relationship manager | ROL-23 | Execution | Maintains provider relationships and agreements; handles rejected deliveries with the provider |

#### 6. Capabilities, processes, and functions

##### Capability foundations

The table shows which capabilities from the SAF capability model VS-01 relies on, and what role they play. NSIs can use it to map the value stream to their own organization.

| Capability group | Capabilities | Role in VS-01 |
|---|---|---|
| 1.1 Statistical design and build | 1.1.1 Needs inventory, 1.1.2 Design statistics product, 1.1.3 Build statistics product | Design the data requirements and the collection methodology, and build the acquisition process |
| 1.2 Data collection | 1.2.1 Primary data collection, 1.2.2 Secondary data collection | Carry out the collection: surveys, intake of administrative data, extraction through APIs |
| 2.1 Data management | 2.1.1 Data lifecycle management, 2.1.2 Metadata management, 2.1.3 Statistical quality management, 2.1.4 Statistical register management | Manage data and metadata during ingestion, assess quality, maintain registers |
| 3.1 Business operations | 3.1.2 Purchasing and contract management | Manage contracts with data providers that are suppliers |
| 3.2 Computerization and automation | 3.2.1 Application development, 3.2.2 Functional management | Build and maintain collection instruments and ingestion systems |
| 3.3 Security and privacy | 3.3.1 Privacy management, 3.3.2 Security planning, 3.3.3 Security incident management, 3.3.4 Logical identity and access control | Build privacy and security into all acquisition processes |
| 3.4 Customer and partner relations | 3.4.2 Contact management, 3.4.3 Service agreement | Maintain relationships with respondents and providers, and manage data provision agreements |
| 4.1 Governance | 4.1.1 Strategy and governance, 4.1.2 Policy and planning, 4.1.4 Improvement management, 4.1.5 Accountability | Govern the domain, plan improvements, report on compliance |

##### Stages, processes, and functions

The table shows which SAF business processes realize each stage of VS-01 and which business functions they mainly use.

| Stage | Realized by processes | Main functions |
|---|---|---|
| VS-01.1 Identify Data Needs and Sources | PRD-1.1 Identify needs; PRD-1.5 Check data availability and suitability; PRD-2.3 Design collection | FUN-3.1 Design and build statistical products; FUN-6.1 Manage data supplier relationships |
| VS-01.2 Establish Data Agreements and Access Rights | OVA-6 Data Supplier Management; DSP-1 Join a data space; DSP-3 Agree data use conditions | FUN-6.2 Manage data provision agreements; FUN-9.1 Manage data space participation; FUN-10.5 Manage legal affairs |
| VS-01.3 Collect or Receive Data | PRD-4.1 Create frame and select sample; PRD-4.2 Set up collection; PRD-4.3 Run collection; DSP-4 Exchange data under usage control | FUN-3.2 Collect and acquire data; FUN-9.2 Operate data space connectivity |
| VS-01.4 Validate and Log Data Intake | PRD-4.4 Finalize collection; DLM-2 Promote data through a quality gate | FUN-3.2 Collect and acquire data; FUN-7.3 Manage data lifecycle and storage |
| VS-01.5 Store and Register Raw Data Artifacts | DLM-3 Register and catalog data; DLM-4 Classify and protect data; DLM-5 Store and version data | FUN-7.2 Manage metadata; FUN-7.3 Manage data lifecycle and storage; FUN-7.5 Protect data |

|**PLACEHOLDER: ArchiMate view VS-01 (b) stages realized by processes and functions**|
|---|

##### Framework mappings

This reference table maps each process type of VS-01 to the SAF business processes, the international frameworks (GSBPM, GAMSO, CSDA), and the SAF capability model. It is intended for architects and auditors; the rest of this section does not depend on it.

| Process type | SAF business processes | GSBPM | GAMSO | CSDA | SAF capabilities |
|---|---|---|---|---|---|
| Design | PRD-1.1 to PRD-1.3, PRD-1.5, PRD-1.6, PRD-2.2 to PRD-2.5, DLM-1, DLM-2, DLM-4, DLM-9, OVA-1, OVA-2, OVA-4, OVA-6 | Phase 1 Specify Needs (1.1 to 1.3, 1.5, 1.6), Phase 2 Design (2.2 to 2.5) | Production (design activities), Capability Management | Data Governance, Metadata Management | 1.1.1 Needs inventory, 1.1.2 Design statistics product, 2.1.2 Metadata management |
| Implementation | PRD-3.1, PRD-3.2, PRD-3.4 to PRD-3.7, DLM-2, DLM-3, DLM-4, DLM-6, OVA-2, DSP-1 | Phase 3 Build (3.1, 3.2, 3.4 to 3.7) | Capability Management | Data Ingestion (set-up), Data Governance (configuration) | 1.1.3 Build statistics product, 3.2.1 Application development, 3.2.2 Functional management |
| Execution | PRD-1.1, PRD-1.5, PRD-4.1 to PRD-4.4, DLM-2 to DLM-5, OVA-2, OVA-4, OVA-6, DSP-1, DSP-3, DSP-4 | Phase 4 Collect (4.1 to 4.4); 1.1 and 1.5 in their recurrent form | Production (execution) | Data Ingestion (execution) | 1.2.1 Primary data collection, 1.2.2 Secondary data collection |
| Management | OVA-1, OVA-2, OVA-4, OVA-6, DLM-8, PRD-8.1 to PRD-8.3 | Phase 8 Evaluate; overarching Quality Management and Metadata Management | Corporate Support (Quality, Data, and Metadata Management), Capability Management (improvement) | Data Quality, Data Governance, Traceability | 2.1.3 Statistical quality management, 4.1.4 Improvement management, 4.1.5 Accountability |

#### 7. Principles

The following principles govern VS-01 most directly.

| Principle | Statement | Application in VS-01 |
|---|---|---|
| SAF-P01 | Reuse before open source, open source before buying, buying before building | Collection instruments, connectors, and ingestion tooling are reused across products first. Where new tooling is needed, open-source solutions, preferably developed with other NSIs, come before purchase or own development. **[VC3]** |
| SAF-P07 | Implement loosely coupled processes and systems | Data acquisition is independent from downstream processing. Raw Data (State #1) is the decoupling interface: downstream consumers use it without knowing how it was collected. |
| SAF-P08 | Data is shared property | Raw data, once registered, is available to all authorized consumers. Collection is not duplicated across statistical products when the same source data can serve several purposes. This also reduces response burden. |
| SAF-P09 | No data without metadata and classification | At ingestion, every dataset is enriched with provenance (where it came from and how), source, method, timestamp, quality indicators, and a classification for availability, integrity, and confidentiality. This is not a precondition that blocks ingestion, but an obligation the NSI fulfills during acquisition. |
| SAF-P10 | Security by design | Security is built into the acquisition process from the start: encrypted transfer channels, virus scanning, checksum verification, and access controls. |
| SAF-P11 | Privacy by design | Privacy protection is designed into the acquisition process from the start, not added after data has entered: the moment of pseudonymization, purpose limitation, the legal basis for processing, and data minimization. |

::: {.callout-note title="Principles that apply across the process types"}
Several principles apply to all four process types. SAF-P09 applies everywhere: Design defines the target metadata, Execution captures it at ingestion, and Management assesses it and closes remaining gaps. SAF-P10 applies to *Design Access Control and Privacy Framework*, to *Build Collection Instruments and Channels*, and to the stages VS-01.3 to VS-01.5. SAF-P11 starts in *Design Access Control and Privacy Framework* and carries through all process types. SAF-P07 governs the handover of State #1 to VS-02.
:::

#### 8. Interfaces, services, and events

**Boundary interfaces**

VS-01 is loosely coupled (SAF-P07) to its neighbors through two boundary interfaces. Specifying each boundary explicitly makes the loose-coupling contract concrete and testable: the handover artifact, the metadata it must carry, the event that triggers it, and the point where responsibility transfers. Each interface exchanges a registered, immutable artifact plus its metadata, never internal working data. Neither side therefore needs knowledge of the other's internal processing.

| Boundary | Handed over | Required metadata | Trigger | Responsibility transfer |
|---|---|---|---|---|
| Provider or respondent → VS-01 (intake) | Delivery or survey response (#0) | Source identifier and organization, transfer method and channel, receipt timestamp, file hash, volume, agreement reference, collection mode and instrument version (surveys) | *Delivery received* or response submitted | The provider is responsible up to receipt; VS-01 takes custody and the obligation to capture metadata (SAF-P09) at the point of receipt |
| VS-01 → VS-02 (or VS-03) (handover) | Registered raw data version (#1) | Minimum metadata set of State #1: provenance, source, collection method, receipt timestamp, file hash, agreement reference, quality assessment, classification | *Raw Data Registered* | VS-01 keeps custody of the raw artifact; the consumer takes responsibility for further processing on receipt of the event |

**Business services**

| Service | Offered to | Realized in | Interfaces |
|---|---|---|---|
| Data collection service | Respondents, data providers | VS-01.3 Collect or Receive Data | Web portals (CAWI), mobile applications (CAPI), telephone systems (CATI), paper, SFTP endpoints, REST APIs, data space connectors |
| Data agreement service | Data providers, legal authorities | VS-01.2 Establish Data Agreements and Access Rights | Agreement management, relationship manager |
| Raw data provisioning service | VS-02 Data Standardization and Integration, VS-03 Data Editing and Enrichment, other domains | VS-01.5 Store and Register Raw Data Artifacts | Event notification (*Raw Data Registered*) and a catalog query interface to find and access raw datasets |
| Ingestion monitoring service | Process owner, quality manager | Management sub-processes *Monitor Process Performance* and *Assess Data Quality* | Dashboards and quality reports |
| Metadata catalog service | All data consumers in the NSI | Management sub-process *Manage Metadata Lifecycle* | Search and browse interface for metadata, with metadata exchange compliant with SDMX |
| Design and methodology service | Methodologists, statistical designers, data engineers | All Design sub-processes of VS-01 | Design documents, methodology advice |

**Business events**

| Event | Triggers or marks |
|---|---|
| *Design artifacts published* | Start of Implementation after a design change |
| *Pipeline production-ready* | End of Implementation; Execution can start |
| *Collection period opened* | Start of VS-01.3 for a survey cycle (PRD-4.3 Run collection) |
| *Agreement expired or changed* | A review in VS-01.2 before the next delivery |
| *Delivery received* | Start of VS-01.4 for that delivery |
| *Data Intake Validated* / *Data Intake Rejected* | Outcome of VS-01.4; rejection starts provider follow-up |
| *Raw Data Registered* | Completion of VS-01.5; triggers the consuming value stream |
| *Improvement recommendations issued* | Input for Design from *Continuous Improvement* |

|**PLACEHOLDER: VS-01 event choreography between data provider, NSI teams, and process management across Design, Implementation, Execution (agreement, primary or secondary collection, validation passed or failed), and Management (key performance indicators, quality, compliance, improvement recommendations)**|
|---|

**Interaction with the supporting value streams**

| Value stream | Provides to VS-01 | Receives from VS-01 |
|---|---|---|
| VS-07 Governance and Compliance | Legal register, privacy and security policy | Audit trails, compliance evidence |
| VS-08 Innovation and Methodological Development | New sources and collection methods | Improvement needs |
| VS-09 Infrastructure and Platform Enablement | Channels, storage, catalog, event interfaces | Capacity and channel requirements |
| VS-10 Customer and Stakeholder Engagement | Provider relationships and burden insight | Provider feedback and issues |

#### 9. Key performance indicators

The key performance indicators are collected per production cycle in *Monitor Process Performance*. They feed the dashboard that the process owner reviews.

| KPI | Description | Measurement |
|---|---|---|
| Response rate | Share of sampled units that provided data (surveys) | Per survey, per mode, per cycle |
| Delivery timeliness | Share of deliveries received within the agreed window | Per source, per cycle |
| Rejection rate | Share of deliveries that failed the gate of State #1 | Per source, per cycle |
| Processing time | Time from receipt to catalog registration | Per delivery, per cycle |
| Metadata completeness | Share of required metadata fields populated at registration | Per delivery |
| Exception rate | Frequency of exception handling per check rule | Per rule, per cycle |

#### 10. Examples

**Survey.** The Labor Force Survey uses a mixed-mode approach. Sampled persons first receive a web invitation; non-respondents are called after two weeks, and hard-to-reach groups are visited by an interviewer. Each mode records its own paradata, such as completion time or interviewer identifier. Responses are registered as one #1 version per collection batch, and the data collection manager follows the response rate per mode during the cycle.

**Administrative register.** The tax authority delivers its quarterly file by secure file transfer on day 38, within the agreed 45 days. The intake checks the checksum, the schema, and the record count, which is 99.2% of the expected volume. Fourteen unknown business identifiers are not an intake issue; they pass through with a flag. The file is registered as `RD-TAX-2026Q3-001`, and the *Raw Data Registered* event notifies VS-02.

**Web data.** Every night, 12,500 product pages of 25 retailers are scraped; on a typical day 95% succeed. Each scrape records the scraper version and a fingerprint of the page structure. When one retailer redesigns its website, the fingerprints change and the success rate drops. Management detects the trend and sends an improvement action to Design, where the scraper is rebuilt.

|**PLACEHOLDER: VS-01 maturity checklist and end-to-end scenarios to be added to the toolkit**|
|---|





## VS-02.0 — Data Standardization and Integration

**Domain:** Standardization without loss of content · **State transition:** #1 Raw → **#2 Standardized** · **Value:** coherence and comparability across sources.

VS-02 makes data from different sources speak the same language. After raw data is in custody, this stream aligns its structure, format, and codes to the NSI's agreed standards so that datasets which looked different at the source can be compared and combined. Crucially it does this **without changing any value** — it re-expresses and annotates, it does not transform. The output is **Standardized Data**: the same information, now in a common shape, expressed in standard classifications, and carrying rich metadata.

**Business processes**

- VS-02.1 Profile and Assess Data Structure
- VS-02.2 Apply Standard Classifications and Formats
- VS-02.3 Align Metadata and Semantics
- VS-02.4 Validate Structural and Semantic Conformance
- VS-02.5 Register Standardized Artefacts

**How the business processes work.** The stream first **profiles and assesses the incoming structure**, comparing it against the target data model to see which fields map directly, which simply need reformatting, which source codes have a standard correspondence, and which values are uncoded. It then **applies standard classifications and formats**: source codes are mapped one-to-one to standards (for example a source activity code to NACE, the European industry classification) through maintained correspondence tables, and the layout is coerced into the common format (renaming, restructuring, type-casting, e.g. CSV→XML). The original values are preserved, and anything that has no deterministic correspondence — or is free text needing interpretation — is flagged and passed downstream to VS-03. Next it **aligns metadata and semantics**: variables are linked to canonical concepts, and each variable's unit, currency, and reference-period basis (and any differing cross-source definitions) are *recorded as metadata* rather than converted. The result is **checked for structural and semantic conformance**, including a no-loss-of-content check confirming that record counts and key measures are unchanged. Conformant data is then **registered as a standardized artefact** with its mapping lineage, and a "Standardized Data Registered" event notifies VS-03.

::: {.callout-note title="Signature discipline — standardization without loss of content"}
VS-02 only maps codes 1-to-1, reformats structure, and annotates metadata. It **never changes a value**; unit/currency conversion, reference-period alignment, value reconciliation, and interpretive free-text coding are deliberately deferred to VS-03.
:::

Around this, **Design** defines the target data model, the deterministic classification correspondences, the harmonization and conformance rules, and the privacy framework; **Implementation** builds the mapping & format-coercion component, the classification-mapping services, the conformance pipeline, and identifier pseudonymization; **Management** tracks mapping coverage and the unmapped-value rate, governs classification versions, and improves the correspondences.

| Business process | What it produces |
|---|---|
| VS-02.1 Profile and Assess Data Structure | A structure-gap assessment against the target model |
| VS-02.2 Apply Standard Classifications and Formats | Standard-coded, common-format data (values unchanged); unmapped values flagged for VS-03 |
| VS-02.3 Align Metadata and Semantics | Canonical-concept links + unit/period/definition metadata |
| VS-02.4 Validate Structural and Semantic Conformance | Conformance result + no-loss-of-content confirmation |
| VS-02.5 Register Standardized Artefacts | Registered Standardized Data + "Standardized Data Registered" event |

**Boundaries:** in — Raw Data on *"Raw Data Registered"*; out — **Standardized Data** on *"Standardized Data Registered"* → VS-03.

## VS-03.0 — Data Editing and Enrichment

**Domain:** Editing, derivation, and non-response correction · **State transition:** #2 Standardized → **#3 Processed** · **Value:** data reliability and analytical readiness.

VS-03 is where data quality is actively improved. Standardized data is rarely clean — it contains errors, inconsistencies, gaps, and not-yet-coded values. This stream detects those problems, corrects them, fills the gaps, and derives the extra variables analysis needs. Uniquely in the chain, it **deliberately changes values to do so**. What makes that safe is total traceability: every change is recorded against its original value and a reproducible, versioned dataset is produced. The output is **Processed Data**: reliable, complete, analytically ready microdata.

**Business processes**

- VS-03.1 Conduct Error Detection / Quality Diagnostics
- VS-03.2 Perform Data Editing and Correction
- VS-03.3 Impute Missing or Non-Response Data
- VS-03.4 Derive Additional Variables and Indicators
- VS-03.5 Perform Quality Evaluation and Versioning

**How the business processes work.** The stream begins by **detecting errors and running quality diagnostics** — consistency, range, outlier, and duplicate checks — and uses selective-editing scores to prioritize the problems that actually matter for the results. It then **performs editing and correction**: low-impact issues are auto-corrected by rule while high-impact records are reviewed by subject-matter analysts, and this is where the interpretive work VS-02 deferred is carried out (coding free-text values such as occupation to ISCO, the international occupation classification, and reconciling values where integrated sources disagree). Every change logs the original value, the rule or decision, the reason, the actor, and the time. Genuine gaps are then closed by **imputing missing or non-response data** using approved methods, with each imputed value clearly flagged so it stays distinguishable from observed data. The dataset is **enriched by deriving additional variables and indicators** — and this is also where unit/currency conversion and reference-period alignment are computed from the bases VS-02 recorded, and where datasets are integrated on common keys. Finally the stream **evaluates quality and versions the result**: it measures the improvement against the incoming baseline, verifies the edit lineage is complete and reversible, and creates an immutable Processed Data version, signaled to VS-04 by a "Processed Data Registered" event.

::: {.callout-note title="Signature discipline — full traceability"}
VS-03 is the domain that changes values, under the guarantee of *no undocumented or irreversible change*: original values are preserved beside edited ones, imputations are flagged, and every version is reproducible.
:::

Around this, **Design** sets the error-detection and editing rules (with a selective-editing strategy), the imputation methodology, the derivation and coding specs, the integration rules, and the versioning policy; **Implementation** builds the editing, imputation, coding, derivation, and integration engines and the version store; **Management** watches edit, imputation, and over-editing rates, assesses quality improvement, and audits the edit lineage.

| Business process | What it produces |
|---|---|
| VS-03.1 Conduct Error Detection / Quality Diagnostics | A prioritized diagnosis of errors and gaps |
| VS-03.2 Perform Data Editing and Correction | Corrected values + interpretive coding + full edit lineage |
| VS-03.3 Impute Missing or Non-Response Data | Completed data with imputation flags |
| VS-03.4 Derive Additional Variables and Indicators | Derived variables + unit/currency/period conversions + integrated data |
| VS-03.5 Perform Quality Evaluation and Versioning | Versioned Processed Data + "Processed Data Registered" event |

**Boundaries:** in — Standardized Data on *"Standardized Data Registered"*; out — **Processed Data** on *"Processed Data Registered"* → VS-04.

## VS-04.0 — Estimation, Analysis, and Statistical Modeling

**Domain:** Estimation and closed-loop · **State transition:** #3 Processed → **#4 Statistics** · **Value:** analytical insight and statistical credibility.

VS-04 turns clean microdata into statistics. Up to now the chain has improved the data itself; here the focus shifts to producing numbers that describe a population — estimates, weighted aggregates, indices, and model results. The microdata is not edited further; instead statistics are computed *from* it, each accompanied by a measure of how accurate it is. The output is **Output Data / Statistics**: validated figures with their methodology and accuracy attached, and an initial layer of confidentiality protection applied.

**Business processes**

- VS-04.1 Confirm Estimation and Analytical Approach
- VS-04.2 Apply Weighting and Calibration
- VS-04.3 Estimate and Aggregate Data
- VS-04.4 Perform Model-Based Analysis
- VS-04.5 Validate and Document Results

**How the business processes work.** Each round starts by **confirming the estimation and analytical approach** — selecting the pre-approved method for this cycle's data and checking that the calibration totals and domains are current. The stream then **applies weighting and calibration** to correct for sampling, non-response, and coverage, so the sample represents the population. With weights in place it **estimates and aggregates the data**, producing the target statistics together with their accuracy (standard errors and confidence intervals) — and because VS-03 flagged which values were imputed, that added uncertainty is reflected in the variance. Where direct figures are not enough, it **performs model-based analysis** (regression, time-series/forecasting, small-area models) to reveal relationships and produce reliable estimates for thin domains, recording the model diagnostics. Finally it **validates and documents the results**: checking statistical soundness and coherence with related and prior statistics, applying an initial layer of statistical disclosure control so the figures can potentially be released, documenting the methodology, and versioning the output — announced to VS-05 by an "Output Data Registered" event.

::: {.callout-note title="Signature discipline — methodological transparency"}
Every estimate carries the method, parameters, and accuracy measure that produced it and can be regenerated; imputation uncertainty from VS-03 is reflected in the variance, and initial statistical disclosure control is applied so output can potentially be released.
:::

Around this, **Design** fixes the estimation strategy and accuracy approach, the weighting/calibration methodology, the aggregation and model specifications, and the validation and disclosure-control policy; **Implementation** builds the weighting, estimation, variance, and modeling engines and the disclosure-control and version tooling; **Management** tracks accuracy, timeliness, and revisions, assesses coherence, and audits reproducibility.

| Business process | What it produces |
|---|---|
| VS-04.1 Confirm Estimation and Analytical Approach | The pre-approved method confirmed for the cycle |
| VS-04.2 Apply Weighting and Calibration | Weights that make the sample represent the population |
| VS-04.3 Estimate and Aggregate Data | Estimates and aggregates, each with an accuracy measure |
| VS-04.4 Perform Model-Based Analysis | Model/forecast/small-area results with diagnostics |
| VS-04.5 Validate and Document Results | Validated, disclosure-controlled, versioned statistics + "Output Data Registered" event |

**Boundaries:** in — Processed Data on *"Processed Data Registered"*; out — **Output Data** on *"Output Data Registered"* → VS-05.

## VS-05.0 — Statistical Product Composition

**Domain:** Statistically composed and composite products · **State transition:** within **#4 Statistics** (analytical outputs → approved products) · **Value:** coherence and interpretability.

VS-05 assembles finished products from the statistics VS-04 produced. Individual estimates are not yet something a user reads; this stream brings results from different domains, surveys, and time periods together into coherent publications, time series, indices, and datasets — and approves them for release. It does not re-estimate anything; it selects, combines, checks, explains, and signs off. The output is an **approved, registered statistical product** ready for dissemination.

**Business processes**

- VS-05.1 Select and Integrate Source Datasets
- VS-05.2 Construct Composite Indicators or Indices
- VS-05.3 Perform Consistency and Coherence Checks
- VS-05.4 Generate Analytical and Interpretive Outputs
- VS-05.5 Approve and Register Statistical Products

**How the business processes work.** The stream first **selects and integrates the source datasets** — picking the exact validated output versions a product needs and combining them, carrying their accuracy metadata along. It then **constructs the composite indicators or indices** the product presents (ratios, indices, chained time series), deriving each composite's uncertainty from its components. The assembled product is put through **consistency and coherence checks**: totals must reconcile to their parts, and the figures must agree with related statistics and with prior releases — discrepancies are explained or sent back, never quietly adjusted. Next the stream **generates the analytical and interpretive outputs** — the commentary, key messages, tables, and visualizations that make the product understandable — and runs them through editorial review. Finally it **approves and registers the product**: validating it against dissemination and confidentiality standards, obtaining sign-off from the designated authority, and registering an immutable version with full lineage, which a "Statistical Product Registered" event passes to VS-06.

::: {.callout-note title="Signature discipline — coherence and interpretability"}
VS-05 **composes** validated outputs (it does not re-estimate). Products are internally consistent, coherent with related and prior statistics, carry their components' accuracy metadata, and are **approved against dissemination and confidentiality standards** before being registered.
:::

Around this, **Design** defines the product portfolio, the composite-indicator specs, the coherence checks, the content templates, and the approval/confidentiality/versioning framework; **Implementation** builds the integration and composition engines, the indicator/time-series engines, the coherence and content tooling, and the approval/version store; **Management** tracks coherence-check pass rates and approval iterations, assesses product quality, and audits reproducibility and approval.

| Business process | What it produces |
|---|---|
| VS-05.1 Select and Integrate Source Datasets | Integrated components with accuracy carried forward |
| VS-05.2 Construct Composite Indicators or Indices | Composite measures and time series |
| VS-05.3 Perform Consistency and Coherence Checks | Confirmed internal consistency and coherence |
| VS-05.4 Generate Analytical and Interpretive Outputs | Reviewed narrative, tables, and visualizations |
| VS-05.5 Approve and Register Statistical Products | Approved, versioned product + "Statistical Product Registered" event |

**Boundaries:** in — Output Data on *"Output Data Registered"*; out — **Approved Statistical Product** on *"Statistical Product Registered"* → VS-06.

## VS-06.0 — Dissemination and Service Delivery

**Domain:** Dissemination (final stage) · **State transition:** #4 Approved products → **#5 Released** → #6 Consumed · **Value:** impact and accessibility.

VS-06 is the chain's exit point — where approved products become public value. It publishes and delivers statistics to policymakers, researchers, journalists, businesses, and the public through trusted, secure channels, and supports users in interpreting them correctly. The decisive control here is confidentiality: a final disclosure-control gate stands between an approved product and release. The output is **Released Data** (State #5); once in users' hands it becomes **Consumed Data** (State #6), beyond the NSI's direct control.

**Business processes**

- VS-06.1 Plan Dissemination and Access Strategy
- VS-06.2 Prepare Data for Dissemination
- VS-06.3 Publish and Provide Access Services
- VS-06.4 Support and Engage Users
- VS-06.5 Monitor Usage and Feedback

**How the business processes work.** Each release begins by **confirming the dissemination and access plan** — the channels (publication, API/open data, dashboards, secure research access), the formats, the release-calendar slot, and the embargo/equal-access arrangements. The product is then **prepared for dissemination**: final statistical disclosure control is applied (suppression, rounding, perturbation; de-identification of any microdata) and the release must clear the disclosure-risk criteria — *nothing proceeds if it does not* — after which it is formatted for each channel and packaged with its documentation and metadata. The stream then **publishes and provides access services**, releasing the product and its metadata across the confirmed channels with timing managed so that access is equal (no privileged early sight outside policy). It **supports and engages users** with documentation, a helpdesk, training, and errata, so the statistics are interpreted responsibly. Finally it **monitors usage and feedback** — tracking downloads, API calls, and dashboard views, and collecting satisfaction and questions — and routes those insights back to design, to VS-10, and across the chain. The release is signaled by a "Statistics Released" event.

::: {.callout-note title="Signature discipline — accessibility, trust, and the release gate"}
Accurate, timely, understandable delivery through secure channels, gated by **final statistical disclosure control** (no release without confidentiality clearance) and supported by documentation that enables responsible, equal-access use. VS-06 relies on the supporting streams VS-07 (compliance), VS-09 (platforms), and VS-10 (user needs).
:::

Around this, **Design** sets the dissemination and access strategy, the final disclosure-control and de-identification rules, the channels/formats/documentation standards, and the release governance; **Implementation** builds the publication, API, dashboard, and secure-research-access services (on VS-09 platforms) and the disclosure-control and release tooling; **Management** monitors punctuality, usage, and satisfaction, assesses accessibility, and audits disclosure and equal-access compliance with VS-07.

| Business process | What it produces |
|---|---|
| VS-06.1 Plan Dissemination and Access Strategy | Confirmed channels, formats, and release timing |
| VS-06.2 Prepare Data for Dissemination | Disclosure-safe, channel-ready products + documentation |
| VS-06.3 Publish and Provide Access Services | Released statistics across channels, equally and on time |
| VS-06.4 Support and Engage Users | User documentation, helpdesk, training, errata |
| VS-06.5 Monitor Usage and Feedback | Usage insight + feedback routed to design and VS-10 |

**Boundaries:** in — Approved Statistical Product on *"Statistical Product Registered"*; out — **Released Data** on *"Statistics Released"* → users/society (consumed as State #6). No downstream primary stream; feedback returns to VS-10.

## Supporting Value Streams (VS-07 to VS-10)

The four supporting streams are not stages in the production line — they work **across the whole chain**, enabling and constraining all six primary streams continuously. Reading their sections requires a small shift of mindset from the six above.

::: {.callout-important title="How a supporting value stream differs from a production stream"}
- **No steady-state data transition.** A supporting stream does not take data from one state to the next; it does not appear in the #1→#6 chain. There is no "Data Registered" handover event and no "Boundaries: in→out" — instead each interacts with the whole chain at once.
- **It runs continuously**, as a plan → build → operate → improve cycle, not per production cycle.
- **Its output is an enabling capability, not data:** governance & assurance (07), validated methods (08), platforms (09), understood needs & relationships (10).
- **It aligns to GAMSO** — the standard model of management and support activities (Strategy & Leadership, Capability Management, Corporate Support) — rather than to GSBPM production phases, and it foregrounds principles **P02–P06**.
:::

The diagram shows the two directions of that interaction: the supporting streams provide capabilities to the chain (arrows in), and the chain sends back evidence, needs, and usage (arrow out):

```{mermaid}
%%| label: fig-3
%%| fig-cap: "The four supporting streams (purple) and the primary chain: each provides a capability to the chain and receives feedback or needs from it."
%%| fig-width: 6
flowchart TB
    subgraph chain["Primary chain (VS-01 → VS-06)"]
        direction LR
        P1["VS-01"] --> P2["VS-02"] --> P3["VS-03"] --> P4["VS-04"] --> P5["VS-05"] --> P6["VS-06"]
    end

    VS07["VS-07 Governance<br/>& Compliance"]:::s -->|"rules, controls,<br/>assurance"| chain
    VS08["VS-08 Innovation &<br/>Methodological Dev."]:::s -->|"validated<br/>methods & tools"| chain
    VS09["VS-09 Infrastructure<br/>& Platform Enablement"]:::s -->|"platforms,<br/>integration, continuity"| chain
    chain -->|"compliance evidence,<br/>improvement needs, usage"| VS07 & VS08 & VS10
    VS10["VS-10 Customer &<br/>Stakeholder Engagement"]:::s -->|"user needs,<br/>communication"| chain

    classDef s fill:#7c3aed,color:#fff,stroke:#6d28d9
```

## VS-07.0 — Governance and Compliance

**Domain:** Governance (horizontal) · **GAMSO:** Strategy & Leadership + Corporate Support · **Value:** integrity and accountability.

VS-07 makes sure every process, dataset, and product operates under clear rules, standards, and accountability. It builds trust by ensuring all data activities are ethical, transparent, and compliant with legal, methodological, and quality requirements (Code of Practice, GDPR, ISO). It does not move data along the chain — it **oversees** the streams that do, and is the place where the data principles (P09/P10/P11) are enforced organization-wide.

**Business processes**

- VS-07.1 Define Governance Frameworks and Policies
- VS-07.2 Establish Legal and Regulatory Compliance Mechanisms
- VS-07.3 Implement Data and Metadata Governance
- VS-07.4 Monitor Quality and Compliance Indicators
- VS-07.5 Audit, Certify, and Report Compliance
- VS-07.6 Update and Improve Governance Mechanisms

**How the business processes work.** Governance runs as a continuous loop. It first **defines governance frameworks and policies** (07.1) — the charters and principles covering data, metadata, ethics, confidentiality, and quality — and **establishes legal and regulatory compliance mechanisms** (07.2), mapping applicable regulation to concrete procedures. These are made operational by **implementing data and metadata governance** (07.3): assigning the owner/steward/custodian roles and the metadata and lineage processes that wire governance into how the streams work. It then **monitors quality and compliance indicators** (07.4) on dashboards and periodically **audits, certifies, and reports compliance** (07.5), producing the assurance that the statistics can be trusted. Finally it **updates and improves the governance mechanisms** (07.6), folding regulatory change and lessons learned back into the policies. *(The strategy model labels two steps `VS-07.5`; the second is treated here as VS-07.6.)*

**Interaction with the chain:** provides frameworks, roles, and controls to all streams and receives their compliance evidence, quality indicators, and audit findings (each primary stream's audit-and-compliance reporting feeds here); issues certification and assurance to regulators and the public.

| Business process | What it produces |
|---|---|
| VS-07.1 Define Governance Frameworks and Policies | Governance charters and policies |
| VS-07.2 Establish Legal and Regulatory Compliance Mechanisms | Compliance procedures mapped to regulation |
| VS-07.3 Implement Data and Metadata Governance | Assigned roles + metadata/lineage processes |
| VS-07.4 Monitor Quality and Compliance Indicators | Quality & compliance dashboards |
| VS-07.5 Audit, Certify, and Report Compliance | Audit reports, certifications, assurance |
| VS-07.6 Update and Improve Governance Mechanisms | Revised policies and controls |

## VS-08.0 — Innovation and Methodological Development

**Domain:** Innovation (horizontal) · **GAMSO:** Capability Management · **Value:** continuous improvement / future-proofing.

VS-08 keeps the organization from standing still: it discovers, tests, and introduces new data sources, methods, tools, and technologies, connecting research, methodology, IT, and business users. It keeps innovation **controlled** so that only sound, documented, compliant methods reach production. It does not transform data — it improves the methods and tools the production streams use.

**Business processes**

- VS-08.1 Identify Innovation Needs and Opportunities
- VS-08.2 Conduct Research and Proof-of-Concepts
- VS-08.3 Evaluate Methodological Soundness and Feasibility
- VS-08.4 Develop / Document New Methodologies or Tools
- VS-08.5 Integrate Innovation into Production Environments
- VS-08.6 Promote Knowledge Sharing and Capability Building

**How the business processes work.** The pipeline begins by **identifying innovation needs and opportunities** (08.1) — scanning technology and methodology (AI, ML, new sources) and the chain's own improvement backlog — then runs **research and proofs-of-concept** (08.2) in limited scope. Promising results pass through **evaluation of methodological soundness and feasibility** (08.3), the gate that stops attractive-but-unsound ideas, and are then **developed and documented into methods or tools** (08.4) — standardized procedures and reference implementations ready to hand over. The defining step is **integrating innovation into production** (08.5): the governed transfer of a validated method into the relevant primary stream (after VS-07 approval, on VS-09 platforms). Finally it **promotes knowledge sharing and capability building** (08.6), disseminating guidance and growing staff competency — which surfaces the next round of needs.

**Interaction with the chain:** receives improvement needs from every primary stream (their continuous-improvement loops) and user-driven needs from VS-10; **delivers validated methods and tools into production** through the 08.5 transfer gate.

| Business process | What it produces |
|---|---|
| VS-08.1 Identify Innovation Needs and Opportunities | Prioritized innovation backlog |
| VS-08.2 Conduct Research and Proof-of-Concepts | Experiment / pilot results |
| VS-08.3 Evaluate Methodological Soundness and Feasibility | Soundness & feasibility assessment |
| VS-08.4 Develop / Document New Methodologies or Tools | Standardized method + reference implementation |
| VS-08.5 Integrate Innovation into Production Environments | Method/tool live in a production stream (governed transfer) |
| VS-08.6 Promote Knowledge Sharing and Capability Building | Disseminated guidance + trained staff |

## VS-09.0 — Infrastructure and Platform Enablement

**Domain:** Infrastructure (horizontal) · **GAMSO:** Capability Management + Corporate Support · **Value:** reliable enablement at scale.

VS-09 provides the technical and digital foundation every other stream runs on — environments, data platforms, tools, and integration services — keeping them secure, resilient, and compliant while flexible enough to adopt new technology. It is the business-layer view of providing the application and technology enablement the primary documents scoped out.

**Business processes**

- VS-09.1 Define Digital and Technical Requirements
- VS-09.2 Design Platform and Infrastructure Architecture
- VS-09.3 Provision and Configure Platforms
- VS-09.4 Enable Integration and Orchestration Services
- VS-09.5 Ensure Performance, Security, and Continuity
- VS-09.6 Evolve and Modernize the Technical Ecosystem

**How the business processes work.** The lifecycle begins by **defining digital and technical requirements** (09.1) from business capabilities and data volumes, feeding the **design of the platform and infrastructure architecture** (09.2) — blueprints for storage, processing, integration, and secure access. The architecture is realized by **provisioning and configuring platforms** (09.3) with governance, monitoring, and security controls, and by **enabling integration and orchestration services** (09.4) — the APIs, workflow engines, and the event interfaces the steady-state handovers rely on. Day to day it **ensures performance, security, and continuity** (09.5): monitoring, data protection, incident management, and disaster recovery. Finally it **evolves and modernizes the technical ecosystem** (09.6), adopting new technology (often from VS-08) and retiring the obsolete.

**Interaction with the chain:** provides environments, platforms, integration, and assured availability to all streams (including VS-06's portals/APIs and VS-08's sandboxes); receives requirements, capacity demand, and incidents; its security and continuity posture is governed by VS-07.

| Business process | What it produces |
|---|---|
| VS-09.1 Define Digital and Technical Requirements | Infrastructure requirements from business needs |
| VS-09.2 Design Platform and Infrastructure Architecture | Architecture blueprints |
| VS-09.3 Provision and Configure Platforms | Deployed, controlled environments |
| VS-09.4 Enable Integration and Orchestration Services | APIs, workflow/automation, event interfaces |
| VS-09.5 Ensure Performance, Security, and Continuity | Monitoring, security, availability, DR |
| VS-09.6 Evolve and Modernize the Technical Ecosystem | Modernization roadmap and adopted technology |

## VS-10.0 — Customer and Stakeholder Engagement

**Domain:** Engagement (horizontal) · **GAMSO:** Strategy & Leadership + Corporate Support · **Value:** relevance and public value.

VS-10 keeps the organization connected, relevant, and responsive — building mutual understanding and trust with users, data providers, partners, and policymakers. It is a continuous two-way dialogue: it does not move data, it moves **understanding** — needs in, communication and services out.

**Business processes**

- VS-10.1 Identify and Segment Stakeholders
- VS-10.2 Collect and Analyze User Needs
- VS-10.3 Define and Manage Service Portfolios
- VS-10.4 Deliver Services and Manage Relationships
- VS-10.5 Engage and Communicate with Stakeholders
- VS-10.6 Monitor Impact and Satisfaction

**How the business processes work.** The cycle begins by **identifying and segmenting stakeholders** (10.1) and **collecting and analyzing user needs** (10.2), translating them into data or service requirements. Those needs shape the **definition and management of service portfolios** (10.3) — catalogs of services and products aligned to strategy. Services reach users through **delivering services and managing relationships** (10.4) — support desks, account management, satisfaction monitoring — alongside **engaging and communicating with stakeholders** (10.5) via outreach and knowledge-sharing. Finally it **monitors impact and satisfaction** (10.6), measuring use and societal impact and feeding insight back into planning and innovation.

**Interaction with the chain:** bidirectional with VS-01 (the data providers it engages) and VS-06 (whose usage and feedback it receives); it routes user needs into design across the primary streams and into VS-08's innovation backlog.

| Business process | What it produces |
|---|---|
| VS-10.1 Identify and Segment Stakeholders | Stakeholder map and segments |
| VS-10.2 Collect and Analyze User Needs | Needs register / service requirements |
| VS-10.3 Define and Manage Service Portfolios | Service & product portfolio |
| VS-10.4 Deliver Services and Manage Relationships | Operating support & managed relationships |
| VS-10.5 Engage and Communicate with Stakeholders | Outreach, communication, awareness |
| VS-10.6 Monitor Impact and Satisfaction | Impact & satisfaction insight (fed back to the chain) |

## The Value Chain at a Glance

Use these two tables as a quick reference: the first summarizes the six production streams, the second the four supporting streams.

| VS | Domain | State in → out | Trigger out | Signature discipline |
|---|---|---|---|---|
| **01** | Acquisition & Ingestion | Source → #1 Raw | Raw Data Registered | Metadata & validation at ingestion |
| **02** | Standardization & Integration | #1 → #2 Standardized | Standardized Data Registered | No loss of content: map, reformat, annotate |
| **03** | Editing & Enrichment | #2 → #3 Processed | Processed Data Registered | Full traceability of every value change |
| **04** | Estimation & Modeling | #3 → #4 Statistics | Output Data Registered | Methodological transparency + accuracy + disclosure control on outputs |
| **05** | Product Composition | within #4 (→ approved) | Statistical Product Registered | Coherence & interpretability; approval before registration |
| **06** | Dissemination & Service Delivery | #4 → #5 Released → #6 | Statistics Released | Accessibility & trust; final disclosure-control gate |

The four supporting streams work differently — they have no state transition; they run horizontally and continuously:

| VS | Domain | GAMSO area | What it provides to the chain | Principles foregrounded |
|---|---|---|---|---|
| **07** | Governance & Compliance | Strategy & Leadership; Corporate Support | Frameworks, controls, assurance; enforces the data principles | P03, P04 (+ enforces P09/P10/P11) |
| **08** | Innovation & Methodological Development | Capability Management | Validated methods & tools transferred into production | P01, P05, P03, P04 |
| **09** | Infrastructure & Platform Enablement | Capability Management; Corporate Support | Platforms, environments, integration, continuity | P10, P06, P02, P05 |
| **10** | Customer & Stakeholder Engagement | Strategy & Leadership; Corporate Support | Understood needs, service portfolio, relationships, impact | P04, P08, P02 |

::: {.callout-note}
This overview summarizes the ten value streams. The full description of each value stream is part of this chapter: VS-01 is described above with the ten attributes (see *How each value stream is described*). VS-02 to VS-10 follow below in the earlier format, with Design, Implementation, Execution, and Management detail, diagrams, and boundary-interface tables; they will be converted to the ten attributes in a later version. Maturity checklists and end-to-end scenarios are part of the SAF Toolkit.
:::

## VS-02.0 Data Standardization and Integration

### Purpose and Scope

This document specifies the complete business layer for the **Standardization without loss of content** business domain, corresponding to the *VS-02.0 Data Standardization and Integration Value Stream*. It also covers 4 governance process types:

- **Design** — how the standardization pipeline is specified and planned (produces metadata)
- **Implementation** — how the pipeline is built, configured, and tested (produces the execution process)
- **Execution** — how raw data is operationally profiled, classified, harmonized, and registered (produces statistical data)
- **Management** — how the domain is monitored, quality-assessed, and improved (produces quality reports)

::: {.callout-warning title="Out of Scope"}
Application and Technology layer specifications are out of scope for this document. Content-level correction, imputation, and enrichment are out of scope — they belong to VS-03.0 Data Editing and Enrichment. Standardization aligns structure, format, classification, and semantics **without altering the informational content** of the data.
:::



::: {.callout-tip title="How to read this document"}
You do not need to read this document cover to cover — go to the section that matches your role:

- **Data collection manager / operations staff** → the **Execution** processes (what happens each production cycle).
- **Quality or compliance manager** → the **Management** processes (monitoring, quality, audit, improvement).
- **Methodologist / statistical designer** → the **Design** processes (requirements, methodology, rules).
- **System builder / IT** → the **Implementation** processes (building and testing the pipeline).
- **Manager wanting the big picture** → read the *Introduction and Strategic Context*, then jump to the *End-to-End Scenarios* at the end.
:::

*A note on numbering:* each `VS-0x.y` below is both a value stream stage (*what value* is added) and a business process (*how* it is done); the numbering maps one-to-one. See the key-concepts box above.



### Position in the Statistical Value Chain

VS-02.0 is the second primary value stream — it receives Raw Data from VS-01.0 and maps and reformats it into a structured, standardized asset that can flow smoothly into editing, analysis, and modeling. It is the "Harmonize & Integrate Information" orchestration stage that makes data from different sources work together — by aligning structure, format, and codes, **not** by changing the data's values.

```{mermaid}
%%| label: fig-1
%%| fig-cap: "Value Stream Context Map. VS-02.0 is highlighted as the standardization stage that bridges acquisition and editing in the primary value chain."
%%| fig-width: 6


flowchart TD
    subgraph primary["Primary Value Streams"]
        direction LR
        VS01["VS-01.0
        Data Acquisition
        & Ingestion"]
        VS02["**VS-02.0**
        Data Standardization
        & Integration"]:::highlight
        VS03["VS-03.0
        Data Editing
        & Enrichment"]
        VS04["VS-04.0
        Estimation, Analysis
        & Modeling"]
        VS05["VS-05.0
        Statistical Product
        Composition"]
        VS06["VS-06.0
        Dissemination
        & Service Delivery"]
        VS01 --> VS02 --> VS03 --> VS04 --> VS05 --> VS06
    end

    subgraph supporting["Supporting Value Streams"]
        VS07["VS-07.0
        Governance &
        Compliance"]
        VS08["VS-08.0
        Innovation &
        Methodology"]
        VS09["VS-09.0
        Infrastructure &
        Platform Enablement"]
        VS10["VS-10.0
        Customer &
        Stakeholder Engagement"]
    end

    supporting -.->|"enables"| primary

    classDef highlight fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
```

### Steady State Transition

VS-02.0 transitions data from **Steady State #1 (Raw Data)** — data under NSI custody in its original form — to **Steady State #2 (Standardized Data)** — data aligned to common structures, formats, classifications, and semantics, with direct identifiers removed, so that it is interoperable and comparable across sources, domains, and time.

```{mermaid}
%%| label: fig-2
%%| fig-cap: "Steady State Transition from Raw Data to Standardized Data through the standardization service at the domain boundary."
%%| fig-width: 6
flowchart LR
    subgraph upstream["Upstream Domain (VS-01.0)"]
        RD["Raw Data
        (State #1)"]
    end

    subgraph boundary["Standardization Boundary"]
        QG["Standardization Service
        (Profiling, Classification/Coding,
        Semantic Alignment, Conformance check)"]
    end

    subgraph internal["Standardized Domain (VS-02.0)"]
        SD["Standardized Data
        (State #2)"]
    end

    RD --> QG --> SD

    style internal fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
    style upstream fill:#7d7d7d,color:#fff,stroke:#1d4ed8,stroke-width:1px
    style boundary fill:#FFF,stroke-dasharray:5,5

```

::: {.callout-tip title='Conformance gate criteria (Examples)*'}
- Source codes mapped 1-to-1 to standard classifications via correspondence/lookup tables (e.g., NACE, ISCO, COICOP — the standard classifications of industries, occupations, and household expenditure), with the original value preserved
- Structure conforms to the target data model (fields, types, formats, cardinalities)
- Descriptive metadata harmonized — coherent definitions, units, reference periods, and quality descriptors recorded **as metadata**
- Structural and semantic validation routines passed
- Direct identifiers removed or pseudonymized per the privacy framework
- No data value has been changed, converted, or derived — only the representation (structure/format) is re-expressed, standard codes are added by 1-to-1 mapping, and metadata is attached
- Standardization metadata captured (source-to-target mappings, classification versions, mapping & format-coercion lineage)
:::

::: {.callout-note title="What 'content' means for the no-loss-of-content invariant"}
The no-loss-of-content invariant covers the **statistical and informational content** of the data — the records, observed values, and key measures, which the content-preservation checks verify are preserved unchanged (record counts and key business measures identical before and after). In VS-02 this is straightforward because the domain **never alters a value**: it only re-expresses the representation (structure/format), adds standard codes by deterministic 1-to-1 mapping, and attaches metadata. Anything that would change a value — unit or currency conversion, reference-period alignment, value reconciliation, derivation, or interpretive coding of free text — is **not** performed here; it belongs to VS-03 (Editing & Enrichment). The invariant does **not** cover direct identifiers, which are personal data rather than statistical content; these are removed or pseudonymized at this transition to satisfy privacy by design (SAF-P11). The distinction matters: **pseudonymization** replaces a direct identifier with a key that preserves the ability to link records, whereas **removal** deletes the identifier and does not preserve linkage. The content-preservation checks operate on statistical content, not on identifiers — so identifier handling never registers as content loss.
:::


### The Four-Process Governance Pattern

The Statistical Architecture Framework defines that each business domain operates through four distinct process types. This is not a linear sequence but a governance cycle where each process type produces a distinct output that feeds the others.


```{mermaid}
%%| label: fig-3
%%| fig-cap: "The Four-Process Governance Pattern. Each process type produces a distinct artefact class. The cycle closes when Management findings feed back into Design improvements."
%%| fig-width: 6
flowchart LR
    D["**Design**
    _provides metadata_

    Target data models, classification
    strategies, mapping rules, conformance criteria"]
    I["**Implement**
    _provides the execution process_

    Configured mapping engines, coding
    services, validation pipelines"]
    E["**Execute**
    _provides the statistical data_
    Standardized datasets, mapping
    lineage, conformance metadata"]
    M["**Manage**
    _provides quality reports_
    Conformance dashboards, classification
    quality scorecards, improvement recommendations"]

    D -->|"design artefacts
    guide building"| I
    I -->|"production-ready
    process"| E
    E -->|"data & process logs
    for assessment"| M
    M -->|"improvement
    feedback"| D

    style D fill:#7c3aed,color:#fff,stroke:#6d28d9
    style I fill:#2563eb,color:#fff,stroke:#1d4ed8
    style E fill:#059669,color:#fff,stroke:#047857
    style M fill:#d97706,color:#fff,stroke:#b45309
```




### Governing Principles

The following principles directly govern the VS-02.0 business domain:

| Principle | Statement | Application to VS-02.0 |
|---|---|---|
| **SAF-P01** | Actively participate in open source to maintain collective control over statistical processes | NSIs should contribute to open source communities for classification, coding, and mapping tooling (e.g., libraries for SDMX, the statistical data-exchange standard, or coding engines), ensuring collective control over critical standardization capabilities rather than vendor dependence. |
| **SAF-P07** | Implement loosely coupled processes and systems | The standardization domain must be independent from upstream acquisition and downstream editing. Standardized Data (State #2) serves as a decoupling interface — downstream consumers access standardized, classified data without knowledge of the original source structure. |
| **SAF-P08** | Data is shared property | Standardized data, once registered, is available to all authorized consumers. Standardization should not be duplicated across statistical products when the same standardized asset can serve multiple purposes. |
| **SAF-P09** | No data without metadata and classification | Standardization is where classification is applied as a first-class activity. Every standardized dataset carries source-to-target mappings, classification scheme versions, harmonized definitions, units, and a BIV classification (availability, integrity, confidentiality). The principle does not require raw inputs to *arrive* already classified — it requires that data **handed over from State #2 onward** carries the required metadata and classification. This domain is the principal fulfillment point of that obligation. |
| **SAF-P10** | Security By Design | Access controls, integrity verification, and audit logging are embedded in the standardization pipeline so that every mapping and format-coercion operation remains traceable and tamper-evident, not added as an afterthought. |
| **SAF-P11** | Privacy By Design | Removal or pseudonymization of direct identifiers is performed during standardization (the State #1 → State #2 transition), applying data minimization and purpose limitation by design rather than retrofitting privacy after data is processed. |

::: {.callout-note title="Cross-cutting principle application"}
Several principles cut across all four process types. SAF-P09 (no data without metadata and classification) is the defining principle of this domain: Design defines the target classifications and mappings, Execute applies and captures them, Manage assesses classification quality and closes remaining gaps. SAF-P11 (Privacy By Design) applies to Design (Section 3.5), Implementation (Section 4.3), and Execution (confirmed at registration, Section 5.5), where direct identifiers are removed or pseudonymized. SAF-P07 (loosely coupled) governs both the State #1 intake interface from VS-01.0 and the State #2 handover interface to VS-03.0.
:::

### Capability Foundations

VS-02.0 draws on the following SAF capabilities:

| Capability Group | Capabilities | Role in VS-02.0 |
|---|---|---|
| **1.1 Statistical design and build** | 1.1.2 Design statistics product, 1.1.3 Build statistics product | Design the target data models, classification strategies, and build the standardization pipeline |
| **2.1 Data management** | 2.1.1 Data lifecycle management, 2.1.2 Metadata management, 2.1.3 Statistical quality management, 2.1.4 Statistical register management | Manage data and metadata through standardization, harmonize semantics, assess conformance quality, align with reference registers |
| **3.2 Computerization and automation** | 3.2.1 Application development, 3.2.2 Functional management | Build and maintain mapping engines, coding services, and conformance validation pipelines |
| **3.3 Security and Privacy** | 3.3.1 Privacy management, 3.3.2 Security planning | Ensure direct-identifier removal and security by design across standardization processes |
| **4.1 Governance** | 4.1.1 Strategy and governance, 4.1.2 Policy and planning, 4.1.4 Improve management, 4.1.5 Accountability | Govern the domain, steward classification standards, plan improvements, report on compliance |

### Metadata Perspective

It is considered that metadata is an essential product of the Design phase and a critical concern of every other phase. In this domain, metadata — and classification in particular — is not a by-product but the central asset being created. The table below consolidates the metadata produced across all four process types, covering both data metadata (about the datasets) and process metadata or paradata (about how the process runs).

| Process Type | Data Metadata Produced | Process Metadata (Paradata) Produced |
|---|---|---|
| **Design** | Target data models, classification schemes, code lists, source-to-target mapping rules, conformance criteria, harmonized definitions | Design decisions log, classification version policy, review and approval records |
| **Implement** | Mapping configurations, coding-service parameters, validation rule parameters, catalog templates | Build log, test results, configuration change records, deployment approvals |
| **Execute** | Per-dataset source-to-target mappings, applied classification versions, mapping & format-coercion lineage, conformance scores, profiling statistics | Operator identity, timing, volumes, mapping coverage, unmatched-value counts, engine version |
| **Manage** | Conformance scores, classification quality assessments, coverage reports, lineage assessments, trend analyses | Conformance dashboards, classification quality trends, improvement decisions, audit findings |


## Business Roles and Actors



| Role                        | Process Orientation | Description                                                                                       |
|-----------------------------|---------------------|---------------------------------------------------------------------------------------------------|
| **Upstream Data Provider (VS-01.0)** | External (internal NSI) | Supplies Raw Data (State #1) and its provenance metadata to the standardization domain |
| **Standards Body**          | External            | Maintains classification and exchange standards the NSI conforms to (e.g., Eurostat, UNSD for NACE, ISCO, COICOP, SDMX) |
| **Data Architect**          | Design              | Designs the target data models, canonical schemas, and structural conformance rules               |
| **Classification Steward**  | Design              | Owns classification strategy, code lists, and the 1-to-1 correspondence/lookup tables from source codes to standards |
| **Metadata Architect**      | Design              | Designs harmonized definitions, semantic mappings, unit/period metadata, and the standardized metadata schema |
| **Data Engineer**           | Implementation      | Builds and configures profiling, mapping, and format-coercion components and the standardization pipeline |
| **System Configurator**     | Implementation      | Configures classification services, reference-data connections, and access controls               |
| **Test Manager**            | Implementation      | Plans and executes testing of the standardization pipeline (technical, conformance, integration)   |
| **Process Owner**           | Management          | Accountable for the end-to-end performance of the standardization domain                           |
| **Compliance Officer**      | Management          | Ensures privacy (identifier removal) and standards compliance, produces audit reports              |
| **Quality Manager**         | Management          | Monitors conformance KPIs, produces quality reports, and drives continuous improvement             |
| **Methodologist**           | Design              | Designs the mapping methodology and the cross-source harmonization of definitions and metadata     |
| **Data Quality Analyst**    | Execution           | Profiles data, assesses structural and semantic conformance, and logs unmapped values and exceptions |
| **Data Steward**            | Execution           | Registers standardized datasets, manages metadata entries, and applies access controls            |



## Design Processes — "provides metadata"

*Framework alignment: GSBPM Phases 1–2 — see [Framework Mappings](#vs-02-framework-mappings).*

The design phase produces the **metadata artefacts** that govern all subsequent phases — above all the target data models, classification schemes, and mapping rules. Without well-designed standards, execution produces inconsistent, incomparable data and management has no baseline to measure conformance against.

### Design Target Data Models and Schemas

The starting point of standardization is defining the canonical structure that all data must conform to. This sub-process specifies the target data model for Standardized Data (State #2): entities, fields, data types, formats, units of measure, cardinalities, and referential constraints. It establishes canonical representations for common concepts — dates, geographies, currencies, organizational and personal identifiers — so that data from surveys, registers, and external sources can be expressed consistently. The team also defines the structural conformance contract: what it means for a dataset to be structurally valid against the target model. Where multiple sources describe the same population, the integration model defines how they are aligned to a common key structure (e.g., a business or statistical unit register key), aligned with GSBPM 2.1.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define canonical target data model for Standardized Data (State #2) — entities, fields, types, formats, units | Target Data Model Specification | GSBPM 2.1 |
| Define canonical representations for common concepts (dates, geography, currency, identifiers) | Canonical Concept Catalog | GSBPM 2.1 |
| Define structural conformance contract and referential constraints | Structural Conformance Rules | GSBPM 2.5 |
| Define integration/linkage key structure for multi-source alignment | Integration Key Design | SAF 2.1.4 |

::: {.callout-tip title="**NSI Example — Business Statistics:**"}
A national statistical organization designing its business statistics data model defines the statistical business register identifier as the canonical linkage key, requires that each turnover figure carry its currency and reference-period basis as metadata (values are recorded as received, not converted), and specifies that economic activity is expressed in NACE Rev. 2 via a maintained correspondence table. The design produces the target schema against which survey returns, VAT register data, and structural business statistics are all aligned.
:::


### Design Classification Mapping Strategy

Once the target structure is set, the classification steward designs how **source codes are mapped one-to-one to standard classifications**. This sub-process selects the authoritative classifications and code lists the NSI conforms to — NACE, ISCO, COICOP, NUTS, SDMX code lists, and GSIM-aligned concepts — and defines the version policy (which version applies, how transitions between versions are handled). The mapping is **deterministic**: maintained correspondence/lookup tables translate a value that already carries a source code into the corresponding standard code, with the original value preserved. The design also specifies how **unmapped or uncoded values are handled** — they are flagged and passed to VS-03 (Editing & Enrichment), which performs any interpretive coding of free text. Reference and master data sources are identified so that mapping is anchored to authoritative registers, aligned with GSBPM 2.5 (Design processing and analysis).

::: {.callout-note}
Interpretive coding of free-text values (e.g., coding a written job title to ISCO) is **not** a VS-02 activity — it requires judgement that can change informational content and is therefore performed in VS-03. VS-02 only applies deterministic source-code → standard-code correspondences.
:::

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Select authoritative classifications and code lists (NACE, ISCO, COICOP, NUTS, SDMX, GSIM concepts) | Classification Standards Register | GSBPM 2.5 |
| Define classification version policy and transition handling | Classification Version Policy | SAF-P09 |
| Design deterministic source-code → standard-code correspondence/lookup tables (1-to-1) | Correspondence Table Set | GSBPM 2.5 |
| Define handling of unmapped/uncoded values (flag and route to VS-03) | Unmapped-Value Routing Rules | GSBPM 2.5 |
| Identify reference and master data sources for mapping | Reference Data Catalog | CSDA Reference Data |

::: {.callout-tip title="**NSI Example — Labour Statistics:**"}
The labour statistics team designs deterministic correspondence tables: source education codes from the Labour Force Survey map one-to-one to ISCED-2011, and source region codes map to NUTS-3. Free-text job titles are **not** coded here — they are flagged and handed to VS-03, where occupation is coded to ISCO-08. VS-02 only re-expresses values that already carry a source code.
:::

### Design Metadata and Semantic Harmonization Rules

This sub-process defines how descriptive metadata and semantics are harmonized so that data from different sources can be *understood* consistently — without changing any value. The team designs the harmonized concept and variable definitions, and the **metadata** that records each variable's unit of measure and reference-period basis (the unit/period is recorded, not converted). Semantic mapping rules link source variables to canonical concepts in the concept system, and quality descriptors (completeness, accuracy, confidentiality flags) are standardized. Where sources use differing definitions for the same concept (e.g., when "employee" is defined differently in a survey and an administrative register), the design specifies that the difference is **recorded as metadata and flagged for VS-03** — VS-02 does not adjust values to reconcile them. The metadata catalog structure for standardized artefacts is designed so that lineage from raw to standardized state is fully traceable — making active metadata a foundation for downstream automation, as emphasized by the CSDA Metadata Management capability.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define harmonized concept and variable definitions | Harmonized Concept System | GSBPM 2.2 |
| Define unit-of-measure and reference-period metadata to be recorded per variable (no conversion) | Unit & Reference-Period Metadata Standards | SAF-P09 |
| Design semantic mapping rules from source variables to canonical concepts | Semantic Mapping Rules | CSDA Metadata Mgmt |
| Design rules to record differing cross-source definitions as metadata and flag them for VS-03 | Definition-Difference Policy | SAF 2.1.4 |
| Design metadata catalog structure and lineage model for standardized artefacts | Catalog Registration Template | CSDA Metadata Mgmt |

### Design Conformance Validation Rules

Before any data is standardized, the acceptance criteria for "standardized" must be clearly defined. This sub-process establishes structural validation rules (field types, formats, value ranges, cardinalities, referential integrity against the target model), classification conformance rules (every mapped code belongs to the correct classification version, no orphan codes), and semantic conformance rules (units, definitions, and reference periods are correctly recorded as metadata against the harmonized standards). Coverage thresholds are agreed — maximum acceptable unmapped-value rate — and exception handling rules are designed to distinguish between outright rejection, conditional acceptance with conformance flags, and routing of unmapped values to VS-03. Crucially, validation rules also verify the **no-loss-of-content** invariant: every value is unchanged, and record counts and key business measures are identical before and after. The GAMSO Quality Management capability provides the overarching control framework.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define structural validation rules against the target model | Structural Validation Rule Set | GSBPM 2.5 |
| Define classification conformance rules (valid codes, correct version, no orphans) | Classification Conformance Rules | GSBPM 2.5 |
| Define semantic conformance rules (units, definitions, reference periods) | Semantic Conformance Rules | GSBPM 2.5 |
| Define no-loss-of-content checks (record/measure preservation across standardization) | Content-Preservation Checks | GAMSO QM |
| Design exception handling rules: rejection vs. conditional acceptance vs. manual review | Exception Handling Policy | GSBPM 2.5 |

### Design Standardization Registration and Privacy Framework

The final design sub-process ensures that standardized artefacts are correctly registered, traceable, and privacy-compliant. Each standardized dataset receives a BIV classification (Availability, Integrity, Confidentiality) per SAF-P09, and role-based access controls for the standardized data repository are designed in accordance with SAF-P10. The lineage model is designed so that every standardized field can be traced back to its raw source value and the mapping rule applied. Privacy protection follows SAF-P11: the standardization stage is where direct identifiers are removed or replaced with pseudonymous keys, so the design specifies which identifiers are dropped, which are pseudonymized, the pseudonymization method and key management, and data minimization rules. Audit logging requirements — what mapping & format-coercion events must be recorded — complete the design.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define BIV data classification for standardized datasets | Data Classification Policy | SAF-P09 |
| Design role-based access control for the standardized data repository | Access Control Design | SAF-P10 |
| Design lineage model: standardized field → raw source value → mapping rule | Lineage Model Specification | CSDA Traceability |
| Design identifier removal/pseudonymization: which identifiers, method, key management, minimization | Privacy & Pseudonymization Design | SAF-P11 |
| Design mapping & format-coercion audit logging requirements | Audit Logging Specification | SAF-P10 |

```{mermaid}
%%| label: fig-4
%%| fig-cap: "Design Process Decomposition. Raw data structure, framework and classification standards flow into five design sub-processes, producing metadata artefacts that govern Implementation, Execution, and Management."
%%| fig-width: 6
flowchart TB
    subgraph inputs["Inputs"]
        RM["Raw Data Model<br/><small>(State #1 schema)</small>"]
        FW["Framework Standards<br/><small>GSBPM · GAMSO · CSDA</small>"]
        CL["Classification Standards<br/><small>NACE · ISCO · COICOP · SDMX</small>"]
        LAW["Legal & Privacy"]
    end

    subgraph design["Design Sub-Processes"]
        D1["3.1 Target Data Models<br/>& Schemas"]
        D2["3.2 Classification<br/>Mapping Strategy"]
        D3["3.3 Metadata & Semantic<br/>Harmonization Rules"]
        D4["3.4 Conformance<br/>Validation Rules"]
        D5["3.5 Registration &<br/>Privacy Framework"]
    end

    subgraph outputs["Metadata Artefacts"]
        O1["Target Data Model"]
        O2["Correspondence Tables"]
        O3["Harmonized Concepts"]
        O4["Conformance Rule Set"]
        O5["Lineage & Privacy Design"]
    end

    RM --> D1
    CL --> D2
    FW -.->|inform| design
    LAW --> D5

    D1 --> D2 --> D3 --> D4 --> D5

    D1 --> O1
    D2 --> O2
    D3 --> O3
    D4 --> O4
    D5 --> O5

    outputs -->|govern| NEXT["Implementation (§4) · Execution (§5)<br/>measured by Management (§6)"]

    style design fill:#f5f3ff,stroke:#7c3aed
    style outputs fill:#ede9fe,stroke:#7c3aed
```

## Implementation Processes — "provides the execution process"

*Framework alignment: GSBPM Phase 3 (Build) — see [Framework Mappings](#vs-02-framework-mappings).*

The implementation phase takes the metadata artefacts from Design and **builds, configures, and tests** the production-ready standardization pipeline. Nothing runs operationally until this phase is complete.

### Build Profiling and Mapping Engines

This sub-process turns the target data model and mapping designs into operational tools. Profiling components are built to analyze incoming raw data structure — inferring types, detecting cardinalities, value distributions, and structural anomalies — so that the pipeline can report how far each source is from the target model. The mapping & format-coercion component is built or configured to apply the designed **value-preserving** operations: renaming, restructuring, type casting, reformatting (e.g., CSV→XML), and key alignment. It does **not** convert units, currencies, or reference periods — those are recorded as metadata and any conversion is performed in VS-03. The component is configured to be declarative and lineage-aware, capturing for each output field which input field and which rule produced it. All mapping logic is version-controlled in line with SAF-P10 so that any standardized record can be reproduced from raw data, following GSBPM 3.1.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build data profiling components (type inference, cardinality, distributions, anomalies) | Production-ready profiling module | GSBPM 3.1 |
| Build/configure the mapping & format-coercion component (rename, restructure, cast, reformat, align keys) | Configured mapping component | GSBPM 3.1 |
| Configure lineage capture for every mapping/coercion operation | Lineage-aware mapping modules | CSDA Traceability |
| Version-control all mapping & format-coercion logic | Versioned mapping repository | SAF-P10 |

::: {.callout-tip title="**NSI Example — Price Statistics:**"}
The implementation team builds a component that coerces heterogeneous retailer price feeds into the canonical price record structure — reshaping fields and casting types — and records each item's currency, unit (e.g., price-per-kilogram), and scrape timestamp **as metadata**. Prices are stored exactly as received. Converting currencies/units to a common basis and coding each product to its COICOP item require judgement and are performed in VS-03; VS-02 only re-structures and annotates. Lineage is captured so every standardized record links back to the exact raw scrape record.
:::

### Configure Classification Mapping Services

The designed correspondence tables are translated into automated mapping services in this sub-process. Deterministic lookup/correspondence tables are loaded and connected to authoritative reference data, so that a value already carrying a source code is translated one-to-one to the corresponding standard code, following GSBPM 3.2. Classification version control is configured so the correct version is applied and version transitions are managed. Values with no matching correspondence (and any free-text/uncoded values) are routed to VS-03 rather than coded here. Reference and master data connections are configured so mapping stays synchronized with authoritative registers.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Load correspondence/lookup tables for deterministic source-code → standard-code mapping | Configured mapping services | GSBPM 3.2 |
| Configure classification version control and transition handling | Version-controlled classifications | SAF-P09 |
| Configure routing of unmapped/uncoded values to VS-03 | Unmapped-value routing | GSBPM 3.4 |
| Configure reference/master data connections | Synchronized reference data | CSDA Reference Data |

### Build Conformance Validation Pipelines and Metadata Registration

This sub-process implements the conformance validation rules and the registration of standardized artefacts. Structural, classification, semantic, and content-preservation checks (Section 3.4) are implemented as automated validations that run on every standardized dataset. The metadata catalog entries are built from the designed model (Section 3.3), and automatic metadata propagation is configured so that mapping lineage, applied classification versions, harmonized definitions, and conformance scores flow into the catalog. Identifier removal/pseudonymization is implemented per the privacy design (Section 3.5). Event notifications are configured so that downstream consumers (VS-03.0) are alerted when standardized data is registered, and exception workflows route non-conforming data to manual review. As the CSDA emphasizes, active metadata — metadata that can drive standardization rules and downstream processing specifications — is the ultimate goal.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Implement conformance checks as automated validations (structural, classification, semantic, content-preservation) | Automated conformance pipeline | GSBPM 3.2 |
| Implement identifier removal/pseudonymization per privacy design | Pseudonymization component | SAF-P11 |
| Configure automatic metadata & lineage propagation into the catalog | Automated metadata pipelines | CSDA Metadata Mgmt |
| Configure "Standardized Data Registered" event for downstream consumers | Event publication | GSBPM 3.2 |
| Configure exception handling workflows | Non-conformance routing & review queues | GSBPM 3.4 |

### Test and Validate the Pipeline

Before the pipeline goes into production, it must be rigorously verified. Technical testing covers all individual components — profilers, mapping & format-coercion component, mapping services, validators, and catalog (GSBPM 3.5). Integration testing validates the end-to-end flow from raw data intake through mapping, validation, to catalog registration. A pilot run with real or synthetic data (GSBPM 3.6) verifies that source codes are correctly mapped one-to-one, mapping lineage is complete, conformance criteria are enforced, the no-loss-of-content invariant holds (every value unchanged; record counts and key measures preserved), unmapped values are correctly routed to VS-03, and identifier removal works as designed. Performance testing confirms the pipeline can handle expected volumes within processing windows. The phase concludes with finalization of the production system and documentation of operational procedures (GSBPM 3.7).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Technical testing of all individual components | Unit test reports | GSBPM 3.5 |
| Integration testing: end-to-end flow from raw intake to registration | Integration test report | GSBPM 3.5 |
| Pilot with real or synthetic data; verify lineage, no-loss-of-content, and unmapped-value routing | Pilot report, validated lineage | GSBPM 3.6 |
| Verify correspondence-table mappings against the source code lists | Mapping verification report | GSBPM 3.6 |
| Performance testing against expected volumes | Performance test report | GSBPM 3.6 |
| Finalize production system and document operational procedures | Operational Procedures Manual, Production-Ready Pipeline | GSBPM 3.7 |

```{mermaid}
%%| label: fig-5
%%| fig-cap: "Implementation Pipeline from design artefacts through build/configure/test to production-ready system."
%%| fig-width: 6
flowchart LR
    subgraph design_artefacts["Design Artefacts (from Section 3)"]
        DA1["Target Data Model\n& Schemas"]
        DA2["Classification\nMapping Strategy"]
        DA3["Harmonization\nRules"]
        DA4["Conformance\nValidation Rules"]
        DA5["Lineage &\nPrivacy Framework"]
    end

    subgraph build["Build & Configure"]
        B1["4.1 Build Profiling\n& Mapping Engines"]
        B2["4.2 Configure\nClassification\nMapping Services"]
        B3["4.3 Build Conformance\nValidation &\nRegistration"]
    end

    subgraph test["Test & Validate"]
        T1["4.4 Technical\nTesting"]
        T2["4.4 Pilot &\nMapping Verification"]
        T3["4.4 Performance\n& Lineage"]
    end

    subgraph output["Production-Ready"]
        PR["Operational\nStandardization\nPipeline"]
        OP["Operational\nProcedures"]
    end

    DA1 & DA3 --> B1
    DA2 --> B2
    DA4 & DA5 --> B3

    B1 & B2 & B3 --> T1 --> T2 --> T3
    T3 --> PR & OP

    PR -->|"ready for"| EXEC["Execution\n(Section 5)"]

    style build fill:#eff6ff,stroke:#2563eb
    style test fill:#dbeafe,stroke:#2563eb
```

## Execution Processes — "provides the statistical data"

*Framework alignment: the later GSBPM phases for this domain — see [Framework Mappings](#vs-02-framework-mappings).*

The execution phase runs the **designed and implemented pipeline** operationally for each production cycle. This corresponds to the five VS-02 value stream stages. In a mature steady state, much of the work has been pre-designed (Section 3) and pre-built (Section 4) — execution focuses on running the cycle, applying mappings and classifications, capturing lineage and conformance metadata, and ensuring conformance gates are passed without altering data content.

### Profile and Assess Data Structure

**Value created:** *A clear understanding of how far incoming raw data is from the target standard, so the right mapping and format coercion can be applied.*

When a "Raw Data Registered" event is received from VS-01.0, the standardization domain begins by profiling the incoming dataset. Per-cycle execution applies the profiling components (Section 4.1) to analyze structure, infer types, measure cardinalities and value distributions, and detect inconsistencies, missing fields, and structural anomalies relative to the target data model. The dataset is then compared against the target schema to produce a structure-gap assessment — which fields map directly, which require format coercion, which source codes have a standard correspondence, and which values are uncoded and must be routed to VS-03. Significant or unexpected structural deviations (e.g., a source that has changed its schema) trigger a return to the design process rather than ad-hoc adaptation during execution, applying GSBPM 5.1 in its recurrent form.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Profile incoming raw data: types, cardinalities, distributions, anomalies | Data Profiling Report | GSBPM 5.1 |
| Compare structure against the target data model | Structure-Gap Assessment | GSBPM 5.1 |
| Identify required format coercion and code mappings to apply | Mapping Plan (per dataset) | GSBPM 5.1 |
| Flag unexpected structural deviations for design review | Schema-change exception (if any) | GSBPM 5.1 |

::: {.callout-tip title="**NSI Example — Tax Register Intake:**"}
The quarterly corporate tax file (Raw Data registered by VS-01.0) is profiled on arrival: 47 fields detected, corporate identifier present at 99.8% coverage, economic activity supplied as the tax authority's internal code (which has a maintained correspondence to NACE), and turnover provided in thousands of euro. The structure-gap assessment flags the activity-code correspondence mapping and the format coercion of the XML as the VS-02 work; it records that turnover's unit basis ("thousands of EUR") must travel as metadata and that converting it to a common unit is a VS-03 activity.
:::

### Apply Standard Classifications and Formats

**Value created:** *Source codes re-expressed in shared, authoritative classifications and a common format so data is comparable across sources — with no value changed.*

This is the core standardization sub-process. The mapping & format-coercion component applies the designed **value-preserving** operations — renaming, restructuring, type casting, reformatting (e.g., CSV→XML), and key alignment — to bring the data into the target format. The mapping services then translate values that **already carry a source code** to the corresponding standard classification (NACE, ISCO, COICOP, NUTS, SDMX code lists) via deterministic correspondence/lookup tables, one-to-one, preserving the original value. Values that have no correspondence, or that are free text requiring interpretation, are **not** coded here — they are flagged and routed to VS-03. Throughout, the no-loss-of-content principle is enforced: only the representation changes and standard codes are added; the underlying information is preserved — aligned with GSBPM 5.2. Every applied mapping and classification version is recorded as lineage metadata.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Apply format coercion (rename, restructure, cast, reformat, align keys) | Format-coerced dataset (values unchanged) | GSBPM 5.1 |
| Map source codes to standard classifications via correspondence/lookup (1-to-1) | Standard-coded dataset (original preserved) | GSBPM 5.2 |
| Flag unmapped/uncoded and free-text values and route them to VS-03 | Unmapped-value handover list | GSBPM 5.2 |
| Capture applied mappings and classification versions as lineage | Mapping & classification lineage | SAF-P09 |

```{mermaid}
%%| label: fig-6
%%| fig-cap: "Classification Mapping Architecture. Values that already carry a source code are mapped one-to-one to standard classifications via correspondence/lookup tables, with the original preserved; unmapped and free-text values are routed to VS-03 for interpretive coding. No value is changed in VS-02."
%%| fig-width: 6
flowchart LR
    subgraph sources["Raw Data Inputs"]
        direction TB
        SV["Survey Data\n(source codes + free text)"]
        AD["Administrative Data\n(source codes)"]
        EM["Emerging Sources\n(mixed values)"]
    end

    subgraph mapping["Deterministic Mapping (1-to-1)"]
        L["Correspondence /\nLookup tables"]
    end

    subgraph target["Standard Output"]
        ST["Standard-coded Values\n(original preserved)"]
    end

    V3["VS-03\nEditing & Enrichment\n(interpretive coding)"]

    SV -->|"+ format coercion"| mapping
    AD -->|"+ format coercion"| mapping
    EM -->|"+ format coercion"| mapping

    L -->|"source code has\ncorrespondence"| ST
    L -.->|"unmapped / free text"| V3

    style sources fill:#ecfdf5,stroke:#059669
    style mapping fill:#f0fdf4,stroke:#059669
    style V3 fill:#fee2e2,stroke:#b91c1c
```


::: {.callout-tip title='**NSI Example — Labour Force Survey Standardization:**'}
The LFS returns are standardized in VS-02 by deterministic mapping only: source education codes map one-to-one to ISCED-2011 and source region codes map to NUTS-3 via correspondence tables, and the XML is coerced to the target schema. The 42,000 free-text occupation strings are **not** coded here — they are flagged and handed to VS-03, where occupation is coded to ISCO-08. No response value is altered — values are only re-expressed in standard codes where a deterministic correspondence exists.
:::


### Align Metadata and Semantics

**Value created:** *Coherent, shared meaning across datasets so the same concept means the same thing everywhere.*

Once structure and codes are standardized, the descriptive metadata and semantics are harmonized — at the **metadata level only, without changing any value**. Source variables are linked to canonical concepts in the concept system; each variable's unit of measure and reference-period basis are **recorded as metadata** against the standard conventions (not converted); and where sources use differing definitions for the same concept (e.g., two sources defining "employee" differently), the difference is **recorded as metadata and flagged for VS-03** rather than reconciled by adjusting values. Quality descriptors (completeness, accuracy, confidentiality flags) are standardized and attached. The harmonized metadata is bound to the dataset so that downstream consumers receive both the standardized data and the coherent semantics needed to interpret it, aligned with GSBPM 5.1 and the CSDA Metadata Management capability.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Link source variables to canonical concepts | Concept-aligned variables | GSBPM 5.1 |
| Record unit-of-measure and reference-period basis as metadata (no conversion) | Unit & period metadata | SAF-P09 |
| Record differing cross-source definitions as metadata and flag them for VS-03 | Definition-difference record | SAF 2.1.4 |
| Standardize and attach quality descriptors | Harmonized quality metadata | CSDA Metadata Mgmt |

::: {.callout-tip title="**NSI Example — Multi-Source Business Statistics:**"}
Turnover arrives from the structural business survey, the VAT register, and a commercial dataset. VS-02 links each turnover variable to the canonical concept and **records** each source's currency, unit, and reference-period basis as metadata — noting, for instance, that the VAT register reports on a fiscal-year basis and the survey on a calendar-year basis. VS-02 does **not** adjust the values to a common basis; the period and unit differences are carried as metadata and the alignment/conversion is performed downstream in VS-03, keeping the difference transparent and the original values intact.
:::

### Validate Structural and Semantic Conformance

**Value created:** *Confidence that the standardized data conforms to standards and that no content was lost in standardization.*

Before standardized data can be accepted, it must pass the conformance gates. The validation process runs the automated checks from Section 3.4: structural validation against the target model (types, formats, ranges, cardinalities, referential integrity), classification conformance (every mapped code belongs to the correct classification version, no orphan codes, mapping coverage above the threshold), and semantic conformance (units, definitions, and reference periods are correctly recorded as metadata against the harmonized standards). Critically, content-preservation checks verify the no-loss-of-content invariant — every value is unchanged, and record counts and key business measures are identical before and after. A conformance assessment is produced, with a structural score, mapping coverage rate, and semantic conformance rating. Every result, exception, and decision is logged in a mapping & format-coercion audit trail capturing both data metadata (what was validated, what passed) and process metadata (who validated, when, which rule and engine version). The outcome is one of two business events: *Standardization Conformed* (proceed to registration) or *Standardization Non-Conformant* (trigger exception handling — re-map, route unmapped values to VS-03, or accept conditionally with a conformance flag).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Validate structure against the target model | Structural validation result | GSBPM 5.3 |
| Validate classification conformance (valid codes, correct version, coverage) | Classification conformance result | GSBPM 5.3 |
| Validate semantic conformance (units, definitions, reference periods) | Semantic conformance result | GSBPM 5.3 |
| Run no-loss-of-content checks (record/measure preservation) | Content-preservation result | GAMSO QM |
| Create audit trail: log all conformance results, exceptions, and decisions | Audit trail record | GAMSO QM |

::: {.callout-important}
**Boundary:** NO value is changed at this stage. Standardization re-expresses structure and format, adds standard codes by 1-to-1 mapping, and attaches metadata — nothing more. The following are explicitly the responsibility of **VS-03.0 Data Editing and Enrichment**, not VS-02: content correction, imputation, enrichment, **unit and currency conversion, reference-period alignment, value reconciliation across sources, derivation of new variables, and interpretive coding of free text**.
:::

::: {.callout-tip title="**NSI Example — Price Data Conformance:**"}
The standardized daily price dataset is validated: all 11,875 records conform structurally to the canonical price record, every product whose source code has a COICOP correspondence is mapped (the rest are flagged for VS-03), each price carries its currency and unit as metadata with the value left exactly as received, and the record count and observed price points match the raw scrape exactly (no-loss-of-content confirmed). Result: Standardization Conformed. All results logged with rule version, engine version, and operator ID.
:::

### Register Standardized Artefacts

**Value created:** *Secure, organized, and traceable storage of standardized data, discoverable by downstream consumers.*

The final execution sub-process persists conformant standardized data and makes it discoverable to the rest of the statistical system. Each standardized dataset version receives a unique persistent identifier (URI/UUID) and is stored in the standardized data repository, in line with SAF-P07's principle of loose coupling from downstream processing. Identifier removal/pseudonymization is confirmed applied per the privacy framework (SAF-P11). Metadata is registered in the catalog per SAF-P09: each dataset is linked to its source-to-target mapping lineage, applied classification scheme versions, harmonized concept and quality metadata, and conformance assessment results. Full lineage is recorded — Raw Data (State #1) to Standardized Data (State #2), traceable to the originating source — and access permissions are applied per the designed framework (Section 3.5, SAF-P10). The sub-process concludes by publishing a "Standardized Data Registered" event, notifying downstream VS-03.0 that new standardized data is available for editing and enrichment.

**Output:** **Standardized Data (Steady State #2)** — the official handover artefact to the rest of the statistical value chain.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Assign unique persistent identifier (URI/UUID) to the standardized dataset version | Dataset ID | GSBPM 5.1 |
| Persist data in the standardized data repository | Stored standardized artefact | SAF-P07 |
| Confirm identifier removal/pseudonymization applied | Privacy-compliant dataset | SAF-P11 |
| Register metadata: mapping lineage, classification versions, harmonized concepts, conformance, lineage | Catalog registration | SAF-P09 |
| Apply access permissions per designed framework | Access-controlled dataset | SAF-P10 |
| Publish "Standardized Data Registered" event to notify VS-03.0 | Event notification | SAF-P07 |

```{mermaid}
%%| label: fig-7
%%| fig-cap: "Standardized Data Artefact Structure. Reading guide: each box is a type of record with its fields; a connecting line means the records are linked. Each standardized artefact is linked to its mapping lineage, applied classifications, conformance assessment, and privacy/access classification."
%%| fig-width: 6
erDiagram
    STANDARDIZED_DATA_ARTEFACT {
        string dataset_id PK "Unique persistent URI/UUID"
        string dataset_version "Version identifier"
        string target_model_version "Canonical model version applied"
        string reference_period_basis "Reference-period basis (metadata, not converted)"
        datetime registration_timestamp "When registered in catalog"
    }
    MAPPING_LINEAGE {
        string source_dataset_id "Raw Data (State #1) source ID"
        string mapping_ruleset_version "Mapping & format-coercion ruleset version"
        string engine_version "Standardization engine version"
        string mapping_log_ref "Field-level lineage reference"
    }
    CLASSIFICATION_RECORD {
        string classification_scheme "NACE/ISCO/COICOP/NUTS/etc"
        string scheme_version "Classification version applied"
        float mapping_coverage "Percentage of source codes mapped 1-to-1"
        int unmatched_values "Count routed to VS-03 (unmapped/free text)"
        int orphan_codes "Count of non-conforming codes"
    }
    CONFORMANCE_ASSESSMENT {
        float structural_score "Structural conformance %"
        float mapping_coverage "Mapped-code coverage %"
        string semantic_rating "Pass/Conditional/Fail"
        boolean content_preserved "No-loss-of-content verified (no value changed)"
        int conformance_errors "Count of conformance issues"
    }
    PRIVACY_RECORD {
        string identifiers_removed "Direct identifiers dropped"
        string pseudonymization_method "Method applied"
        string biv_classification "Availability/Integrity/Confidentiality"
        string access_level "Public/Internal/Restricted/Secret"
    }

    STANDARDIZED_DATA_ARTEFACT ||--|| MAPPING_LINEAGE : "derived via"
    STANDARDIZED_DATA_ARTEFACT ||--|| CLASSIFICATION_RECORD : "classified by"
    STANDARDIZED_DATA_ARTEFACT ||--|| CONFORMANCE_ASSESSMENT : "has conformance record"
    STANDARDIZED_DATA_ARTEFACT ||--|| PRIVACY_RECORD : "protected by"
```

## Management Processes — "provides quality reports"

*Framework alignment: GSBPM overarching Quality/Metadata Management — see [Framework Mappings](#vs-02-framework-mappings).*

The management phase runs **alongside and after** execution. It monitors the standardization domain's performance, assesses the conformance and classification quality of standardized data, ensures compliance, and feeds improvement recommendations back into the design phase — closing the governance cycle.

### Monitor Process Performance

Operational performance of the standardization domain must be tracked systematically across production cycles. The process owner and quality manager collect and aggregate key performance indicators, monitor throughput against processing windows, and track paradata — who performed each step, when, how long it took, what engine and classification versions were used, what exceptions occurred. This information feeds process performance dashboards that give the process owner a real-time view of domain health, aligned with the GAMSO Quality Management capability for monitoring performance across the production lifecycle.

**Key Performance Indicators (KPIs):**

| KPI | Description | Measurement |
|---|---|---|
| Mapping coverage | Percentage of source codes mapped 1-to-1 to a valid standard code | Per dataset, per classification |
| Unmapped-value rate | Percentage of values with no correspondence, routed to VS-03 | Per source, per cycle |
| Conformance pass rate | Percentage of datasets passing conformance on first run | Per source, per cycle |
| Format-conformance rate | Percentage of records conforming to the target structure/format | Per dataset, per cycle |
| Processing time | Duration from raw intake to standardized registration | Per dataset, per cycle |
| Re-mapping rate | Frequency of datasets returned for re-mapping or design change | Per source, per cycle |

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Collect and aggregate KPIs per production cycle | Process Performance Dashboard | GAMSO QM |
| Monitor throughput against processing windows | Throughput Report | GAMSO QM |
| Track paradata: operator, timing, engine/classification versions, exceptions | Paradata Records | GAMSO QM |
| Generate process performance dashboards | Dashboard for Process Owner | GAMSO QM |

### Assess Standardization Quality

Beyond process performance, the quality of the standardized data itself must be evaluated against the criteria established in the design phase. Each standardized dataset is assessed across multiple quality dimensions: mapping completeness (proportion of source codes successfully mapped 1-to-1, unmapped-value rate routed to VS-03), classification conformance (no orphan codes, correct version), structural and format conformance (alignment with the target model), metadata completeness (units, reference-period bases, definitions correctly recorded), and content preservation (confirmation that no value was changed and record counts/key measures are identical). Results are compared against the designed quality criteria from Section 3.4. Quality indicators are produced per dataset, per source, and per production cycle, and quality trends are tracked to detect deteriorating sources, growing unmapped-value rates, or classification version issues. This aligns with the CSDA Data Quality capability and SAF Capability 2.1.3 for statistical quality management.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Assess mapping completeness and unmapped-value rate | Mapping Completeness Report (per cycle) | SAF 2.1.3 |
| Assess classification conformance and orphan-code rate | Conformance & Orphan-Code Report | CSDA Data Quality |
| Assess structural/format conformance, metadata completeness, and content preservation | Conformance Quality Report | SAF 2.1.3 |
| Identify quality trends across sources, classifications, and cycles | Quality Trend Analysis | SAF 2.1.3 |

### Manage Classification and Metadata Lifecycle

The classification standards and metadata ecosystem supporting standardization must remain complete, accurate, and current. This sub-process governs the lifecycle of classification versions — adopting new versions (e.g., a NACE or COICOP revision), managing transition periods, and maintaining the mapping tables and correspondence tables between versions. It verifies metadata completeness — that every standardized dataset carries full mapping lineage, classification versions, and harmonized concepts as an SAF-P09 compliance check — and maintains the concept system, code lists, and reference data so mapping stays anchored to authoritative sources. Metadata lineage from raw through standardization to standardized state is tracked, and reconciliation across systems ensures catalog entries match stored artefacts. As the CSDA emphasizes, active, well-managed metadata is what makes standardized data reusable and downstream automation possible.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Govern classification version lifecycle and correspondence tables | Classification Version & Correspondence Register | SAF-P09 |
| Verify metadata completeness for all standardized datasets | Metadata Quality Report | SAF-P09 |
| Maintain concept system, code lists, and reference data | Reference Data Maintenance Log | CSDA Metadata Mgmt |
| Track metadata lineage from raw through standardization to standardized state | Metadata Lineage Audit | CSDA Traceability |
| Reconcile metadata across systems | Catalog-artefact reconciliation | SAF-P09 |

### Audit and Compliance Reporting

This sub-process produces the evidence that the standardization domain operates within legal, regulatory, and organizational requirements. Audit trail reports demonstrate full traceability of every standardized value from raw source through the mapping rules applied — supporting reproducibility and content-preservation assurance. Privacy compliance reporting covers identifier removal/pseudonymization, confirming that direct identifiers have been dropped or replaced at the State #1 → State #2 transition per SAF-P11, and that data minimization has been applied. Standards compliance reporting confirms conformance to the adopted classifications and exchange standards (e.g., SDMX), and security compliance reporting verifies that designed access controls and audit logging have been applied. These reports satisfy the SAF Capability 4.1.5 (Accountability) obligation and feed into VS-07.0 Governance and Compliance.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Produce audit trail reports: full lineage from raw value to standardized value | Audit Trail Summary | SAF 4.1.5 |
| Report on privacy compliance: identifier removal/pseudonymization, minimization | Privacy Compliance Record | SAF-P11 |
| Report on standards compliance (classifications, SDMX exchange) | Standards Compliance Report | SAF 4.1.5 |
| Report on security compliance: measures applied, breaches, incidents | Compliance Report (per cycle) | SAF-P10 |

### Continuous Improvement

The final management sub-process closes the governance loop by analyzing performance and quality data to identify and drive improvements. Quality trends across production cycles are examined: is mapping coverage improving, is the unmapped-value rate falling, are conformance pass rates rising, is the re-mapping rate decreasing? Improvement opportunities are identified — extending and maintaining correspondence tables to raise coverage, refining mappings that generate orphan codes, adopting new classification versions, and simplifying conformance rules that generate false positives. Where recurring unmapped values point to a source that needs interpretive coding, that need is communicated to VS-03 rather than absorbed into VS-02. These improvement recommendations are fed back to the design processes (Section 3), prioritized based on impact and feasibility, and tracked through subsequent design-implement-execute cycles. This is the SAF Capability 4.1.4 (Improve management) in action, and it connects to the GAMSO concept of transferring mature capabilities from innovation into production.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Analyze quality trends across production cycles | Improvement Recommendations Report | SAF 4.1.4 |
| Identify improvement opportunities: correspondence-table extension, mapping refinement, version adoption | Updated Design Inputs | SAF 4.1.4 |
| Feed recommendations back to design processes (Section 3) | Design feedback (closing the governance loop) | SAF 4.1.4 |
| Prioritize improvements based on impact and feasibility | Improvement Tracking Log | GAMSO Capability Mgmt |
| Track implementation of accepted improvements | Improvement Tracking Log | GAMSO Capability Mgmt |

```{mermaid}
%%| label: fig-8
%%| fig-cap: "Management Feedback Loop. Execution data flows through monitoring, quality assessment, classification/metadata management, and audit processes. Continuous improvement feeds recommendations back to Design, closing the governance cycle."
%%| fig-width: 6
flowchart TD
    E["Execution\n(Section 5)<br/><em>data + paradata</em>"]

    M1["6.1 Monitor<br/>Process Performance<br/><em>KPIs, throughput</em>"]
    M2["6.2 Assess<br/>Standardization Quality<br/><em>mapping coverage</em>"]
    M3["6.3 Manage Classification<br/>& Metadata Lifecycle<br/><em>versions, reference data</em>"]
    M4["6.4 Audit &<br/>Compliance Reporting<br/><em>lineage, privacy</em>"]
    M5["6.5 Continuous<br/>Improvement<br/><em>recommendations</em>"]

    D["Design<br/>(Section 3)<br/><em>updated rules & classifications</em>"]

    E --> M1
    E --> M2
    M1 --> M2
    M2 --> M3
    M3 --> M4
    M4 --> M5
    M5 -->|"feedback loop"| D

    M1 -->|"dashboards"| PO["Process Owner"]
    M2 -->|"quality reports"| QM["Quality Manager"]
    M4 -->|"compliance reports"| VS07["VS-07.0\nGovernance"]

    style E fill:#ecfdf5,stroke:#059669
    style D fill:#f5f3ff,stroke:#7c3aed
    style M5 fill:#fef3c7,stroke:#d97706
```

## Business Services and Interfaces

The VS-02.0 business domain exposes the following services:

| Service | Direction | Consumers | Mapped Processes |
|---|---|---|---|
| **Standardization Service** | Internal (VS-01.0 → NSI) | Raw data consumers, standardization teams | 5.1 Profile, 5.2 Apply Classifications |
| **Classification Mapping Service** | Internal | Standardization teams, methodologists, other domains needing code mapping | 5.2 Apply Standard Classifications |
| **Semantic Harmonization Service** | Internal | Metadata architects, downstream analysts | 5.3 Align Metadata and Semantics |
| **Conformance Validation Service** | Internal | Process owners, quality managers | 5.4 Validate Conformance |
| **Standardized Data Provisioning Service** | Internal (NSI → VS-03.0) | Editing & enrichment teams, data analysts | 5.5 Register Standardized Artefacts |
| **Classification Catalog Service** | Internal | All data consumers across the NSI | 6.3 Manage Classification & Metadata Lifecycle |
| **Design and Methodology Service** | Internal | Methodologists, data architects, classification stewards | 3.1–3.5 All design processes |

**Interface specifications:**

- **Standardized Data Provisioning Service** interface: event-driven notification ("Standardized Data Registered") + catalog query API for downstream consumers to discover and access standardized datasets and their lineage
- **Classification Mapping Service** interface: mapping API (source code → standard code via deterministic correspondence), SDMX-compliant code list exchange, correspondence-table lookup
- **Classification Catalog Service** interface: search/browse API for classifications, code lists, and concept definitions, with SDMX-compliant metadata exchange

### Boundary Interface Specifications

The domain is loosely coupled (SAF-P07) to its neighbors through two steady-state interfaces. Specifying each boundary explicitly — the handover artefact, the metadata it must carry, the event that triggers it, and where responsibility transfers — makes the loose-coupling contract concrete and testable.

| Boundary | Handover Artefact | Required Metadata | Trigger Event | Responsibility Transfer |
|---|---|---|---|---|
| **VS-01.0 → VS-02.0** (intake) | Raw Data (State #1) | Provenance, source, collection method, receipt timestamp, file hash, agreement reference, BIV classification | "Raw Data Registered" event | VS-01.0 retains custody of the raw artefact; VS-02.0 assumes responsibility for standardization on event receipt |
| **VS-02.0 → VS-03.0** (handover) | Standardized Data (State #2) | Source-to-target mapping lineage, applied classification scheme versions, recorded unit/currency/reference-period bases, list of unmapped/uncoded values for VS-03 to code, definition-difference records, conformance assessment, pseudonymization record, BIV classification | "Standardized Data Registered" event | VS-02.0 retains custody of the standardized artefact; VS-03.0 assumes responsibility for editing & enrichment — including any value conversion, interpretive coding, and reconciliation — on event receipt |

Each interface exchanges a registered, immutable steady-state artefact plus its metadata — never internal working data — so neither side needs knowledge of the other's internal processing.

## Business Objects and Data Flow

```{mermaid}
%%| label: fig-9
%%| fig-cap: "Business Object Lifecycle across all four process types. Design objects govern implementation, which produces the pipeline that standardizes execution objects, which are assessed by management objects, which feed back to design."
%%| fig-width: 6
flowchart TB
    design["🔷 Design Artefacts<br/><small>Target Model · Classification Strategy<br/>Harmonization Rules · Conformance Rules · Privacy Design</small>"]
    implement["🔧 Implementation Assets<br/><small>Mapping & Format-Coercion · Mapping Services<br/>Conformance Pipeline · Catalog Config</small>"]
    execute["⚡ Execution Objects"]
    manage["📊 Management Reports"]

    design -->|"govern building"| implement
    implement -->|"produces pipeline<br/>that processes"| execute
    execute -->|"assessed by"| manage
    manage -->|"feeds back to"| design

    subgraph execute_detail [" "]
        direction LR
        RD["Raw Data<br/>(State #1)"]:::bo -->|"standardized as"| SD["Standardized Data<br/>(State #2)"]:::bo
    end

    execute --> execute_detail
    RD -->|generates| logs["Mapping Lineage · Conformance · Audit"]

    classDef bo fill:#fbbf24,stroke:#b45309,color:#000
    style design fill:#f5f3ff,stroke:#7c3aed
    style implement fill:#dbeafe,stroke:#2563eb
    style execute fill:#fef9c3,stroke:#b45309
    style manage fill:#dcfce7,stroke:#16a34a
    style execute_detail fill:none,stroke:none
    style logs fill:#fff,stroke:#888,stroke-dasharray: 5 5
```


## Business Events

```{mermaid}
%%| label: fig-10
%%| fig-cap: "Event-Driven Choreography between the upstream domain (VS-01.0) and NSI teams, showing events across the Design → Implement → Execute → Manage cycle. The management phase closes the loop by feeding improvements back to design."
%%| fig-width: 6

sequenceDiagram
    participant US as Upstream (VS-01.0)
    participant NSI as NSI Teams
    participant PM as Process Mgmt

    rect rgb(245, 243, 255)
    Note over NSI: Design Phase
    NSI->>NSI: Define target model, classification strategy,<br/>harmonization & conformance rules
    NSI-->>NSI: Design Artefacts Published
    end

    rect rgb(239, 246, 255)
    Note over NSI: Implementation Phase
    NSI->>NSI: Build mapping & format-coercion, mapping services,<br/>conformance pipeline & catalog
    NSI-->>NSI: Pipeline Production-Ready
    end

    rect rgb(236, 253, 245)
    Note over NSI,US: Execution Phase (per cycle)
    US-->>NSI: Raw Data Registered event
    NSI->>NSI: Profile & assess structure
    NSI->>NSI: Map codes 1-to-1 & coerce format; record unit/period metadata

    NSI->>NSI: Validate structural & semantic conformance

    alt Conformance Passed
        NSI->>NSI: Assign ID, store standardized data,<br/>register lineage & metadata
        NSI-->>NSI: Standardized Data Registered event
    else Conformance Failed
        NSI->>NSI: Re-map / route unmapped values to VS-03
    end
    end

    rect rgb(254, 243, 199)
    Note over PM: Management Phase
    PM->>PM: Monitor KPIs, assess mapping quality,<br/>produce compliance reports
    PM-->>NSI: Improvement Recommendations
    end
```

<a id="vs-02-framework-mappings"></a>

## Framework Mappings

This reference table maps each process group of this document to the international frameworks (GSBPM, GAMSO, CSDA) and the SAF capability model. It is intended for architects and auditors; the narrative sections above do not depend on it.

| Process group | GSBPM | GAMSO | CSDA | SAF Capabilities |
|---|---|---|---|---|
| **Design** | Phase 1 (Specify Needs), Phase 2 (Design: 2.1–2.5) | Production (design activities), Capability Management | Data Governance, Metadata Management, Reference & Master Data | 1.1.2 Design statistics product, 2.1.2 Metadata management, 2.1.4 Statistical register management |
| **Implementation** | Phase 3 (Build: 3.1–3.7) | Capability Management | Data Integration (setup), Data Governance (configuration) | 1.1.3 Build statistics product, 3.2.1 Application development, 3.2.2 Functional management |
| **Execution** | Phase 5 (Process: 5.1 Integrate, 5.2 Classify & code, 5.3 Review & validate) | Production (execution) | Data Integration (execution) | 2.1.2 Metadata management, 2.1.4 Statistical register management |
| **Management** | Overarching processes (Quality Management, Metadata Management) | Corporate Support (Quality Management, Data Management, Metadata Management), Capability Management (improvement) | Data Quality, Data Governance, Traceability | 2.1.3 Statistical quality management, 4.1.4 Improve management, 4.1.5 Accountability |

## Applying This to Your NSI

### Maturity Assessment Checklist

Use this checklist to assess your NSI's maturity across all four process types — not just execution.

**Design Maturity**

- [ ] Do we have a documented canonical target data model for standardized data?
- [ ] Do we have a formal classification mapping strategy (deterministic correspondence tables) with an explicit version policy?
- [ ] Do we have harmonized concept and variable definitions, and rules to record cross-source definition differences as metadata (flagged for VS-03)?
- [ ] Do we have explicit structural, classification, and semantic conformance rules documented before standardization begins?
- [ ] Do we have a defined identifier-removal/pseudonymization design for the State #1 → State #2 transition?

**Implementation Maturity**

- [ ] Are our mapping and format-coercion rules built from design specifications (not ad-hoc scripts), and value-preserving?
- [ ] Are mapping services deterministic, with unmapped/free-text values routed to VS-03 rather than coded here?
- [ ] Is conformance validation implemented as automated checks, including a no-loss-of-content (no value changed) check?
- [ ] Is lineage capture automated for every mapping and format-coercion operation?
- [ ] Do we have a formal testing process (technical, pilot, correspondence-mapping verification) before going to production?

**Execution Maturity**

- [ ] Do we profile incoming raw data and produce a structure-gap assessment each cycle?
- [ ] Do we map source codes to standards 1-to-1, capturing the version applied and preserving the original?
- [ ] Do we record unit/currency/reference-period bases and definition differences as metadata (without converting values)?
- [ ] Do we validate structural and semantic conformance before accepting standardized data?
- [ ] Do we register every standardized dataset with full mapping lineage to its raw source?

**Management Maturity**

- [ ] Do we track KPIs (mapping coverage, unmapped-value rate, conformance pass rate) across cycles?
- [ ] Do we assess mapping completeness and orphan-code rate?
- [ ] Do we govern classification version lifecycles and correspondence tables?
- [ ] Do we produce audit, privacy, and standards-compliance reports?
- [ ] Do we have a formal improvement process that feeds back into design (e.g., correspondence-table extension)?

### End-to-End Scenarios

Each scenario walks through **all four process types**, demonstrating how the governance pattern works in practice.

#### Scenario A: Labour Force Survey (Survey, Deterministic Mapping)

**Design Phase:** Data architects define the canonical LFS data model — person and household entities keyed to a pseudonymous personal identifier, with occupation, education, employment status, and region as core variables. Classification stewards adopt ISCED-2011 for education and NUTS-3 for region and build deterministic correspondence tables from the survey's source education and region codes to those standards; they also define the version policy. The design records that the survey's employment-status definition differs from the harmonized ILO definition — this difference is captured as metadata and flagged for VS-03, not reconciled here — and that free-text occupation strings are **not** coded in VS-02 but handed to VS-03 for ISCO-08 coding. The privacy design specifies that the direct personal identifier is replaced with a pseudonymous key at standardization.

**Implementation Phase:** Data engineers build the mapping & format-coercion component that restructures raw survey returns into the canonical model and casts types, and configure the ISCED and NUTS-3 correspondence-table lookups. The conformance pipeline is configured with structural, classification, semantic, and no-loss-of-content checks, and the pseudonymization component is implemented. The pipeline is tested on a 2,000-record synthetic sample; correspondence mappings are verified against the source code lists (100% of source codes resolve), and the routing of free-text occupation to VS-03 is confirmed.

**Execution Phase:** For cycle Q3-2026, a Raw Data Registered event arrives for 42,000 LFS returns. Profiling confirms the expected structure. The component coerces the format and maps source education codes 1-to-1 to ISCED-2011 and source region codes to NUTS-3; the 42,000 free-text occupation strings are flagged and passed to VS-03 for coding. The employment-status definition difference is recorded as metadata, the personal identifier is pseudonymized, and conformance validation passes — including the no-loss-of-content check (42,000 records, no value changed). The standardized dataset is registered with full lineage, and a Standardized Data Registered event notifies VS-03.0.

**Management Phase:** Mapping coverage for education and region is 99.9%, with 4 orphan source codes investigated and corrected in the correspondence table. The unmapped-value rate (free-text occupation routed to VS-03) is as expected. Conformance pass rate is 100% on first run. Improvement recommendations: extend the region correspondence table to cover two newly created NUTS-3 codes; confirm with VS-03 that occupation coding volumes are within capacity. Recommendations are fed back to design for the next cycle.

#### Scenario B: Tax Register to Business Statistics (Multi-Source Integration)

**Design Phase:** Data architects define the canonical business statistics model keyed to the statistical business register (SBR) identifier, with turnover, employment, and economic activity as core measures. Classification stewards adopt NACE Rev. 2 for activity and build a deterministic correspondence table from the tax authority's internal activity codes. The design requires that each turnover figure carry its currency, unit ("thousands of EUR"), and reference-period basis (the VAT register's fiscal year) **as metadata** — values are recorded as received and **not** converted; converting turnover to a common unit and aligning the fiscal year to the calendar year are explicitly VS-03 activities. Conformance rules require SBR-key referential integrity and that every value is preserved unchanged.

**Implementation Phase:** Data engineers build the mapping & format-coercion component: tax internal-code → NACE Rev. 2 via the maintained correspondence table (1-to-1), XML reformatting and type casting, and SBR-key linkage. The unit/currency/period bases are captured as metadata fields. The conformance pipeline checks SBR referential integrity and verifies that every turnover value is byte-for-byte unchanged and record counts match. The pipeline is tested on Q1-2026 historical data; one activity-code correspondence gap is found and the table updated.

**Execution Phase:** Q3-2026: a Raw Data Registered event arrives for 2,347,891 tax records. Profiling flags activity as the tax internal code and turnover in thousands of EUR on a fiscal-year basis. Standardization maps activity to NACE Rev. 2 (99.4% coverage; 0.6% with no correspondence flagged for VS-03), coerces the XML, links the SBR key, and records the turnover unit and fiscal-year basis as metadata — turnover values are left exactly as received. Fourteen records lack an SBR match (newly registered businesses, known register lag) and are flagged but retained. Conformance passes with every value unchanged. The standardized dataset `SD-BUS-2026Q3-001` is registered with lineage to `RD-TAX-2026Q3-001`, and VS-03.0 is notified that unit/period conversion remains to be done.

**Management Phase:** NACE mapping coverage is 99.4% (stable across quarters); the 0.6% unmapped activity codes are passed to VS-03. The 14 unmatched SBR keys match the known register-update lag. No-loss-of-content confirmed: turnover values and record counts identical before and after. SLA on processing time met. Improvement recommendation: extend the NACE correspondence table for the new business-activity codes, and schedule adoption planning for the upcoming NACE revision. Recommendations fed back to design.

#### Scenario C: Web-Scraped Price Data (Emerging Source Standardization)

**Design Phase:** Data architects define the canonical price record — product, retailer, price, currency, unit, reference day, and (where available) a source category code — keyed to a product-offer identifier. The design recognizes that web-scraped data is largely uncoded and heterogeneous, so VS-02's role is deliberately small: coerce the scraped JSON into the canonical record structure and record each item's currency, unit, and scrape timestamp **as metadata**, leaving prices exactly as received. Where a retailer supplies a category code that has a maintained correspondence to COICOP-2018, that code is mapped 1-to-1; products with only a free-text name (no source code) are **not** classified here. Coding products to COICOP, converting currencies to EUR, and normalizing units are all explicitly **VS-03** activities. Conformance rules require structural conformance and preservation of the count of distinct price observations.

**Implementation Phase:** Data engineers build the component that coerces the scraped JSON into the canonical structure and captures currency/unit/timestamp metadata, and configure the correspondence-table lookup for any retailer category codes that map to COICOP. The conformance pipeline checks structural conformance and observation-count preservation. The pipeline is tested on a sample; the structure coercion and metadata capture are verified, and the routing of unclassified products to VS-03 is confirmed.

**Execution Phase:** For 2026-03-15, a Raw Data Registered event arrives for 11,875 scraped price records. Profiling confirms structure. VS-02 coerces the records into the canonical structure, maps the subset of products that carry a correspondence-bearing retailer category code to COICOP-2018, and records each price's currency, unit, and timestamp as metadata — prices are unchanged. The majority of products (free-text only) are flagged for VS-03 classification. Conformance passes, with the distinct-observation count preserved (no value changed). The standardized daily price dataset is registered with lineage to the raw scrape, and VS-03.0 is notified that product classification and currency/unit conversion remain.

**Management Phase:** The weekly dashboard shows structural conformance at 99.6% and a high unmapped-value rate (most products lack a source code and are handed to VS-03) — expected for this source type and a useful signal that the bulk of the work for web data is downstream. Observation-count preservation is 100%. Improvement recommendations: where a retailer begins supplying category codes, add the corresponding correspondence table to raise VS-02 mapping coverage; otherwise no VS-02 change is warranted. Recommendations are fed back to the design team.

## VS-03.0 Data Editing and Enrichment

### Purpose and Scope

This document specifies the complete business layer for the **Editing, derivation, and non-response correction** business domain, corresponding to the *VS-03.0 Data Editing and Enrichment Value Stream*. It also covers 4 governance process types:

- **Design** — how the editing, imputation, and derivation pipeline is specified and planned (produces metadata)
- **Implementation** — how the pipeline is built, configured, and tested (produces the execution process)
- **Execution** — how data is operationally edited, imputed, derived, and versioned (produces statistical data)
- **Management** — how the domain is monitored, quality-assessed, and improved (produces quality reports)

::: {.callout-warning title="Out of Scope"}
Application and Technology layer specifications are out of scope for this document. Estimation, weighting, aggregation, and statistical modeling are out of scope — they belong to VS-04.0 Estimation, Analysis, and Statistical Modeling. VS-03 improves the quality of microdata; it does not produce estimates or aggregates.
:::





*A note on numbering:* each `VS-0x.y` below is both a value stream stage (*what value* is added) and a business process (*how* it is done); the numbering maps one-to-one. See the key-concepts box above.



### Position in the Statistical Value Chain

VS-03.0 is the third primary value stream — it receives Standardized Data from VS-02.0 and improves its quality and completeness so that it becomes trustworthy, analytically sound input for estimation and modeling. It is the "Edit & Enrich Information" orchestration stage where standardized data becomes high-quality statistical input.

```{mermaid}
%%| label: fig-1
%%| fig-cap: "Value Stream Context Map. VS-03.0 is highlighted as the editing-and-enrichment stage that turns standardized data into analytically-ready processed data."
%%| fig-width: 6


flowchart TD
    subgraph primary["Primary Value Streams"]
        direction LR
        VS01["VS-01.0
        Data Acquisition
        & Ingestion"]
        VS02["VS-02.0
        Data Standardization
        & Integration"]
        VS03["**VS-03.0**
        Data Editing
        & Enrichment"]:::highlight
        VS04["VS-04.0
        Estimation, Analysis
        & Modeling"]
        VS05["VS-05.0
        Statistical Product
        Composition"]
        VS06["VS-06.0
        Dissemination
        & Service Delivery"]
        VS01 --> VS02 --> VS03 --> VS04 --> VS05 --> VS06
    end

    subgraph supporting["Supporting Value Streams"]
        VS07["VS-07.0
        Governance &
        Compliance"]
        VS08["VS-08.0
        Innovation &
        Methodology"]
        VS09["VS-09.0
        Infrastructure &
        Platform Enablement"]
        VS10["VS-10.0
        Customer &
        Stakeholder Engagement"]
    end

    supporting -.->|"enables"| primary

    classDef highlight fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
```

### Steady State Transition

VS-03.0 transitions data from **Steady State #2 (Standardized Data)** — structurally aligned and standard-coded data, with values unchanged — to **Steady State #3 (Processed Data)** — data whose content has been validated, corrected, completed, and enriched, integrated with other datasets where applicable, with new derived variables and fully documented lineage.

```{mermaid}
%%| label: fig-2
%%| fig-cap: "Steady State Transition from Standardized Data to Processed Data through the editing and enrichment service at the domain boundary."
%%| fig-width: 6
flowchart LR
    subgraph upstream["Upstream Domain (VS-02.0)"]
        SD["Standardized Data
        (State #2)"]
    end

    subgraph boundary["Editing & Enrichment Boundary"]
        QG["Editing & Enrichment Service
        (Error detection, Correction, Imputation,
        Derivation, Quality versioning)"]
    end

    subgraph internal["Processed Domain (VS-03.0)"]
        PD["Processed Data
        (State #3)"]
    end

    SD --> QG --> PD

    style internal fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
    style upstream fill:#7d7d7d,color:#fff,stroke:#1d4ed8,stroke-width:1px
    style boundary fill:#FFF,stroke-dasharray:5,5

```

::: {.callout-tip title='Quality version criteria (Examples)*'}
- Logical errors, duplicates, outliers, and inconsistencies detected and resolved
- Invalid entries corrected per documented rules; every correction logged with the original value
- Missing and non-response values imputed using approved methods, with imputation flags
- Datasets integrated/linked with other sources where applicable
- New derived variables and indicators calculated and documented
- Inherited operations completed: interpretive coding, unit/currency conversion, reference-period alignment, value reconciliation
- A traceable quality version produced, with full edit lineage from each processed value back to its standardized source value
:::

::: {.callout-important title="The editing discipline — values change, but never silently"}
Unlike VS-02 (which never alters a value), VS-03 **deliberately changes values** to improve quality. The guarantee here is not no-loss-of-content but **full traceability**: every edit, imputation, and derivation is rule-based, documented with a reason, reversible, and recorded so the original value is preserved alongside the processed value. Each change is attributable (who/what rule/when), and a versioned, reproducible Processed Data artefact is produced. The invariant is *no undocumented or irreversible change.*
:::

::: {.callout-note title="Inherited hand-offs from VS-02.0"}
VS-02 deliberately left all value-changing work to this domain. VS-03 receives Standardized Data **plus** the metadata VS-02 attached — recorded unit/currency/reference-period bases, definition-difference records, and the list of unmapped/uncoded values — and performs, here, the operations VS-02 deferred:

- **Interpretive coding** of free-text values (e.g., free-text occupation to ISCO, the international occupation classification) — see §5.2
- **Unit and currency conversion** to a common basis — see §5.4
- **Reference-period alignment** (e.g., fiscal → calendar year) — see §5.4
- **Value reconciliation** across sources with differing definitions — see §5.2
- **Derivation** of new variables and indicators — see §5.4
:::


### The Four-Process Governance Pattern



```{mermaid}
%%| label: fig-3
%%| fig-cap: "The Four-Process Governance Pattern. Each process type produces a distinct artefact class. The cycle closes when Management findings feed back into Design improvements."
%%| fig-width: 6
flowchart LR
    D["**Design**
    _provides metadata_

    Editing & validation rules, imputation
    methodology, derivation specs, versioning policy"]
    I["**Implement**
    _provides the execution process_

    Configured editing/imputation engines,
    derivation pipelines, versioning store"]
    E["**Execute**
    _provides the statistical data_
    Edited & enriched datasets, edit
    lineage, imputation flags, quality versions"]
    M["**Manage**
    _provides quality reports_
    Edit/imputation dashboards, quality
    improvement scorecards, improvement recommendations"]

    D -->|"design artefacts
    guide building"| I
    I -->|"production-ready
    process"| E
    E -->|"data & process logs
    for assessment"| M
    M -->|"improvement
    feedback"| D

    style D fill:#7c3aed,color:#fff,stroke:#6d28d9
    style I fill:#2563eb,color:#fff,stroke:#1d4ed8
    style E fill:#059669,color:#fff,stroke:#047857
    style M fill:#d97706,color:#fff,stroke:#b45309
```




### Governing Principles

The following principles directly govern the VS-03.0 business domain:

| Principle | Statement | Application to VS-03.0 |
|---|---|---|
| **SAF-P01** | Actively participate in open source to maintain collective control over statistical processes | NSIs should contribute to open source communities for editing, imputation, and coding tooling (e.g., selective-editing engines, imputation libraries), ensuring collective control over critical methodological capabilities rather than vendor dependence. |
| **SAF-P07** | Implement loosely coupled processes and systems | The editing domain must be independent from upstream standardization and downstream estimation. Processed Data (State #3) serves as a decoupling interface — downstream consumers access edited, enriched microdata without knowledge of how it was corrected or imputed. |
| **SAF-P08** | Data is shared property | Processed data, once versioned, is available to all authorized consumers. Editing and enrichment should not be duplicated across statistical products when the same processed asset can serve multiple purposes. |
| **SAF-P09** | No data without metadata and classification | Every edit, imputation, and derived variable carries metadata: the rule applied, the original value, the imputation method and flag, the derivation formula, and a classification for derived variables. This is what makes the changes transparent and reproducible. |
| **SAF-P10** | Security By Design | Access controls, integrity verification, and a tamper-evident edit audit trail are embedded in the editing pipeline so that every change to a value remains attributable and traceable, not added as an afterthought. |
| **SAF-P11** | Privacy By Design | The domain works on pseudonymized microdata. Enrichment and integration with external datasets raise re-identification risk, so linkage is assessed for disclosure risk and minimization by design, not retrofitted. |

::: {.callout-note title="Cross-cutting principle application"}
Several principles cut across all four process types. SAF-P09 (no data without metadata and classification) is the backbone of the editing discipline: Design defines the rules and required edit metadata, Execute captures the original value, rule, and reason for every change, and Manage assesses edit quality and closes gaps. SAF-P10 (Security By Design) governs the tamper-evident edit audit trail across Execution (Sections 5.1–5.5). SAF-P11 (Privacy By Design) applies especially to integration/enrichment (Sections 3.4 and 5.4), where linkage can raise re-identification risk. SAF-P07 (loosely coupled) governs both the State #2 intake interface from VS-02.0 and the State #3 handover interface to VS-04.0.
:::

### Capability Foundations

VS-03.0 draws on the following SAF capabilities:

| Capability Group | Capabilities | Role in VS-03.0 |
|---|---|---|
| **1.1 Statistical design and build** | 1.1.2 Design statistics product, 1.1.3 Build statistics product | Design the editing/imputation methodology and derivation specifications, and build the editing pipeline |
| **2.1 Data management** | 2.1.1 Data lifecycle management, 2.1.2 Metadata management, 2.1.3 Statistical quality management, 2.1.4 Statistical register management | Manage data, edit metadata, and quality versions; assess quality improvement; integrate with statistical registers |
| **3.2 Computerization and automation** | 3.2.1 Application development, 3.2.2 Functional management | Build and maintain editing, imputation, derivation, and integration engines |
| **3.3 Security and Privacy** | 3.3.1 Privacy management, 3.3.2 Security planning | Manage disclosure risk in enrichment/linkage and secure the edit audit trail |
| **4.1 Governance** | 4.1.1 Strategy and governance, 4.1.2 Policy and planning, 4.1.4 Improve management, 4.1.5 Accountability | Govern the domain, steward editing methodology, plan improvements, report on auditability and compliance |

### Metadata Perspective

It is considered that metadata is an essential product of the Design phase and a critical concern of every other phase. In this domain, metadata is what keeps value changes transparent: every edit, imputation, and derivation must be self-describing. The table below consolidates the metadata produced across all four process types, covering both data metadata (about the datasets) and process metadata or paradata (about how the process runs).

| Process Type | Data Metadata Produced | Process Metadata (Paradata) Produced |
|---|---|---|
| **Design** | Editing/validation rule sets, imputation methodology, derivation formulae, integration/linkage rules, quality-version policy | Design decisions log, methodology version, review and approval records |
| **Implement** | Engine configurations, rule parameters, imputation model parameters, derivation definitions, versioning templates | Build log, test results, edit-impact test outcomes, deployment approvals |
| **Execute** | Per-record edit lineage (original value, rule, reason), imputation flags and methods, derived-variable formulae and inputs, quality-version identifiers | Operator identity, timing, volumes, edit/imputation rates, rule/model version, manual-override records |
| **Manage** | Quality-improvement scores vs. baseline, edit/imputation rate reports, lineage assessments, trend analyses | Edit dashboards, quality trends, improvement decisions, audit findings |


## Business Roles and Actors



| Role                        | Process Orientation | Description                                                                                       |
|-----------------------------|---------------------|---------------------------------------------------------------------------------------------------|
| **Upstream Data Provider (VS-02.0)** | External (internal NSI) | Supplies Standardized Data (State #2) and its mapping/metadata to the editing domain |
| **Methodology Authority**   | External            | Sets the editing, imputation, and derivation methods the NSI conforms to (e.g., methodology unit, Eurostat guidance) |
| **Editing Methodologist**   | Design              | Designs error-detection and editing rules, selective-editing strategy, and quality criteria        |
| **Imputation Specialist**   | Design              | Designs imputation methodology, models, donor strategies, and imputation flags                     |
| **Derivation Designer**     | Design              | Specifies derived variables and indicators, formulae, and required inputs                          |
| **Data Engineer**           | Implementation      | Builds and configures editing, imputation, derivation, and integration engines and the pipeline    |
| **System Configurator**     | Implementation      | Configures editing services, reference/donor-data connections, and access controls                |
| **Test Manager**            | Implementation      | Plans and executes testing of the editing pipeline (technical, edit-impact, reproducibility)       |
| **Process Owner**           | Management          | Accountable for the end-to-end performance of the editing and enrichment domain                    |
| **Compliance Officer**      | Management          | Ensures edit auditability and disclosure-risk compliance, produces audit reports                   |
| **Quality Manager**         | Management          | Monitors quality-improvement KPIs, produces quality reports, and drives continuous improvement     |
| **Subject-Matter Analyst**  | Execution           | Reviews flagged records, adjudicates edits, and signs off domain-specific corrections              |
| **Coding Specialist**       | Execution           | Performs interpretive coding of free-text values to standard classifications (handed over from VS-02) |
| **Data Quality Analyst**    | Execution           | Runs error detection, evaluates quality improvement, and logs edit lineage and exceptions          |
| **Data Steward**            | Execution           | Registers processed datasets and quality versions, manages metadata entries, and applies access controls |



## Design Processes — "provides metadata"

*Framework alignment: GSBPM Phases 1–2 — see [Framework Mappings](#vs-03-framework-mappings).*

The design phase produces the **metadata artefacts** that govern all subsequent phases — the editing and validation rules, imputation methodology, derivation specifications, and the versioning policy. Without well-designed rules and methods, editing becomes ad-hoc and untraceable, and management has no baseline to measure quality improvement against.

### Design Error-Detection and Validation Rules

The starting point of editing is defining what counts as an error. This sub-process establishes the validation and error-detection rules: logical/consistency checks (cross-field, intra-record, and against reference data), range and outlier-detection rules, duplicate-detection rules, and completeness checks. A **selective-editing** strategy is designed so that effort concentrates on errors that materially affect results — score functions and thresholds determine which records are auto-corrected, which are flagged for manual review, and which are left. The team designs the error taxonomy and the disposition options (auto-correct, flag for review, accept), aligned with GSBPM 2.5 (Design processing and analysis).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define logical/consistency, range, and outlier detection rules | Validation Rule Set | GSBPM 2.5 |
| Define duplicate- and completeness-detection rules | Validation Rule Set | GSBPM 2.5 |
| Design selective-editing score functions and review thresholds | Selective-Editing Strategy | GSBPM 2.5 |
| Define error taxonomy and disposition options (auto-correct / review / accept) | Error Taxonomy & Disposition Policy | GSBPM 2.5 |

::: {.callout-tip title="**NSI Example — Structural Business Statistics:**"}
The SBS team designs consistency rules (turnover ≥ 0, employees ≥ 0, turnover-per-employee within a plausible band by NACE class), outlier rules using a Hidiroglou–Berthelot test on year-on-year ratios, and a selective-editing score that flags only units whose potential error would move a published aggregate by more than a set threshold. Everything else is accepted without manual touch.
:::


### Design Imputation Methodology

This sub-process designs how missing and non-response values are completed. The team selects imputation methods per variable and missingness type — deterministic/rule-based imputation, donor methods (hot-deck, nearest-neighbor), model-based methods (regression, ratio), and the use of external/administrative sources — and defines donor pools, matching variables, and acceptance constraints (e.g., edit rules the imputed value must still satisfy). Crucially, the design mandates an **imputation flag** on every imputed value so that imputed and observed values are always distinguishable downstream, aligned with GSBPM 2.5.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Select imputation methods per variable and missingness type | Imputation Methodology Document | GSBPM 2.5 |
| Define donor pools, matching variables, and acceptance constraints | Donor & Matching Specification | GSBPM 2.5 |
| Specify use of external/administrative sources for imputation | External-Source Imputation Rules | GSBPM 2.5 |
| Mandate imputation flags and method codes on every imputed value | Imputation Flagging Standard | SAF-P09 |

::: {.callout-tip title="**NSI Example — Labour Force Survey:**"}
For item non-response on income, the LFS design specifies regression imputation using age, education (ISCED), occupation (ISCO), and region as predictors, with a constraint that imputed income remains within the valid range for the respondent's earnings bracket. Every imputed value receives a flag and a method code so analysts can exclude or down-weight imputed values if needed.
:::

### Design Derivation and Coding Specifications

This sub-process specifies the new variables and indicators to be derived, and the interpretive coding handed over from VS-02. For derivation, each derived variable is defined by a formula, its input variables, units, and the classification it belongs to (per SAF-P09). For interpretive coding, the design specifies the coding scheme (e.g., ISCO for occupation free text, COICOP for product names), the coding approach (manual, computer-assisted, or machine-learning-assisted with confidence thresholds), and the review workflow for low-confidence cases — the work VS-02 deferred because it requires judgement. The team also designs how unit/currency/reference-period conversions are computed from the bases VS-02 recorded as metadata, aligned with GSBPM 2.5.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Specify derived variables and indicators: formulae, inputs, units, classification | Derived-Variable Catalog | GSBPM 2.5 |
| Design interpretive coding approach and review workflow (free-text → standard codes) | Coding Methodology | GSBPM 2.5 |
| Design unit/currency/reference-period conversion rules from VS-02 metadata | Conversion Specification | GSBPM 2.5 |
| Define metadata and classification for every derived variable | Derived-Variable Metadata Standard | SAF-P09 |

### Design Integration and Linkage Rules

Where Processed Data is to be integrated with other datasets, this sub-process designs the linkage. It specifies the linkage keys (e.g., the statistical register identifier aligned in VS-02), deterministic and probabilistic matching rules, conflict-resolution rules where linked sources disagree on a value, and the **value-reconciliation** policy for the definition differences VS-02 recorded as metadata. Because linkage can increase disclosure risk on pseudonymized microdata, a privacy/disclosure-risk assessment is designed per SAF-P11, aligned with GSBPM 5.1 design.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define linkage keys and deterministic/probabilistic matching rules | Linkage Rule Set | GSBPM 2.5 |
| Design conflict-resolution and value-reconciliation rules across sources | Reconciliation Policy | GSBPM 2.5 |
| Design disclosure-risk assessment for integration/enrichment | Disclosure-Risk Assessment Design | SAF-P11 |
| Define lineage requirements for linked/reconciled values | Linkage Lineage Specification | CSDA Traceability |

### Design Quality Evaluation, Versioning, and Audit Framework

The final design sub-process ensures that quality is measured and that every change is traceable. It defines the quality-evaluation criteria (improvement of completeness and accuracy against the State #2 baseline), the **edit audit-trail** requirements (original value, rule applied, reason, actor, timestamp for every change), the quality-versioning policy (how versions are identified, what triggers a new version, immutability and retention), and the role-based access controls for processed microdata in line with SAF-P10. Reproducibility is designed in: a quality version must be regenerable from the standardized input plus the recorded rules.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define quality-evaluation criteria vs. the State #2 baseline | Quality Criteria Document | GAMSO QM |
| Define edit audit-trail requirements (original value, rule, reason, actor, time) | Edit Audit-Trail Specification | SAF-P10 |
| Define quality-versioning policy: identity, triggers, immutability, retention | Versioning Policy | CSDA Traceability |
| Design role-based access control and reproducibility for processed microdata | Access Control & Reproducibility Design | SAF-P10 |

```{mermaid}
%%| label: fig-4
%%| fig-cap: "Design Process Decomposition. The standardized data model, methodology set, and framework standards flow into five design sub-processes, producing metadata artefacts that govern Implementation, Execution, and Management."
%%| fig-width: 6
flowchart TB
    subgraph inputs["Inputs"]
        SM["Standardized Data Model<br/><small>(State #2 schema + metadata)</small>"]
        FW["Framework Standards<br/><small>GSBPM · GAMSO · CSDA</small>"]
        METH["Methodology Set<br/><small>Editing · Imputation · Derivation</small>"]
        LAW["Privacy & Disclosure"]
    end

    subgraph design["Design Sub-Processes"]
        D1["3.1 Error-Detection<br/>& Validation Rules"]
        D2["3.2 Imputation<br/>Methodology"]
        D3["3.3 Derivation &<br/>Coding Specs"]
        D4["3.4 Integration &<br/>Linkage Rules"]
        D5["3.5 Quality, Versioning<br/>& Audit Framework"]
    end

    subgraph outputs["Metadata Artefacts"]
        O1["Validation Rule Set"]
        O2["Imputation Methodology"]
        O3["Derivation & Coding Specs"]
        O4["Linkage & Reconciliation Rules"]
        O5["Versioning & Audit Policy"]
    end

    SM --> D1
    METH -.->|inform| design
    FW -.->|inform| design
    LAW --> D4

    D1 --> D2 --> D3 --> D4 --> D5

    D1 --> O1
    D2 --> O2
    D3 --> O3
    D4 --> O4
    D5 --> O5

    outputs -->|govern| NEXT["Implementation (§4) · Execution (§5)<br/>measured by Management (§6)"]

    style design fill:#f5f3ff,stroke:#7c3aed
    style outputs fill:#ede9fe,stroke:#7c3aed
```

## Implementation Processes — "provides the execution process"

*Framework alignment: GSBPM Phase 3 (Build) — see [Framework Mappings](#vs-03-framework-mappings).*

The implementation phase takes the metadata artefacts from Design and **builds, configures, and tests** the production-ready editing and enrichment pipeline. Nothing runs operationally until this phase is complete.

### Build Error-Detection and Editing Engines

This sub-process turns the validation and editing rule designs into operational tools. Error-detection components are built to run the designed consistency, range, outlier, duplicate, and completeness checks and to compute the selective-editing scores. The editing engine is built or configured to apply auto-corrections per the designed rules and to route flagged records to the review workflow, capturing for every change the original value, the rule applied, and a reason code. All editing logic is version-controlled in line with SAF-P10 so that any edit is reproducible and attributable, following GSBPM 3.1–3.2.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build error-detection components (consistency, range, outlier, duplicate, completeness) | Production-ready detection module | GSBPM 3.2 |
| Build/configure the editing engine (auto-correction + review routing) | Configured editing engine | GSBPM 3.2 |
| Configure edit-lineage capture (original value, rule, reason, actor) for every change | Edit audit-trail capture | SAF-P10 |
| Version-control all editing logic | Versioned editing repository | SAF-P10 |

::: {.callout-tip title="**NSI Example — Price Statistics:**"}
The implementation team builds an outlier detector for daily price changes, an editing engine that applies designed corrections (e.g., decimal-point fixes), and a review queue for flagged price jumps. Every correction stores the original scraped price, the rule, and the analyst's adjudication, so the edit can be audited and reversed.
:::

### Configure Imputation and Coding Services

The designed imputation methodology and coding methodology are translated into automated services. Imputation services are configured for each method (deterministic, donor, model-based, external-source), with donor pools and matching variables loaded and acceptance constraints enforced, and every imputed value flagged with its method code, following GSBPM 3.2. The interpretive coding service handed over from VS-02 is configured — computer-assisted and/or ML-assisted coding for free-text values with the designed confidence thresholds, and a manual review workflow for low-confidence cases. Unit/currency/reference-period conversion routines are configured to compute values from the bases VS-02 recorded.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Configure imputation services per method, with donor pools and constraints | Configured imputation services | GSBPM 3.2 |
| Enforce imputation flagging and method codes | Flagged imputation outputs | SAF-P09 |
| Configure interpretive coding service (free-text → standard codes) with review workflow | Coding service + review queue | GSBPM 3.2 |
| Configure unit/currency/reference-period conversion routines | Conversion service | GSBPM 3.4 |

### Build Derivation, Integration, and Versioning Pipelines

This sub-process implements derivation, dataset integration, and quality versioning. Derived-variable calculators are built from the designed formulae, producing each derived variable with its metadata and classification. The integration/linkage component is configured with the designed keys and matching rules, applying the conflict-resolution and value-reconciliation policy and capturing linkage lineage. The quality-versioning store is built so that each accepted Processed Data version is immutable, identified, reproducible from inputs plus rules, and accompanied by its full edit lineage. Event notifications are configured so that downstream consumers (VS-04.0) are alerted when a processed quality version is registered.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build derived-variable calculators from designed formulae | Derivation pipeline | GSBPM 3.2 |
| Configure integration/linkage with conflict-resolution and reconciliation | Integration component | GSBPM 3.2 |
| Build the quality-versioning store (immutable, identified, reproducible) | Versioning store | CSDA Traceability |
| Configure "Processed Data Registered" event for downstream consumers | Event publication | GSBPM 3.2 |

### Test and Validate the Pipeline

Before the pipeline goes into production, it must be rigorously verified. Technical testing covers all individual components — detectors, editing engine, imputation and coding services, derivation calculators, integration component, and versioning store (GSBPM 3.5). Integration testing validates the end-to-end flow from standardized intake through editing, imputation, derivation, integration, to versioned registration. An **edit-impact test** confirms that edits and imputations move quality indicators in the intended direction without over-editing, and a **reproducibility test** confirms a quality version can be regenerated identically from the standardized input plus the recorded rules. Imputation is evaluated against a holdout/known-value sample. The phase concludes with finalization of the production system and documentation of operational procedures (GSBPM 3.6–3.7).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Technical testing of all individual components | Unit test reports | GSBPM 3.5 |
| Integration testing: end-to-end flow from standardized intake to versioned registration | Integration test report | GSBPM 3.5 |
| Edit-impact test (intended quality change, no over-editing) | Edit-impact report | GSBPM 3.6 |
| Reproducibility test (regenerate a version from inputs + rules) | Reproducibility report | GSBPM 3.6 |
| Evaluate imputation against a holdout/known-value sample | Imputation evaluation report | GSBPM 3.6 |
| Finalize production system and document operational procedures | Operational Procedures Manual, Production-Ready Pipeline | GSBPM 3.7 |

```{mermaid}
%%| label: fig-5
%%| fig-cap: "Implementation Pipeline from design artefacts through build/configure/test to production-ready system."
%%| fig-width: 6
flowchart LR
    subgraph design_artefacts["Design Artefacts (from Section 3)"]
        DA1["Validation\nRule Set"]
        DA2["Imputation\nMethodology"]
        DA3["Derivation &\nCoding Specs"]
        DA4["Linkage &\nReconciliation Rules"]
        DA5["Versioning &\nAudit Policy"]
    end

    subgraph build["Build & Configure"]
        B1["4.1 Build Detection\n& Editing Engines"]
        B2["4.2 Configure Imputation\n& Coding Services"]
        B3["4.3 Build Derivation,\nIntegration & Versioning"]
    end

    subgraph test["Test & Validate"]
        T1["4.4 Technical\nTesting"]
        T2["4.4 Edit-Impact &\nReproducibility"]
        T3["4.4 Imputation\nEvaluation"]
    end

    subgraph output["Production-Ready"]
        PR["Operational\nEditing\nPipeline"]
        OP["Operational\nProcedures"]
    end

    DA1 --> B1
    DA2 & DA3 --> B2
    DA3 & DA4 & DA5 --> B3

    B1 & B2 & B3 --> T1 --> T2 --> T3
    T3 --> PR & OP

    PR -->|"ready for"| EXEC["Execution\n(Section 5)"]

    style build fill:#eff6ff,stroke:#2563eb
    style test fill:#dbeafe,stroke:#2563eb
```

## Execution Processes — "provides the statistical data"

*Framework alignment: the later GSBPM phases for this domain — see [Framework Mappings](#vs-03-framework-mappings).*

The execution phase runs the **designed and implemented pipeline** operationally for each production cycle. This corresponds to the five VS-03 value stream stages. In a mature steady state, much of the work has been pre-designed (Section 3) and pre-built (Section 4) — execution focuses on running the cycle, applying edits/imputations/derivations, and capturing the full edit lineage so that every value change is documented and reversible.

### Conduct Error Detection and Quality Diagnostics

**Value created:** *A clear, prioritized picture of where the data is wrong, incomplete, or inconsistent.*

When a "Standardized Data Registered" event is received from VS-02.0, the editing domain begins by running the designed detection rules on the incoming dataset. Per-cycle execution applies the consistency, range, outlier, duplicate, and completeness checks, computes the selective-editing scores, and produces a diagnostic report: the location and type of each suspected error, its severity, and its disposition (auto-correct, flag for review, or accept). This corresponds to GSBPM 5.3 (Review and validate). No values are changed yet — this sub-process diagnoses; the correction happens in 5.2.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Run consistency, range, outlier, duplicate, and completeness checks | Error Diagnostic Report | GSBPM 5.3 |
| Compute selective-editing scores and prioritize errors | Prioritized error list | GSBPM 5.3 |
| Assign disposition (auto-correct / flag for review / accept) | Disposition list | GSBPM 5.3 |
| Log all detected issues to the edit audit trail | Audit trail entries | SAF-P10 |

::: {.callout-tip title="**NSI Example — Structural Business Statistics:**"}
The SBS file (Standardized Data registered by VS-02.0) is diagnosed: 312 units fail the turnover-per-employee plausibility band, 47 are duplicates, 1,204 have missing employee counts. Selective-editing scores prioritize 89 units whose potential error would materially affect a published aggregate; the remaining low-impact flags are scheduled for automatic treatment.
:::

### Perform Data Editing and Correction

**Value created:** *Errors corrected and inconsistencies resolved, with every change documented and reversible.*

This sub-process applies corrections to the detected errors, aligned with GSBPM 5.4 (Edit and impute). Auto-correction rules are applied to the records the design earmarked for automatic treatment; flagged records are routed to subject-matter analysts who adjudicate and correct them. For every change, the editing engine records the original value, the rule or analyst decision applied, a reason code, the actor, and a timestamp — so the edit is fully attributable and reversible. This sub-process also performs the **interpretive coding** handed over from VS-02 (coding free-text values such as occupation to ISCO, with low-confidence cases reviewed) and applies the designed **value-reconciliation** rules where integrated sources disagree on a value. No edit may leave a record violating the validation rules.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Apply auto-corrections per designed rules | Corrected records | GSBPM 5.4 |
| Route flagged records to subject-matter review and adjudication | Adjudicated corrections | GSBPM 5.4 |
| Perform interpretive coding of free-text values (e.g., occupation → ISCO) | Coded values + confidence/review records | GSBPM 5.2 |
| Apply value-reconciliation rules across integrated sources | Reconciled values | GSBPM 5.4 |
| Record original value, rule, reason, actor, and time for every change | Edit lineage records | SAF-P10 |

```{mermaid}
%%| label: fig-6
%%| fig-cap: "Editing and Correction Architecture. Auto-correctable, review-flagged, and free-text values are treated through automatic correction, manual adjudication, and interpretive coding respectively; every change writes original value, rule, and reason to the edit audit trail."
%%| fig-width: 6
flowchart LR
    subgraph inputs["Detected Issues (from 5.1)"]
        direction TB
        AC["Auto-correctable\n(low impact)"]
        RV["Flagged for\nreview (high impact)"]
        FT["Free-text values\n(from VS-02 handover)"]
    end

    subgraph editing["Editing & Correction"]
        AE["Auto-correction\n(designed rules)"]
        MR["Manual\nadjudication"]
        IC["Interpretive\ncoding"]
    end

    subgraph output["Corrected Records"]
        OUT["Edited values\n(+ edit lineage)"]
    end

    AC --> AE --> OUT
    RV --> MR --> OUT
    FT --> IC --> OUT

    OUT -.->|"every change logs\noriginal + rule + reason"| AUDIT["Edit Audit Trail"]

    style inputs fill:#ecfdf5,stroke:#059669
    style editing fill:#f0fdf4,stroke:#059669
    style AUDIT fill:#fff,stroke:#888,stroke-dasharray: 5 5
```


::: {.callout-tip title='**NSI Example — Labour Force Survey Coding:**'}
The 42,000 free-text occupation strings handed over from VS-02 are coded to ISCO-08: 88% are auto-coded at or above the 0.85 confidence threshold, 5,040 go to computer-assisted coding, and 1,200 ambiguous cases to expert manual coding. Each coded value records the source text, the assigned code, the method, and the confidence — fully auditable as an editing decision.
:::


### Impute Missing or Non-Response Data

**Value created:** *Complete datasets where gaps are filled with the best available estimate, clearly flagged as imputed.*

This sub-process fills missing and non-response values using the designed imputation methods, aligned with GSBPM 5.4. The appropriate method is applied per variable and missingness pattern — deterministic, donor (hot-deck/nearest-neighbor), model-based, or external-source — subject to the acceptance constraints so that imputed values still satisfy the edit rules. Every imputed value receives an **imputation flag** and a method code so that imputed and observed values are always distinguishable downstream, and the imputation inputs are recorded in the lineage. Imputed values never overwrite observed values; they fill only genuine gaps.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Select and apply the designed imputation method per variable/missingness pattern | Imputed values | GSBPM 5.4 |
| Enforce acceptance constraints (imputed values satisfy edit rules) | Constraint-checked imputations | GSBPM 5.4 |
| Flag every imputed value with method code and record inputs | Imputation flags & lineage | SAF-P09 |
| Log imputation actions to the edit audit trail | Audit trail entries | SAF-P10 |

::: {.callout-tip title="**NSI Example — Labour Force Survey:**"}
Item non-response on income (about 9% of records) is imputed by the designed regression model using age, ISCED, ISCO, and region; each imputed income carries an `imputed=true` flag and method code `REG-01`, and the predictor values used are recorded so the imputation can be reproduced or revised.
:::

### Derive Additional Variables and Indicators

**Value created:** *Enriched datasets carrying the analytical variables downstream production needs.*

This sub-process calculates the derived variables and indicators specified in design, aligned with GSBPM 5.5 (Derive new variables and units). Each derived variable is computed from its documented formula and inputs, given its metadata and classification, and recorded with lineage to the inputs it was derived from. This sub-process also computes the **unit/currency/reference-period conversions** from the bases VS-02 recorded as metadata — for example converting turnover from thousands to units, or aligning a fiscal-year figure to the calendar year — each conversion documented with its rule and rate so the original value remains recoverable. Where datasets are to be combined, the integration/linkage component links records on the designed keys and the lineage records the linkage.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Calculate derived variables and indicators from designed formulae | Derived variables (+ metadata) | GSBPM 5.5 |
| Compute unit/currency/reference-period conversions from VS-02 bases | Converted values (+ conversion lineage) | GSBPM 5.5 |
| Integrate/link datasets on designed keys where applicable | Integrated dataset (+ linkage lineage) | GSBPM 5.1 |
| Record derivation/conversion formulae and inputs as lineage | Derivation lineage | SAF-P09 |

::: {.callout-tip title="**NSI Example — Tax Register to Business Statistics:**"}
Turnover, recorded by VS-02 as "thousands of EUR" on a fiscal-year basis, is converted here to units on a calendar-year basis using the designed conversion and apportionment rules; the conversion factor and the original value are stored in lineage. Turnover-per-employee is then derived as a new indicator with its formula and inputs recorded.
:::

### Perform Quality Evaluation and Versioning

**Value created:** *A trustworthy, traceable Processed Data version with measured quality improvement.*

The final execution sub-process evaluates the result and produces the official quality version, aligned with GSBPM 5.8 (Finalise data files). Quality is evaluated against the State #2 baseline — improvement in completeness and accuracy, edit and imputation rates, and the number of derived variables added — and the edit lineage is verified complete (every change attributable and reversible). A persistent, immutable quality version of the Processed Data is created with a unique identifier, registered in the catalog per SAF-P09 with its full lineage, imputation flags, derived-variable metadata, and quality assessment, and access permissions are applied per SAF-P10. The sub-process concludes by publishing a "Processed Data Registered" event, notifying downstream VS-04.0 that new processed data is available for estimation and analysis.

**Output:** **Processed Data (Steady State #3)** — the official handover artefact to the rest of the statistical value chain.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Evaluate quality improvement vs. the State #2 baseline | Quality Evaluation Report | GSBPM 5.8 |
| Verify edit lineage is complete and reversible | Lineage completeness check | SAF-P10 |
| Create an immutable, identified quality version of Processed Data | Versioned Processed Data | CSDA Traceability |
| Register metadata: edit lineage, imputation flags, derived-variable metadata, quality assessment | Catalog registration | SAF-P09 |
| Publish "Processed Data Registered" event to notify VS-04.0 | Event notification | SAF-P07 |

```{mermaid}
%%| label: fig-7
%%| fig-cap: "Processed Data Artefact Structure. Reading guide: each box is a type of record with its fields; a connecting line means the records are linked. Each processed quality version is linked to its edit lineage, imputation records, derivation records, and quality assessment, all traceable to the standardized source values."
%%| fig-width: 6
erDiagram
    PROCESSED_DATA_ARTEFACT {
        string dataset_id PK "Unique persistent URI/UUID"
        string quality_version "Immutable version identifier"
        date reference_period "Reference period"
        datetime registration_timestamp "When registered in catalog"
        string standardized_source_id "Standardized Data (State #2) source ID"
    }
    EDIT_LINEAGE {
        string variable "Edited variable"
        string original_value "Value as received (State #2)"
        string edited_value "Value after edit"
        string rule_or_decision "Rule applied or analyst decision"
        string reason_code "Why the change was made"
        string actor "Who/what made the change"
    }
    IMPUTATION_RECORD {
        string variable "Imputed variable"
        boolean imputed_flag "True where value was imputed"
        string method_code "Imputation method applied"
        string inputs_ref "Predictors/donors used"
    }
    DERIVATION_RECORD {
        string derived_variable "Derived variable/indicator"
        string formula "Derivation/conversion formula"
        string inputs_ref "Source variables used"
        string classification "Classification of derived variable"
    }
    QUALITY_ASSESSMENT {
        float completeness_improvement "vs State #2 baseline"
        float edit_rate "Percentage of values edited"
        float imputation_rate "Percentage of values imputed"
        boolean lineage_complete "Edit lineage verified complete"
    }

    PROCESSED_DATA_ARTEFACT ||--|{ EDIT_LINEAGE : "documents edits via"
    PROCESSED_DATA_ARTEFACT ||--|{ IMPUTATION_RECORD : "flags imputations via"
    PROCESSED_DATA_ARTEFACT ||--|{ DERIVATION_RECORD : "documents derivations via"
    PROCESSED_DATA_ARTEFACT ||--|| QUALITY_ASSESSMENT : "has quality record"
```

## Management Processes — "provides quality reports"

*Framework alignment: GSBPM overarching Quality/Metadata Management — see [Framework Mappings](#vs-03-framework-mappings).*

The management phase runs **alongside and after** execution. It monitors the editing domain's performance, assesses the quality improvement achieved, ensures every change is auditable, and feeds improvement recommendations back into the design phase — closing the governance cycle.

### Monitor Process Performance

Operational performance of the editing domain must be tracked systematically across production cycles. The process owner and quality manager collect and aggregate key performance indicators, monitor throughput against processing windows, and track paradata — who edited what, when, with which rule or model version, how many manual interventions occurred. This information feeds process performance dashboards that give the process owner a real-time view of domain health, aligned with the GAMSO Quality Management capability.

**Key Performance Indicators (KPIs):**

| KPI | Description | Measurement |
|---|---|---|
| Edit rate | Percentage of values changed by editing | Per variable, per cycle |
| Imputation rate | Percentage of values imputed | Per variable, per cycle |
| Manual-review rate | Percentage of records routed to manual adjudication | Per source, per cycle |
| Over-editing indicator | Share of edits with negligible impact on results | Per cycle |
| Coding completion rate | Percentage of free-text values successfully coded | Per classification, per cycle |
| Processing time | Duration from standardized intake to versioned registration | Per dataset, per cycle |

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Collect and aggregate KPIs per production cycle | Process Performance Dashboard | GAMSO QM |
| Monitor throughput against processing windows | Throughput Report | GAMSO QM |
| Track paradata: operator, timing, rule/model versions, interventions | Paradata Records | GAMSO QM |
| Generate process performance dashboards | Dashboard for Process Owner | GAMSO QM |

### Assess Data Quality

Beyond process performance, the quality improvement achieved must be evaluated against the criteria established in design. Each processed dataset is assessed across multiple quality dimensions: accuracy improvement (error rates before vs. after editing), completeness improvement (missingness before vs. after imputation), imputation quality (against holdout or known values), consistency (no residual rule violations), and coherence of derived variables. Results are compared against the designed quality criteria from Section 3.5. Quality indicators are produced per dataset, per source, and per cycle, and trends are tracked to detect over-editing, deteriorating sources, or imputation models that need recalibration. This aligns with the CSDA Data Quality capability and SAF Capability 2.1.3.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Evaluate accuracy and completeness improvement vs. baseline | Quality Improvement Report (per cycle) | SAF 2.1.3 |
| Assess imputation quality against holdout/known values | Imputation Quality Report | CSDA Data Quality |
| Check for residual rule violations and over-editing | Consistency & Over-Editing Report | SAF 2.1.3 |
| Identify quality trends across sources, variables, and cycles | Quality Trend Analysis | SAF 2.1.3 |

### Manage Methodology and Version Lifecycle

The editing methodology and the quality versions it produces must remain current, complete, and well-governed. This sub-process governs the lifecycle of editing rules, imputation models, and derivation specifications — versioning them, managing transitions, and retiring obsolete rules. It verifies metadata completeness — that every processed dataset carries full edit lineage, imputation flags, and derived-variable metadata as an SAF-P09 compliance check — and governs the quality-version store: retention, immutability, and reconciliation that catalog entries match stored versions. Metadata lineage from standardized through editing to processed state is tracked. As the CSDA emphasizes, complete, well-managed lineage is what makes edited data trustworthy and reusable.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Govern editing-rule, imputation-model, and derivation lifecycle and versions | Methodology Version Register | SAF-P09 |
| Verify metadata completeness (edit lineage, imputation flags, derived metadata) | Metadata Quality Report | SAF-P09 |
| Govern the quality-version store: retention, immutability, reconciliation | Version Store Audit | CSDA Traceability |
| Track metadata lineage from standardized to processed state | Metadata Lineage Audit | CSDA Traceability |

### Audit and Compliance Reporting

This sub-process produces the evidence that the editing domain operates within methodological, legal, and organizational requirements. Edit-audit reports demonstrate that every value change is attributable and reversible — original value, rule, reason, actor, and time recorded — supporting reproducibility and methodological transparency. Privacy/disclosure-risk reporting covers integration and enrichment, confirming that linkage on pseudonymized microdata stays within the assessed re-identification risk per SAF-P11. Methodology compliance reporting confirms that approved editing and imputation methods were applied, and security compliance reporting verifies that designed access controls and the tamper-evident audit trail have been applied. These reports satisfy the SAF Capability 4.1.5 (Accountability) obligation and feed into VS-07.0 Governance and Compliance.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Produce edit-audit reports: every change attributable and reversible | Edit Audit Summary | SAF 4.1.5 |
| Report on disclosure-risk compliance for integration/enrichment | Disclosure-Risk Report | SAF-P11 |
| Report on methodology compliance (approved editing/imputation methods) | Methodology Compliance Report | SAF 4.1.5 |
| Report on security compliance: access controls, audit-trail integrity | Compliance Report (per cycle) | SAF-P10 |

### Continuous Improvement

The final management sub-process closes the governance loop by analyzing performance and quality data to identify and drive improvements. Quality trends across production cycles are examined: are error rates falling, is over-editing decreasing, is imputation quality improving, are coding completion rates rising? Improvement opportunities are identified — refining edit rules that generate false positives, recalibrating imputation models, automating manual edits that recur, improving the coding service for free text, and tuning selective-editing thresholds to reduce over-editing. These improvement recommendations are fed back to the design processes (Section 3), prioritized based on impact and feasibility, and tracked through subsequent design-implement-execute cycles. This is the SAF Capability 4.1.4 (Improve management) in action, and it connects to the GAMSO concept of transferring mature capabilities from innovation into production.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Analyze quality trends across production cycles | Improvement Recommendations Report | SAF 4.1.4 |
| Identify improvement opportunities: rule refinement, model recalibration, threshold tuning | Updated Design Inputs | SAF 4.1.4 |
| Feed recommendations back to design processes (Section 3) | Design feedback (closing the governance loop) | SAF 4.1.4 |
| Prioritize improvements based on impact and feasibility | Improvement Tracking Log | GAMSO Capability Mgmt |
| Track implementation of accepted improvements | Improvement Tracking Log | GAMSO Capability Mgmt |

```{mermaid}
%%| label: fig-8
%%| fig-cap: "Management Feedback Loop. Execution data flows through monitoring, quality assessment, methodology/version management, and audit processes. Continuous improvement feeds recommendations back to Design, closing the governance cycle."
%%| fig-width: 6
flowchart TD
    E["Execution\n(Section 5)<br/><em>data + paradata</em>"]

    M1["6.1 Monitor<br/>Process Performance<br/><em>edit/imputation rates</em>"]
    M2["6.2 Assess<br/>Data Quality<br/><em>quality improvement</em>"]
    M3["6.3 Manage Methodology<br/>& Version Lifecycle<br/><em>rules, versions</em>"]
    M4["6.4 Audit &<br/>Compliance Reporting<br/><em>edit auditability, privacy</em>"]
    M5["6.5 Continuous<br/>Improvement<br/><em>recommendations</em>"]

    D["Design<br/>(Section 3)<br/><em>updated rules & methods</em>"]

    E --> M1
    E --> M2
    M1 --> M2
    M2 --> M3
    M3 --> M4
    M4 --> M5
    M5 -->|"feedback loop"| D

    M1 -->|"dashboards"| PO["Process Owner"]
    M2 -->|"quality reports"| QM["Quality Manager"]
    M4 -->|"compliance reports"| VS07["VS-07.0\nGovernance"]

    style E fill:#ecfdf5,stroke:#059669
    style D fill:#f5f3ff,stroke:#7c3aed
    style M5 fill:#fef3c7,stroke:#d97706
```

## Business Services and Interfaces

The VS-03.0 business domain exposes the following services:

| Service | Direction | Consumers | Mapped Processes |
|---|---|---|---|
| **Error-Detection Service** | Internal (VS-02.0 → NSI) | Standardized data consumers, editing teams | 5.1 Conduct Error Detection |
| **Editing and Correction Service** | Internal | Editing teams, subject-matter analysts | 5.2 Perform Data Editing and Correction |
| **Imputation Service** | Internal | Editing teams, methodologists | 5.3 Impute Missing or Non-Response Data |
| **Derivation and Integration Service** | Internal | Editing teams, downstream analysts | 5.4 Derive Additional Variables |
| **Processed-Data Provisioning Service** | Internal (NSI → VS-04.0) | Estimation & modeling teams, data analysts | 5.5 Perform Quality Evaluation and Versioning |
| **Quality-Version Catalog Service** | Internal | All data consumers across the NSI | 6.3 Manage Methodology & Version Lifecycle |
| **Design and Methodology Service** | Internal | Methodologists, editing/imputation designers | 3.1–3.5 All design processes |

**Interface specifications:**

- **Processed-Data Provisioning Service** interface: event-driven notification ("Processed Data Registered") + catalog query API for downstream consumers to discover and access processed quality versions and their edit lineage
- **Editing and Correction Service** interface: review/adjudication workbench for analysts + edit-audit query API
- **Quality-Version Catalog Service** interface: search/browse API for quality versions, edit lineage, imputation flags, and derived-variable metadata

### Boundary Interface Specifications

The domain is loosely coupled (SAF-P07) to its neighbors through two steady-state interfaces. Specifying each boundary explicitly — the handover artefact, the metadata it must carry, the event that triggers it, and where responsibility transfers — makes the loose-coupling contract concrete and testable.

| Boundary | Handover Artefact | Required Metadata | Trigger Event | Responsibility Transfer |
|---|---|---|---|---|
| **VS-02.0 → VS-03.0** (intake) | Standardized Data (State #2) | Source-to-target mapping lineage, applied classification versions, recorded unit/currency/reference-period bases, list of unmapped/uncoded values for coding, definition-difference records, BIV classification | "Standardized Data Registered" event | VS-02.0 retains custody of the standardized artefact; VS-03.0 assumes responsibility for editing, imputation, derivation, interpretive coding, and value conversion on event receipt |
| **VS-03.0 → VS-04.0** (handover) | Processed Data (State #3) | Edit lineage (original value, rule, reason), imputation flags and methods, derived-variable formulae and classification, integration/linkage lineage, quality-improvement assessment, quality-version identifier, BIV classification | "Processed Data Registered" event | VS-03.0 retains custody of the processed version; VS-04.0 assumes responsibility for estimation, weighting, and analysis on event receipt |

Each interface exchanges a registered, immutable steady-state artefact plus its metadata — never internal working data — so neither side needs knowledge of the other's internal processing.

## Business Objects and Data Flow

```{mermaid}
%%| label: fig-9
%%| fig-cap: "Business Object Lifecycle across all four process types. Design objects govern implementation, which produces the pipeline that edits and enriches execution objects, which are assessed by management objects, which feed back to design."
%%| fig-width: 6
flowchart TB
    design["🔷 Design Artefacts<br/><small>Validation Rules · Imputation Methodology<br/>Derivation & Coding Specs · Versioning & Audit Policy</small>"]
    implement["🔧 Implementation Assets<br/><small>Editing & Imputation Engines · Derivation Pipeline<br/>Integration Component · Versioning Store</small>"]
    execute["⚡ Execution Objects"]
    manage["📊 Management Reports"]

    design -->|"govern building"| implement
    implement -->|"produces pipeline<br/>that processes"| execute
    execute -->|"assessed by"| manage
    manage -->|"feeds back to"| design

    subgraph execute_detail [" "]
        direction LR
        SD["Standardized Data<br/>(State #2)"]:::bo -->|"edited & enriched as"| PD["Processed Data<br/>(State #3)"]:::bo
    end

    execute --> execute_detail
    SD -->|generates| logs["Edit Lineage · Imputation Flags · Quality Versions"]

    classDef bo fill:#fbbf24,stroke:#b45309,color:#000
    style design fill:#f5f3ff,stroke:#7c3aed
    style implement fill:#dbeafe,stroke:#2563eb
    style execute fill:#fef9c3,stroke:#b45309
    style manage fill:#dcfce7,stroke:#16a34a
    style execute_detail fill:none,stroke:none
    style logs fill:#fff,stroke:#888,stroke-dasharray: 5 5
```


## Business Events

```{mermaid}
%%| label: fig-10
%%| fig-cap: "Event-Driven Choreography between the upstream domain (VS-02.0) and NSI teams, showing events across the Design → Implement → Execute → Manage cycle. The management phase closes the loop by feeding improvements back to design."
%%| fig-width: 6

sequenceDiagram
    participant US as Upstream (VS-02.0)
    participant NSI as NSI Teams
    participant PM as Process Mgmt

    rect rgb(245, 243, 255)
    Note over NSI: Design Phase
    NSI->>NSI: Define editing & validation rules, imputation<br/>methodology, derivation specs & versioning policy
    NSI-->>NSI: Design Artefacts Published
    end

    rect rgb(239, 246, 255)
    Note over NSI: Implementation Phase
    NSI->>NSI: Build editing/imputation engines, derivation<br/>& integration pipelines, versioning store
    NSI-->>NSI: Pipeline Production-Ready
    end

    rect rgb(236, 253, 245)
    Note over NSI,US: Execution Phase (per cycle)
    US-->>NSI: Standardized Data Registered event
    NSI->>NSI: Detect errors & diagnose quality
    NSI->>NSI: Edit, code & reconcile; impute gaps

    NSI->>NSI: Derive variables, convert units, integrate

    alt Quality version accepted
        NSI->>NSI: Evaluate quality, create immutable version,<br/>register lineage & metadata
        NSI-->>NSI: Processed Data Registered event
    else Quality insufficient
        NSI->>NSI: Re-edit / re-impute per review
    end
    end

    rect rgb(254, 243, 199)
    Note over PM: Management Phase
    PM->>PM: Monitor edit/imputation rates, assess quality<br/>improvement, produce audit reports
    PM-->>NSI: Improvement Recommendations
    end
```

<a id="vs-03-framework-mappings"></a>

## Framework Mappings

This reference table maps each process group of this document to the international frameworks (GSBPM, GAMSO, CSDA) and the SAF capability model. It is intended for architects and auditors; the narrative sections above do not depend on it.

| Process group | GSBPM | GAMSO | CSDA | SAF Capabilities |
|---|---|---|---|---|
| **Design** | Phase 1 (Specify Needs), Phase 2 (Design: 2.1–2.5) | Production (design activities), Capability Management | Data Governance, Metadata Management, Data Quality | 1.1.2 Design statistics product, 2.1.2 Metadata management, 2.1.3 Statistical quality management |
| **Implementation** | Phase 3 (Build: 3.1–3.7) | Capability Management | Data Processing (setup), Data Governance (configuration) | 1.1.3 Build statistics product, 3.2.1 Application development, 3.2.2 Functional management |
| **Execution** | Phase 5 (Process: 5.3 Review & validate, 5.4 Edit & impute, 5.5 Derive new variables, 5.8 Finalise data files; 5.1 Integrate) | Production (execution) | Data Processing (execution) | 2.1.2 Metadata management, 2.1.3 Statistical quality management |
| **Management** | Overarching processes (Quality Management, Metadata Management) | Corporate Support (Quality Management, Data Management, Metadata Management), Capability Management (improvement) | Data Quality, Data Governance, Traceability | 2.1.3 Statistical quality management, 4.1.4 Improve management, 4.1.5 Accountability |

## Applying This to Your NSI

### Maturity Assessment Checklist

Use this checklist to assess your NSI's maturity across all four process types — not just execution.

**Design Maturity**

- [ ] Do we have documented error-detection and editing rules with a selective-editing strategy?
- [ ] Do we have a formal imputation methodology with mandated imputation flags?
- [ ] Do we have documented derivation specifications and a coding methodology for free-text values?
- [ ] Do we have integration/linkage rules with a disclosure-risk assessment design?
- [ ] Do we have a quality-versioning and edit-audit-trail policy defined before editing begins?

**Implementation Maturity**

- [ ] Are our editing rules built from design specifications (not ad-hoc fixes)?
- [ ] Do our imputation services flag every imputed value with its method?
- [ ] Is edit-lineage capture (original value, rule, reason, actor) automated for every change?
- [ ] Can a quality version be reproduced from the standardized input plus the recorded rules?
- [ ] Do we have a formal testing process (technical, edit-impact, reproducibility, imputation evaluation)?

**Execution Maturity**

- [ ] Do we run error detection and selective-editing diagnostics each cycle?
- [ ] Do we record the original value, rule, and reason for every edit?
- [ ] Do we flag imputed values and never overwrite observed values?
- [ ] Do we document the formula and inputs for every derived variable and conversion?
- [ ] Do we register every processed dataset as an immutable, identified quality version?

**Management Maturity**

- [ ] Do we track KPIs (edit rate, imputation rate, over-editing) across cycles?
- [ ] Do we evaluate quality improvement against the State #2 baseline?
- [ ] Do we govern editing-rule and imputation-model versions and the quality-version store?
- [ ] Do we produce edit-audit, disclosure-risk, and methodology-compliance reports?
- [ ] Do we have a formal improvement process that feeds back into design?

### End-to-End Scenarios

Each scenario walks through **all four process types**, demonstrating how the governance pattern works in practice.

#### Scenario A: Labour Force Survey (Coding, Editing, and Imputation)

**Design Phase:** Editing methodologists define consistency rules (e.g., age vs. labour-market status, hours vs. employment status) and a selective-editing strategy. Imputation specialists design regression imputation for item non-response on income, with constraints keeping imputed income in the respondent's plausible band. A coding methodology is designed for the free-text occupation strings handed over from VS-02 (ISCO-08, computer-assisted with a 0.85 confidence threshold, expert review below it). The versioning policy and edit audit-trail requirements are set.

**Implementation Phase:** Data engineers build the consistency-check and editing engine, configure the ISCO-08 coding service with its review queue, configure the income imputation model, and stand up the quality-version store. The pipeline is tested on a synthetic sample; the edit-impact test confirms edits move quality in the intended direction, the reproducibility test regenerates an identical version, and imputation is evaluated against a holdout sample (RMSE within target).

**Execution Phase:** For cycle Q3-2026, a Standardized Data Registered event arrives for 42,000 LFS returns. Error detection flags inconsistencies and outliers; auto-corrections are applied and high-impact records adjudicated. The 42,000 free-text occupations are coded to ISCO-08 (88% auto-coded, the rest computer-assisted and manually reviewed). Income non-response (9%) is imputed and flagged. Employment-status is harmonized to the ILO definition per the reconciliation rule. A quality version is created with full edit lineage and registered; VS-04.0 is notified.

**Management Phase:** Edit rate is 6.2%, imputation rate 9%, over-editing indicator low (selective editing working). Coding completion is 99.7%; a holdout re-check shows imputation RMSE stable. Improvement recommendations: refine two consistency rules generating false positives; retrain the occupation coder with this cycle's reviewed cases. Recommendations fed back to design.

#### Scenario B: Tax Register to Business Statistics (Editing, Conversion, Integration, Derivation)

**Design Phase:** The team designs outlier and consistency rules for turnover and employment, a value-reconciliation rule for the definition difference VS-02 recorded between the survey and VAT register, and conversion rules to turn turnover (recorded by VS-02 as "thousands of EUR" on a fiscal-year basis) into units on a calendar-year basis. Derived indicators (turnover-per-employee, productivity index) are specified with formulae and classification, and linkage rules join the tax data to the structural business survey on the SBR key.

**Implementation Phase:** Engineers build the editing engine, the unit/period conversion routines, the integration component (SBR-key linkage with conflict resolution), and the derivation calculators. Edit-impact and reproducibility tests pass; the conversion routine is checked so the original value remains recoverable from lineage.

**Execution Phase:** Q3-2026: a Standardized Data Registered event arrives for 2,347,891 tax records. Outliers and duplicates are detected and corrected with full lineage. Turnover is converted to units on the calendar year (conversion factor and original value stored), the tax and survey sources are integrated on the SBR key with the reconciliation rule applied where they disagree, and turnover-per-employee is derived. A quality version `PD-BUS-2026Q3-001` is created with lineage to `SD-BUS-2026Q3-001`, and VS-04.0 is notified.

**Management Phase:** Edit rate 1.8%, conversion applied to 100% of turnover with original values preserved, reconciliation applied to 12,400 linked units. No-residual-violation check passes. Disclosure-risk report confirms the linkage stays within assessed bounds. Improvement recommendation: tighten the outlier band for one NACE class; document a recurring reconciliation case as a standing rule. Recommendations fed back to design.

#### Scenario C: Web-Scraped Price Data (Coding, Imputation, Derivation)

**Design Phase:** The team designs the product classification (COICOP-2018) handed over from VS-02 for the free-text product names that had no source code, including an ML-assisted classifier with a confidence threshold and a review workflow. Currency-to-EUR and unit-to-standard-quantity conversion rules are designed from the bases VS-02 recorded, an imputation rule fills gaps where a product was not scraped on a given day (carry-forward with a staleness limit), and a daily price-index input is derived.

**Implementation Phase:** Engineers configure the COICOP classifier and review queue, the currency/unit conversion routines, the carry-forward imputation with its staleness flag, and the derivation of the index input. The classifier is evaluated against a manually-classified sample (90% agreement); below-threshold products route to review.

**Execution Phase:** For 2026-03-15, a Standardized Data Registered event arrives for 11,875 records. Products without a source code are classified to COICOP (95% above threshold, 5% reviewed). Prices are converted to EUR and standard units (original values preserved in lineage). Missing daily prices are imputed by carry-forward and flagged with staleness. The daily index input is derived. A quality version is created with full lineage and registered; VS-04.0 is notified.

**Management Phase:** Coding completion 99.2%, imputation rate (carry-forward) 4.8% with staleness within limits, conversion applied to all prices with originals preserved. A holdout check on classification shows 93% accuracy. Improvement recommendations: retrain the classifier for one recurring misclassified category; tighten the carry-forward staleness limit. Recommendations fed back to design.

## VS-04.0 Estimation, Analysis, and Statistical Modeling

### Purpose and Scope

This document specifies the complete business layer for the **Estimation and closed-loop** business domain, corresponding to the *VS-04.0 Estimation, Analysis, and Statistical Modeling Value Stream*. It also covers 4 governance process types:

- **Design** — how the estimation, weighting, and analytical approach is specified and planned (produces metadata)
- **Implementation** — how the estimation and analysis pipeline is built, configured, and tested (produces the execution process)
- **Execution** — how data is operationally weighted, estimated, modeled, and validated (produces statistical data)
- **Management** — how the domain is monitored, quality-assessed, and improved (produces quality reports)

::: {.callout-warning title="Out of Scope"}
Application and Technology layer specifications are out of scope for this document. Combining multiple analyses into integrated and composite statistical products is out of scope — it belongs to VS-05.0 Statistical Product Composition. Final disclosure control for publication and dissemination belongs to VS-06.0. VS-04 produces validated statistics with initial confidentiality protection; it does not compose products or publish them.
:::





*A note on numbering:* each `VS-0x.y` below is both a value stream stage (*what value* is added) and a business process (*how* it is done); the numbering maps one-to-one. See the key-concepts box above.



### Position in the Statistical Value Chain

VS-04.0 is the fourth primary value stream — it receives Processed Data from VS-03.0 and applies statistical methods, estimation techniques, and analytical models to turn it into representative results that describe real-world phenomena. It is the "Estimate & Analyze Information" orchestration stage where data becomes statistical information.

```{mermaid}
%%| label: fig-1
%%| fig-cap: "Value Stream Context Map. VS-04.0 is highlighted as the estimation-and-analysis stage that turns processed microdata into representative statistics."
%%| fig-width: 6


flowchart TD
    subgraph primary["Primary Value Streams"]
        direction LR
        VS01["VS-01.0
        Data Acquisition
        & Ingestion"]
        VS02["VS-02.0
        Data Standardization
        & Integration"]
        VS03["VS-03.0
        Data Editing
        & Enrichment"]
        VS04["**VS-04.0**
        Estimation, Analysis
        & Modeling"]:::highlight
        VS05["VS-05.0
        Statistical Product
        Composition"]
        VS06["VS-06.0
        Dissemination
        & Service Delivery"]
        VS01 --> VS02 --> VS03 --> VS04 --> VS05 --> VS06
    end

    subgraph supporting["Supporting Value Streams"]
        VS07["VS-07.0
        Governance &
        Compliance"]
        VS08["VS-08.0
        Innovation &
        Methodology"]
        VS09["VS-09.0
        Infrastructure &
        Platform Enablement"]
        VS10["VS-10.0
        Customer &
        Stakeholder Engagement"]
    end

    supporting -.->|"enables"| primary

    classDef highlight fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
```

### Steady State Transition

VS-04.0 transitions data from **Steady State #3 (Processed Data)** — edited, complete, enriched microdata — to **Steady State #4 (Output Data / Statistics)** — aggregated and analyzed statistics with estimates calculated, accuracy and quality indicators produced, lineage documented, internal review completed, and initial confidentiality measures applied so the output can potentially be released.

```{mermaid}
%%| label: fig-2
%%| fig-cap: "Steady State Transition from Processed Data to Output Data through the estimation and analysis service at the domain boundary. State #4 is shared with VS-05.0 Statistical Product Composition."
%%| fig-width: 6
flowchart LR
    subgraph upstream["Upstream Domain (VS-03.0)"]
        PD["Processed Data
        (State #3)"]
    end

    subgraph boundary["Estimation & Analysis Boundary"]
        QG["Estimation & Analysis Service
        (Weighting, Estimation, Aggregation,
        Modeling, Validation, Disclosure control)"]
    end

    subgraph internal["Output Domain (VS-04.0)"]
        OD["Output Data / Statistics
        (State #4)"]
    end

    PD --> QG --> OD

    style internal fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
    style upstream fill:#7d7d7d,color:#fff,stroke:#1d4ed8,stroke-width:1px
    style boundary fill:#FFF,stroke-dasharray:5,5

```

::: {.callout-tip title='Output quality criteria (Examples)*'}
- Estimation/analytical approach selected and justified for the analytical objective
- Weighting and calibration applied to correct for sample bias, non-response, and coverage
- Estimates and aggregates calculated with accuracy measures (sampling error, confidence intervals)
- Model-based analyses conducted where applicable, with diagnostics documented
- Results validated for statistical soundness and coherence; methodology documented
- Initial statistical disclosure control applied so the output can potentially be released
- Full lineage from each statistic back to the processed source data and the method applied
:::

::: {.callout-important title="The methodological discipline — insight, transparently produced"}
VS-04 does not change microdata values; it **computes statistics from them**. The output is a new kind of object — estimates, weights, aggregates, model results. The guarantee here is **methodological transparency, reproducibility, and statistical soundness**: every estimate carries the methodology and parameters that produced it, an accuracy measure (sampling error, confidence interval, or model diagnostic), and lineage to its inputs, so that any published figure can be regenerated and defended. Fitness for purpose and coherence with related statistics are explicit acceptance criteria.
:::

::: {.callout-note title="Inherited from VS-03.0"}
VS-04 receives Processed Data **plus** the metadata VS-03 attached — edit lineage, derived-variable definitions, and **imputation flags**. The imputation flags matter here: estimation must reflect the additional uncertainty that imputed values introduce (e.g., via variance estimation that accounts for imputation), and the edit/derivation lineage is carried through so every estimate remains traceable to its original observed and imputed inputs.
:::


### The Four-Process Governance Pattern



```{mermaid}
%%| label: fig-3
%%| fig-cap: "The Four-Process Governance Pattern. Each process type produces a distinct artefact class. The cycle closes when Management findings feed back into Design improvements."
%%| fig-width: 6
flowchart LR
    D["**Design**
    _provides metadata_

    Estimation & weighting methodology,
    model specs, validation &\ndisclosure-control policy"]
    I["**Implement**
    _provides the execution process_

    Configured weighting/estimation engines,
    modeling environment, variance & SDC tools"]
    E["**Execute**
    _provides the statistical data_
    Weighted, estimated & modeled outputs,
    accuracy measures, methodology lineage"]
    M["**Manage**
    _provides quality reports_
    Accuracy & coherence dashboards, revision
    analyses, improvement recommendations"]

    D -->|"design artefacts
    guide building"| I
    I -->|"production-ready
    process"| E
    E -->|"data & process logs
    for assessment"| M
    M -->|"improvement
    feedback"| D

    style D fill:#7c3aed,color:#fff,stroke:#6d28d9
    style I fill:#2563eb,color:#fff,stroke:#1d4ed8
    style E fill:#059669,color:#fff,stroke:#047857
    style M fill:#d97706,color:#fff,stroke:#b45309
```




### Governing Principles

The following principles directly govern the VS-04.0 business domain:

| Principle | Statement | Application to VS-04.0 |
|---|---|---|
| **SAF-P01** | Actively participate in open source to maintain collective control over statistical processes | NSIs should contribute to open source communities for estimation, weighting, and modeling tooling (e.g., calibration and variance-estimation libraries), ensuring collective control over critical methodological capabilities rather than vendor dependence. |
| **SAF-P07** | Implement loosely coupled processes and systems | The estimation domain must be independent from upstream editing and downstream composition. Output Data (State #4) serves as a decoupling interface — downstream consumers access validated statistics without knowledge of the estimation internals. |
| **SAF-P08** | Data is shared property | Output statistics and output microdata, once validated, are available to all authorized consumers. Estimation should not be duplicated across products when the same validated output can serve multiple purposes. |
| **SAF-P09** | No data without metadata and classification | Every estimate carries metadata: the methodology and parameters applied, the weights used, accuracy measures (sampling error, confidence interval), the reference population, and a classification for derived statistics. This is what makes results transparent and reproducible. |
| **SAF-P10** | Security By Design | Access controls, integrity verification, and a tamper-evident record of methods and parameters are embedded in the estimation pipeline so that every published figure is attributable and reproducible, not added as an afterthought. |
| **SAF-P11** | Privacy By Design | Initial statistical disclosure control is applied to outputs at this stage, and the disclosure risk of estimates and any output microdata is assessed by design, so the result can potentially be released. |

::: {.callout-note title="Cross-cutting principle application"}
Several principles cut across all four process types. SAF-P09 (no data without metadata and classification) is the backbone of methodological transparency: Design defines the methodology and required output metadata, Execute captures the method, parameters, weights, and accuracy measures for every estimate, and Manage assesses output quality and coherence. SAF-P10 (Security By Design) governs the tamper-evident record of methods and the reproducibility of outputs across Execution (Sections 5.1–5.5). SAF-P11 (Privacy By Design) applies especially to validation and disclosure control (Section 5.5), where the output's disclosure risk is assessed before handover. SAF-P07 (loosely coupled) governs both the State #3 intake interface from VS-03.0 and the State #4 handover interface to VS-05.0.
:::

### Capability Foundations

VS-04.0 draws on the following SAF capabilities:

| Capability Group | Capabilities | Role in VS-04.0 |
|---|---|---|
| **1.1 Statistical design and build** | 1.1.2 Design statistics product, 1.1.3 Build statistics product | Design the estimation/weighting methodology and analytical models, and build the estimation pipeline |
| **2.1 Data management** | 2.1.1 Data lifecycle management, 2.1.2 Metadata management, 2.1.3 Statistical quality management, 2.1.4 Statistical register management | Manage data, methodology metadata, and quality; assess accuracy and coherence; use registers for calibration totals |
| **3.2 Computerization and automation** | 3.2.1 Application development, 3.2.2 Functional management | Build and maintain weighting, estimation, aggregation, and modeling engines |
| **3.3 Security and Privacy** | 3.3.1 Privacy management, 3.3.2 Security planning | Apply statistical disclosure control and assess output disclosure risk |
| **4.1 Governance** | 4.1.1 Strategy and governance, 4.1.2 Policy and planning, 4.1.4 Improve management, 4.1.5 Accountability | Govern the domain, steward estimation methodology, plan improvements, report on reproducibility and compliance |

### Metadata Perspective

It is considered that metadata is an essential product of the Design phase and a critical concern of every other phase. In this domain, metadata is what makes a published figure defensible: every estimate must carry the method, parameters, weights, and accuracy that produced it. The table below consolidates the metadata produced across all four process types, covering both data metadata (about the outputs) and process metadata or paradata (about how the process runs).

| Process Type | Data Metadata Produced | Process Metadata (Paradata) Produced |
|---|---|---|
| **Design** | Estimation/weighting methodology, calibration totals & sources, aggregation specs, model specifications, validation & SDC policy | Design decisions log, methodology version, review and approval records |
| **Implement** | Engine configurations, weighting/estimation parameters, model parameters, variance-estimation settings, SDC parameters | Build log, test results, reproducibility-test outcomes, deployment approvals |
| **Execute** | Per-estimate methodology, weights, accuracy measures (sampling error, CI), model diagnostics, reference population, applied-SDC record | Operator identity, timing, software/version, parameter values, run identifiers |
| **Manage** | Accuracy & coherence assessments, revision analyses, lineage assessments, trend analyses | Accuracy dashboards, coherence reports, improvement decisions, audit findings |


## Business Roles and Actors



| Role                        | Process Orientation | Description                                                                                       |
|-----------------------------|---------------------|---------------------------------------------------------------------------------------------------|
| **Upstream Data Provider (VS-03.0)** | External (internal NSI) | Supplies Processed Data (State #3) with edit/imputation lineage to the estimation domain |
| **Methodology Authority**   | External            | Sets the estimation, weighting, and analytical methods the NSI conforms to (e.g., methodology unit, Eurostat guidance) |
| **Estimation Methodologist**| Design              | Designs the estimation strategy, weighting/calibration methodology, and accuracy-measurement approach |
| **Model Designer**          | Design              | Specifies analytical and forecasting models, their inputs, assumptions, and diagnostics            |
| **Disclosure-Control Designer** | Design          | Designs the statistical disclosure control rules and disclosure-risk criteria for outputs           |
| **Data Engineer**           | Implementation      | Builds and configures weighting, estimation, aggregation, and modeling engines and the pipeline    |
| **System Configurator**     | Implementation      | Configures estimation services, calibration-total sources, and access controls                    |
| **Test Manager**            | Implementation      | Plans and executes testing of the estimation pipeline (technical, reproducibility, benchmark)      |
| **Process Owner**           | Management          | Accountable for the end-to-end performance of the estimation and analysis domain                   |
| **Compliance Officer**      | Management          | Ensures reproducibility and disclosure-risk compliance, produces audit reports                     |
| **Quality Manager**         | Management          | Monitors accuracy/coherence KPIs, produces quality reports, and drives continuous improvement      |
| **Survey Statistician**     | Execution           | Applies the designed weighting/calibration and computes estimates with accuracy measures           |
| **Analyst / Modeler**       | Execution           | Conducts model-based analysis, regression, and forecasting, and documents diagnostics              |
| **Subject-Matter Reviewer** | Execution           | Reviews results for plausibility, coherence, and fitness for purpose, and signs off                |
| **Data Steward**            | Execution           | Registers output datasets and versions, manages metadata entries, and applies access controls      |



## Design Processes — "provides metadata"

*Framework alignment: GSBPM Phases 1–2 — see [Framework Mappings](#vs-04-framework-mappings).*

The design phase produces the **metadata artefacts** that govern all subsequent phases — the estimation strategy, weighting/calibration methodology, aggregation and model specifications, and the validation and disclosure-control policy. Without well-designed methods, estimation becomes ad-hoc and indefensible, and management has no baseline to measure accuracy and coherence against.

### Design Estimation Strategy and Accuracy Approach

The starting point is choosing how the statistics will be estimated. This sub-process selects the estimation strategy appropriate to the source and analytical objective — design-based estimation for sample surveys, register-based aggregation, or model-assisted/model-based estimation for small domains — and defines the **accuracy-measurement** approach: how sampling error and confidence intervals are computed, including how the uncertainty introduced by VS-03 imputation is reflected in variance estimation. The team defines the target parameters, reference populations, and domains of estimation, aligned with GSBPM 2.5 (Design processing and analysis).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Select estimation strategy per source and objective (design-based / register-based / model-based) | Estimation Strategy Document | GSBPM 2.5 |
| Define target parameters, reference populations, and domains of estimation | Estimation Specification | GSBPM 2.5 |
| Define accuracy-measurement approach (sampling error, CI), reflecting imputation uncertainty | Accuracy Measurement Plan | GSBPM 2.5 |
| Define coherence criteria with related and prior statistics | Coherence Criteria | GAMSO QM |

::: {.callout-tip title="**NSI Example — Labour Force Survey:**"}
The LFS team designs a design-based estimation strategy for the employment rate, with calibration to population totals by age, sex, and region, and a variance estimator (e.g., a linearization or replication method) that accounts for the survey design and for income/non-response imputation flagged in VS-03. Target parameters and the domains of estimation (national and NUTS-2) are specified.
:::


### Design Weighting and Calibration Methodology

This sub-process designs how sample bias, non-response, and coverage errors are corrected through weighting. The team specifies the design weights, the non-response adjustment model, and the calibration method (e.g., calibration to known population totals from registers), including the auxiliary variables and calibration totals to be used and their authoritative sources. Bounds and acceptance constraints on weights are defined to prevent extreme weights, aligned with GSBPM 2.5.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Specify design weights and non-response adjustment | Weighting Specification | GSBPM 2.5 |
| Specify calibration method, auxiliary variables, and calibration totals (with sources) | Calibration Specification | GSBPM 2.5 |
| Define weight bounds and acceptance constraints | Weight Constraint Policy | GSBPM 2.5 |
| Define the authoritative source and version for calibration totals | Calibration-Total Source Register | CSDA Reference Data |

::: {.callout-tip title="**NSI Example — Household Survey:**"}
The household survey calibration is designed to population totals by age × sex × region drawn from the population register, with a generalized regression (GREG) calibration and weight bounds to cap the calibration factor, so that weighted demographic margins reproduce the register while extreme weights are avoided.
:::

### Design Aggregation and Model Specifications

This sub-process specifies what is computed. For aggregation, each output statistic is defined by its formula, the domains/breakdowns, and rounding/units conventions. For analysis, model-based methods (regression, time-series/forecasting, small-area models) are specified with their inputs, assumptions, and the diagnostics that must be produced and checked. Each output statistic is given its metadata and classification per SAF-P09, aligned with GSBPM 2.5.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Specify output aggregates: formulae, domains/breakdowns, units, rounding | Aggregation Specification | GSBPM 2.5 |
| Specify analytical/forecasting models: inputs, assumptions, diagnostics | Model Specification | GSBPM 2.5 |
| Define metadata and classification for every output statistic | Output-Statistic Metadata Standard | SAF-P09 |
| Define seasonal adjustment / time-series treatment where applicable | Time-Series Treatment Spec | GSBPM 2.5 |

### Design Validation and Disclosure-Control Policy

This sub-process designs how results are validated and protected before handover. Validation criteria cover statistical soundness (plausibility, consistency, model diagnostics within bounds), coherence with related and prior statistics, and the revision policy. The **statistical disclosure control (SDC)** policy is designed — disclosure-risk criteria for tables and any output microdata, and the protection methods (suppression, rounding, perturbation) — so the output reaches a state where it can potentially be released, aligned with GSBPM 6 design and SAF-P11. Reproducibility is designed in: an output must be regenerable from the processed input plus the recorded methodology and parameters.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define validation criteria: soundness, coherence, model diagnostics, revision policy | Validation Policy | GAMSO QM |
| Define disclosure-risk criteria and SDC protection methods | Disclosure-Control Policy | SAF-P11 |
| Define output metadata and methodology-documentation requirements | Output Documentation Standard | SAF-P09 |
| Design reproducibility: regenerate outputs from inputs + methodology + parameters | Reproducibility Design | SAF-P10 |

### Design Quality-Measurement and Versioning Framework

The final design sub-process ensures accuracy is measured and outputs are traceable. It defines the quality indicators to be produced (sampling error, coefficient of variation, response/coverage rates, model fit), the **output-versioning** policy (how versions are identified, what triggers a revision, immutability and retention), the lineage requirements from each statistic back to its processed inputs and the method applied, and the role-based access controls for outputs in line with SAF-P10.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define quality indicators (sampling error, CV, response/coverage, model fit) | Quality Indicator Set | GAMSO QM |
| Define output-versioning and revision policy | Versioning Policy | CSDA Traceability |
| Define lineage from each statistic to processed inputs and method | Lineage Specification | CSDA Traceability |
| Design role-based access control for outputs | Access Control Design | SAF-P10 |

```{mermaid}
%%| label: fig-4
%%| fig-cap: "Design Process Decomposition. The processed data model, methodology set, calibration totals, and framework standards flow into five design sub-processes, producing metadata artefacts that govern Implementation, Execution, and Management."
%%| fig-width: 6
flowchart TB
    subgraph inputs["Inputs"]
        PM["Processed Data Model<br/><small>(State #3 + imputation flags)</small>"]
        FW["Framework Standards<br/><small>GSBPM · GAMSO · CSDA</small>"]
        METH["Methodology Set<br/><small>Estimation · Weighting · Models</small>"]
        REG["Calibration Totals<br/><small>Registers / reference data</small>"]
    end

    subgraph design["Design Sub-Processes"]
        D1["3.1 Estimation Strategy<br/>& Accuracy Approach"]
        D2["3.2 Weighting &<br/>Calibration Methodology"]
        D3["3.3 Aggregation &<br/>Model Specs"]
        D4["3.4 Validation &<br/>Disclosure-Control Policy"]
        D5["3.5 Quality-Measurement<br/>& Versioning Framework"]
    end

    subgraph outputs["Metadata Artefacts"]
        O1["Estimation Strategy"]
        O2["Weighting & Calibration Spec"]
        O3["Aggregation & Model Specs"]
        O4["Validation & SDC Policy"]
        O5["Quality & Versioning Policy"]
    end

    PM --> D1
    METH -.->|inform| design
    FW -.->|inform| design
    REG --> D2

    D1 --> D2 --> D3 --> D4 --> D5

    D1 --> O1
    D2 --> O2
    D3 --> O3
    D4 --> O4
    D5 --> O5

    outputs -->|govern| NEXT["Implementation (§4) · Execution (§5)<br/>measured by Management (§6)"]

    style design fill:#f5f3ff,stroke:#7c3aed
    style outputs fill:#ede9fe,stroke:#7c3aed
```

## Implementation Processes — "provides the execution process"

*Framework alignment: GSBPM Phase 3 (Build) — see [Framework Mappings](#vs-04-framework-mappings).*

The implementation phase takes the metadata artefacts from Design and **builds, configures, and tests** the production-ready estimation and analysis pipeline. Nothing runs operationally until this phase is complete.

### Build Weighting and Calibration Engines

This sub-process turns the weighting and calibration designs into operational tools. The weighting engine is built or configured to compute design weights and non-response adjustments, and the calibration engine to calibrate to the designed totals using the specified auxiliary variables, enforcing the weight bounds. The calibration-total connections are configured to the authoritative register/reference sources with version pinning, so the totals used are recorded and reproducible. All weighting logic is version-controlled in line with SAF-P10, following GSBPM 3.1–3.2.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build/configure the weighting engine (design weights, non-response adjustment) | Configured weighting engine | GSBPM 3.2 |
| Build/configure the calibration engine with auxiliary variables and bounds | Configured calibration engine | GSBPM 3.2 |
| Configure calibration-total connections (versioned register sources) | Calibration-total integration | CSDA Reference Data |
| Version-control all weighting/calibration logic | Versioned methodology repository | SAF-P10 |

::: {.callout-tip title="**NSI Example — Household Survey:**"}
The team configures a GREG calibration engine that pulls age × sex × region totals from a pinned version of the population register, applies weight bounds, and records the calibration totals and convergence diagnostics with every run so the weighting is reproducible.
:::

### Build Estimation and Aggregation Pipelines

The designed estimation and aggregation specifications are implemented as automated services. The estimation engine computes the target parameters with the designed accuracy measures, and the **variance-estimation** component computes sampling errors and confidence intervals — accounting for the survey design and for imputation uncertainty using the VS-03 imputation flags. The aggregation pipeline computes the specified output aggregates across the designed domains with the rounding/units conventions. Every output is produced with its methodology, parameters, weights, and accuracy measure attached, following GSBPM 3.2.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build the estimation engine for the designed target parameters | Estimation pipeline | GSBPM 3.2 |
| Build the variance-estimation component (design + imputation uncertainty) | Variance/accuracy component | GSBPM 3.2 |
| Build the aggregation pipeline (domains, units, rounding) | Aggregation pipeline | GSBPM 3.2 |
| Attach methodology, weights, and accuracy measure to every output | Output metadata binding | SAF-P09 |

### Build Modeling Environment, Validation, and SDC Tooling

This sub-process implements model-based analysis, validation, and disclosure control. The modeling environment is built/configured to run the specified analytical, forecasting, and small-area models with their diagnostics, and (where applicable) seasonal adjustment. Validation tooling implements the designed soundness and coherence checks, including comparison against prior periods and related statistics. The **SDC tooling** implements the designed disclosure-risk checks and protection methods (suppression, rounding, perturbation). The output-versioning store is built so each accepted output version is immutable, identified, reproducible from inputs plus methodology, and accompanied by its lineage. Event notifications are configured to alert downstream consumers (VS-05.0) when an output version is registered.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build/configure the modeling environment (models, diagnostics, seasonal adjustment) | Modeling environment | GSBPM 3.2 |
| Implement validation tooling (soundness, coherence, prior-period comparison) | Validation tooling | GSBPM 3.2 |
| Implement SDC tooling (disclosure-risk checks, suppression/rounding/perturbation) | SDC tooling | SAF-P11 |
| Build the output-versioning store (immutable, identified, reproducible) | Versioning store | CSDA Traceability |
| Configure "Output Data Registered" event for downstream consumers | Event publication | GSBPM 3.2 |

### Test and Validate the Pipeline

Before the pipeline goes into production, it must be rigorously verified. Technical testing covers all individual components — weighting, calibration, estimation, variance, aggregation, modeling, validation, SDC, and versioning store (GSBPM 3.5). Integration testing validates the end-to-end flow from processed intake through weighting, estimation, modeling, validation, SDC, to versioned registration. A **reproducibility test** confirms an output can be regenerated identically from the processed input plus the recorded methodology and parameters; a **benchmark/back-series test** compares results against a known or prior-period benchmark; and accuracy measures are checked against expectations. The phase concludes with finalization of the production system and documentation of operational procedures (GSBPM 3.6–3.7).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Technical testing of all individual components | Unit test reports | GSBPM 3.5 |
| Integration testing: end-to-end flow from processed intake to versioned registration | Integration test report | GSBPM 3.5 |
| Reproducibility test (regenerate an output from inputs + methodology) | Reproducibility report | GSBPM 3.6 |
| Benchmark / back-series test against known or prior results | Benchmark test report | GSBPM 3.6 |
| Check accuracy measures and model diagnostics against expectations | Accuracy verification report | GSBPM 3.6 |
| Finalize production system and document operational procedures | Operational Procedures Manual, Production-Ready Pipeline | GSBPM 3.7 |

```{mermaid}
%%| label: fig-5
%%| fig-cap: "Implementation Pipeline from design artefacts through build/configure/test to production-ready system."
%%| fig-width: 6
flowchart LR
    subgraph design_artefacts["Design Artefacts (from Section 3)"]
        DA1["Estimation\nStrategy"]
        DA2["Weighting &\nCalibration Spec"]
        DA3["Aggregation &\nModel Specs"]
        DA4["Validation &\nSDC Policy"]
        DA5["Quality &\nVersioning Policy"]
    end

    subgraph build["Build & Configure"]
        B1["4.1 Build Weighting\n& Calibration Engines"]
        B2["4.2 Build Estimation\n& Aggregation Pipelines"]
        B3["4.3 Build Modeling,\nValidation & SDC"]
    end

    subgraph test["Test & Validate"]
        T1["4.4 Technical\nTesting"]
        T2["4.4 Reproducibility\n& Benchmark"]
        T3["4.4 Accuracy\nVerification"]
    end

    subgraph output["Production-Ready"]
        PR["Operational\nEstimation\nPipeline"]
        OP["Operational\nProcedures"]
    end

    DA1 & DA2 --> B1
    DA1 & DA3 --> B2
    DA3 & DA4 & DA5 --> B3

    B1 & B2 & B3 --> T1 --> T2 --> T3
    T3 --> PR & OP

    PR -->|"ready for"| EXEC["Execution\n(Section 5)"]

    style build fill:#eff6ff,stroke:#2563eb
    style test fill:#dbeafe,stroke:#2563eb
```

## Execution Processes — "provides the statistical data"

*Framework alignment: the later GSBPM phases for this domain — see [Framework Mappings](#vs-04-framework-mappings).*

The execution phase runs the **designed and implemented pipeline** operationally for each production cycle. This corresponds to the five VS-04 value stream stages. In a mature steady state, much of the work has been pre-designed (Section 3) and pre-built (Section 4) — execution focuses on running the cycle, computing weights/estimates/models, and capturing the methodology, parameters, and accuracy measures so that every output is reproducible and defensible.

### Confirm Estimation and Analytical Approach

**Value created:** *The right, pre-approved method selected for this cycle's data and objective.*

When a "Processed Data Registered" event is received from VS-03.0, execution begins by confirming the estimation and analytical approach for the cycle. In a mature steady state the methodology has been designed (Section 3), so per-cycle execution confirms or selects the pre-approved approach for the data at hand, verifies that the calibration totals and reference sources are current, and confirms that the target parameters and domains apply. Significant changes (a new domain, a methodology revision) trigger a return to the design process rather than ad-hoc adaptation. This applies GSBPM 2.5/5.6 in their recurrent form.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Confirm or select the pre-approved estimation/analytical approach for the cycle | Confirmed approach for cycle | GSBPM 2.5 |
| Verify calibration totals and reference sources are current | Reference-source confirmation | CSDA Reference Data |
| Confirm target parameters and domains of estimation | Confirmed estimation scope | GSBPM 5.6 |
| Flag methodology changes for design review | Methodology-change exception (if any) | GAMSO QM |

::: {.callout-tip title="**NSI Example — Labour Force Survey:**"}
For cycle Q3-2026 the LFS team confirms the design-based estimation strategy and the calibration totals (latest population-register extract by age × sex × region), and confirms the domains (national and NUTS-2). No methodology change is needed, so the cycle proceeds without a return to design.
:::

### Apply Weighting and Calibration

**Value created:** *Bias from sampling, non-response, and coverage corrected so results represent the population.*

This sub-process computes the weights, aligned with GSBPM 5.6 (Calculate weights). The weighting engine applies the design weights and non-response adjustment, and the calibration engine calibrates to the confirmed population totals using the designed auxiliary variables, enforcing the weight bounds. Calibration convergence and the resulting weight distribution are checked against the designed constraints, and the calibration totals, auxiliary variables, and convergence diagnostics are recorded so the weighting is reproducible.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Compute design weights and non-response adjustment | Adjusted weights | GSBPM 5.6 |
| Calibrate to confirmed population totals with designed auxiliary variables | Calibrated weights | GSBPM 5.6 |
| Check convergence and weight distribution against bounds | Weight diagnostics | GSBPM 5.6 |
| Record calibration totals, auxiliaries, and diagnostics as lineage | Weighting lineage | SAF-P09 |

::: {.callout-tip title="**NSI Example — Household Survey:**"}
The GREG calibration converges in 6 iterations; weighted margins reproduce the register totals by age × sex × region, the calibration factor stays within the designed bounds, and the totals and diagnostics are stored with the run.
:::

### Estimate and Aggregate Data

**Value created:** *Representative statistics and aggregates, each carrying its accuracy.*

This sub-process computes the target estimates and aggregates, aligned with GSBPM 5.7 (Calculate aggregates) and 6.1 (Prepare draft outputs). The estimation engine computes the target parameters using the calibrated weights, and the aggregation pipeline computes the specified aggregates across the designed domains with the units/rounding conventions. The variance-estimation component computes sampling errors and confidence intervals, reflecting both the survey design and the imputation uncertainty signaled by the VS-03 imputation flags. Every estimate is produced with its methodology, weights, and accuracy measure attached.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Compute target estimates using calibrated weights | Point estimates | GSBPM 5.7 |
| Compute aggregates across designed domains (units, rounding) | Output aggregates | GSBPM 5.7 |
| Compute sampling errors and CIs (design + imputation uncertainty) | Accuracy measures | GSBPM 6.1 |
| Attach methodology, weights, and accuracy to every estimate | Estimate metadata | SAF-P09 |

```{mermaid}
%%| label: fig-6
%%| fig-cap: "Estimation and Aggregation Architecture. Calibrated weights and imputation-flagged microdata feed point estimation and aggregation; variance estimation reflects both the survey design and the imputation uncertainty, and every output carries its accuracy and methodology."
%%| fig-width: 6
flowchart LR
    subgraph inputs["Processed microdata (State #3)"]
        direction TB
        MD["Microdata\n(observed + imputed,\nimputation-flagged)"]
        WT["Calibrated weights\n(from 5.2)"]
    end

    subgraph estimation["Estimation & Aggregation"]
        EST["Point\nestimates"]
        AGG["Aggregates\n(by domain)"]
        VAR["Variance / CI\n(design + imputation)"]
    end

    subgraph output["Output statistics"]
        OUT["Estimates + aggregates\n(+ accuracy + methodology)"]
    end

    MD --> EST
    WT --> EST
    EST --> AGG
    EST --> VAR
    AGG --> OUT
    VAR --> OUT

    MD -.->|"imputation flags\nraise uncertainty"| VAR

    style inputs fill:#ecfdf5,stroke:#059669
    style estimation fill:#f0fdf4,stroke:#059669
```


::: {.callout-tip title='**NSI Example — Labour Force Survey:**'}
The Q3-2026 employment rate is estimated at 71.4% with a 95% CI of ±0.5pp at national level and wider intervals at NUTS-2; the variance estimate is inflated appropriately for the income/non-response imputation flagged in VS-03. Each published cell carries its estimate, CV, and the method that produced it.
:::


### Perform Model-Based Analysis

**Value created:** *Deeper insight — relationships, trends, and small-domain estimates the direct counts cannot give.*

This sub-process conducts the designed model-based analyses, aligned with GSBPM 6.1/6.3. Analytical, regression, time-series/forecasting, and small-area models specified in design are run on the data, their diagnostics computed and checked against the designed bounds, and seasonal adjustment applied where applicable. Results are interpreted in context, with assumptions and limitations documented. As with direct estimates, every model output carries its specification, parameters, diagnostics, and uncertainty so it is reproducible and defensible.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Run the designed analytical/forecasting/small-area models | Model outputs | GSBPM 6.1 |
| Compute and check model diagnostics against designed bounds | Model diagnostics | GSBPM 6.2 |
| Apply seasonal adjustment / time-series treatment where applicable | Adjusted series | GSBPM 6.1 |
| Interpret results; document assumptions and limitations | Analytical commentary | GSBPM 6.3 |

::: {.callout-tip title="**NSI Example — Tax Register to Business Statistics:**"}
For small NACE × region domains where the direct register aggregate is unstable, a small-area model borrows strength across domains to produce more reliable estimates; model diagnostics (fit, prediction intervals) are recorded, and the model-based cells are flagged distinctly from direct aggregates.
:::

### Validate and Document Results

**Value created:** *Statistically sound, coherent, documented, and disclosure-safe statistics ready for handover.*

The final execution sub-process validates the results and produces the official output version, aligned with GSBPM 6.2 (Validate outputs), 6.4 (Apply disclosure control), and 6.5 (Finalise outputs). Results are checked for statistical soundness and consistency, and for coherence with prior periods and related statistics; significant movements are explained, and revisions handled per policy. **Initial statistical disclosure control** is applied per the designed policy — disclosure risk assessed and protection methods (suppression, rounding, perturbation) applied — so the output can potentially be released. The methodology and quality indicators are documented, a persistent immutable output version is created with a unique identifier and full lineage, registered per SAF-P09, and access permissions applied per SAF-P10. The sub-process concludes by publishing an "Output Data Registered" event, notifying downstream VS-05.0 that new validated statistics are available for composition.

**Output:** **Output Data / Statistics (Steady State #4)** — the official handover artefact to the rest of the statistical value chain.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Validate soundness and coherence; explain movements; handle revisions | Validation Report | GSBPM 6.2 |
| Apply initial statistical disclosure control per designed policy | Disclosure-controlled outputs | GSBPM 6.4 |
| Document methodology and quality indicators | Methodology & Quality Documentation | SAF-P09 |
| Create an immutable, identified output version with full lineage | Versioned Output Data | CSDA Traceability |
| Register metadata and publish "Output Data Registered" event to notify VS-05.0 | Catalog registration, event | SAF-P07 |

```{mermaid}
%%| label: fig-7
%%| fig-cap: "Output Data Artefact Structure. Reading guide: each box is a type of record with its fields; a connecting line means the records are linked. Each output version contains estimates with accuracy measures, is linked to the methodology that produced it and the applied disclosure control, and is traceable to the processed source data."
%%| fig-width: 6
erDiagram
    OUTPUT_DATA_ARTEFACT {
        string dataset_id PK "Unique persistent URI/UUID"
        string output_version "Immutable version identifier"
        date reference_period "Reference period"
        datetime registration_timestamp "When registered in catalog"
        string processed_source_id "Processed Data (State #3) source ID"
    }
    ESTIMATE_RECORD {
        string statistic "Estimate / aggregate"
        string domain "Domain / breakdown"
        float point_estimate "Estimated value"
        string method "Estimation method applied"
    }
    ACCURACY_MEASURE {
        float sampling_error "Standard error"
        float cv "Coefficient of variation"
        string confidence_interval "CI at stated level"
        boolean imputation_reflected "Imputation uncertainty included"
    }
    METHODOLOGY_RECORD {
        string weighting_method "Design + calibration method"
        string calibration_totals_ref "Register source + version"
        string model_spec "Model specification (if any)"
        string software_version "Engine/software version"
    }
    DISCLOSURE_CONTROL {
        string sdc_method "Suppression/rounding/perturbation"
        string risk_assessment "Disclosure-risk outcome"
        boolean release_safe "Cleared for potential release"
    }

    OUTPUT_DATA_ARTEFACT ||--|{ ESTIMATE_RECORD : "contains"
    ESTIMATE_RECORD ||--|| ACCURACY_MEASURE : "has accuracy"
    OUTPUT_DATA_ARTEFACT ||--|| METHODOLOGY_RECORD : "produced by"
    OUTPUT_DATA_ARTEFACT ||--|| DISCLOSURE_CONTROL : "protected by"
```

## Management Processes — "provides quality reports"

*Framework alignment: GSBPM overarching Quality/Metadata Management — see [Framework Mappings](#vs-04-framework-mappings).*

The management phase runs **alongside and after** execution. It monitors the estimation domain's performance, assesses the accuracy and coherence of outputs, ensures every result is reproducible and disclosure-safe, and feeds improvement recommendations back into the design phase — closing the governance cycle.

### Monitor Process Performance

Operational performance of the estimation domain must be tracked systematically across production cycles. The process owner and quality manager collect and aggregate key performance indicators, monitor throughput against the release calendar, and track paradata — which methods and parameter/software versions were run, when, by whom, and how many manual interventions occurred. This information feeds process performance dashboards that give the process owner a real-time view of domain health, aligned with the GAMSO Quality Management capability.

**Key Performance Indicators (KPIs):**

| KPI | Description | Measurement |
|---|---|---|
| On-time output rate | Outputs produced within the release-calendar window | Per output, per cycle |
| Average sampling error / CV | Typical accuracy of key estimates | Per statistic, per cycle |
| Coherence-check pass rate | Outputs passing coherence checks on first run | Per cycle |
| Revision magnitude | Size of revisions vs. previously published figures | Per statistic, per cycle |
| Reproducibility rate | Outputs regenerable identically from inputs + methodology | Per cycle |
| Processing time | Duration from processed intake to versioned registration | Per output, per cycle |

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Collect and aggregate KPIs per production cycle | Process Performance Dashboard | GAMSO QM |
| Monitor throughput against the release calendar | Throughput Report | GAMSO QM |
| Track paradata: methods, parameter/software versions, interventions | Paradata Records | GAMSO QM |
| Generate process performance dashboards | Dashboard for Process Owner | GAMSO QM |

### Assess Output Quality

Beyond process performance, the quality of the outputs themselves must be evaluated against the criteria established in design. Each output is assessed across multiple quality dimensions: accuracy (sampling error, CV, model fit), coherence (consistency with related and prior statistics), timeliness (against the release calendar), and reliability (revision analysis comparing preliminary and final figures). Results are compared against the designed quality criteria from Section 3.5. Quality indicators are produced per statistic, per output, and per cycle, and trends are tracked to detect deteriorating accuracy, growing revisions, or models that need recalibration. This aligns with the CSDA Data Quality capability and SAF Capability 2.1.3.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Evaluate accuracy (sampling error, CV, model fit) | Accuracy Report (per cycle) | SAF 2.1.3 |
| Assess coherence with related and prior statistics | Coherence Report | CSDA Data Quality |
| Conduct revision analysis (preliminary vs. final) | Revision Analysis | SAF 2.1.3 |
| Identify quality trends across statistics and cycles | Quality Trend Analysis | SAF 2.1.3 |

### Manage Methodology and Output-Version Lifecycle

The estimation methodology and the output versions it produces must remain current, complete, and well-governed. This sub-process governs the lifecycle of estimation methods, weighting/calibration specifications, and models — versioning them, managing transitions (e.g., a methodology change with back-series implications), and retiring obsolete methods. It verifies metadata completeness — that every output carries full methodology, weights, accuracy measures, and lineage as an SAF-P09 compliance check — and governs the output-version store: retention, immutability, and reconciliation that catalog entries match stored versions. Metadata lineage from processed through estimation to output state is tracked.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Govern estimation-method, weighting, and model lifecycle and versions | Methodology Version Register | SAF-P09 |
| Verify metadata completeness (methodology, weights, accuracy, lineage) | Metadata Quality Report | SAF-P09 |
| Govern the output-version store: retention, immutability, reconciliation | Version Store Audit | CSDA Traceability |
| Track metadata lineage from processed to output state | Metadata Lineage Audit | CSDA Traceability |

### Audit and Compliance Reporting

This sub-process produces the evidence that the estimation domain operates within methodological, legal, and organizational requirements. Reproducibility-audit reports demonstrate that every published figure can be regenerated from the processed input plus the recorded methodology and parameters — supporting methodological transparency and accountability. Disclosure-control reporting confirms that SDC was applied and that outputs meet the disclosure-risk criteria per SAF-P11. Methodology compliance reporting confirms that approved estimation and analytical methods were applied, and security compliance reporting verifies that designed access controls and the tamper-evident methodology record have been applied. These reports satisfy the SAF Capability 4.1.5 (Accountability) obligation and feed into VS-07.0 Governance and Compliance.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Produce reproducibility-audit reports: every figure regenerable | Reproducibility Audit Summary | SAF 4.1.5 |
| Report on disclosure control applied and disclosure-risk outcomes | Disclosure-Control Report | SAF-P11 |
| Report on methodology compliance (approved methods applied) | Methodology Compliance Report | SAF 4.1.5 |
| Report on security compliance: access controls, methodology-record integrity | Compliance Report (per cycle) | SAF-P10 |

### Continuous Improvement

The final management sub-process closes the governance loop by analyzing performance and quality data to identify and drive improvements. Quality trends across production cycles are examined: are sampling errors falling, are revisions shrinking, is coherence improving, are models holding up? Improvement opportunities are identified — refining the calibration specification to reduce variance, recalibrating or replacing models, improving non-response adjustment, adopting better variance estimators, and tuning the release process to improve timeliness. These improvement recommendations are fed back to the design processes (Section 3), prioritized based on impact and feasibility, and tracked through subsequent design-implement-execute cycles. This is the SAF Capability 4.1.4 (Improve management) in action, and it connects to the GAMSO concept of transferring mature capabilities from innovation into production.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Analyze quality trends across production cycles | Improvement Recommendations Report | SAF 4.1.4 |
| Identify improvement opportunities: calibration, models, variance estimators, timeliness | Updated Design Inputs | SAF 4.1.4 |
| Feed recommendations back to design processes (Section 3) | Design feedback (closing the governance loop) | SAF 4.1.4 |
| Prioritize improvements based on impact and feasibility | Improvement Tracking Log | GAMSO Capability Mgmt |
| Track implementation of accepted improvements | Improvement Tracking Log | GAMSO Capability Mgmt |

```{mermaid}
%%| label: fig-8
%%| fig-cap: "Management Feedback Loop. Execution data flows through monitoring, quality assessment, methodology/version management, and audit processes. Continuous improvement feeds recommendations back to Design, closing the governance cycle."
%%| fig-width: 6
flowchart TD
    E["Execution\n(Section 5)<br/><em>data + paradata</em>"]

    M1["6.1 Monitor<br/>Process Performance<br/><em>accuracy, timeliness</em>"]
    M2["6.2 Assess<br/>Output Quality<br/><em>accuracy, coherence, revisions</em>"]
    M3["6.3 Manage Methodology<br/>& Version Lifecycle<br/><em>methods, versions</em>"]
    M4["6.4 Audit &<br/>Compliance Reporting<br/><em>reproducibility, disclosure</em>"]
    M5["6.5 Continuous<br/>Improvement<br/><em>recommendations</em>"]

    D["Design<br/>(Section 3)<br/><em>updated methods & models</em>"]

    E --> M1
    E --> M2
    M1 --> M2
    M2 --> M3
    M3 --> M4
    M4 --> M5
    M5 -->|"feedback loop"| D

    M1 -->|"dashboards"| PO["Process Owner"]
    M2 -->|"quality reports"| QM["Quality Manager"]
    M4 -->|"compliance reports"| VS07["VS-07.0\nGovernance"]

    style E fill:#ecfdf5,stroke:#059669
    style D fill:#f5f3ff,stroke:#7c3aed
    style M5 fill:#fef3c7,stroke:#d97706
```

## Business Services and Interfaces

The VS-04.0 business domain exposes the following services:

| Service | Direction | Consumers | Mapped Processes |
|---|---|---|---|
| **Weighting and Calibration Service** | Internal (VS-03.0 → NSI) | Processed data consumers, estimation teams | 5.2 Apply Weighting and Calibration |
| **Estimation and Aggregation Service** | Internal | Estimation teams, analysts | 5.3 Estimate and Aggregate Data |
| **Modeling and Analysis Service** | Internal | Analysts, methodologists | 5.4 Perform Model-Based Analysis |
| **Validation and Disclosure-Control Service** | Internal | Quality managers, disclosure-control officers | 5.5 Validate and Document Results |
| **Output-Data Provisioning Service** | Internal (NSI → VS-05.0) | Product composition teams, data analysts | 5.5 Validate and Document Results |
| **Output-Version Catalog Service** | Internal | All data consumers across the NSI | 6.3 Manage Methodology & Version Lifecycle |
| **Design and Methodology Service** | Internal | Methodologists, estimation/model designers | 3.1–3.5 All design processes |

**Interface specifications:**

- **Output-Data Provisioning Service** interface: event-driven notification ("Output Data Registered") + catalog query API for downstream consumers to discover and access output versions, their accuracy measures, and methodology
- **Estimation and Aggregation Service** interface: estimation API returning estimates with accuracy measures, and a methodology/parameters query API
- **Output-Version Catalog Service** interface: search/browse API for output versions, accuracy measures, methodology documentation, and lineage

### Boundary Interface Specifications

The domain is loosely coupled (SAF-P07) to its neighbors through two steady-state interfaces. Specifying each boundary explicitly — the handover artefact, the metadata it must carry, the event that triggers it, and where responsibility transfers — makes the loose-coupling contract concrete and testable.

| Boundary | Handover Artefact | Required Metadata | Trigger Event | Responsibility Transfer |
|---|---|---|---|---|
| **VS-03.0 → VS-04.0** (intake) | Processed Data (State #3) | Edit lineage, derived-variable definitions, **imputation flags and methods**, quality-improvement assessment, quality-version identifier, BIV classification | "Processed Data Registered" event | VS-03.0 retains custody of the processed version; VS-04.0 assumes responsibility for weighting, estimation, modeling, and validation on event receipt |
| **VS-04.0 → VS-05.0** (handover) | Output Data / Statistics (State #4) | Methodology and parameters, weights, accuracy measures (sampling error, CI), model diagnostics, applied-SDC record, quality indicators, output-version identifier, lineage to processed source, BIV classification | "Output Data Registered" event | VS-04.0 retains custody of the output version; VS-05.0 assumes responsibility for composing integrated and composite products on event receipt |

Each interface exchanges a registered, immutable steady-state artefact plus its metadata — never internal working data — so neither side needs knowledge of the other's internal processing.

## Business Objects and Data Flow

```{mermaid}
%%| label: fig-9
%%| fig-cap: "Business Object Lifecycle across all four process types. Design objects govern implementation, which produces the pipeline that estimates and analyses execution objects, which are assessed by management objects, which feed back to design."
%%| fig-width: 6
flowchart TB
    design["🔷 Design Artefacts<br/><small>Estimation Strategy · Weighting & Calibration Spec<br/>Aggregation & Model Specs · Validation & SDC Policy</small>"]
    implement["🔧 Implementation Assets<br/><small>Weighting & Estimation Engines · Modeling Environment<br/>Variance & SDC Tooling · Versioning Store</small>"]
    execute["⚡ Execution Objects"]
    manage["📊 Management Reports"]

    design -->|"govern building"| implement
    implement -->|"produces pipeline<br/>that processes"| execute
    execute -->|"assessed by"| manage
    manage -->|"feeds back to"| design

    subgraph execute_detail [" "]
        direction LR
        PD["Processed Data<br/>(State #3)"]:::bo -->|"estimated & analyzed as"| OD["Output Data<br/>(State #4)"]:::bo
    end

    execute --> execute_detail
    PD -->|generates| logs["Methodology · Weights · Accuracy · Output Versions"]

    classDef bo fill:#fbbf24,stroke:#b45309,color:#000
    style design fill:#f5f3ff,stroke:#7c3aed
    style implement fill:#dbeafe,stroke:#2563eb
    style execute fill:#fef9c3,stroke:#b45309
    style manage fill:#dcfce7,stroke:#16a34a
    style execute_detail fill:none,stroke:none
    style logs fill:#fff,stroke:#888,stroke-dasharray: 5 5
```


## Business Events

```{mermaid}
%%| label: fig-10
%%| fig-cap: "Event-Driven Choreography between the upstream domain (VS-03.0) and NSI teams, showing events across the Design → Implement → Execute → Manage cycle. The management phase closes the loop by feeding improvements back to design."
%%| fig-width: 6

sequenceDiagram
    participant US as Upstream (VS-03.0)
    participant NSI as NSI Teams
    participant PM as Process Mgmt

    rect rgb(245, 243, 255)
    Note over NSI: Design Phase
    NSI->>NSI: Define estimation & weighting methodology,<br/>model specs, validation & SDC policy
    NSI-->>NSI: Design Artefacts Published
    end

    rect rgb(239, 246, 255)
    Note over NSI: Implementation Phase
    NSI->>NSI: Build weighting/estimation engines, modeling<br/>environment, variance & SDC tooling
    NSI-->>NSI: Pipeline Production-Ready
    end

    rect rgb(236, 253, 245)
    Note over NSI,US: Execution Phase (per cycle)
    US-->>NSI: Processed Data Registered event
    NSI->>NSI: Confirm approach; apply weighting & calibration
    NSI->>NSI: Estimate & aggregate; run model-based analysis

    NSI->>NSI: Validate soundness & coherence; apply disclosure control

    alt Output version accepted
        NSI->>NSI: Document methodology, create immutable version,<br/>register accuracy & lineage
        NSI-->>NSI: Output Data Registered event
    else Validation failed
        NSI->>NSI: Re-estimate / revise per review
    end
    end

    rect rgb(254, 243, 199)
    Note over PM: Management Phase
    PM->>PM: Monitor accuracy & timeliness, assess coherence<br/>& revisions, produce audit reports
    PM-->>NSI: Improvement Recommendations
    end
```

<a id="vs-04-framework-mappings"></a>

## Framework Mappings

This reference table maps each process group of this document to the international frameworks (GSBPM, GAMSO, CSDA) and the SAF capability model. It is intended for architects and auditors; the narrative sections above do not depend on it.

| Process group | GSBPM | GAMSO | CSDA | SAF Capabilities |
|---|---|---|---|---|
| **Design** | Phase 1 (Specify Needs), Phase 2 (Design: 2.1–2.5) | Production (design activities), Capability Management | Data Governance, Metadata Management, Data Quality | 1.1.2 Design statistics product, 2.1.2 Metadata management, 2.1.3 Statistical quality management |
| **Implementation** | Phase 3 (Build: 3.1–3.7) | Capability Management | Data Processing / Analysis (setup), Data Governance (configuration) | 1.1.3 Build statistics product, 3.2.1 Application development, 3.2.2 Functional management |
| **Execution** | Phase 5 (Process: 5.6 Calculate weights, 5.7 Calculate aggregates) + Phase 6 (Analyze: 6.1 Prepare draft outputs, 6.2 Validate outputs, 6.3 Interpret & explain, 6.4 Apply disclosure control, 6.5 Finalise outputs) | Production (execution) | Data Analysis (execution) | 2.1.2 Metadata management, 2.1.3 Statistical quality management |
| **Management** | Overarching processes (Quality Management, Metadata Management) | Corporate Support (Quality Management, Data Management, Metadata Management), Capability Management (improvement) | Data Quality, Data Governance, Traceability | 2.1.3 Statistical quality management, 4.1.4 Improve management, 4.1.5 Accountability |

## Applying This to Your NSI

### Maturity Assessment Checklist

Use this checklist to assess your NSI's maturity across all four process types — not just execution.

**Design Maturity**

- [ ] Do we have a documented estimation strategy and accuracy-measurement approach per output?
- [ ] Do we have a formal weighting/calibration methodology with defined auxiliary variables and totals?
- [ ] Do we have documented aggregation and model specifications with required diagnostics?
- [ ] Do we have a validation policy and a statistical disclosure control policy defined before estimation begins?
- [ ] Do we have a quality-measurement and output-versioning policy?

**Implementation Maturity**

- [ ] Are our weighting/estimation engines built from design specifications (not ad-hoc scripts)?
- [ ] Does variance estimation reflect both the survey design and imputation uncertainty?
- [ ] Can an output be reproduced identically from the processed input plus the recorded methodology?
- [ ] Is disclosure-control tooling implemented and applied before handover?
- [ ] Do we have a formal testing process (technical, reproducibility, benchmark, accuracy)?

**Execution Maturity**

- [ ] Do we confirm the pre-approved approach and current calibration totals each cycle?
- [ ] Do we attach methodology, weights, and an accuracy measure to every estimate?
- [ ] Do we document model assumptions, diagnostics, and limitations?
- [ ] Do we validate soundness and coherence and explain movements/revisions?
- [ ] Do we apply disclosure control and register every output as an immutable version?

**Management Maturity**

- [ ] Do we track KPIs (accuracy/CV, revisions, reproducibility, timeliness) across cycles?
- [ ] Do we assess coherence and conduct revision analysis?
- [ ] Do we govern methodology/model versions and the output-version store?
- [ ] Do we produce reproducibility-audit, disclosure-control, and methodology-compliance reports?
- [ ] Do we have a formal improvement process that feeds back into design?

### End-to-End Scenarios

Each scenario walks through **all four process types**, demonstrating how the governance pattern works in practice.

#### Scenario A: Labour Force Survey (Design-Based Estimation)

**Design Phase:** Estimation methodologists design a design-based strategy for the employment rate, calibrated to population totals by age × sex × region, with a variance estimator that accounts for the survey design and for the income/non-response imputation flagged in VS-03. Target parameters, domains (national and NUTS-2), coherence criteria with prior quarters, and the disclosure-control policy for small cells are specified.

**Implementation Phase:** Engineers configure the GREG calibration engine (pinned register totals), the estimation engine, and a replication-based variance component that inflates variance for imputed values; they implement coherence checks against prior quarters and small-cell suppression. Reproducibility and back-series tests pass; accuracy measures match expectations on test data.

**Execution Phase:** For Q3-2026, a Processed Data Registered event arrives. The approach and calibration totals are confirmed; calibration converges and weighted margins reproduce the register. The employment rate is estimated at 71.4% (95% CI ±0.5pp national, wider at NUTS-2), with variance inflated for imputation. Coherence checks against Q2 pass; small NUTS-2 cells are suppressed by SDC. An output version is created with methodology, weights, and accuracy, and registered; VS-05.0 is notified.

**Management Phase:** Average CV for key estimates is stable, the coherence-check pass rate is 100%, and the preliminary-vs-final revision is within tolerance. Reproducibility audit confirms the figures regenerate from inputs + methodology. Improvement recommendations: add an auxiliary variable to the calibration to reduce variance for youth-employment estimates. Recommendations fed back to design.

#### Scenario B: Tax Register to Business Statistics (Register-Based + Small-Area Estimation)

**Design Phase:** The team designs register-based aggregation of turnover and employment by NACE × region, and a small-area model for domains where direct aggregates are unstable. Accuracy measures, coherence criteria with national accounts inputs, and disclosure control for dominant-unit cells are specified.

**Implementation Phase:** Engineers build the aggregation pipeline (designed domains, units, rounding), the small-area model with its diagnostics, and dominance-rule suppression for confidentiality. Reproducibility and benchmark tests against the prior year pass; the small-area model's prediction intervals are verified.

**Execution Phase:** Q3-2026: a Processed Data Registered event arrives for the integrated business dataset. Aggregates are computed by NACE × region; unstable small domains are estimated with the small-area model and flagged distinctly from direct aggregates. Dominant-unit cells are suppressed by SDC. Coherence with national-accounts inputs is checked. `OD-BUS-2026Q3-001` is created with methodology and accuracy, linked to `PD-BUS-2026Q3-001`, and VS-05.0 is notified.

**Management Phase:** Coherence with national accounts is within tolerance; revision analysis shows stable estimates; the small-area model fit is monitored across cycles. Disclosure-control report confirms no dominant-unit disclosure. Improvement recommendation: recalibrate the small-area model after two more cycles of data. Recommendations fed back to design.

#### Scenario C: Web-Scraped Price Data (Index Estimation)

**Design Phase:** The team designs the price-index estimation (e.g., a GEKS or Törnqvist multilateral index) over the COICOP items coded in VS-03, with quality-adjustment treatment, an approach for new/disappearing products, and coherence criteria against the official CPI. The disclosure policy is light (aggregated indices), and the accuracy approach for the index is specified.

**Implementation Phase:** Engineers build the index estimator, the new/disappearing-product handling, and seasonal/quality adjustment, plus coherence checks against the official CPI. Reproducibility and back-series tests pass; the index is benchmarked against the official series on historical data.

**Execution Phase:** For the monthly run, a Processed Data Registered event arrives. The multilateral index is computed over COICOP items using the carry-forward-imputed daily prices flagged in VS-03 (their uncertainty noted), new products are chained in, and the index is validated for coherence against the official CPI movement. An output version with methodology and accuracy is created and registered; VS-05.0 is notified.

**Management Phase:** The scraped index tracks the official CPI within the agreed tolerance; revision magnitude is small. Reproducibility audit passes. Improvement recommendations: refine the new-product chaining rule for one volatile category, and evaluate a longer multilateral window. Recommendations fed back to design.

## VS-05.0 Statistical Product Composition

### Purpose and Scope

This document specifies the complete business layer for the **Statistically composed and composite statistical products** business domain, corresponding to the *VS-05.0 Statistical Product Composition Value Stream*. It also covers 4 governance process types:

- **Design** — how composite products, indicators, and coherence checks are specified and planned (produces metadata)
- **Implementation** — how the composition pipeline is built, configured, and tested (produces the execution process)
- **Execution** — how outputs are operationally integrated, composed, checked, and registered (produces statistical data)
- **Management** — how the domain is monitored, quality-assessed, and improved (produces quality reports)

::: {.callout-warning title="Out of Scope"}
Application and Technology layer specifications are out of scope for this document. Re-estimation, weighting, and model-based analysis are out of scope — they belong to VS-04.0 Estimation, Analysis, and Statistical Modeling; VS-05 composes existing validated outputs, it does not re-estimate them. Publishing, distribution, and user services are out of scope — they belong to VS-06.0 Dissemination and Service Delivery.
:::





*A note on numbering:* each `VS-0x.y` below is both a value stream stage (*what value* is added) and a business process (*how* it is done); the numbering maps one-to-one. See the key-concepts box above.



### Position in the Statistical Value Chain

VS-05.0 is the fifth primary value stream — it receives Output Data (validated statistics) from VS-04.0 and brings multiple analytical results together into coherent, high-value statistical products ready for dissemination. It is the "Compose & Approve Products" orchestration stage where separate analyses become finished statistical products.

```{mermaid}
%%| label: fig-1
%%| fig-cap: "Value Stream Context Map. VS-05.0 is highlighted as the composition stage that turns validated analytical outputs into approved statistical products."
%%| fig-width: 6


flowchart TD
    subgraph primary["Primary Value Streams"]
        direction LR
        VS01["VS-01.0
        Data Acquisition
        & Ingestion"]
        VS02["VS-02.0
        Data Standardization
        & Integration"]
        VS03["VS-03.0
        Data Editing
        & Enrichment"]
        VS04["VS-04.0
        Estimation, Analysis
        & Modeling"]
        VS05["**VS-05.0**
        Statistical Product
        Composition"]:::highlight
        VS06["VS-06.0
        Dissemination
        & Service Delivery"]
        VS01 --> VS02 --> VS03 --> VS04 --> VS05 --> VS06
    end

    subgraph supporting["Supporting Value Streams"]
        VS07["VS-07.0
        Governance &
        Compliance"]
        VS08["VS-08.0
        Innovation &
        Methodology"]
        VS09["VS-09.0
        Infrastructure &
        Platform Enablement"]
        VS10["VS-10.0
        Customer &
        Stakeholder Engagement"]
    end

    supporting -.->|"enables"| primary

    classDef highlight fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
```

### Steady State Transition

VS-05.0 operates **within Steady State #4 (Output Data / Statistics)**. It receives individual validated analytical outputs (the estimation form of State #4 produced by VS-04.0) and produces **approved, registered composite statistical products** (the final-product form of State #4) — coherent across sources and time, validated against dissemination and confidentiality standards, and ready to hand to dissemination. State #4 is shared between the estimation domain (VS-04) and this composition domain (VS-05).

```{mermaid}
%%| label: fig-2
%%| fig-cap: "Steady State Transition within State #4: from individual analytical outputs to approved, registered composite statistical products."
%%| fig-width: 6
flowchart LR
    subgraph upstream["Upstream Domain (VS-04.0)"]
        OD["Output Data / Statistics
        (State #4 — analytical outputs)"]
    end

    subgraph boundary["Composition Boundary"]
        QG["Composition Service
        (Integrate outputs, Construct composites,
        Coherence checks, Interpret, Approve & register)"]
    end

    subgraph internal["Product Domain (VS-05.0)"]
        SP["Statistical Products
        (State #4 — approved & registered)"]
    end

    OD --> QG --> SP

    style internal fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
    style upstream fill:#7d7d7d,color:#fff,stroke:#1d4ed8,stroke-width:1px
    style boundary fill:#FFF,stroke-dasharray:5,5

```

::: {.callout-tip title='Product approval criteria (Examples)*'}
- Source outputs selected and integrated with their accuracy/methodology metadata preserved
- Composite indicators, indices, and time series constructed per documented specifications
- Internal consistency and coherence with related and prior products verified
- Analytical and interpretive content (commentary, visualizations) produced and reviewed
- Product validated against dissemination and confidentiality standards
- Approved by the designated authority and registered with a unique product identifier
- Full lineage from the product back to its component State #4 outputs and the composition method
:::

::: {.callout-important title="The composition discipline — coherence and interpretability"}
VS-05 does not re-estimate; it **composes** validated outputs into products. The guarantee here is **coherence and interpretability**: composite products are internally consistent, methodologically sound, coherent with related and prior statistics, and accompanied by the metadata and interpretation users need. Every product carries lineage to its component outputs and the composition method, and is **approved against dissemination and confidentiality standards** before it is registered.
:::

::: {.callout-note title="Inherited from VS-04.0"}
VS-05 receives Output Data **plus** the metadata VS-04 attached — methodology, weights, accuracy measures (sampling error, confidence intervals), and the record of the disclosure control already applied. VS-05 **propagates** this accuracy and quality metadata into the composite product (it does not discard or recompute it), uses it to weight or caveat composed figures, and runs coherence checks across the combined outputs. Composition never silently changes a component estimate; any adjustment for coherence is documented and traceable.
:::


### The Four-Process Governance Pattern



```{mermaid}
%%| label: fig-3
%%| fig-cap: "The Four-Process Governance Pattern. Each process type produces a distinct artefact class. The cycle closes when Management findings feed back into Design improvements."
%%| fig-width: 6
flowchart LR
    D["**Design**
    _provides metadata_

    Product specs, composite-indicator
    definitions, coherence & approval policy"]
    I["**Implement**
    _provides the execution process_

    Configured integration & composition
    pipelines, coherence-check & approval tooling"]
    E["**Execute**
    _provides the statistical data_
    Composed products, coherence results,
    interpretive content, approval records"]
    M["**Manage**
    _provides quality reports_
    Coherence & interpretability dashboards,
    product-quality scorecards, improvement recommendations"]

    D -->|"design artefacts
    guide building"| I
    I -->|"production-ready
    process"| E
    E -->|"data & process logs
    for assessment"| M
    M -->|"improvement
    feedback"| D

    style D fill:#7c3aed,color:#fff,stroke:#6d28d9
    style I fill:#2563eb,color:#fff,stroke:#1d4ed8
    style E fill:#059669,color:#fff,stroke:#047857
    style M fill:#d97706,color:#fff,stroke:#b45309
```




### Governing Principles

The following principles directly govern the VS-05.0 business domain:

| Principle | Statement | Application to VS-05.0 |
|---|---|---|
| **SAF-P01** | Actively participate in open source to maintain collective control over statistical processes | NSIs should contribute to open source communities for composition, indicator-construction, and reporting/visualization tooling, ensuring collective control over critical product capabilities rather than vendor dependence. |
| **SAF-P07** | Implement loosely coupled processes and systems | The composition domain must be independent from upstream estimation and downstream dissemination. The approved statistical product serves as a decoupling interface — dissemination accesses it without knowledge of how it was composed. |
| **SAF-P08** | Data is shared property | Approved statistical products and their components, once registered, are available to all authorized consumers. Composition should reuse existing validated outputs rather than duplicate analysis. |
| **SAF-P09** | No data without metadata and classification | Every composite product carries metadata: its component outputs and their accuracy, the composition/indicator methodology, coherence-check results, classification, and the approval record. This is what makes products interpretable and trustworthy. |
| **SAF-P10** | Security By Design | Access controls, integrity verification, and a tamper-evident composition and approval record are embedded in the pipeline so that every product is attributable and reproducible, not added as an afterthought. |
| **SAF-P11** | Privacy By Design | Composition is validated against confidentiality standards, and the disclosure risk of composite products (including the risk of combining outputs) is assessed by design, before registration. |

::: {.callout-note title="Cross-cutting principle application"}
Several principles cut across all four process types. SAF-P09 (no data without metadata and classification) underpins interpretability: Design defines the product and required metadata, Execute captures component lineage, composition method, and coherence results, and Manage assesses product quality. SAF-P10 (Security By Design) governs the tamper-evident approval/composition record across Execution (Sections 5.1–5.5). SAF-P11 (Privacy By Design) applies especially to approval (Section 5.5), where the composite product's confidentiality and disclosure risk are confirmed before registration. SAF-P07 (loosely coupled) governs both the State #4 intake interface from VS-04.0 and the handover interface to VS-06.0.
:::

### Capability Foundations

VS-05.0 draws on the following SAF capabilities:

| Capability Group | Capabilities | Role in VS-05.0 |
|---|---|---|
| **1.1 Statistical design and build** | 1.1.2 Design statistics product, 1.1.3 Build statistics product | Design the statistical products and composite indicators, and build the composition pipeline |
| **2.1 Data management** | 2.1.1 Data lifecycle management, 2.1.2 Metadata management, 2.1.3 Statistical quality management, 2.1.4 Statistical register management | Manage products, metadata, and quality; assess coherence; integrate across registers and time |
| **3.2 Computerization and automation** | 3.2.1 Application development, 3.2.2 Functional management | Build and maintain integration, indicator-construction, and reporting/visualization engines |
| **3.3 Security and Privacy** | 3.3.1 Privacy management, 3.3.2 Security planning | Validate products against confidentiality standards and assess composite disclosure risk |
| **4.1 Governance** | 4.1.1 Strategy and governance, 4.1.2 Policy and planning, 4.1.4 Improve management, 4.1.5 Accountability | Govern the domain, steward product approval, plan improvements, report on compliance |

### Metadata Perspective

It is considered that metadata is an essential product of the Design phase and a critical concern of every other phase. In this domain, metadata is what makes a composite product interpretable: each product must carry its components, methodology, coherence results, and approval. The table below consolidates the metadata produced across all four process types, covering both data metadata (about the products) and process metadata or paradata (about how the process runs).

| Process Type | Data Metadata Produced | Process Metadata (Paradata) Produced |
|---|---|---|
| **Design** | Product specifications, composite-indicator definitions, coherence criteria, approval & confidentiality policy | Design decisions log, methodology version, review and approval records |
| **Implement** | Integration configurations, indicator-construction parameters, coherence-check parameters, product templates | Build log, test results, coherence-test outcomes, deployment approvals |
| **Execute** | Per-product component lineage, composition/indicator method, coherence-check results, interpretive content, approval record | Operator identity, timing, software/version, approval workflow trail |
| **Manage** | Coherence & interpretability assessments, product-quality scores, lineage assessments, trend analyses | Coherence dashboards, product-quality trends, improvement decisions, audit findings |


## Business Roles and Actors



| Role                        | Process Orientation | Description                                                                                       |
|-----------------------------|---------------------|---------------------------------------------------------------------------------------------------|
| **Upstream Data Provider (VS-04.0)** | External (internal NSI) | Supplies Output Data (State #4) with methodology/accuracy metadata to the composition domain |
| **Standards Body**          | External            | Maintains product, indicator, and exchange standards the NSI conforms to (e.g., SDMX, index manuals) |
| **Product Manager**         | Design              | Designs the statistical product portfolio, product specifications, and release content             |
| **Indicator/Index Methodologist** | Design        | Specifies composite indicators, indices, and time-series construction methods                       |
| **Coherence Designer**      | Design              | Designs the consistency and coherence checks across sources and time                               |
| **Data Engineer**           | Implementation      | Builds and configures integration, indicator-construction, and reporting engines and the pipeline  |
| **System Configurator**     | Implementation      | Configures composition services, output-source connections, and access controls                   |
| **Test Manager**            | Implementation      | Plans and executes testing of the composition pipeline (technical, coherence, reproducibility)     |
| **Process Owner**           | Management          | Accountable for the end-to-end performance of the composition domain                               |
| **Compliance Officer**      | Management          | Ensures confidentiality and standards compliance of products, produces audit reports               |
| **Quality Manager**         | Management          | Monitors coherence/interpretability KPIs, produces quality reports, and drives continuous improvement |
| **Integration Specialist**  | Execution           | Selects and integrates the component outputs into the product structure                            |
| **Subject-Matter Author**   | Execution           | Produces analytical and interpretive content, commentary, and visualizations                       |
| **Approval Authority**      | Execution           | Validates products against standards and approves them for registration and release                |
| **Data Steward**            | Execution           | Registers approved products and versions, manages metadata entries, and applies access controls    |



## Design Processes — "provides metadata"

*Framework alignment: GSBPM Phases 1–2 — see [Framework Mappings](#vs-05-framework-mappings).*

The design phase produces the **metadata artefacts** that govern all subsequent phases — the product specifications, composite-indicator definitions, coherence checks, and the approval and confidentiality policy. Without well-designed product specs, composition becomes ad-hoc and incoherent, and management has no baseline to measure coherence and interpretability against.

### Design the Statistical Product Portfolio

The starting point is defining what products will be produced. This sub-process specifies each statistical product — its purpose, target users, content, structure, breakdowns, release frequency, and the set of component State #4 outputs it draws on. The team designs how component outputs are selected and integrated (which estimates, which domains, which time periods) and how their accuracy metadata is carried into the product, aligned with GSBPM 2.5 (Design processing and analysis).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Specify each product: purpose, users, content, structure, breakdowns, frequency | Product Specification | GSBPM 2.1 |
| Define the component outputs each product draws on and selection rules | Component-Selection Specification | GSBPM 2.5 |
| Define how component accuracy/quality metadata is carried into the product | Metadata-Propagation Rules | SAF-P09 |
| Define product classification and versioning identity | Product Metadata Standard | SAF-P09 |

::: {.callout-tip title="**NSI Example — Labour Market Publication:**"}
The labour-market quarterly publication is specified to combine the LFS employment-rate estimates (national and NUTS-2), the unemployment series, and administrative job-vacancy figures into a single coherent release, carrying each component's confidence intervals into the published tables.
:::


### Design Composite Indicators and Indices

This sub-process specifies the derived measures the products present — composite indicators, indices, ratios, and time-series aggregates. Each is defined by its formula, component inputs, weighting/aggregation method, base period, and chaining/linking rules for time series, together with the metadata and classification it carries. Where a composite combines outputs of differing accuracy, the design specifies how uncertainty is represented, aligned with GSBPM 2.5.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Specify composite indicators/indices: formula, inputs, weighting, base period | Composite-Indicator Specification | GSBPM 2.5 |
| Specify time-series construction: chaining, linking, benchmarking | Time-Series Specification | GSBPM 2.5 |
| Define how component uncertainty is represented in composites | Uncertainty-Representation Rules | SAF-P09 |
| Define metadata and classification for each composite | Composite Metadata Standard | SAF-P09 |

### Design Consistency and Coherence Checks

This sub-process designs the checks that ensure integrated products are sound. It specifies internal-consistency checks (totals reconcile to components, breakdowns sum to totals), coherence checks against related statistics (e.g., national accounts, prior products) and across time, and the tolerance thresholds and disposition rules (accept, flag, return for review). The revision policy for products is also designed here, aligned with GSBPM 2.5 and GAMSO Quality Management.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define internal-consistency checks (totals, breakdowns reconcile) | Consistency Check Set | GSBPM 2.5 |
| Define coherence checks vs. related statistics and across time | Coherence Check Set | GAMSO QM |
| Define tolerance thresholds and disposition rules | Coherence Tolerance Policy | GSBPM 2.5 |
| Define product revision policy | Revision Policy | GAMSO QM |

### Design Analytical and Interpretive Content

This sub-process designs the human-facing content that makes products interpretable. It specifies the analytical narrative and commentary structure, the visualizations and tables, the key messages and their evidence, and the editorial/quality-review workflow for interpretive content. Accessibility and plain-language standards are designed in, aligned with GSBPM 2.5.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Specify analytical narrative and commentary structure | Content Template | GSBPM 2.5 |
| Specify visualizations and tables | Visualization Specification | GSBPM 2.5 |
| Define key messages and evidence requirements | Key-Message Guidelines | GSBPM 2.5 |
| Define editorial and quality-review workflow for content | Editorial Review Policy | GAMSO QM |

### Design Approval, Confidentiality, and Versioning Framework

The final design sub-process ensures products are properly approved, protected, and traceable. It defines the approval workflow and authority, the confidentiality/disclosure standards a product must meet before registration (including the risk of combining outputs), the product-versioning policy (identity, revision triggers, immutability, retention), the lineage requirements from each product to its component outputs, and the role-based access controls in line with SAF-P10.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define approval workflow and authority | Approval Policy | SAF 4.1.5 |
| Define confidentiality/disclosure standards for products (incl. combination risk) | Confidentiality Standard | SAF-P11 |
| Define product-versioning and lineage requirements | Versioning & Lineage Policy | CSDA Traceability |
| Design role-based access control for products | Access Control Design | SAF-P10 |

```{mermaid}
%%| label: fig-4
%%| fig-cap: "Design Process Decomposition. Output data with accuracy, user needs, and product standards flow into five design sub-processes, producing metadata artefacts that govern Implementation, Execution, and Management."
%%| fig-width: 6
flowchart TB
    subgraph inputs["Inputs"]
        OM["Output Data + accuracy<br/><small>(State #4 from VS-04)</small>"]
        FW["Framework Standards<br/><small>GSBPM · GAMSO · CSDA</small>"]
        STD["Product & Index Standards<br/><small>SDMX · index manuals</small>"]
        USR["User Needs"]
    end

    subgraph design["Design Sub-Processes"]
        D1["3.1 Product<br/>Portfolio"]
        D2["3.2 Composite<br/>Indicators & Indices"]
        D3["3.3 Consistency &<br/>Coherence Checks"]
        D4["3.4 Analytical &<br/>Interpretive Content"]
        D5["3.5 Approval, Confidentiality<br/>& Versioning"]
    end

    subgraph outputs["Metadata Artefacts"]
        O1["Product Specifications"]
        O2["Composite-Indicator Specs"]
        O3["Coherence Check Set"]
        O4["Content Templates"]
        O5["Approval & Versioning Policy"]
    end

    OM --> D1
    USR --> D1
    FW -.->|inform| design
    STD --> D2

    D1 --> D2 --> D3 --> D4 --> D5

    D1 --> O1
    D2 --> O2
    D3 --> O3
    D4 --> O4
    D5 --> O5

    outputs -->|govern| NEXT["Implementation (§4) · Execution (§5)<br/>measured by Management (§6)"]

    style design fill:#f5f3ff,stroke:#7c3aed
    style outputs fill:#ede9fe,stroke:#7c3aed
```

## Implementation Processes — "provides the execution process"

*Framework alignment: GSBPM Phase 3 (Build) — see [Framework Mappings](#vs-05-framework-mappings).*

The implementation phase takes the metadata artefacts from Design and **builds, configures, and tests** the production-ready composition pipeline. Nothing runs operationally until this phase is complete.

### Build Integration and Composition Engines

This sub-process turns the product and integration designs into operational tools. The integration engine is built or configured to select and combine the designed component outputs into the product structure, carrying their accuracy/quality metadata. The composition engine is built to assemble products from their components per the specifications. Output-source connections are configured to the State #4 catalog with version pinning so the exact component versions used are recorded. All composition logic is version-controlled in line with SAF-P10, following GSBPM 3.1–3.2.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build/configure the integration engine (select and combine component outputs) | Configured integration engine | GSBPM 3.2 |
| Build/configure the composition engine (assemble products from components) | Configured composition engine | GSBPM 3.2 |
| Configure pinned connections to the State #4 output catalog | Output-source integration | CSDA Metadata Mgmt |
| Version-control all composition logic | Versioned composition repository | SAF-P10 |

::: {.callout-tip title="**NSI Example — Business Statistics Product:**"}
The SBS composite product engine is configured to integrate the register-based aggregates and the survey-based estimates for the same NACE × region domains, pinning the exact `OD-BUS` output versions and carrying their accuracy metadata into the combined tables.
:::

### Build Indicator-Construction and Time-Series Engines

The designed composite-indicator and time-series specifications are implemented. Indicator/index calculators are built from the designed formulae and weighting, time-series engines are configured for chaining, linking, and benchmarking, and uncertainty representation is implemented so composites carry an appropriate measure of accuracy. Every composite output is produced with its method and inputs attached, following GSBPM 3.2.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build indicator/index calculators from designed formulae | Indicator-construction engine | GSBPM 3.2 |
| Configure time-series chaining, linking, and benchmarking | Time-series engine | GSBPM 3.2 |
| Implement uncertainty representation for composites | Composite-accuracy component | SAF-P09 |
| Attach method and inputs to every composite | Composite metadata binding | SAF-P09 |

### Build Coherence-Check, Content, and Approval Tooling

This sub-process implements the consistency/coherence checks, the content-production tooling, and the approval/versioning store. Coherence tooling implements the designed internal-consistency and cross-source/time checks with their tolerances. Content tooling supports the analytical narrative, tables, and visualizations per the templates, with the editorial review workflow. The approval-and-versioning store is built so each approved product version is immutable, identified, reproducible from its components plus method, and accompanied by its lineage and approval record. Event notifications are configured to alert downstream consumers (VS-06.0) when a product is approved and registered.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Implement coherence/consistency checks with tolerances | Coherence tooling | GSBPM 3.2 |
| Build content/visualization tooling with editorial workflow | Content tooling | GSBPM 3.2 |
| Build the approval-and-versioning store (immutable, identified, reproducible) | Approval & versioning store | CSDA Traceability |
| Configure "Statistical Product Registered" event for downstream consumers | Event publication | GSBPM 3.2 |

### Test and Validate the Pipeline

Before the pipeline goes into production, it must be rigorously verified. Technical testing covers all components — integration, composition, indicator/time-series engines, coherence checks, content tooling, and the approval store (GSBPM 3.5). Integration testing validates the end-to-end flow from output intake through composition, coherence checks, content, approval, to registration. A **coherence test** confirms composites reconcile to components and cohere with prior products; a **reproducibility test** confirms a product regenerates identically from its component versions plus the composition method. The phase concludes with finalization of the production system and documentation of operational procedures (GSBPM 3.6–3.7).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Technical testing of all individual components | Unit test reports | GSBPM 3.5 |
| Integration testing: end-to-end flow from output intake to registration | Integration test report | GSBPM 3.5 |
| Coherence test (composites reconcile to components and prior products) | Coherence test report | GSBPM 3.6 |
| Reproducibility test (regenerate a product from components + method) | Reproducibility report | GSBPM 3.6 |
| Finalize production system and document operational procedures | Operational Procedures Manual, Production-Ready Pipeline | GSBPM 3.7 |

```{mermaid}
%%| label: fig-5
%%| fig-cap: "Implementation Pipeline from design artefacts through build/configure/test to production-ready system."
%%| fig-width: 6
flowchart LR
    subgraph design_artefacts["Design Artefacts (from Section 3)"]
        DA1["Product\nSpecifications"]
        DA2["Composite-Indicator\nSpecs"]
        DA3["Coherence\nCheck Set"]
        DA4["Content\nTemplates"]
        DA5["Approval &\nVersioning Policy"]
    end

    subgraph build["Build & Configure"]
        B1["4.1 Build Integration\n& Composition Engines"]
        B2["4.2 Build Indicator\n& Time-Series Engines"]
        B3["4.3 Build Coherence,\nContent & Approval"]
    end

    subgraph test["Test & Validate"]
        T1["4.4 Technical\nTesting"]
        T2["4.4 Coherence\nTest"]
        T3["4.4 Reproducibility\nTest"]
    end

    subgraph output["Production-Ready"]
        PR["Operational\nComposition\nPipeline"]
        OP["Operational\nProcedures"]
    end

    DA1 --> B1
    DA2 --> B2
    DA3 & DA4 & DA5 --> B3

    B1 & B2 & B3 --> T1 --> T2 --> T3
    T3 --> PR & OP

    PR -->|"ready for"| EXEC["Execution\n(Section 5)"]

    style build fill:#eff6ff,stroke:#2563eb
    style test fill:#dbeafe,stroke:#2563eb
```

## Execution Processes — "provides the statistical data"

*Framework alignment: the later GSBPM phases for this domain — see [Framework Mappings](#vs-05-framework-mappings).*

The execution phase runs the **designed and implemented pipeline** operationally for each production cycle. This corresponds to the five VS-05 value stream stages. In a mature steady state, much of the work has been pre-designed (Section 3) and pre-built (Section 4) — execution focuses on running the cycle, composing products, checking coherence, and capturing component lineage and approval so that every product is coherent, interpretable, and reproducible.

### Select and Integrate Source Datasets

**Value created:** *The right validated outputs brought together as the basis for a coherent product.*

When an "Output Data Registered" event is received from VS-04.0, execution begins by selecting and integrating the component outputs for the product. Per-cycle execution applies the designed selection rules to pick the correct State #4 output versions (by domain, period, and accuracy), integrates them into the product structure, and carries their accuracy/methodology metadata forward. Components from multiple domains, surveys, or time periods are combined per the specification, aligned with GSBPM 7.1/7.2.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Select the correct component output versions per the specification | Selected components | GSBPM 7.1 |
| Integrate components into the product structure | Integrated product base | GSBPM 7.2 |
| Carry component accuracy/methodology metadata into the product | Propagated metadata | SAF-P09 |
| Record component lineage (which output versions were used) | Component lineage | CSDA Traceability |

::: {.callout-tip title="**NSI Example — Labour Market Publication:**"}
For Q3-2026 the team selects the validated `OD-LFS-2026Q3` employment and unemployment outputs (national and NUTS-2) and the latest administrative vacancy output, pinning their exact versions and carrying their confidence intervals into the integrated product base.
:::

### Construct Composite Indicators or Indices

**Value created:** *Derived measures — indices, ratios, time series — that summarize and add meaning.*

This sub-process computes the designed composite indicators, indices, and time-series aggregates from the integrated components, aligned with GSBPM 7.2. Indicators and indices are calculated per the designed formulae and weighting; time series are chained, linked, and benchmarked per the specification; and each composite carries an appropriate uncertainty measure derived from its components. No component estimate is re-estimated — composites are built from the validated outputs as received.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Calculate composite indicators/indices per designed formulae | Composite indicators | GSBPM 7.2 |
| Construct time series (chain, link, benchmark) | Composite time series | GSBPM 7.2 |
| Derive composite uncertainty from component accuracy | Composite accuracy measures | SAF-P09 |
| Record composition method and inputs as lineage | Composite lineage | SAF-P09 |

::: {.callout-tip title="**NSI Example — CPI Headline Index:**"}
The headline CPI is composed from the validated item indices using the designed weighting and chaining; the all-items index and its main divisions are constructed, with each carrying its method and the period weights used.
:::

### Perform Consistency and Coherence Checks

**Value created:** *Confidence that the product is internally consistent and coheres with the wider statistical picture.*

This sub-process runs the designed checks, aligned with GSBPM 6.2 (Validate outputs). Internal-consistency checks confirm totals reconcile to components and breakdowns sum to totals; coherence checks compare the product against related statistics and prior releases within the designed tolerances. Discrepancies are dispositioned per policy — accepted, flagged, or returned for review — and explained where significant. No silent adjustment is made: any reconciliation is documented and traceable.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Run internal-consistency checks (totals, breakdowns reconcile) | Consistency results | GSBPM 6.2 |
| Run coherence checks vs. related and prior statistics | Coherence results | GSBPM 6.2 |
| Disposition discrepancies (accept / flag / return) and explain | Discrepancy dispositions | GSBPM 6.2 |
| Log all check results to the product audit trail | Audit trail entries | SAF-P10 |

```{mermaid}
%%| label: fig-6
%%| fig-cap: "Composition and Coherence Architecture. Component outputs are integrated and composed into indicators, then checked for internal consistency and coherence against prior products before becoming a coherent product carrying its lineage and accuracy."
%%| fig-width: 6
flowchart LR
    subgraph components["Component outputs (State #4)"]
        direction TB
        C1["Domain A\nestimates"]
        C2["Domain B\nestimates"]
        C3["Prior-period\nproducts"]
    end

    subgraph compose["Compose & Check"]
        INT["Integrate"]
        IDX["Construct\ncomposites"]
        COH["Coherence &\nconsistency checks"]
    end

    subgraph product["Statistical Product"]
        P["Coherent product\n(+ lineage + accuracy)"]
    end

    C1 --> INT
    C2 --> INT
    INT --> IDX --> COH --> P
    C3 -.->|"coherence\ncomparison"| COH

    style components fill:#ecfdf5,stroke:#059669
    style compose fill:#f0fdf4,stroke:#059669
```


::: {.callout-tip title='**NSI Example — Business Statistics Product:**'}
The composite SBS product is checked: NACE-class turnover sums to the published total, the survey- and register-based components agree within tolerance for overlapping domains, and the series is coherent with the prior year; one domain exceeds tolerance and is returned to VS-04 for review rather than silently adjusted.
:::


### Generate Analytical and Interpretive Outputs

**Value created:** *Products users can understand — narrative, key messages, and visualizations grounded in the data.*

This sub-process produces the human-facing content, aligned with GSBPM 6.3 (Interpret and explain outputs). The analytical narrative and commentary are written per the templates, key messages are stated with their supporting evidence, and tables and visualizations are produced. Content passes the editorial and quality-review workflow to ensure it is accurate, plain-language, accessible, and consistent with the data and its caveats (including the accuracy carried from VS-04).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Write analytical narrative and commentary per templates | Product narrative | GSBPM 6.3 |
| State key messages with supporting evidence | Key messages | GSBPM 6.3 |
| Produce tables and visualizations | Visualizations & tables | GSBPM 6.3 |
| Run editorial and quality review of content | Reviewed content | GAMSO QM |

::: {.callout-tip title="**NSI Example — Labour Market Publication:**"}
The quarterly commentary explains the 0.3pp rise in the employment rate, notes it is within the confidence interval, and presents a regional map and a time-series chart; the editorial review confirms the wording does not overstate a movement that is not statistically significant.
:::

### Approve and Register Statistical Products

**Value created:** *A validated, approved, registered product ready for dissemination.*

The final execution sub-process validates, approves, and registers the product, aligned with GSBPM 6.5 (Finalise outputs) and 7.1. The product is validated against the dissemination and confidentiality standards (including the disclosure risk arising from combining outputs), submitted to the designated approval authority, and — on approval — a persistent immutable product version is created with a unique identifier and full lineage (components, method, coherence results, approval record), registered per SAF-P09, with access permissions applied per SAF-P10. The sub-process concludes by publishing a "Statistical Product Registered" event, notifying downstream VS-06.0 that an approved product is available for dissemination.

**Output:** **Approved Statistical Product (Steady State #4)** — the official handover artefact to the dissemination domain.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Validate the product against dissemination and confidentiality standards | Validation result | GSBPM 6.5 |
| Submit to and obtain sign-off from the approval authority | Approval record | SAF 4.1.5 |
| Create an immutable, identified product version with full lineage | Versioned product | CSDA Traceability |
| Register metadata and publish "Statistical Product Registered" event to notify VS-06.0 | Catalog registration, event | SAF-P07 |

```{mermaid}
%%| label: fig-7
%%| fig-cap: "Statistical Product Artefact Structure. Reading guide: each box is a type of record with its fields; a connecting line means the records are linked. Each product version is linked to its component lineage, coherence results, interpretive content, and approval record, all traceable to the State #4 outputs it was composed from."
%%| fig-width: 6
erDiagram
    STATISTICAL_PRODUCT {
        string product_id PK "Unique persistent URI/UUID"
        string product_version "Immutable version identifier"
        string product_type "Publication / index / time series / dataset"
        date reference_period "Reference period"
        datetime registration_timestamp "When registered in catalog"
    }
    COMPONENT_LINEAGE {
        string component_output_id "State #4 output version used"
        string domain "Domain / source of the component"
        string composition_method "How it was combined"
        string accuracy_carried "Accuracy metadata propagated"
    }
    COHERENCE_RESULT {
        boolean internally_consistent "Totals/breakdowns reconcile"
        boolean coherent_with_related "Coherent with related statistics"
        boolean coherent_over_time "Coherent with prior products"
        int discrepancies "Count of flagged discrepancies"
    }
    INTERPRETIVE_CONTENT {
        string narrative_ref "Commentary / analytical narrative"
        string key_messages "Key messages with evidence"
        string visualizations "Tables and charts"
        boolean editorial_passed "Editorial review completed"
    }
    APPROVAL_RECORD {
        string approver "Approval authority"
        boolean confidentiality_cleared "Meets confidentiality standard"
        datetime approved_at "Approval timestamp"
        boolean release_ready "Cleared for dissemination"
    }

    STATISTICAL_PRODUCT ||--|{ COMPONENT_LINEAGE : "composed from"
    STATISTICAL_PRODUCT ||--|| COHERENCE_RESULT : "validated by"
    STATISTICAL_PRODUCT ||--|| INTERPRETIVE_CONTENT : "explained by"
    STATISTICAL_PRODUCT ||--|| APPROVAL_RECORD : "approved by"
```

## Management Processes — "provides quality reports"

*Framework alignment: GSBPM overarching Quality/Metadata Management — see [Framework Mappings](#vs-05-framework-mappings).*

The management phase runs **alongside and after** execution. It monitors the composition domain's performance, assesses the coherence and interpretability of products, ensures every product is approved and reproducible, and feeds improvement recommendations back into the design phase — closing the governance cycle.

### Monitor Process Performance

Operational performance of the composition domain must be tracked systematically across production cycles. The process owner and quality manager collect and aggregate key performance indicators, monitor throughput against the release calendar, and track paradata — which component versions and methods were used, when, by whom, and how many approval iterations occurred. This information feeds process performance dashboards that give the process owner a real-time view of domain health, aligned with the GAMSO Quality Management capability.

**Key Performance Indicators (KPIs):**

| KPI | Description | Measurement |
|---|---|---|
| On-time product rate | Products composed within the release-calendar window | Per product, per cycle |
| Coherence-check pass rate | Products passing coherence checks on first run | Per product, per cycle |
| Approval-iteration count | Number of approval cycles before sign-off | Per product, per cycle |
| Component reuse rate | Share of products reusing existing validated outputs | Per cycle |
| Reproducibility rate | Products regenerable from components + method | Per cycle |
| Processing time | Duration from output intake to product registration | Per product, per cycle |

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Collect and aggregate KPIs per production cycle | Process Performance Dashboard | GAMSO QM |
| Monitor throughput against the release calendar | Throughput Report | GAMSO QM |
| Track paradata: component versions, methods, approval iterations | Paradata Records | GAMSO QM |
| Generate process performance dashboards | Dashboard for Process Owner | GAMSO QM |

### Assess Product Quality

Beyond process performance, the quality of the products themselves must be evaluated against the criteria established in design. Each product is assessed across multiple quality dimensions: coherence (internal consistency and consistency with related and prior statistics), interpretability (clarity and accuracy of narrative and visualizations), completeness (all designed content present), and accuracy propagation (component accuracy correctly carried). Results are compared against the designed quality criteria from Section 3.5. Quality indicators are produced per product and per cycle, and trends are tracked to detect recurring coherence issues or interpretive weaknesses. This aligns with the CSDA Data Quality capability and SAF Capability 2.1.3.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Evaluate coherence (internal and with related/prior statistics) | Coherence Report (per cycle) | SAF 2.1.3 |
| Assess interpretability of narrative and visualizations | Interpretability Review | CSDA Data Quality |
| Check completeness and correct accuracy propagation | Product Completeness Report | SAF 2.1.3 |
| Identify quality trends across products and cycles | Quality Trend Analysis | SAF 2.1.3 |

### Manage Product and Version Lifecycle

The product portfolio and the versions it produces must remain current, complete, and well-governed. This sub-process governs the lifecycle of product specifications, composite-indicator definitions, and content templates — versioning them, managing transitions (e.g., an index rebasing), and retiring obsolete products. It verifies metadata completeness — that every product carries full component lineage, composition method, coherence results, and approval as an SAF-P09 compliance check — and governs the product-version store: retention, immutability, and reconciliation that catalog entries match stored versions. Metadata lineage from outputs through composition to products is tracked.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Govern product, indicator, and template lifecycle and versions | Product Version Register | SAF-P09 |
| Verify metadata completeness (component lineage, method, coherence, approval) | Metadata Quality Report | SAF-P09 |
| Govern the product-version store: retention, immutability, reconciliation | Version Store Audit | CSDA Traceability |
| Track metadata lineage from outputs to products | Metadata Lineage Audit | CSDA Traceability |

### Audit and Compliance Reporting

This sub-process produces the evidence that the composition domain operates within methodological, legal, and organizational requirements. Reproducibility-audit reports demonstrate that every product can be regenerated from its component versions plus the composition method — supporting transparency and accountability. Approval-and-confidentiality reporting confirms that every registered product was approved by the designated authority and meets the confidentiality standard, including the disclosure risk of combining outputs per SAF-P11. Standards compliance reporting confirms conformance to product and exchange standards (e.g., SDMX), and security compliance reporting verifies access controls and the integrity of the approval record. These reports satisfy the SAF Capability 4.1.5 (Accountability) obligation and feed into VS-07.0 Governance and Compliance.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Produce reproducibility-audit reports: every product regenerable | Reproducibility Audit Summary | SAF 4.1.5 |
| Report on approval and confidentiality compliance of products | Approval & Confidentiality Report | SAF-P11 |
| Report on standards compliance (products, SDMX exchange) | Standards Compliance Report | SAF 4.1.5 |
| Report on security compliance: access controls, approval-record integrity | Compliance Report (per cycle) | SAF-P10 |

### Continuous Improvement

The final management sub-process closes the governance loop by analyzing performance and quality data to identify and drive improvements. Quality trends across production cycles are examined: are coherence issues falling, are approval iterations shrinking, is component reuse rising, is interpretability improving? Improvement opportunities are identified — refining composite-indicator methods, improving coherence checks that generate false positives, streamlining the approval workflow, enhancing visualizations, and increasing reuse of validated outputs. These improvement recommendations are fed back to the design processes (Section 3), prioritized based on impact and feasibility, and tracked through subsequent design-implement-execute cycles. This is the SAF Capability 4.1.4 (Improve management) in action, and it connects to the GAMSO concept of transferring mature capabilities from innovation into production.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Analyze quality trends across production cycles | Improvement Recommendations Report | SAF 4.1.4 |
| Identify improvement opportunities: indicator methods, coherence checks, approval, visualization, reuse | Updated Design Inputs | SAF 4.1.4 |
| Feed recommendations back to design processes (Section 3) | Design feedback (closing the governance loop) | SAF 4.1.4 |
| Prioritize improvements based on impact and feasibility | Improvement Tracking Log | GAMSO Capability Mgmt |
| Track implementation of accepted improvements | Improvement Tracking Log | GAMSO Capability Mgmt |

```{mermaid}
%%| label: fig-8
%%| fig-cap: "Management Feedback Loop. Execution data flows through monitoring, quality assessment, product/version management, and audit processes. Continuous improvement feeds recommendations back to Design, closing the governance cycle."
%%| fig-width: 6
flowchart TD
    E["Execution\n(Section 5)<br/><em>data + paradata</em>"]

    M1["6.1 Monitor<br/>Process Performance<br/><em>coherence pass, timeliness</em>"]
    M2["6.2 Assess<br/>Product Quality<br/><em>coherence, interpretability</em>"]
    M3["6.3 Manage Product<br/>& Version Lifecycle<br/><em>products, versions</em>"]
    M4["6.4 Audit &<br/>Compliance Reporting<br/><em>reproducibility, approval</em>"]
    M5["6.5 Continuous<br/>Improvement<br/><em>recommendations</em>"]

    D["Design<br/>(Section 3)<br/><em>updated product specs</em>"]

    E --> M1
    E --> M2
    M1 --> M2
    M2 --> M3
    M3 --> M4
    M4 --> M5
    M5 -->|"feedback loop"| D

    M1 -->|"dashboards"| PO["Process Owner"]
    M2 -->|"quality reports"| QM["Quality Manager"]
    M4 -->|"compliance reports"| VS07["VS-07.0\nGovernance"]

    style E fill:#ecfdf5,stroke:#059669
    style D fill:#f5f3ff,stroke:#7c3aed
    style M5 fill:#fef3c7,stroke:#d97706
```

## Business Services and Interfaces

The VS-05.0 business domain exposes the following services:

| Service | Direction | Consumers | Mapped Processes |
|---|---|---|---|
| **Integration and Composition Service** | Internal (VS-04.0 → NSI) | Output data consumers, composition teams | 5.1 Select and Integrate Source Datasets |
| **Indicator and Index Service** | Internal | Composition teams, methodologists | 5.2 Construct Composite Indicators or Indices |
| **Coherence Validation Service** | Internal | Quality managers, subject-matter authors | 5.3 Perform Consistency and Coherence Checks |
| **Analytical Content Service** | Internal | Authors, editors, downstream dissemination | 5.4 Generate Analytical and Interpretive Outputs |
| **Product Provisioning Service** | Internal (NSI → VS-06.0) | Dissemination teams | 5.5 Approve and Register Statistical Products |
| **Product Catalog Service** | Internal | All data consumers across the NSI | 6.3 Manage Product & Version Lifecycle |
| **Design and Methodology Service** | Internal | Product managers, indicator methodologists | 3.1–3.5 All design processes |

**Interface specifications:**

- **Product Provisioning Service** interface: event-driven notification ("Statistical Product Registered") + catalog query API for downstream consumers to discover and access approved products, their lineage, and accuracy
- **Indicator and Index Service** interface: composite-construction API and a methodology/parameters query API
- **Product Catalog Service** interface: search/browse API for products, component lineage, coherence results, and approval records

### Boundary Interface Specifications

The domain is loosely coupled (SAF-P07) to its neighbors through two steady-state interfaces. Specifying each boundary explicitly — the handover artefact, the metadata it must carry, the event that triggers it, and where responsibility transfers — makes the loose-coupling contract concrete and testable.

| Boundary | Handover Artefact | Required Metadata | Trigger Event | Responsibility Transfer |
|---|---|---|---|---|
| **VS-04.0 → VS-05.0** (intake) | Output Data / Statistics (State #4) | Methodology and parameters, weights, accuracy measures, model diagnostics, applied-SDC record, output-version identifier, lineage to processed source, BIV classification | "Output Data Registered" event | VS-04.0 retains custody of the output version; VS-05.0 assumes responsibility for composing products on event receipt |
| **VS-05.0 → VS-06.0** (handover) | Approved Statistical Product (State #4) | Component lineage, composition/indicator method, propagated accuracy, coherence results, interpretive content, approval record, confidentiality status, product-version identifier, BIV classification | "Statistical Product Registered" event | VS-05.0 retains custody of the product version; VS-06.0 assumes responsibility for dissemination and service delivery on event receipt |

Each interface exchanges a registered, immutable steady-state artefact plus its metadata — never internal working data — so neither side needs knowledge of the other's internal processing.

## Business Objects and Data Flow

```{mermaid}
%%| label: fig-9
%%| fig-cap: "Business Object Lifecycle across all four process types. Design objects govern implementation, which produces the pipeline that composes execution objects into products, which are assessed by management objects, which feed back to design."
%%| fig-width: 6
flowchart TB
    design["🔷 Design Artefacts<br/><small>Product Specs · Composite-Indicator Specs<br/>Coherence Checks · Approval & Versioning Policy</small>"]
    implement["🔧 Implementation Assets<br/><small>Integration & Composition Engines · Indicator Engines<br/>Coherence & Content Tooling · Approval Store</small>"]
    execute["⚡ Execution Objects"]
    manage["📊 Management Reports"]

    design -->|"govern building"| implement
    implement -->|"produces pipeline<br/>that processes"| execute
    execute -->|"assessed by"| manage
    manage -->|"feeds back to"| design

    subgraph execute_detail [" "]
        direction LR
        OD["Output Data<br/>(State #4)"]:::bo -->|"composed & approved as"| SP["Statistical Product<br/>(State #4)"]:::bo
    end

    execute --> execute_detail
    OD -->|generates| logs["Component Lineage · Coherence Results · Approval Records"]

    classDef bo fill:#fbbf24,stroke:#b45309,color:#000
    style design fill:#f5f3ff,stroke:#7c3aed
    style implement fill:#dbeafe,stroke:#2563eb
    style execute fill:#fef9c3,stroke:#b45309
    style manage fill:#dcfce7,stroke:#16a34a
    style execute_detail fill:none,stroke:none
    style logs fill:#fff,stroke:#888,stroke-dasharray: 5 5
```


## Business Events

```{mermaid}
%%| label: fig-10
%%| fig-cap: "Event-Driven Choreography between the upstream domain (VS-04.0) and NSI teams, showing events across the Design → Implement → Execute → Manage cycle. The management phase closes the loop by feeding improvements back to design."
%%| fig-width: 6

sequenceDiagram
    participant US as Upstream (VS-04.0)
    participant NSI as NSI Teams
    participant PM as Process Mgmt

    rect rgb(245, 243, 255)
    Note over NSI: Design Phase
    NSI->>NSI: Define product specs, composite indicators,<br/>coherence checks & approval policy
    NSI-->>NSI: Design Artefacts Published
    end

    rect rgb(239, 246, 255)
    Note over NSI: Implementation Phase
    NSI->>NSI: Build integration/composition engines,<br/>coherence, content & approval tooling
    NSI-->>NSI: Pipeline Production-Ready
    end

    rect rgb(236, 253, 245)
    Note over NSI,US: Execution Phase (per cycle)
    US-->>NSI: Output Data Registered event
    NSI->>NSI: Select & integrate components; construct composites
    NSI->>NSI: Run coherence checks; produce interpretive content

    NSI->>NSI: Validate against standards; submit for approval

    alt Approved
        NSI->>NSI: Create immutable product version,<br/>register lineage & metadata
        NSI-->>NSI: Statistical Product Registered event
    else Not approved
        NSI->>NSI: Revise / return component to VS-04
    end
    end

    rect rgb(254, 243, 199)
    Note over PM: Management Phase
    PM->>PM: Monitor coherence & timeliness, assess product<br/>quality, produce audit reports
    PM-->>NSI: Improvement Recommendations
    end
```

<a id="vs-05-framework-mappings"></a>

## Framework Mappings

This reference table maps each process group of this document to the international frameworks (GSBPM, GAMSO, CSDA) and the SAF capability model. It is intended for architects and auditors; the narrative sections above do not depend on it.

| Process group | GSBPM | GAMSO | CSDA | SAF Capabilities |
|---|---|---|---|---|
| **Design** | Phase 1 (Specify Needs), Phase 2 (Design: 2.1–2.5) | Production (design activities), Capability Management | Data Governance, Metadata Management, Data Quality | 1.1.2 Design statistics product, 2.1.2 Metadata management, 2.1.3 Statistical quality management |
| **Implementation** | Phase 3 (Build: 3.1–3.7) | Capability Management | Data Processing / Dissemination preparation (setup), Data Governance (configuration) | 1.1.3 Build statistics product, 3.2.1 Application development, 3.2.2 Functional management |
| **Execution** | Phase 6 (Analyze: 6.2 Validate outputs, 6.3 Interpret & explain, 6.5 Finalise outputs) + Phase 7 (7.1 Update output systems, 7.2 Produce dissemination products) | Production (execution) | Data Analysis / Dissemination preparation (execution) | 2.1.2 Metadata management, 2.1.3 Statistical quality management |
| **Management** | Overarching processes (Quality Management, Metadata Management) | Corporate Support (Quality Management, Data Management, Metadata Management), Capability Management (improvement) | Data Quality, Data Governance, Traceability | 2.1.3 Statistical quality management, 4.1.4 Improve management, 4.1.5 Accountability |

## Applying This to Your NSI

### Maturity Assessment Checklist

Use this checklist to assess your NSI's maturity across all four process types — not just execution.

**Design Maturity**

- [ ] Do we have documented product specifications with their component outputs and selection rules?
- [ ] Do we have formal composite-indicator and time-series construction specifications?
- [ ] Do we have documented internal-consistency and coherence checks with tolerances?
- [ ] Do we have content templates and an editorial-review policy for interpretive content?
- [ ] Do we have an approval, confidentiality, and product-versioning policy defined before composition begins?

**Implementation Maturity**

- [ ] Are our composition engines built from design specifications (not ad-hoc spreadsheets)?
- [ ] Do composites carry an uncertainty measure derived from their components?
- [ ] Can a product be reproduced identically from its component versions plus the composition method?
- [ ] Is the approval workflow and versioning store implemented and tamper-evident?
- [ ] Do we have a formal testing process (technical, coherence, reproducibility)?

**Execution Maturity**

- [ ] Do we select pinned component output versions and carry their accuracy metadata forward?
- [ ] Do we construct composites without re-estimating component outputs?
- [ ] Do we run internal-consistency and coherence checks and explain discrepancies?
- [ ] Do we produce reviewed interpretive content consistent with the data and its caveats?
- [ ] Do we approve and register every product as an immutable version with full lineage?

**Management Maturity**

- [ ] Do we track KPIs (coherence pass rate, approval iterations, reproducibility) across cycles?
- [ ] Do we assess coherence and interpretability of products?
- [ ] Do we govern product/version lifecycles and the product-version store?
- [ ] Do we produce reproducibility-audit, approval/confidentiality, and standards-compliance reports?
- [ ] Do we have a formal improvement process that feeds back into design?

### End-to-End Scenarios

Each scenario walks through **all four process types**, demonstrating how the governance pattern works in practice.

#### Scenario A: Labour Market Quarterly Publication

**Design Phase:** Product managers specify the quarterly labour-market publication: employment and unemployment rates (national and NUTS-2), a vacancy indicator, narrative, and a regional visualization, drawing on the validated LFS and administrative outputs. Coherence checks against prior quarters and the approval workflow are designed.

**Implementation Phase:** Engineers configure the integration engine (pinned LFS/administrative outputs), the time-series engine for the headline series, coherence checks vs. prior quarters, and the content/approval tooling. Coherence and reproducibility tests pass on historical data.

**Execution Phase:** For Q3-2026, an Output Data Registered event arrives. The team integrates the pinned `OD-LFS-2026Q3` outputs (carrying their CIs), constructs the seasonally-relevant series, and runs coherence checks (all reconcile; coherent with Q2). The commentary explains the 0.3pp employment-rate rise and notes its significance; visualizations are produced and editorially reviewed. The product is approved and registered as an immutable version with full lineage; VS-06.0 is notified.

**Management Phase:** Coherence-check pass rate is 100%, approval completed in one iteration, all component CIs correctly propagated. Improvement recommendation: add an automated check comparing the vacancy indicator to a related administrative series. Recommendations fed back to design.

#### Scenario B: Structural Business Statistics Composite Product

**Design Phase:** The composite SBS product is specified to integrate the register-based and survey-based turnover/employment estimates for the same NACE × region domains, with internal-consistency checks (domains sum to totals) and coherence vs. national-accounts inputs.

**Implementation Phase:** Engineers configure integration of the pinned `OD-BUS` outputs, the consistency checks, and dominance-aware confidentiality validation for the composite. Coherence and reproducibility tests pass.

**Execution Phase:** Q3-2026: an Output Data Registered event arrives. The register- and survey-based components are integrated for overlapping domains; NACE-class turnover sums to the published total; the components agree within tolerance except one domain, which is returned to VS-04 for review rather than adjusted. Once resolved, the product is approved and registered (`SP-BUS-2026Q3-001`) with lineage to its components; VS-06.0 is notified.

**Management Phase:** One coherence discrepancy this cycle (resolved upstream); component reuse rate high; reproducibility audit passes. Improvement recommendation: tighten the tolerance for the recurring domain and document the reconciliation. Recommendations fed back to design.

#### Scenario C: Consumer Price Index Product

**Design Phase:** The CPI product is specified to compose the headline all-items index and main divisions from the validated item indices, with chaining/rebasing rules, coherence checks against the prior month and year, and analytical commentary.

**Implementation Phase:** Engineers configure the index-composition engine (designed weights and chaining), coherence checks, and the commentary/approval tooling. Coherence and reproducibility tests pass; the composed headline matches the expected value on test data.

**Execution Phase:** For the monthly run, an Output Data Registered event arrives with the validated item indices. The headline and division indices are composed with the period weights, coherence checks confirm consistency with the prior month and year, and the commentary explains the main contributors to the monthly change. The product is approved and registered with full lineage; VS-06.0 is notified.

**Management Phase:** Coherence pass rate 100%, headline reproducible from item indices + weights, approval in one iteration. Improvement recommendation: enhance the contributions visualization for the commentary. Recommendations fed back to design.

## VS-06.0 Dissemination and Service Delivery

### Purpose and Scope

This document specifies the complete business layer for the **Dissemination** business domain, corresponding to the *VS-06.0 Dissemination and Service Delivery Value Stream*. It also covers 4 governance process types:

- **Design** — how the dissemination strategy, channels, and release processes are specified and planned (produces metadata)
- **Implementation** — how the dissemination platforms and release pipeline are built, configured, and tested (produces the execution process)
- **Execution** — how products are operationally prepared, released, supported, and monitored (produces statistical data)
- **Management** — how the domain is monitored, quality-assessed, and improved (produces quality reports)

::: {.callout-warning title="Out of Scope"}
Application and Technology layer specifications are out of scope for this document (the technical platforms themselves are provided by VS-09.0 Infrastructure and Platform Enablement). Composing and approving statistical products is out of scope — it belongs to VS-05.0; VS-06 disseminates products that have already been approved and registered.
:::





*A note on numbering:* each `VS-0x.y` below is both a value stream stage (*what value* is added) and a business process (*how* it is done); the numbering maps one-to-one. See the key-concepts box above.



### Position in the Statistical Value Chain

VS-06.0 is the sixth and final primary value stream — it receives approved statistical products from VS-05.0 and publishes, distributes, and makes them accessible to users through trusted, secure channels. It is the "Release & Serve" orchestration stage where statistical products become societal value.

```{mermaid}
%%| label: fig-1
%%| fig-cap: "Value Stream Context Map. VS-06.0 is highlighted as the dissemination stage — the exit point of the value chain, releasing statistics to users and society."
%%| fig-width: 6


flowchart TD
    subgraph primary["Primary Value Streams"]
        direction LR
        VS01["VS-01.0
        Data Acquisition
        & Ingestion"]
        VS02["VS-02.0
        Data Standardization
        & Integration"]
        VS03["VS-03.0
        Data Editing
        & Enrichment"]
        VS04["VS-04.0
        Estimation, Analysis
        & Modeling"]
        VS05["VS-05.0
        Statistical Product
        Composition"]
        VS06["**VS-06.0**
        Dissemination
        & Service Delivery"]:::highlight
        VS01 --> VS02 --> VS03 --> VS04 --> VS05 --> VS06
    end

    subgraph supporting["Supporting Value Streams"]
        VS07["VS-07.0
        Governance &
        Compliance"]
        VS08["VS-08.0
        Innovation &
        Methodology"]
        VS09["VS-09.0
        Infrastructure &
        Platform Enablement"]
        VS10["VS-10.0
        Customer &
        Stakeholder Engagement"]
    end

    VS06 ==>|"released to"| USERS["Users & Society
    (State #6 — Consumed)"]
    supporting -.->|"enables"| primary

    classDef highlight fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
    style USERS fill:#0f766e,color:#fff,stroke:#0f766e
```

### Steady State Transition

VS-06.0 transitions data from **Steady State #4 (approved statistical products)** to **Steady State #5 (Released Data)** — products that have undergone final disclosure control (additional confidentiality protection beyond State #4), are documented for correct interpretation, and are published or delivered to external parties via trusted channels. Once released, data is used externally as **Steady State #6 (Consumed Data)**, outside the NSI's direct control.

```{mermaid}
%%| label: fig-2
%%| fig-cap: "Steady State Transition from approved products (State #4) to Released Data (State #5), consumed externally as State #6."
%%| fig-width: 6
flowchart LR
    subgraph upstream["Upstream Domain (VS-05.0)"]
        SP["Approved Statistical
        Products (State #4)"]
    end

    subgraph boundary["Dissemination Boundary"]
        QG["Dissemination Service
        (Prepare & disclosure-control, Publish,
        Provide access, Support users, Monitor)"]
    end

    subgraph internal["Released Domain (VS-06.0)"]
        RD["Released Data
        (State #5)"]
    end

    subgraph external["External"]
        CD["Consumed Data
        (State #6)"]
    end

    SP --> QG --> RD --> CD

    style internal fill:#2563eb,color:#fff,stroke:#1d4ed8,stroke-width:3px
    style upstream fill:#7d7d7d,color:#fff,stroke:#1d4ed8,stroke-width:1px
    style boundary fill:#FFF,stroke-dasharray:5,5
    style external fill:#0f766e,color:#fff,stroke:#0f766e
```

::: {.callout-tip title='Release readiness criteria (Examples)*'}
- Dissemination channels and formats selected for the target users (open data, API, publication, secure research access)
- Final statistical disclosure control applied; output further protected vs State #4 where required
- Released microdata de-identified to the agreed standard
- Documentation, metadata, and methodology notes prepared for correct interpretation
- Release timing managed per the release calendar and equal-access/embargo policy
- Accessibility standards met (formats, languages, machine-readability)
- Usage monitoring and feedback channels in place
:::

::: {.callout-important title="The dissemination discipline — accessibility, trust, and responsible use"}
VS-06 is the chain's exit point: it converts statistical output into societal value. The guarantee here is **accessibility and trust** — accurate, timely, understandable delivery through trusted, secure channels — gated by **final statistical disclosure control** (no release without confidentiality clearance) and supported by documentation and user services that enable **responsible use**. Equal access to released statistics (managed release timing, embargo discipline) and accessibility (formats, languages, machine-readability) are explicit obligations.
:::

::: {.callout-note title="Inherited from VS-05.0"}
VS-06 receives approved, registered statistical products **plus** the metadata VS-05 attached — component lineage, composition method, propagated accuracy, coherence results, the approval record, and the product's confidentiality status. VS-06 applies the **final disclosure control for release** (beyond the initial disclosure control of VS-04 and the standards check of VS-05), formats the product for each channel, and publishes — it does not alter the statistics, only protects, formats, and delivers them.
:::

::: {.callout-note title="Reliance on supporting value streams"}
Dissemination is a strategic, user-centered activity that depends on the supporting value streams: **VS-07.0 Governance and Compliance** ensures all dissemination complies with data-protection and confidentiality law; **VS-09.0 Infrastructure and Platform Enablement** provides the portals, APIs, and secure research environments; and **VS-10.0 Customer and Stakeholder Engagement** ensures dissemination services meet real user needs. The usage and feedback gathered here (Section 5.5) flow back to VS-10 and across the chain.
:::


### The Four-Process Governance Pattern



```{mermaid}
%%| label: fig-3
%%| fig-cap: "The Four-Process Governance Pattern. Each process type produces a distinct artefact class. The cycle closes when Management findings feed back into Design improvements."
%%| fig-width: 6
flowchart LR
    D["**Design**
    _provides metadata_

    Dissemination & access strategy, release
    & disclosure policy, support model"]
    I["**Implement**
    _provides the execution process_

    Configured publication & access channels,
    disclosure-control & release tooling"]
    E["**Execute**
    _provides the statistical data_
    Released products, access services,
    user support, usage data"]
    M["**Manage**
    _provides quality reports_
    Usage & accessibility dashboards, release
    quality scorecards, improvement recommendations"]

    D -->|"design artefacts
    guide building"| I
    I -->|"production-ready
    process"| E
    E -->|"data & process logs
    for assessment"| M
    M -->|"improvement
    feedback"| D

    style D fill:#7c3aed,color:#fff,stroke:#6d28d9
    style I fill:#2563eb,color:#fff,stroke:#1d4ed8
    style E fill:#059669,color:#fff,stroke:#047857
    style M fill:#d97706,color:#fff,stroke:#b45309
```




### Governing Principles

The following principles directly govern the VS-06.0 business domain:

| Principle | Statement | Application to VS-06.0 |
|---|---|---|
| **SAF-P01** | Actively participate in open source to maintain collective control over statistical processes | NSIs should contribute to open source communities for dissemination platforms, APIs, and visualization tooling, ensuring collective control over critical delivery capabilities rather than vendor dependence. |
| **SAF-P07** | Implement loosely coupled processes and systems | The dissemination domain consumes approved products through the State #4 interface without knowledge of how they were composed, and exposes released data through stable, versioned access services. |
| **SAF-P08** | Data is shared property | Released data is made broadly and equally available to all authorized users through open and standard channels, maximising reuse while respecting confidentiality. |
| **SAF-P09** | No data without metadata and classification | Every released product carries the metadata, methodology notes, and documentation users need to interpret it correctly; released datasets are accompanied by structural and reference metadata (e.g., SDMX). |
| **SAF-P10** | Security By Design | Access controls, secure channels, and integrity protection are embedded in publication and access services — including secure research environments for sensitive microdata — not added as an afterthought. |
| **SAF-P11** | Privacy By Design | Final statistical disclosure control and de-identification are applied before release, and the disclosure risk of every released product and microdata file is assessed and cleared by design. |

::: {.callout-note title="Cross-cutting principle application"}
Several principles cut across all four process types. SAF-P11 (Privacy By Design) is the release gate: disclosure control is designed (Section 3.2/3.4), implemented (Section 4.2), and applied at execution (Section 5.2) before anything is published. SAF-P08 (data is shared property) and SAF-P09 (metadata) drive open, well-documented, equal-access release. SAF-P10 (Security By Design) governs access services and secure research environments across Execution (Sections 5.3–5.4). SAF-P07 (loosely coupled) governs the State #4 intake interface from VS-05.0 and the released-data access interface to external users.
:::

### Capability Foundations

VS-06.0 draws on the following SAF capabilities:

| Capability Group | Capabilities | Role in VS-06.0 |
|---|---|---|
| **1.1 Statistical design and build** | 1.1.2 Design statistics product, 1.1.3 Build statistics product | Design dissemination products/services and build the release and access pipeline |
| **2.1 Data management** | 2.1.1 Data lifecycle management, 2.1.2 Metadata management, 2.1.3 Statistical quality management | Manage released data and its metadata, and the quality of release and access |
| **3.2 Computerization and automation** | 3.2.1 Application development, 3.2.2 Functional management | Build and maintain publication channels, APIs, dashboards (with VS-09 platforms) |
| **3.3 Security and Privacy** | 3.3.1 Privacy management, 3.3.2 Security planning | Apply final disclosure control and secure access to released and microdata products |
| **4.1 Governance** | 4.1.1 Strategy and governance, 4.1.2 Policy and planning, 4.1.4 Improve management, 4.1.5 Accountability | Govern release, manage equal-access policy, plan improvements, report on compliance |

### Metadata Perspective

It is considered that metadata is an essential product of the Design phase and a critical concern of every other phase. In this domain, metadata is what enables responsible use: every released product must carry the documentation, methodology, and reference metadata users need. The table below consolidates the metadata produced across all four process types, covering both data metadata (about the released products) and process metadata or paradata (about how the process runs).

| Process Type | Data Metadata Produced | Process Metadata (Paradata) Produced |
|---|---|---|
| **Design** | Dissemination & access strategy, channel/format specs, release & disclosure policy, documentation standards | Design decisions log, policy version, review and approval records |
| **Implement** | Channel configurations, API/dataset templates, disclosure-control parameters, documentation templates | Build log, test results, accessibility-test outcomes, deployment approvals |
| **Execute** | Per-release documentation, applied-SDC record, channel/format published, release timestamp, access-service metadata | Operator identity, release-calendar adherence, embargo handling, publication run identifiers |
| **Manage** | Usage statistics, accessibility assessments, user-satisfaction metrics, release-quality reports | Usage dashboards, feedback logs, improvement decisions, audit findings |


## Business Roles and Actors



| Role                        | Process Orientation | Description                                                                                       |
|-----------------------------|---------------------|---------------------------------------------------------------------------------------------------|
| **Upstream Data Provider (VS-05.0)** | External (internal NSI) | Supplies approved statistical products (State #4) with their metadata and approval record |
| **Data User**               | External            | Consumes released data — policymakers, researchers, journalists, businesses, the public            |
| **Dissemination Manager**   | Design              | Designs the dissemination and access strategy, product/service portfolio, and release calendar     |
| **Disclosure-Control Designer** | Design          | Designs the final disclosure-control rules and de-identification standards for release              |
| **Channel/Service Designer**| Design              | Designs the access channels, formats, APIs, dashboards, and secure research access                 |
| **Data Engineer**           | Implementation      | Builds and configures publication channels, APIs, and access services (on VS-09 platforms)         |
| **System Configurator**     | Implementation      | Configures release tooling, access controls, and disclosure-control tooling                       |
| **Test Manager**            | Implementation      | Plans and executes testing of the release pipeline (technical, accessibility, security)            |
| **Process Owner**           | Management          | Accountable for the end-to-end performance of the dissemination domain                             |
| **Compliance Officer**      | Management          | Ensures data-protection, confidentiality, and equal-access compliance (with VS-07), produces audits |
| **Quality Manager**         | Management          | Monitors usage/accessibility KPIs, produces quality reports, and drives continuous improvement     |
| **Release Manager**         | Execution           | Manages the release event: timing, embargo, equal access, and publication                          |
| **Open-Data / API Product Owner** | Execution     | Operates the open-data, API, and dashboard services for released data                              |
| **User-Support Lead**       | Execution           | Provides documentation, helpdesk support, and training for correct interpretation and use          |
| **Engagement / Communications Officer** | Execution | Promotes releases and gathers user feedback (with VS-10)                                            |



## Design Processes — "provides metadata"

*Framework alignment: GSBPM Phases 1–2 — see [Framework Mappings](#vs-06-framework-mappings).*

The design phase produces the **metadata artefacts** that govern all subsequent phases — the dissemination and access strategy, the disclosure-control and release policy, the channel/format specifications, and the user-support and documentation model. Without well-designed strategy and policy, release becomes ad-hoc and risks confidentiality breaches or inequitable access, and management has no baseline to measure accessibility and impact against.

### Design the Dissemination and Access Strategy

The starting point is deciding who the products are for and how they will be reached. This sub-process defines the target user groups and their needs (with VS-10), the access channels and release formats (open data, API, research access, publications, dashboards), the release calendar, and the equal-access/embargo policy. It maps each product to its appropriate channels and formats, aligned with GSBPM 2.5 and Phase 7 design.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define target user groups and their needs (with VS-10) | User Segmentation | GSBPM 2.1 |
| Define access channels and release formats (open data, API, research access, publications) | Channel & Format Strategy | GSBPM 2.5 |
| Define the release calendar and equal-access/embargo policy | Release Calendar & Access Policy | SAF 4.1.5 |
| Map each product to its channels and formats | Product-Channel Map | GSBPM 2.5 |

::: {.callout-tip title="**NSI Example — Labour Market Statistics:**"}
The labour-market dissemination strategy targets policymakers (press release + commentary on the release date), researchers (API + downloadable series), and the public (interactive dashboard). The release calendar is published in advance and an embargo gives accredited media pre-access under agreement, ensuring equal access at the release moment.
:::


### Design Disclosure-Control and De-identification for Release

This sub-process designs the final confidentiality protection applied before release. It specifies the disclosure-control rules for tables and dashboards (suppression, rounding, perturbation) over and above the protection already applied upstream, the de-identification standard for any released microdata, and the disclosure-risk criteria a release must meet. Differential treatment by channel is designed — for example, more detailed microdata only via a secure research environment — aligned with SAF-P11 and GSBPM 6.4.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define final disclosure-control rules for tables/dashboards | Release SDC Rules | SAF-P11 |
| Define de-identification standard for released microdata | De-identification Standard | SAF-P11 |
| Define disclosure-risk criteria a release must meet | Disclosure-Risk Criteria | SAF-P11 |
| Design differential treatment by channel (open vs. secure research access) | Channel Protection Design | SAF-P10 |

### Design Channels, Formats, and Documentation

This sub-process designs the delivery mechanics. It specifies the publication formats and accessibility standards (machine-readable formats, languages, web-accessibility), the API and dataset structures (e.g., SDMX), the dashboard and visualization designs, the secure research environment access model, and the documentation standard (methodology notes, metadata, user guides) that must accompany every release. It draws on the platforms provided by VS-09, aligned with GSBPM 2.5/3 design.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Specify publication formats and accessibility standards | Format & Accessibility Standard | GSBPM 2.5 |
| Specify API/dataset structures (e.g., SDMX) | API & Dataset Specification | CSDA Dissemination |
| Specify dashboards, visualizations, and research-access model | Service Design | GSBPM 2.5 |
| Define the documentation standard accompanying every release | Documentation Standard | SAF-P09 |

### Design User Support, Promotion, and Feedback Model

This sub-process designs how users are supported and heard. It specifies the user-support model (documentation, helpdesk, training), the promotion/communication approach for releases (with VS-10), and the usage-monitoring and feedback model — what is measured (usage, satisfaction), how feedback is collected, and how it routes back into improvement. The equal-access and correction/erratum policy round out the design, aligned with GSBPM 7 design and Phase 8.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define the user-support model (documentation, helpdesk, training) | User-Support Model | GSBPM 2.5 |
| Define promotion/communication approach for releases (with VS-10) | Communication Plan | GSBPM 2.5 |
| Define usage-monitoring and feedback model | Usage & Feedback Model | GSBPM 2.5 |
| Define correction/erratum and re-release policy | Correction Policy | SAF 4.1.5 |

### Design Release Governance and Audit Framework

The final design sub-process ensures releases are governed, equitable, and auditable. It defines the release approval/sign-off workflow, the equal-access controls (no privileged early access outside policy), the release-versioning policy (identity, revisions/corrections, retention), the lineage requirements from each release back to its approved product, and the role-based access controls for access services in line with SAF-P10.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Define release approval/sign-off workflow | Release Approval Policy | SAF 4.1.5 |
| Define equal-access controls and embargo governance | Equal-Access Controls | SAF 4.1.5 |
| Define release-versioning and lineage requirements | Versioning & Lineage Policy | CSDA Traceability |
| Design role-based access control for access services | Access Control Design | SAF-P10 |

```{mermaid}
%%| label: fig-4
%%| fig-cap: "Design Process Decomposition. Approved products, user needs, and confidentiality/access law flow into five design sub-processes, producing metadata artefacts that govern Implementation, Execution, and Management."
%%| fig-width: 6
flowchart TB
    subgraph inputs["Inputs"]
        SP["Approved Products<br/><small>(State #4 from VS-05)</small>"]
        FW["Framework Standards<br/><small>GSBPM · GAMSO · CSDA</small>"]
        USR["User Needs<br/><small>(via VS-10)</small>"]
        LAW["Confidentiality & Access Law<br/><small>(via VS-07)</small>"]
    end

    subgraph design["Design Sub-Processes"]
        D1["3.1 Dissemination<br/>& Access Strategy"]
        D2["3.2 Disclosure-Control<br/>& De-identification"]
        D3["3.3 Channels, Formats<br/>& Documentation"]
        D4["3.4 User Support,<br/>Promotion & Feedback"]
        D5["3.5 Release Governance<br/>& Audit Framework"]
    end

    subgraph outputs["Metadata Artefacts"]
        O1["Channel & Format Strategy"]
        O2["Release SDC Rules"]
        O3["Service & Documentation Specs"]
        O4["Support & Feedback Model"]
        O5["Release Governance Policy"]
    end

    SP --> D1
    USR --> D1
    FW -.->|inform| design
    LAW --> D2

    D1 --> D2 --> D3 --> D4 --> D5

    D1 --> O1
    D2 --> O2
    D3 --> O3
    D4 --> O4
    D5 --> O5

    outputs -->|govern| NEXT["Implementation (§4) · Execution (§5)<br/>measured by Management (§6)"]

    style design fill:#f5f3ff,stroke:#7c3aed
    style outputs fill:#ede9fe,stroke:#7c3aed
```

## Implementation Processes — "provides the execution process"

*Framework alignment: GSBPM Phase 3 (Build) — see [Framework Mappings](#vs-06-framework-mappings).*

The implementation phase takes the metadata artefacts from Design and **builds, configures, and tests** the production-ready dissemination and access pipeline — on the platforms provided by VS-09.0. Nothing is published operationally until this phase is complete.

### Build Publication and Access Channels

This sub-process turns the channel and format designs into operational services. Publication channels (website/publication system), the API and open-data services, dashboards, and the secure research environment access are built or configured on the VS-09 platforms per the designed formats and accessibility standards. SDMX-compliant dataset and metadata exchange is configured, and access controls are applied per the designed model, following GSBPM 3.1–3.3.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build/configure publication channels and the open-data/API services | Configured publication & API services | GSBPM 3.3 |
| Build/configure dashboards and visualization services | Configured dashboards | GSBPM 3.3 |
| Configure secure research environment access | Research-access service | SAF-P10 |
| Configure SDMX-compliant dataset and metadata exchange | Standard exchange interfaces | CSDA Dissemination |

::: {.callout-tip title="**NSI Example — Open Data and API:**"}
The team configures an SDMX-based API and a bulk open-data download for the labour-market series on the NSI's VS-09 platform, with rate-limiting and machine-readable metadata, plus a public dashboard fed from the same released datasets.
:::

### Configure Disclosure-Control and Release Tooling

The designed final disclosure-control rules and release policy are implemented. SDC tooling is configured to apply the designed suppression/rounding/perturbation to tables and dashboards and to de-identify released microdata, with disclosure-risk checks enforced before publication. Release tooling is configured for managed-timing release, embargo handling, and equal-access enforcement, following GSBPM 6.4/7.3.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Configure final SDC tooling (suppression/rounding/perturbation) | Configured SDC tooling | SAF-P11 |
| Configure microdata de-identification to the designed standard | De-identification component | SAF-P11 |
| Enforce disclosure-risk checks before publication | Release disclosure gate | SAF-P11 |
| Configure managed-timing release, embargo, and equal-access enforcement | Release-management tooling | SAF 4.1.5 |

### Build Documentation, Support, and Usage-Monitoring Services

This sub-process implements the user-facing support and the feedback loop. Documentation/metadata services are built so every release is accompanied by methodology notes, reference metadata, and user guides. Helpdesk and training support is set up per the support model. Usage-monitoring and feedback collection are implemented to capture usage statistics, satisfaction, and feedback, and to route them into the improvement loop (and to VS-10). The release-versioning store is built so each release is identified, immutable, and traceable to its approved product, and event notifications are configured to signal a release.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Build documentation/metadata services for every release | Documentation services | SAF-P09 |
| Set up helpdesk and training support | User-support services | GSBPM 3.3 |
| Implement usage-monitoring and feedback collection | Usage & feedback tooling | GSBPM 3.3 |
| Build the release-versioning store and configure the "Statistics Released" event | Versioning store, event publication | CSDA Traceability |

### Test and Validate the Pipeline

Before the pipeline goes into production, it must be rigorously verified. Technical testing covers all components — publication channels, API, dashboards, research access, SDC tooling, release tooling, and documentation/support services (GSBPM 3.5). Integration testing validates the end-to-end flow from product intake through preparation, disclosure control, release, to access and support. An **accessibility test** confirms formats meet the accessibility standard; a **security/disclosure test** confirms access controls and that no output breaches the disclosure-risk criteria; and a **release-rehearsal** confirms managed timing and embargo work. The phase concludes with finalization of the production system and documentation of operational procedures (GSBPM 3.6–3.7).

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Technical testing of all individual components | Unit test reports | GSBPM 3.5 |
| Integration testing: end-to-end flow from intake to access & support | Integration test report | GSBPM 3.5 |
| Accessibility test (formats, languages, machine-readability) | Accessibility test report | GSBPM 3.6 |
| Security/disclosure test (access controls, disclosure-risk criteria) | Security & disclosure test report | SAF-P10, SAF-P11 |
| Release rehearsal (managed timing, embargo, equal access) | Release-rehearsal report | GSBPM 3.6 |
| Finalize production system and document operational procedures | Operational Procedures Manual, Production-Ready Pipeline | GSBPM 3.7 |

```{mermaid}
%%| label: fig-5
%%| fig-cap: "Implementation Pipeline from design artefacts through build/configure/test to production-ready system."
%%| fig-width: 6
flowchart LR
    subgraph design_artefacts["Design Artefacts (from Section 3)"]
        DA1["Channel & Format\nStrategy"]
        DA2["Release SDC\nRules"]
        DA3["Service &\nDocumentation Specs"]
        DA4["Support &\nFeedback Model"]
        DA5["Release Governance\nPolicy"]
    end

    subgraph build["Build & Configure"]
        B1["4.1 Build Publication\n& Access Channels"]
        B2["4.2 Configure SDC\n& Release Tooling"]
        B3["4.3 Build Docs,\nSupport & Monitoring"]
    end

    subgraph test["Test & Validate"]
        T1["4.4 Technical\nTesting"]
        T2["4.4 Accessibility &\nDisclosure Tests"]
        T3["4.4 Release\nRehearsal"]
    end

    subgraph output["Production-Ready"]
        PR["Operational\nDissemination\nPipeline"]
        OP["Operational\nProcedures"]
    end

    DA1 & DA3 --> B1
    DA2 & DA5 --> B2
    DA3 & DA4 --> B3

    B1 & B2 & B3 --> T1 --> T2 --> T3
    T3 --> PR & OP

    PR -->|"ready for"| EXEC["Execution\n(Section 5)"]

    style build fill:#eff6ff,stroke:#2563eb
    style test fill:#dbeafe,stroke:#2563eb
```

## Execution Processes — "provides the statistical data"

*Framework alignment: the later GSBPM phases for this domain — see [Framework Mappings](#vs-06-framework-mappings).*

The execution phase runs the **designed and implemented pipeline** operationally for each release cycle. This corresponds to the five VS-06 value stream stages. In a mature steady state, much of the work has been pre-designed (Section 3) and pre-built (Section 4) — execution focuses on running the release, serving users, and monitoring usage, with final disclosure control as the gate that must pass before anything is published.

### Confirm Dissemination and Access Plan

**Value created:** *The right channels, formats, and timing confirmed for this release.*

When a "Statistical Product Registered" event is received from VS-05.0, execution begins by confirming the dissemination plan for the release. In a mature steady state the strategy has been designed (Section 3), so per-cycle execution confirms the channels, formats, and release-calendar slot for the product, verifies the embargo/equal-access arrangements, and confirms the target user groups. Significant changes (a new channel, a policy change) trigger a return to the design process rather than ad-hoc adaptation.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Confirm channels, formats, and release-calendar slot for the product | Confirmed release plan | GSBPM 7.1 |
| Verify embargo and equal-access arrangements | Access arrangements confirmed | SAF 4.1.5 |
| Confirm target user groups and communication plan | Confirmed audience & comms | GSBPM 7.4 |
| Flag plan changes for design review | Plan-change exception (if any) | GAMSO QM |

::: {.callout-tip title="**NSI Example — Labour Market Release:**"}
For the Q3-2026 labour-market release the team confirms the release date and slot, the press embargo for accredited media, and the channels (press release, API, dashboard), with no change to the strategy this cycle.
:::

### Prepare Data for Dissemination

**Value created:** *Products made disclosure-safe and formatted for each channel.*

This sub-process prepares the product for release, aligned with GSBPM 6.4 (Apply disclosure control) and 7.2. The final disclosure control is applied — suppression, rounding, or perturbation for tables and dashboards beyond the upstream protection, and de-identification for any released microdata — and the release is checked against the disclosure-risk criteria; **nothing proceeds if the criteria are not met**. The product is then formatted for each channel (publication, API/dataset, dashboard) and the accompanying documentation, metadata, and methodology notes are assembled per the documentation standard.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Apply final disclosure control to tables/dashboards | Disclosure-controlled outputs | GSBPM 6.4 |
| De-identify any released microdata to the designed standard | De-identified microdata | SAF-P11 |
| Check the release against disclosure-risk criteria (gate) | Disclosure clearance | SAF-P11 |
| Format for each channel and assemble documentation/metadata | Channel-ready products + docs | GSBPM 7.2 |

::: {.callout-important}
**Release gate:** No product is published until it passes the disclosure-risk criteria. If a release fails the gate, it is returned for additional protection — confidentiality is non-negotiable at the boundary to State #5.
:::

### Publish and Provide Access Services

**Value created:** *Statistics released to users through trusted, secure channels — equally and on time.*

This sub-process executes the release, aligned with GSBPM 7.3 (Manage release). The product and its metadata are published via the confirmed channels — portal/publication, API/open data, dashboards — and made available through secure research environments where microdata access is mediated. Release timing is managed per the calendar with embargo and equal-access enforced (no privileged early access outside policy), and the release is promoted per the communication plan (with VS-10). A persistent, identified released version is recorded with lineage to the approved product, and a "Statistics Released" event is published.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Publish products and metadata via confirmed channels (portal, API, dashboards) | Published release | GSBPM 7.3 |
| Provide mediated access via secure research environment where applicable | Research-access provision | SAF-P10 |
| Manage release timing, embargo, and equal access | Managed release | SAF 4.1.5 |
| Promote the release per the communication plan (with VS-10) | Promotion executed | GSBPM 7.4 |

```{mermaid}
%%| label: fig-6
%%| fig-cap: "Release Architecture. The approved product is disclosure-controlled and formatted, must pass the disclosure-risk gate, and is then released through publication, API, dashboard, and secure research channels to users (State #6)."
%%| fig-width: 6
flowchart LR
    subgraph product["Approved product (State #4)"]
        SP["Approved product\n(+ metadata, accuracy)"]
    end

    subgraph prepare["Prepare & Gate"]
        SDC["Final disclosure\ncontrol"]
        FMT["Format per channel\n+ documentation"]
        GATE{"Disclosure-risk\ncriteria met?"}
    end

    subgraph release["Release (State #5)"]
        PUB["Portal / Publication"]
        API["API / Open data"]
        DASH["Dashboards"]
        SRE["Secure research\nenvironment"]
    end

    USERS["Users & Society\n(State #6)"]

    SP --> SDC --> FMT --> GATE
    GATE -->|"yes"| PUB & API & DASH & SRE
    GATE -->|"no"| RET["Return for\nmore protection"]
    PUB & API & DASH & SRE --> USERS

    style product fill:#ecfdf5,stroke:#059669
    style prepare fill:#f0fdf4,stroke:#059669
    style release fill:#eff6ff,stroke:#2563eb
    style USERS fill:#0f766e,color:#fff,stroke:#0f766e
```


::: {.callout-tip title='**NSI Example — Multi-Channel Release:**'}
At 09:00 on the release date the Q3-2026 labour-market figures go live simultaneously on the website, the API, and the dashboard; accredited media that received the embargoed copy may publish at the same moment. Equal access is enforced — no figure is available before the release time.
:::


### Support and Engage Users

**Value created:** *Users helped to find, understand, and correctly use the statistics.*

This sub-process supports users, aligned with GSBPM 7.5 (Manage user support). Documentation, metadata, and user guides are made available with the release; the helpdesk answers queries; and training or guidance is provided for correct interpretation and use. Engagement activities (with VS-10) gather questions and needs, and any errata or clarifications are issued per the correction policy. The aim is responsible use — helping users avoid misinterpretation of estimates and their uncertainty.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Provide documentation, metadata, and user guides with the release | Published documentation | SAF-P09 |
| Operate the helpdesk and respond to user queries | Query responses | GSBPM 7.5 |
| Provide training/guidance for correct interpretation | User guidance | GSBPM 7.5 |
| Issue errata/clarifications per the correction policy | Corrections (if any) | SAF 4.1.5 |

::: {.callout-tip title="**NSI Example — Research Microdata:**"}
Researchers accessing de-identified business microdata via the secure research environment receive the data dictionary, methodology notes, and an onboarding session; the helpdesk handles output-checking requests so that researchers' exported results also meet disclosure rules.
:::

### Monitor Usage and Feedback

**Value created:** *Insight into how statistics are used and valued, feeding continuous improvement.*

The final execution sub-process closes the loop with users, aligned with GSBPM 7.4 and Phase 8 (Evaluate). Usage is tracked across channels (downloads, API calls, dashboard views, publication reads), user satisfaction and feedback are collected, and the insights are analyzed to understand reach, value, and unmet needs. These insights are routed back to the design process (Section 3), to VS-10 Customer and Stakeholder Engagement, and across the value chain — for example, signalling demand for a new breakdown that would originate in earlier streams.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Track usage across channels (downloads, API calls, views) | Usage Statistics | GSBPM 7.4 |
| Collect user satisfaction and feedback | Feedback Log | GSBPM 8 |
| Analyze reach, value, and unmet needs | Usage Insight Report | GSBPM 8 |
| Route insights to design, VS-10, and the wider chain | Improvement & engagement inputs | SAF 4.1.4 |

```{mermaid}
%%| label: fig-7
%%| fig-cap: "Released Data Artefact Structure. Reading guide: each box is a type of record with its fields; a connecting line means the records are linked. Each released version is linked to its disclosure-control record, the channels it was released via, its documentation, and its usage — all traceable to the approved product it came from."
%%| fig-width: 6
erDiagram
    RELEASED_DATA_ARTEFACT {
        string release_id PK "Unique persistent URI/UUID"
        string release_version "Immutable release identifier"
        string product_source_id "Approved product (State #4) ID"
        date reference_period "Reference period"
        datetime release_timestamp "When released"
    }
    DISCLOSURE_RECORD {
        string final_sdc_method "Suppression/rounding/perturbation applied"
        string deidentification "Microdata de-identification standard"
        boolean risk_criteria_met "Passed disclosure-risk gate"
        string approver "Release sign-off authority"
    }
    CHANNEL_RECORD {
        string channel "Portal / API / dashboard / research env"
        string format "Format (e.g., SDMX, CSV, HTML)"
        string accessibility "Accessibility standard met"
        boolean equal_access "Equal-access/embargo enforced"
    }
    DOCUMENTATION_RECORD {
        string methodology_notes "Methodology documentation"
        string metadata_ref "Reference & structural metadata"
        string user_guide "User guidance"
        string corrections "Errata issued (if any)"
    }
    USAGE_RECORD {
        int downloads "Downloads / API calls"
        int dashboard_views "Dashboard views"
        float satisfaction "User-satisfaction measure"
        string feedback_ref "Collected feedback"
    }

    RELEASED_DATA_ARTEFACT ||--|| DISCLOSURE_RECORD : "protected by"
    RELEASED_DATA_ARTEFACT ||--|{ CHANNEL_RECORD : "released via"
    RELEASED_DATA_ARTEFACT ||--|| DOCUMENTATION_RECORD : "documented by"
    RELEASED_DATA_ARTEFACT ||--|| USAGE_RECORD : "monitored by"
```

## Management Processes — "provides quality reports"

*Framework alignment: GSBPM overarching Quality/Metadata Management — see [Framework Mappings](#vs-06-framework-mappings).*

The management phase runs **alongside and after** execution. It monitors the dissemination domain's performance, assesses the accessibility and impact of releases, ensures every release is compliant and equitable, and feeds improvement recommendations back into the design phase and to VS-10 — closing the governance cycle.

### Monitor Process Performance

Operational performance of the dissemination domain must be tracked systematically across release cycles. The process owner and quality manager collect and aggregate key performance indicators, monitor adherence to the release calendar, and track paradata — which channels were used, when each release went live, how embargoes were handled, and how many support queries arose. This information feeds process performance dashboards that give the process owner a real-time view of domain health, aligned with the GAMSO Quality Management capability.

**Key Performance Indicators (KPIs):**

| KPI | Description | Measurement |
|---|---|---|
| On-time release rate | Releases published exactly on the calendar slot | Per release, per cycle |
| Disclosure-gate pass rate | Releases passing the disclosure-risk gate on first run | Per release, per cycle |
| Channel availability | Uptime/availability of API and access services | Per channel |
| Usage / reach | Downloads, API calls, dashboard views per release | Per release, per channel |
| User satisfaction | Satisfaction measure from feedback | Per cycle |
| Support response time | Time to resolve user queries | Per cycle |

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Collect and aggregate KPIs per release cycle | Process Performance Dashboard | GAMSO QM |
| Monitor adherence to the release calendar | Release-Calendar Adherence Report | GAMSO QM |
| Track paradata: channels, timing, embargo handling, queries | Paradata Records | GAMSO QM |
| Generate process performance dashboards | Dashboard for Process Owner | GAMSO QM |

### Assess Dissemination Quality

Beyond process performance, the quality of dissemination itself must be evaluated against the criteria established in design. Each release and the service overall are assessed across multiple quality dimensions: accessibility (formats, languages, machine-readability, web-accessibility compliance), timeliness and punctuality (against the release calendar), reach and relevance (usage vs. expectations, coverage of user groups), and clarity (do users interpret correctly, judged from queries and feedback). Results are compared against the designed criteria from Section 3. Quality indicators are produced per release and per cycle, and trends are tracked. This aligns with the CSDA Data Quality capability and SAF Capability 2.1.3.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Assess accessibility compliance of releases | Accessibility Report (per cycle) | SAF 2.1.3 |
| Assess timeliness and punctuality vs. the release calendar | Punctuality Report | CSDA Data Quality |
| Assess reach, relevance, and clarity from usage and feedback | Reach & Clarity Report | SAF 2.1.3 |
| Identify quality trends across releases and cycles | Quality Trend Analysis | SAF 2.1.3 |

### Manage Release and Channel Lifecycle

The dissemination products, channels, and the releases they produce must remain current, complete, and well-governed. This sub-process governs the lifecycle of channels, formats, and documentation standards — versioning them, managing transitions (e.g., an API version upgrade), and retiring obsolete channels. It verifies metadata completeness — that every release carries full documentation, disclosure record, and lineage as an SAF-P09 compliance check — and governs the release-version store: retention, immutability, corrections handling, and reconciliation that catalog entries match what is published. Metadata lineage from approved product to released data is tracked.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Govern channel, format, and documentation lifecycle and versions | Channel Version Register | SAF-P09 |
| Verify metadata completeness (documentation, disclosure record, lineage) | Metadata Quality Report | SAF-P09 |
| Govern the release-version store: retention, immutability, corrections | Release Store Audit | CSDA Traceability |
| Track metadata lineage from approved product to released data | Metadata Lineage Audit | CSDA Traceability |

### Audit and Compliance Reporting

This sub-process produces the evidence that the dissemination domain operates within legal, regulatory, and organizational requirements. Disclosure-compliance reports confirm that every release passed the disclosure-risk gate and that released microdata meets the de-identification standard per SAF-P11. Equal-access compliance reports confirm that release timing and embargo policy were respected (no privileged early access). Accessibility-compliance reports confirm formats met the accessibility standard, and security-compliance reports verify access controls and secure-research-environment integrity. These reports — produced with VS-07.0 Governance and Compliance — satisfy the SAF Capability 4.1.5 (Accountability) obligation.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Produce disclosure-compliance reports: every release passed the gate | Disclosure Compliance Summary | SAF-P11 |
| Report on equal-access compliance (timing, embargo) | Equal-Access Compliance Report | SAF 4.1.5 |
| Report on accessibility compliance | Accessibility Compliance Report | SAF 4.1.5 |
| Report on security compliance: access controls, research-environment integrity | Compliance Report (per cycle) | SAF-P10 |

### Continuous Improvement

The final management sub-process closes the governance loop by analyzing performance, usage, and feedback data to identify and drive improvements. Trends across release cycles are examined: is punctuality holding, is reach growing, is satisfaction improving, are support queries falling? Improvement opportunities are identified — adding or improving channels and formats, enhancing documentation that users find unclear, streamlining the release process, improving accessibility, and signalling demand for new statistics or breakdowns. These recommendations are fed back to the design processes (Section 3), to VS-10 Customer and Stakeholder Engagement, and — where the need originates earlier — across the value chain, prioritized and tracked through subsequent cycles. This is the SAF Capability 4.1.4 (Improve management) in action, and it connects to the GAMSO concept of transferring mature capabilities from innovation into production.

| Activity | Key Outputs | Framework Ref |
|---|---|---|
| Analyze usage, satisfaction, and quality trends across cycles | Improvement Recommendations Report | SAF 4.1.4 |
| Identify improvement opportunities: channels, documentation, accessibility, release process | Updated Design Inputs | SAF 4.1.4 |
| Feed recommendations back to design, VS-10, and the wider chain | Design & engagement feedback (closing the loop) | SAF 4.1.4 |
| Prioritize improvements based on impact and feasibility | Improvement Tracking Log | GAMSO Capability Mgmt |
| Track implementation of accepted improvements | Improvement Tracking Log | GAMSO Capability Mgmt |

```{mermaid}
%%| label: fig-8
%%| fig-cap: "Management Feedback Loop. Execution releases and usage data flow through monitoring, quality assessment, release/channel management, and audit processes. Continuous improvement feeds recommendations back to Design and to VS-10, closing the governance cycle."
%%| fig-width: 6
flowchart TD
    E["Execution\n(Section 5)<br/><em>releases + usage data</em>"]

    M1["6.1 Monitor<br/>Process Performance<br/><em>punctuality, reach</em>"]
    M2["6.2 Assess<br/>Dissemination Quality<br/><em>accessibility, clarity</em>"]
    M3["6.3 Manage Release<br/>& Channel Lifecycle<br/><em>channels, versions</em>"]
    M4["6.4 Audit &<br/>Compliance Reporting<br/><em>disclosure, equal access</em>"]
    M5["6.5 Continuous<br/>Improvement<br/><em>recommendations</em>"]

    D["Design<br/>(Section 3)<br/><em>updated strategy & channels</em>"]
    V10["VS-10.0\nEngagement"]

    E --> M1
    E --> M2
    M1 --> M2
    M2 --> M3
    M3 --> M4
    M4 --> M5
    M5 -->|"feedback loop"| D
    M5 -->|"user insight"| V10

    M1 -->|"dashboards"| PO["Process Owner"]
    M2 -->|"quality reports"| QM["Quality Manager"]
    M4 -->|"compliance reports"| VS07["VS-07.0\nGovernance"]

    style E fill:#ecfdf5,stroke:#059669
    style D fill:#f5f3ff,stroke:#7c3aed
    style M5 fill:#fef3c7,stroke:#d97706
```

## Business Services and Interfaces

The VS-06.0 business domain exposes the following services:

| Service | Direction | Consumers | Mapped Processes |
|---|---|---|---|
| **Dissemination Preparation Service** | Internal (VS-05.0 → NSI) | Approved-product consumers, release teams | 5.2 Prepare Data for Dissemination |
| **Publication and Open-Data Service** | NSI → External | Data users, the public, businesses | 5.3 Publish and Provide Access Services |
| **API and Dashboard Service** | NSI → External | Researchers, developers, analysts | 5.3 Publish and Provide Access Services |
| **Secure Research Access Service** | NSI → External (mediated) | Accredited researchers | 5.3 Publish and Provide Access Services |
| **User Support Service** | NSI → External | All data users | 5.4 Support and Engage Users |
| **Usage and Feedback Service** | Internal ↔ External | Process owners, VS-10, the wider chain | 5.5 Monitor Usage and Feedback |
| **Design and Strategy Service** | Internal | Dissemination managers, channel designers | 3.1–3.5 All design processes |

**Interface specifications:**

- **Publication and Open-Data Service** interface: web publication + bulk open-data download with machine-readable metadata; equal-access release timing enforced
- **API and Dashboard Service** interface: SDMX-compliant API (query released series/datasets + metadata) and interactive dashboards fed from the released datasets
- **Secure Research Access Service** interface: mediated access to de-identified microdata in a controlled environment with output checking

### Boundary Interface Specifications

The domain is loosely coupled (SAF-P07) to its neighbor upstream and to external users. Specifying each boundary explicitly — the handover artefact, the metadata it must carry, the event that triggers it, and where responsibility transfers — makes the loose-coupling contract concrete and testable. As the final primary value stream, VS-06 has **no downstream primary value stream**: its handover is to external users (State #5 → State #6), and its feedback path runs to VS-10.

| Boundary | Handover Artefact | Required Metadata | Trigger Event | Responsibility Transfer |
|---|---|---|---|---|
| **VS-05.0 → VS-06.0** (intake) | Approved Statistical Product (State #4) | Component lineage, composition method, propagated accuracy, coherence results, approval record, confidentiality status, product-version identifier, BIV classification | "Statistical Product Registered" event | VS-05.0 retains custody of the product version; VS-06.0 assumes responsibility for preparation, release, and service delivery on event receipt |
| **VS-06.0 → Users/Society** (release) | Released Data (State #5): published statistics + de-identified microdata + access services | Final disclosure-control record, documentation/methodology notes, reference & structural metadata, channel/format, release timestamp, release-version identifier, lineage to approved product | "Statistics Released" event | NSI publishes/serves; external users consume the data as **State #6 (Consumed)**, outside NSI control. Usage and feedback flow back to VS-06.5 and VS-10. |

Each interface exchanges a registered, immutable steady-state artefact plus its metadata — never internal working data — so neither side needs knowledge of the other's internal processing.

## Business Objects and Data Flow

```{mermaid}
%%| label: fig-9
%%| fig-cap: "Business Object Lifecycle across all four process types. Design objects govern implementation, which produces the pipeline that releases execution objects; the approved product becomes released data and then consumed data, assessed by management objects that feed back to design."
%%| fig-width: 6
flowchart TB
    design["🔷 Design Artefacts<br/><small>Access Strategy · Release SDC Rules<br/>Service & Documentation Specs · Governance Policy</small>"]
    implement["🔧 Implementation Assets<br/><small>Publication & Access Channels · SDC & Release Tooling<br/>Documentation, Support & Monitoring</small>"]
    execute["⚡ Execution Objects"]
    manage["📊 Management Reports"]

    design -->|"govern building"| implement
    implement -->|"produces pipeline<br/>that processes"| execute
    execute -->|"assessed by"| manage
    manage -->|"feeds back to"| design

    subgraph execute_detail [" "]
        direction LR
        SP["Approved Product<br/>(State #4)"]:::bo -->|"released as"| RD["Released Data<br/>(State #5)"]:::bo -->|"consumed as"| CD["Consumed Data<br/>(State #6)"]:::ext
    end

    execute --> execute_detail
    RD -->|generates| logs["Disclosure Record · Documentation · Usage Data"]

    classDef bo fill:#fbbf24,stroke:#b45309,color:#000
    classDef ext fill:#0f766e,stroke:#0f766e,color:#fff
    style design fill:#f5f3ff,stroke:#7c3aed
    style implement fill:#dbeafe,stroke:#2563eb
    style execute fill:#fef9c3,stroke:#b45309
    style manage fill:#dcfce7,stroke:#16a34a
    style execute_detail fill:none,stroke:none
    style logs fill:#fff,stroke:#888,stroke-dasharray: 5 5
```


## Business Events

```{mermaid}
%%| label: fig-10
%%| fig-cap: "Event-Driven Choreography between the upstream domain (VS-05.0), NSI teams, and users, showing events across the Design → Implement → Execute → Manage cycle. The management phase closes the loop by feeding improvements back to design and to VS-10."
%%| fig-width: 6

sequenceDiagram
    participant US as Upstream (VS-05.0)
    participant NSI as NSI Teams
    participant USR as Users
    participant PM as Process Mgmt

    rect rgb(245, 243, 255)
    Note over NSI: Design Phase
    NSI->>NSI: Define access strategy, release & disclosure<br/>policy, channels & support model
    NSI-->>NSI: Design Artefacts Published
    end

    rect rgb(239, 246, 255)
    Note over NSI: Implementation Phase
    NSI->>NSI: Build publication/API channels, SDC &<br/>release tooling, support & monitoring
    NSI-->>NSI: Pipeline Production-Ready
    end

    rect rgb(236, 253, 245)
    Note over NSI,USR: Execution Phase (per release)
    US-->>NSI: Statistical Product Registered event
    NSI->>NSI: Confirm plan; apply final disclosure control

    alt Disclosure gate passed
        NSI->>USR: Publish via channels (managed timing, equal access)
        NSI-->>NSI: Statistics Released event
        USR-->>NSI: Usage & feedback
    else Disclosure gate failed
        NSI->>NSI: Return for additional protection
    end

    NSI->>USR: Provide documentation & support
    end

    rect rgb(254, 243, 199)
    Note over PM: Management Phase
    PM->>PM: Monitor usage & punctuality, assess accessibility,<br/>produce compliance reports
    PM-->>NSI: Improvement Recommendations (to design & VS-10)
    end
```

<a id="vs-06-framework-mappings"></a>

## Framework Mappings

This reference table maps each process group of this document to the international frameworks (GSBPM, GAMSO, CSDA) and the SAF capability model. It is intended for architects and auditors; the narrative sections above do not depend on it.

| Process group | GSBPM | GAMSO | CSDA | SAF Capabilities |
|---|---|---|---|---|
| **Design** | Phase 1 (Specify Needs), Phase 2 (Design: 2.1–2.5) | Production (design activities), Capability Management | Data Governance, Metadata Management, Dissemination | 1.1.2 Design statistics product, 2.1.2 Metadata management, 3.3.1 Privacy management |
| **Implementation** | Phase 3 (Build: 3.1–3.7) | Capability Management | Dissemination (setup), Data Governance (configuration) | 1.1.3 Build statistics product, 3.2.1 Application development, 3.2.2 Functional management |
| **Execution** | Phase 6 (6.4 Apply disclosure control) + Phase 7 (7.2 Produce dissemination products, 7.3 Manage release, 7.4 Promote, 7.5 Manage user support) + Phase 8 (Evaluate) for usage monitoring | Production (execution), Corporate Support (communication) | Dissemination (execution) | 2.1.2 Metadata management, 3.3.1 Privacy management |
| **Management** | Phase 8 (Evaluate) + Overarching processes (Quality Management, Metadata Management) | Corporate Support (Quality Management, Communication), Capability Management (improvement) | Data Quality, Data Governance, Traceability | 2.1.3 Statistical quality management, 4.1.4 Improve management, 4.1.5 Accountability |

## Applying This to Your NSI

### Maturity Assessment Checklist

Use this checklist to assess your NSI's maturity across all four process types — not just execution.

**Design Maturity**

- [ ] Do we have a documented dissemination and access strategy mapped to user groups and channels?
- [ ] Do we have a final disclosure-control and de-identification policy with disclosure-risk criteria?
- [ ] Do we have channel, format, accessibility, and documentation standards defined?
- [ ] Do we have a user-support, promotion, and usage/feedback model?
- [ ] Do we have a release-governance policy with equal-access controls and a release calendar?

**Implementation Maturity**

- [ ] Are our publication, API, dashboard, and research-access services built from design specifications (on VS-09 platforms)?
- [ ] Is final disclosure-control tooling implemented with an enforced disclosure-risk gate?
- [ ] Is release timing/embargo and equal-access enforcement implemented?
- [ ] Are documentation, support, and usage-monitoring services implemented?
- [ ] Do we have a formal testing process (technical, accessibility, security/disclosure, release rehearsal)?

**Execution Maturity**

- [ ] Do we confirm channels, formats, and timing for each release?
- [ ] Do we apply final disclosure control and pass a disclosure-risk gate before publishing?
- [ ] Do we release through the confirmed channels with managed timing and equal access?
- [ ] Do we accompany every release with documentation and user support?
- [ ] Do we monitor usage and collect feedback each cycle?

**Management Maturity**

- [ ] Do we track KPIs (punctuality, disclosure-gate pass rate, usage, satisfaction) across cycles?
- [ ] Do we assess accessibility, reach, and clarity?
- [ ] Do we govern channel/release lifecycles and the release-version store?
- [ ] Do we produce disclosure, equal-access, accessibility, and security compliance reports (with VS-07)?
- [ ] Do we have a formal improvement process that feeds back into design and VS-10?

### End-to-End Scenarios

Each scenario walks through **all four process types**, demonstrating how the governance pattern works in practice.

#### Scenario A: Labour Market Quarterly Release

**Design Phase:** The dissemination strategy targets policymakers (press release), researchers (API + series download), and the public (dashboard), with a pre-announced release calendar and a media embargo policy. Final disclosure-control rules for small NUTS-2 cells, accessibility standards, and the documentation standard are designed.

**Implementation Phase:** Engineers configure the publication page, the SDMX API, and the dashboard on the VS-09 platform, the SDC tooling for small-cell suppression, and embargo/equal-access release tooling. Accessibility, disclosure, and release-rehearsal tests pass.

**Execution Phase:** A Statistical Product Registered event arrives for the Q3-2026 labour-market product. The team confirms the plan, applies final SDC (suppressing two small NUTS-2 cells), and clears the disclosure-risk gate. At 09:00 the figures publish simultaneously on the website, API, and dashboard; embargoed media publish at the same moment. Documentation and methodology notes accompany the release; the helpdesk handles queries. Usage and feedback are collected. A Statistics Released event is published.

**Management Phase:** On-time release rate 100%, disclosure-gate passed first time, API availability 99.95%, usage up 12% on the prior quarter. Improvement recommendation: add a plain-language summary after feedback showed confusion about the confidence interval. Recommendations fed back to design and VS-10.

#### Scenario B: Business Statistics — Microdata via Secure Research Environment

**Design Phase:** The strategy provides aggregate tables openly and de-identified business microdata through a secure research environment (SRE) for accredited researchers. The de-identification standard, output-checking rules, and SRE access model are designed with VS-07.

**Implementation Phase:** Engineers configure the open tables on the portal and the SRE access service with output checking on the VS-09 platform; the de-identification component and disclosure gate are configured. Security/disclosure and accessibility tests pass.

**Execution Phase:** A Statistical Product Registered event arrives for the SBS product. Aggregate tables are disclosure-controlled and published openly; the microdata is de-identified to the standard and made available in the SRE. Accredited researchers are onboarded with the data dictionary and methodology; the helpdesk handles output-checking so researchers' exported results also meet disclosure rules. Usage in the SRE is logged. A Statistics Released event is published.

**Management Phase:** Disclosure-gate pass rate 100%, no disclosure incidents, SRE onboarding time within target. Improvement recommendation: add a self-service output-checking pre-screen to reduce helpdesk load. Recommendations fed back to design and VS-10.

#### Scenario C: Consumer Price Index — Headline Release and Dashboard

**Design Phase:** The CPI dissemination strategy provides a headline press release, an API for the series, and an interactive dashboard, on a fixed pre-announced calendar with a tight embargo (price indices are market-sensitive). Accessibility and documentation standards are designed.

**Implementation Phase:** Engineers configure the release page, the API, and the dashboard, plus strict embargo/equal-access release tooling (CPI is market-sensitive). Disclosure (light, aggregated indices), accessibility, and release-rehearsal tests pass.

**Execution Phase:** A Statistical Product Registered event arrives for the monthly CPI product. The plan is confirmed, the light disclosure check passes, and at the scheduled minute the headline, API series, and dashboard go live simultaneously with strict equal access. Documentation explains the monthly movement and contributions; the helpdesk handles media queries. Usage spikes are monitored. A Statistics Released event is published.

**Management Phase:** Punctuality 100% (critical for a market-sensitive release), no embargo breaches, dashboard views at record highs on release day. Improvement recommendation: add a contributions-to-change visual to the dashboard after user feedback. Recommendations fed back to design and VS-10.

## VS-07.0 Governance and Compliance

### Purpose and Scope

VS-07.0 makes sure that every process, dataset, and product in the organization operates under clear rules, standards, and accountability. It builds trust — inside and outside the NSI — by ensuring all data activities are ethical, transparent, and compliant with legal, methodological, and quality requirements, aligned with standards such as the **European Statistics Code of Practice, GDPR, GSBPM, GAMSO, and ISO** data-quality principles. The value it creates is **integrity and accountability**.

This document covers the business layer only: the governance capabilities, how they are established and operated, and how they interact with the rest of the value chain. The specific application and technology controls that implement them are out of scope (provided with VS-09).



*A note on numbering:* each `VS-0x.y` below is both a value stream stage (*what value* is added) and a business process (*how* it is done); the numbering maps one-to-one. See the key-concepts box above.

### Position — a supporting stream that works across the whole chain

VS-07 is not a stage in the production line. It runs **horizontally** across all six primary streams, setting the rules they must follow and collecting the evidence that they do.

```{mermaid}
%%| label: fig-1
%%| fig-cap: "VS-07 governs the whole primary value chain horizontally; it is not a step within it."
%%| fig-width: 6
flowchart TD
    subgraph primary["Primary Value Streams"]
        direction LR
        VS01["VS-01"] --> VS02["VS-02"] --> VS03["VS-03"] --> VS04["VS-04"] --> VS05["VS-05"] --> VS06["VS-06"]
    end

    VS07["**VS-07.0 Governance & Compliance**"]:::hi
    VS07 -->|"sets rules & controls,<br/>collects compliance evidence"| primary

    classDef hi fill:#7c3aed,color:#fff,stroke:#6d28d9,stroke-width:2px
```

::: {.callout-important title="How a supporting value stream differs from a primary one"}
- **No steady-state data transition.** VS-07 does not take data from one steady state to the next; it does not appear in the #1→#6 chain. It oversees the streams that do.
- **It runs continuously**, not per production cycle — there is no "Data Registered" event that triggers it.
- **Its output is an enabling capability, not a data artefact:** governance frameworks, compliance mechanisms, assurance, and audit results.
- **It aligns to GAMSO** (the over-arching activity model) rather than to GSBPM production phases.
:::

### How It Interacts with the Production Chain

VS-07 interacts with every other stream in two directions: **downward** it imposes governance frameworks, policies, and controls; **upward** it receives compliance evidence, quality indicators, and audit findings. The primary streams' own audit-and-compliance reporting (their §6.4) feeds directly into VS-07.

```{mermaid}
%%| label: fig-2
%%| fig-cap: "Interaction with the chain: VS-07 sets controls and consumes evidence across the chain, and provides external assurance."
%%| fig-width: 6
flowchart LR
    VS07["VS-07<br/>Governance &<br/>Compliance"]:::hi

    subgraph chain["All value streams (VS-01…VS-10)"]
        P["Processes, datasets,<br/>products & platforms"]
    end

    VS07 -->|"frameworks, policies,<br/>roles, controls"| P
    P -->|"compliance evidence,<br/>quality indicators, audit findings"| VS07
    VS07 -->|"certification &<br/>assurance"| EXT["Regulators, the public,<br/>international peers"]

    classDef hi fill:#7c3aed,color:#fff,stroke:#6d28d9
    style EXT fill:#0f766e,color:#fff,stroke:#0f766e
```

### Framework Alignment (GAMSO)

Where the primary streams map to **GSBPM** production phases, VS-07 maps to the **GAMSO** over-arching activities and the **Governance** capability domain of the SAF:

| GAMSO area | Relevance to VS-07 |
|---|---|
| **Strategy and Leadership** | Set governance strategy, charters, and accountability; manage organizational and ethical frameworks |
| **Corporate Support** | Manage the legal framework, quality management, and information security governance |
| **Capability Management** | Govern the lifecycle of standards, methods, and data assets |
| **SAF capability domain: Governance (4.x)** | Strategy & governance, policy & planning, improvement management, accountability |

### Principles Emphasised

VS-07 is the stream that **enforces the data principles across the whole chain** and embodies several of the broader architecture principles:

| Principle | Statement | How VS-07 applies / enforces it |
|---|---|---|
| **SAF-P09** | No data without metadata and classification | Governs metadata and classification obligations and audits them across every stream |
| **SAF-P10** | Security By Design | Sets and assures the information-security and access-control framework |
| **SAF-P11** | Privacy By Design | Sets the privacy, confidentiality, and disclosure-control policy and verifies compliance |
| **SAF-P03** | Active Life Cycle management | Governs the lifecycle of policies, standards, classifications, and data assets |
| **SAF-P04** | Maximize the benefits for the organization | Aligns controls to organizational value and accountability, avoiding governance for its own sake |
| **SAF-P07** | Implement loosely coupled processes and systems | Defines the steady-state interface and event conventions the streams are governed by |

## Roles and Actors



| Role | Description |
|---|---|
| **Chief Data / Governance Officer** | Accountable for the governance framework and organizational data policy |
| **Compliance Officer** | Ensures legal and regulatory compliance (Code of Practice, GDPR, statistics law) |
| **Data Owner / Steward / Custodian** | The data-governance roles VS-07 defines and assigns across domains |
| **Quality Manager** | Defines quality indicators and monitors quality and compliance status |
| **Internal / External Auditor** | Conducts audits and certifications of adherence to the frameworks |
| **Legal Counsel** | Interprets regulation and frames compliance procedures |
| **Process Owners (VS-01…VS-10)** | Accountable, in their own streams, for operating within VS-07's controls and supplying evidence |

## The Value-Stream Flow

VS-07's six business processes form a continuous governance loop — **plan → build → operate → improve** — that never stops running.

```{mermaid}
%%| label: fig-3
%%| fig-cap: "The six business processes as a continuous governance loop."
%%| fig-width: 6
flowchart LR
    A["07.1 Define<br/>Frameworks & Policies"] --> B["07.2 Establish Legal &<br/>Regulatory Compliance"]
    B --> C["07.3 Implement Data &<br/>Metadata Governance"]
    C --> D["07.4 Monitor Quality &<br/>Compliance Indicators"]
    D --> E["07.5 Audit, Certify<br/>& Report"]
    E --> F["07.6 Update & Improve<br/>Governance"]
    F -.->|"continuous loop"| A

    style A fill:#f5f3ff,stroke:#7c3aed
    style B fill:#f5f3ff,stroke:#7c3aed
    style C fill:#eff6ff,stroke:#2563eb
    style D fill:#ecfdf5,stroke:#059669
    style E fill:#ecfdf5,stroke:#059669
    style F fill:#fef3c7,stroke:#d97706
```

::: {.callout-note title="Model note"}
The strategy model labels two steps `VS-07.5`. They are distinct activities; this document treats them as **VS-07.5 Audit, Certify, and Report Compliance** and **VS-07.6 Update and Improve Governance Mechanisms**.
:::

**Plan — establish the rules.** The loop begins by **defining governance frameworks and policies** (07.1): the overarching charters and principles covering data, metadata, ethics, confidentiality, and statistical quality — the rule-book the whole organization works under. In parallel it **establishes legal and regulatory compliance mechanisms** (07.2): identifying the applicable regulations (GDPR, official-statistics legislation, data-sharing agreements) and defining the procedures that keep every process within the law.

**Build — embed the controls.** The frameworks are made operational by **implementing data and metadata governance** (07.3): assigning the data-governance roles (owner, steward, custodian) and the processes for metadata creation, maintenance, and lineage tracking, so governance is wired into how the streams actually work rather than living only on paper.

**Operate — assure continuously.** With controls in place, VS-07 **monitors quality and compliance indicators** (07.4) — measuring process and output quality (accuracy, timeliness, comparability) and tracking compliance status on formal scorecards and dashboards — and periodically **audits, certifies, and reports compliance** (07.5): conducting internal and external audits, performing quality reviews, and documenting adherence, which produces the assurance that statistics can be trusted.

**Improve — close the loop.** Finally it **updates and improves the governance mechanisms** (07.6): incorporating feedback, regulatory changes, and lessons learned back into the policies and control frameworks — so governance evolves with the organization rather than ossifying.

| Business process | What it produces |
|---|---|
| VS-07.1 Define Governance Frameworks and Policies | Governance charters and policies (data, metadata, ethics, confidentiality, quality) |
| VS-07.2 Establish Legal and Regulatory Compliance Mechanisms | Compliance procedures mapped to applicable regulation |
| VS-07.3 Implement Data and Metadata Governance | Assigned governance roles + metadata/lineage processes |
| VS-07.4 Monitor Quality and Compliance Indicators | Quality & compliance dashboards/scorecards |
| VS-07.5 Audit, Certify, and Report Compliance | Audit reports, certifications, assurance statements |
| VS-07.6 Update and Improve Governance Mechanisms | Revised policies and controls reflecting change |

## Capability Governance

VS-07 is itself a capability that must be **designed** (its frameworks and operating model), **built** (roles, tooling, dashboards — with VS-09), **operated** (continuous monitoring and periodic audit), and **improved** (07.6). Unlike a primary stream it runs **continuously and organization-wide**, not as a per-cycle production run, and it produces assurance rather than statistical data.

### Key Performance Indicators

VS-07 monitors itself with the same discipline it imposes on the chain:

| KPI | Description | Measurement |
|---|---|---|
| Policy coverage | Share of streams and data domains operating under current, approved policies | Per policy domain, annually |
| Audit findings closed on time | Percentage of audit findings remediated within their agreed deadline | Per audit cycle |
| Compliance incidents | Number of confidentiality, security, or legal incidents | Per quarter (target: zero) |
| Certification status | Certifications and peer-review assessments held and current (e.g. Code of Practice) | Annually |
| Metadata-governance compliance | Share of registered datasets meeting the SAF-P09 obligations | Per cycle, from the streams' compliance evidence (their §6.4) |
| Regulatory response time | Time from detection of a regulatory change to an updated policy being issued | Per change |

## Interactions, Services and Events

VS-07 offers governance and assurance as a service to every other stream.

| Counterpart | VS-07 provides | VS-07 receives | Interaction / event |
|---|---|---|---|
| **All primary streams (VS-01…06)** | Frameworks, policies, data-governance roles, controls | Compliance evidence, quality indicators, audit findings (their §6.4) | "Compliance review", "Audit", "Policy update issued" |
| **VS-08 Innovation** | Compliance criteria a new method must meet | Requests to assess/approve new methods before production | "Method compliance assessment" |
| **VS-09 Infrastructure** | Security & continuity policy to enforce | Security posture and incident evidence | "Security/continuity review" |
| **VS-10 Engagement** | Transparency & accountability commitments | Stakeholder trust signals and complaints | "Transparency report" |
| **External (regulators, public, peers)** | Certification, assurance, transparency reports | Regulatory requirements and changes | "Certification", "Regulatory change" |

## Business Objects / Artefacts

VS-07 manages enabling artefacts, not data states: the **governance framework & policy set**, the **regulatory compliance register**, the **data-governance role assignments and metadata/lineage rules**, the **quality & compliance dashboards**, and the **audit/certification reports**. These are referenced by every stream. Each artefact has a designated owner and is version-managed across its lifecycle (SAF-P03): changes are tracked, prior versions remain identifiable, and obsolete policies and controls are formally retired.

## Applying This to Your NSI

### Maturity Assessment Checklist

- [ ] Do we have documented governance frameworks and policies covering data, metadata, ethics, confidentiality, and quality?
- [ ] Have we mapped applicable regulation (GDPR, statistics law) to concrete compliance procedures?
- [ ] Are data-governance roles (owner, steward, custodian) assigned and metadata/lineage processes in place?
- [ ] Do we monitor quality and compliance on dashboards, and audit/certify periodically?
- [ ] Is there a closed loop that feeds audit findings and regulatory change back into the frameworks?

### Scenarios

**Scenario A — A new regulation lands.** A change to data-protection law is detected (07.2/07.6). VS-07 assesses the impact, updates the privacy and confidentiality policy, issues a "Policy update" to all streams, and verifies adoption at the next audit — the chain stays compliant without each stream interpreting the law independently.

**Scenario B — Pre-production method approval.** VS-08 proposes a new machine-learning coding method. VS-07 assesses it against the compliance criteria (privacy, transparency, quality) before VS-08's 08.5 transfer to production, certifies it, and records the decision — so only sound, compliant methods reach the production streams.

**Scenario C — Preparing a Code of Practice peer review.** Ahead of the periodic European Statistics Code of Practice peer review, VS-07 assembles the evidence base from its dashboards and the streams' compliance reporting (07.4/07.5): policy register, audit trail summaries, quality indicators, and incident records. Gaps surfaced by the self-assessment — say, an outdated revision policy — are remediated through 07.6 before the review. The peer-review outcome and its recommendations enter the governance backlog, and the resulting certification is published as external assurance.


## VS-08.0 Innovation and Methodological Development

### Purpose and Scope

VS-08.0 makes sure the statistical organization does not stand still. Its purpose is to discover, test, and introduce new ways of working — new data sources, methods, tools, and technologies — and to move the organization from "we have always done it this way" to "we can do this better, faster, and smarter." It connects research, methodology, IT, and business users, and it keeps innovation **controlled**, so that only methods that are sound, documented, and compliant end up in production. The value it creates is **continuous improvement** — keeping the SAF future-proof for new data (IoT, administrative, data spaces) and new techniques (ML, small-area estimation).



*A note on numbering:* each `VS-0x.y` below is both a value stream stage (*what value* is added) and a business process (*how* it is done); the numbering maps one-to-one. See the key-concepts box above.

### Position — a supporting stream that works across the whole chain

VS-08 is not a stage in the production line. It runs alongside it as a pipeline that **feeds improvements into** every primary stream and draws its agenda from their needs.

```{mermaid}
%%| label: fig-1
%%| fig-cap: "VS-08 draws needs from the chain and delivers validated methods back into it."
%%| fig-width: 6
flowchart TD
    subgraph primary["Primary Value Streams"]
        direction LR
        VS01["VS-01"] --> VS02["VS-02"] --> VS03["VS-03"] --> VS04["VS-04"] --> VS05["VS-05"] --> VS06["VS-06"]
    end

    VS08["**VS-08.0 Innovation &<br/>Methodological Development**"]:::hi
    primary -->|"improvement needs"| VS08
    VS08 -->|"validated methods & tools<br/>transferred to production"| primary

    classDef hi fill:#7c3aed,color:#fff,stroke:#6d28d9,stroke-width:2px
```

::: {.callout-important title="How a supporting value stream differs from a primary one"}
- **No steady-state data transition.** VS-08 does not move data from one state to the next; it improves the *methods and tools* the production streams use.
- **It runs continuously**, as a research-and-development pipeline, not per production cycle.
- **Its output is an enabling capability, not a data artefact:** validated methods, documented tools, reference implementations, and trained staff.
- **It aligns to GAMSO Capability Management**, not to GSBPM production phases.
:::

### How It Interacts with the Production Chain

VS-08 has a distinctive two-way relationship with the chain. The improvement recommendations every primary stream produces (their §6.5 continuous-improvement loops), together with user needs surfaced by VS-10, form VS-08's **innovation backlog**. After research and evaluation, the famous **transfer gate (08.5)** moves a validated method or tool **into** the relevant production stream — gated by VS-07 compliance approval and enabled by VS-09 platforms.

```{mermaid}
%%| label: fig-2
%%| fig-cap: "Interaction with the chain: needs in, validated methods out (through a governed transfer gate)."
%%| fig-width: 6
flowchart LR
    SRC["Improvement needs<br/>(VS-01…06 §6.5)<br/>+ user needs (VS-10)<br/>+ external tech scan"] --> VS08["VS-08<br/>Innovation"]:::hi
    VS08 -->|"08.5 transfer<br/>(validated method/tool)"| PROD["Target production<br/>stream (e.g. VS-03/04)"]
    VS07["VS-07 Governance"] -.->|"compliance approval"| VS08
    VS09["VS-09 Infrastructure"] -.->|"sandbox & production platforms"| VS08

    classDef hi fill:#7c3aed,color:#fff,stroke:#6d28d9
```

### Framework Alignment (GAMSO)

Where the primary streams map to **GSBPM** production phases, VS-08 maps to **GAMSO Capability Management** and the SAF's research/capability foundations:

| GAMSO area | Relevance to VS-08 |
|---|---|
| **Capability Management** | Manage research & innovation, develop methodology, manage change, build staff capability |
| **Strategy and Leadership** | Set the innovation agenda aligned to organizational strategy |
| **SAF capabilities** | Statistical design & build (methodology), research; supports all primary capabilities |

### Principles Emphasised

| Principle | Statement | How VS-08 applies it |
|---|---|---|
| **SAF-P01** | Actively participate in open source to maintain collective control over statistical processes | Innovate on and contribute to shared, open methods and tools rather than vendor black boxes |
| **SAF-P05** | IT and technology is everyone's business | Connect research, methodology, IT, and business users; build broad capability to adopt new methods |
| **SAF-P03** | Active Life Cycle management | Manage methods and tools across their lifecycle, from PoC to production to retirement |
| **SAF-P04** | Maximize the benefits for the organization | Prioritize innovations by organization-wide value and scalability, not novelty |
| **SAF-P07** | Implement loosely coupled processes and systems | Transfer methods that fit the steady-state interfaces, so production streams stay decoupled |

## Roles and Actors



| Role | Description |
|---|---|
| **Head of Methodology / Innovation** | Owns the innovation agenda and the methodological standards |
| **Researcher / Data Scientist** | Conducts research and proofs-of-concept |
| **Methodologist** | Evaluates soundness and feasibility; formalizes validated methods |
| **Tool / Platform Engineer** | Builds reference implementations and prepares them for production (with VS-09) |
| **Subject-Matter Expert (from production streams)** | Brings the real problem and validates fitness for purpose |
| **Compliance Officer (VS-07)** | Approves a method against compliance criteria before transfer |
| **Trainer / Knowledge Manager** | Disseminates results and builds staff competency |

## The Value-Stream Flow

VS-08's six business processes form a continuous innovation pipeline — **identify → research → evaluate → develop → integrate → share**.

```{mermaid}
%%| label: fig-3
%%| fig-cap: "The six business processes as a continuous innovation pipeline."
%%| fig-width: 6
flowchart LR
    A["08.1 Identify<br/>Needs & Opportunities"] --> B["08.2 Research<br/>& Proof-of-Concept"]
    B --> C["08.3 Evaluate<br/>Soundness & Feasibility"]
    C --> D["08.4 Develop &<br/>Document Methods/Tools"]
    D --> E["08.5 Integrate into<br/>Production"]
    E --> F["08.6 Promote<br/>Knowledge Sharing"]
    F -.->|"feeds the next agenda"| A

    style A fill:#f5f3ff,stroke:#7c3aed
    style B fill:#f5f3ff,stroke:#7c3aed
    style C fill:#eff6ff,stroke:#2563eb
    style D fill:#eff6ff,stroke:#2563eb
    style E fill:#ecfdf5,stroke:#059669
    style F fill:#fef3c7,stroke:#d97706
```

**Plan — find what is worth doing.** The pipeline begins by **identifying innovation needs and opportunities** (08.1): scanning technological, methodological, and policy developments (AI, ML, new data sources, cloud) and the chain's own improvement backlog for things worth pursuing. Candidates then enter **research and proofs-of-concept** (08.2): controlled experiments and pilots that test a new method or technology in limited scope before any commitment.

**Build — make it sound and real.** Promising results are put through **evaluation of methodological soundness and feasibility** (08.3): assessing accuracy, scalability, and alignment with quality and ethical frameworks — the gate that stops attractive-but-unsound ideas. What passes is **developed and documented** (08.4) into standardized procedures, algorithms, or reference implementations, so it is reproducible and ready to hand over rather than living in a researcher's notebook.

**Operate — put it to work.** The defining step is **integrating innovation into production environments** (08.5): transitioning a validated method or tool from pilot to production in the relevant primary stream, ensuring interoperability and — crucially — passing VS-07 governance approval and running on VS-09 platforms. This is the transfer gate where innovation becomes part of business as usual.

**Improve — spread it.** Finally VS-08 **promotes knowledge sharing and capability building** (08.6): disseminating results, best practices, and guidelines, and growing staff competency so the organization can actually adopt and sustain the new way of working — which in turn surfaces the next round of needs.

| Business process | What it produces |
|---|---|
| VS-08.1 Identify Innovation Needs and Opportunities | Prioritized innovation backlog |
| VS-08.2 Conduct Research and Proof-of-Concepts | Experiment/pilot results |
| VS-08.3 Evaluate Methodological Soundness and Feasibility | Soundness & feasibility assessment |
| VS-08.4 Develop / Document New Methodologies or Tools | Standardized method + reference implementation + documentation |
| VS-08.5 Integrate Innovation into Production Environments | Method/tool live in a production stream (governed transfer) |
| VS-08.6 Promote Knowledge Sharing and Capability Building | Disseminated guidance + trained staff |

## Capability Governance

VS-08 is itself a capability that is **designed** (innovation strategy, evaluation criteria), **built** (research/sandbox environments — with VS-09), **operated** (the pipeline runs continuously), and **improved** (08.6 and retrospectives). Unlike a primary stream it produces **methods and capability**, not statistical data, and its cadence is project/pipeline-based, not per production cycle. The GAMSO notion of transferring mature capabilities from innovation into production is exactly step 08.5.

### Key Performance Indicators

| KPI | Description | Measurement |
|---|---|---|
| Idea-to-production lead time | Median time from a backlog item (08.1) to a completed transfer (08.5) | Per transferred innovation |
| Transfer rate and durability | Methods/tools transferred to production per year, and the share still in use after 12 months | Annually |
| Gate effectiveness | Share of PoCs stopped at the 08.3 gate with a documented rationale (a healthy gate stops some) | Per evaluation |
| Backlog responsiveness | Share of prioritized backlog items reaching a PoC within the agreed time | Per planning period |
| Capability building | Staff trained on new methods, and adoption rate in the target streams | Per year, per transfer |

## Interactions, Services and Events

| Counterpart | VS-08 provides | VS-08 receives | Interaction / event |
|---|---|---|---|
| **All primary streams (VS-01…06)** | Validated methods/tools transferred to production | Improvement recommendations (their §6.5); fitness-for-purpose validation | "Innovation need raised", "Method transferred to production" |
| **VS-10 Engagement** | New service/product possibilities | User needs that imply new methods | "User-driven innovation need" |
| **VS-07 Governance** | Methods for pre-production approval | Compliance criteria & approval | "Method compliance assessment" |
| **VS-09 Infrastructure** | Requirements for sandbox/production platforms | Research environments and production runtime | "Platform request", "Production onboarding" |

## Business Objects / Artefacts

VS-08 manages enabling artefacts: the **innovation backlog**, **research findings and PoC results**, **soundness/feasibility assessments**, **validated methods, algorithms, and reference implementations**, and **knowledge assets** (guidelines, training). These are version-managed across their lifecycle (SAF-P03) and, once transferred, become part of a production stream's design metadata. Each artefact has a designated owner; changes are tracked, prior versions remain identifiable, and superseded methods are formally retired.

## Applying This to Your NSI

### Maturity Assessment Checklist

- [ ] Do we maintain a prioritized innovation backlog drawn from both technology scanning and the production streams' improvement needs?
- [ ] Do we test new methods in controlled PoCs before committing?
- [ ] Do we evaluate soundness, scalability, and ethics before development?
- [ ] Is there a governed transfer gate (with VS-07 approval) for moving methods into production?
- [ ] Do we disseminate results and build staff capability so innovations are sustained?

### Scenarios

**Scenario A — ML-assisted coding.** A production stream (VS-03) repeatedly flags free-text occupation coding as costly. VS-08 picks this up (08.1), pilots an ML coder (08.2), evaluates accuracy and bias (08.3), builds a documented reference implementation (08.4), and — after VS-07 approval and on a VS-09 platform — transfers it into VS-03 (08.5), then trains the coding team (08.6).

**Scenario B — New data source (web-scraped prices).** VS-10 reports demand for more timely price statistics. VS-08 researches web-scraping and multilateral index methods, evaluates feasibility and quality against the official CPI, documents the method, and transfers it into VS-01/VS-04, sharing the methodology across the price-statistics team.

**Scenario C — The gate says no.** A vendor demo convinces a statistical domain that a generative-AI assistant could draft analytical commentary (VS-05). VS-08 takes it through the pipeline: the PoC (08.2) shows impressive fluency, but the evaluation (08.3) finds unexplainable variation between runs and no way to meet the methodological-transparency requirement, and VS-07's compliance pre-assessment concurs. The idea is stopped at the gate, the rationale is documented and shared (08.6), and a narrower, compliant alternative — template-based drafting with human sign-off — is added to the backlog. A healthy 08.3 gate is one that sometimes says no.

## VS-09.0 Infrastructure and Platform Enablement

### Purpose and Scope

VS-09.0 provides the technical and digital foundation that supports every part of the statistical organization. Where the other streams focus on data, methods, or governance, this one ensures all of those activities can actually **run** — safely, efficiently, and at scale. It delivers the IT environments, data platforms, tools, and integration services that make statistical production possible from collection to dissemination, keeping systems secure, resilient, and compliant while remaining flexible enough to adopt new technologies. The value it creates is **reliable enablement** — turning infrastructure from a background function into an active enabler of the statistical mission.

This document is the **business-layer** view of that enablement (the capability of providing platforms and services). The detailed application and technology architecture is the subject of the SAF's application and technology layers.



*A note on numbering:* each `VS-0x.y` below is both a value stream stage (*what value* is added) and a business process (*how* it is done); the numbering maps one-to-one. See the key-concepts box above.

### Position — a supporting stream that works across the whole chain

VS-09 is not a stage in the production line. It is the **foundation underneath** all of it: every primary and supporting stream runs on the platforms it provides.

```{mermaid}
%%| label: fig-1
%%| fig-cap: "VS-09 is the technical foundation every other stream runs on."
%%| fig-width: 6
flowchart TD
    subgraph primary["Primary Value Streams"]
        direction LR
        VS01["VS-01"] --> VS02["VS-02"] --> VS03["VS-03"] --> VS04["VS-04"] --> VS05["VS-05"] --> VS06["VS-06"]
    end
    other["Supporting streams<br/>VS-07 · VS-08 · VS-10"]

    VS09["**VS-09.0 Infrastructure &<br/>Platform Enablement**"]:::hi
    VS09 -->|"platforms, environments,<br/>integration & continuity"| primary
    VS09 -->|"runtime & tooling"| other

    classDef hi fill:#7c3aed,color:#fff,stroke:#6d28d9,stroke-width:2px
```

::: {.callout-important title="How a supporting value stream differs from a primary one"}
- **No steady-state data transition.** VS-09 does not move data along the chain; it provides the environments in which the chain runs.
- **It runs continuously** as an always-on service, not per production cycle.
- **Its output is an enabling capability, not a data artefact:** platforms, environments, integration services, and assured availability.
- **It aligns to GAMSO Capability Management and Corporate Support**, not to GSBPM production phases.
:::

### How It Interacts with the Production Chain

VS-09 receives requirements (from business capabilities, data volumes, and the other streams — notably VS-08 for new technology and VS-06 for dissemination platforms) and provides the platforms, integration services, and operational assurance the whole organization depends on. Its security and continuity posture is governed by VS-07.

```{mermaid}
%%| label: fig-2
%%| fig-cap: "Interaction with the chain: requirements in; platforms, integration, and assured availability out."
%%| fig-width: 6
flowchart LR
    REQ["Requirements<br/>(business capabilities,<br/>data volumes, VS-08 tech,<br/>VS-06 channels)"] --> VS09["VS-09<br/>Infrastructure &<br/>Platform Enablement"]:::hi
    VS09 -->|"environments, platforms,<br/>integration, availability"| ALL["All value streams<br/>(VS-01…VS-10)"]
    VS07["VS-07 Governance"] -.->|"security & continuity policy"| VS09
    ALL -.->|"incidents, capacity demand"| VS09

    classDef hi fill:#7c3aed,color:#fff,stroke:#6d28d9
```

### Framework Alignment (GAMSO)

Where the primary streams map to **GSBPM** production phases, VS-09 maps to **GAMSO** capability and support activities and the SAF **supporting-business** capability domain (IT):

| GAMSO area | Relevance to VS-09 |
|---|---|
| **Capability Management** | Manage IT capability; introduce and modernize technology |
| **Corporate Support** | Manage IT services and operations, security, and business continuity |
| **SAF capability domain: Supporting business (3.x)** | Computerization & automation (application development, functional management); security & privacy (technical) |

### Principles Emphasised

| Principle | Statement | How VS-09 applies it |
|---|---|---|
| **SAF-P10** | Security By Design | Builds security and access control into every platform and environment from the start |
| **SAF-P06** | Business Continuity | Guarantees availability, resilience, and disaster recovery for the whole chain |
| **SAF-P02** | Active support | Runs platforms as actively-supported, monitored services, not one-off builds |
| **SAF-P05** | IT and technology is everyone's business | Provides self-service, well-documented platforms so technology serves all teams |
| **SAF-P01** | Actively participate in open source to maintain collective control over statistical processes | Favours open, shared platform components to retain collective control |

## Roles and Actors



| Role | Description |
|---|---|
| **Chief Technology / Infrastructure Officer** | Accountable for the technical foundation and its strategy |
| **Platform / Cloud Architect** | Designs the platform and infrastructure architecture |
| **DevOps / Platform Engineer** | Provisions, configures, and operates environments |
| **Integration Engineer** | Builds APIs, workflow engines, and orchestration |
| **Security & Continuity Officer** | Implements security controls, monitoring, and disaster recovery (with VS-07) |
| **Service Desk / Operations** | Runs incident management and keeps services available |
| **Consuming teams (VS-01…VS-10)** | Define requirements and run their processes on the platforms |

## The Value-Stream Flow

VS-09's six business processes form a continuous enablement lifecycle — **define → design → provision → integrate → assure → evolve**.

```{mermaid}
%%| label: fig-3
%%| fig-cap: "The six business processes as a continuous enablement lifecycle."
%%| fig-width: 6
flowchart LR
    A["09.1 Define Digital &<br/>Technical Requirements"] --> B["09.2 Design Platform &<br/>Infrastructure Architecture"]
    B --> C["09.3 Provision &<br/>Configure Platforms"]
    C --> D["09.4 Enable Integration<br/>& Orchestration"]
    D --> E["09.5 Ensure Performance,<br/>Security & Continuity"]
    E --> F["09.6 Evolve &<br/>Modernize"]
    F -.->|"continuous lifecycle"| A

    style A fill:#f5f3ff,stroke:#7c3aed
    style B fill:#f5f3ff,stroke:#7c3aed
    style C fill:#eff6ff,stroke:#2563eb
    style D fill:#eff6ff,stroke:#2563eb
    style E fill:#ecfdf5,stroke:#059669
    style F fill:#fef3c7,stroke:#d97706
```

**Plan — understand what is needed.** The lifecycle begins by **defining digital and technical requirements** (09.1): identifying the infrastructure needs arising from business capabilities, data volumes, and analytical complexity across the streams. These feed the **design of the platform and infrastructure architecture** (09.2): blueprints for data storage, processing, integration, and secure access (data fabric, data market, compute platforms).

::: {.callout-note title="On the Medallion architecture"}
A platform team may use Bronze, Silver, and Gold to organize storage, staging, and table optimization inside the platform. That is an engineering pattern, not a governance model: it describes how data has been refined, not what the data means, what methodological state it is in, or what another statistical process may rely on. The steady states remain the governance model; Medallion, if used at all, sits underneath it as a storage convention.
:::

**Build — stand it up.** The architecture is realized by **provisioning and configuring platforms** (09.3): deploying environments (on-premise, hybrid, or cloud) with the necessary governance, monitoring, and security controls, and by **enabling integration and orchestration services** (09.4): the APIs, workflow engines, and automation that connect the business services and processes — including the steady-state event interfaces the primary streams rely on.

**Operate — keep it running and safe.** Day to day, VS-09 **ensures performance, security, and continuity** (09.5): monitoring platform performance, implementing data protection, managing incidents, and guaranteeing availability and disaster recovery — the assurance that the whole chain can run reliably.

**Improve — modernize.** Finally it **evolves and modernizes the technical ecosystem** (09.6): introducing new technologies (often transferred from VS-08), retiring obsolete components, and keeping the foundation flexible for new data sources and operating models.

| Business process | What it produces |
|---|---|
| VS-09.1 Define Digital and Technical Requirements | Infrastructure requirements derived from business needs |
| VS-09.2 Design Platform and Infrastructure Architecture | Architecture blueprints (storage, processing, integration, access) |
| VS-09.3 Provision and Configure Platforms | Deployed, controlled environments |
| VS-09.4 Enable Integration and Orchestration Services | APIs, workflow/automation, event interfaces |
| VS-09.5 Ensure Performance, Security, and Continuity | Monitoring, security, availability, disaster recovery |
| VS-09.6 Evolve and Modernize the Technical Ecosystem | Modernization roadmap and adopted technologies |

## Capability Governance

VS-09 is itself a capability that is **designed** (architecture and operating model), **built** (provisioning and integration), **operated** (continuous monitoring, security, and incident management), and **improved** (09.6). Unlike a primary stream it produces **platforms and assured availability**, not statistical data, and runs as an **always-on service** rather than a per-cycle production run. Its security and continuity are governed by VS-07.

### Key Performance Indicators

| KPI | Description | Measurement |
|---|---|---|
| Platform availability | Measured availability against the agreed service level, per platform | Monthly |
| Incident response | Mean time to restore service after an incident, per severity class | Per incident, trended quarterly |
| Event-interface reliability | Delivery rate of the steady-state handover events the chain depends on | Per interface, monthly |
| Capacity headroom | Share of platforms operating within their planned capacity envelope | Monthly, ahead of known peaks |
| Security posture | Open critical vulnerabilities and patch latency (assessed with VS-07) | Continuous, reported quarterly |
| Modernization progress | Components retired or replaced according to the roadmap | Annually |

## Interactions, Services and Events

| Counterpart | VS-09 provides | VS-09 receives | Interaction / event |
|---|---|---|---|
| **All streams (VS-01…VS-10)** | Environments, platforms, integration, availability | Requirements, capacity demand, incidents | "Platform/service request", "Incident", "Capacity change" |
| **VS-06 Dissemination** | Portals, APIs, dashboards, secure research environments | Channel/scaling requirements | "Dissemination platform request" |
| **VS-08 Innovation** | Sandbox and production runtime for new tech | New-technology adoption requests | "Technology onboarding" |
| **VS-07 Governance** | Security posture and continuity evidence | Security & continuity policy | "Security/continuity review" |

## Business Objects / Artefacts

VS-09 manages enabling artefacts: **technical requirements**, **architecture blueprints**, **provisioned environments and platforms**, **integration/orchestration services and event interfaces**, **monitoring/security/continuity controls**, and the **modernization roadmap**. These underpin every stream and are managed across their lifecycle (SAF-P03), with security and continuity (SAF-P10/P06) built in. Each artefact has a designated owner; changes are tracked, prior versions remain identifiable, and obsolete components are formally retired.

## Applying This to Your NSI

### Maturity Assessment Checklist

- [ ] Do we derive infrastructure requirements from business capabilities and data volumes (not ad-hoc)?
- [ ] Do we have architecture blueprints for storage, processing, integration, and secure access?
- [ ] Are environments provisioned with governance, monitoring, and security controls built in?
- [ ] Do we provide integration/orchestration and the event interfaces the streams rely on?
- [ ] Do we monitor performance, manage incidents, and guarantee availability and disaster recovery?
- [ ] Is there a modernization path that adopts new technology (often from VS-08) and retires the obsolete?

### Scenarios

**Scenario A — Onboarding a secure research environment.** VS-06 needs to release de-identified microdata to accredited researchers. VS-09 captures the requirement (09.1), designs the SRE architecture (09.2), provisions it with access controls and output checking (09.3/09.4), and assures its security and availability (09.5) under VS-07's policy — so VS-06 can deliver controlled microdata access reliably.

**Scenario B — Adopting a cloud processing platform.** VS-08 validates a scalable processing technology. VS-09 designs and provisions the platform (09.2/09.3), enables integration with the existing pipelines (09.4), assures performance and continuity (09.5), and folds it into the modernization roadmap (09.6), so the production streams gain capacity without disruption.

**Scenario C — Scaling for the census peak.** The census (VS-01) will multiply ingestion and processing volumes for three months. VS-09 derives the peak requirements with the census team (09.1), updates the capacity plan and architecture (09.2), provisions elastic compute and storage ahead of the field period (09.3), and load-tests the ingestion event interfaces end to end (09.4). During the peak it monitors throughput and availability against the agreed service levels (09.5); afterwards the surge capacity is released and the lessons feed the modernization roadmap (09.6). The chain experiences the census as business as usual.

## VS-10.0 Customer and Stakeholder Engagement

### Purpose and Scope

VS-10.0 ensures the statistical organization remains connected, relevant, and responsive to the needs of those it serves. It builds and maintains mutual understanding and trust between the NSI and its users, data providers, partners, and policy stakeholders. Because official statistics exist to create **public value**, the organization must understand what stakeholders need, communicate transparently, and keep products, services, and policies aligned with real-world demand. It is **not a one-way process** — it is a continuous dialogue that turns stakeholder insight into better products, improved services, and stronger relationships. The value it creates is **relevance and public value**.



*A note on numbering:* each `VS-0x.y` below is both a value stream stage (*what value* is added) and a business process (*how* it is done); the numbering maps one-to-one. See the key-concepts box above.

### Position — a supporting stream that works across the whole chain

VS-10 is not a stage in the production line. It sits at the **edges** of the chain — facing both the data providers who feed VS-01 and the users who consume VS-06 — and channels what it learns inward to shape the whole chain.

```{mermaid}
%%| label: fig-1
%%| fig-cap: "VS-10 engages providers and users two-way and channels their needs into the chain."
%%| fig-width: 6
flowchart TD
    PROV["Data providers"] --> VS01["VS-01"]
    subgraph primary["Primary Value Streams"]
        direction LR
        VS01 --> VS02["VS-02"] --> VS03["VS-03"] --> VS04["VS-04"] --> VS05["VS-05"] --> VS06["VS-06"]
    end
    VS06 --> USERS["Users & Society"]

    VS10["**VS-10.0 Customer &<br/>Stakeholder Engagement**"]:::hi
    VS10 <-->|"needs & relationships"| PROV
    VS10 <-->|"needs, feedback,<br/>satisfaction"| USERS
    VS10 -->|"needs routed into<br/>design & innovation"| primary

    classDef hi fill:#7c3aed,color:#fff,stroke:#6d28d9,stroke-width:2px
    style PROV fill:#0f766e,color:#fff,stroke:#0f766e
    style USERS fill:#0f766e,color:#fff,stroke:#0f766e
```

::: {.callout-important title="How a supporting value stream differs from a primary one"}
- **No steady-state data transition.** VS-10 does not move data along the chain; it moves **understanding** — needs in, communication and services out.
- **It runs continuously** as an ongoing dialogue, not per production cycle.
- **Its output is an enabling capability, not a data artefact:** understood needs, a managed service portfolio, relationships, and impact insight.
- **It aligns to GAMSO Strategy & Leadership and Corporate Support**, not to GSBPM production phases.
:::

### How It Interacts with the Production Chain

VS-10 is the chain's two-way interface with the outside world. It is tightly coupled with **VS-01** (the data providers it engages) and **VS-06** (the users whose feedback it gathers, receiving VS-06.5's usage and satisfaction data). It translates what it hears into requirements that flow into design across the primary streams and into the **VS-08** innovation backlog.

```{mermaid}
%%| label: fig-2
%%| fig-cap: "Interaction with the chain: needs and feedback in; communication, services, and requirements out."
%%| fig-width: 6
flowchart LR
    EXT["Users, providers,<br/>partners, policymakers"] <-->|"dialogue"| VS10["VS-10<br/>Engagement"]:::hi
    VS06["VS-06 Dissemination"] -->|"usage & feedback (§6.5)"| VS10
    VS10 -->|"user needs & service requirements"| DES["Design across VS-01…06"]
    VS10 -->|"user-driven innovation needs"| VS08["VS-08 Innovation"]

    classDef hi fill:#7c3aed,color:#fff,stroke:#6d28d9
    style EXT fill:#0f766e,color:#fff,stroke:#0f766e
```

### Framework Alignment (GAMSO)

Where the primary streams map to **GSBPM** production phases, VS-10 maps to **GAMSO** leadership and support activities:

| GAMSO area | Relevance to VS-10 |
|---|---|
| **Strategy and Leadership** | Manage stakeholder and customer relationships; align the portfolio to strategy |
| **Corporate Support** | Manage communications, marketing, user support, and service management |
| **SAF capabilities** | Needs inventory (supports statistical design & build); customer/stakeholder management |

### Principles Emphasised

| Principle | Statement | How VS-10 applies it |
|---|---|---|
| **SAF-P04** | Maximize the benefits for the organization | Keeps the whole chain aligned to real stakeholder value and public benefit |
| **SAF-P08** | Data is shared property | Promotes broad, equitable access and reuse of statistics and services |
| **SAF-P02** | Active support | Runs user support and service management as actively-managed services |
| **SAF-P11** | Privacy By Design | Engages data providers and users with transparency about how their data is used and protected |

## Roles and Actors

::: {.callout-note title="Indicative, not prescriptive"}
The roles below are indicative, not a mandated organizational structure. The SAF deliberately leaves organization design to each NSI — assign these responsibilities to fit your own size, culture, and operating model.
:::


| Role | Description |
|---|---|
| **Head of Communication / Engagement** | Owns the stakeholder strategy and the external relationship |
| **User Researcher** | Collects and analyzes user needs and satisfaction |
| **Service / Product Portfolio Manager** | Defines and manages the catalog of services and data products |
| **Account / Relationship Manager** | Manages relationships with key providers, partners, and policy users |
| **Service Desk / User Support** | Operates day-to-day user support |
| **Communications / Outreach Officer** | Runs outreach, workshops, and knowledge-sharing events |
| **Impact Analyst** | Measures use, societal impact, and satisfaction |

## The Value-Stream Flow

VS-10's six business processes form a continuous engagement cycle — **understand → offer → deliver → measure** — that feeds back on itself.

```{mermaid}
%%| label: fig-3
%%| fig-cap: "The six business processes as a continuous engagement cycle."
%%| fig-width: 6
flowchart LR
    A["10.1 Identify &<br/>Segment Stakeholders"] --> B["10.2 Collect &<br/>Analyze User Needs"]
    B --> C["10.3 Define & Manage<br/>Service Portfolios"]
    C --> D["10.4 Deliver Services &<br/>Manage Relationships"]
    D --> E["10.5 Engage &<br/>Communicate"]
    E --> F["10.6 Monitor Impact<br/>& Satisfaction"]
    F -.->|"insight feeds the next cycle"| A

    style A fill:#f5f3ff,stroke:#7c3aed
    style B fill:#f5f3ff,stroke:#7c3aed
    style C fill:#eff6ff,stroke:#2563eb
    style D fill:#ecfdf5,stroke:#059669
    style E fill:#ecfdf5,stroke:#059669
    style F fill:#fef3c7,stroke:#d97706
```

**Understand — know who and what.** The cycle begins by **identifying and segmenting stakeholders** (10.1): mapping the ecosystem of users, data providers, partners, and policymakers and understanding their roles and expectations. It then **collects and analyzes user needs** (10.2): gathering feedback, running consultations, and translating stakeholder needs into concrete data or service requirements.

**Offer — shape the response.** Those needs shape the **definition and management of service portfolios** (10.3): catalogs of business services and data products that address stakeholder needs and align with strategic goals — the bridge between what users want and what the chain produces.

**Deliver — serve and communicate.** Services are put into the hands of users by **delivering services and managing relationships** (10.4): operating customer support, service desks, and account management, and monitoring satisfaction and service performance. Alongside delivery, VS-10 **engages and communicates with stakeholders** (10.5): outreach, workshops, and knowledge-sharing that promote awareness and correct understanding of statistical outputs.

**Measure — learn and feed back.** Finally it **monitors impact and satisfaction** (10.6): measuring how data and services are used, assessing societal impact, and feeding insight back into planning and innovation — closing the loop so the next cycle of needs is better understood.

| Business process | What it produces |
|---|---|
| VS-10.1 Identify and Segment Stakeholders | Stakeholder map and segments |
| VS-10.2 Collect and Analyze User Needs | Needs register / service requirements |
| VS-10.3 Define and Manage Service Portfolios | Service & product portfolio |
| VS-10.4 Deliver Services and Manage Relationships | Operating support & managed relationships |
| VS-10.5 Engage and Communicate with Stakeholders | Outreach, communication, awareness |
| VS-10.6 Monitor Impact and Satisfaction | Impact & satisfaction insight (fed back to the chain) |

## Capability Governance

VS-10 is itself a capability that is **designed** (engagement strategy, portfolio model), **built** (support and feedback channels — with VS-09), **operated** (continuous dialogue, support, communication), and **improved** (10.6 insight). Unlike a primary stream it produces **relevance, relationships, and insight**, not statistical data, and runs as a **continuous dialogue** rather than a per-cycle production run.

### Key Performance Indicators

| KPI | Description | Measurement |
|---|---|---|
| User satisfaction | Satisfaction score across user segments and services | Per survey wave, per segment |
| Needs conversion | Share of captured needs converted into requirements routed to design or innovation | Per planning period |
| Service performance | Support response and resolution times against the service standard | Monthly |
| Reach and engagement | Participation in consultations and outreach; channel reach across segments | Per campaign, annually |
| Impact evidence | Documented uses of official statistics in policy, research, and media | Annually |

## Interactions, Services and Events

| Counterpart | VS-10 provides | VS-10 receives | Interaction / event |
|---|---|---|---|
| **Users & society** | Services, support, communication, the service portfolio | Needs, feedback, satisfaction | "User need captured", "Consultation", "Service request" |
| **Data providers (via VS-01)** | Relationship management, transparency | Willingness to provide data, provider needs | "Provider engagement" |
| **VS-06 Dissemination** | Service requirements & user expectations | Usage and satisfaction data (its §6.5) | "Feedback received" |
| **VS-08 Innovation & design across VS-01…06** | User-driven needs and service requirements | New/improved products and services | "Need routed to design/innovation" |

## Business Objects / Artefacts

VS-10 manages enabling artefacts: the **stakeholder map and segments**, the **user-needs register**, the **service and product portfolio**, **relationship and support records**, and **impact and satisfaction metrics**. These carry user insight into the rest of the chain and are maintained continuously rather than versioned per production cycle. Each artefact nevertheless has a designated owner and a managed lifecycle (SAF-P03): changes are tracked and outdated entries are retired.

## Applying This to Your NSI

### Maturity Assessment Checklist

- [ ] Have we mapped and segmented our stakeholders (users, providers, partners, policymakers)?
- [ ] Do we systematically collect and analyze user needs and translate them into requirements?
- [ ] Do we manage a service/product portfolio aligned to those needs and to strategy?
- [ ] Do we operate user support and manage key relationships, monitoring satisfaction?
- [ ] Do we measure impact and feed insight back into design and innovation (VS-08)?

### Scenarios

**Scenario A — A new user need becomes a product.** Through consultation (10.2) VS-10 learns that regional policymakers need more granular labour-market data. It logs the requirement, adds a candidate product to the portfolio (10.3), routes the need to design (VS-04/VS-05) and, where new methods are required, to VS-08. Once released by VS-06, VS-10 monitors uptake and satisfaction (10.6) and refines the offering.

**Scenario B — Closing the feedback loop.** VS-06.5 reports confusion about confidence intervals in a release. VS-10 analyzes the feedback (10.2/10.6), provides targeted user guidance and a plain-language explainer (10.5), and feeds a documentation improvement back to VS-05/VS-06 design — turning a usability problem into a concrete improvement.

**Scenario C — A new audience emerges.** Monitoring shows journalists increasingly republishing statistics from third-party aggregators, sometimes incorrectly. VS-10 identifies data journalists as a distinct segment (10.1), consults them on their needs — machine-readable releases, embeddable visuals, plain-language methodology notes (10.2) — and adds a media-service offer to the portfolio (10.3). The channel requirements are routed to VS-06 and VS-09, an embargoed media briefing service is set up under VS-07's equal-access policy (10.4/10.5), and citation accuracy in the press is tracked as an impact measure (10.6).
