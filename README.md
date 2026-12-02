# smart-food-manufacturing
Smart Food Manufacturing / Potato Processing MES &amp; IIoT Testbed
MES/MOM is about managing manufacturing operations and the information associated with those operations.
Think about a factory producing frozen French fries.
The factory needs to know:
	• What should we produce?
	• Which production order are we executing?
	• What product/recipe should be used?
	• Which materials were consumed?
	• Which equipment was used?
	• What quantities were produced?
	• How much was rejected?
	• What happened during downtime?
	• Which quality measurements were recorded?
	• Which operators/shift were involved?
	• When did each operation start and finish?
	• Which batch of raw material became which finished product?
	• What information should be sent back to ERP?
The PLC does not answer these questions.
SCADA answers only some of them.
MES/MOM provides the operational-management layer.

2. ERP vs MES vs SCADA vs PLC
This distinction is fundamental for the McCain-type jobs you are targeting.
Imagine the company receives an order for:
	20,000 kg of frozen French fries.
ERP thinks:
	We need to produce 20,000 kg.
ERP handles things such as:
	• customer orders
	• purchasing
	• inventory
	• financial information
	• supply planning
	• enterprise resources
	• production planning
But ERP generally doesn't need to know:
	Pump P-101 started at 10:37:14 and stopped at 10:42:08 because the downstream conveyor was full.
That is operational information.
MES thinks:
	We are executing production order FO-2026-00125.
It tracks:
	• production order
	• product
	• operation
	• material
	• equipment
	• quantity
	• quality
	• downtime
	• production status
	• genealogy
SCADA thinks:
	What is happening right now?
For example:
Fryer Temperature     178.4 °C
Conveyor Speed         82 %
Pump P101              RUNNING
Product Flow          4,820 kg/h
Tank Level             63 %
Alarm                  NONE
PLC thinks:
	How do I control the equipment safely and deterministically?
For example:
IF temperature < setpoint
    increase heating output
IF emergency_stop
    stop equipment
IF level < minimum
    stop pump

So we have:
ERP
 │
 │ business / planning information
 ▼
MES / MOM
 │
 │ manufacturing operations information
 ▼
SCADA / IIoT
 │
 │ equipment/process information
 ▼
PLC
 │
 ▼
Physical Process
