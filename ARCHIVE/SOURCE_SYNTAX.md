# 002 — Source Syntax

## 1. Purpose

YSL Source is the human-authored representation of a semantic graph.

Its purpose is to describe real-world systems using a readable, deterministic language that can be transformed into semantic structures, domain models, visual graphs, simulations, documentation, software, firmware, workflows, and other projections.

YSL source is not the system of truth.

The semantic graph is the system of truth.

Source exists so humans can author, review, version, audit, and reason about the graph.

---

## 2. Core Principle

A YSL file should be understandable by:

1. A domain expert.
2. A junior engineer.
3. An AI agent.
4. A compiler.

without requiring knowledge of compiler theory, memory allocation, machine architecture, or implementation details.

Meaning comes before implementation.

Semantic intent comes before optimization.

Human readability comes before brevity.

Inspectability comes before abstraction.

---

## 3. Digital Fraternal Twins

Every declared object represents a digital fraternal twin of a real-world thing, process, artifact, rule, observation, or relationship.

Examples:

```ysl
MotorDriver001
DistanceSensor001
RobotArmJoint001
PurchaseOrder014
Firmware001
```

These are not variables.

They are semantic representations of identifiable entities.

Primary identifiers should describe the represented object.

Abbreviations should be implemented through aliases.

---

## 4. Core Language Primitives

Every YSL source file ultimately describes combinations of:

```text
Node
Interface
Edge
Quantity
Rule
Projection
Metadata
```

All domain concepts derive from these primitives.

Examples:

```text
Electronics
  Component -> Node
  Pin       -> Interface
  Wire      -> Edge

CAD
  Part      -> Node
  Face      -> Interface
  Constraint -> Edge

Kinematics
  Joint     -> Node
  Axis      -> Interface
  Link      -> Edge

ERP
  Process   -> Node
  State     -> Node
  Transition -> Edge
```

---

## 5. Source Truth Principle

YSL source should be self-explanatory.

Comments explain intent.

Source explains behavior.

If extensive comments are required to understand behavior, the source should be improved.

Readable source is preferred over abbreviated source.

Preferred:

```ysl
DistanceSensor001
MotorDriver001
PowerRail003
```

Avoid:

```ysl
ds1
mdrv
pr3
```

---

## 6. Names

Names identify semantic objects.

Names must be unique within their scope.

Preferred naming:

```ysl
DistanceSensor001
MotorDriver001
PowerRail001
RobotArmJoint004
```

Names should describe the represented object.

Names should remain stable over the life of the project.

---

## 7. Aliases

Aliases provide shorthand references.

Example:

```ysl
DistanceSensor001: DistanceSensor
  Alias DS001

MotorDriver001: MotorDriver
  Alias MD001
```

Both identifiers reference the same semantic object.

Aliases are optional.

Primary names remain the authoritative identifier.

---

## 8. Type Declaration

Objects are declared using:

```ysl
Name: Type
```

Example:

```ysl
DistanceSensor001: DistanceSensor
MotorDriver001: MotorDriver
Controller001: ESP32_C3
```

The left side identifies the object.

The right side identifies its semantic type.

---

## 9. Properties

Properties use assignment syntax.

```ysl
Name: Type
  Property = Value
```

Example:

```ysl
Controller001: ESP32_C3
  Voltage = 3.3V
  Clock = 160MHz
```

Properties may become:

```text
Metadata
Quantities
Domain Attributes
Relationships
```

depending on context.

---

## 10. Quantities

Quantities combine a value and a unit.

Examples:

```ysl
Voltage = 3.3V
Current = 500mA
Distance = 300mm
Mass = 1.2kg
Frequency = 160MHz
```

Units should always be explicit.

Preferred:

```ysl
Distance = 300mm
```

Avoid:

```ysl
Distance = 300
```

unless the domain explicitly defines a default unit.

---

## 11. Strings

Strings use double quotes.

```ysl
Description = "Main Motor Controller"
Manufacturer = "Texas Instruments"
```

Strings should not be used where references are more appropriate.

Preferred:

```ysl
Target = Controller001
```

Avoid:

```ysl
Target = "Controller001"
```

---

## 12. Booleans

Boolean values are lowercase.

```ysl
Enabled = true
Verified = false
```

---

## 13. Lists

Lists use square brackets.

```ysl
Tags = ["Prototype", "RevA", "Validation"]

SupportedVoltages = [3.3V, 5V]
```

---

## 14. Interfaces

Interfaces describe connection points.

Example:

```ysl
Controller001: ESP32_C3

  Interface
    GPIO18: GPIO
    GPIO19: GPIO
    GPIO20: GPIO
```

Interfaces belong to a parent object.

---

## 15. Path References

Paths use dot notation.

```ysl
Controller001.GPIO18

DistanceSensor001.Range

MotorDriver001.InputA.Voltage
```

Paths identify specific semantic locations within an object hierarchy.

---

## 16. Wire Blocks

Wire is a first-class language construct.

Example:

```ysl
Wire
  Controller001.GPIO18 -> Driver001.PWMA
  Controller001.GPIO19 -> Driver001.PWMB
  Controller001.GPIO20 -> Driver001.PWMC
```

Wire expresses a connection relationship.

Wire should be preferred when describing electronics connectivity.

---

## 17. Edges

Relationships use:

```ysl
->
```

Examples:

```ysl
DistanceSensor001.Output -> Controller001.GPIO18

PurchaseOrder014 -> Vendor002

Joint001 -> Link002
```

The exact meaning depends on the active domain.

---

## 18. Domain Blocks

Domain blocks organize source.

Example:

```ysl
Electronics

  Controller001: ESP32_C3

  Driver001: MotorDriver

Firmware

  Firmware001: EmbeddedFirmware

CAD

  Enclosure001: Enclosure
```

Domains affect interpretation and validation.

Domains do not change core grammar.

---

## 19. Observe

Observe exposes semantic paths.

Example:

```ysl
Observe DistanceSensor001.Range

Observe Controller001.GPIO18

Observe MotorDriver001.Current
```

Observe requests visibility into a semantic object.

The exact projection is determined by tools, graph engines, and plugins.

---

## 20. View

Views define reusable perspectives.

Example:

```ysl
View PinMap

  Show Controller001.Interfaces
```

Example:

```ysl
View BOM

  Show Electronics.Components
```

Views do not create truth.

Views expose truth.

---

## 21. Rules

Rules define constraints.

Example:

```ysl
Rule SensorRange

  Assert DistanceSensor001.Range <= 5000mm
```

Example:

```ysl
Rule ControllerVoltage

  Assert Controller001.Voltage <= 3.6V
```

Rules may generate:

```text
Pass
Warning
Error
```

---

## 22. Metadata

Metadata provides descriptive information.

File level:

```ysl
Metadata

  Project = "Robot Arm"
  Version = "0.1"
```

Object level:

```ysl
Controller001: ESP32_C3

  Metadata
    Revision = "A"
    Status = "Prototype"
```

Metadata does not alter behavior.

Metadata describes behavior.

---

## 23. Imports

Imports load external definitions.

```ysl
Import "electronics"

Import "parts/esp32"

Import "rules/basic_voltage"
```

Imports must resolve before validation.

Import order must not change semantic meaning.

---

## 24. Comments

Single-line comments:

```ysl
# Main drivetrain controller
```

Comments are ignored by semantic processing.

Comments explain intent.

Comments do not define behavior.

---

## 25. Indentation

YSL is indentation sensitive.

Recommended indentation:

```text
2 spaces
```

Tabs should not be used.

Valid:

```ysl
Controller001: ESP32_C3
  Voltage = 3.3V
```

Invalid:

```ysl
Controller001: ESP32_C3
     Voltage = 3.3V
```

when indentation is inconsistent.

---

## 26. Reserved Words

The following identifiers are reserved:

```text
Node
Interface
Edge
Quantity
Rule
Projection
Metadata
Alias
Observe
View
Import
Wire
Show
Assert
true
false
```

Domain plugins may reserve additional words.

---

## 27. Reserved Future Constructs

The following concepts are reserved for future language versions:

```text
Allocation
Route
Memory
Simulation
Schedule
Authority
Permission
Lifecycle
```

These reservations prevent future syntax conflicts.

---

## 28. Source Style Guide

YSL source should follow these rules:

1. Prefer descriptive names.
2. Prefer semantic meaning over implementation details.
3. Prefer quantities with explicit units.
4. Prefer references over strings.
5. Prefer aliases over abbreviations.
6. Prefer Wire blocks for connectivity.
7. Prefer readability over terseness.
8. Prefer explicit cross-domain relationships.
9. Use comments for intent.
10. Use rules for constraints.
11. Use views for presentation.
12. Use metadata for description.
13. Keep one concept per declaration.
14. Treat warnings as design review items.
15. Design source to be understandable without specialized training.

---

## 29. Minimal Example

```ysl
Metadata

  Project = "Distance Sensor Demo"

Electronics

  Controller001: ESP32_C3

    Interface
      GPIO18: GPIO
      GPIO19: GPIO

  DistanceSensor001: DistanceSensor

    Alias DS001

    Interface
      Output: Signal

  Wire
    DistanceSensor001.Output -> Controller001.GPIO18

Observe DistanceSensor001.Output

View PinMap

  Show Controller001.Interfaces

Rule SensorConnection

  Assert DistanceSensor001.Output != null
```

---

## 30. Final Principle

YSL source should remain small.

Domains may grow.

Plugins may grow.

The semantic graph may grow.

The source language should remain readable, stable, inspectable, and understandable.

A junior engineer should be able to open a YSL file and understand what system is being described.

An expert system should be able to transform the same file into a deterministic semantic graph with no ambiguity.
