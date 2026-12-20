# 007 Compiler Pipeline Specification

## 1. Purpose

The YSL Compiler Pipeline defines the deterministic transformation of human-authored YSL source into a validated semantic graph.

The pipeline exists to:

* Preserve human meaning.
* Produce deterministic outputs.
* Validate structural correctness.
* Validate semantic correctness.
* Build a domain-neutral graph representation.
* Support multiple downstream backends.
* Maintain complete source traceability.

The compiler does not exist primarily to generate code.

The compiler exists to transform human intent into machine-verifiable semantic structure.

```text
YSL Source
    ↓
Parser
    ↓
AST
    ↓
IR
    ↓
Semantic Analysis
    ↓
Canonical Model
    ↓
Semantic Graph
```

The semantic graph is the authoritative representation of truth.

Everything downstream is derived from the graph.

---

# 2. Design Principles

The compiler must be:

1. Deterministic
2. Explainable
3. Traceable
4. Domain-neutral
5. Testable
6. Meaning-preserving
7. Plugin-extensible

The compiler must never silently alter user intent.

---

# 3. Pipeline Overview

## Stage 1 — Source Loading

Input:

```text
*.ysl
```

Responsibilities:

* Read source files.
* Preserve source locations.
* Normalize line endings.
* Resolve imports.
* Build source document set.

Output:

```python
SourceDocument
```

---

## Stage 2 — Parsing

Input:

```text
SourceDocument
```

Output:

```python
AstDocument
```

Responsibilities:

* Lex tokens.
* Parse grammar.
* Construct AST.
* Preserve source positions.
* Preserve user ordering.

The parser performs no semantic validation.

The parser only verifies syntax.

---

## Stage 3 — AST Validation

Responsibilities:

* Verify grammar correctness.
* Verify node structure.
* Verify nesting rules.
* Verify required fields.

Examples:

Valid:

```ysl
Motor001:Motor
```

Invalid:

```ysl
:Motor
```

AST validation does not resolve references.

---

## Stage 4 — IR Lowering

The AST is transformed into a compiler-friendly Intermediate Representation.

Output:

```python
IrDocument
```

Responsibilities:

* Flatten syntax.
* Normalize constructs.
* Preserve source references.
* Preserve unresolved references.
* Preserve domain ownership.

The IR should be easy for machines to process.

The IR should not yet be fully resolved.

---

## Stage 5 — Semantic Analysis

This stage performs semantic understanding.

Output:

```python
AnalyzedIrDocument
```

Responsibilities:

### Reference Resolution

Resolve:

```ysl
gpio18 -> driver.pwmA
```

into:

```text
controller.gpio18
    ->
driver.pwmA
```

when deterministic.

---

### Alias Resolution

Resolve:

```ysl
DS001
```

to:

```text
DistanceSensor001
```

using canonical aliases.

---

### Type Validation

Verify:

```ysl
Voltage
```

cannot connect directly to:

```ysl
PurchaseOrder
```

unless a valid domain bridge exists.

---

### Quantity Validation

Verify:

```ysl
300 mm
```

is compatible with:

```ysl
Distance
```

and not:

```ysl
Temperature
```

---

### Rule Validation

Verify:

```ysl
When
    DistanceSensor001.range <= 300 mm
```

references valid objects.

---

### Domain Validation

Invoke domain plugins.

Examples:

* Electronics validation
* CAD validation
* Firmware validation
* ERP validation
* PDM validation

---

### Dependency Analysis

Build dependency maps.

Examples:

```text
DistanceSensor001
    ↓
MotorController001
    ↓
CruiseControl001
```

---

### Race Condition Analysis

Where applicable:

* Shared memory access
* Concurrent state modification
* Event conflicts

The compiler should identify hazards before backend generation.

---

### Memory Mapping Analysis

Optional plugin stage.

May expose:

```text
Representation:
Unsigned Integer, 16 bits

Storage:
0x0014

Consumers:
3

Writers:
1
```

This information becomes available to IDE tooling.

---

# 6. Canonicalization

Input:

```python
AnalyzedIrDocument
```

Output:

```python
CanonicalDocument
```

Purpose:

Create one deterministic representation.

Responsibilities:

* Canonical IDs
* Canonical paths
* Canonical quantities
* Canonical naming
* Canonical references
* Canonical units

Example:

```ysl
DS001
DistanceSensor001
```

becomes:

```text
DistanceSensor001
```

throughout the system.

There must be exactly one canonical representation.

---

# 7. Canonical Validation

Responsibilities:

* Verify uniqueness.
* Verify graph readiness.
* Verify stable identifiers.
* Verify resolved references.

Failures here stop compilation.

---

# 8. Semantic Graph Construction

Input:

```python
CanonicalDocument
```

Output:

```python
SemanticGraph
```

The graph becomes the source of truth.

---

## Graph Contents

The graph consists only of universal primitives:

```text
Node
Interface
Edge
Quantity
Rule
Projection
Metadata
```

Domain concepts are projections onto these primitives.

Examples:

```text
Motor
    → Node

Pin
    → Interface

Net
    → Edge

Voltage
    → Quantity
```

---

# 9. Graph Validation

Responsibilities:

* Verify graph integrity.
* Verify edge validity.
* Verify ownership.
* Verify projections.
* Verify metadata integrity.

The graph must be self-consistent.

---

# 10. Backend Generation

Backend generation is NOT compilation.

Compilation ends at the semantic graph.

Backends consume the graph.

Examples:

```text
Semantic Graph
        ↓
     Backend
```

Possible backends:

```text
C
C++
Rust
Zig
Python
Verilog
VHDL
PLC
JSON
SQL
REST
CAD
ERP
PDM
Simulation
Documentation
```

Backends must not modify graph truth.

---

# 11. Optimization

Optimization belongs to the backend.

Never to the semantic graph.

Example:

```text
Semantic Graph
      ↓
Backend IR
      ↓
Optimization
      ↓
Target Artifact
```

This preserves meaning.

Optimization may remove instructions.

Optimization must never remove semantic intent.

---

# 12. IDE Integration

The compiler should support incremental compilation.

```text
Source
    ↓
Incremental Parse
    ↓
Incremental Graph
    ↓
IDE Views
```

The IDE may continuously display:

```text
Type
Units
Dependencies
Aliases
Representations
Memory
Update Rates
Consumers
Producers
Warnings
```

while the user edits source.

The graph should update live.

---

# 13. Diagnostics

Every stage may emit diagnostics.

Levels:

```text
INFO
WARNING
ERROR
FATAL
```

Required fields:

```python
Diagnostic(
    code,
    message,
    severity,
    path,
    line,
    column,
    stage
)
```

Example:

```text
ERROR YSL-SEM-001

Unresolved reference:
driver.pwmA

motor_control.ysl
Line 42
Column 18
```

Diagnostics must be deterministic.

---

# 14. Plugin Hooks

Plugins may execute at:

```text
after_parse
after_ast_validation
after_ir_lowering
during_semantic_analysis
after_canonicalization
after_graph_build
```

Plugins may:

* Validate
* Analyze
* Infer
* Project

Plugins may not:

* Change source text
* Modify primitive definitions
* Break determinism

---

# 15. Traceability

Every object must maintain source lineage.

Example:

```python
SourceTrace(
    file="motor_control.ysl",
    line=42,
    column=18
)
```

A graph node should always be traceable back to the originating source.

---

# 16. Determinism Requirements

Identical source must produce:

* Identical AST
* Identical IR
* Identical Canonical Model
* Identical Graph
* Identical Diagnostics

Determinism is mandatory.

---

# 17. Recommended Compiler Structure

```text
src/ysl/compiler/

    pipeline.py
    diagnostics.py
    result.py

    parser/
    ast/
    ir/
    semantic/
    canonical/
    graph/
```

Target:

```text
< 500 lines per module
```

with extensive testing.

---

# 18. Test Requirements

tests/test_compiler_pipeline.py

Must verify:

1. Successful compilation.
2. Syntax failures.
3. AST failures.
4. IR failures.
5. Semantic failures.
6. Canonical failures.
7. Graph validation failures.
8. Stable identifiers.
9. Stable diagnostics.
10. Stable graph generation.
11. Plugin validation.
12. Alias resolution.
13. Reference resolution.
14. Quantity validation.
15. Dependency analysis.
16. Race-condition detection.

---

# 19. Summary

The YSL Compiler Pipeline transforms human-authored source into a deterministic semantic graph.

Compilation ends at the semantic graph.

The semantic graph is truth.

Backends, simulations, firmware generators, CAD exporters, ERP systems, and documentation tools are all consumers of that truth.

Meaning is preserved throughout the pipeline.

Optimization occurs only after truth has been established.
