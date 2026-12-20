# 006 — Graph Specification

## 1. Purpose

The YSL Graph is the system-of-truth representation of a Yggdrasil Systems Language project.

Source is written for humans.

AST preserves parsed structure.

IR organizes compiler meaning.

Canonical form normalizes meaning.

The Graph stores resolved truth.

```text
YSL Source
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

The Graph is the layer used for:

```text
Validation
Traversal
Projection
Simulation
Visualization
Compilation
Code generation
BOM generation
CAD export
Firmware export
ERP/PDM integration
Memory pathway inspection
Race-condition detection
AI-assisted reasoning
```

The Graph is not merely a diagram.

The Graph is the living semantic model of the project.

---

## 2. Core Principle

Everything in YSL resolves into a typed semantic graph.

The graph is composed from the nine universal primitives:

```text
Node
Interface
Edge
Quantity
Rule
Projection
Metadata
Domain
Pathway
```

All domain concepts must derive from these primitives.

Examples:

```text
Electronics:
  MicroController -> Node
  Pin             -> Interface
  Wire            -> Edge
  Voltage         -> Quantity
  PinLimit        -> Rule
  SchematicView   -> Projection
  Electronics     -> Domain
  GPIO18 Path     -> Pathway

CAD:
  Part            -> Node
  Face            -> Interface
  MateConstraint  -> Edge
  Dimension       -> Quantity
  ToleranceRule   -> Rule
  AssemblyView    -> Projection
  CAD             -> Domain
  LoadPath        -> Pathway

Firmware:
  Task            -> Node
  VariableAccess  -> Interface
  DataFlow        -> Edge
  UpdateRate      -> Quantity
  TimingRule      -> Rule
  CallGraph       -> Projection
  Firmware        -> Domain
  MemoryPath      -> Pathway

ERP:
  WorkCell        -> Node
  ApprovalGate    -> Interface
  Dependency      -> Edge
  Cost            -> Quantity
  PolicyRule      -> Rule
  WorkflowView    -> Projection
  ERP             -> Domain
  ProcessPath     -> Pathway
```

---

## 3. Graph Definition

A graph is a collection of resolved entities and relationships.

```python
Graph
  id: GraphId
  version: str
  nodes: dict[NodeId, Node]
  interfaces: dict[InterfaceId, Interface]
  edges: dict[EdgeId, Edge]
  quantities: dict[QuantityId, Quantity]
  rules: dict[RuleId, Rule]
  projections: dict[ProjectionId, Projection]
  domains: dict[DomainId, Domain]
  pathways: dict[PathwayId, Pathway]
  aliases: dict[AliasId, Alias]
  metadata: Metadata
  diagnostics: list[Diagnostic]
```

The graph must be deterministic.

The same canonical input must produce the same graph output.

---

## 4. System of Truth

The graph is the system of truth.

Visual diagrams, source files, generated code, BOM tables, CAD views, firmware maps, and ERP workflows are projections of the graph.

They may display truth.

They may not replace truth.

```text
Graph = truth
Projection = view
Source = authoring format
Generated code = output
```

A visual node canvas is a graph projection.

A schematic is a graph projection.

A firmware call graph is a graph projection.

A BOM is a graph projection.

A memory layout view is a graph projection.

---

## 5. Graph Identity

Every graph must have a stable identity.

```yaml
graph:
  id: ysl.graph.robot_arm_demo
  version: 0.1.0
```

Graph IDs must be:

```text
Stable
Readable
Deterministic
Project-scoped
Safe for file paths
Safe for export formats
```

Recommended format:

```text
ysl.graph.<project_name>
```

Examples:

```text
ysl.graph.smart_locket
ysl.graph.robot_arm_demo
ysl.graph.esp32_motor_driver
ysl.graph.mobile_fabrication_lab
```

---

## 6. Node

A node is a semantic object.

A node may represent:

```text
Component
Part
Assembly
Firmware task
Function
Variable
State
Process
Workflow step
Document
Person
Machine
Tool
Material
Requirement
Organization unit
```

Structure:

```python
Node
  id: NodeId
  kind: str
  domain: DomainId | None
  label: str
  interfaces: list[InterfaceId]
  attributes: dict[str, Value]
  representation: Representation | None
  metadata: Metadata
```

Example:

```yaml
id: node.distance_sensor001
kind: DistanceSensor
domain: domain.electronics
label: DistanceSensor001
interfaces:
  - interface.distance_sensor001.power
  - interface.distance_sensor001.ground
  - interface.distance_sensor001.signal
attributes:
  manufacturer: Generic
  measurement_type: distance
representation:
  readable: Distance in millimeters
  storage: uint16_mm
  raw_type: uint16
  unit: mm
  bit_width: 16
  signed: false
```

Nodes must not directly connect to other nodes.

Nodes connect through interfaces.

---

## 7. Interface

An interface is a connection point or boundary on a node.

An interface may represent:

```text
Pin
Port
Face
Axis
Signal
Variable access
Memory address
State input
State output
Approval gate
Role
Mount point
API endpoint
Power rail
Ground reference
```

Structure:

```python
Interface
  id: InterfaceId
  owner: NodeId
  kind: str
  label: str
  direction: Direction | None
  attributes: dict[str, Value]
  representation: Representation | None
  metadata: Metadata
```

Example:

```yaml
id: interface.esp32.gpio18
owner: node.esp32
kind: Pin
label: GPIO18
direction: output
attributes:
  function: pwm
  logic_voltage: 3.3 V
representation:
  readable: PWM output pin
  electrical_role: digital_output
```

Interfaces make relationships explicit.

Bad:

```text
esp32 -> motor_driver
```

Good:

```text
esp32.gpio18 -> motor_driver.pwmA
```

---

## 8. Edge

An edge is a typed relationship between two interfaces.

Structure:

```python
Edge
  id: EdgeId
  kind: str
  domain: DomainId | None
  source: InterfaceId
  target: InterfaceId
  direction: EdgeDirection
  attributes: dict[str, Value]
  pathway: PathwayId | None
  metadata: Metadata
```

Examples:

```yaml
id: edge.esp32_gpio18_to_driver_pwmA
kind: Wire
domain: domain.electronics
source: interface.esp32.gpio18
target: interface.motor_driver.pwmA
direction: directed
attributes:
  signal: pwm
pathway: pathway.motor_pwm_signal
```

Edges may represent:

```text
Wire
Net
Signal
Constraint
Mate
KinematicLink
DataFlow
Dependency
StateTransition
Ownership
Reference
WorkflowGate
MemoryRead
MemoryWrite
FunctionCall
InterruptTrigger
```

An edge must connect interfaces.

An edge must not directly connect nodes.

---

## 9. Direction

Direction describes flow.

Interface direction describes the role of the interface.

Edge direction describes the relationship between interfaces.

Interface directions:

```text
input
output
bidirectional
passive
internal
unknown
```

Edge directions:

```text
directed
bidirectional
undirected
passive
unknown
```

Example:

```yaml
interface.esp32.gpio18:
  direction: output

interface.motor_driver.pwmA:
  direction: input

edge:
  direction: directed
```

---

## 10. Quantity

A quantity is a typed measurable value.

Structure:

```python
Quantity
  id: QuantityId
  value: int | float | str
  unit: str | None
  quantity_type: str
  tolerance: Tolerance | None
  representation: Representation | None
  metadata: Metadata
```

Examples:

```yaml
id: quantity.logic_voltage
value: 3.3
unit: V
quantity_type: voltage
```

```yaml
id: quantity.sensor_range_threshold
value: 300
unit: mm
quantity_type: distance
representation:
  readable: Distance threshold in millimeters
  storage: uint16_mm
  raw_type: uint16
  bit_width: 16
  signed: false
```

Quantities may appear on:

```text
Nodes
Interfaces
Edges
Rules
Projections
Pathways
```

Units must be explicit when meaning depends on measurement.

---

## 11. Rule

A rule is a constraint, validation condition, inference instruction, transformation instruction, or design requirement.

Structure:

```python
Rule
  id: RuleId
  kind: str
  scope: list[EntityId]
  expression: str
  severity: Severity
  metadata: Metadata
```

Severity levels:

```text
info
warning
error
fatal
```

Example:

```yaml
id: rule.logic_voltage_match
kind: ElectricalCompatibility
scope:
  - interface.esp32.gpio18
  - interface.motor_driver.pwmA
expression: source.logic_voltage == target.logic_voltage
severity: error
```

Example:

```yaml
id: rule.no_concurrent_write
kind: RaceConditionCheck
scope:
  - pathway.distance_sensor_range_memory
expression: not concurrent_writers(pathway)
severity: fatal
```

Rules allow the graph to validate itself.

---

## 12. Projection

A projection is a view of the graph for a specific purpose.

Structure:

```python
Projection
  id: ProjectionId
  kind: str
  source_graph: GraphId
  scope: list[EntityId]
  layout: dict[str, Value]
  metadata: Metadata
```

Projection examples:

```text
VisualNodeCanvas
SchematicView
PCBNetlist
CADAssemblyTree
FirmwareCallGraph
MemoryLayoutView
RaceConditionView
ERPWorkflow
PDMReleaseTree
BOMTable
DependencyMap
DiagnosticView
```

A projection may:

```text
Hide
Group
Sort
Color
Arrange
Filter
Annotate
Summarize
```

A projection must not invent truth.

---

## 13. Metadata

Metadata carries supporting context.

Structure:

```python
Metadata
  source_span: SourceSpan | None
  created_by: str | None
  created_at: datetime | None
  modified_at: datetime | None
  tags: list[str]
  notes: str | None
  external_refs: dict[str, str]
  plugin_data: dict[str, Value]
```

Metadata must not replace graph structure.

Bad:

```yaml
metadata:
  connection: gpio18 goes to pwmA
```

Good:

```yaml
edge:
  source: interface.esp32.gpio18
  target: interface.motor_driver.pwmA
```

Metadata supports truth.

It does not define truth.

---

## 14. Domain

A domain identifies a semantic area of meaning.

Structure:

```python
Domain
  id: DomainId
  name: str
  version: str
  plugin: str | None
  primitives: dict[str, list[str]]
  rules: list[RuleId]
  metadata: Metadata
```

Examples:

```text
domain.electronics
domain.cad
domain.kinematics
domain.firmware
domain.erp
domain.pdm
domain.metadata
```

A domain may define:

```text
Node kinds
Interface kinds
Edge kinds
Quantity types
Rule kinds
Projection kinds
Pathway kinds
Validation rules
Inference rules
Export adapters
Import adapters
```

Domains may specialize primitives.

They must not replace core primitive meaning.

---

## 15. Pathway

A pathway is a named semantic route through the graph.

Pathways expose how meaning, data, power, material, control, ownership, or memory access travels through a system.

Structure:

```python
Pathway
  id: PathwayId
  kind: str
  domain: DomainId | None
  label: str
  ordered_entities: list[EntityId]
  source: EntityId | None
  target: EntityId | None
  attributes: dict[str, Value]
  metadata: Metadata
```

Pathway examples:

```text
SignalPath
PowerPath
GroundPath
DataPath
MemoryPath
ControlPath
LoadPath
KinematicPath
WorkflowPath
ApprovalPath
MaterialPath
CostPath
```

Example:

```yaml
id: pathway.distance_sensor_range_memory
kind: MemoryPath
domain: domain.firmware
label: DistanceSensor001.range memory pathway
ordered_entities:
  - interface.distance_sensor001.signal
  - edge.distance_sensor001_to_firmware_adc
  - node.firmware.distance_update_task
  - interface.memory.distance_sensor001_range.write
  - node.memory.distance_sensor001_range
attributes:
  update_rate: 50 Hz
  representation: uint16_mm
```

Pathways are critical for making hidden systems visible.

They allow the IDE to show:

```text
Source
Type
Representation
Update rate
Consumers
Producers
Memory location
Possible race conditions
Alias chain
Domain boundary crossings
```

---

## 16. Alias

An alias is a human-friendly or context-specific name for a graph entity.

Aliases do not create new truth.

They point to existing graph truth.

Structure:

```python
Alias
  id: AliasId
  name: str
  target: EntityId
  scope: EntityId | None
  kind: str
  metadata: Metadata
```

Example:

```yaml
id: alias.ds001
name: DS001
target: node.distance_sensor001
kind: short_name
```

Example:

```yaml
id: alias.distance_range
name: DistanceSensor001.range
target: node.memory.distance_sensor001_range
kind: readable_path
```

Alias rules:

```text
Aliases must resolve to one target within scope.
Aliases must not hide type information.
Aliases must not override canonical IDs.
Aliases must be inspectable.
Aliases may be generated by IDE tooling.
Aliases may be domain-specific.
```

Example IDE behavior:

```text
distancesensor001 = ds001
```

May be corrected to:

```text
DistanceSensor001 = DS001
```

The graph should preserve the canonical entity and the alias relationship.

---

## 17. Representation

Representation describes how a value is expressed, stored, displayed, or compiled.

Structure:

```python
Representation
  readable: str
  storage: str | None
  raw_type: str | None
  unit: str | None
  bit_width: int | None
  signed: bool | None
  encoding: str | None
  range_min: Value | None
  range_max: Value | None
```

Example:

```yaml
representation:
  readable: Unsigned Integer, 16 bits, Units millimeters
  storage: uint16_mm
  raw_type: uint16
  unit: mm
  bit_width: 16
  signed: false
  range_min: 0
  range_max: 65535
```

This prevents opaque symbols from hiding meaning.

Instead of showing only:

```text
uint16
```

YSL should expose:

```text
Representation:
  Unsigned Integer
  16 bits
  Units: millimeters
  Storage alias: uint16_mm
```

---

## 18. Memory Exposure

The graph may expose low-level memory information when required by a domain plugin.

This is especially important for embedded firmware.

Memory exposure may include:

```text
Address
Byte offset
Bit offset
Width
Alignment
Volatility
Read/write ownership
Update rate
Interrupt access
DMA access
Atomicity
Locking behavior
Lifetime
Storage class
```

Example:

```yaml
node.memory.distance_sensor001_range:
  kind: MemoryCell
  domain: domain.firmware
  label: DistanceSensor001.range
  attributes:
    address: 0x20000024
    byte_width: 2
    alignment: 2
    volatile: true
    lifetime: static
  representation:
    readable: Unsigned Integer, 16 bits, Units millimeters
    storage: uint16_mm
    raw_type: uint16
    unit: mm
    bit_width: 16
    signed: false
```

Memory exposure should usually be optional.

It may be enabled by:

```text
Firmware plugin
Embedded plugin
Compiler backend
IDE debug mode
Safety-critical profile
Explicit user request
```

---

## 19. Race-Condition Visibility

The graph must support race-condition detection.

Race conditions should be visible through pathways and memory access edges.

Example edge kinds:

```text
MemoryRead
MemoryWrite
InterruptWrite
DMAWrite
SharedAccess
LockAcquire
LockRelease
AtomicOperation
```

Example:

```yaml
edge.task_main_reads_range:
  kind: MemoryRead
  source: interface.task_main.read_range
  target: interface.memory.distance_sensor001_range.read
  pathway: pathway.distance_sensor_range_memory

edge.isr_updates_range:
  kind: InterruptWrite
  source: interface.adc_isr.write_range
  target: interface.memory.distance_sensor001_range.write
  pathway: pathway.distance_sensor_range_memory
```

The graph should allow the IDE to warn:

```text
Warning:
DistanceSensor001.range is written by ADC_ISR and read by MainLoop without an atomic guard, lock, or copy boundary.
```

This is one of the major reasons YSL exposes pathways.

---

## 20. Entity IDs

Every graph entity must have a stable ID.

Recommended patterns:

```text
graph.<name>
domain.<name>
node.<name>
interface.<node>.<interface>
edge.<source>_to_<target>
quantity.<name>
rule.<name>
projection.<name>
pathway.<name>
alias.<name>
```

Examples:

```text
node.esp32
interface.esp32.gpio18
interface.motor_driver.pwmA
edge.esp32_gpio18_to_motor_driver_pwmA
quantity.logic_voltage
rule.logic_voltage_match
projection.schematic_main
pathway.motor_pwm_signal
alias.ds001
```

Generated IDs must be deterministic.

If the same canonical input is compiled twice, graph IDs must match.

---

## 21. Graph Invariants

A valid graph must satisfy these invariants:

```text
Every graph ID is unique.
Every node ID is unique.
Every interface ID is unique.
Every edge ID is unique.
Every quantity ID is unique.
Every rule ID is unique.
Every projection ID is unique.
Every domain ID is unique.
Every pathway ID is unique.
Every alias ID is unique.
Every interface has exactly one owning node.
Every edge connects two existing interfaces.
Edges must not connect directly to nodes.
Every pathway references existing entities.
Every alias resolves to an existing entity.
Every rule scope references existing entities.
Every projection scope references existing entities.
Every quantity has a known quantity type.
Units are explicit when required by the domain.
Representation must not contradict quantity type.
Memory addresses must not overlap unless explicitly allowed.
Concurrent memory access must be validated when exposed.
Domain plugins may add stricter invariants.
Metadata must not be required for correctness.
Graph compilation must be deterministic.
Graph export must preserve meaning.
Graph import must preserve stable IDs when possible.
```

---

## 22. Sparse Graph Requirement

YSL graphs should be sparse.

Only meaningful relationships should become edges.

Bad:

```text
Every component connects to every other component because they share a project.
```

Good:

```text
Only actual electrical, mechanical, firmware, workflow, material, ownership, data, or semantic relationships become edges.
```

Project membership should use containment or metadata.

It should not create meaningless dense edges.

---

## 23. Containment

Containment is represented explicitly.

Example:

```yaml
edge:
  kind: Contains
  source: interface.assembly001.children
  target: interface.bracket001.parent
```

Common containment relationships:

```text
Assembly contains Part
Project contains Artifact
Firmware contains Module
Workflow contains State
Product contains BOMItem
Cell contains Node
Organization contains Role
MemoryRegion contains MemoryCell
```

Containment may be projected as a tree.

Internally, it remains graph structure.

---

## 24. Cross-Domain Graphs

The graph must support cross-domain relationships.

Example:

```text
Electronics node
  ↓
Firmware node
  ↓
PDM node
  ↓
ERP node
```

A firmware pin declaration may reference an electronics pin.

A PDM release may reference a CAD part.

An ERP workflow may depend on a BOM generated from the graph.

Example:

```yaml
edge:
  kind: Implements
  source: interface.firmware001.pinMap.D3
  target: interface.xiao_esp32_c3.gpio5
```

Cross-domain edges must be explicit unless a plugin provides safe inference with validation warnings.

---

## 25. Domain Plugins

Domain plugins may extend graph behavior.

A plugin may define:

```text
Node kinds
Interface kinds
Edge kinds
Quantity types
Rule kinds
Projection kinds
Pathway kinds
Representation rules
Validation rules
Inference rules
Export adapters
Import adapters
```

Plugins must not change the meaning of core graph primitives.

They may specialize them.

Example:

```text
Electronics plugin:
  Node kind: MicroController
  Interface kind: Pin
  Edge kind: Wire
  Quantity type: voltage
  Pathway kind: SignalPath

Firmware plugin:
  Node kind: Task
  Interface kind: VariableAccess
  Edge kind: MemoryWrite
  Quantity type: update_rate
  Pathway kind: MemoryPath
```

---

## 26. Validation

Graph validation occurs after graph construction.

Validation stages:

```text
1. Structural validation
2. Type validation
3. Domain validation
4. Cross-domain validation
5. Representation validation
6. Pathway validation
7. Alias validation
8. Memory validation
9. Rule validation
10. Projection validation
```

Structural validation checks graph shape.

Type validation checks known entity kinds.

Domain validation checks plugin rules.

Cross-domain validation checks domain boundary compatibility.

Representation validation checks type, unit, storage, and display consistency.

Pathway validation checks ordered entity references.

Alias validation checks resolution and scope.

Memory validation checks address, width, overlap, and access hazards.

Rule validation evaluates graph rules.

Projection validation ensures views reference valid graph truth.

---

## 27. Diagnostics

Validation produces diagnostics.

Structure:

```python
Diagnostic
  id: str
  severity: Severity
  message: str
  entity_refs: list[EntityId]
  source_span: SourceSpan | None
  suggested_fix: str | None
```

Example:

```yaml
severity: warning
message: GPIO9 is boot-sensitive on XIAO ESP32-C3.
entity_refs:
  - interface.xiao_esp32_c3.gpio9
suggested_fix: Use GPIO5 unless boot-mode behavior is intentional.
```

Example:

```yaml
severity: error
message: DistanceSensor001.range is read and written from separate execution contexts without an atomic guard.
entity_refs:
  - node.memory.distance_sensor001_range
  - edge.task_main_reads_range
  - edge.isr_updates_range
suggested_fix: Add atomic access, lock, copy boundary, or scheduler rule.
```

Diagnostics must be traceable back to graph entities.

When possible, diagnostics must also trace back to source spans.

---

## 28. Graph Construction

Graph construction consumes canonical form.

Canonical form must already be normalized before graph construction.

Graph construction should:

```text
1. Create graph object.
2. Create domains.
3. Create nodes.
4. Create interfaces.
5. Attach interfaces to nodes.
6. Create quantities.
7. Create representations.
8. Create edges.
9. Create pathways.
10. Create aliases.
11. Create rules.
12. Create projections.
13. Attach metadata.
14. Build indexes.
15. Run structural validation.
16. Run plugin validation.
17. Run pathway validation.
18. Run memory validation.
19. Emit diagnostics.
```

Graph construction must not depend on source formatting.

---

## 29. Graph Traversal

The graph must support traversal.

Required traversal operations:

```text
Get node by ID
Get interface by ID
Get edge by ID
Get quantity by ID
Get rule by ID
Get projection by ID
Get domain by ID
Get pathway by ID
Resolve alias
Get interfaces for node
Get edges for interface
Get incoming edges
Get outgoing edges
Get neighboring nodes
Get contained entities
Get dependency chain
Get pathway chain
Get memory readers
Get memory writers
Get projection scope
Get domain entities
```

Recommended internal indexes:

```python
interfaces_by_node: dict[NodeId, list[InterfaceId]]
edges_by_source: dict[InterfaceId, list[EdgeId]]
edges_by_target: dict[InterfaceId, list[EdgeId]]
edges_by_kind: dict[str, list[EdgeId]]
nodes_by_kind: dict[str, list[NodeId]]
entities_by_domain: dict[DomainId, list[EntityId]]
pathways_by_entity: dict[EntityId, list[PathwayId]]
aliases_by_target: dict[EntityId, list[AliasId]]
memory_reads_by_cell: dict[NodeId, list[EdgeId]]
memory_writes_by_cell: dict[NodeId, list[EdgeId]]
```

---

## 30. Graph Query

The graph should support structured queries.

Example queries:

```text
Find all MicroController nodes.
Find all pins connected to power.
Find all rules with severity error.
Find all CAD parts used in a BOM.
Find all firmware interfaces bound to electronics pins.
Find all workflow states blocking release.
Find all memory cells written by interrupts.
Find all aliases for DistanceSensor001.
Find all pathways crossing firmware/electronics boundaries.
Find all values represented as uint16_mm.
```

YSL v0.1 may use direct Python methods instead of a full query language.

---

## 31. Graph Diff

The graph should support deterministic diffing.

Diff categories:

```text
Added node
Removed node
Changed node
Added interface
Removed interface
Changed interface
Added edge
Removed edge
Changed edge
Added pathway
Removed pathway
Changed pathway
Added alias
Removed alias
Changed alias
Changed quantity
Changed rule
Changed projection
Changed metadata
Changed representation
Changed memory layout
```

Diffing must use stable IDs.

If IDs are unstable, graph history becomes useless.

---

## 32. Graph Export

The graph must be exportable.

Required v0.1 export format:

```text
JSON
```

Future export formats may include:

```text
YAML
GraphML
SQLite
Neo4j
RDF
STEP-derived structures
KiCad netlists
LibrePCB data
ROS2 messages
Firmware code
ERP/PDM reports
Memory maps
Static-analysis reports
```

JSON export must preserve:

```text
IDs
Kinds
Domains
Attributes
Quantities
Representations
Rules
Edges
Interfaces
Pathways
Aliases
Metadata
Projection references
Diagnostics
```

---

## 33. Graph Import

The graph should eventually support import from external systems.

Possible sources:

```text
LibrePCB
KiCad
STEP
KCL
CAD assemblies
BOM spreadsheets
ERP exports
PDM exports
Firmware pin maps
Memory maps
JSON schemas
Compiler map files
Static-analysis reports
```

Imported data must be normalized into canonical form before entering the graph.

External IDs should be preserved in metadata.

Example:

```yaml
metadata:
  external_refs:
    librepcb_uuid: 8d3f...
    source_file: Programmer_v1_BOM_Std.csv
```

---

## 34. Graph and Visual Node Canvas

A visual node canvas is a projection of the graph.

The canvas may show:

```text
Nodes as boxes
Interfaces as ports
Edges as wires
Quantities as labels
Rules as badges
Diagnostics as warnings
Domains as colors
Pathways as highlighted routes
Aliases as readable labels
Memory cells as exposed locations
```

The visual canvas must not become the source of truth.

User edits on the canvas must compile back into graph updates through canonical operations.

---

## 35. Live Graph Inspection

The IDE should be able to inspect the graph live as the user writes.

For example:

```ysl
DistanceSensor001.range <= 300 mm
```

The live graph may show:

```text
Entity:
  DistanceSensor001.range

Source:
  DistanceSensor001

Type:
  Quantity

Representation:
  Unsigned Integer, 16 bits, Units millimeters

Storage:
  uint16_mm

Update rate:
  50 Hz

Memory:
  0x20000024

Pathway:
  DistanceSensor001 -> ADC -> FirmwareTask -> MemoryCell -> Rule

Consumers:
  SetCruise rule
  Led warning rule

Diagnostics:
  None
```

This supports the YSL goal that hidden behavior should be exposed rather than buried.

---

## 36. Graph and Generated Code

Generated code is an output projection of the graph.

The graph may produce:

```text
C
C++
Zig
Python
Rust
Verilog
VHDL
PLC logic
JSON
YAML
BOM tables
CAD scripts
ERP workflows
```

Generated code must preserve traceability back to graph entities.

Example generated code metadata:

```c
// YSL Entity: node.memory.distance_sensor001_range
// Representation: Unsigned Integer, 16 bits, Units millimeters
// Storage: uint16_mm
volatile uint16_t distanceSensor001_range_mm;
```

The generated symbol should be less important than the graph meaning.

---

## 37. Graph and AI Agents

The graph should be friendly to AI agents.

This means:

```text
Entity names are readable.
Relationships are explicit.
Types are inspectable.
Representations are visible.
Pathways are traversable.
Aliases are resolvable.
Diagnostics are explainable.
Exports are structured.
Source context is preserved.
Graph scopes can be isolated.
```

AI agents should be able to answer:

```text
Why is this pin invalid?
What depends on this part?
What firmware uses this sensor?
What happens if this component changes?
Which BOM items are blocked by this rule?
Where is this value stored?
Who writes this memory cell?
Can this pathway create a race condition?
What does uint16_mm mean in plain English?
```

---

## 38. Minimal Python Model

The first implementation should be small and clear.

Recommended module structure:

```text
src/ysl/graph/
  __init__.py
  ids.py
  entities.py
  graph.py
  builder.py
  indexes.py
  validate.py
  diagnostics.py
  export_json.py
```

Recommended dataclasses:

```python
@dataclass(frozen=True)
class Representation:
    readable: str
    storage: str | None = None
    raw_type: str | None = None
    unit: str | None = None
    bit_width: int | None = None
    signed: bool | None = None
    encoding: str | None = None
    range_min: object | None = None
    range_max: object | None = None


@dataclass(frozen=True)
class Node:
    id: str
    kind: str
    domain: str | None
    label: str
    interfaces: tuple[str, ...]
    attributes: Mapping[str, object]
    representation: Representation | None
    metadata: Mapping[str, object]


@dataclass(frozen=True)
class Interface:
    id: str
    owner: str
    kind: str
    label: str
    direction: str | None
    attributes: Mapping[str, object]
    representation: Representation | None
    metadata: Mapping[str, object]


@dataclass(frozen=True)
class Edge:
    id: str
    kind: str
    domain: str | None
    source: str
    target: str
    direction: str
    attributes: Mapping[str, object]
    pathway: str | None
    metadata: Mapping[str, object]


@dataclass(frozen=True)
class Pathway:
    id: str
    kind: str
    domain: str | None
    label: str
    ordered_entities: tuple[str, ...]
    source: str | None
    target: str | None
    attributes: Mapping[str, object]
    metadata: Mapping[str, object]


@dataclass(frozen=True)
class Alias:
    id: str
    name: str
    target: str
    scope: str | None
    kind: str
    metadata: Mapping[str, object]


@dataclass(frozen=True)
class Graph:
    id: str
    version: str
    nodes: Mapping[str, Node]
    interfaces: Mapping[str, Interface]
    edges: Mapping[str, Edge]
    quantities: Mapping[str, object]
    rules: Mapping[str, object]
    projections: Mapping[str, object]
    domains: Mapping[str, object]
    pathways: Mapping[str, Pathway]
    aliases: Mapping[str, Alias]
    metadata: Mapping[str, object]
    diagnostics: tuple[object, ...]
```

Use immutable dataclasses where practical.

Graph transformations should return a new graph or a controlled builder result.

---

## 39. Graph Builder

A graph builder may be mutable internally.

```python
GraphBuilder
  add_domain()
  add_node()
  add_interface()
  add_edge()
  add_quantity()
  add_rule()
  add_projection()
  add_pathway()
  add_alias()
  build()
```

The final graph should be immutable or treated as immutable.

The builder may collect diagnostics during construction.

---

## 40. Testing Requirements

Graph tests must verify:

```text
Node creation
Interface creation
Edge creation
Domain creation
Pathway creation
Alias creation
Node-interface ownership
Edge endpoint validation
Duplicate ID detection
Missing endpoint detection
Quantity preservation
Representation preservation
Rule reference validation
Projection reference validation
Pathway reference validation
Alias resolution
Memory overlap detection
Memory read/write detection
Race-condition diagnostics
Graph export stability
Graph import/export round trip
Deterministic graph construction
Cross-domain edge preservation
Diagnostics generation
```

Suggested test file:

```text
tests/test_graph.py
```

Example tests:

```python
def test_edge_requires_existing_interfaces():
    ...

def test_interface_requires_existing_owner_node():
    ...

def test_graph_export_is_deterministic():
    ...

def test_duplicate_node_id_is_error():
    ...

def test_cross_domain_edge_is_preserved():
    ...

def test_alias_resolves_to_target_entity():
    ...

def test_pathway_references_existing_entities():
    ...

def test_memory_write_without_guard_can_emit_diagnostic():
    ...
```

---

## 41. Example Graph

Source concept:

```ysl
DistanceSensor001: DistanceSensor
  Interface
    signal: AnalogOutput

Firmware001: FirmwareTask
  Interface
    adcInput: AnalogInput
    rangeWrite: MemoryWrite

DistanceSensor001.signal -> Firmware001.adcInput

DistanceSensor001.range <= 300 mm
```

Resolved graph excerpt:

```json
{
  "id": "ysl.graph.distance_sensor_demo",
  "version": "0.1.0",
  "nodes": {
    "node.distance_sensor001": {
      "id": "node.distance_sensor001",
      "kind": "DistanceSensor",
      "domain": "domain.electronics",
      "label": "DistanceSensor001",
      "interfaces": [
        "interface.distance_sensor001.signal"
      ],
      "attributes": {},
      "representation": null,
      "metadata": {}
    },
    "node.memory.distance_sensor001_range": {
      "id": "node.memory.distance_sensor001_range",
      "kind": "MemoryCell",
      "domain": "domain.firmware",
      "label": "DistanceSensor001.range",
      "interfaces": [
        "interface.memory.distance_sensor001_range.read",
        "interface.memory.distance_sensor001_range.write"
      ],
      "attributes": {
        "address": "0x20000024",
        "byte_width": 2,
        "volatile": true
      },
      "representation": {
        "readable": "Unsigned Integer, 16 bits, Units millimeters",
        "storage": "uint16_mm",
        "raw_type": "uint16",
        "unit": "mm",
        "bit_width": 16,
        "signed": false
      },
      "metadata": {}
    }
  },
  "interfaces": {
    "interface.distance_sensor001.signal": {
      "id": "interface.distance_sensor001.signal",
      "owner": "node.distance_sensor001",
      "kind": "AnalogOutput",
      "label": "signal",
      "direction": "output",
      "attributes": {},
      "representation": null,
      "metadata": {}
    },
    "interface.memory.distance_sensor001_range.write": {
      "id": "interface.memory.distance_sensor001_range.write",
      "owner": "node.memory.distance_sensor001_range",
      "kind": "MemoryWrite",
      "label": "write",
      "direction": "input",
      "attributes": {},
      "representation": null,
      "metadata": {}
    }
  },
  "edges": {
    "edge.distance_sensor001_signal_to_firmware_adcInput": {
      "id": "edge.distance_sensor001_signal_to_firmware_adcInput",
      "kind": "Signal",
      "domain": "domain.electronics",
      "source": "interface.distance_sensor001.signal",
      "target": "interface.firmware001.adcInput",
      "direction": "directed",
      "attributes": {},
      "pathway": "pathway.distance_sensor_range",
      "metadata": {}
    }
  },
  "pathways": {
    "pathway.distance_sensor_range": {
      "id": "pathway.distance_sensor_range",
      "kind": "MemoryPath",
      "domain": "domain.firmware",
      "label": "DistanceSensor001.range pathway",
      "ordered_entities": [
        "interface.distance_sensor001.signal",
        "edge.distance_sensor001_signal_to_firmware_adcInput",
        "interface.firmware001.adcInput",
        "interface.memory.distance_sensor001_range.write",
        "node.memory.distance_sensor001_range"
      ],
      "source": "interface.distance_sensor001.signal",
      "target": "node.memory.distance_sensor001_range",
      "attributes": {
        "representation": "uint16_mm",
        "update_rate": "50 Hz"
      },
      "metadata": {}
    }
  },
  "aliases": {
    "alias.ds001": {
      "id": "alias.ds001",
      "name": "DS001",
      "target": "node.distance_sensor001",
      "scope": null,
      "kind": "short_name",
      "metadata": {}
    }
  }
}
```

---

## 42. Non-Goals for v0.1

The v0.1 graph does not need:

```text
A full graph database
A production visual editor
Real-time collaboration
Automatic PCB routing
Automatic CAD solving
Automatic firmware generation
Cloud synchronization
Marketplace integration
A complete AI inference engine
```

The v0.1 goal is a stable, deterministic semantic graph core.

---

## 43. Summary

The YSL Graph is the resolved truth layer of Yggdrasil Systems Language.

It turns human-authored YSL into a stable, typed, sparse, traversable knowledge structure.

The graph must preserve meaning across domains while remaining simple at the core.

The major additions are:

```text
Domains as first-class primitives
Pathways as first-class primitives
Aliases as explicit graph references
Representations for readable type exposure
Optional low-level memory visibility
Race-condition detection through graph pathways
Live IDE inspection of source, type, update rate, memory, and dependency flow
```

Everything else — visual canvases, CAD trees, PCB netlists, firmware maps, ERP workflows, BOM reports, generated code, AI reasoning, and external exports — is a projection, validation, or transformation of the graph.

The graph is the foundation.