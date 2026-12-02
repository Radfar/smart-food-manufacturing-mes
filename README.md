# Smart Food Manufacturing MES

A hands-on industrial digitalization project for learning and demonstrating **MES/MOM, ISA-95, IIoT, ERP integration, manufacturing data management, OEE, industrial analytics, and AI-assisted manufacturing intelligence**.

The project simulates a food manufacturing operation and progressively develops the architecture from the physical process and industrial control layer to manufacturing execution and enterprise integration.

The goal is not simply to build another SCADA application. The goal is to understand how **industrial automation, IIoT, MES/MOM, ERP, analytics, and AI work together in a modern manufacturing environment**.

---

## Project Objective

This project is being developed as a practical learning and portfolio platform for modern **Digital Manufacturing / Smart Manufacturing** engineering.

The project focuses on the transition from:

```text
Industrial Automation
        ↓
SCADA / HMI
        ↓
Industrial Data
        ↓
IIoT
        ↓
MES / MOM
        ↓
ERP Integration
        ↓
Manufacturing Analytics
        ↓
AI-assisted Manufacturing Intelligence
```

The project is particularly aligned with roles involving:

- Digital Manufacturing
- Manufacturing Systems Integration
- MES / MOM
- Industrial IoT
- Manufacturing Data Engineering
- Industrial Analytics
- Smart Manufacturing
- OT/IT Integration
- Manufacturing Digital Transformation
- Industrial AI

---

# 1. Manufacturing Scenario

The project uses a simplified **food manufacturing process** as the industrial context.

The simulated production flow is conceptually:

```text
Raw Material
     ↓
Receiving
     ↓
Washing
     ↓
Cutting
     ↓
Blanching
     ↓
Frying
     ↓
Freezing
     ↓
Packaging
     ↓
Finished Goods
```

The process is intentionally simplified.

The purpose is not to reproduce a complete commercial food-processing plant, but to provide enough manufacturing complexity to study:

- production orders
- operations
- equipment
- materials
- batches
- quality
- production quantities
- downtime
- energy
- equipment performance
- manufacturing KPIs
- genealogy
- MES/ERP information exchange
- industrial analytics
- AI use cases

---

# 2. Core Learning Areas

The project is organized around the following disciplines.

## MES / MOM

Learn and implement concepts related to:

- Manufacturing Execution Systems
- Manufacturing Operations Management
- production execution
- production orders
- work orders
- operations
- equipment
- materials
- production quantities
- quality management
- downtime
- maintenance information
- batch records
- genealogy
- production tracking

## ISA-95 / IEC 62264

Study the relationship between:

```text
Enterprise
   ↕
Manufacturing Operations
   ↕
Supervisory Control
   ↕
Basic Control
   ↕
Physical Process
```

and the information exchanged between business and manufacturing systems.

---

# 3. ERP – MES – IIoT – SCADA – PLC Relationship

A major objective of this project is understanding the responsibilities of different industrial systems.

```text
┌───────────────────────────────────────────────┐
│                     ERP                       │
│ Planning • Orders • Inventory • Purchasing    │
│ Finance • Enterprise Resources                │
└───────────────────────┬───────────────────────┘
                        │
                        │ Business / Manufacturing
                        │ Information
                        ▼
┌───────────────────────────────────────────────┐
│                  MES / MOM                    │
│ Production • Quality • Materials • Equipment  │
│ Downtime • Genealogy • Operations             │
└───────────────────────┬───────────────────────┘
                        │
                        │ Operational Context
                        ▼
┌───────────────────────────────────────────────┐
│               IIoT / Data Platform             │
│ Connectivity • Normalization • Context        │
│ Messaging • Historian • APIs                  │
└───────────────────────┬───────────────────────┘
                        │
                        ▼
┌───────────────────────────────────────────────┐
│                  SCADA / HMI                  │
│ Monitoring • Alarms • Trends • Supervision    │
└───────────────────────┬───────────────────────┘
                        │
                        ▼
┌───────────────────────────────────────────────┐
│             PLC / Industrial Control          │
│ Sequencing • Control • Interlocks             │
└───────────────────────┬───────────────────────┘
                        │
                        ▼
             Physical Manufacturing Process
```

The architecture is intended to demonstrate the **IT/OT convergence** required by modern manufacturing digitalization.

---

# 4. IIoT Architecture

The IIoT layer will provide the connection between industrial equipment and higher-level manufacturing applications.

Areas to be studied include:

- OPC UA
- MQTT
- industrial messaging
- data normalization
- asset modeling
- contextualization
- event handling
- time-series data
- industrial historians
- APIs
- edge computing
- data quality
- equipment state
- industrial cybersecurity

The project will distinguish between:

**raw industrial telemetry**

and

**contextualized manufacturing information**.

For example:

```text
Raw telemetry:

FR101_TEMPERATURE = 178.4
FR101_SPEED       = 82
FR101_CURRENT     = 31.7
```

becomes:

```text
Production Order: PO-2026-00125
Batch: B-2026-00482
Product: FRIES-10MM
Operation: Frying
Equipment: FR101

Temperature: 178.4 °C
Speed: 82 %
Motor Current: 31.7 A

Production Status: RUNNING
Quality Status: PASS
```

This transformation from **data to contextualized operational information** is a central concept of the project.

---

# 5. Manufacturing Data Model

The project will progressively develop a manufacturing information model.

Initial entities will include:

```text
Enterprise
Site
Area
Work Center
Equipment
Material
Product
Production Order
Work Order
Operation
Batch
Production Run
Quality Inspection
Downtime Event
Maintenance Event
Shift
Operator
KPI
```

Relationships between these entities will be more important than simply storing individual sensor values.

For example:

```text
Production Order
       │
       ├── Product
       │
       ├── Operations
       │      │
       │      └── Equipment
       │
       ├── Materials
       │
       ├── Production Run
       │      │
       │      ├── Quantity
       │      ├── Quality
       │      └── Downtime
       │
       └── Batch / Genealogy
```

---

# 6. Production Execution

The MES layer will eventually support a simplified production lifecycle:

```text
PLANNED
   ↓
RELEASED
   ↓
READY
   ↓
RUNNING
   ↓
COMPLETED
   ↓
CLOSED
```

A production order may contain:

```text
Production Order:
PO-000123

Product:
FRIES-10MM

Target Quantity:
20,000 kg

Operations:
10 Washing
20 Cutting
30 Blanching
40 Frying
50 Freezing
60 Packaging
```

The system will record actual production results against the planned production order.

---

# 7. Equipment States

Equipment will not be limited to simple RUN/STOP states.

The project will investigate states such as:

```text
IDLE
STARTING
RUNNING
STOPPING
FAULT
MAINTENANCE
CHANGEOVER
STARVED
BLOCKED
```

These states will be used to calculate operational performance and understand production losses.

---

# 8. Quality Management

Quality information will be connected to production and batch context.

Example:

```text
Batch:
B-00057

Frying Temperature:
Target = 178 °C
Actual = 179.2 °C

Moisture:
Target = 60–65 %
Actual = 62.4 %

Color:
PASS

Product Weight:
PASS
```

The project will eventually demonstrate the relationship between:

```text
Material
   ↓
Batch
   ↓
Production Order
   ↓
Operation
   ↓
Equipment
   ↓
Quality Result
   ↓
Finished Product
```

This provides the foundation for manufacturing genealogy and traceability.

---

# 9. Manufacturing KPIs

The project will progressively implement manufacturing performance indicators.

Initial KPIs include:

- Production quantity
- Good quantity
- Reject quantity
- Production rate
- Downtime
- Availability
- Performance
- Quality
- OEE
- Energy consumption
- Equipment utilization
- Planned vs. actual production

OEE will be studied using:

```text
OEE = Availability × Performance × Quality
```

The project will focus not only on displaying KPI values, but also on understanding the operational events that produced those values.

---

# 10. Industrial Analytics

Analytics will initially be based on conventional manufacturing data analysis.

Examples:

### Production analysis

```text
Planned production
vs.
Actual production
```

### Downtime analysis

```text
Mechanical fault
Material shortage
Changeover
Operator delay
Blocked equipment
Starved equipment
```

### Equipment analysis

```text
Runtime
Starts/stops
Fault frequency
Average downtime
Energy consumption
Performance degradation
```

### Quality analysis

```text
Good quantity
Reject quantity
Quality deviations
Batch performance
Process parameter deviations
```

The objective is to move from:

> What happened?

toward:

> Why did it happen?

and eventually:

> What is likely to happen next?

---

# 11. AI and Machine Learning

AI will be introduced only after sufficient contextualized manufacturing data exists.

Potential use cases include:

- anomaly detection
- equipment condition monitoring
- predictive maintenance
- production-performance prediction
- quality prediction
- process optimization
- root-cause assistance
- natural-language manufacturing analysis

The project will avoid treating AI as a replacement for deterministic industrial control.

The architecture will instead follow:

```text
PLC
 ↓
Industrial Data
 ↓
Contextualization
 ↓
MES / Historian
 ↓
Analytics
 ↓
ML / AI
 ↓
Decision Support
```

AI recommendations should remain explainable and traceable to operational data whenever practical.

---

# 12. ERP Integration

A simulated ERP layer will eventually be introduced.

The ERP side may provide:

```text
Production Orders
Material Requirements
Inventory Information
Product Information
Planning Information
```

The MES side will return information such as:

```text
Production Results
Actual Quantities
Material Consumption
Quality Results
Production Status
Batch Information
```

The purpose is to understand **ERP–MES information exchange**, not to reproduce a complete commercial ERP system.

---

# 13. Technology Direction

The technology stack will evolve as the project develops.

Potential technologies include:

### Application

- Node.js
- REST APIs
- Web-based interfaces

### Database

- PostgreSQL

### Industrial connectivity

- OPC UA
- MQTT
- Modbus TCP
- EtherNet/IP
- Other protocols where they provide meaningful learning value

### Data / IIoT

- MQTT broker
- industrial data models
- event processing
- historian/time-series concepts
- APIs

### Analytics

- SQL
- Python
- statistical analysis
- manufacturing KPI calculations

### Visualization

- Web-based dashboards
- Grafana where appropriate
- manufacturing analytics dashboards

### AI

- Python
- machine learning
- anomaly detection
- AI-assisted analysis

Technology choices may change as the architecture becomes clearer.

---

# 14. Development Philosophy

This is a **learning and engineering demonstration project**, not a claim to have implemented a production-grade commercial MES.

The project will distinguish clearly between:

- Learning
- Designed
- Implemented
- Tested
- Demonstrated
- Planned

Features will not be described as implemented until they actually exist in the repository.

---

# 15. Development Roadmap

## Phase 1 — MES / MOM Fundamentals

Study:

- MES
- MOM
- ISA-95
- manufacturing operations
- ERP/MES relationship
- SCADA/MES relationship
- production operations
- quality operations
- inventory operations
- maintenance operations

Deliverables:

- learning notes
- architecture diagrams
- glossary
- system requirements

---

## Phase 2 — Manufacturing Architecture

Define:

- manufacturing hierarchy
- equipment hierarchy
- production model
- material model
- production-order model
- operation model
- batch model
- quality model
- downtime model

Deliverables:

- System Architecture Document
- data model
- entity relationships
- information-flow diagrams

---

## Phase 3 — IIoT Foundation

Implement or simulate:

- equipment telemetry
- MQTT
- OPC UA
- data normalization
- asset model
- event model
- industrial data storage

Deliverables:

- IIoT architecture
- data contracts
- industrial telemetry pipeline

---

## Phase 4 — MES Foundation

Implement:

- products
- materials
- production orders
- operations
- production runs
- equipment states
- quantities
- downtime
- quality records

Deliverables:

- functional MES prototype
- manufacturing database
- production dashboard

---

## Phase 5 — ERP Integration

Implement a simulated ERP interface.

Demonstrate:

```text
ERP → Production Order → MES
MES → Production Result → ERP
```

Study:

- APIs
- information exchange
- master data
- production planning
- inventory
- material consumption

---

## Phase 6 — Manufacturing Analytics

Implement:

- OEE
- production performance
- downtime analysis
- quality analysis
- equipment utilization
- energy analysis

---

## Phase 7 — AI / ML

Investigate:

- anomaly detection
- predictive maintenance
- quality prediction
- process optimization
- AI-assisted root-cause analysis

---

## Phase 8 — Enterprise / Production Architecture

Study and document:

- cybersecurity
- identity and access control
- audit trails
- data governance
- deployment
- monitoring
- high availability
- backup and recovery
- multi-site architecture
- cloud integration
- enterprise scalability

---

# 16. Documentation Roadmap

The project documentation will progressively include:

```text
docs/
├── 01-mes-mom/
│   ├── MES-Fundamentals.md
│   ├── MOM-Fundamentals.md
│   ├── ISA-95-Overview.md
│   ├── Manufacturing-Types-and-Vendor-Landscape.md
│   └── ERP-MES-SCADA-Relationship.md
│
├── 02-architecture/
│   ├── System-Architecture.md
│   ├── IT-OT-Architecture.md
│   └── IIoT-Architecture.md
│
├── 03-data-model/
│   ├── Manufacturing-Data-Model.md
│   ├── Equipment-Model.md
│   ├── Production-Model.md
│   └── Genealogy-Model.md
│
├── 04-mes/
│   ├── Production-Management.md
│   ├── Quality-Management.md
│   ├── Inventory-Operations.md
│   └── Maintenance-Operations.md
│
├── 05-erp/
│   ├── ERP-MES-Integration.md
│   └── API-Design.md
│
├── 06-analytics/
│   ├── Manufacturing-KPIs.md
│   ├── OEE.md
│   └── Industrial-Analytics.md
│
├── 07-ai/
│   ├── AI-Architecture.md
│   ├── Anomaly-Detection.md
│   └── Predictive-Maintenance.md
│
└── 08-cybersecurity/
    └── Industrial-Cybersecurity.md
```

---

# 17. Portfolio Objective

At completion, this project should demonstrate the ability to reason across the complete manufacturing technology stack:

```text
Physical Process
       ↓
PLC / Control
       ↓
SCADA
       ↓
Industrial Connectivity
       ↓
IIoT
       ↓
Data Contextualization
       ↓
MES / MOM
       ↓
ERP Integration
       ↓
Manufacturing Analytics
       ↓
AI / Decision Support
```

The intended outcome is a portfolio project demonstrating practical understanding of **industrial automation + IT/OT integration + manufacturing systems + data + analytics + AI**.

This project complements, rather than replaces, the existing Industrial Water Management project.

---

# Current Status

**Project stage: Learning / Architecture Definition**

Currently focusing on:

1. MES fundamentals
2. MOM fundamentals
3. ISA-95
4. ERP–MES–SCADA relationships
5. Manufacturing operations
6. Manufacturing data models
7. IIoT architecture

Implementation will begin after the fundamental architecture and requirements have been established.
