# Product direction: study in a familiar room, visible to classmates

Selected **10 October 2026** from the maintainer's clarified flow. The repository [project charter](https://github.com/arudaev/THD-Room-Finder/blob/main/PROJECT-CHARTER.md) is the scope authority. This supersedes the earlier three-concept comparison and invitation-first recommendation.

## The first experience

A student saves E203, arrives, opens its detail and starts individual focus. The app remembers their chosen identity, degree and batch. Within the audience selected during setup, classmates see a relevant room-level activity signal. Other room seekers may see a coarse indication that someone is studying there. This complements THabella's teaching schedule; it does not reserve a classroom or measure physical occupancy.

Solo/quiet and open/group describe social intent. Audience is separate. Solo need not mean invisible: a student can study individually while classmates see a minimal cohort signal. Open/group indicates company is welcome and can broaden visibility; it is still one individual's session in M1. Names appear only to an explicitly permitted audience. A private local timer remains available.

Suitable rooms without activity or with relevant same-degree/same-batch activity remain ahead of unrelated active rooms. Duration ranks within activity buckets. Eligibility, lecture conflicts and requested usable time are checked first. Saved rooms remain reachable. A quiet preference deprioritizes all activity; expiry removes ranking influence.

## Fit into the existing app

Keep Campus / Rooms / Saved. Start from the existing room detail, including saved rooms. Add a compact active-session control, activity badge/list row and restrained building marker. Do not require a new event composer, poll, group timer or a separate social feed to begin focus.

Current source already supports EN/DE and Material 3 colors: blue primary, teal availability, amber soon and red occupied. Improve discoverability and reuse existing tokens. Proposed additional identity accents are violet, apricot and ochre/yellow, labeled and distinct from availability; exact values require contrast checks. Organization roles/tags follow later with verification.

## Architecture and delivery

Accountless browsing/favorites/local timer stay intact. Shared identity/presence needs a narrow separate service, with Supabase Auth/Postgres/RLS recommended subject to entitlement, environment and operating-budget verification. Keep the THabella proxy separate. One active session per identity, server-time leases, explicit end/expiry and audience-filtered summaries bound the first service.

Use main as production trunk, PR-specific Vercel previews, and native GitHub stacks for actual dependent child tasks. Contributors get coherent issues, parent/sub-issue relationships and a project board. Maintainer merges. No fake users in production or paid database branches provisioned during this planning pass.

## Later scope

Multi-person focus, time polls, planned sessions, organization tags/roles and events are later epics. City places and additional maps follow demonstrated usefulness. myTHD remains responsible for academic timetables, grades, email and official services; existing WhatsApp/Instagram/Teams/Discord remain useful communication destinations. No club partnership, fee or official endorsement is claimed.

## Documentation map

- [Project charter](https://github.com/arudaev/THD-Room-Finder/blob/main/PROJECT-CHARTER.md) and [delivery conventions](https://github.com/arudaev/THD-Room-Finder/blob/main/CONTRIBUTING.md): selected scope, ownership, commits, branches, PRs and stacks.
- [Focus behavior](Focus-and-Presence.md), [user stories](User-Stories.md), [roadmap](Product-Roadmap.md), [architecture](Future-Architecture.md), [design brief](Design-Session-Brief.md).
- [Market research](Market-Research.md), [interaction references](Interaction-Research.md), [map coverage](Map-Expansion.md), [operating envelope](Operating-Envelope.md), [collaboration](Open-Source-Collaboration.md).
- [Scope decision history](Product-Options.md): why the earlier three-prototype framing was removed.

Research findings remain evidence with limits; they do not override the selected scope. The wiki is a separate Git submodule. GitHub planning is now authorized; feature implementation follows the tracked delivery tasks.
