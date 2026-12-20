1. Purpose

The Canonical layer transforms IR into a deterministic semantic representation.

Its purpose is to ensure that:

Equivalent source always produces equivalent meaning.
All references are fully resolved.
All aliases are expanded.
All pathways are exposed.
All quantities are normalized.
All domain-specific objects are reduced into universal primitives.
Memory, dependency, and execution routes become visible.

Canonical output is the authoritative semantic definition of a YSL program.

Source
  ↓
AST
  ↓
IR
  ↓
Canonical
  ↓
Graph
2. Design Goals

Canonical output must be:

Deterministic
Human-readable
Machine-readable
Hashable
Diffable
Graph-ready
Traceable
Domain-independent
Alias-resolved
Pathway-aware
3. Universal Canonical Primitives

Every object in YSL must reduce to one of nine primitives.

CanonicalNode
CanonicalInterface
CanonicalEdge
CanonicalQuantity
CanonicalRule
CanonicalProjection
CanonicalMetadata
CanonicalAlias
CanonicalPathway

No domain may introduce new primitive classes.

Domains only specialize existing primitives.

4. Canonical Program
CanonicalProgram(
    version: str,

    nodes: list[CanonicalNode],
    interfaces: list[CanonicalInterface],
    edges: list[CanonicalEdge],
    quantities: list[CanonicalQuantity],
    rules: list[CanonicalRule],
    projections: list[CanonicalProjection],
    metadata: list[CanonicalMetadata],
    aliases: list[CanonicalAlias],
    pathways: list[CanonicalPathway],

    diagnostics: list[Diagnostic],

    source_hash: str,
    canonical_hash: str,
)
5. Canonical Identity

Every canonical object receives a globally unique semantic ID.

Recommended format:

domain::primitive::qualified_name

Examples:

electronics::node::Motor001

electronics::interface::Motor001.PWM

electronics::edge::Controller001.PWMA->Motor001.PWM

firmware::pathway::CruiseControl.UpdateLoop

Canonical IDs must remain stable regardless of:

formatting
indentation
comments
source file ordering
6. Alias Resolution

Aliases are first-class semantic objects.

Aliases provide readable names for:

nodes
interfaces
pathways
quantities
domain entities

Example:

Alias DS001 = DistanceSensor001

Canonical:

CanonicalAlias(
    name="DS001",
    target="DistanceSensor001"
)

Every alias must resolve to exactly one target.

Nested aliases are permitted.

Circular aliases are prohibited.

7. Pathways

Pathways represent semantic routes through a system.

A pathway may represent:

Data flow
Signal flow
Execution flow
Material flow
Approval flow
Manufacturing flow
Dependency flow
Memory access flow

Examples:

Electronics:

Battery001
  →
Fuse001
  →
Controller001

Firmware:

DistanceSensor001
  →
CruiseControl
  →
MotorController

ERP:

PurchaseRequest
  →
Approval
  →
PurchaseOrder

Canonical pathways expose system behavior.

8. Canonical Nodes

Nodes represent entities.

Examples:

Motor
Bearing
Task
WorkCenter
Part
Employee
Document

Structure:

CanonicalNode(
    id,
    domain,
    type,
    attributes,
)

Nodes are semantic nouns.

9. Canonical Interfaces

Interfaces represent interaction points.

Examples:

GPIO18
PWM
CAN_TX
BearingFace
ApprovalPort

Structure:

CanonicalInterface(
    id,
    owner,
    type,
    direction,
)

Interfaces belong to exactly one node.

10. Canonical Edges

Edges connect entities.

Examples:

Wire
Constraint
Dependency
Approval
Ownership

Structure:

CanonicalEdge(
    id,
    source,
    destination,
    type,
)

Edges are semantic relationships.

11. Canonical Quantities

Quantities represent measurable values.

Examples:

24 V
300 mm
120 rpm
15 A

Structure:

CanonicalQuantity(
    id,
    owner,
    value,
    unit,
)

Canonicalization normalizes units.

Example:

24000 mV

becomes

24 V
12. Canonical Rules

Rules define logic and constraints.

Examples:

When
    DistanceSensor001 <= 300 mm
Then
    Motor001 = OFF

Canonical:

CanonicalRule(
    condition,
    action,
)

Rules remain semantic.

Execution behavior belongs later in the compiler pipeline.

13. Canonical Projections

Projections define derived views.

Examples:

PCB Netlist
BOM
Assembly Drawing
Pin Map
Purchase Order

Canonical projections describe intent.

They do not generate output.

14. Canonical Metadata

Metadata contains descriptive information.

Examples:

Author
Revision
Supplier
Material
Lifecycle State

Metadata must not affect semantics unless explicitly marked semantic.

15. Pathway Expansion

One of the primary jobs of canonicalization is pathway generation.

Given:

Controller001.PWM
    ->
Motor001.PWM

Canonicalization creates:

Node Pathway
Interface Pathway
Signal Pathway
Dependency Pathway

These become graph traversal routes.

16. Memory Exposure

Canonicalization may expose memory ownership.

Especially for firmware targets.

Example:

DistanceSensor001.Range

may become:

Type:
Unsigned Integer

Bits:
16

Units:
Millimeters

Representation:
uint16_mm

Plugins may additionally expose:

Memory Address
Memory Segment
Access Rights
Thread Ownership

This supports:

race-condition detection
memory visualization
embedded debugging
17. Deterministic Ordering

Canonical objects are sorted.

Order:

Nodes
Interfaces
Edges
Quantities
Rules
Projections
Metadata
Aliases
Pathways

Within each group:

Sort by Canonical ID

Source ordering must not affect output.

18. Diagnostics

Canonicalization may produce:

Info
Warning
Error
Fatal

Examples:

Alias unresolved

Circular alias

Invalid pathway

Unit mismatch

Cross-domain ambiguity

Duplicate semantic identity

Canonicalization must fail on Fatal errors.

19. Canonical Hash

Canonical output produces a semantic hash.

canonical_hash =
SHA256(canonical_json)

Equivalent meaning must produce identical hashes.

Different meaning must produce different hashes.

20. Plugin Participation

Plugins may provide:

Type inference

Unit normalization

Alias expansion

Pathway generation

Domain validation

Memory mapping

Projection templates

Plugins may not introduce non-deterministic behavior.

21. Relationship to Graph

Canonical answers:

What does the system mean?

Graph answers:

How is the system connected?

Canonical provides:

Identity
Aliases
Normalized values
Resolved references
Pathways

Graph provides:

Traversal
Queries
Dependency analysis
Impact analysis
Optimization
Visualization
22. Summary

The Canonical layer is the semantic truth layer of YSL.

It converts domain-specific meaning into a stable representation built from nine universal primitives:

Node
Interface
Edge
Quantity
Rule
Projection
Metadata
Alias
Pathway

By the time a program leaves Canonical:

all references are resolved
all aliases are expanded
all quantities are normalized
all pathways are exposed
all identities are stable
all meaning is deterministic

The Semantic Graph is then generated from this canonical truth.