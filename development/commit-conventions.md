# Commit Conventions

This document defines commit message conventions used across LunaBlaze projects.

Consistent commit messages improve readability, simplify reviews, and make project history easier to understand.

---

## Related Documentation

* [Documentation Index](../README.md)
* [Git Workflow](git-workflow.md)
* [Branching Strategy](branching-strategy.md)
* [Coding Standards](coding-standards.md)

---

## Commit Format

Use the following format:

```text
type: description
```

Example:

```text
feat: add user authentication
fix: resolve login validation issue
docs: update onboarding guide
```

---

## Commit Types

### feat

New functionality.

Example:

```text
feat: add dark mode support
```

---

### fix

Bug fixes.

Example:

```text
fix: resolve session timeout issue
```

---

### docs

Documentation updates.

Example:

```text
docs: update installation instructions
```

---

### refactor

Code improvements without changing behavior.

Example:

```text
refactor: simplify authentication service
```

---

### test

Testing-related changes.

Example:

```text
test: add integration tests for user service
```

---

### chore

Maintenance tasks.

Example:

```text
chore: update dependencies
```

---

## Best Practices

Good commit messages should:

* Be concise
* Describe intent
* Focus on one change

Avoid:

```text
fixed stuff
update
changes
test
```

---

## Commit Scope

One commit should represent one logical change whenever possible.

Large unrelated changes should be split into separate commits.

---

## Next Steps

* [Branching Strategy](branching-strategy.md)
* [Git Workflow](git-workflow.md)
* [Coding Standards](coding-standards.md)
