---
name: duplicate-errors-are-409
description: All duplicate-resource failures return 409 via DuplicateResourceError; other business-rule failures are 400
metadata:
  type: project
---

# 409 is only for duplicates

2026-10-19 · dev-b

Every duplicate-resource failure returns 409 on every endpoint: `DetermineStatusCode` in `Shared/Extensions/ResultExtensions.cs` maps `DuplicateResourceError` to `Conflict` (body has `errorCode: DUPLICATE_RESOURCE`). Everything else that breaks a business rule is `BusinessRuleError`, which is 400.

- Rules that look like duplicates but aren't (`OverallActiveSubmittedOnce`, `AlreadyCompletedInLevel`) stay 400 with `BusinessRuleError`.
- Don't bring back a separate conflict/in-use error class for 409.

**Why:** IPR-4026 added a `ConflictError` so one endpoint returned 409 while other duplicates returned 400; IPR-4040 deleted it.
