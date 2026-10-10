# Current architecture

Updated 10 October 2026 from current source. v2 is a single React/TypeScript Vite application delivered as an installable PWA and Capacitor Android app. Native v1 Android/iOS code is historical under `v1-native`.

```mermaid
flowchart TD
    R[React features and shared state] --> C[Material 3 components and tokens]
    R --> D[Pure domain rules]
    R --> A[Data adapters and defensive mappers]
    R --> L[Local favorites and preferences]
    R --> M[SVG campus map]
    A --> P[Web CORS and cache proxy]
    A --> N[Android Capacitor HTTP]
    P --> T[THabella]
    N --> T
```

`src/domain/` owns availability, durations, eligibility, filters, campus mapping and opening-hours rules. It imports no React/network code; business-rule changes require Vitest coverage. Data adapters parse nullable DTOs and cache results. RoomDataContext shares query time, refresh and data; other providers own favorites, filters, locale and theme.

AppShell routes Campus (`/`), Rooms (`/rooms`), Saved (`/saved`) and detail (`/room/:ident`). Campus uses the implemented SVG 2.5D CampusMap with geometry, context, availability and amenity glyphs. Its geographic scope is narrower than the full room list.

The PWA config precaches the shell and uses network-first API caching. Caches do not guarantee current upstream data. The API functions are a thin proxy, not a community service. There are no application accounts or persistent social records.

See the repository README/CLAUDE.md for commands and API details, [features](App-Features.md) for behavior, and [future architecture](Future-Architecture.md) for unapproved coordination-service proposals.

The renderer is reusable, but acquisition tooling, multipart geometry handling and campus-specific mapping/layout need work before expansion is repeatable. [Map reuse assessment](Map-Expansion.md). Shared focus/presence is a proposed separate service capability; it is not part of this architecture.
