---
name: sdlc-code-review
description: Use when asked to review code, audit changes, or critique a pull request or patch before merging.
---

# Automated Code Review Workflow

## 1. Scope & Diff Analysis
Determine the review target first using `git status` and `git branch --show-current`:
- **Uncommitted working tree changes**: Run `git diff HEAD` (and inspect untracked files).
- **Feature branch / PR review**: Compare against the base branch using `git diff <base-branch>...HEAD` (e.g., `git diff main...HEAD`).

Review changes along five critical dimensions:
1. **Architecture & Boundaries**: Does this change violate layer separation or introduce cyclic dependencies?
2. **Reliability & Observability**: Are nullability, network timeouts, graceful shutdown/cleanup, resource leaks, and structured error logging (no silent failure swallowing) handled?
3. **Security**: Are external boundaries enforcing AuthN → AuthZ (including object/tenant ownership) → strict input validation before business logic? Do error paths fail closed without leaking secrets, PII, or stack traces?
4. **Performance**: Are there unnecessary allocations, N+1 query patterns, or unindexed lookups?
5. **Test Completeness**: Are edge cases and failure paths tested?

## 2. Structured Review Output
Apply strict severity calibration and zero quota padding: do **not** invent cosmetic nitpicks to appear thorough (if the diff is clean and well-tested, approve it directly), and never give minor style suggestions the same weight as blocking bugs, security flaws, or architectural regressions.

Provide the findings in GitHub Markdown:
- **Summary**: Concise overview of the changes.
- **Critical Issues**: High-severity bugs, security risks, or breaking changes.
- **Suggestions / Optimizations**: Non-blocking improvements for readability or efficiency.
- **Verification Verdict**: Approve, Request Changes, or Comments.
