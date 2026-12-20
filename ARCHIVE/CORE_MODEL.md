# 001_core_model.md

# YSL v0.1 Core Model

## 1. Purpose

The YSL Core Model defines the semantic foundation of Yggdrasil Systems Language.

Every domain within YSL must ultimately resolve to a common set of primitives regardless of whether the source describes:

* Electronics
* CAD
* Kinematics
* Firmware
* PDM
* ERP
* Manufacturing
* Organizational Structures
* Future Domains

The purpose of the core model is to ensure that all knowledge can be represented as a deterministic semantic graph while remaining understandable to human beings.

YSL is not built around programming language constructs.

YSL is built around meaning.

---

# 2. Core Principle

Everything in YSL resolves to graph entities.

The semantic graph is the system of truth.

Source code, exports, generated firmware, CAD files, ERP records, databases, and reports are all projections of that graph.

```text
YSL Source
    ↓
Parser
    ↓
AST
    ↓
IR
    ↓
Canonical Model
    ↓
Semantic Graph
    ↓
Projections
```

---

# 3. Core Primitives

YSL v0.1 defines nine primitives.

```text
Node
Interface
Edge
Quantity
Rule
Projection
Alias
Metadata
Provenance
```

All domains must map their concepts onto these primitives.

---

# 4. Node

A Node represents an identifiable thing.

Examples:

```text
Electronics:
    MicroController
    Resistor
    MotorDriver

CAD:
    Part
    Assembly
    Body

Firmware:
    Task
    Driver
    StateMachine

ERP:
    Employee
    Supplier
    WorkCenter

PDM:
    PartNumber
    Revision
    Document
```

A Node has identity.

A Node may own:

```text
Interfaces
Quantities
Rules
Metadata
Provenance
```

Example:

```text
MotorDriver001
```

---

# 5. Interface

An Interface is a connection point.

Interfaces define where relationships may occur.

Examples:

```text
Electronics:
    Pin
    Pad
    Terminal

CAD:
    Face
    Hole
    Datum

Firmware:
    Input
    Output
    Event

ERP:
    ApprovalGate
    WorkflowState
```

Interfaces belong to Nodes.

Example:

```text
MotorDriver001.PWM_A
MotorDriver001.GND
```

---

# 6. Edge

An Edge represents a relationship.

Edges connect Nodes and Interfaces.

Examples:

```text
Electrical Connection
Mechanical Constraint
Dependency
Data Flow
Control Flow
Ownership
Approval Path
```

Example:

```text
Controller001.GPIO18
    ->
MotorDriver001.PWM_A
```

Preferred form:

```text
Source.Interface
    ->
Target.Interface
```

---

# 7. Quantity

A Quantity is a measurable value.

Examples:

```text
3.3 V
500 mA
100 mm
115200 Baud
90 deg
```

Quantities should be explicit whenever possible.

Bad:

```text
Fast
Large
Heavy
```

Good:

```text
Speed = 100 RPM
Mass = 5 kg
Length = 250 mm
```

Quantities may contain:

```text
Units
Bounds
Tolerance
Precision
```

---

# 8. Rule

A Rule defines behavior, validation, or constraint.

Rules ensure graph integrity.

Examples:

```text
Voltage <= 3.6 V

HoleDiameter
    MustEqual
BoltDiameter

ReleasedPart
    CannotDependOn
ObsoletePart
```

Rules may be:

```text
Validation Rules
Behavior Rules
Safety Rules
Domain Rules
```

Rules should be machine-verifiable whenever possible.

---

# 9. Projection

A Projection is a view of the graph.

The projection is not truth.

The graph is truth.

Examples:

```text
Schematic
PCB Layout
STEP Export
Firmware Export
BOM
Organization Chart
Workflow Diagram
```

Multiple projections may describe the same graph.

---

# 10. Alias

An Alias provides a human-friendly semantic name.

Aliases allow YSL to remain understandable without hiding implementation details.

Example:

```text
DistanceMeasurement
```

May resolve to:

```text
UnsignedInteger16Bit
Units = Millimeters
```

Equivalent representation:

```text
uint16_mm
```

Aliases exist to improve readability and learning.

An Alias never changes underlying meaning.

---

# 11. Metadata

Metadata provides descriptive information.

Metadata explains.

It does not define.

Examples:

```text
Author
Description
Notes
RevisionComment
Tags
```

Example:

```text
Metadata:
    Author = Michael
    Description = Motor Driver Module
```

Metadata should help humans understand the graph.

---

# 12. Provenance

Provenance provides traceability.

Provenance records where information originated.

Examples:

```text
ImportedFrom
GeneratedBy
DerivedFrom
VerifiedBy
SourceDocument
```

Example:

```text
Provenance:
    ImportedFrom = LibrePCB
    SourceNet = N001
```

Provenance is critical for:

```text
Medical
Automotive
Aerospace
Defense
ISO Systems
PPAP
```

Metadata describes.

Provenance traces.

---

# 13. Universal Attributes

All graph entities may expose the following attributes.

These are not primitives.

They are common properties.

---

## 13.1 Identity

Every graph entity should have:

```text
ID
Type
Domain
```

Example:

```text
ID = DistanceSensor001
Type = Sensor
Domain = Electronics
```

Identity should remain stable.

Names may change.

Identity should not.

---

## 13.2 Representation

Representation defines how an entity exists physically or digitally.

Examples:

```text
UnsignedInteger16Bit
Float32
Boolean
String

Copper Trace
Steel Plate
PDF Document
```

Example:

```text
DistanceSensor001.Range

Representation:
    UnsignedInteger16Bit
    Units = Millimeters
```

Representation allows YSL to bridge:

```text
Graph
Firmware
Hardware
FPGA
Storage
```

---

## 13.3 Pathway

A Pathway records how an entity moves through the system.

Examples:

```text
Source Path
Compile Path
Execution Path
Memory Path
Approval Path
Manufacturing Path
```

Example:

```text
DistanceSensor001.Range

Source:
    sensors.ysl:18

Graph:
    Node#523

Memory:
    0x20000104

Execution:
    TaskSensorUpdate
```

Pathways provide complete traceability.

---

# 14. Domain Mapping

All domain concepts must resolve to the core primitives.

Example:

```text
Electronics

MicroController -> Node
Pin             -> Interface
Net             -> Edge
Voltage         -> Quantity
ERC             -> Rule
Schematic       -> Projection
uint16_mm       -> Alias
Author          -> Metadata
ImportedNet     -> Provenance
```

Example:

```text
CAD

Part            -> Node
Face            -> Interface
Mate            -> Edge
Length          -> Quantity
Constraint      -> Rule
AssemblyView    -> Projection
MaterialAlias   -> Alias
Description     -> Metadata
ImportedSTEP    -> Provenance
```

---

# 15. Graph Truth

The semantic graph is the authoritative representation of reality inside YSL.

Everything else is derived.

```text
Source Files
    ↓
Parser
    ↓
AST
    ↓
IR
    ↓
Canonical
    ↓
Graph
    ↓
Projections
```

The graph must be:

```text
Deterministic
Auditable
Traceable
Human Understandable
Machine Readable
```

---

# 16. Design Philosophy

YSL should be:

```text
Meaning First

Human Readable

Machine Deterministic

Graph Native

Domain Agnostic

Traceable

Auditable

Teachable

Extensible

Long-Term Stable
```

If a concept cannot ultimately resolve to the nine primitives, it does not belong in the YSL core model.

Domain plugins may extend vocabulary.

They may not redefine the foundation.
