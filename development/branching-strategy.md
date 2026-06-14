# Branching Strategy

This document defines the branching strategy used across LunaBlaze projects.

The goal is to maintain predictable development workflows and simplify collaboration.

---

## Related Documentation

* [Documentation Index](../README.md)
* [Git Workflow](git-workflow.md)
* [Commit Conventions](commit-conventions.md)
* [Issue Management](../project-management/issue-management.md)

---

## Primary Branch

### main

The `main` branch contains stable, reviewed code.

Direct commits are not permitted.

All changes must be introduced through Pull Requests.

---

## Branch Types

### Feature Branches

Used for new functionality.

Format:

```text
feature/<description>
```

Examples:

```text
feature/user-authentication
feature/export-reports
```

---

### Fix Branches

Used for bug fixes.

Format:

```text
fix/<description>
```

Examples:

```text
fix/login-validation
fix/navigation-bug
```

---

### Documentation Branches

Used for documentation work.

Format:

```text
docs/<description>
```

Examples:

```text
docs/update-readme
docs/add-api-guide
```

---

### Chore Branches

Used for maintenance tasks.

Format:

```text
chore/<description>
```

Examples:

```text
chore/update-dependencies
chore/cleanup-config
```

---

## Branch Lifecycle

```text
main
 ↓
Create Branch
 ↓
Develop
 ↓
Pull Request
 ↓
Review
 ↓
Merge
```

---

## Branch Naming Guidelines

Branch names should:

* Be lowercase
* Use hyphens when necessary
* Clearly describe the work

Avoid:

```text
new-feature
test
branch1
temp
```

---

## Protected Branches

Recommended protections:

* Require Pull Requests
* Require review approval
* Require passing checks
* Restrict direct pushes

---

## Next Steps

* [Git Workflow](git-workflow.md)
* [Issue Management](../project-management/issue-management.md)
