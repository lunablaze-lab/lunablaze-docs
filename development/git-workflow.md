# Git Workflow

This document defines the standard Git workflow for all LunaBlaze projects.

The goal is to maintain a consistent contribution process across repositories and make collaboration predictable for contributors.

---

## Related Documentation

* [Documentation Index](../README.md)
* [Branching Strategy](branching-strategy.md)
* [Commit Conventions](commit-conventions.md)
* [Contributor Onboarding](../contributors/onboarding.md)
* [Issue Management](../project-management/issue-management.md)

---

## Branch Strategy

### Main Branch

```text
main
```

The `main` branch contains stable and reviewed code.

Direct commits to `main` are not allowed.

All changes must be introduced through Pull Requests.

See [Branching Strategy](branching-strategy.md) for branch naming and lifecycle details.

---

## Feature Branches

New work should be created in feature branches.

Format:

```text
feature/<short-description>
```

Examples:

```text
feature/user-authentication
feature/course-progress-tracking
feature/export-reports
```

---

## Bug Fix Branches

Bug fixes should use:

```text
fix/<short-description>
```

Examples:

```text
fix/login-validation
fix/memory-leak
fix/navigation-error
```

---

## Documentation Branches

Documentation updates should use:

```text
docs/<short-description>
```

Examples:

```text
docs/update-readme
docs/api-documentation
```

---

## Workflow

### 1. Fork the Repository

Create a fork of the repository.

---

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/REPOSITORY.git
```

---

### 3. Create a Branch

Example:

```bash
git checkout -b feature/user-authentication
```

---

### 4. Make Changes

Keep changes focused on a single issue whenever possible.

Avoid mixing unrelated changes.

---

### 5. Commit Changes

Use clear and descriptive commit messages.

See [Commit Conventions](commit-conventions.md) for the full format and type definitions.

---

### 6. Push Changes

```bash
git push origin feature/user-authentication
```

---

### 7. Open a Pull Request

Submit a Pull Request against the repository's `main` branch.

Include:

* Summary of changes
* Related issue
* Testing details
* Screenshots when applicable

---

### 8. Participate in Review

Address review comments and update the Pull Request as needed.

---

### 9. Merge

After approval, a maintainer will merge the Pull Request.

---

## Commit Message Convention

Use the following format:

```text
type: description
```

See [Commit Conventions](commit-conventions.md) for complete guidelines, allowed types, and best practices.

Examples:

```text
feat: add user authentication
fix: resolve session timeout issue
docs: update installation guide
refactor: simplify API service
test: add authentication tests
```

---

## Allowed Commit Types

### feat

New functionality.

Example:

```text
feat: add profile management
```

---

### fix

Bug fixes.

Example:

```text
fix: resolve navigation issue
```

---

### docs

Documentation changes.

Example:

```text
docs: update contributor guide
```

---

### refactor

Code improvements without changing behavior.

Example:

```text
refactor: simplify validation logic
```

---

### test

Testing related changes.

Example:

```text
test: add API integration tests
```

---

### chore

Maintenance tasks.

Example:

```text
chore: update dependencies
```

---

## Pull Request Expectations

Each Pull Request should:

* Solve a specific issue
* Be reasonably sized
* Include documentation updates when necessary
* Pass all automated checks
* Follow repository standards

---

## Keeping Branches Updated

Before opening a Pull Request:

```bash
git fetch upstream
git rebase upstream/main
```

Resolve conflicts locally before requesting review.

---

## Protected Branches

The following protections are recommended:

* Require Pull Requests
* Require review approval
* Require passing checks
* Restrict direct pushes

---

## Guiding Principle

Small, focused Pull Requests are easier to review, easier to test, and easier to maintain.

Contributors should aim for clarity and consistency over complexity.

---

## Next Steps

* [Commit Conventions](commit-conventions.md)
* [Branching Strategy](branching-strategy.md)
* [Coding Standards](coding-standards.md)
* [Issue Management](../project-management/issue-management.md)
