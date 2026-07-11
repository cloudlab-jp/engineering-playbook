# Conventional Commits

> Status: Active
>
> Version: 1.0
>
> Last Updated: 2026-07-11

---

# Purpose

This document defines the commit message convention used across all CloudLab JP repositories.

A standardized commit history improves readability, enables automated tooling, simplifies code reviews, and provides meaningful project history.

All repositories should follow the Conventional Commits specification.

---

# Objectives

The commit convention aims to:

- Maintain a clean Git history.
- Improve repository readability.
- Facilitate code reviews.
- Enable automated changelog generation.
- Support semantic versioning.
- Improve traceability across Engineering Sprints.

---

# Commit Structure

Every commit should follow the format:

```text
<type>(<scope>): <description>
```

The scope is optional.

Examples:

```text
feat(auth): implement JWT authentication

fix(cart): prevent duplicate products

docs: update Sprint 01 documentation

refactor(order): simplify validation

test(auth): add unit tests

ci: configure GitHub Actions

chore: update dependencies
```

---

# Commit Types

The following commit types are officially supported.

| Type | Purpose |
|------|---------|
| feat | Introduces a new feature |
| fix | Fixes a bug |
| docs | Documentation changes |
| style | Formatting or style changes without affecting behavior |
| refactor | Code improvements without changing functionality |
| perf | Performance improvements |
| test | Adds or updates tests |
| build | Changes affecting the build system |
| ci | Continuous Integration changes |
| chore | Maintenance tasks |
| revert | Reverts a previous commit |

---

# Scope

The scope identifies the affected module or area.

Examples:

```text
feat(auth): implement JWT login

feat(catalog): add product search

fix(order): prevent duplicate checkout

refactor(inventory): simplify stock calculation

test(auth): add login integration tests
```

Recommended scopes include:

- auth
- catalog
- cart
- orders
- inventory
- notifications
- frontend
- backend
- api
- docs
- infra
- terraform
- ci
- security

---

# Description

The description should:

- Use the imperative mood.
- Start with a lowercase letter.
- Avoid ending with a period.
- Clearly describe the purpose of the change.

Good examples:

```text
feat(auth): implement refresh tokens

fix(cart): remove duplicated items

docs: update architecture diagrams

ci: add backend workflow

test(api): improve integration coverage
```

Avoid:

```text
Fixed login

Changes

Update

Work

Testing

More fixes

Final version
```

---

# Breaking Changes

Breaking changes should include an exclamation mark after the type or scope.

Example:

```text
feat(api)!: redesign authentication endpoints
```

The commit body should explain the breaking change.

Example:

```text
feat(api)!: redesign authentication endpoints

BREAKING CHANGE:
Authentication endpoints now require OAuth2 tokens instead of session cookies.
```

---

# Commit Examples

## New Feature

```text
feat(catalog): implement product filtering
```

---

## Bug Fix

```text
fix(order): prevent duplicate orders
```

---

## Documentation

```text
docs: add domain model documentation
```

---

## Refactoring

```text
refactor(auth): simplify token validation
```

---

## Tests

```text
test(cart): add checkout integration tests
```

---

## Infrastructure

```text
build(terraform): update AWS provider version
```

---

## Continuous Integration

```text
ci: add frontend build workflow
```

---

## Maintenance

```text
chore: update project dependencies
```

---

# Commit Frequency

Developers are encouraged to:

- Commit small, meaningful changes.
- Avoid large unrelated commits.
- Keep each commit focused on a single objective.
- Commit regularly throughout development.

---

# Best Practices

- Write meaningful commit messages.
- Keep commits atomic.
- Avoid mixing unrelated changes.
- Use descriptive scopes.
- Follow the agreed commit types.
- Prefer multiple small commits over one large commit.

---

# Common Mistakes

Avoid commit messages such as:

```text
update

fix

changes

test

new

last

final

work

misc
```

These messages provide little value and make the repository history difficult to understand.

---

# Example History

```text
feat(auth): implement JWT authentication

feat(catalog): add category management

fix(cart): prevent duplicate products

test(auth): add login unit tests

docs: document Sprint 01

ci: add backend pipeline

refactor(order): simplify validation

chore: update dependencies
```

---

# Related Documents

- gitflow.md
- branching-strategy.md
- pull-requests.md