---
name: carried-from-promotion-two-meanings
description: CarriedFromPromotionId is set by carry-over clones AND by adopted pending activities; filters and write guards must tell them apart
metadata:
  type: project
---

# CarriedFromPromotionId means two different things

2026-10-16 · dev-a

`EmployeeActivityEntity.CarriedFromPromotionId` is set by two writers, both in `PromotionActivitiesService` and both called from `PromotionCreation` when a promotion is created. The code comments only describe the first:

- **Carry-over clone.** `AddCarryOverAsync` copies surplus points onto the new promotion as a new row, always `Approved`.
- **Adopted pending activity.** `AdoptOrphanedAsync` moves the employee's `SelfReported` activities from a finished promotion (not `InProgress` or `Ready`) onto the new one, and sets the flag to the old promotion if it is not already set. Activities with no promotion are attached without the flag.

What follows:

- Reads that filter `CarriedFromPromotionId == null` also hide adopted activities. This covers the employee's own list and the integration lookup in `EmployeeActivitiesService`, and the queries in `EmployeeActivityData`. `PromotionMapper` maps `IsCarriedOver` from the flag, so adopted activities show as "carried" on the promotion page.
- `RevertApprovalAsync` refuses any activity with the flag set ("can't be reverted"). An adopted activity that was approved on the new promotion therefore can't be reverted.
- Once an adopted activity is approved, nothing on the row tells it apart from a clone. Before approval, a flagged row that is `SelfReported` can only be adopted.

**Why:** an agent that followed the "exclude carry-over clones" comments blocked a write on an adopted activity.
**How to apply:** don't use the flag as a "this is a clone" test in a write guard. If a rule needs the distinction, add a column for it.
See also [[promotion-delete-adopted-activities]].
