# User stories: selected M1 and later scope

Selected **10 October 2026**. [Charter](https://github.com/arudaev/THD-Room-Finder/blob/main/PROJECT-CHARTER.md) governs scope. Documentation IDs are references; real GitHub issues and parent relationships are listed in [Delivery setup](Delivery-Setup.md).

## Main flow

Saved E203 → room detail → start individual focus with remembered identity/audience → matching classmates see relevant activity → unrelated study activity ranks lower → end/expiry clears the signal. No event, poll or multi-person timer is required. Solo/open is mode, not an automatic privacy setting.

## M1 stories

| ID | Story | Acceptance examples | Delivery |
|---|---|---|---|
| RF-01 | I need enough uninterrupted study time. | Teaching eligibility and time/duration constraints precede activity ranking. A short or lecture-occupied room never wins through social relevance. | M1-S4 |
| RF-02 | I want my familiar saved room quickly. | Favorites remain local; E203 stays reachable even with activity. Starting focus is explicit, never inferred from saving a room. | M1-S5 |
| ID-01 | I want the app to remember my degree, batch and chosen identity. | Setup remembers self-declared cohort, display name and explained default audience. Ordinary browsing/local timer need no account. | M1-S2 |
| ID-02 | I may want a familiar handle and color. | Handle is separate from mutable display name; color never grants authority or uniquely identifies a cohort. Names have audience controls. | M1-S2, M1-S5 |
| FS-01 | I want to start focus in my room. | Start uses remembered settings with visible audience summary. One individual active session, chosen duration, optional wake-lock and reachable end action. | M1-S3, M1-S5 |
| FS-02 | I want classmates to notice relevant study activity. | Same-degree/same-batch viewers receive authorized relevance; other viewers get coarse activity. Quiet/solo can be cohort-visible; open means company welcome. | M1-S2, M1-S4 |
| FS-03 | I want old activity to disappear. | Explicit/absolute end and five-minute lease expiry clear marker/order influence; crash/hidden tab needs no unload success. Return after expiry cannot silently revive presence. | M1-S3 |
| RN-01 | I want unrelated busy-ish rooms lower in the list. | Among suitable rooms, unrelated activity follows no-activity/matching activity; duration ranks within buckets. Quiet preference deprioritizes all activity. | M1-S4 |
| SA-01 | I need sharing I understand and control. | Audience is separate from mode; unauthorized names are never returned; private local focus publishes nothing; revoke/delete paths work. | M1-S1–S4 |
| AX-01 | I can complete core tasks without relying on map color or touch. | List equivalent, labels/icons, keyboard/screen reader, EN/DE, dark theme, long text and reduced motion. | M1-S5–S6 |
| OP-01 | I need lightweight focus behavior. | Local timer makes zero heartbeats; screen awake is optional; cadence/cache/selected-campus assets fit measured budgets. | M1-S1, M1-S3, M1-S6 |
| OP-02 | Maintainer needs bounded costs under misuse. | Validate methods/dates, cap session work, authorize operations, use isolation and define degradation/spend response before launch. | M1-S1, M1-S6 |

## Later stories

| Scope | Candidate behavior | Boundary |
|---|---|---|
| M2 group focus | Independent participant leases; group survives one member leaving | Excluded from M1 individual-session implementation |
| M2 advance coordination | Share planned room/time, optional slot poll/quorum, host confirmation and fallback | Planned use is not reservation; calendar export optional |
| M3 organization identity | Verified ESN/CC/FF/UAI-style tags and role colors | Payment/self-entered badge does not establish membership |
| M3 gatherings | Organizer source/venue/time, recurrence, cancellation and moderation | Private offices/residences never inferred from memory |
| M4 places/campuses | Menu/library/museum links, dated festivals and justified campus scenes | Lists/directions may suffice; no automatic mapping project |
| Supporting follow-ups | About/support hub, push, friends or shared preference aggregates | Scope independently when useful; not M1 prerequisites |

## Verification of the chosen direction

Use synthetic matching/nonmatching cohorts in an isolated preview, plus real-device checks of the selected flow. Confirm the distinction between schedule availability, active self-report, mode and audience. Do not require a three-product comparison or a five-student gate before starting delivery. Record usability findings to improve the chosen flow. [Focus lifecycle](Focus-and-Presence.md), [design brief](Design-Session-Brief.md), [operating envelope](Operating-Envelope.md).
