# Design brief: individual study presence

Selected M1 flow, **10 October 2026**. Use the existing app/components/tokens and [project charter](https://github.com/arudaev/THD-Room-Finder/blob/main/PROJECT-CHARTER.md). The earlier three-prototype comparison is removed. Design the E203 flow directly; user/device review refines it rather than choosing a different product.

## M1 component work

| ID | Deliverable | Required states |
|---|---|---|
| DS-01 | Room activity/relevance row and ranking explanation | No activity, matching degree/batch, unrelated activity, unknown/expired; duration/schedule kept separate; quiet preference |
| DS-02 | Remembered identity/audience setup | Chosen display name, degree/batch, optional handle; sharing explanation/default; decline to local timer; revoke |
| DS-03 | Room-linked individual focus sheet and compact control | Saved E203 start, chosen duration, solo/open, audience summary, active/end, wake-lock status, hidden/grace/expired, resume |
| DS-04 | Cohort badge and building activity marker | Authorized minimal label/name, matching relevance, non-identifying outsider signal; map/list equivalence and collisions |

Solo/quiet is a mode; it can be cohort-visible. Open/group means company welcome, not a multi-participant timer in M1. Audience is independently displayed and remembered. Start should use the stored preference without a setup wizard every time. A private local timer remains accessible.

Room detail shows study activity beneath the availability window. Building markers summarize activity without recoloring the entire building's lecture status. Eligible/sufficient-duration rooms remain the input to ranking; unrelated activity lowers priority, matching activity is labeled and retains priority. A quiet preference demotes all study activity.

## Visual direction

Current `src/styles/tokens/colors.css` already includes blue structural primary, teal free-room status, amber soon and red occupied. Preserve those semantic meanings. Use new restrained identity/activity containers with text/icons, not alert-like full-card fills.

| Family | Proposed light container / text | Proposed dark container / text | Use |
|---|---|---|---|
| Violet | #EDE5FF / #493276 | #3D3058 / #EBDEFF | First cohort/activity accent |
| Apricot | #FFE6D1 / #6A3B16 | #513B2C / #FFDFC5 | Alternate cohort accent |
| Ochre/yellow | #F5EDC8 / #5A4A16 | #494329 / #F7EDB2 | Alternate cohort accent with explicit label |

These are concept values, not new production CSS literals. Implement as semantic tokens with light/dark variants after contrast validation. Colors may repeat: stable cohort labels and names carry meaning. Do not use the warning amber token for identity; distinguish identity chips by icon/shape and placement. Keep blue/slate structural and existing sponsor styling separate.

Calculated text/container contrast for these exact opaque pairs: violet **8.62:1 light / 9.32:1 dark**, apricot **7.77:1 / 8.26:1**, ochre **7.35:1 / 8.36:1**. This verifies the proposed text pairs only; icon boundaries, focus rings, transparency and actual component states still need review before shipping.

Discord is a familiarity reference: unique handle versus chosen display name; later verified organization role/tag can add a short label and appropriate accent. M1 does not implement freely claimed ESN/CC/FF/UAI badges or privileged roles. A chosen color is never authorization.

## Selected-flow review

Review phone and desktop versions of saved E203 → start → matching/nonmatching viewer → solo/open and audience → end/expiry. Include hidden/locked phone and wake-lock off/on. Check EN/DE, long labels, touch/keyboard, screen readers, dark theme and reduced motion. Every marker has a list/detail equivalent.

Use synthetic identities in isolated previews. Label sketches as concept/sample data. No three-way product comparison or mandatory five-student gate precedes delivery. Include operating budgets in component behavior: compact timer updates must not rerender all geometry or drive API calls.

## Later components

Multi-person group timer, slot poll/quorum, pre-planned sessions, organizer tags/events, city places, push and About/support are later briefs. Keep the existing handoff references in research; do not design these as prerequisites to individual focus. Other-campus maps require demonstrated local tasks and can be replaced by a room list/directions card.

## Handoff

For each approved component record typed props/events, token mapping, state inventory, EN/DE copy, responsive variants, accessibility behavior, sample data and design/source parity screenshots. Design can proceed with existing components now; a later design session can refine the same specification. The first issue's architecture/privacy boundary and the integration acceptance tests remain required before rollout.
