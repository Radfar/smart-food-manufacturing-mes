# Manufacturing Types, Automation Domains, and Vendor Landscape

**Project:** Smart Food Manufacturing MES  
**Document type:** Learning reference  
**Status:** Learning / Architecture Definition  
**Purpose:** Establish a common vocabulary for manufacturing sectors, production models, automation systems, MES/MOM, ERP, and intelligent manufacturing before detailed MES implementation.

---

## 1. The classification problem: four different dimensions

Terms such as *food and beverage*, *oil and gas*, *discrete manufacturing*, *process control*, *DCS*, *MES*, and *intelligent manufacturing* do not belong to one classification list. They describe different dimensions of an industrial enterprise.

| Dimension | What it describes | Examples |
|---|---|---|
| Industry / sector | What the organization makes, processes, supplies, or operates | Food and beverage, automotive, pharmaceuticals, oil and gas, water and wastewater |
| Production model | How material is transformed into products | Discrete, continuous, batch, hybrid |
| Automation and information-system function | What a system does in the operation | PLC, DCS, SCADA/HMI, batch control, MES/MOM, ERP, historian |
| Digitalization / operational capability | How connected data and advanced methods improve operations | IIoT, contextualization, analytics, AI/ML, digital twins, intelligent manufacturing |

**Important:** These dimensions intersect. Food and beverage is an industry sector; it can contain batch, continuous, discrete and hybrid operations. Process control is an engineering discipline and control-system function, not a production category. MES and ERP are enterprise/manufacturing information-system categories, not production types.

ISA-95 is designed to describe enterprise-control integration across discrete, continuous and logistics industries, while ISA-88 focuses on batch control models and terminology. See the references at the end.

## 2. Main production models

The common high-level classification distinguishes discrete, continuous and batch manufacturing. Real factories frequently combine them; hybrid is a useful description of such mixed environments.

### 2.1 Discrete manufacturing

Discrete manufacturing produces countable, distinguishable units or assemblies.

Examples:
- Automotive vehicles and components
- Electrical control panels
- Industrial machines
- Sheet-metal products
- Pumps, motors and compressors
- Consumer electronics

Typical characteristics:
- Part numbers, product variants and bills of materials (BOMs)
- Routings and work centers
- Work orders and operation confirmations
- Serial numbers, unit genealogy and inspection records
- Assembly, machining, welding, painting and testing

Example flow:

`Cutting → Punching → Bending → Welding → Painting → Assembly → Electrical Test`

Typical automation technologies include PLCs, CNC, robotics, motion control, machine vision, HMI/SCADA and MES.

### 2.2 Continuous process manufacturing

Continuous manufacturing transforms material through a process with continuous or sustained flow. Plants may run for long campaigns or extended periods.

Examples:
- Oil refining and gas processing
- Petrochemicals
- Pulp and paper
- Cement and steel process stages
- Continuous chemical production
- Many water-treatment processes

Typical characteristics:
- Flow rates, pressures, temperatures, levels and compositions
- Continuous material and energy balances
- Control loops and regulatory control
- Process units connected by pipes, conveyors or other transfer systems
- Production often measured by mass or volume per unit time

Example:

`Raw Water → Coagulation → Flocculation → Sedimentation → Filtration → Disinfection`

Typical automation technologies include DCS, PLCs, process instrumentation, SCADA, historians, advanced process control (APC) and safety instrumented systems (SIS).

**Water and wastewater qualification:** A water/wastewater utility is not automatically a manufacturing plant. It is an industrial utility / infrastructure operation. Its treatment processes are often continuous or semi-continuous and use many of the same process-automation concepts as process manufacturing.

### 2.3 Batch manufacturing

Batch manufacturing produces a finite quantity of material by subjecting input materials to an ordered set of processing activities over a finite period.

Examples:
- Food and beverage formulations
- Pharmaceuticals
- Paints and coatings
- Specialty chemicals
- Mixing and blending operations

Typical characteristics:
- Batch identity and batch quantity
- Recipe and formula management
- Ordered process steps and phases
- Equipment allocation and cleaning/changeover
- Batch production records, quality checks and genealogy

Example:

`Charge Ingredients → Mix → Heat → Hold → Cool → Transfer`

**ISA-88** is the key standard family to study for batch-control terminology, models and recipe structures. It separates the product/process recipe from the physical equipment model and procedural control model.

### 2.4 Hybrid manufacturing

Hybrid manufacturing combines characteristics of discrete, continuous and batch production. This is common in food, beverage, consumer packaged goods, pharmaceuticals and many industrial plants.

Our frozen-fries scenario is a useful example:
- Receiving and material handling: lot-based material operations
- Washing: often continuous flow
- Cutting: repetitive / discrete machine operation
- Blanching: continuous or batch, depending on plant design
- Frying: often continuous
- Freezing: often continuous conveyor-based processing
- Packaging: discrete packs, cases and pallets
- Traceability: lot/batch genealogy across the whole production chain

Therefore, the Smart Food Manufacturing scenario is best treated as **hybrid process manufacturing**, with lot/batch-based production management and a mixture of continuous process stages and discrete packaging operations. The exact classification of each stage depends on the actual equipment and operating method.

## 3. Industry sectors are a separate classification

The following is a practical sector map, not a formal exhaustive industrial taxonomy.

| Industry / sector | Typical production / operating patterns | Common automation focus |
|---|---|---|
| Food and beverage | Batch, continuous, hybrid, packaging | Process control, hygienic design, recipes, batch/lot traceability, quality, packaging lines |
| Pharmaceuticals / life sciences | Batch, discrete packaging, some continuous | Recipe control, electronic batch records, validation, audit trails, serialization, quality |
| Oil and gas | Continuous and discrete asset operations | DCS, PLC/RTU, SCADA, SIS, pipeline/terminal control, historians |
| Chemicals / petrochemicals | Continuous, batch, hybrid | DCS, batch control, process safety, APC, laboratory integration |
| Water and wastewater | Continuous / semi-continuous utility processes | PLC/RTU, SCADA, telemetry, process instrumentation, energy and compliance monitoring |
| Automotive | Predominantly discrete, with continuous utility/process systems | PLC, robotics, motion, CNC, machine vision, MES, traceability |
| Metals / mining / minerals | Continuous, batch and discrete stages | DCS, PLC, drives, process optimization, fleet/asset systems, MES |
| Pulp and paper | Predominantly continuous process | DCS, QCS, drives, process analytics |
| Electronics | Discrete and high-mix manufacturing | MES, traceability, machine integration, test data, robotics |
| Cement | Continuous process with discrete material handling and packing | DCS, drives, kiln control, energy optimization, quality |
| Energy / power generation | Continuous process operation, not always manufacturing | DCS, turbine/boiler control, SCADA, protection, asset management |

A sector does not dictate one specific control-system architecture. For example, a food company may use PLCs and SCADA for packaging, a DCS for utilities or process areas, and batch software for recipe-controlled production.

## 4. Process control is not a production category

**Process control** is the engineering discipline concerned with measuring, regulating and controlling process variables so that a process operates safely and consistently.

Common variables:
- Temperature
- Pressure
- Flow
- Level
- pH
- Conductivity
- Speed
- Concentration
- Humidity

Common control concepts:
- Feedback control and PID
- Regulatory and supervisory control
- Sequence control
- Interlocks and permissives
- Alarm management
- Advanced process control (APC)

A process-control system can be used in a continuous plant, a batch plant, or a process stage inside a hybrid factory.

## 5. Automation and manufacturing-system categories

These are functional categories. A real plant may combine products from multiple vendors.

| Category | Main responsibility | Typical examples |
|---|---|---|
| Field instrumentation / devices | Measure process conditions or actuate equipment | Transmitters, sensors, valves, drives |
| PLC / PAC | Execute machine and process control logic | Siemens S7, Rockwell ControlLogix, Schneider Modicon |
| DCS | Distributed process control across plant units | Siemens PCS 7 / PCS neo, Rockwell PlantPAx, Honeywell Experion PKS, Emerson DeltaV, ABB System 800xA |
| HMI / SCADA | Operator visualization, supervision, alarms, trends and supervisory commands | WinCC, FactoryTalk View, Experion HS, AVEVA System Platform |
| Batch / recipe management | Structure and coordinate batch procedures and recipe execution | SIMATIC BATCH, FactoryTalk Batch, DeltaV batch capabilities, AVEVA Batch |
| Historian / industrial data platform | Collect, store, contextualize and serve operational data | AVEVA PI System, FactoryTalk Historian, other historian/data platforms |
| MES / MOM | Manage and coordinate manufacturing operations and execution | Siemens Opcenter, Rockwell Plex MES / ProductionCentre, AVEVA MES, Emerson DeltaV MES |
| ERP | Enterprise planning and business transactions | SAP S/4HANA, Oracle Fusion Cloud ERP, Microsoft Dynamics 365, Infor |
| Analytics / decision support | Explain performance, identify losses and support decisions | SQL/Python analytics, OEE platforms, BI and industrial analytics |

These categories are not always implemented as separate servers or products. Product portfolios overlap, and product scope, licensing and integration options must be checked for each deployment.

## 6. Vendor and product landscape

The following is a learning-oriented map of recognizable product families. It is not a feature-by-feature equivalence matrix, a market-share ranking, or a recommendation to use one vendor. Product portfolios change; verify the current product edition, lifecycle status, licensing and supported interfaces before specifying a real system.

### 6.1 Rockwell Automation

| Product / family | Functional category | What to associate it with |
|---|---|---|
| ControlLogix / CompactLogix | PLC / PAC | Machine and process control |
| PlantPAx | DCS | Rockwell's process automation / DCS platform |
| FactoryTalk View | HMI / SCADA | Operator visualization and supervision |
| FactoryTalk Batch | Batch control | Batch automation and recipe execution |
| FactoryTalk Historian | Historian | Plant-floor historical data |
| FactoryTalk DataMosaix | Industrial data / DataOps | Contextualized industrial data access |
| Plex MES | MES | Cloud-native manufacturing execution; Rockwell also lists a Food & Beverage offering |
| ProductionCentre | MES | Comprehensive MES offering |
| FactoryTalk PharmaSuite | MES | Pharmaceutical manufacturing execution |

**Distinction:** PlantPAx is a DCS; FactoryTalk Batch is batch-control software; Plex MES and ProductionCentre are MES offerings. They are related parts of a portfolio, not interchangeable names.

Official product overview: https://www.rockwellautomation.com/en-us/products.details.page.html

### 6.2 Siemens

| Product / family | Functional category | What to associate it with |
|---|---|---|
| SIMATIC S7-1200 / S7-1500 | PLC | Machine and process control |
| SIMATIC PCS 7 | DCS | Established distributed process-control system |
| SIMATIC PCS neo | DCS | Web-based process-control system |
| WinCC | HMI / SCADA | Visualization and supervisory control |
| SIMATIC BATCH | Batch control | Batch automation and recipe execution |
| Opcenter Execution | MES | Manufacturing execution |
| Opcenter Execution Process | MES | Process manufacturing, including food and beverage |
| Opcenter Quality | Quality management | Manufacturing quality processes |
| Opcenter APS | Advanced planning and scheduling | Production planning and scheduling |

**Distinction:** PCS 7 / PCS neo are DCS platforms; SIMATIC BATCH handles batch-control functions; Opcenter is Siemens' manufacturing operations software portfolio. Opcenter Execution Process is particularly relevant to the food and beverage scenario.

Official references:
- https://www.siemens.com/en-us/products/process-control/simatic-pcs-7/
- https://www.siemens.com/en-us/products/process-control/simatic-pcs-neo/
- https://www.siemens.com/en-us/products/opcenter/execution/process/

### 6.3 Honeywell

| Product / family | Functional category | What to associate it with |
|---|---|---|
| Experion PKS | DCS | Unified process-control architecture |
| Experion LX | DCS | Continuous and batch process control |
| Experion HS | HMI / SCADA software | HMI and supervisory control |
| Experion Elevate | Process SCADA service | Secure, service-delivered process SCADA |
| PlantCruise by Experion | DCS | Process automation offering based on Experion technology |

**Distinction:** Experion PKS is a DCS family. Do not label it as MES. Evaluate Honeywell's digital and manufacturing software offerings separately by product and use case.

Official references:
- https://process.honeywell.com/us/en/products/process-automation/distributed-control-systems-dcs
- https://process.honeywell.com/us/en/products/process-automation/distributed-control-systems-dcs/experion-pks

### 6.4 Emerson

| Product / family | Functional category | What to associate it with |
|---|---|---|
| DeltaV | DCS / process automation | Distributed process control |
| DeltaV batch capabilities | Batch control | Recipe and batch process execution |
| DeltaV MES | MES / operations execution | Workflow, equipment management, information integration and digital batch records |

**Distinction:** DeltaV is primarily the process-control platform; DeltaV MES is a separate manufacturing-execution offering. Its published MES material has a strong life-sciences emphasis, so assess industry fit rather than assuming identical scope for every food plant.

Official reference: https://www.emerson.com/en/automation-systems/operations-business-management/deltav-mes

### 6.5 ABB

| Product / family | Functional category | What to associate it with |
|---|---|---|
| System 800xA | DCS / integrated automation | Process, electrical and other plant automation functions |
| ABB Ability Manufacturing Operations Management | MOM | Manufacturing operations management capabilities |
| ABB batch and recipe capabilities | Batch control | ISA-88-oriented batch and recipe functionality in relevant solutions |

**Distinction:** System 800xA is an automation/DCS platform, not simply an MES. ABB's manufacturing operations management offerings address higher-level manufacturing operations.

Official reference: https://new.abb.com/control-systems/industry-specific-solutions/food-beverage/products/hybrid-manufacturing-process-automation

### 6.6 AVEVA

| Product / family | Functional category | What to associate it with |
|---|---|---|
| AVEVA System Platform | HMI / SCADA and operations platform | Object-based industrial applications; can support supervisory and MES-related applications |
| AVEVA PI System | Historian / industrial data management | Collecting, aggregating and contextualizing operational data |
| AVEVA Manufacturing Execution System | MES | Production execution, material tracking, quality and operational workflows |
| AVEVA Batch | Batch management | Batch and recipe-oriented applications |

**Distinction:** AVEVA's portfolio spans several layers. System Platform can support SCADA and MES applications, but that does not make every System Platform deployment a complete MES. AVEVA MES is a distinct product offering.

Official references:
- https://www.aveva.com/en/products/system-platform/
- https://www.aveva.com/en/products/Manufacturing-execution-system/

## 7. ERP vendor examples

ERP is the enterprise business-management layer, not a process-control platform.

| Vendor | Product family | Typical enterprise scope |
|---|---|---|
| SAP | SAP S/4HANA | Finance, procurement, inventory, sales, planning and enterprise manufacturing processes |
| Oracle | Oracle Fusion Cloud ERP | Financials, procurement, project and enterprise resource management |
| Microsoft | Dynamics 365 | Finance, supply chain and business applications |
| Infor | CloudSuite Industrial / LN and industry suites | Manufacturing-oriented enterprise resource planning |

A food manufacturer may use ERP to manage customer demand, procurement, financials, inventory and planned production. MES manages the detailed execution and recording of manufacturing operations. The exact responsibility split is determined by the enterprise architecture and integration design.

## 8. ISA-88 and ISA-95: two complementary standards

| Standard | Primary focus | Main question |
|---|---|---|
| ISA-88 | Batch control: physical, procedural and recipe models | How is a batch process structured and executed? |
| ISA-95 / IEC 62264 | Enterprise-control integration and manufacturing operations management | How are business and manufacturing functions and information exchanges structured? |

ISA-88 is not a vendor product. ISA-95 is not a software platform. Both are technology-neutral standards and can be implemented using products from different vendors.

A simplified frozen-fries order:
1. ERP supplies demand and business/planning context.
2. MES manages the production order, materials, execution, quality and traceability.
3. Recipe/batch management structures the process instructions and batch execution.
4. PLC/DCS executes the control logic and regulates equipment.
5. MES records actual production, consumption, quality and batch results.
6. Relevant production and inventory confirmations are exchanged with ERP.

ISA-88 and ISA-95 can be used together; they address different but complementary concerns.

## 9. From automation to intelligent manufacturing

Intelligent manufacturing is not another production type alongside batch or discrete. It is a broader capability and transformation objective: manufacturing operations use connected, contextualized information and analytical methods to improve decisions, performance, quality, flexibility, safety and resource efficiency.

A useful progression for this project is:

1. **Automation:** Machines and processes can be controlled reliably.
2. **Connectivity:** Data can be acquired from PLCs, DCSs, SCADA, sensors and business systems.
3. **Contextualization:** Raw tags and events are associated with assets, products, orders, batches, operations, shifts and quality records.
4. **Manufacturing execution:** MES/MOM coordinates people, materials, equipment, production and quality.
5. **Visibility and analytics:** KPIs such as yield, throughput, downtime, OEE, energy and quality are calculated and explained.
6. **Optimization:** Scheduling, process settings, maintenance and resource use are improved using evidence and models.
7. **AI-assisted decision support:** ML and AI detect patterns, predict outcomes, support root-cause analysis and recommend actions.
8. **Closed-loop improvement:** Approved recommendations may be incorporated into planning or operating procedures under engineering, safety and change-control governance.

AI should not bypass validated control logic or safety interlocks. In industrial environments, autonomous actions require risk assessment, authorization, validation and appropriate safeguards.

A conceptual data path:

`Physical Process → PLC / DCS → SCADA / Historian / IIoT → Contextualization → MES / MOM → Analytics / AI → Human or governed operational decision`

This is a conceptual progression, not a rigid maturity model or a requirement that every plant deploy every technology.

## 10. Application to the Smart Food Manufacturing MES project

The project should be classified as follows:

| Dimension | Project classification |
|---|---|
| Industry context | Food and beverage / frozen potato products |
| Production model | Hybrid process manufacturing |
| Material tracking | Raw-material lots, intermediate lots/batches and finished-product lots |
| Process operations | Continuous-flow stages mixed with discrete packaging operations |
| Control layer | Simulated PLC / process-control equipment |
| Supervisory layer | Simulated SCADA/HMI |
| Manufacturing operations layer | MES/MOM prototype |
| Enterprise layer | Simulated ERP integration |
| Data layer | IIoT connectivity, contextualization and PostgreSQL storage |
| Improvement layer | Manufacturing analytics, OEE and later AI-assisted decision support |

### What the project should demonstrate

- Production orders and production runs
- Product definitions, BOMs and process specifications
- Recipes and batch/lot execution concepts
- Equipment and work-center models
- Material consumption and genealogy
- Quality inspections and deviations
- Equipment states, downtime and maintenance events
- Actual-versus-planned production
- OEE, yield, throughput, energy and quality analysis
- ERP–MES information exchange
- Industrial data acquisition and contextualization

### Learning scope boundary

We are not implementing a full commercial DCS, ERP or ISA-88 batch engine. We are learning the architecture and modeling the relevant interfaces and responsibilities. The implementation status of every feature must remain explicit: Learning, Designed, In Progress, Implemented, Tested, Demonstrated or Planned.

## 11. Recommended learning order before detailed MES implementation

1. Manufacturing sectors versus production models
2. Discrete, continuous, batch and hybrid manufacturing
3. PLC versus DCS versus SCADA/HMI
4. ISA-88 physical, process and procedural models; recipes and batch execution
5. ISA-95 hierarchy, MOM activities and ERP–MES integration
6. MES functional areas: production, quality, inventory/materials and maintenance
7. Manufacturing data models, genealogy and contextualization
8. IIoT architecture and industrial connectivity
9. OEE and manufacturing analytics
10. AI and intelligent manufacturing use cases

## 12. Glossary

| Term | Meaning |
|---|---|
| Discrete manufacturing | Production of countable units or assemblies |
| Continuous manufacturing | Production through sustained material flow |
| Batch manufacturing | Production of finite quantities through defined processing steps |
| Hybrid manufacturing | Production combining two or more production models |
| Process control | Measurement and regulation of process variables |
| PLC | Programmable Logic Controller |
| DCS | Distributed Control System |
| SCADA | Supervisory Control and Data Acquisition |
| HMI | Human-Machine Interface |
| MES | Manufacturing Execution System |
| MOM | Manufacturing Operations Management |
| ERP | Enterprise Resource Planning |
| Recipe | Structured definition of product formulation and/or process instructions, depending on the model and system |
| Batch | A finite production quantity and the associated execution context/record |
| Historian | System for storing and retrieving time-series operational data |
| IIoT | Industrial Internet of Things |
| OEE | Overall Equipment Effectiveness |
| APC | Advanced Process Control |
| SIS | Safety Instrumented System |

## 13. References

Standards and primary vendor references. Product names and portfolios can change; use vendor documentation for current scope and lifecycle.

### Standards
- ISA-95 series: https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard
- ISA-88 series: https://www.isa.org/standards-and-publications/isa-standards/isa-88-standards
- ISA-88 committee scope: https://www.isa.org/standards-and-publications/isa-standards/isa-standards-committees/isa88
- Siemens explanation of continuous, discrete and batch process types: https://docs.tia.siemens.cloud/r/en-us/v2.2/automation-framework/automation-framework-v2.2/6.-plc-software-architecture/6.2.-isa-88-design/isa-88-introduction

### Vendor portfolios
- Rockwell Automation product portfolio: https://www.rockwellautomation.com/en-us/products.details.page.html
- Siemens SIMATIC PCS 7: https://www.siemens.com/en-us/products/process-control/simatic-pcs-7/
- Siemens SIMATIC PCS neo: https://www.siemens.com/en-us/products/process-control/simatic-pcs-neo/
- Siemens Opcenter Execution Process: https://www.siemens.com/en-us/products/opcenter/execution/process/
- Honeywell DCS portfolio: https://process.honeywell.com/us/en/products/process-automation/distributed-control-systems-dcs
- Honeywell Experion PKS: https://process.honeywell.com/us/en/products/process-automation/distributed-control-systems-dcs/experion-pks
- Emerson DeltaV MES: https://www.emerson.com/en/automation-systems/operations-business-management/deltav-mes
- ABB food and beverage hybrid manufacturing automation: https://new.abb.com/control-systems/industry-specific-solutions/food-beverage/products/hybrid-manufacturing-process-automation
- AVEVA System Platform: https://www.aveva.com/en/products/system-platform/
- AVEVA Manufacturing Execution System: https://www.aveva.com/en/products/Manufacturing-execution-system/

---

**Learning note:** This document establishes terminology and a vendor map. It is not a procurement specification, a complete market survey, or a substitute for the normative ISA/IEC standards.
