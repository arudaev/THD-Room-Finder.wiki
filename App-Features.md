# App Features

THD Room Finder has three main screens, each designed to get students from "I need a room" to "I found one" as quickly as possible.

## Home Screen

The landing screen shows a quick summary of room availability at the current time.

**What you see:**
- A large number showing how many rooms are free right now
- Total room count for context (e.g., "150 out of 289 rooms available")
- A timestamp showing when the data was last fetched
- **"Find a Free Room"** button → navigates to the Room List
- **"Refresh"** button → manually re-fetches data

**Under the hood:**
- `HomeViewModel` calls `GetFreeRoomsUseCase` with `LocalDateTime.now()`
- Counts free rooms and total rooms from the results
- Auto-refreshes every 5 minutes via a background coroutine

## Room List Screen

The main search screen where you browse free rooms with filtering options.

**What you see:**
- A scrollable list of room cards, each showing:
  - Room name and building code
  - Floor and seat count
  - How long the room is free ("Free until 14:30" or "Free all day")
- A **building filter row** at the top (FilterChips: All, A, B, C, D, I, ITC, ...)
- A **date/time picker** icon in the top bar for future availability lookup

**Filtering:**
- Tap a building chip to show only rooms in that building
- Tap the clock icon to open a two-step date/time picker:
  1. Pick a date (Material 3 DatePicker)
  2. Pick a time (Material 3 TimePicker)
- A colored indicator below the top bar shows the selected date/time with an "X" to reset to now

**Sorting:**
1. Rooms free all day (no upcoming event) appear first
2. Then by longest availability (most time before next event)
3. Then alphabetically by building and room name

**Under the hood:**
- `RoomListViewModel` uses `GetFreeRoomsUseCase` with the selected datetime
- Building filter is client-side (filters the already-fetched list)
- Auto-refreshes every 5 minutes (respects custom time selection)

## Room Detail Screen

Shows complete information about a specific room and its schedule for the day.

**What you see:**
- **Room info section:**
  - Room name (e.g., "I 112")
  - Building and floor
  - Seat count (regular + exam capacity)
  - Facilities/equipment list (if any)
  - Contact person name and email (if available)
- **Availability status card:**
  - Green if free — shows "Free until HH:mm" or "Free for the rest of the day"
  - Red if occupied — shows "Currently occupied"
- **Daily schedule:** chronological list of events with:
  - Time range (e.g., "08:00 – 09:30")
  - Event type (e.g., "Vorlesung")
  - Duration badge (e.g., "90 min")

**Under the hood:**
- `RoomDetailViewModel` receives `roomId` and `dateTimeEpoch` from navigation arguments
- Loads room data via `RoomRepository.getRoomById()`
- Loads schedule via `GetRoomScheduleUseCase` (filters all events by room)
- Computes occupancy status by checking if any event overlaps the query time
- Auto-refreshes every 5 minutes

## Offline Support

The app works without an internet connection using cached data.

**How it works:**
- **Network-first strategy:** the app always tries the network first
- **Local fallback:** if the network fails, cached data from the Room database is used
- **Cache TTLs:**
  - Room list: **24 hours** (rooms rarely change)
  - Events: **5 minutes** (schedules change throughout the day)
- **Cache metadata:** a `cache_metadata` table tracks when each data set was last refreshed

**User experience when offline:**
- If cached data exists, the app works normally with slightly stale data
- If no cached data exists (first launch without internet), an error message is shown with a retry button

## Auto-Refresh

All three screens automatically refresh their data every 5 minutes.

**How it works:**
- Each ViewModel launches a coroutine: `while(true) { delay(5 min); refreshSilently() }`
- Silent refresh: no loading spinner shown, data updates in-place
- If the refresh fails (e.g., network error), the existing data is preserved
- The refresh interval is configured in `util/Constants.kt`

## Material 3 Theming

- **Dynamic color** (Material You) on Android 12+: the app adapts to the user's wallpaper colors
- **Dark mode** follows system preference
- **Fallback palette** on older devices: academic blue theme (Blue, BlueGrey, Teal)
- Card-based UI with `ElevatedCard` and `OutlinedCard` for visual hierarchy
