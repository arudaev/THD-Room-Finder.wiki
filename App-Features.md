# Current app features

Updated 10 October 2026 from current source and limited browser review. Social proposals are in [Product direction](Product-Direction.md).

- **Campus:** select buildings on the implemented Deggendorf 2.5D map and inspect free rooms/amenities. Not every remote room-list location is mapped.
- **Rooms:** remaining duration, search, building/capacity/type filters and time selection. Domain ranking is duration-first; favorites and filters affect presentation.
- **Plan ahead:** when closed, choose the next opening suggestion or a date/time.
- **Detail:** capacity, facilities, schedule, available contact and local saving.
- **Saved:** return to favorite rooms and inspect status.
- **Appearance:** adaptive navigation, themes and EN/DE; room codes stay unchanged.
- **Delivery:** installable cached PWA and Capacitor Android. Cached data is not live occupancy.

Eligibility uses teaching-week schedules and venue exclusions. No schedule entry does not prove physical access, permission for a public event, or exclusive use.

One preview list/detail observation remains unverified, and the maintainer reports current availability is reliable; see [research](Market-Research.md). It is not a confirmed defect or roadmap blocker. Installation, offline behavior, themes and bilingual flows were identified in source but not exhaustively device-tested in this documentation task.

EN/DE already exists: saved locale takes priority, otherwise German browser language selects German. Language discoverability deserves testing. Focus timers, shared cohort signals, friends, event overlays, town places and an About/support hub are [future proposals](Product-Direction.md), not current features.
