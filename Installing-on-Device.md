# Installing on Device

How to get a built APK (Android) or app (iOS) onto a real device.

---

## Android

### Prerequisites

- `adb` on your PATH (ships with Android SDK Platform Tools)
- USB debugging enabled on the phone (**Settings → Developer Options → USB Debugging**)
- Device connected and authorised (`adb devices` should list it)

### Install Debug APK

The simplest path — no signing configuration needed:

```bash
# Build + install in one step
./gradlew installDebug

# Or install a pre-built APK manually
adb install app/build/outputs/apk/debug/app-debug.apk
```

### Install Release APK

#### Option A — You have the keystore

Set the four signing env vars and build, then install:

```bash
export KEYSTORE_FILE=/absolute/path/to/release.jks
export KEYSTORE_PASSWORD=<store password>
export KEY_ALIAS=<key alias>
export KEY_PASSWORD=<key password>

./gradlew assembleRelease
adb install app/build/outputs/apk/release/app-release.apk
```

#### Option B — Download the CI-signed APK from GitHub Releases

If a tagged release exists, the CI-signed APK is attached to it. Download it directly using `gh`:

```bash
# List available releases
gh release list --repo arudaev/THD-Room-Finder

# Download the APK from the latest release into /tmp/release/
gh release download --repo arudaev/THD-Room-Finder --pattern "*.apk" -D /tmp/release/

# Install it
adb install /tmp/release/*.apk
```

`gh` reads `GITHUB_TOKEN` from the environment automatically. The token is stored in `.env` at the repo root.

---

### INSTALL_FAILED_UPDATE_INCOMPATIBLE

**Symptom:** `adb install` fails with:

```
INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package de.thd.roomfinder signatures do not match
previously installed version; ignoring!
```

**Cause:** The APK you are trying to install is signed with a different key than the one currently installed. Android rejects any update where the signing certificate changes.

Common scenarios:
- Phone has the CI-signed release (`THD Room Finder` certificate) and you're installing a locally-signed or unsigned build
- Phone has the debug build and you're installing a release build signed with the release keystore
- Phone has a build from a different keystore

**Fixes:**

**Fix 1 — Uninstall first, then install** *(loses app data)*

```bash
adb uninstall de.thd.roomfinder
adb install <your.apk>
```

**Fix 2 — Install the release APK signed with the same key**

Download the official CI-signed APK from GitHub Releases (Option B above). This matches the certificate already on the device, so no uninstall is needed.

**Fix 3 — Sign locally with the release keystore**

If you have the keystore credentials (Option A above), build a locally-signed release. This also matches the certificate and installs cleanly over an existing release build.

---

### Check What's Installed

```bash
# List installed packages matching roomfinder
adb shell pm list packages | grep roomfinder

# Pull the currently installed APK off the device (useful for cert inspection)
adb shell pm path de.thd.roomfinder
# → /data/app/~~.../de.thd.roomfinder-1/base.apk
adb pull /data/app/~~.../de.thd.roomfinder-1/base.apk installed-current-base.apk
```

### Multiple Devices / Check Connected Devices

```bash
# List all connected devices
adb devices

# Target a specific device by serial when multiple are connected
adb -s R5GYB4TYTYT install app.apk
```

---

## iOS

### Install on Simulator

Open the project in Xcode, select an iPhone simulator, press **Run**. No signing needed.

CLI on macOS:
```bash
xcodebuild \
  -project ios/THDRoomFinder.xcodeproj \
  -scheme THDRoomFinder \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

### Sideload on a Real iPhone (personal team signing)

1. Open `ios/THDRoomFinder.xcodeproj` in Xcode
2. Select the `THDRoomFinder` target → **Signing & Capabilities**
3. Set **Team** to your personal Apple ID (free account works)
4. Xcode may require a unique bundle ID — change `de.thd.roomfinder.ios` to `de.thd.roomfinder.ios.<yourname>`
5. Connect your iPhone, select it in the device dropdown
6. Press **Run** (⌘R)

Personal-team sideloaded apps expire after 7 days and must be re-installed from Xcode.

### Install via TestFlight

TestFlight is the supported real-device install path for testers. Ask the maintainer to add your Apple ID as a tester. Once added:

1. Install **TestFlight** from the App Store on your iPhone
2. Open the TestFlight invite link from your email
3. Install THD Room Finder

TestFlight builds are distributed via the CI release pipeline (tagged `v*` push → TestFlight upload, when Apple credentials are configured in GitHub Secrets).

---

## Env Variables Reference

| Variable | Used by | Purpose |
|----------|---------|---------|
| `KEYSTORE_FILE` | `app/build.gradle.kts` | Absolute path to release `.jks` / `.keystore` |
| `KEYSTORE_PASSWORD` | `app/build.gradle.kts` | Store password |
| `KEY_ALIAS` | `app/build.gradle.kts` | Key alias inside the keystore |
| `KEY_PASSWORD` | `app/build.gradle.kts` | Key password |
| `GITHUB_TOKEN` | `gh` CLI | PAT for downloading release assets from GitHub |

The `GITHUB_TOKEN` and `KEYSTORE_*` variables are stored in `.env` at the repo root (not committed to git — local only).
