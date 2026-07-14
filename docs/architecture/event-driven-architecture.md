# Event-Driven Architecture

> Systems communicating through business events.

---

# Purpose

Event-Driven Architecture enables independent services to communicate asynchronously using business events.

CloudLab JP introduces this architecture progressively as systems evolve.

---

# Event Characteristics

Events should:

- Represent completed business actions.
- Be immutable.
- Describe facts.
- Be meaningful to the business.

Examples:

- OrderCreated
- ProductUpdated
- InventoryAdjusted
- UserRegistered

---

# Benefits

- Loose coupling.
- Better scalability.
- Improved extensibility.
- Easier integration.

---

# Related Documents

- domain-driven-design.md
- microservices.md