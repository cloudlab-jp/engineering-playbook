# GitFlow Strategy

> Status: Active
>
> Version: 1.0
>
> Last Updated: 2026-07-11

---

# Purpose

This document defines the official Git branching strategy used across all CloudLab JP repositories.

The objective is to provide a predictable, scalable, and collaborative workflow that supports parallel development while protecting production-ready code.

Every repository within the organization must follow this strategy unless explicitly documented otherwise.

---

# Objectives

The Git workflow aims to:

- Keep production code stable.
- Enable parallel feature development.
- Reduce merge conflicts.
- Support code reviews through Pull Requests.
- Maintain a clean commit history.
- Standardize collaboration across all engineering teams.

---

# Branch Types

CloudLab JP follows the GitFlow branching model.

The following branches are supported.

| Branch | Purpose | Permanent |
|----------|---------|-----------|
| `main` | Production-ready code | Yes |
| `develop` | Integration branch | Yes |
| `feature/*` | New features | No |
| `release/*` | Release preparation | No |
| `hotfix/*` | Production fixes | No |

---

# Branch Overview

```mermaid
gitGraph
    commit

    branch develop
    checkout develop
    commit

    branch feature/authentication
    checkout feature/authentication
    commit
    commit

    checkout develop
    merge feature/authentication

    branch release/v1.0.0
    checkout release/v1.0.0
    commit

    checkout main
    merge release/v1.0.0

    checkout develop
    merge release/v1.0.0

    branch hotfix/v1.0.1
    checkout hotfix/v1.0.1
    commit

    checkout main
    merge hotfix/v1.0.1

    checkout develop
    merge hotfix/v1.0.1
```

---

# Main Branch

The `main` branch always represents production-ready code.

Characteristics:

- Protected branch.
- Direct commits are prohibited.
- Changes must be merged through Pull Requests.
- Every commit should represent a releasable version.
- Release tags are created from this branch.

---

# Develop Branch

The `develop` branch is the primary integration branch.

Characteristics:

- Protected branch.
- Receives completed features.
- Represents the next planned release.
- Only Pull Requests are allowed.

---

# Feature Branches

Feature branches are created from `develop`.

Naming convention:

```
feature/<short-description>
```

Examples:

```
feature/authentication

feature/product-catalog

feature/shopping-cart

feature/order-management
```

Workflow:

```text
develop
    │
    ├── feature/catalog
    ├── feature/orders
    ├── feature/authentication
    │
    ▼
Pull Request
    │
    ▼
develop
```

After merging, the feature branch should be deleted.

---

# Release Branches

Release branches prepare a production release.

Naming convention:

```
release/v1.0.0
```

Typical activities include:

- Bug fixes
- Documentation
- Version updates
- Final testing

After validation, the release branch is merged into both:

- main
- develop

---

# Hotfix Branches

Hotfix branches are created directly from `main`.

Naming convention:

```
hotfix/v1.0.1
```

Hotfixes are reserved for urgent production issues.

After completion they must be merged into:

- main
- develop

---

# Pull Request Flow

Every code change follows the same review process.

```mermaid
flowchart LR

A[Create Feature Branch]

--> B[Implement Changes]

--> C[Commit]

--> D[Push Branch]

--> E[Open Pull Request]

--> F[Code Review]

--> G[Merge into Develop]

--> H[Delete Feature Branch]
```

---

# Branch Protection

The following rules apply to protected branches.

## main

- Pull Request required
- Direct pushes prohibited
- Force pushes prohibited
- Branch deletion prohibited
- Linear history required
- Review approval required

---

## develop

- Pull Request required
- Direct pushes prohibited
- Force pushes prohibited
- Branch deletion prohibited
- Linear history required

---

# Naming Conventions

| Branch Type | Convention |
|--------------|------------|
| Feature | `feature/<name>` |
| Release | `release/vX.Y.Z` |
| Hotfix | `hotfix/vX.Y.Z` |

Examples:

```
feature/login

feature/payment-gateway

release/v1.0.0

hotfix/v1.0.1
```

---

# Best Practices

Every developer should:

- Pull the latest `develop` before creating a new branch.
- Keep feature branches small.
- Rebase or update regularly to reduce conflicts.
- Open Pull Requests early.
- Delete merged branches.
- Use Conventional Commits.
- Keep Pull Requests focused on a single purpose.

---

# Related Documents

- branching-strategy.md
- conventional-commits.md
- pull-requests.md