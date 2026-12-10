---
name: english-app-sends-no-email
description: leo-english-blazor sends no email; it posts events to LeoHR, which renders HR-editable templates
metadata:
  type: project
---

# The English app sends no email

2026-10-28 · dev-b · decided in IPR-4091

`leo-english-blazor` has no email code at all. It reports events to LeoHR (`POST api/integrations/events`), and LeoHR sends every English email from a template HR can edit. The event-to-template table is in `LeoHR.Server/README.md` (`EnglishLevelChanged` → `english_level_changed`, `EnglishGroupAssigned` → `english_group_assigned`).

Non-obvious parts:

- The English app calls LeoHR after its own save, once, with no retry. If LeoHR is down, that email is lost.
- It sends plain text; LeoHR builds all the HTML. Lists are joined with `\n`, empty optional values are left out, a cleared level is sent as `"-"`.
- A new English email means a new LeoHR event type and template, not code in the English app.
- Release order: LeoHR first, then the English app, or group events fail with 400.
- If a student says the email never came, search the LeoHR log for the send. A failed one looks like `Failed to send email to <address> (+1 in CC) with subject <subject>`. Don't paste real addresses from the log into tickets or notes (see [[employee-data-is-personal-data]]).
