---
name: bug-fix-and-test
description: Fix bugs with evidence. Use when debugging, auditing utility code for defects, or adding regression tests in TypeScript, JavaScript, Python, or Kotlin projects.
---

# Bug fix and test

1. **Reproduce first.** Write the smallest failing test or script. Confirm it fails for the reason you think, not a setup error.
2. **Find root cause.** Trace the value through the code; check boundaries (0, empty, separators in strings, deep nesting, overflow, signed zero, path traversal, duplicate keys).
3. **Minimal fix.** Prefer the smallest change at the root cause. Preserve existing behavior for normal inputs and document any intentional behavior change.
4. **Regression test.** Name it after the behavior, assert exact outputs, and keep it in the existing test file/style.
5. **Verify.** Run the focused test file, then related tests, lint, and type checks. Check `git diff` for stray changes before committing.
6. **Report honestly.** State what was tested, what was not, and any pre-existing failures (verify by stashing your change).
