# Coding Standards

This document defines coding standards used across LunaBlaze projects.

The goal is to improve readability, maintainability, and collaboration by establishing consistent development practices.

---

## Related Documentation

Before reading this document, review:

* [Documentation Index](../README.md)
* [Contributor Onboarding](../contributors/onboarding.md)
* [Git Workflow](git-workflow.md)
* [Repository Structure](../architecture/repository-structure.md)

Related references:

* [Testing Standards](../testing/testing-standards.md)
* [Architecture Standards](../architecture/architecture-standards.md)

---

## General Principles

Code should be:

* Readable
* Maintainable
* Testable
* Consistent
* Well documented

Code is read more often than it is written.

Prioritize clarity over cleverness.

---

## Naming Conventions

Use descriptive names.

Good examples:

```text
userProfile
courseProgress
calculateScore
```

Avoid:

```text
data
temp
x
test123
```

Names should communicate intent.

---

## Functions

Functions should:

* Perform one responsibility
* Have clear inputs and outputs
* Be easy to test

Avoid large functions that perform multiple unrelated tasks.

---

## Files and Modules

Files should have a single clear purpose.

Avoid creating large utility files containing unrelated functionality.

Organize code according to project architecture standards.

See:

* [Repository Structure](../architecture/repository-structure.md)

---

## Comments

Comments should explain:

* Why something exists
* Important business logic
* Non-obvious decisions

Comments should not repeat what the code already states.

---

## Documentation

Public APIs, reusable utilities, and important modules should be documented.

Documentation should remain synchronized with implementation changes.

See:

* [Repository Structure](../architecture/repository-structure.md)

---

## Error Handling

Handle errors explicitly.

Avoid:

* Silent failures
* Empty catch blocks
* Unclear error messages

Error messages should help contributors diagnose problems.

---

## Code Reviews

Code reviews should focus on:

* Correctness
* Readability
* Maintainability
* Security
* Testing

See:

* [Maintainer Responsibilities](../contributors/maintainer-responsibilities.md)

---

## Testing Expectations

New functionality should include appropriate tests.

Bug fixes should include tests when practical.

See:

* [Testing Standards](../testing/testing-standards.md)

---

## Security Considerations

Contributors should consider:

* Input validation
* Authentication
* Authorization
* Data exposure
* Dependency risks

See:

* [Security Guidelines](../security/security-guidelines.md)

---

## Next Steps

After reading this document:

1. Review the [Testing Standards](../testing/testing-standards.md)
2. Review the [Architecture Standards](../architecture/architecture-standards.md)
3. Follow the [Git Workflow](git-workflow.md)
