---
name: flow-warnings-single-source
description: All "flow needs attention" warnings come from FlowWarnings.Build; never count them with a separate query
metadata:
  type: project
---

# Flow warnings come from one place

2026-10-27 · dev-b

Every place that says "this flow needs attention" uses `FlowWarnings.Build(flow, isCompleted, context)` (`Features/OnboardingFlows/FlowWarnings.cs`) with the context from `OnboardingFlowData.LoadWarningContext()`:

- the flows list and the flow detail (`warnings` on `OnboardingFlowDto`, via `OnboardingFlowMapper`);
- the banner and row icons on the Flows page (client side, from the same `warnings`);
- the count in Settings → Flow Responsible Person, through `IOnboardingFlowWarnings.CountFlowsWithWarningsAsync` (`Shared/Onboarding/IOnboardingFlowWarnings.cs`, implemented by `OnboardingFlowWarningsService`).

Don't count warnings with a separate query.

**Why:** the Settings line used to, skipped one warning kind, and showed a different number from the Flows banner (IPR-4047, IPR-4077).
