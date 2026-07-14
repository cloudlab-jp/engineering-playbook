# Pull Request Guidelines

> Status: Active
>
> Version: 1.0
>
> Last Updated: 2026-07-11

---

# Purpose

This document defines the Pull Request (PR) process used across all CloudLab JP repositories.

Pull Requests are the primary mechanism for integrating changes into protected branches while ensuring code quality, collaboration, and traceability.

Every change targeting a protected branch must be submitted through a Pull Request.

---

# Objectives

The Pull Request process aims to:

- Encourage collaborative code reviews.
- Improve software quality.
- Detect issues early.
- Ensure engineering standards are followed.
- Maintain a consistent project history.
- Protect production branches.

---

# Pull Request Lifecycle

```mermaid
flowchart LR

A[Create Branch]

--> B[Implement Changes]

--> C[Commit Changes]

--> D[Push Branch]

--> E[Open Pull Request]

--> F[Automated Checks]

--> G[Code Review]

--> H[Approval]

--> I[Merge]

--> J[Delete Branch]
```

---

# Pull Request Requirements

Before opening a Pull Request, developers should verify that:

- The implementation is complete.
- The branch is synchronized with the target branch.
- Documentation has been updated when required.
- Tests have been added or updated.
- No sensitive information is included.
- The Pull Request addresses a single objective.

---

# Pull Request Template

Every repository should provide a standardized Pull Request template.

The template should include:

- Summary
- Type of Change
- Related Issue
- Description of Changes
- Checklist
- Screenshots (when applicable)
- Additional Notes

---

# Code Review Guidelines

Reviewers should evaluate:

- Code quality
- Readability
- Maintainability
- Architecture
- Security
- Performance
- Documentation
- Test coverage

Review comments should be constructive, respectful, and focused on improving the implementation.

---

# Approval Criteria

A Pull Request may be approved when:

- Required reviewers have approved the changes.
- All review comments have been resolved.
- Required status checks have passed.
- Documentation is up to date.
- The implementation satisfies the intended objective.

---

# Merge Strategy

CloudLab JP repositories use a linear Git history.

Preferred merge strategy:

- Squash and Merge

Merge commits should be avoided unless there is a documented justification.

---

# Branch Cleanup

After a Pull Request has been merged:

- Delete the source branch.
- Synchronize the local repository.
- Remove obsolete local branches.

---

# Best Practices

- Keep Pull Requests small and focused.
- Submit Pull Requests early for feedback.
- Review code thoroughly before requesting approval.
- Respond to review comments promptly.
- Keep discussions professional and constructive.
- Update documentation together with implementation.

---

# Common Mistakes

Avoid:

- Large Pull Requests covering multiple objectives.
- Missing documentation.
- Missing tests.
- Self-merging without review.
- Ignoring review feedback.
- Leaving outdated branches after merging.

---

# Related Documents

- gitflow.md
- branching-strategy.md
- conventional-commits.md
- repository-rules.md

---

# Key Takeaways

- Every change to a protected branch requires a Pull Request.
- Pull Requests must represent a single objective.
- Code reviews are mandatory before merging.
- Documentation and tests should evolve together with the code.
- Branches should be deleted after a successful merge.