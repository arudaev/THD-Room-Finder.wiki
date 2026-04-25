# CI and Delivery

How GitHub Actions builds, tests, and ships THD Room Finder.

---

## Workflows at a Glance

| Workflow | File | Triggers | Purpose |
|----------|------|----------|---------|
| CI | `ci.yml` | Push, pull request | Build + test Android and iOS |
| Release | `release.yml` | Tag `v*` | Signed APK + iOS source + TestFlight |
| Appetize | `appetize.yml` | Push to `main`, manual dispatch | Browser preview builds |
| Pages | `pages.yml` | Push to `main` | Deploy `website/` to GitHub Pages |

---

## CI (`ci.yml`)

Runs on every push and pull request targeting `main`.

**Android** (runs on `ubuntu-latest`)
1. Set up JDK 21
2. `assembleDebug` — verifies the project compiles
3. `test` — unit tests
4. `lint` — code quality

**iOS** (runs on `macos-latest`)
1. `xcodebuild build` — simulator build, no signing
2. `xcodebuild test` — runs `THDRoomFinderTests` on iPhone 16 simulator

Network-dependent steps use `nick-fields/retry@v3` with `max_attempts: 2` to handle transient failures.

---

## Release (`release.yml`)

Triggered by pushing a version tag:

```bash
git tag v1.2.3
git push origin v1.2.3
```

The workflow:
1. Runs the same validate jobs as CI
2. Builds a signed Android APK (requires `KEYSTORE_*` secrets)
3. Packages the `ios/` directory as a source zip
4. Uploads to TestFlight if Apple secrets are configured
5. Creates a GitHub Release with:
   - `thd-room-finder-<version>.apk` — signed Android APK
   - `thd-room-finder-ios-source-<version>.zip` — iOS Xcode project

If signing secrets are missing, the APK is attached unsigned and the TestFlight step is skipped. The release still publishes.

---

## Appetize (`appetize.yml`)

Builds on every push to `main` and uploads the app to [Appetize.io](https://appetize.io) for browser-based testing without installation.

Uploads:
- Android debug APK
- iOS zipped simulator `.app`

If `APPETIZE_ANDROID_MAIN_PUBLIC_KEY` / `APPETIZE_IOS_MAIN_PUBLIC_KEY` variables are set, the workflow updates the existing Appetize app (stable URL). Otherwise it creates a new app and prints the public key in the job summary.

---

## GitHub Secrets Reference

### Android release signing

| Secret | Value |
|--------|-------|
| `KEYSTORE_FILE` | Absolute path or base64-encoded `.jks` |
| `KEYSTORE_PASSWORD` | Store password |
| `KEY_ALIAS` | Key alias inside the keystore |
| `KEY_PASSWORD` | Key password |

These are also stored locally in `.env`. Missing = unsigned APK, release still runs.

### iOS and TestFlight

| Secret | Value |
|--------|-------|
| `APP_STORE_CONNECT_ISSUER_ID` | Issuer ID from App Store Connect |
| `APP_STORE_CONNECT_KEY_ID` | API key ID |
| `APP_STORE_CONNECT_PRIVATE_KEY` | API private key (`.p8` file contents) |
| `APPLE_TEAM_ID` | Apple Developer team ID |
| `APP_STORE_CONNECT_CERTIFICATES_FILE_BASE64` | Base64-encoded distribution certificate (`.p12`) |
| `APP_STORE_CONNECT_CERTIFICATES_PASSWORD` | Certificate password |

Missing = TestFlight upload skipped, rest of the release continues.

### Appetize

| Secret / Variable | Value |
|-------------------|-------|
| `APPETIZE_API_TOKEN` | Required for uploads |
| `APPETIZE_ANDROID_MAIN_PUBLIC_KEY` | Optional — stable preview key for Android |
| `APPETIZE_IOS_MAIN_PUBLIC_KEY` | Optional — stable preview key for iOS |

---

## Install Paths

| Who | Path |
|-----|------|
| Android tester | Download signed APK from GitHub Releases → `adb install` |
| Android developer | `./gradlew installDebug` |
| iPhone tester | TestFlight |
| iPhone developer | Xcode → Run on device |
| Anyone (browser preview) | Appetize |

→ See [[Installing on Device]] for step-by-step instructions and cert-mismatch troubleshooting.
