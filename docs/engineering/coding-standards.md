# Coding Standards

> Status: Active
>
> Version: 1.0
>
> Last Updated: 2026-07-11

---

# Purpose

This document defines the general coding standards followed across all CloudLab JP projects.

These standards are language-agnostic and establish the minimum expectations for writing readable, maintainable, testable, and production-ready software.

Technology-specific conventions are documented separately for each programming language.

---

# Objectives

The coding standards aim to:

- Improve readability.
- Increase maintainability.
- Reduce technical debt.
- Encourage consistency.
- Simplify collaboration.
- Promote sustainable software development.

---

# Fundamental Principles

Every project should follow the following engineering principles whenever applicable.

## Clean Code

Code should communicate intent clearly.

Developers should prioritize readability over clever implementations.

Code is read far more often than it is written.

---

## SOLID

Object-oriented designs should follow SOLID principles when appropriate.

These principles improve extensibility, maintainability, and testability.

---

## DRY (Don't Repeat Yourself)

Avoid unnecessary duplication.

Shared behavior should be abstracted only when it genuinely improves maintainability.

---

## KISS (Keep It Simple, Stupid)

Prefer the simplest solution that solves the problem.

Avoid introducing unnecessary complexity.

---

## YAGNI (You Aren't Gonna Need It)

Do not implement functionality before it is actually required.

Future requirements should not drive unnecessary implementation today.

---

# Naming Conventions

Names should clearly communicate purpose.

Prefer descriptive names over abbreviated names.

Good examples:

- ProductService
- OrderController
- InventoryRepository

Avoid names such as:

- DataManager
- Utils
- Temp
- Misc
- Helper

---

# Functions

Functions should:

- Perform one responsibility.
- Be small whenever practical.
- Have descriptive names.
- Avoid unnecessary side effects.
- Be easy to test.

---

# Classes

Classes should:

- Represent a single responsibility.
- Hide implementation details.
- Expose meaningful behavior.
- Remain cohesive.

---

# Comments

Prefer expressive code over excessive comments.

Comments should explain:

- Why something exists.
- Business rules.
- Non-obvious technical decisions.

Avoid comments that simply describe what the code already expresses.

---

# Error Handling

Applications should:

- Fail gracefully.
- Produce meaningful error messages.
- Avoid exposing sensitive implementation details.
- Log unexpected failures appropriately.

---

# Logging

Logs should:

- Be meaningful.
- Support troubleshooting.
- Avoid sensitive information.
- Use appropriate log levels.

---

# Dependencies

Prefer minimal dependencies.

Before adding a new dependency, evaluate:

- Maintenance.
- Security.
- Community support.
- Long-term viability.

---

# Testing

Code should be designed with testing in mind.

Well-structured code is easier to validate and maintain.

Testing should be considered during implementation rather than afterward.

---

# Refactoring

Refactoring is encouraged when it improves:

- Readability.
- Maintainability.
- Simplicity.
- Testability.

Behavior should remain unchanged after refactoring.

---

# Code Smells

Developers should actively avoid:

- Long methods.
- Large classes.
- Duplicate code.
- Deep nesting.
- Magic numbers.
- Excessive coupling.
- God Objects.
- Dead code.

---

# Best Practices

- Prefer composition over inheritance.
- Keep modules cohesive.
- Minimize coupling.
- Write self-documenting code.
- Remove obsolete code.
- Keep implementations simple.

---

# Related Documents

- engineering-principles.md
- definition-of-done.md
- code-review.md
- documentation.md

---

# Key Takeaways

- Readability is a feature.
- Simple code is easier to maintain.
- Good naming improves understanding.
- Testing starts with good design.
- Code quality is a continuous responsibility.