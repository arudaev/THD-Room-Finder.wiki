# Local-First Cloud Workflow

THD Room Finder now ships with a local-first delivery model:

- local development is the default
- GitHub Codespaces is supported as an optional backup workspace
- GitHub Actions validates Android and iOS changes
- Appetize provides browser-based previews
- TestFlight is the supported real-device path for iPhone testers

## Delivery Model

### Android

- Primary development path: local Windows or local Android Studio
- Preview path: Appetize browser preview from `main`
- Real-device install path: signed APK from GitHub Releases

### iOS

- Primary development path: local Mac with Xcode for maintainers, plus GitHub Actions for cloud validation
- Preview path: Appetize browser preview from a zipped simulator `.app`
- Real-device install path: TestFlight only
- Public GitHub release asset: iOS source zip only

## Local Workflow

### Android

Recommended local commands:

```bash
bash scripts/dev/android-build.sh assembleDebug
bash scripts/dev/android-test.sh test lint
./gradlew installDebug
```

Use a connected Android device or a local Android Studio emulator for interactive QA.

### iOS

For local maintainer work:

- open [`ios/THDRoomFinder.xcodeproj`](../ios/THDRoomFinder.xcodeproj) in Xcode on macOS
- run the app in an iPhone simulator or on a personally signed device
- use [`ios/scripts/build-and-launch.sh`](../ios/scripts/build-and-launch.sh) if you want a CLI-first launch flow on macOS

For real tester installs, use TestFlight rather than sideloading from GitHub.

## Optional Codespaces

The repository includes a complete [`.devcontainer`](../.devcontainer/devcontainer.json) so Codespaces can be used without manual Android SDK surgery.

The devcontainer provisions:

- JDK 21
- Android SDK command-line tools
- Android platform-tools
- Android API 36
- Android build-tools 36.1.0
- a persistent Gradle cache volume

Codespaces is intended for Android and tooling work only. It does not replace a Mac for iOS builds.

## GitHub Actions Responsibilities

### `ci.yml`

Runs on pushes and pull requests targeting `main`.

- Android: `assembleDebug`, unit tests, lint on `ubuntu-latest`
- iOS: simulator build plus `THDRoomFinderTests` on `macos-latest`

### `appetize.yml`

Runs on:

- pushes to `main`
- manual `workflow_dispatch`

Builds:

- Android debug `.apk`
- iOS zipped simulator `.app`

Uploads both artifacts to Appetize and writes preview URLs into the Actions job summary.

### `release.yml`

Runs on version tags such as `v1.2.3`.

Publishes:

- signed Android APK to GitHub Releases
- iOS source zip to GitHub Releases
- iOS beta upload to TestFlight when Apple secrets are configured

The workflow does **not** attach an installable iOS binary to GitHub Releases.

## Appetize Setup

Required secret:

- `APPETIZE_API_TOKEN`

Optional but recommended repository variables for stable mainline previews:

- `APPETIZE_ANDROID_MAIN_PUBLIC_KEY`
- `APPETIZE_IOS_MAIN_PUBLIC_KEY`

If a public key variable is missing, the workflow can create a new Appetize app and will print the new public key in the job summary so it can be saved for future runs.

## TestFlight Setup

The repository assumes a single App Store Connect app record for `THDRoomFinder` using the stable bundle identifier:

- `de.thd.roomfinder.ios`

Required secrets:

| Secret | Purpose |
|--------|---------|
| `APP_STORE_CONNECT_ISSUER_ID` | App Store Connect issuer ID |
| `APP_STORE_CONNECT_KEY_ID` | App Store Connect API key ID |
| `APP_STORE_CONNECT_PRIVATE_KEY` | App Store Connect API private key (`.p8`) |
| `APPLE_TEAM_ID` | Apple Developer team ID used for signing |
| `APP_STORE_CONNECT_CERTIFICATES_FILE_BASE64` | Base64-encoded distribution certificate (`.p12`) |
| `APP_STORE_CONNECT_CERTIFICATES_PASSWORD` | Password for the distribution certificate |

Provisioning profiles are downloaded in CI from App Store Connect, so the profile itself does not need to be stored in the repository.

## Install Paths

### Android users

- download the signed APK from GitHub Releases
- install it on a local Android device

### iPhone testers

- accept the TestFlight invite or use the configured public beta link
- install the latest beta through TestFlight

## Supported Defaults

- Local development remains the primary workflow.
- Codespaces remains optional.
- Appetize is preview-only.
- TestFlight is the supported iPhone install path.
- No App Store public release is planned.
- No Play Store release is planned.
