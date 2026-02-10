# Architecture

THD Room Finder follows **Clean Architecture** with three distinct layers and the **MVVM** (Model-View-ViewModel) pattern for the UI layer. Data flows unidirectionally from the UI down through domain logic to data sources.

## Layer Overview

```
┌──────────────────────────────────────────────────┐
│                    UI Layer                       │
│          Jetpack Compose + Material 3             │
│   Screens, Components, Navigation, ViewModels     │
├──────────────────────────────────────────────────┤
│                  Domain Layer                     │
│      Use Cases, Models, Repository Interfaces     │
├──────────────────────────────────────────────────┤
│                   Data Layer                      │
│   Remote: Retrofit + kotlinx-serialization        │
│   Local:  Room Database (caching + offline)        │
│   Repository Implementations                      │
├──────────────────────────────────────────────────┤
│               THabella Public API                 │
│          thabella.th-deg.de/thabella/opn/          │
└──────────────────────────────────────────────────┘
```

### Dependency Rule

- **UI** depends on **Domain**
- **Data** implements **Domain** interfaces
- **Domain** depends on nothing — it contains pure business logic

This means domain models and use cases have zero Android framework dependencies and are easy to unit test.

## Domain Layer

### Models

| Model | Purpose |
|-------|---------|
| `Room` | A classroom/study room with ID, name, building code, floor, capacity, equipment, contact info |
| `ScheduledEvent` | An event occupying a room at a specific time (start, end, duration, type) |
| `FreeRoom` | Wraps a `Room` with `freeUntil: LocalDateTime?` — null means free for the rest of the day |
| `Building` | A building with its code and room count |

### Use Cases

**`GetFreeRoomsUseCase`**

1. Fetches all rooms and all events for the given datetime
2. Identifies which rooms are currently occupied (event overlaps the query time)
3. Filters them out
4. Computes `freeUntil` for each remaining room (the start time of the next event)
5. Sorts results: free-all-day rooms first, then by longest availability, then by building and name

**`GetRoomScheduleUseCase`**

1. Fetches all events for the given datetime
2. Filters by the target room's identifier
3. Sorts chronologically

### Repository Interface

`RoomRepository` defines three suspend functions returning `Result<T>`:

```kotlin
suspend fun getAllRooms(): Result<List<Room>>
suspend fun getRoomById(id: Int): Result<Room>
suspend fun getScheduledEvents(dateTime: LocalDateTime): Result<List<ScheduledEvent>>
```

## Data Layer

### Remote (API)

`ThabellaApiService` is a Retrofit interface with two POST endpoints:

- `POST /room/findRooms` — returns all 289 rooms
- `POST /period/findByDate/{dateTime}` — returns events for a date

DTOs (`RoomDto`, `PeriodDto`) use `kotlinx.serialization` with `ignoreUnknownKeys = true` and nullable fields for defensive parsing.

**Key quirk:** `PeriodDto.room_ident` is `Map<String, String>` (room ID → display name). One event can occupy multiple rooms, so mapping one `PeriodDto` produces N `ScheduledEvent` objects.

### Local (Room Database)

`AppDatabase` with three tables:

| Entity | Table | Purpose |
|--------|-------|---------|
| `RoomEntity` | `rooms` | Cached room data |
| `ScheduledEventEntity` | `scheduled_events` | Cached events, keyed by `dateKey` |
| `CacheMetadataEntity` | `cache_metadata` | Tracks cache freshness per key |

### Caching Strategy

`RoomRepositoryImpl` uses a **network-first with local fallback** pattern:

1. Check if local cache is fresh (within TTL)
2. If fresh and non-empty → return local data
3. Otherwise → try network call
4. On success → update local cache + metadata
5. On network failure → fall back to local data (even if stale)

**TTLs:**
- Rooms: **24 hours** (room list rarely changes)
- Events: **5 minutes** (schedules change throughout the day)

### Mappers

- `RoomDto.toDomainModel()` — extracts building code, floor number, display name, facilities list from raw DTO fields
- `PeriodDto.toDomainModels()` — expands one period into N scheduled events (one per room), computes end time from start + duration
- `Room.toEntity()` / `RoomEntity.toDomainModel()` — domain ↔ database conversions
- `ScheduledEvent.toEntity()` / `ScheduledEventEntity.toDomainModel()` — domain ↔ database conversions

## UI Layer

### Navigation

Three routes managed by Compose Navigation:

| Route | Path | Arguments |
|-------|------|-----------|
| `Home` | `"home"` | — |
| `RoomList` | `"room_list"` | — |
| `RoomDetail` | `"room_detail/{roomId}/{dateTimeEpoch}"` | Room ID + query time as epoch seconds |

### ViewModels

Each ViewModel holds a `StateFlow<UiState>` and provides event handlers:

**`HomeViewModel`**
- Loads free room count and total room count at current time
- Provides `loadData()` and auto-refresh every 5 minutes

**`RoomListViewModel`**
- Loads free rooms for a selected datetime
- Client-side building filter
- `setDateTime()` / `resetToNow()` for time-based queries
- Auto-refresh every 5 minutes

**`RoomDetailViewModel`**
- Receives `roomId` and `dateTimeEpoch` from navigation arguments
- Loads room info + daily schedule
- Computes current occupancy status and `freeUntil`
- Auto-refresh every 5 minutes

### Auto-Refresh

Each ViewModel launches a coroutine on init:

```kotlin
viewModelScope.launch {
    while (true) {
        delay(AUTO_REFRESH_INTERVAL_MS) // 5 minutes
        refreshSilently()
    }
}
```

This keeps displayed data current without user interaction.

## Dependency Injection

Hilt provides three modules:

| Module | Provides |
|--------|----------|
| `NetworkModule` | `Json`, `OkHttpClient`, `Retrofit`, `ThabellaApiService` |
| `DatabaseModule` | `AppDatabase`, `RoomDao`, `ScheduledEventDao`, `CacheMetadataDao` |
| `RepositoryModule` | Binds `RoomRepositoryImpl` → `RoomRepository` |

All are `@InstallIn(SingletonComponent::class)` for app-wide singletons.
