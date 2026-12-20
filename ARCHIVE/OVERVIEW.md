# 000 — YSL Overview

## 1. Purpose

YSL is the human-authored source language for Yggdrasil Systems. Its purpose is to allow humans to describe interconnected systems using clear, deterministic, and meaningful language.

YSL is designed to bridge the gap between domain experts and software systems by expressing intent in a form that remains understandable without requiring a computer science degree.

A YSL file describes meaning first. It is written by humans, parsed by machines, and compiled into a semantic graph.

> YSL source is not the final truth of the system. The semantic graph is truth.

```text
YSL Source
   ↓
Parser
   ↓
AST
   ↓
IR
   ↓
Canonical Form
   ↓
Semantic Graph
```

Every stage exists to preserve meaning while increasing determinism.

---

## 2. Core Idea

YSL is built around a small set of universal primitives.

```text
Node
Interface
Edge
Quantity
Rule
Projection
Metadata
```

Every supported domain derives from these primitives.

Examples:

```text
Electronics:
  Microcontroller -> Node
  Pin             -> Interface
  Net             -> Edge

CAD:
  Part            -> Node
  Face            -> Interface
  Constraint      -> Edge

Kinematics:
  Joint           -> Node
  Axis            -> Interface
  Link            -> Edge

PDM:
  Artifact        -> Node
  State           -> Node
  Gate            -> Edge

ERP:
  Department      -> Node
  Role            -> Interface
  Workflow        -> Edge
```

The goal is not to create a different language for every discipline. The goal is to create one semantic foundation capable of representing many disciplines through domain plugins.

---

## 3. Design Principles

YSL must be:

1. Meaning first.
2. Human readable.
3. Machine deterministic.
4. Small at the core.
5. Extensible through plugins.
6. Explicit across domains.
7. Safely inferable within domains.
8. Stable under formatting changes.
9. Easy to inspect.
10. Easy to test.
11. Friendly to junior engineers.
12. Friendly to expert users.
13. Suitable for code generation.
14. Suitable for graph analysis.
15. Suitable for long-term system memory.

---

## 4. Visibility Philosophy

Traditional software systems frequently hide critical implementation details behind layers of abstraction. YSL takes the opposite approach.

> Abstraction should simplify complexity, not conceal it.

The system should expose information whenever doing so improves understanding, validation, debugging, education, or safety.

Examples include:

```text
Data Flow
Execution Flow
Signal Paths
Dependency Chains
Memory Allocation
Ownership
Generated Code
Cross-Domain Relationships
Race Conditions
Hardware Mapping
Workflow Dependencies
```

Every artifact should be traceable. Users should always be able to answer:

```text
Where did this come from?
Where does it go?
Why does it exist?
What depends on it?
What generated it?
```

Nothing should become a black box.

---

## 5. System Boundary

YSL source is an input format. It is:

- Not the database.
- Not the runtime.
- Not the graph.
- Not the UI.
- Not the plugin system itself.

YSL source feeds the compiler pipeline. The compiler pipeline produces a validated semantic graph.

Other systems may use that graph for:

```text
Simulation
Visualization
Code Generation
Firmware Generation
CAD Projection
ERP Workflows
PDM Workflows
Validation
Documentation
AI Assistance
Knowledge Retention
```

---

## 6. Repository Structure

```text
ysl/
├─ specs/
│  ├─ 000_overview.md
│  ├─ 001_core_model.md
│  ├─ 002_source_syntax.md
│  ├─ 003_ast.md
│  ├─ 004_ir.md
│  ├─ 005_canonical.md
│  ├─ 006_graph.md
│  ├─ 007_compiler_pipeline.md
│  ├─ 008_plugin_contract.md
│  └─ domains/
│     ├─ electronics.md
│     ├─ cad.md
│     ├─ kinematics.md
│     ├─ firmware.md
│     ├─ erp.md
│     ├─ pdm.md
│     └─ metadata.md
├─ src/
│  └─ ysl/
│     ├─ ast/
│     ├─ parser/
│     ├─ ir/
│     ├─ canonical/
│     ├─ graph/
│     └─ compiler/
└─ tests/
   ├─ test_ast.py
   ├─ test_parser.py
   ├─ test_ir.py
   ├─ test_canonical.py
   ├─ test_graph.py
   └─ test_compiler_pipeline.py
```

---

## 7. Compiler Pipeline

### 7.1 Source

Source is the human-authored representation.

Example:

```ysl
controller:esp32

Wire
    gpio18 -> driver.pwmA
    gpio19 -> driver.pwmB
    gpio20 -> driver.pwmC
```

Source should prioritize meaning over implementation details.

---

### 7.2 Parser

The parser converts source into structured syntax.

The parser preserves:

```text
File
Line
Column
Source Span
Comments
Formatting Context
```

for diagnostics and traceability.

---

### 7.3 AST

The AST represents the structure written by the user.

The AST answers:

```text
What was written?
Where was it written?
How was it organized?
```

---

### 7.4 IR

The IR represents semantic meaning.

The IR answers:

```text
What entities exist?
What relationships exist?
What quantities exist?
What rules exist?
```

---

### 7.5 Canonical Form

Canonical form removes ambiguity.

It normalizes:

```text
Names
References
Ordering
Defaults
Inference Results
Plugin Expansions
```

Canonical form ensures identical meaning produces identical output.

---

### 7.6 Semantic Graph

The semantic graph is the system of truth.

The graph contains:

```text
Nodes
Interfaces
Edges
Quantities
Rules
Projections
Metadata
```

The graph answers:

```text
What exists?
How is it connected?
What depends on it?
What does it affect?
Why does it exist?
```

The graph must support complete bidirectional traversal.

Every object should expose:

```text
Upstream Dependencies
Downstream Dependencies
Data Lineage
Execution Lineage
Generated Artifact Lineage
Cross-Domain Relationships
```

> The graph is not simply storage. The graph is explainable system memory.

---

## 8. Memory Philosophy

Most programming languages treat memory as an implementation detail. YSL treats memory as a first-class observable resource.

Users should be able to work at multiple visibility levels.

### Level 0 — Semantic

The user describes intent.

```ysl
DistanceSensor001.Range
```

No memory details are required.

### Level 1 — Representation

The system exposes storage representation.

Example:

```text
Representation:
    Unsigned Integer
    16 Bits
    Units: Millimeters
```

### Level 2 — Allocation

The system exposes allocation information.

Example:

```text
Storage Class:
    Static

Address:
    0x20000018

Size:
    2 Bytes
```

### Level 3 — Explicit Placement

Advanced users may specify placement.

Example:

```ysl
Allocate DistanceSensor001.Range
    Region = FastRAM
```

### Level 4 — Memory Graph

The IDE may expose memory visually.

```text
Variable
  ↓
Memory Region
  ↓
Address
  ↓
Consumers
```

This allows inspection of:

```text
Ownership
Contention
Duplication
Optimization Opportunities
Race Conditions
```

> The goal is not optimization alone. The goal is understandable optimization.

---

## 9. Representation and Alias Philosophy

Traditional programming languages often expose implementation aliases before meaning.

Examples:

```text
u8
u16
i32
f32
uint16_t
```

These representations are compact but frequently obscure meaning.

YSL prefers meaning-first representations.

Preferred:

```text
Unsigned Integer
16 Bits
Units: Millimeters
```

instead of:

```text
uint16
```

Preferred:

```text
Distance
Stored As:
    Unsigned Integer
    16 Bits
```

instead of:

```text
uint16_t range_mm
```

Aliases may exist for:

```text
Code Generation
Compiler Targets
Foreign Interfaces
Legacy Compatibility
```

However aliases should never replace meaning.

> Meaning comes first. Aliases come second.

---

## 10. Domains

Domains are plugin-defined semantic layers. The core language remains intentionally small.

Initial domains:

```text
electronics
cad
kinematics
firmware
erp
pdm
metadata
```

Domains may define:

```text
Node Types
Interface Types
Edge Types
Quantity Types
Rule Types
Projection Types
Metadata Types
Validation Rules
Inference Rules
Export Targets
```

---

## 11. Explicit and Inferred Meaning

YSL prefers explicit meaning across domains.

Example:

```ysl
DistanceSensor001.Range
    -> MotorController001.Input
```

Cross-domain relationships should be obvious and traceable. Within a domain, safe inference is allowed.

Example:

```ysl
MCU001.D3
```

A plugin may infer board-specific details.

All inference must be recorded. All inference must remain inspectable.

Validation warnings should be produced whenever inference introduces uncertainty.

---

## 12. Testing Philosophy

Every stage of the pipeline must be independently testable.

Tests must verify:

```text
Parser Integrity
AST Integrity
IR Integrity
Canonical Integrity
Graph Integrity
Pipeline Integrity
Plugin Integrity
```

Both success and failure cases should be validated. The system must be able to explain why validation failed.

---

## 13. Implementation Philosophy

The codebase should remain:

```text
Small
Modular
Readable
Observable
Deterministic
```

Individual modules should ideally remain under 500 lines. Comments should explain intent rather than restating code.

A junior engineer should be able to follow data flow from source text to semantic graph without needing advanced compiler knowledge.

---

## 14. Long-Term Goal

YSL is the semantic foundation of Yggdrasil Systems.

The long-term vision is a unified semantic environment where:

```text
Electronics
Firmware
CAD
Kinematics
ERP
PDM
Metadata
```

all coexist within a single graph.

The same graph should support:

```text
Human Authoring
Visual Editing
Simulation
Validation
Documentation
Code Generation
Firmware Generation
BOM Generation
ERP Integration
PDM Integration
AI Assistance
Long-Term Knowledge Retention
```

The system should eventually provide a live semantic graph capable of visualizing:

```text
Execution Flow
Data Flow
Signal Flow
Dependency Chains
Memory Allocation
Race Conditions
Generated Artifacts
Hardware Mapping
Cross-Domain Relationships
```

in real time while source is being authored.

YSL begins as a source language. It becomes useful when it compiles into a trusted semantic graph.

> That semantic graph is the backbone of Yggdrasil Systems.

---

## 15. Governance, License, and Organization

YSL is intended to be an open knowledge language in the same tradition as Python, Linux, and other long-lived community-driven technical projects.

The purpose of YSL is to provide an engineering language that is:

```text
Understandable
Predictable
Observable
Portable
Extensible
Educational
Professionally Useful
```

YSL exists to make engineering systems easier to understand, communicate, validate, and maintain. The project is intended to outlive any individual contributor, company, sponsor, or generation of technology.

### 15.1 YSL Foundation

The stewardship of YSL shall be managed by the YSL Foundation.

The YSL Foundation is intended to operate as a United States 501(c)(3) nonprofit organization whose mission is to:

```text
Protect the language specification
Maintain canonical implementations
Guide long-term development
Support educational initiatives
Preserve open access to the language
Promote interoperability between domains
```

The Foundation serves as a steward rather than an owner. The language belongs to its users and contributors.

### 15.2 Open Specification

The YSL specification shall remain publicly available. Core specifications, reference documentation, and canonical definitions must be accessible without payment, subscription, or proprietary licensing requirements.

The purpose of YSL is to expand engineering literacy rather than restrict access to knowledge.

### 15.3 Open Implementation

Reference implementations of YSL should be distributed under a recognized open-source license approved by the Foundation.

The preferred direction is a strong copyleft model to ensure improvements remain available to the broader community.

Potential licenses include:

```text
GNU GPL v3
GNU LGPL
Other Foundation-approved open licenses
```

The exact implementation license may evolve over time, but the guiding principle remains unchanged:

> Improvements to the core language should benefit the community.

### 15.4 Vendor Neutrality

No company, government, educational institution, or commercial entity shall control the language specification.

Organizations may build commercial products, services, plugins, tooling, training, or integrations around YSL. However, no organization may claim ownership of the language itself.

The Foundation shall remain vendor neutral and technology neutral whenever practical.

### 15.5 Core Language Protection

The core semantic model:

```text
Node
Interface
Edge
Quantity
Rule
Projection
Metadata
```

shall remain open and publicly documented.

Likewise, the canonical graph model, compiler pipeline, and language specifications shall remain openly available.

YSL is not proprietary and is not intended to become proprietary. Commercial activity is encouraged around the ecosystem.

The language itself remains a shared public resource.

### 15.6 Educational Mission

A central goal of YSL is education.

> If an engineer, technician, student, manager, machinist, electrician, or operator cannot reasonably understand what a system is doing, the system has failed its purpose.

YSL seeks to reduce unnecessary complexity and replace opaque representations with meaningful representations whenever practical.

The project exists not only to build software, but to transfer knowledge.

### 15.7 Long-Term Stewardship

The success of YSL should not be measured solely by adoption. It should also be measured by:

```text
Knowledge Preservation
Educational Impact
System Transparency
Cross-Disciplinary Communication
Long-Term Maintainability
Community Participation
```

The Foundation's responsibility is to preserve these principles for future generations of engineers. YSL is intended to remain open, inspectable, and community-governed for decades to come.
