# SEMANTIC_ANALYSIS.md

## Yggdrasil Semantic Language (YSL)

## Semantic Analysis Specification

### Version 0.1

---

# 1. Purpose

Semantic Analysis is the validation stage between Canonical Normalization and Semantic Graph generation.

The parser verifies syntax.

The AST verifies structure.

The IR verifies representation.

The Canonical Model verifies consistency.

Semantic Analysis verifies meaning.

Its purpose is to ensure that every object, relationship, quantity, rule, and projection is logically valid before graph generation or code generation occurs.

Semantic Analysis answers the question:

> "Does this model make sense?"

---

# 2. Position in the Compiler Pipeline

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
Semantic Analysis
  ↓
Semantic Graph
  ↓
Projection Engines
```

Semantic Analysis is the final validation layer before graph creation.

No projection may execute until semantic analysis succeeds.

---

# 3. Responsibilities

Semantic Analysis performs:

1. Type validation
2. Unit validation
3. Interface validation
4. Domain validation
5. Rule validation
6. Dependency validation
7. Namespace validation
8. Reference validation
9. Circular dependency detection
10. Safety validation
11. Projection validation
12. Memory validation
13. Plugin contract validation

---

# 4. Semantic Model

The semantic analyzer operates on Canonical Objects.

Every object contains:

```yaml
id:
type:
domain:
interfaces:
properties:
metadata:
```

The analyzer never examines source code directly.

All analysis occurs against the canonical representation.

---

# 5. Validation Categories

## Type Validation

Ensures assigned values are compatible.

Valid:

```ysl
Motor001.Speed = 500 rpm
```

Valid:

```ysl
Motor001.Enabled = True
```

Invalid:

```ysl
Motor001.Speed = "Blue"
```

Error:

```text
TypeMismatch
Expected: Quantity
Received: String
```

---

## Quantity Validation

Ensures units are compatible.

Valid:

```ysl
DistanceSensor001.Range = 300 mm
```

Valid:

```ysl
DistanceSensor001.Range = 0.3 m
```

Invalid:

```ysl
DistanceSensor001.Range = 300 kg
```

Error:

```text
UnitMismatch
Expected: Length
Received: Mass
```

---

## Range Validation

Checks values against limits.

Example:

```ysl
Servo001.Angle = 270 deg
```

If servo supports:

```text
0-180 deg
```

Error:

```text
OutOfRange
Servo001.Angle
```

---

# 6. Interface Validation

Interfaces must exist.

Valid:

```ysl
ESP32.GPIO18 -> MotorDriver.PWMA
```

Invalid:

```ysl
ESP32.GPIO99 -> MotorDriver.PWMA
```

Error:

```text
InterfaceNotFound
ESP32.GPIO99
```

---

# 7. Direction Validation

Interfaces must connect in legal directions.

Example:

Valid:

```text
Output → Input
```

Invalid:

```text
Output → Output
```

Error:

```text
InvalidDirection
```

---

# 8. Edge Validation

Edges must connect compatible interfaces.

Example:

Valid:

```text
Voltage → Voltage
```

Invalid:

```text
Voltage → GeometryFace
```

Error:

```text
IncompatibleEdge
```

---

# 9. Domain Validation

Cross-domain relationships require valid contracts.

Valid:

```ysl
Motor001.Speed
    Drives Joint001.AngularVelocity
```

Electronics → Kinematics

Allowed.

---

Invalid:

```ysl
PurchaseOrder001
    Drives VoltageRail001
```

ERP → Electronics

No valid contract.

Error:

```text
InvalidDomainConnection
```

---

# 10. Namespace Validation

All identifiers must be unique.

Valid:

```ysl
Motor001
Motor002
```

Invalid:

```ysl
Motor001
Motor001
```

Error:

```text
DuplicateIdentifier
Motor001
```

---

# 11. Reference Validation

Every reference must resolve.

Valid:

```ysl
DependsOn:
    Sensor001
```

Invalid:

```ysl
DependsOn:
    Sensor999
```

Error:

```text
UnresolvedReference
Sensor999
```

---

# 12. Circular Dependency Detection

The analyzer detects dependency loops.

Valid:

```text
A → B → C
```

Invalid:

```text
A → B → C → A
```

Error:

```text
CircularDependency
```

---

# 13. Rule Validation

Rules must evaluate to legal expressions.

Valid:

```ysl
When
    DistanceSensor001.Range < 300 mm
Then
    Motor001.Speed = 0 rpm
```

Invalid:

```ysl
When
    Motor001
Then
    LED001 = ON
```

Error:

```text
InvalidCondition
```

---

# 14. Rule Reachability

Rules that can never execute are warnings.

Example:

```ysl
When
    Temperature > 100
    &&
    Temperature < 0
Then
    Alarm = True
```

Produces:

```text
UnreachableRuleWarning
```

---

# 15. Projection Validation

Every projection must have sufficient information.

Example:

```ysl
Project Firmware
```

Requires:

```text
Target MCU
Clock
IO Mapping
```

Missing fields:

```text
ProjectionIncomplete
```

---

# 16. Dependency Analysis

Builds a dependency graph.

Example:

```text
Battery001
  ↓
Regulator001
  ↓
MCU001
  ↓
MotorDriver001
```

Dependencies become graph edges.

The dependency graph is later used for:

* scheduling
* simulation
* compilation
* optimization

---

# 17. Plugin Validation

Plugins must satisfy contracts.

Required:

```yaml
name:
version:
domain:
schema:
```

Required functions:

```yaml
validate()
normalize()
project()
```

Missing functions:

```text
PluginContractViolation
```

---

# 18. Memory Validation

For low-level targets the analyzer validates memory allocations.

Example:

```ysl
Allocate MotorBuffer
    Size = 512 bytes
```

Checks:

* overlaps
* alignment
* ownership
* visibility
* access permissions

Errors:

```text
MemoryOverlap
MemoryAlignmentViolation
InvalidAccess
```

---

# 19. Alias Validation

Aliases must resolve deterministically.

Example:

```ysl
DistanceSensor001 = DS001
```

Valid.

Invalid:

```ysl
DistanceSensor001 = DS001
DriveSystem001 = DS001
```

Error:

```text
AliasCollision
```

---

# 20. Unit System Validation

All units normalize into canonical units.

Example:

```ysl
12 in
304.8 mm
0.3048 m
```

Normalize to:

```text
304.8 mm
```

The analyzer verifies conversions are legal.

---

# 21. Safety Analysis

Domain plugins may define safety rules.

Example:

Electronics:

```text
Power Rail Short Circuit
```

Firmware:

```text
Uninitialized Variable
```

Kinematics:

```text
Joint Limit Exceeded
```

ERP:

```text
Missing Approval Gate
```

Violations produce errors or warnings.

---

# 22. Live IDE Analysis

The semantic analyzer is intended to run continuously.

As a user edits:

```ysl
DistanceSensor001.Range < 300 mm
```

The IDE updates:

```text
Type
Units
Source
Dependencies
Memory
Graph
Rule State
Warnings
```

in real time.

---

# 23. Semantic Diagnostics

Diagnostics have levels.

## Info

Non-critical observations.

Example:

```text
UnusedNode
```

---

## Warning

Potential problems.

Example:

```text
UnreachableRule
```

---

## Error

Compilation blocked.

Example:

```text
TypeMismatch
```

---

## Fatal

Graph generation impossible.

Example:

```text
CanonicalCorruption
```

---

# 24. Analysis Output

Successful analysis produces:

```yaml
validated_nodes:
validated_interfaces:
validated_edges:
validated_quantities:
validated_rules:
validated_projections:
diagnostics:
```

Output is deterministic.

Identical inputs always produce identical analysis results.

---

# 25. Design Philosophy

Semantic Analysis exists to protect meaning.

A syntactically valid model is not necessarily a correct model.

The Semantic Analyzer ensures:

* Names resolve.
* Types match.
* Units agree.
* Interfaces connect correctly.
* Domains remain consistent.
* Rules are meaningful.
* Memory is safe.
* Projections are possible.

Only after semantic validation succeeds may a model become a Semantic Graph.

The Semantic Graph is trusted because Semantic Analysis has already verified that the model is logically coherent.
