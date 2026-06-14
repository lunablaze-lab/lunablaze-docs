# Issue Management

This document defines how issues are created, managed, prioritized, and resolved across LunaBlaze projects.

The goal is to keep project work organized, transparent, and accessible to contributors.

Issues serve as the primary method for tracking work.

---

## Related Documentation

Before reading this document, review:

* [Documentation Index](../README.md)
* [Project Lifecycle](../architecture/project-lifecycle.md)
* [Roadmap Guidelines](roadmap-guidelines.md)
* [Contributor Onboarding](../contributors/onboarding.md)

Related references:

* [Maintainer Responsibilities](../contributors/maintainer-responsibilities.md)
* [Git Workflow](../development/git-workflow.md)

---

## Purpose of Issues

Issues are used to:

* Report bugs
* Request features
* Track tasks
* Improve documentation
* Discuss improvements

All significant project work should be tracked through issues.

---

## Issue Lifecycle

```text
Open
 ↓
Assigned
 ↓
In Progress
 ↓
Review
 ↓
Closed
```

Issues should move through these stages as work progresses.

---

## Issue Types

### Bug

Used when existing functionality behaves incorrectly.

Examples:

* Application crashes
* Incorrect calculations
* Broken navigation

---

### Enhancement

Used for improvements to existing functionality.

Examples:

* Performance improvements
* Better user experience
* Accessibility improvements

---

### Feature

Used for new functionality.

Examples:

* User authentication
* Analytics dashboard
* Export functionality

---

### Documentation

Used for documentation updates.

Examples:

* README improvements
* Setup guides
* API documentation

---

### Task

Used for project maintenance or operational work.

Examples:

* Dependency updates
* Refactoring
* Test improvements

---

## Labels

Recommended labels:

### Contribution Labels

```text
good first issue
help wanted
```

Used to guide contributors toward suitable work.

---

### Type Labels

```text
bug
enhancement
feature
documentation
task
```

Used to classify work.

---

### Priority Labels

```text
priority: low
priority: medium
priority: high
priority: critical
```

Used to indicate urgency.

---

### Area Labels

Examples:

```text
frontend
backend
api
security
testing
documentation
```

Projects may define additional area labels when necessary.

---

## Creating Issues

Issues should contain:

* Clear title
* Problem description
* Expected outcome
* Relevant context
* Supporting screenshots or examples when applicable

Vague issues should be clarified before work begins.

---

## Claiming Work

Before beginning work:

1. Comment on the issue.
2. Request assignment.
3. Wait for confirmation if required by the project.

This helps prevent duplicate work.

---

## Working on an Issue

Contributors should:

* Reference the issue in their branch or Pull Request
* Provide updates when appropriate
* Ask questions if requirements are unclear

Work should remain aligned with the issue scope.

---

## Closing Issues

Issues may be closed when:

* The problem is resolved
* The feature is implemented
* Documentation is updated
* The issue is determined to be invalid
* The issue duplicates existing work

Closure reasons should be documented when possible.

---

## Maintainer Responsibilities

Maintainers should:

* Review new issues
* Apply labels
* Remove duplicates
* Clarify requirements
* Prioritize work
* Close completed issues

See:

* [Maintainer Responsibilities](../contributors/maintainer-responsibilities.md)

---

## Relationship With Roadmaps

Roadmaps define project direction.

Issues define specific work items.

Example:

```text
Roadmap Goal
 ↓
Milestone
 ↓
Issues
 ↓
Pull Requests
```

See:

* [Roadmap Guidelines](roadmap-guidelines.md)

---

## Contributor Expectations

Contributors should:

* Search existing issues before creating new ones
* Keep discussions focused and constructive
* Respect issue ownership
* Communicate progress when working on assigned tasks

Good communication reduces confusion and duplicate effort.

---

## Next Steps

After reading this document:

1. Review [Roadmap Guidelines](roadmap-guidelines.md)
2. Review [Git Workflow](../development/git-workflow.md)
3. Review [Maintainer Responsibilities](../contributors/maintainer-responsibilities.md)

Issues are the foundation of project coordination.

Clear, well-managed issues help contributors collaborate effectively and keep projects moving forward.
