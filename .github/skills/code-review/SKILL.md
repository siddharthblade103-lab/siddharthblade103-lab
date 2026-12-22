---
name: code-review
description: Review code and pull requests for correctness, security, and maintainability. Use when reviewing a diff, auditing a change before merge, or responding to review comments.
---

# Code review

- Read the diff with its tests; verify the change does what the description claims.
- Hunt boundaries: empty/zero inputs, separators in strings, deep nesting, overflow, path traversal, duplicate keys, error paths.
- Check security: injection, authz, secrets in code/logs, unsafe deserialization, SSRF.
- Prefer small, focused comments with a concrete example; separate blocking issues from nits.
- Confirm tests fail before and pass after; check for stray files and unrelated formatting.
