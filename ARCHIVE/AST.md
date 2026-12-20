# 003_ast.md

# YSL v0.1 AST Specification

## 1. Purpose

The Abstract Syntax Tree (AST) is the first structured representation of a YSL source file.

The AST is produced by the parser and preserves the authored structure of the source.

The AST exists for three purposes:

1. Compiler processing.
2. IDE tooling.
3. Source traceability.

The AST records exactly what the engineer wrote.

It does not determine what is true.

Truth belongs to the Semantic Graph.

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
Semantic Graph
```

---

# 2. Core Principle

The AST must preserve:

* Structure
* Hierarchy
* Source locations
* Comments
* Domain context
* User intent

The AST must never:

* Infer relationships
* Resolve references
* Allocate memory
* Normalize units
* Generate graph truth

Those actions occur later.

---

# 3. Design Requirements

The AST must be:

1. Deterministic
2. Human readable
3. Machine readable
4. Domain independent
5. IDE friendly
6. Round-trip safe
7. Source traceable

Round-trip safe means:

```text
Source
  → AST
  → Source

must produce equivalent output.
```

---

# 4. Root Object

Every source file produces:

```text
AstFile
```

```text
AstFile
├─ path
├─ version
├─ imports
├─ declarations
├─ comments
├─ diagnostics
└─ span
```

---

# 5. Source Span

Every AST object MUST preserve source location.

```text
SourceSpan
├─ file
├─ line_start
├─ column_start
├─ line_end
└─ column_end
```

Example:

```text
electronics.ysl
line 44
column 12
```

The IDE uses this information for:

* Error reporting
* Graph highlighting
* Memory visualization
* Refactoring

---

# 6. AST Base Object

All AST objects inherit:

```text
AstNode
├─ id
├─ kind
├─ span
├─ comments
└─ attributes
```

Where:

```text
id
```

is local AST identity only.

Not canonical identity.

---

# 7. Declaration Categories

YSL supports seven primitives.

```text
Node
Interface
Edge
Quantity
Rule
Projection
Metadata
```

AST declarations mirror these primitives.

```text
AstNodeDecl
AstInterfaceDecl
AstEdgeDecl
AstQuantityDecl
AstRuleDecl
AstProjectionDecl
AstMetadataDecl
```

---

# 8. Node Declaration

Represents authored entities.

Example:

```ysl
Motor001: BLDCMotor
```

AST:

```text
AstNodeDecl
├─ name
├─ type_name
├─ body
├─ domain
└─ span
```

No validation occurs here.

The parser records only.

---

# 9. Interface Declaration

Interfaces represent connection points.

Examples:

```ysl
PWM_A
GPIO18
AxisX
Face001
```

AST:

```text
AstInterfaceDecl
├─ name
├─ type_name
├─ parent
├─ body
└─ span
```

---

# 10. Edge Declaration

Represents authored relationships.

Example:

```ysl
controller.D3 -> driver.PWMA
```

AST:

```text
AstEdgeDecl
├─ left
├─ operator
├─ right
├─ edge_context
└─ span
```

Example operators:

```text
->
=>
<=>
```

The parser stores the operator exactly as written.

---

# 11. Reference Expressions

References remain unresolved.

Example:

```ysl
controller.D3
```

AST:

```text
AstReference
├─ parts
├─ raw_text
└─ span
```

Example:

```text
["controller","D3"]
```

No lookup occurs.

---

# 12. Quantity Expressions

Example:

```ysl
Voltage = 5 V
```

AST:

```text
AstQuantity
├─ value
├─ unit
├─ raw_text
└─ span
```

No unit conversion occurs.

---

# 13. Rule Expressions

Example:

```ysl
When
    DistanceSensor001.Range <= 300 mm
Then
    Led001 = ON
```

AST:

```text
AstRuleDecl
├─ trigger
├─ conditions
├─ actions
└─ span
```

The AST stores structure only.

Rules are not executed.

---

# 14. Projection Declarations

Example:

```ysl
Projection PCB
```

AST:

```text
AstProjectionDecl
├─ name
├─ target
└─ span
```

Examples:

```text
PCB
Firmware
BOM
ERP
Simulation
Documentation
```

---

# 15. Metadata

Example:

```ysl
Metadata
    Author = "Michael"
```

AST:

```text
AstMetadataDecl
├─ entries
└─ span
```

---

# 16. Import Statements

Example:

```ysl
Import Electronics
Import Firmware
```

AST:

```text
AstImportDecl
├─ module
└─ span
```

Imports remain unresolved until IR.

---

# 17. Comments

Comments are first-class AST citizens.

Single line:

```ysl
// Motor driver
```

Block:

```ysl
/*
Motor driver section
*/
```

AST:

```text
AstComment
├─ text
├─ style
└─ span
```

Where:

```text
style
```

is:

```text
line
block
```

The IDE may display comments in graph views.

Comments must not be discarded.

---

# 18. Alias Definitions

Future versions may expose aliases.

Example:

```ysl
Alias Distance = DistanceSensor001.Range
```

AST:

```text
AstAliasDecl
├─ name
├─ target
└─ span
```

No resolution occurs.

---

# 19. Memory Hints

YSL supports explicit memory visibility.

Example:

```ysl
MemoryHint
    DistanceSensor001.Range
```

AST:

```text
AstMemoryHint
├─ reference
└─ span
```

The AST stores hints only.

Memory allocation belongs to plugins.

---

# 20. Domain Context Blocks

Example:

```ysl
Wire
    controller.D3 -> driver.PWMA
```

AST:

```text
AstEdgeContext
├─ name
├─ edges
└─ span
```

Examples:

```text
Wire
Constraint
Signal
Flow
Dependency
Ownership
```

Meaning is determined later.

---

# 21. Diagnostics

Recoverable parser errors are stored.

```text
AstDiagnostic
├─ severity
├─ code
├─ message
├─ hint
└─ span
```

Severity:

```text
Info
Warning
Error
Fatal
```

---

# 22. IDE Requirements

The AST must support live IDE updates.

The IDE should be able to build:

* Tree views
* Graph previews
* Dependency maps
* Alias views
* Memory views
* Rule previews

directly from the AST.

The IDE should never need to re-read source files.

---

# 23. AST Must Not

The AST must never:

* Validate plugins
* Resolve references
* Allocate memory
* Assign addresses
* Build graph truth
* Infer interfaces
* Infer edges
* Infer quantities
* Normalize units
* Execute rules

---

# 24. Suggested Package Layout

```text
src/ysl/ast/

├─ __init__.py
├─ spans.py
├─ diagnostics.py
├─ comments.py
├─ references.py
├─ expressions.py
├─ declarations.py
└─ file.py
```

Target:

```text
<500 lines per module
```

---

# 25. Required Tests

```text
test_ast.py
```

Must verify:

1. Node creation
2. Interface creation
3. Edge creation
4. Quantity creation
5. Rule creation
6. Metadata creation
7. Comment preservation
8. Import preservation
9. Alias preservation
10. Source spans
11. Diagnostics
12. Round-trip serialization

---

# 26. Final Rule

The AST is a faithful record of authorship.

The Semantic Graph is the record of truth.

The AST must preserve what the engineer wrote.

The Graph must preserve what the system knows.