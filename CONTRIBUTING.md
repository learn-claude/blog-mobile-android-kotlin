# Contributing to blog-mobile-android-kotlin

## Branching Strategy

- `main` — production-ready, protected (PR only)
- Feature branches: `feat/<description>`
- Bug fixes: `fix/<description>`

## Workflow

1. Create a feature branch from `main`
2. Make changes with clear commit messages (Conventional Commits)
3. Open a PR — fill out the PR template
4. Pass CI checks (lint, test, build)
5. Get approval and squash merge

## Commit Convention

```
feat(auth): add Google Sign-In integration
fix(session): handle token expiry on background
test(auth): add unit tests for OTP validator
```

## Local Setup

See [README.md](./README.md) for installation instructions.

## Code Style

- ktlint enforced
- Kotlin Coding Conventions
- Run `./gradlew ktlintCheck` before committing

## Questions?

Open a GitHub issue or check [blog-docs](https://github.com/learn-claude/blog-docs).
