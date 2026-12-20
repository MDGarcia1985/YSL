YSL Parser Specification

## 1. Purpose

The YSL parser converts human-readable YSL source into a structured Abstract Syntax Tree.

The parser does not execute logic, infer meaning, optimize structure, allocate memory, or build the graph. Its job is narrower:

> Read source text, validate its grammar, preserve intent, and produce a clean AST.

The parser is the first hard boundary between written YSL and machine-checkable YSL.

---

## 2. Parser Position in the Pipeline

```text
YSL Source
  ↓
Lexer / Tokenizer
  ↓
Parser
  ↓
AST
  ↓
Semantic Analysis
  ↓
IR
  ↓
Canonical Form
  ↓
Graph
  ↓
Domain Emitters / Direct Targets

The parser consumes tokens and produces AST nodes.

It must not depend on firmware, CAD, electronics, ERP, robotics, or other domain-specific emitters.

3. Parser Responsibilities

The parser is responsible for:

Reading indentation-based YSL structure.
Recognizing declarations, blocks, properties, rules, quantities, and projections.
Preserving source order.
Preserving source locations.
Producing deterministic AST output.
Reporting syntax errors with useful messages.
Rejecting malformed structure.
Passing ambiguous meaning forward only when syntax is valid.

The parser is not responsible for:

Type checking.
Unit conversion.
Domain validation.
Optimization.
Graph construction.
Memory allocation.
Alias resolution.
Hardware or firmware emission.
4. Input

The parser input is tokenized YSL source.

Example source:

SortedMerge
  Inputs
    LeftSide: SortedList<Number>
    RightSide: SortedList<Number>

  DerivedNode: ListMid

  Interface
    ListArray[value]

  Edge
    ShiftNode

  Rule
    when ListLeft <= ListMid || ListRight
      shift:right
    else
      nothing

  Quantity
    3 6 1 5 10 22 8

  Projection
    OrderedList.ascending

  Metadata
    UserData
5. Output

The parser outputs an AST.

The AST must preserve:

Node names
Block hierarchy
Field names
Values
Expressions
Operators
Indentation-derived ownership
Source spans
Comments where required
Original spelling where useful

The parser may normalize insignificant whitespace, but it must not change meaning.

6. Core Parsing Model

YSL is parsed as a block-structured language.

A top-level declaration begins a document element.

Indented lines belong to the nearest valid parent block.

Example:

MotorControl
  Inputs
    DistanceSensor001.range: Distance<mm>
    Motor001.power: Percent

  Rule
    when DistanceSensor001.range <= 300 mm
      Motor001.power = 75%

This parses as:

Document
  Declaration: MotorControl
    Block: Inputs
      Field: DistanceSensor001.range
      Field: Motor001.power
    Block: Rule
      WhenStatement
        Condition
        Action
7. Token Categories

The lexer must provide the parser with these token categories:

IDENTIFIER
KEYWORD
NUMBER
STRING
UNIT
SYMBOL
OPERATOR
NEWLINE
INDENT
DEDENT
COMMENT
EOF

Common symbols and operators include:

:
.
,
=
=>
=<
<=
>=
<
>
&&
||
!
+
-
*
/
%
[ ]
( )
< >

The parser must distinguish between structural symbols and domain-level symbols.

For example:

SortedList<Number>

uses < > as generic type brackets, not comparison operators.

8. Reserved Structural Keywords

The following words are structural keywords when used as block headers:

Inputs
Outputs
Node
Subnode
DerivedNode
Interface
Edge
Rule
Quantity
Projection
Metadata
Alias
Memory
Pathway
Domain
Target
Plugin

The parser may allow lowercase forms, but canonical casing should be preserved separately from normalized casing.

Example:

derivedNode: listMid

may parse successfully, but semantic analysis may later normalize it to:

DerivedNode: ListMid
9. Document Grammar

A YSL document is a sequence of declarations.

document        ::= declaration* EOF
declaration     ::= identifier line_body? block?
line_body       ::= ":" value | value
block           ::= INDENT statement+ DEDENT
statement       ::= block_header
                  | field
                  | assignment
                  | rule_statement
                  | expression_statement
                  | comment
10. Declaration Grammar

A declaration introduces a named construct.

SortedMerge
declaration ::= IDENTIFIER NEWLINE block?

A declaration may represent:

System
Node
Process
Rule set
Domain construct
Component
Interface
Projection

The parser does not decide which kind unless explicitly stated.

11. Block Header Grammar

Blocks may appear with or without inline values.

Inputs
  LeftSide: SortedList<Number>

DerivedNode: ListMid
block_header ::= KEYWORD (":" value)? NEWLINE block?

A block header with an inline value produces a block node containing that value.

12. Field Grammar

Fields bind names to values or types.

LeftSide: SortedList<Number>
DistanceSensor001.range: Distance<mm>
field ::= path ":" value NEWLINE
path  ::= IDENTIFIER ("." IDENTIFIER)*

The parser should not decide whether the right side is a type, value, unit, alias, or domain reference.

13. Assignment Grammar

Assignments describe state changes or value binding.

Motor001.power = 75%
Led001 = ON
assignment ::= path assignment_operator expression NEWLINE

assignment_operator ::= "=" | "=>" | "=<"

Meaning is deferred.

Possible later interpretations:

=    direct assignment
=>   flow, transition, implication, or target binding
=<   threshold, constraint, or reverse binding
14. Rule Grammar

Rules describe conditional behavior.

Rule
  when DistanceSensor001.range <= 300 mm
    Motor001.power = 75%
  else
    Led001 = ON
rule_statement ::= when_clause else_clause?

when_clause     ::= "when" expression NEWLINE block
else_clause     ::= "else" NEWLINE block

The parser only verifies structure.

It does not decide whether a rule is safe, complete, race-free, or executable.

15. Expression Grammar

Expressions are parsed into expression trees.

expression      ::= logical_or

logical_or      ::= logical_and ("||" logical_and)*
logical_and     ::= equality ("&&" equality)*
equality        ::= comparison (("==" | "!=") comparison)*
comparison      ::= additive (("<" | ">" | "<=" | ">=" | "=<") additive)*
additive        ::= multiplicative (("+" | "-") multiplicative)*
multiplicative  ::= unary (("*" | "/" | "%") unary)*
unary           ::= ("!" | "-") unary | primary
primary         ::= literal
                  | path
                  | grouped_expression
                  | generic_expression
                  | indexed_expression

grouped_expression ::= "(" expression ")"
16. Literals

Supported literal forms:

Number
Unit value
String
Boolean
Identifier value
List-like sequence

Examples:

300 mm
75%
"Main Motor"
True
False
ON
OFF
3 6 1 5 10 22 8

Quantity blocks may allow whitespace-separated numeric sequences.

17. Type-Like Forms

The parser must recognize type-like structures without enforcing type correctness.

SortedList<Number>
Distance<mm>
UnsignedInteger<16, mm>
generic_expression ::= IDENTIFIER "<" generic_arguments ">"

generic_arguments ::= expression ("," expression)*
18. Interface Grammar

Interfaces describe exposed access points.

Interface
  ListArray[value]
indexed_expression ::= path "[" expression "]"

The parser should preserve:

Base path: ListArray
Index/key: value
19. Path Grammar

Paths represent named access into nodes, fields, or domains.

DistanceSensor001.range
OrderedList.ascending
Motor001.power
path ::= IDENTIFIER ("." IDENTIFIER)*

The parser must not resolve the path.

Resolution belongs to semantic analysis.

20. Alias Parsing

Aliases expose alternate names without losing original identity.

Alias
  DistanceSensor001 = DS001

The parser outputs both sides as raw paths or identifiers.

Semantic analysis later determines whether the alias is valid.

21. Memory and Pathway Parsing

YSL may expose low-level memory or execution pathways.

Memory
  DistanceSensor001.range:
    Representation: UnsignedInteger<16>
    Units: millimeters
    Alias: uint16_mm

Pathway
  DistanceSensor001.range -> Rule001 -> Motor001.power

The parser preserves these declarations but does not allocate memory.

Memory layout is not a parser responsibility.

22. Comments

Comments may appear on their own line or after statements.

# This is a comment

Motor001.power = 75% # temporary test value

The parser should preserve comments if documentation output or source mapping requires them.

Otherwise comments may be omitted from the executable AST.

23. Error Handling

Parser errors must include:

Error kind
Line number
Column number
Unexpected token
Expected token or structure
Nearby source context

Example:

SyntaxError:
  line 12, column 5
  unexpected token "else"
  expected "when" block body before "else"

The parser should recover where practical, but correctness is more important than recovery.

24. Determinism

The same source must always produce the same AST.

Parser output must not depend on:

Machine
Operating system
Plugin loading order
Domain emitter
Runtime state
External files unless explicitly imported
25. Parser Invariants

The parser must guarantee:

Every AST node has a source span.
Every indentation increase has a matching dedent.
Every block has a parent.
Every expression tree has a root.
Every parser error is reproducible.
No semantic interpretation is required to build the AST.
26. Minimal AST Shape

A parser implementation should be able to produce nodes similar to:

DocumentNode
DeclarationNode
BlockNode
FieldNode
AssignmentNode
RuleNode
WhenNode
ElseNode
ExpressionNode
PathNode
LiteralNode
GenericNode
IndexNode
CommentNode

This is a parser-facing structure, not necessarily the final public AST API.

27. Example Parse

Source:

MotorControl
  Inputs
    DistanceSensor001.range: Distance<mm>

  Rule
    when DistanceSensor001.range <= 300 mm
      Motor001.power = 75%

Parsed shape:

Document
  Declaration(MotorControl)
    Block(Inputs)
      Field
        Path(DistanceSensor001.range)
        Value
          Generic
            Name: Distance
            Argument: mm

    Block(Rule)
      When
        Condition
          BinaryExpression
            Operator: <=
            Left: Path(DistanceSensor001.range)
            Right:
              UnitLiteral
                Value: 300
                Unit: mm
        Body
          Assignment
            Target: Path(Motor001.power)
            Operator: =
            Value:
              PercentLiteral(75)
28. Relationship to Semantic Analysis

The parser accepts syntactically valid YSL.

Semantic analysis later determines:

Whether referenced nodes exist
Whether units are compatible
Whether aliases are valid
Whether rules are complete
Whether memory exposure is safe
Whether pathways create races
Whether domain plugins can consume the construct

Example:

DistanceSensor001.range = Blue

The parser may accept this.

Semantic analysis should reject it if Blue is not valid for that field.

29. Relationship to the Graph Layer

The parser does not create the graph.

It only preserves the structure needed for graph construction.

The graph layer later converts AST or canonical form into:

Nodes
Edges
Fields
Rules
Quantities
Pathways
Projections
Metadata
Domain links
30. Implementation Guidance

The first parser implementation should prioritize:

Readable code
Deterministic output
Good errors
Simple grammar
Round-trip testing
Stable AST snapshots

Recommended implementation sequence:

1. Lexer
2. Indentation processor
3. Declaration parser
4. Block parser
5. Field parser
6. Expression parser
7. Rule parser
8. AST source spans
9. Error recovery
10. Snapshot tests
31. Test Requirements

Parser tests must include:

Top-level declarations
Nested blocks
Fields
Assignments
Rules
Else blocks
Quantity lists
Generic type-like values
Indexed interfaces
Path expressions
Comments
Malformed indentation
Unexpected dedents
Missing block bodies
Invalid operator placement
Source span accuracy

Example test names:

test_parser_declaration
test_parser_nested_blocks
test_parser_field
test_parser_assignment
test_parser_when_else
test_parser_quantity_sequence
test_parser_generic_value
test_parser_indexed_interface
test_parser_bad_indentation
test_parser_source_spans
32. Non-Goals

The parser must not become:

A compiler
A semantic checker
A graph engine
A plugin host
A domain validator
A code generator
A memory allocator

Keeping the parser narrow protects the rest of the system.

33. Summary

The YSL parser is the structural gatekeeper.

It converts written YSL into an AST while preserving hierarchy, source location, expressions, and intent.

It should be strict about structure, neutral about meaning, and stable enough that every later layer can trust its output.