# Individual focus and cohort-aware room presence

Selected M1 scope, **10 October 2026**. [Project charter](https://github.com/arudaev/THD-Room-Finder/blob/main/PROJECT-CHARTER.md) supersedes private-first/invitation-first proposals. Group timers and multi-participant continuity are later scope.

## Selected room flow

Saved E203 → room detail → Start focus → individual session. The app remembers chosen name, degree/batch and default audience from setup. The start control shows the audience; it need not repeat setup on every session. Private local focus remains available without sharing or account creation.

**Solo/quiet** means individual study. With cohort sharing enabled, relevant classmates see a room-level signal and permitted degree/batch label. Other room seekers may receive coarse study activity for ranking, without private identity fields. **Open/group** means company welcome and may use a broader selected audience. In M1 it is still one individual's session, not a multi-person timer. Names are an explicit audience choice; colors alone do not identify or authorize users.

Keep private favorites, explicitly shared preferences (later), future plans (later) and active self-reported sessions distinct. A favorite does not publish attendance. THabella teaching availability is a separate schedule layer. Focus grants no reservation or exclusive access.

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Setup
    Setup --> Active: Start in selected room and audience
    Active --> Grace: Page hidden or renewal lost
    Grace --> Active: Return before expiry
    Active --> Ended: Explicit end or duration reached
    Grace --> Expired: Last renewal plus five minutes
    Expired --> Setup: Choose a new segment
    Ended --> [*]
```

One active room session per identity. Moving rooms needs an explicit transition. Use server time, an absolute session end and a five-minute lease. Candidate renewal is 60 seconds; the earlier 30-second example is a cost comparison. Final cadence follows measured behavior/budgets, not timer animation.

Hidden pages stop renewal under the selected prototype model and pause personal focus credit. Return before expiry may resume; return after expiry cannot silently restore old presence. Explicit end revokes when received; lost requests/crashes expire without unload or a punctual cleanup job. Readers remove expired marker/ranking influence.

A visible HTTPS page can request screen wake lock, but the browser/device may refuse or release it. Keep it optional with status/off controls. Opening notes in another tab can trigger grace; verify that tradeoff on phones. [MDN wake lock](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Wake_Lock_API), [visibility guidance](https://developer.mozilla.org/en-US/blog/using-the-page-visibility-api/).

## Discovery and ranking

Apply teaching eligibility, chosen time/duration and schedule constraints first. Among suitable rooms, no activity and matching same-degree/same-batch activity form the preferred bucket; unrelated active rooms rank below. Within buckets preserve duration-first ranking and stable tie-breaking. Label relevant activity; solo/quiet does not invite interruption automatically.

A quiet preference can deprioritize all activity. Saved rooms remain directly reachable. Expiry removes ranking influence. Shared-data failure returns to ordinary schedule ranking with activity unknown, not a claim of physical emptiness. Room detail puts permitted study information below availability; a building marker never makes the whole building lecture-occupied.

## Identity and authorization

Store chosen display identity and self-declared degree/cohort; a stable handle is optional and separate from display name. Setup explains sharing and remembers a default audience. Matching viewers receive permitted relevant information; unrelated viewers receive only the coarse signal required by policy. Broader labels/names need explicit audience settings.

Enforce audience on reads/writes and return authorized summaries; never download private names and hide them with CSS. Cohort labels can identify individuals: explain peer visibility and support revocation. No public attendance history. Organization tags/role colors are later verified membership, not arbitrary authority.

Candidate records: `StudentIdentity`, `AudiencePreference`, `FocusSession` and single-owner/device-scoped lease. Keep local favorites separate. Recommend narrow Supabase Auth/Postgres/RLS with server-validated operations; verify grants, tenancy, limits and budget before activation. Local timer makes zero heartbeat calls. [Operating envelope](Operating-Envelope.md).

## Later capabilities

Independent participant leases/group continuity are M2. Planned windows/polls, friends, shared preference aggregates, verified organization tags and event publishing are later stories, not prerequisites to M1.

## Acceptance examples

- Start from saved E203 with remembered degree/batch and visible audience summary; no event/poll setup.
- Matching/unrelated synthetic users receive different authorized summaries; private local focus publishes nothing.
- Solo/open changes intent without silently broadening the shown audience.
- Lecture-occupied/too-short rooms never become suitable through social relevance.
- Unrelated activity lowers priority, matching activity is labeled, quiet preference demotes all activity.
- Explicit end, absolute end and five-minute expiry remove marker/ranking influence.
- EN/DE, phone/desktop, accessible list controls, bounded requests and optional wake lock work.
