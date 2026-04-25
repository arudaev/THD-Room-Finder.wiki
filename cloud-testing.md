# CI and Delivery

How GitHub Actions builds, tests, and ships THD Room Finder.

---

## CI Workflows

| Workflow | Triggers | What it does |
|----------|----------|-------------|
| `ci.yml` | push, PR | Build + test Android and iOS |
| `release.yml` | tag `v*` | Release APK + iOS source + TestFlight upload |
| `appetize.yml` | push to `main`, manual dispatch | Upload preview builds to Appetize |
| `pages.yml` | push to `main` | Deploy `website/` to GitHub Pages |

### `ci.yml` — Continuous Integration

- **Android** (`ubuntu-latest`): `assembleDebug`, unit tests, lint
- **iOS** (`macos-latest`): simulator build + `THDRoomFinderTests`
- Flaky network steps use `nick-fields/retry@v3` with `max_attempts: 2`

### `release.yml` — Tagged Releases

Triggered by a `v*` tag (e.g. `v1.2.3`).

1. Android: validates, then builds signed APK (requires `KEYSTORE_*` secrets)
2. iOS: builds simulator bundle; uploads TestFlight IPA if Apple credentials are present
3. Creates a GitHub Release with:
   - `thd-room-finder-<version>.apk` — signed Android APK
   - `thd-room-finder-ios-source-<version>.zip` — iOS Xcode project

To create a release:
```bash
git tag v1.0.0
git push origin v1.0.0
```

### `appetize.yml` — Browser Preview

Uploads the latest `main` build to [Appetize.io](https://appetize.io) so anyone can run the app in a browser without installing anything.

---

## GitHub Secrets

### Android Release Signing

| Secret | Purpose |
|--------|---------|
| `KEYSTORE_FILE` | Absolute path or base64 of the release `.jks` |
| `KEYSTORE_PASSWORD` | Keystore store password |
| `KEY_ALIAS` | Key alias inside the keystore |
| `KEY_PASSWORD` | Key password |

If any of these are absent, `assembleRelease` produces an unsigned APK.

### Appetize

| Secret / Variable | Purpose |
|-------------------|---------|
| `APPETIZE_API_TOKEN` | Required — API token for uploads |
| `APPETIZE_ANDROID_MAIN_PUBLIC_KEY` | Optional — stable public key for the Android preview |
| `APPETIZE_IOS_MAIN_PUBLIC_KEY` | Optional — stable public key for the iOS preview |

If a public key variable is missing, the workflow creates a new Appetize app and prints the key in the job summary.

### iOS TestFlight

| Secret | Purpose |
|--------|---------|
| `APP_STORE_CONNECT_ISSUER_ID` | App Store Connect issuer ID |
| `APP_STORE_CONNECT_KEY_ID` | API key ID |
| `APP_STORE_CONNECT_PRIVATE_KEY` | API private key (`.p8` contents) |
| `APPLE_TEAM_ID` | Apple Developer team ID |
| `APP_STORE_CONNECT_CERTIFICATES_FILE_BASE64` | Base64 distribution certificate (`.p12`) |
| `APP_STORE_CONNECT_CERTIFICATES_PASSWORD` | Certificate password |

TestFlight upload is skipped if any of these are missing (CI still builds and attaches artifacts).

---

## Optional: GitHub Codespaces

A `.devcontainer` is included for cloud-based Android development without local Android SDK setup. It provisions JDK 21, Android SDK API 36, and a persistent Gradle cache volume.

Codespaces supports Android and tooling work only — iOS builds require macOS + Xcode.

---

## Install Paths

| Platform | Path |
|----------|------|
| Android (tester) | Download signed APK from GitHub Releases → `adb install` |
| Android (developer) | `./gradlew installDebug` |
| iPhone (tester) | TestFlight |
| iPhone (developer) | Xcode → Run on device |
| Both (preview) | Appetize browser preview |

→ See [[Installing on Device]] for full install instructions including cert-mismatch troubleshooting.
