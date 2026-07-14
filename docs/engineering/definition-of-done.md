# Definition of Done

> Status: Active
>
> Version: 1.0
>
> Last Updated: 2026-07-11

---

# Purpose

This document defines the minimum criteria that a work item must satisfy before it is considered complete.

The Definition of Done (DoD) establishes a shared quality standard across all CloudLab JP projects, ensuring that every completed task delivers functional value while meeting engineering, testing, documentation, and operational expectations.

Completion is determined by meeting the agreed quality criteria rather than simply finishing implementation.

---

# Objectives

The Definition of Done aims to:

- Ensure consistent delivery quality.
- Reduce technical debt.
- Improve software reliability.
- Promote maintainable code.
- Encourage complete engineering practices.
- Establish a common definition of completion.

---

# Definition of Done Criteria

A work item is considered complete only when all applicable criteria have been satisfied.

---

## Implementation

- Feature implementation is complete.
- Acceptance criteria have been satisfied.
- No known critical defects remain.
- The solution follows the approved technical approach.

---

## Code Quality

- Code follows project coding standards.
- SOLID principles are respected when applicable.
- No unnecessary complexity has been introduced.
- Code has been reviewed for readability and maintainability.

---

## Testing

The required testing strategy has been completed.

When applicable:

- Unit tests
- Integration tests
- End-to-End tests
- Performance tests

All required tests must pass successfully.

---

## Code Review

- Pull Request has been created.
- Required reviewers have approved the changes.
- Review comments have been addressed.
- Conversations have been resolved.

---

## Continuous Integration

The CI pipeline completes successfully.

Typical validations include:

- Build
- Tests
- Static Analysis
- Security Scanning
- Code Coverage

---

## Documentation

Documentation has been updated when required.

Examples include:

- README
- Wiki
- Architecture documentation
- ADRs
- API documentation
- Sprint documentation

---

## Infrastructure

When infrastructure changes are included:

- Infrastructure is managed as code.
- Terraform or CloudFormation has been validated.
- Temporary cloud resources have been removed after verification.

---

## Security

- No secrets have been committed.
- Security best practices have been followed.
- Dependencies have been reviewed when appropriate.

---

## Deployment

When applicable:

- Deployment has been validated.
- Application starts successfully.
- Required configuration has been verified.

---

# Done Checklist

Before closing a work item, verify that:

- [ ] Acceptance criteria satisfied.
- [ ] Code implemented.
- [ ] Code reviewed.
- [ ] Tests completed.
- [ ] CI pipeline successful.
- [ ] Documentation updated.
- [ ] Security validated.
- [ ] Deployment verified (when applicable).
- [ ] Temporary infrastructure removed (when applicable).

---

# Responsibilities

## Developer

Responsible for:

- Implementation.
- Testing.
- Documentation.
- Addressing review feedback.

---

## Reviewer

Responsible for:

- Code quality.
- Architecture compliance.
- Maintainability.
- Engineering standards.

---

## Team

Responsible for ensuring that the Definition of Done is consistently applied across every Sprint.

---

# Benefits

Applying the Definition of Done helps:

- Improve delivery quality.
- Reduce production defects.
- Increase engineering consistency.
- Improve collaboration.
- Reduce technical debt.
- Build confidence in every release.

---

# Best Practices

- Never mark work as complete before meeting the Definition of Done.
- Update documentation together with implementation.
- Keep Pull Requests focused.
- Automate validation whenever possible.
- Continuously improve the Definition of Done as engineering practices evolve.

---

# Related Documents

- engineering-principles.md
- definition-of-ready.md
- coding-standards.md
- code-review.md
- pull-requests.md

---

# Key Takeaways

- "Done" means more than working code.
- Quality is part of the deliverable.
- Documentation, testing, and review are required.
- Every completed task should be deployable with confidence.
- The Definition of Done represents the team's quality commitment.