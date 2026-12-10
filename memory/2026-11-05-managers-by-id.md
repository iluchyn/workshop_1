---
name: managers-resolved-by-employee-api-id
description: HR and project managers are resolved by Employee API id, active people only; what happens when one is missing
metadata:
  type: project
---

# Managers are found by Employee API id, not by name

2026-11-05 · dev-c · IPR-4126

The Employee API returns `managerId` and `hrManagerId`. It matches the manager's name to an employee itself, and leaves the id empty when the name is ambiguous. LeoHR works with ids only:

- `ManagerId` / `HrManagerId` go `EmployeeJson` → `ApiEmployee` → `EmployeeRef`.
- `EmailService` resolves the HR manager, the project manager and their managers (`HrManagersManager`, `ProjectManagersManager`) with `IEmployeeLookup.GetByIdAsync`, through its private `FindActive` helper.
- `GetByIdAsync` returns **active people only** (`EmployeeLookup.cs`). A manager who has left is not emailed. (An earlier note said leavers still resolve; that was wrong.) Callers that need leavers use `GetNamesByIdsAsync` or `GetActiveFlagsByIdAsync`.
- An unresolved role is dropped with a warning: `Email {TemplateId} for employee {EmployeeId} is sent without {Role}: no active person found`. If no To recipient is left, the send fails with 400 (`BusinessRuleError`).
- The name lookups `GetEmailsByFullNamesAsync`, `GetActiveByFullNameAsync` and `FindSingleEmailByName` are removed, and LeoHR has no "exactly one match" check any more. Names are kept only for display, filters and the promotion's `HrManager` snapshot.

Known gap: a renamed manager is still missed, because the HR spreadsheet keeps the old name. Accepted for now.

**Why:** with name matching, a renamed manager or a namesake made emails go out without them or to the wrong person.
