# Building from Source

Step-by-step build guide for both Android and iOS.

---

## Android

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **JDK** | 21 | AGP 9 requires JDK 21. Android Studio bundles one. |
| **Android SDK** | API 36 | Install via Android Studio → SDK Manager |
| **Android Studio** | Latest stable | Optional — Gradle CLI works standalone |

### Set JAVA_HOME

AGP 9 will fail if `JAVA_HOME` points to anything other than JDK 21.

**Windows (PowerShell)**
```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
```

**Windows (Command Prompt)**
```cmd
set JAVA_HOME=C:\Program Files\Android\Android Studio\jbr
```

**macOS / Linux**
```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
```

### Clone

```bash
git clone --recurse-submodules https://github.com/arudaev/THD-Room-Finder.git
cd THD-Room-Finder
```

### Build Commands

```bash
# Debug APK (no signing required)
./gradlew assembleDebug

# Release APK (unsigned unless KEYSTORE_FILE is set — see below)
./gradlew assembleRelease

# Unit tests
./gradlew test

# Lint
./gradlew lint

# Clean
./gradlew clean
```

On Windows outside Git Bash, use `gradlew.bat` instead of `./gradlew`.

### Release APK — Signing

A release build is unsigned by default. To produce a properly signed APK, set these four environment variables before running `assembleRelease`:

```bash
export KEYSTORE_FILE=/absolute/path/to/release.jks
export KEYSTORE_PASSWORD=<store password>
export KEY_ALIAS=<key alias>
export KEY_PASSWORD=<key password>

./gradlew assembleRelease
# → app/build/outputs/apk/release/app-release.apk  (signed)
```

The signing config in `app/build.gradle.kts` reads these variables at build time. If any are missing, the APK is built unsigned.

**No keystore locally?** See [[Installing on Device]] for how to download the CI-signed release APK from GitHub Releases using the `GITHUB_TOKEN`.

### Output Locations

| Build type | APK path |
|------------|----------|
| Debug | `app/build/outputs/apk/debug/app-debug.apk` |
| Release (signed) | `app/build/outputs/apk/release/app-release.apk` |
| Release (unsigned) | `app/build/outputs/apk/release/app-release-unsigned.apk` |

### Project Configuration Files

| File | Purpose |
|------|---------|
| `build.gradle.kts` (root) | Plugin declarations |
| `app/build.gradle.kts` | App module config, dependencies, signing |
| `settings.gradle.kts` | Module includes, repository config |
| `gradle/libs.versions.toml` | Version catalog |
| `gradle.properties` | Gradle JVM args, AndroidX, KSP flag |

### Common Build Issues

**`Unsupported class file major version` / JDK version errors**
Ensure `JAVA_HOME` points to JDK 21. Check with `java -version`.

**Hilt compilation fails with `BaseExtension not found`**
Hilt must be **2.59.1 or higher**. Version is in `gradle/libs.versions.toml`.

**Windows file lock on `app/build/test-results/`**
Kill orphaned Java processes and remove the directory:
```bash
taskkill /F /IM java.exe
rm -rf app/build/test-results
```

**KSP source set errors**
Ensure `android.disallowKotlinSourceSets=false` is in `gradle.properties`.

---

## iOS

### Prerequisites

- macOS with the latest stable Xcode (required — iOS builds cannot run on Windows/Linux)
- An Apple ID signed into Xcode (for device runs; simulator needs nothing)

### Open the Project

```bash
open ios/THDRoomFinder.xcodeproj
```

Or open manually in Xcode: **File → Open** → select `ios/THDRoomFinder.xcodeproj`.

### Build for Simulator (no signing needed)

In Xcode:
1. Select an iPhone simulator from the device dropdown (e.g., iPhone 16)
2. Press **Run** (⌘R)

From the command line on macOS:
```bash
xcodebuild \
  -project ios/THDRoomFinder.xcodeproj \
  -scheme THDRoomFinder \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

### Build for Real Device

1. Open the `THDRoomFinder` target → **Signing & Capabilities**
2. Set **Team** to your Apple ID
3. If Xcode asks for a unique bundle ID, change `de.thd.roomfinder.ios` to `de.thd.roomfinder.ios.<yourname>`
4. Select your connected iPhone in the device dropdown
5. Press **Run**

Xcode signs the app automatically with your personal provisioning profile.

### Run Tests

```bash
xcodebuild \
  -project ios/THDRoomFinder.xcodeproj \
  -scheme THDRoomFinder \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' \
  -only-testing:THDRoomFinderTests \
  CODE_SIGNING_ALLOWED=NO \
  test
```

### App Intents / Shortcuts

After the first successful install, open **Apple Shortcuts** and search for `THD Room Finder`. The app exposes:
- `Find Free Rooms` intent
- `Open Room` intent

---

## CI Scripts

| Script | What it does |
|--------|-------------|
| `scripts/dev/android-build.sh <task>` | Runs `./gradlew <task>` with CI-safe flags |
| `scripts/dev/android-test.sh <task>` | Runs Gradle test + lint tasks |
| `scripts/ci/package-ios-simulator.sh` | Zips the simulator `.app` bundle for Appetize |
| `scripts/ci/export-ios-testflight.sh` | Archives and exports a TestFlight IPA |
| `scripts/ci/upload-appetize.sh` | Uploads APK or sim bundle to Appetize |
