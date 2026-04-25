# Architecture

Both platforms follow MVVM and keep UI, domain, and data as distinct layers. Neither platform has a custom backend — all logic runs on-device against THabella's public API.

---

## Android

### Layer Structure

```
UI (Jetpack Compose + Material 3)
  └── ViewModel (StateFlow + Kotlin Coroutines)
        └── Use Cases (pure Kotlin — no Android imports)
              └── Repository (interface in domain, impl in data)
                    ├── Remote: Retrofit + kotlinx.serialization → THabella
                    └── Local:  Room DB (cache — 24h rooms / 5min events)
```

**Dependency rule:** UI → Domain ← Data. Domain has no Android or framework imports, making use cases and models straightforward to unit test.

### Domain Layer

**Models**

| Model | Purpose |
|-------|---------|
| `Room` | Classroom with ID, ident, building code, floor, capacity, facilities, contact |
| `ScheduledEvent` | An event occupying a room (start, end, duration, type, room ident) |
| `FreeRoom` | `Room` + `freeUntil: LocalDateTime?` — null means free for the rest of the day |
| `Building` | Building code + room count |

**Use Cases**

`GetFreeRoomsUseCase`
1. Fetches all rooms and all events for a given datetime
2. Marks rooms occupied where any event overlaps the query time
3. Computes `freeUntil` for each free room (start of next event)
4. Applies `RoomPriorityPolicy` sort (main-campus teaching rooms first)

`GetRoomScheduleUseCase`
1. Fetches all events for a date
2. Filters by the target room's ident
3. Returns chronologically sorted list

**Repository Interface**
```kotlin
interface RoomRepository {
    suspend fun getAllRooms(): Result<List<Room>>
    suspend fun getRoomById(id: Int): Result<Room>
    suspend fun getScheduledEvents(dateTime: LocalDateTime): Result<List<ScheduledEvent>>
}
```

### Data Layer

**Remote — `ThabellaApiService` (Retrofit)**
- `POST /room/findRooms` → `List<RoomDto>`
- `POST /period/findByDate/{dt}` → `List<PeriodDto>`
- `ignoreUnknownKeys = true` on all DTOs; all fields nullable

**Local — `AppDatabase` (Room DB)**

| Entity | Table | Cache TTL |
|--------|-------|-----------|
| `RoomEntity` | `rooms` | 24 hours |
| `ScheduledEventEntity` | `scheduled_events` | 5 minutes |
| `CacheMetadataEntity` | `cache_metadata` | tracks freshness per key |

**Caching strategy — network-first with local fallback:**
1. Check cache freshness against TTL
2. Fresh and non-empty → return cached data immediately
3. Otherwise → try network; on success, write to cache and return
4. Network failure → return cached data, even if stale
5. Both fail → propagate error to UI

### UI Layer

**ViewModels and UiState**

| Screen | ViewModel | Key state fields |
|--------|-----------|-----------------|
| `HomeScreen` | `HomeViewModel` | `freeRoomCount`, `totalRoomCount`, `isLoading`, `errorMessage` |
| `RoomListScreen` | `RoomListViewModel` | `freeRooms`, `selectedBuilding`, `queryDateTime`, `isLoading` |
| `RoomDetailScreen` | `RoomDetailViewModel` | `roomPresentation`, `events`, `isFreeNow`, `freeUntil`, `occupiedUntil` |

Each ViewModel exposes a single `StateFlow<UiState>` and auto-refreshes every 5 minutes:
```kotlin
viewModelScope.launch {
    while (true) {
        delay(AUTO_REFRESH_INTERVAL_MS)
        refreshSilently()
    }
}
```

**Navigation** — Compose Navigation with three routes:
- `home`
- `room_list`
- `room_detail/{roomId}/{dateTimeEpoch}`

**Date format constants** — two objects keep formatters out of screen composables:
- `AppDateFormats` — API-level patterns used in the data layer
- `UiDateFormats` — display patterns (`TIME`, `DATE_HEADER`, `DATE_TIME_PICKER`) used in screens

### Dependency Injection

Hilt with `@InstallIn(SingletonComponent::class)`:

| Module | Provides |
|--------|---------|
| `NetworkModule` | `Json`, `OkHttpClient` (debug logging gated on `BuildConfig.DEBUG`), `Retrofit`, `ThabellaApiService` |
| `DatabaseModule` | `AppDatabase`, `RoomDao`, `ScheduledEventDao`, `CacheMetadataDao` |
| `RepositoryModule` | Binds `RoomRepositoryImpl` → `RoomRepository` |

---

## iOS

### Layer Structure

```
Features/ (SwiftUI Views + @Observable ViewModels)
  └── Domain/ (Models, RoomRepository protocol, RoomPriorityPolicy)
        └── Data/ (RoomRepository implementation)
              └── ThabellaAPIClient (URLSession async/await → THabella)
```

No third-party dependencies — Foundation and SwiftUI only.

### Domain Layer

**Models** (`Domain/RoomModels.swift`)

| Model | Purpose |
|-------|---------|
| `Room` | Classroom with ident, display name, building, floor, capacity, facilities |
| `ScheduledEvent` | Event with start time, duration, type |
| `FreeRoom` | `Room` + `freeUntil: Date?` — nil means free rest of day |

**Repository Protocol** (`Domain/RoomRepository.swift`)
```swift
protocol RoomRepositoryProviding {
    func getAllRooms() async throws -> [Room]
    func getScheduledEvents(for date: Date) async throws -> [ScheduledEvent]
}
```

**Priority Policy** (`Domain/RoomPriorityPolicy.swift`) — sorts free rooms: main-campus teaching rooms first, secondary venues second, remote buildings last. Reads building metadata from `thd-room-taxonomy.json`.

**Room Presentation** (`Domain/RoomPresentation.swift`) — maps a `Room` to display-ready labels using taxonomy data (building name, campus label, primary/secondary labels).

### Data Layer

`RoomRepository` (`Data/RoomRepository.swift`) — single concrete implementation:
- In-memory cache with TTL-based expiry (rooms: 24h, events: 5min), consistent with Android
- Network-first with local fallback on failure
- `ThabellaAPIClient` wraps `URLSession` with `async/await` and `Codable` JSON decoding

### Features

| Feature | View | ViewModel |
|---------|------|-----------|
| Home | `HomeView` | `HomeViewModel` |
| Room List | `RoomListView` | `RoomListViewModel` |
| Room Detail | `RoomDetailView` | `RoomDetailViewModel` |

Each ViewModel is `@Observable` and runs a background `Task` for 5-minute auto-refresh, mirroring the Android pattern.

### App Intents (Siri / Shortcuts)

`Intents/` exposes:
- `FindFreeRoomsIntent` — returns the current prioritised free-room list; works with Siri
- `OpenRoomIntent` — deep-links to a room's detail screen

Backed by `RoomEntity` with Siri suggestions drawn from cached room data.

---

## Shared: Room Taxonomy

`shared/thd-room-taxonomy.json` is consumed by both platforms at runtime. It defines the canonical metadata for every building, campus, and room type at THD.

| Key | Contents |
|-----|---------|
| `buildings` | 28 entries — campus, site, display name, `isMainCampus`, regex patterns |
| `campuses` / `sites` | Campus/site hierarchy |
| `roomCodePatterns` | Regex patterns for normalising raw room codes from the API |
| `roomKinds` | Room type definitions (lecture hall, lab, seminar room, …) |
| `visibilityRules` | Default visibility per room pattern |
| `exceptionRules` | Per-room overrides for building label, kind, visibility, campus |

**Visibility classes** (used by both platforms to decide what to show by default):

| Class | Meaning |
|-------|---------|
| `teaching_room` | Regular classrooms — shown by default |
| `secondary_venue` | Labs, seminar rooms — shown in expanded view |
| `exclude_default` | Admin, server, storage rooms — hidden by default |
| `unknown` | Unrecognised room code pattern |

**`isMainCampus`** — flag on `buildings` entries marking the 9 Deggendorf main-campus buildings. Used by `RoomPriorityPolicy` on both platforms to rank free rooms.

Schema: `shared/thd-room-taxonomy.schema.json` (JSON Schema 2020-12).

---

## Cross-Platform Comparison

| Concern | Android | iOS |
|---------|---------|-----|
| Language | Kotlin | Swift |
| UI framework | Jetpack Compose | SwiftUI |
| ViewModel | `ViewModel` + `StateFlow` | `@Observable` class |
| Async | Coroutines + `suspend` | `async/await` + `Task` |
| Networking | Retrofit + kotlinx.serialization | `URLSession` + `Codable` |
| Local cache | Room DB (SQLite) | In-memory with TTL |
| DI | Hilt | None (manual construction) |
| Auto-refresh | `while(true) { delay(…) }` coroutine | Background `Task` loop |
| Room taxonomy | `kotlinx.serialization` from assets | `JSONDecoder` from bundle |
