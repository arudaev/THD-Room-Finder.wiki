# For Agents

Quick reference for AI agents and automated workflows operating in this repo.

## What the app does

THD Room Finder is a multi-platform app (Android + iOS) that queries THD's public scheduling system THabella and cross-references occupied rooms against all 289 known classrooms to show which ones are currently free. Both apps run entirely on-device — there is no custom backend. Android uses Kotlin + Jetpack Compose; iOS uses Swift + SwiftUI.

---

## Key Identifiers

| Identifier | Value |
|-----------|-------|
| Android package | `de.thd.roomfinder` |
| iOS bundle ID | `de.thd.roomfinder.ios` |
| GitHub repo | `arudaev/THD-Room-Finder` |
| THabella API base | `https://thabella.th-deg.de/thabella/opn/` |
| Min Android SDK | 26 (Android 8.0) |
| Min iOS | 16+ |
| JDK required | 21 |

---

## Secrets

All secrets live in `.env` at the repo root. This file is not committed to git.

| Variable | Used for |
|----------|---------|
| `GITHUB_TOKEN` | `gh` CLI auth — download release APKs, read the repo, create releases |
| `KEYSTORE_FILE` | Absolute path to the release signing keystore (`.jks`) |
| `KEYSTORE_PASSWORD` | Keystore store password |
| `KEY_ALIAS` | Key alias in the keystore |
| `KEY_PASSWORD` | Key password |

Load all secrets in one step:
```bash
set -a && source .env && set +a
```

---

## Common Tasks

### Build debug APK (no signing needed)
```bash
./gradlew assembleDebug
# Output: app/build/outputs/apk/debug/app-debug.apk
```

### Install debug APK on a connected phone
```bash
./gradlew installDebug
# Or manually:
adb install app/build/outputs/apk/debug/app-debug.apk
```

### Build signed release APK
```bash
set -a && source .env && set +a
./gradlew assembleRelease
# Output: app/build/outputs/apk/release/app-release.apk
```

### Download CI-signed release APK from GitHub

Use this when you don't have keystore credentials locally, or when the phone has a release build and you need a matching cert to install over it.

```bash
set -a && source .env && set +a
gh release list --repo arudaev/THD-Room-Finder          # see available releases
gh release download --repo arudaev/THD-Room-Finder \
  --pattern "*.apk" -D /tmp/release/
adb install /tmp/release/*.apk
```

### Run unit tests
```bash
./gradlew test
```

### Run lint
```bash
./gradlew lint
```

### Run tests + lint together (same as CI)
```bash
bash scripts/dev/android-test.sh test lint
```

### Build iOS for simulator (macOS only)
```bash
xcodebuild \
  -project ios/THDRoomFinder.xcodeproj \
  -scheme THDRoomFinder \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

---

## Known Blockers

### `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

**Symptom:** `adb install` exits with a signatures-do-not-match error.

**Cause:** The phone has an app signed with a different key than the APK you're trying to install. Common scenario: the phone has the CI-signed release build and you're installing an unsigned or locally-signed build.

**Fix A — Uninstall first** (loses app data)
```bash
adb uninstall de.thd.roomfinder
adb install <your.apk>
```

**Fix B — Use the matching signed APK** (preferred, no data loss)
Download the CI-signed APK from GitHub Releases using the commands above. It shares the same cert as the installed release build, so Android accepts it as an update.

---

### Unsigned release APK rejected

`assembleRelease` without the `KEYSTORE_*` env vars produces an unsigned APK. Android allows sideloading an unsigned APK only if no signed version of the same package is already installed. Use Fix A or Fix B above.

---

### JDK version error

**Symptom:** `invalid source release` or `Unsupported class file major version`

**Fix:**
```bash
# macOS / Linux
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"

# Windows PowerShell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
```

---

### Windows file lock on build outputs

**Symptom:** `The process cannot access the file because it is being used by another process`

**Fix:**
```bash
taskkill /F /IM java.exe
rm -rf app/build/test-results
```

---

## Repository Layout

```
app/                           Android app (Kotlin + Jetpack Compose)
  src/main/java/de/thd/roomfinder/
    data/                      Repository impl, Room DB, Retrofit, mappers
    domain/                    Models, use cases, repository interfaces
    di/                        Hilt modules (Network, Database, Repository)
    ui/                        ViewModels, Screens, Components
    util/                      Constants.kt (AUTO_REFRESH_INTERVAL_MS, etc.)
  src/test/                    Unit tests (fakes, no Robolectric)

ios/THDRoomFinder/             iOS app (Swift + SwiftUI)
  Features/                    Home, RoomList, RoomDetail — Views + ViewModels
  Domain/                      Models, RoomRepository protocol, RoomPriorityPolicy
  Data/                        RoomRepository impl, ThabellaAPIClient
  Intents/                     Siri / App Intents

shared/
  thd-room-taxonomy.json       Room/building metadata used by both platforms
  thd-room-taxonomy.schema.json  JSON Schema 2020-12 for the taxonomy

scripts/
  dev/android-build.sh         Runs ./gradlew with CI-safe flags
  dev/android-test.sh          Runs Gradle test/lint tasks
  ci/export-ios-testflight.sh  Archives and exports TestFlight IPA
  ci/upload-appetize.sh        Uploads APK or sim bundle to Appetize

.env                           Local secrets (not committed)
.github/workflows/             ci.yml · release.yml · appetize.yml · pages.yml
docs/                          This wiki (git submodule)
```

---

## Key Files

| File | What to look at |
|------|----------------|
| `app/build.gradle.kts` | Build config, dependencies, signing block |
| `gradle/libs.versions.toml` | All dependency versions |
| `app/src/main/java/de/thd/roomfinder/util/Constants.kt` | `AUTO_REFRESH_INTERVAL_MS` and other tunable constants |
| `shared/thd-room-taxonomy.json` | Buildings, campuses, visibility rules |
| `ios/THDRoomFinder.xcodeproj` | Xcode project — open this in Xcode |
| `.github/workflows/ci.yml` | CI pipeline definition |
| `.github/workflows/release.yml` | Release pipeline and signing flow |
