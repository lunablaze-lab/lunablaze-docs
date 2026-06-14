# Repository Structure

This document defines the standard repository structure for LunaBlaze projects.

All projects should follow this structure unless there is a valid reason to deviate.

The goal is to make repositories predictable and easy to navigate for contributors.

---

## Related Documentation

* [Documentation Index](../README.md)
* [Architecture Standards](architecture-standards.md)
* [Project Lifecycle](project-lifecycle.md)
* [Coding Standards](../development/coding-standards.md)
* [Testing Standards](../testing/testing-standards.md)
* [Roadmap Guidelines](../project-management/roadmap-guidelines.md)

---

## Standard Structure

```text
project-name/
│
├── docs/
├── src/
├── tests/
├── scripts/
│
├── .github/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── ROADMAP.md
└── CHANGELOG.md
```

---

## Directory Overview

### docs/

Project documentation.

Examples:

```text
docs/
├── architecture.md
├── api.md
├── deployment.md
└── setup.md
```

Documentation should be written for contributors, not only maintainers.

---

### src/

Application source code.

All production code should reside inside this directory.

Example:

```text
src/
├── components/
├── services/
├── routes/
└── utils/
```

Repository-specific structures may vary.

---

### tests/

Automated tests.

Examples:

```text
tests/
├── unit/
├── integration/
└── e2e/
```

Tests should not be mixed with documentation or deployment files.

---

### scripts/

Utility scripts.

Examples:

```text
scripts/
├── setup.sh
├── seed.ts
└── cleanup.py
```

Scripts should be documented and safe to execute.

---

## Root Files

### README.md

Required.

Should answer:

* What is this project?
* Why does it exist?
* How do I run it?
* How can I contribute?

---

### CONTRIBUTING.md

Required.

Contains repository-specific contribution instructions.

Organization-wide rules are inherited from the LunaBlaze `.github` repository.

---

### LICENSE

Required.

Every repository must include a license.

---

### ROADMAP.md

Required.

Contains:

* Current goals
* Planned features
* Future improvements

Contributors should be able to understand project direction from this file.

See [Roadmap Guidelines](../project-management/roadmap-guidelines.md).

---

### CHANGELOG.md

Recommended.

Tracks notable project changes.

---

## Repository Naming

Repository names should be descriptive.

Examples:

```text
lb-visual-learning
lb-accessibility-tools
lb-cyber-awareness
lb-ai-study-assistant
```

Avoid:

```text
project1
newapp
testing
randomrepo
```

---

## Documentation Requirements

Every repository must contain:

* README
* Installation instructions
* Development setup instructions
* Contribution instructions

Projects that expose APIs should additionally include API documentation.

---

## Project Lifecycle

Repositories should follow the LunaBlaze project lifecycle:

Idea
→ Proposal
→ Approval
→ Development
→ Maintenance
→ Archive

See [Project Lifecycle](project-lifecycle.md).

---

## Exceptions

Some projects may require custom structures.

Examples:

* Mobile applications
* Robotics projects
* AI research projects

When deviating from this standard, document the reasoning in the repository README.

---

## Guiding Principle

A contributor should be able to open any LunaBlaze repository and immediately understand:

* What the project does
* How it is organized
* Where to find documentation
* How to contribute

Consistency reduces onboarding time and improves collaboration across projects.

---

## Next Steps

* [Architecture Standards](architecture-standards.md)
* [Project Lifecycle](project-lifecycle.md)
* [Contributor Onboarding](../contributors/onboarding.md)
* [Testing Standards](../testing/testing-standards.md)
