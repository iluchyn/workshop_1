---
name: employee-data-is-personal-data
description: Employee records are GDPR personal data; rules for logs, errors, exports and who can see what
metadata:
  type: feedback
---

# Employee data is personal data

2026-10-08 · dev-a

LeoHR holds employee records, promotions, activities and onboarding data. Under GDPR that is personal data.

- Never log personal fields (names, emails) and never put them in error messages.
- That includes CI output and pasted log excerpts: `.gitlab-ci.yml` prints only the log since the restart. Use placeholders in notes, tickets and commit messages.
- Treat logging, exports and new endpoints as sensitive.
- Only the HR roles that need the data should see it. In review, check whether a change widens who can see it, and flag it if so.

**Why:** the data identifies real employees, and logs outlive the request.
**How to apply:** when adding a log line, an error message or an endpoint, ask which personal fields it exposes and to whom.
