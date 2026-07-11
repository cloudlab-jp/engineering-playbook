# Branching Strategy

> Status: Active
>
> Version: 1.0
>
> Last Updated: 2026-07-11

---

# Purpose

This document defines the official branching strategy used across all CloudLab JP repositories.

A consistent branching strategy improves collaboration, simplifies repository management, reduces merge conflicts, and ensures every project follows the same development workflow.

This document complements the GitFlow workflow by defining how branches are created, named, maintained, protected, and retired.

---

# Objectives

The branching strategy aims to:

- Standardize branch usage across repositories.
- Improve repository organization.
- Reduce merge conflicts.
- Facilitate code reviews.
- Improve development traceability.
- Keep repository history clean and understandable.

---

# Branch Categories

CloudLab JP repositories use two categories of branches.

## Permanent Branches

Permanent branches always exist during the lifetime of a repository.

| Branch | Purpose |
|----------|---------|
| `main` | Production-ready code |
| `develop` | Integration branch for ongoing development |

These branches are protected and require Pull Requests.

---

## Temporary Branches

Temporary branches are created for a specific purpose and deleted after being merged.

Supported branch types include:

| Branch | Purpose |
|----------|---------|
| `feature/*` | New functionality |
| `release/*` | Release preparation |
| `hotfix/*` | Production fixes |

Temporary branches should never remain open longer than necessary.

---

# Branch Hierarchy

```mermaid
flowchart TB

main

develop

feature

release

hotfix

main --- develop

develop --> feature

develop --> release

main --> hotfix

feature --> develop

release --> main

release --> develop

hotfix --> main

hotfix --> develop
```

---

# Branch Naming

Branch names should follow a consistent and descriptive format.

General rules:

- Use lowercase letters.
- Separate words using hyphens.
- Avoid spaces.
- Avoid special characters.
- Keep names concise.
- Clearly describe the purpose.

---

## Feature Branches

Format

```text
feature/<feature-name>
```

Examples

```text
feature/authentication

feature/product-catalog

feature/shopping-cart

feature/order-history
```

---

## Release Branches

Format

```text
release/v<major>.<minor>.<patch>
```

Examples

```text
release/v1.0.0

release/v1.2.0

release/v2.0.0
```

---

## Hotfix Branches

Format

```text
hotfix/v<major>.<minor>.<patch>
```

Examples

```text
hotfix/v1.0.1

hotfix/v1.1.3
```

---

# Branch Lifecycle

Every temporary branch follows the same lifecycle.

```mermaid
flowchart LR

A[Create Branch]

--> B[Development]

--> C[Commit Changes]

--> D[Push Branch]

--> E[Open Pull Request]

--> F[Code Review]

--> G[Merge]

--> H[Delete Branch]
```

---

# Branch Ownership

Every temporary branch should have a single owner responsible for:

- Implementation
- Testing
- Documentation
- Pull Request creation
- Addressing review feedback

Collaboration from other developers should occur through Pull Requests whenever possible.

---

# Protected Branches

The following branches are protected.

## main

Protected rules include:

- Pull Requests required
- Direct pushes prohibited
- Force pushes prohibited
- Branch deletion prohibited
- Linear history required
- Required approvals

---

## develop

Protected rules include:

- Pull Requests required
- Direct pushes prohibited
- Force pushes prohibited
- Branch deletion prohibited
- Linear history required

---

# Branch Maintenance

Developers should:

- Create branches from the latest base branch.
- Regularly synchronize with the target branch.
- Avoid long-lived feature branches.
- Delete merged branches promptly.
- Avoid using outdated branches.

---

# Branch Naming Examples

Good examples

```text
feature/authentication

feature/customer-profile

feature/payment-integration

release/v1.0.0

hotfix/v1.0.2
```

Avoid

```text
feature/test

feature/new

feature/final

feature/backend

feature/juan

branch1

temp
```

---

# Best Practices

- One branch should represent one objective.
- Keep branches short-lived.
- Merge frequently.
- Avoid unnecessary rebasing on shared branches.
- Delete branches immediately after merging.
- Never commit directly to protected branches.
- Always open a Pull Request for integration.

---

# Related Documents

- gitflow.md
- conventional-commits.md
- pull-requests.md
- repository-rules.md

---

# Key Takeaways

- Every repository follows the same branching strategy.
- Permanent branches are protected.
- Temporary branches should remain short-lived.
- Every integration occurs through a Pull Request.
- Branches must be deleted after merging.