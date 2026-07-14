# Repository Rules

> Status: Active
>
> Version: 1.0
>
> Last Updated: 2026-07-11

---

# Purpose

This document defines the repository protection rules adopted across all CloudLab JP repositories.

Repository Rules ensure that every code change follows the established engineering workflow while protecting critical branches from accidental or unauthorized modifications.

These rules complement the GitFlow workflow and help maintain a secure, stable, and auditable development process.

---

# Objectives

The repository rules aim to:

- Protect production branches.
- Enforce Pull Request workflows.
- Prevent accidental changes.
- Maintain a linear Git history.
- Improve collaboration.
- Ensure repository consistency.

---

# Protected Branches

The following branches are protected in every repository.

| Branch | Purpose |
|---------|---------|
| main | Production-ready code |
| develop | Integration branch |

No direct modifications should be performed on protected branches.

---

# Required Pull Requests

Every modification targeting a protected branch must be submitted through a Pull Request.

Direct pushes are not allowed.

---

# Required Reviews

Every Pull Request should receive the required number of approvals before being merged.

Repository administrators may define additional reviewers when necessary.

---

# Linear History

Repositories should enforce a linear Git history.

Merge commits should be avoided.

Preferred merge method:

- Squash and Merge

---

# Force Pushes

Force pushes are prohibited on protected branches.

This prevents accidental history rewrites and preserves repository integrity.

---

# Branch Deletion

Protected branches cannot be deleted.

Temporary branches should be deleted immediately after merging.

---

# Status Checks

Repositories should require automated validation before allowing merges.

Typical checks include:

- Build
- Unit Tests
- Integration Tests
- Static Analysis
- Code Coverage
- Security Scanning

Repositories may define additional checks depending on project requirements.

---

# Required Deployments

Production repositories may require successful deployments before merging into protected branches.

Deployment environments are configured per repository.

---

# Signed Commits

Repositories may require verified commit signatures for increased security and traceability.

This requirement may be progressively adopted across CloudLab JP.

---

# Merge Queue

Repositories supporting high development activity may enable GitHub Merge Queue to reduce integration conflicts.

Merge Queue is optional and depends on project size.

---

# Rule Enforcement

Repository Rules are enforced automatically through GitHub Rulesets.

By default:

- Protected branches cannot receive direct pushes.
- Pull Requests are mandatory.
- Required checks must pass.
- Required approvals must be obtained.

---

# Exceptions

Exceptions should be rare.

Repository administrators may temporarily bypass rules only when required for:

- Emergency production fixes.
- Repository recovery.
- Infrastructure maintenance.

All exceptions should be documented whenever possible.

---

# Best Practices

- Protect permanent branches.
- Keep temporary branches short-lived.
- Require Pull Requests.
- Enable automated validation.
- Avoid bypassing repository rules.
- Review changes before merging.

---

# Related Documents

- gitflow.md
- branching-strategy.md
- conventional-commits.md
- pull-requests.md

---

# Key Takeaways

- Protected branches should never receive direct pushes.
- Pull Requests are mandatory.
- Automated validation protects repository quality.
- Repository Rules are enforced through GitHub Rulesets.
- Exceptions should remain rare and well justified.