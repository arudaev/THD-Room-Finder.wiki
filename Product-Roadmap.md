# Delivery roadmap

Selected scope, **10 October 2026**. [Charter](https://github.com/arudaev/THD-Room-Finder/blob/main/PROJECT-CHARTER.md) governs M1; [CONTRIBUTING](https://github.com/arudaev/THD-Room-Finder/blob/main/CONTRIBUTING.md) defines delivery. GitHub planning/configuration is now authorized. Dates are not release promises.

## M0: make contribution and review concrete

Finalize scope, sensible commits, issue/epic/sub-issue conventions, native GitHub stacks, the project board and lifecycle rules. Update CI for every stacked PR base. Provide issue/PR templates and document preview/database isolation. This planning task does not implement the focus feature or provision databases.

## M1: individual study presence and cohort-aware discovery

| Child | Deliverable | Acceptance focus |
|---|---|---|
| M1-S1 | Architecture, preview isolation and operating controls | Minimal shared-service boundary; auth/RLS, budgets, synthetic seeds and migration plan; no production changes |
| M1-S2 | Remembered student identity and audience setup | Degree/batch, chosen display name, optional handle, explicit default audience; accountless room use retained |
| M1-S3 | Individual focus lifecycle and expiring presence | One active room session; start/end; absolute end and five-minute grace; wake-lock status; no group leases |
| M1-S4 | Activity-aware room ordering and authorized summaries | Suitability first; unrelated activity demoted; same-degree/same-batch relevance; quiet option; expiry removes influence |
| M1-S5 | Room/list/map focus components and semantic color | Saved-room start, session control, badges, EN/DE, accessible list equivalent and contrast-checked identity accents |
| M1-S6 | Integrated privacy, cost and device verification | Cross-audience reads, reconnect/expiry, request budgets, cold/warm flow, phone/desktop and regression checks |

M1-S1 precedes service/identity implementation. Identity precedes shared-session ownership; lifecycle and audience summaries precede integrated ranking. The design specification can proceed alongside architecture. Use native stacks only for real dependencies; do not create empty branches or force independent tasks into six layers. Prefer several meaningful layers with clear issue ownership.

Completion is the selected E203 flow working end-to-end, not a timer-only demo or six closed issues. Check room eligibility/schedule constraints remain intact. No mandatory alternative-product comparison is required.

## Later epics

- **M2: group and advance coordination.** Multiple participant leases/timers, time polls, quorum, planned intention, room fallback and optional calendar. Group continuity is not part of M1.
- **M3: organizations and gatherings.** Verified membership/host roles and short tags, source-backed events, organizer-owned updates and moderation. Payment is not identity verification.
- **M4: useful place/campus coverage.** Reviewed Deggendorf amenities/culture and dated festivals; other-campus lists/directions first, full maps only with local need. Manual GeoJSON preparation is sufficient.

Notifications, monetization, friends and wider discovery are future capabilities to scope when needed, not implicit M1 requirements. Keep myTHD's academic role separate.

## Validation and operating limits

Test the chosen flow directly: find a saved room, start solo with cohort visibility, inspect from matching/nonmatching viewers, switch open/audience, end, hide/return and expire. Check duration/lecture boundaries and quiet-mode order. Use synthetic cohorts in isolated environments; no attendance claims from heartbeat data.

A local timer needs no heartbeats. Candidate shared renewal is 60 seconds with roughly five-minute TTL; compare against the earlier 30-second workload model. Select based on expiry behavior, actual provider rates and measured device/network use. [Operating envelope](Operating-Envelope.md).

Before service activation, verify Supabase entitlement, separate preview credentials, RLS, retention, migration behavior and budget. Keep previews accessible for maintainer device testing without exposing production identities. GitHub setup is part of M0; feature/database implementation starts in its own tracked work.
