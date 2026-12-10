---
name: promotion-delete-adopted-activities
description: The only promotion delete is the leavers cleanup, and it deletes every activity of those promotions, adopted ones included
metadata:
  type: project
---

# Leavers cleanup deletes adopted activities too

2026-10-16 · dev-a

`PromotionsService.DeleteLeaversPromotions` soft-deletes the open promotions of employees who have left. In the same transaction, `PromotionActivitiesService.DeleteAllForPromotionsAsync` deletes every `EmployeeActivity` of those promotions "whatever its status". That includes activities adopted from an earlier promotion (see [[carried-from-promotion-two-meanings]]), because adoption moves them onto the open promotion.

This is the only place a promotion is deleted. There is no user-facing delete. The foreign keys `PromotionId` and `CarriedFromPromotionId` are `SetNull`, but they don't fire here because the promotion is soft-deleted.

**Why:** the cleanup is meant to drop everything of a leaver's open promotion. An adopted self-reported activity is lost with it, and the employee has left, so nobody sees it again.
**How to apply:** if the cleanup ever needs to keep an employee's own activities, `DeleteAllForPromotionsAsync` has to filter on more than `PromotionId`.
