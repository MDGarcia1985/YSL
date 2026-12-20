# 004 — Intermediate Representation (IR) Specification

Version: YSL v0.1

---

# 1. Purpose

The Intermediate Representation (IR) is the first semantic form of a YSL system.

The AST preserves source structure.

The IR preserves engineering meaning.

The IR converts human-authored source into a normalized representation suitable for:

* Validation
* Domain expansion
* Type resolution
* Alias resolution
* Memory planning
* Pathway visualization
* Graph generation

The IR serves as the bridge between authored intent and executable truth.

```text
Source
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
```

---

# 2. Design Goals

The IR must be:

1. Deterministic
2. Human inspectable
3. Machine processable
4. Domain aware
5. Incrementally buildable
6. IDE friendly
7. Plugin expandable
8. Traceable to source
9. Suitable for live graph generation
10. Suitable for memory planning

---

# 3. Core Principle

All IR structures derive from the nine universal primitives.

```text
Node
Interface
Edge
Quantity
Rule
Projection
Metadata
Alias
Pathway
```

No domain may bypass these primitives.

All domain concepts must eventually resolve into them.

---

# 4. IR Responsibilities

The IR is responsible for:

### Semantic Expansion

Converting syntax into meaning.

Example:

```ysl
gpio18 -> motor.pwmA
```

becomes

```text
Wire Edge
Source Interface
Destination Interface
Signal Path
```

---

### Alias Resolution

Example:

```ysl
DistanceSensor001 = DS001
```

IR stores:

```text
Canonical Name:
    DistanceSensor001

Alias:
    DS001
```

The IDE may display either.

The graph uses the canonical name.

---

### Type Resolution

Example:

```ysl
DistanceSensor001.range
```

IR expands:

```text
Representation:
    Unsigned Integer

Bit Width:
    16

Units:
    mm
```

rather than:

```text
uint16_mm
```

The user sees meaning.

The compiler sees implementation.

---

### Pathway Construction

The IR must expose pathways.

Example:

```ysl
gpio18 -> driver.pwmA
```

becomes:

```text
Path:
    gpio18
      →
    driver.pwmA
```

These pathways are later used by:

* Graph generation
* Memory planning
* Race condition analysis
* Live IDE visualization

---

### Memory Planning

The IR must be capable of representing memory without requiring memory allocation.

Example:

```text
DistanceSensor001.range

Representation:
    Unsigned Integer

Bits:
    16

Units:
    mm

Potential Memory:
    unresolved
```

The compiler may later assign:

```text
Memory Address:
    0x1024
```

through a plugin.

---

# 5. IR Structure

```python
IRDocument
```

contains:

```text
Nodes
Interfaces
Edges
Quantities
Rules
Projections
Metadata

Aliases
Pathways

Diagnostics
```

---

# 6. Source Traceability

Every IR object must retain source information.

```python
file
line
column
```

Example:

```text
main.ysl
Line 43
Column 7
```

This enables deterministic error reporting.

---

# 7. IR Node

A Node represents an engineering object.

Examples:

```text
ESP32
Motor
Bearing
Employee
PurchaseOrder
Joint
```

Structure:

```python
IRNode
```

Fields:

```text
id
name
type

domain

attributes
interfaces

aliases

source
metadata
```

---

# 8. IR Interface

An Interface represents a connection point.

Examples:

```text
Pin
Axis
Connector
Face
State
Port
```

Fields:

```text
id
name

owner

interface_type

direction

representation

source
metadata
```

---

# 9. IR Edge

An Edge represents a relationship.

Examples:

```text
Wire
Constraint
Signal
Ownership
Workflow
```

Fields:

```text
id

edge_type

source_ref
destination_ref

domain

attributes
metadata
```

---

# 10. IR Quantity

A Quantity represents measurable information.

Examples:

```text
Voltage
Mass
Length
Current
Cost
Salary
```

Fields:

```text
name

value

units

representation

precision

source
```

---

# 11. Representation Metadata

One major purpose of IR is exposing implementation details without exposing implementation syntax.

Example:

```text
DistanceSensor001.range
```

IR:

```text
Representation:
    Unsigned Integer

Bits:
    16

Units:
    mm
```

The IDE may optionally show:

```text
uint16_mm
```

but the canonical IR stores the expanded form.

Required fields:

```text
representation

bit_width

signed

units

precision
```

---

# 12. Alias Objects

Aliases are first-class IR objects.

Example:

```ysl
DistanceSensor001 = DS001
```

IR:

```text
Canonical:
    DistanceSensor001

Alias:
    DS001
```

Aliases never create duplicate graph objects.

Aliases are alternate references.

---

# 13. Pathways

A Pathway represents a traversable route through the system.

Examples:

```text
Signal Path

Power Path

Workflow Path

Data Path

Approval Path
```

Structure:

```python
IRPathway
```

Fields:

```text
id

type

source

destination

intermediate_nodes

domain
```

---

# 14. Live Visualization Support

The IR must support live graph generation.

As the user writes:

```ysl
DistanceSensor001.range <= 300 mm
```

the IDE should immediately display:

```text
Node:
    DistanceSensor001

Interface:
    range

Representation:
    Unsigned Integer

Bits:
    16

Units:
    mm

Source:
    DistanceSensor001

Consumers:
    none
```

without requiring compilation.

---

# 15. Memory Exposure

YSL intentionally allows memory visibility.

The user should be able to inspect:

```text
Representation

Bit Width

Storage

Memory Address

Allocation Strategy
```

when supported by the target plugin.

Memory visibility is optional.

Memory understanding is encouraged.

Memory obscurity is discouraged.

---

# 16. Domain Expansion

Domain plugins may expand IR.

Example:

```ysl
motor:MTR001
```

Electronics plugin:

```text
Node
Interfaces
Electrical Parameters
```

Firmware plugin:

```text
Control Inputs
Control Outputs
```

Both may attach information to the same IR object.

---

# 17. Diagnostics

Diagnostics are collected during IR construction.

Severity levels:

```text
Info
Warning
Error
Fatal
```

Examples:

```text
Unknown Type

Unknown Interface

Missing Domain

Ambiguous Alias

Invalid Representation

Potential Race Condition

Potential Circular Dependency
```

---

# 18. Race Condition Detection

The IR may perform preliminary race analysis.

Example:

```text
Two writers
One destination
No arbitration
```

Generates:

```text
Warning:
Potential Race Condition
```

The Graph layer performs final verification.

---

# 19. Canonical Transition

The Canonical layer receives IR and:

1. Resolves remaining references
2. Resolves aliases
3. Finalizes representations
4. Applies deterministic ordering
5. Generates stable identifiers
6. Produces canonical truth

The IR remains editable.

Canonical becomes authoritative.

---

# 20. Testing Requirements

test_ir.py must verify:

* AST lowers correctly
* Aliases resolve correctly
* Source traces preserved
* Domain expansion functions
* Representation metadata preserved
* Pathways generated
* Diagnostics generated
* Live graph updates possible
* Race warnings generated
* Memory metadata preserved

---

# 21. Summary

The IR is the semantic workshop of YSL.

AST answers:

```text
What was written?
```

IR answers:

```text
What does it mean?
```

Canonical answers:

```text
What is true?
```

Graph answers:

```text
How does everything connect?
```

The IR is therefore the first layer where a YSL system becomes an engineering model rather than merely a source file.
