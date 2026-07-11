# Code Review Guidelines

> Status: Active
>
> Version: 1.0
>
> Last Updated: 2026-07-11

---

# Purpose

This document defines the code review practices followed across all CloudLab JP projects.

Code reviews help improve software quality, promote knowledge sharing, reduce defects, and ensure that engineering standards are consistently applied before changes are merged.

The objective is continuous improvement rather than criticism.

---

# Objectives

Code reviews aim to:

- Improve code quality.
- Share engineering knowledge.
- Detect issues early.
- Maintain consistency.
- Reduce technical debt.
- Encourage collaboration.

---

# Code Review Principles

A code review should be:

- Respectful.
- Constructive.
- Objective.
- Focused on the code, not the developer.
- Based on engineering standards.

Every review is an opportunity for both the author and the reviewer to learn.

---

# What to Review

Reviewers should evaluate the following aspects.

## Functionality

- Does the implementation satisfy the requirements?
- Are acceptance criteria fulfilled?
- Are edge cases considered?

---

## Design

- Is the solution appropriately designed?
- Is unnecessary complexity avoided?
- Does the implementation align with the project's architecture?

---

## Readability

- Is the code easy to understand?
- Are names descriptive?
- Is the intent clear without excessive comments?

---

## Maintainability

- Can future developers modify this code easily?
- Are responsibilities well separated?
- Is duplication minimized?

---

## Testing

- Are appropriate tests included?
- Do existing tests still pass?
- Are important scenarios covered?

---

## Security

Review for common security concerns such as:

- Sensitive information exposure.
- Input validation.
- Authentication and authorization.
- Dependency risks.

---

## Performance

When applicable, verify:

- Algorithm efficiency.
- Database interactions.
- Network usage.
- Resource consumption.

---

## Documentation

Confirm that required documentation has been updated.

Examples include:

- README
- Wiki
- ADRs
- API documentation

---

# Reviewer Responsibilities

Reviewers should:

- Understand the proposed change.
- Ask questions when something is unclear.
- Explain suggestions.
- Be respectful.
- Approve only when confident in the quality.

---

# Author Responsibilities

Authors should:

- Keep Pull Requests focused.
- Respond to review feedback.
- Update the implementation when needed.
- Explain technical decisions when appropriate.
- Keep discussions professional.

---

# Providing Feedback

Feedback should be:

- Specific.
- Actionable.
- Respectful.
- Supported by reasoning.

Prefer:

> "Consider extracting this logic into a separate service to improve testability."

Instead of:

> "This code is wrong."

---

# Review Checklist

Before approving a Pull Request, verify that:

- [ ] Requirements are satisfied.
- [ ] Architecture is respected.
- [ ] Code follows project standards.
- [ ] Tests are adequate.
- [ ] Documentation is updated.
- [ ] No obvious security issues exist.
- [ ] The implementation is maintainable.

---

# Best Practices

- Review regularly.
- Keep Pull Requests small.
- Ask questions before making assumptions.
- Explain suggestions.
- Encourage learning.
- Avoid unnecessary debates.

---

# Related Documents

- coding-standards.md
- definition-of-done.md
- pull-requests.md
- engineering-principles.md

---

# Key Takeaways

- Code reviews improve software, not just code.
- Reviews are collaborative, not confrontational.
- Constructive feedback benefits the entire team.
- Small Pull Requests lead to better reviews.
- Quality is a shared responsibility.