# Software Design and OOP

## Background

Software design → OOP → best practices and design patterns.

## Purpose of Software Design

Good software design keeps the amount of system change proportional to the size of the requirement: new requirements
should require small changes, and existing code should be extended rather than modified where possible.

## OOP Definition (Human Terms)

OOP is a debatable concept. Two mainstream perspectives differ in emphasis rather than being contradictory.

### By 4 Pillars

Emphasis: what objects **contain** (data + methods). Structure and reuse.

- Encapsulation — bundle data + methods that operate on it; restrict direct state access from outside
- Abstraction — hide implementation details; expose only essential interface (what, not how)
- Inheritance — reuse existing functionality without affecting existing business rules
- Polymorphism — same interface, different behaviour; child class can replace parent without changing caller (enables
  Level 2 contract reuse)

### By Interactions

Core OOP idea (Alan Kay): **messaging** between objects.

- How objects communicate matters more than what they contain
- Object A sends message (name + args) to Object B; B decides how to respond
- Caller knows message format only, not B's internal state or implementation
- Each object keeps its own state private — no direct access from outside
- Message receiver determined at runtime — behavior depends on which object receives the message

Same message, different receivers → different behavior (polymorphism at its core).

### My Interpretation

1. A container (`class`) with private `states` (attributes) and `behaviours` (methods) that fetch or manipulate those
   states.

2. An `object` must define the necessary states that its `class` specifies before using the business rules in the
   class.

3. Levels of reuse, from concrete to abstract:

   - **Level 0 (no reuse):** copy-paste. Highest duplication risk, no leverage.

   - **Level 1 — Implementation Reuse (business logic bound):**
     The unit of reuse is a concrete class. Code and behavior are reused together.
     - Direct use: instantiate the existing class as-is
     - Composition: delegate to the existing class as a member
     - Inheritance: extend the class, override parts
     Low design effort, low flexibility; business logic is baked in.
     Relevant patterns: Adapter, Decorator, Composite.

   - **Level 2 — Contract Reuse (workflow reuse, business logic free):**
     The unit of reuse is an interface or abstract class. Structure and flow are reused.
     - Define contract: method signatures, input/output types, method count
     - Implementations plug in different business logic
     - Caller depends on the contract, not the concrete implementation
     Higher design effort, high flexibility; runtime polymorphic.
     Enables Dependency Inversion and the Open-Closed Principle.
     Relevant patterns: Strategy, Template Method, Observer, Command.

   | Axis             | Level 1                  | Level 2                          |
   | ---------------- | ------------------------ | -------------------------------- |
   | Unit of reuse    | Concrete class           | Interface / abstract class       |
   | What you get     | Code + behavior bundled  | Structure / flow only            |
   | Binding          | Compile-time, concrete   | Runtime, polymorphic             |
   | Flexibility      | Low (logic locked)       | High (swap impl freely)          |
   | Change tolerance | Low — change propagates  | High — caller decoupled          |
   | Design effort    | Low — instant reuse      | Higher — upfront contract design |
   | Reduces          | Code volume (write less) | Coupling (change less)           |

4. Contracts: if business rules share the same flow, static checking can enforce a consistent contract — input/output
   parameter types, method count and names. This compiler-enforced compliance supports Level 2.

## SOLID and Comparisons

### Five Principles of Good OOP (SOLID)

- Single Responsibility Principle
- Open-Closed Principle
- Liskov Substitution Principle
- Interface Segregation Principle
- Dependency Inversion Principle

### Two Working Principles

- **Manage complexity**: reduce unnecessary dependencies; separate infrastructure code from domain code.
- **Reuse business rules**: write less by reusing more.

### OOP vs FP: Key Differences

| Axis              | OOP                                                                        | FP                                           |
| ----------------- | -------------------------------------------------------------------------- | -------------------------------------------- |
| Unit of reuse     | Class / Interface (Levels 1 & 2)                                           | Pure function                                |
| Change tolerance  | Uneven — isolate volatile parts behind interfaces, rigid cold paths hidden | Uniform — each change costs similar effort   |
| Flow visibility   | Encapsulated behind method calls — explicit at call site only              | Explicit data pipelines throughout           |
| Abstraction cost  | High upfront (class/contract design), low per change                       | Low upfront, repeats via composition         |
| Naming convention | Methods named by *usage/role* (what caller needs)                          | Functions named by *behavior* (what it does) |
| When to choose    | Change concentrated in specific areas                                      | Change evenly distributed across system      |

## Reference

- Software Design

  - (Article) [Design Stamina Hypothesis](https://martinfowler.com/bliki/DesignStaminaHypothesis.html)

- Object Oriented Programming

  - (Video) [Object Oriented Programming is not what I thought](https://www.youtube.com/watch?v=TbP2B1ijWr8)
  - (Video) [SOLID Object-Oriented Design](https://www.youtube.com/watch?v=v-2yFMzxqwU)
  - (Video) [Talk Session: Polly Want a Message](https://www.youtube.com/watch?v=YtROlyWWhV0)
  - (Book) [Clean Code](https://www.oreilly.com/library/view/clean-code-a/9780136083238)
  - (Book) [99 Bottles of OOP (Ruby Version)](https://sandimetz.com/99bottles), 2nd Edition
  - (Book) [Practical Object-Oriented Design, An Agile Primer Using Ruby, 2nd Edition](https://www.poodr.com)
  - (Book) [Simple Object-Oriented Design](https://www.goodreads.com/book/show/211990834) by Mauricio Aniche
    (Goodreads: 4.3/5)
  - Simple Object Design
  - Object Design Style Guide

- Design Patterns

  - (Book) [Head First Design Patterns, 2nd Edition](https://www.oreilly.com/library/view/head-first-design/9781492077992)
  - (Book) [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.oreilly.com/library/view/design-patterns-elements/0201633612)
  - (Website) [Refactoring Guru (Design Patterns)](https://refactoring.guru/design-patterns)

<https://www.baeldung.com/java-static-methods-use-cases>
