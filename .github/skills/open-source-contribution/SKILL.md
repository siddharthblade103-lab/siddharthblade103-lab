---
name: open-source-contribution
description: Make quality contributions to large open-source projects. Use when finding an issue, auditing a codebase for a bug, preparing a fork/branch, or writing a pull request for an upstream repository.
---

# Open-source contribution

## Workflow

1. **Pick real work.** Prefer maintainer-labeled issues (`good first issue`, `help wanted`, `ready for work`) or a demonstrable bug you found by auditing pure utility code. Check the issue for linked pull requests and recent comments first — never submit a duplicate of an open PR.
2. **Respect project rules.** Read `CONTRIBUTING.md`, the PR template, and any AI-assistance policy. Disclose AI help honestly and review every line yourself. Do not sign CLAs or attestations on behalf of the account owner.
3. **Reproduce before fixing.** Write a failing test or small reproduction that proves the bug on unmodified code.
4. **Minimal fix.** Change only what the bug requires. No speculative refactors, snapshot churn, or unrelated formatting. Keep public API stable unless the bug requires otherwise.
5. **Regression test.** Add a focused test in the project's existing style that fails before and passes after the fix. Run only the relevant test file first, then lint/type checks the project uses.
6. **Branch and PR.** Use a descriptive branch (`fix/<short-name>`) and conventional title (`fix(scope): ...`). The PR body explains the bug, the fix, and the test evidence in your own words.
7. **Follow up.** Respond to review comments promptly, push fixups to the same branch, and never open a second PR for the same change.

## Quality bar

- A test-only change for already-correct behavior is not a bug fix.
- If the only findings are speculative, stop and say so instead of inventing work.
- Contributor credit appears after merge — optimize for maintainer review, not PR count.
