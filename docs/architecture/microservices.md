# Microservices

> Independent services built around business capabilities.

---

# Purpose

Microservices divide a system into independently deployable services aligned with business domains.

CloudLab JP adopts microservices only when business complexity justifies the additional operational cost.

---

# Characteristics

Each microservice should:

- Own its data.
- Be independently deployable.
- Expose explicit APIs.
- Be loosely coupled.
- Be highly cohesive.

---

# Challenges

Microservices introduce:

- Distributed systems complexity.
- Network communication.
- Service discovery.
- Observability.
- Deployment orchestration.

These trade-offs should be carefully evaluated.

---

# When to Adopt

Microservices should emerge from a well-designed Modular Monolith rather than being introduced prematurely.

---

# Related Documents

- modular-monolith.md
- event-driven-architecture.md