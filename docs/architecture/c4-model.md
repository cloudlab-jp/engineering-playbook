# C4 Model

> A common language for visualizing software architecture.

---

# Purpose

The C4 Model provides a hierarchical way to describe software architecture using a set of simple, consistent diagrams.

CloudLab JP adopts the C4 Model as the standard for documenting software systems.

---

# Levels

## Level 1 — System Context

Shows:

- Users
- External systems
- The software system

Focus:

How the system fits into its environment.

---

## Level 2 — Container Diagram

Shows:

- Applications
- APIs
- Databases
- Frontend
- Infrastructure

Focus:

High-level technical architecture.

---

## Level 3 — Component Diagram

Shows:

- Internal components
- Services
- Modules
- Controllers
- Repositories

Focus:

Internal organization.

---

## Level 4 — Code Diagram

Shows:

- Classes
- Interfaces
- Relationships

Focus:

Implementation details.

This level is optional and used only when additional detail provides value.

---

# Best Practices

- Start with Context.
- Add detail progressively.
- Keep diagrams simple.
- Avoid implementation details at higher levels.
- Update diagrams together with architecture changes.

---

# Related Documents

- modular-monolith.md
- domain-driven-design.md