# CLAUDE.md — THD Room Finder

> THD Room Finder Android application.

## Project Overview

**THD Room Finder** is a native Android app that helps students at Technische Hochschule Deggendorf (THD) find free study rooms in real-time. It queries THD's public scheduling system **THabella** (`thabella.th-deg.de`) and cross-references occupied rooms against all known rooms to show which classrooms are currently available.

**Key principle:** No custom backend. The app talks directly to THabella's public `/opn/` endpoints and does all logic on-device.

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   UI Layer                       │
│         Jetpack Compose + Material 3             │
│  (Screens, Components, Navigation, ViewModels)   │
├─────────────────────────────────────────────────┤
│                Domain Layer                      │
│     (Use Cases, Models, Repository Interfaces)   │
├─────────────────────────────────────────────────┤
│                 Data Layer                        │
│  Remote: Retrofit + Kotlin Serialization          │
│  Local:  Room DB (caching + offline support)      │
│  Repository Implementations                       │
├─────────────────────────────────────────────────┤
│              THabella Public API                  │
│         thabella.th-deg.de/thabella/opn/          │
└─────────────────────────────────────────────────┘
```

**Pattern:** MVVM with Clean Architecture layers. Unidirectional data flow (UDF).

## Tech Stack

| Component | Technology |
|---|---|
| Language | Kotlin (target latest stable) |
| UI | Jetpack Compose + Material 3 |
| Navigation | Compose Navigation |
| Networking | Retrofit 2 + OkHttp |
| Serialization | Kotlin Serialization (`kotlinx.serialization`) |
| Local DB | Room (for caching schedules and room lists) |
| DI | Hilt (Dagger) |
| Async | Kotlin Coroutines + Flow |
| Min SDK | 26 (Android 8.0) |
| Target SDK | Latest stable (35+) |
| Build | Gradle with Kotlin DSL (`.kts`) |

## Project Structure

```
app/
├── src/main/
│   ├── java/de/thd/roomfinder/
│   │   ├── data/
│   │   │   ├── remote/          # Retrofit API interfaces & DTOs
│   │   │   ├── local/           # Room DB entities, DAOs, database
│   │   │   └── repository/      # Repository implementations
│   │   ├── domain/
│   │   │   ├── model/           # Domain models (Room, TimeSlot, Building)
│   │   │   ├── repository/      # Repository interfaces
│   │   │   └── usecase/         # Use cases (GetFreeRooms, GetSchedule, etc.)
│   │   ├── ui/
│   │   │   ├── screen/          # Screen composables (home, roomlist, detail)
│   │   │   ├── component/       # Reusable UI components
│   │   │   ├── navigation/      # NavHost, routes
│   │   │   ├── viewmodel/       # ViewModels
│   │   │   └── theme/           # Material 3 theme (colors, typography)
│   │   ├── di/                  # Hilt modules
│   │   └── THDRoomFinderApp.kt  # Application class
│   ├── res/                     # Resources (strings, drawables, etc.)
│   └── AndroidManifest.xml
├── src/test/                    # Unit tests
├── src/androidTest/             # Instrumented tests
└── build.gradle.kts
build.gradle.kts                 # Root build file
settings.gradle.kts
gradle.properties
```

**Package:** `de.thd.roomfinder`

## THabella API Reference

Base URL: `https://thabella.th-deg.de/thabella/opn/` — **no authentication** required.

| Endpoint | Method | Body | Purpose |
|---|---|---|---|
| `/room/findRooms` | POST | `{}` | All 289 rooms (JSON array of `RoomDto`) |
| `/period/findByDate/{dateTime}` | POST | `{"sqlDate":"YYYY-MM-DD HH:mm"}` | Events for a given date/time (`PeriodDto[]`) |

### Key API Details

- `room_ident` in `PeriodDto` is `Map<String, String>` (room ID → display name), **not** an array.
- Public access: `eventId`, `description`, `organiser`, `participants` are always null.
- Available fields: `startDateTime`, `duration` (minutes), `eventTypeDescription`.
- **No official docs.** Endpoints discovered via THabella's RequireJS source (`/js/src/functions.js`, etc.).
- **The API could change without notice** — use defensive parsing (`ignoreUnknownKeys = true`, nullable fields).
- **Unknown rate limiting** — implement reasonable caching (Room DB) to minimize requests.

## Development Workflow

### Build Commands

```bash
# Build debug APK
./gradlew assembleDebug

# Build release APK
./gradlew assembleRelease

# Run all unit tests
./gradlew test

# Run Android instrumented tests (requires emulator/device)
./gradlew connectedAndroidTest

# Run lint checks
./gradlew lint

# Clean build
./gradlew clean

# Check for dependency updates
./gradlew dependencyUpdates
```

### Before Committing

1. Ensure `./gradlew assembleDebug` succeeds
2. Ensure `./gradlew test` passes
3. Ensure `./gradlew lint` produces no errors
4. Format code with Android Studio's default formatter (ktfmt or Kotlin style guide)

### Git Conventions

- **Branch naming:** `feature/<short-desc>`, `fix/<short-desc>`, `refactor/<short-desc>`
- **Commit messages:** Imperative mood, concise, under 72 chars. Examples:
  - `Add room list screen with filtering`
  - `Fix crash when THabella returns empty periods`
  - `Refactor repository to use Flow instead of suspend`
- **One logical change per commit.** Don't mix features with refactors.

## Code Conventions

### Kotlin Style

- Follow [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html) and [Android Kotlin style guide](https://developer.android.com/kotlin/style-guide)
- **No wildcard imports**
- **Trailing commas** on multi-line parameter lists
- **Explicit return types** on public functions
- **`internal` visibility** for module-scoped symbols, not `public`

### Compose

- Composable functions: `PascalCase` (e.g., `RoomListScreen`, `TimeSlotChip`)
- Preview functions: suffix with `Preview` (e.g., `RoomCardPreview`)
- State hoisting: screens receive state + event lambdas, not ViewModels
- Use `remember` and `derivedStateOf` appropriately to avoid recomposition waste

### Naming

| Kind | Convention | Example |
|---|---|---|
| Screen composable | `<Feature>Screen` | `HomeScreen`, `RoomDetailScreen` |
| ViewModel | `<Feature>ViewModel` | `HomeViewModel` |
| Repository interface | `<Entity>Repository` | `RoomRepository` |
| Repository impl | `<Entity>RepositoryImpl` | `RoomRepositoryImpl` |
| Use case | `<Action><Entity>UseCase` | `GetFreeRoomsUseCase` |
| DTO (API response) | `<Entity>Dto` | `PeriodDto`, `EventDto` |
| DB entity | `<Entity>Entity` | `RoomEntity` |
| Hilt module | `<Scope>Module` | `NetworkModule`, `DatabaseModule` |

### Error Handling

- Network errors: catch in repository, return `Result<T>` or a sealed `Resource<T>` type
- Never crash on bad API responses — log warnings, show user-friendly messages
- Use `kotlinx.serialization`'s `ignoreUnknownKeys = true`

### Testing

- Unit tests for: ViewModels, Use Cases, Repositories (with fakes), JSON parsing
- Use fakes over mocks where practical
- Name tests: `fun \`descriptive name of behavior\`()`

## Core Features

- [x] **Free Room Finder** — Shows rooms not currently occupied, based on THabella schedule data
- [x] **Building Filter** — Filter free rooms by building code via FilterChip row
- [x] **Time-based Filtering** — Date/time picker on Room List to check availability at a specific future time
- [x] **Room Details** — Room detail screen with capacity, equipment, contact info, and day's schedule
- [ ] **Favorites** — Save frequently used rooms for quick access
- [x] **Offline Support** — Network-first with local Room DB fallback; 24h TTL for rooms, 5min for events
- [x] **Auto-refresh** — Silent 5-minute refresh via coroutine ticker in ViewModels

## Domain Models (Implemented)

```kotlin
// domain/model/Room.kt
data class Room(
    val id: Int,
    val ident: String,          // e.g., "I112"
    val name: String,           // e.g., "I 112"
    val building: String,       // e.g., "I" (parsed from name)
    val floor: Int?,            // parsed from first digit in name
    val displayName: String,
    val seatsRegular: Int,
    val seatsExam: Int,
    val facilities: List<String>,
    val bookable: Boolean,
    val inChargeName: String?,
    val inChargeEmail: String?,
)

// domain/model/ScheduledEvent.kt
data class ScheduledEvent(
    val id: Int,
    val roomIdent: String,
    val roomName: String,
    val startDateTime: LocalDateTime,
    val endDateTime: LocalDateTime,
    val durationMinutes: Int,
    val eventType: String,
    val title: String,
)

// domain/model/FreeRoom.kt — computed availability wrapper
data class FreeRoom(
    val room: Room,
    val freeUntil: LocalDateTime?,  // null = free rest of day
)
```

## Key Decisions Log

| Decision | Rationale |
|---|---|
| No backend | Simplicity — the public THabella API provides all needed data |
| Kotlin Serialization over Gson/Moshi | First-party Kotlin support, multiplatform-ready, compile-time safe |
| Hilt for DI | Official Android recommendation, good Compose integration |
| Room DB for caching | Offline support, reduces API calls, standard Android persistence |
| Min SDK 26 | `java.time` API available natively, covers 95%+ of active devices |
| Material 3 | Modern design, dynamic color support on Android 12+ |

## For AI Assistants

When working on this codebase:

1. **Read before writing.** Always read existing files before modifying them.
2. **Respect the layered architecture.** UI depends on Domain, Domain depends on nothing, Data implements Domain interfaces.
3. **Don't introduce new dependencies** without discussing the trade-off. The stack above is intentional.
4. **Run the build and tests** after making changes — `./gradlew assembleDebug test lint`.
5. **API responses are unverified.** Any DTO class should be treated as provisional until confirmed against actual THabella responses. Use `ignoreUnknownKeys = true` and nullable fields liberally.
6. **Keep the UI simple.** This is a utility app for students — fast, clear, functional. No flashy animations or complex navigation graphs.
7. **German context.** Room names, building codes, and some UI strings may be in German. The app UI should be in **English** with room/building names kept in their original German form.
8. **Commit frequently** with clear messages. One logical change per commit.
