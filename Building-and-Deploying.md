# Building and Deploying

Complete build guide for both Android and iOS — debug, release, and CI.

---

## Android

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **JDK** | 21 | AGP 9 requires JDK 21. Android Studio bundles one at `jbr/`. |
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

**macOS**
```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
```

**Linux**
```bash
export JAVA_HOME="$HOME/android-studio/jbr"
```

On Windows, you can also open Android Studio → **File → Settings → Build → Gradle** and confirm the Gradle JDK is set to the bundled JDK 21.

### Clone

```bash
git clone --recurse-submodules https://github.com/arudaev/THD-Room-Finder.git
cd THD-Room-Finder
```

The `--recurse-submodules` flag pulls the `docs/` wiki submodule.

### Build Commands

```bash
# Debug APK — no signing needed
./gradlew assembleDebug

# Release APK — unsigned unless KEYSTORE_FILE is set (see below)
./gradlew assembleRelease

# Unit tests
./gradlew test

# Lint
./gradlew lint

# Clean build artifacts
./gradlew clean

# Install debug APK directly to a connected device
./gradlew installDebug
```

On Windows outside Git Bash, use `gradlew.bat` instead of `./gradlew`.

### Release Signing

An unsigned release APK is produced by default. To sign it, set four environment variables before building:

```bash
export KEYSTORE_FILE=/absolute/path/to/release.jks
export KEYSTORE_PASSWORD=<store password>
export KEY_ALIAS=<key alias>
export KEY_PASSWORD=<key password>

./gradlew assembleRelease
```

If you keep secrets in `.env`, load them first:
```bash
set -a && source .env && set +a
./gradlew assembleRelease
```

The signing config in `app/build.gradle.kts` reads these variables at build time. If any are absent, the APK is built unsigned.

### APK Output Locations

| Build type | Path |
|------------|------|
| Debug | `app/build/outputs/apk/debug/app-debug.apk` |
| Release (signed) | `app/build/outputs/apk/release/app-release.apk` |
| Release (unsigned) | `app/build/outputs/apk/release/app-release-unsigned.apk` |

### Opening in Android Studio

1. **File → Open** → select the `THD-Room-Finder` directory
2. Wait for Gradle sync (first sync downloads ~500 MB of dependencies)
3. Select a device or emulator from the device dropdown
4. Press **Run**

### Common Build Issues

**`Unsupported class file major version` / JDK errors**
`JAVA_HOME` is not JDK 21. Check with `java -version` and fix `JAVA_HOME`.

**Hilt fails with `BaseExtension not found`**
Hilt must be **2.59.1 or higher**. Version is in `gradle/libs.versions.toml`.

**Windows: file lock on `app/build/test-results/`**
```bash
taskkill /F /IM java.exe
rm -rf app/build/test-results
```

**KSP source set errors**
`android.disallowKotlinSourceSets=false` must be set in `gradle.properties`.

---

## iOS

iOS builds require **macOS with Xcode**. There is no Windows or Linux path.

### Prerequisites

- Latest stable Xcode
- An Apple ID signed into Xcode (needed for device runs; simulator is free)
- Xcode command-line tools: `xcode-select --install`

### Open the Project

```bash
open ios/THDRoomFinder.xcodeproj
```

Or in Xcode: **File → Open** → select `ios/THDRoomFinder.xcodeproj`.

### Build for Simulator

In Xcode: select an iPhone simulator from the device dropdown → **Run** (⌘R).

Command line:
```bash
xcodebuild \
  -project ios/THDRoomFinder.xcodeproj \
  -scheme THDRoomFinder \
  -configuration Debug \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

### Build for Real Device

1. Open the `THDRoomFinder` target → **Signing & Capabilities**
2. Set **Team** to your Apple ID
3. If Xcode requires a unique bundle ID, change `de.thd.roomfinder.ios` to `de.thd.roomfinder.ios.<yourname>`
4. Connect your iPhone → **Run** (⌘R)

Xcode signs automatically with your personal provisioning profile.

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

### TestFlight IPA (CI only)

TestFlight builds require Apple credentials that are stored as GitHub Secrets. The CI release pipeline handles them automatically on `v*` tags. For local export, see `scripts/ci/export-ios-testflight.sh`.

---

## CI Helper Scripts

| Script | What it does |
|--------|-------------|
| `scripts/dev/android-build.sh <task>` | Runs `./gradlew <task>` with `--no-daemon --console=plain` |
| `scripts/dev/android-test.sh <tasks>` | Same wrapper for test/lint tasks |
| `scripts/ci/package-ios-simulator.sh` | Zips the simulator `.app` bundle for Appetize |
| `scripts/ci/export-ios-testflight.sh` | Archives the iOS app and exports a TestFlight IPA |
| `scripts/ci/upload-appetize.sh` | Uploads APK or sim bundle to Appetize |
