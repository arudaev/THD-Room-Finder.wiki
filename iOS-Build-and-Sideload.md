# iOS Build and Sideload

Quick reference for the iOS app in [`ios/THDRoomFinder.xcodeproj`](../ios/THDRoomFinder.xcodeproj).

For step-by-step install instructions (simulator, personal device, TestFlight), see [[Installing on Device]].

---

## Build for Simulator

```bash
open ios/THDRoomFinder.xcodeproj
# Select an iPhone simulator → Run (⌘R)
```

CLI (macOS only):
```bash
xcodebuild \
  -project ios/THDRoomFinder.xcodeproj \
  -scheme THDRoomFinder \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

## Run Tests

```bash
xcodebuild \
  -project ios/THDRoomFinder.xcodeproj \
  -scheme THDRoomFinder \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' \
  -only-testing:THDRoomFinderTests \
  CODE_SIGNING_ALLOWED=NO \
  test
```

## Personal-Device Sideloading

1. Open the `THDRoomFinder` target → **Signing & Capabilities**
2. Set **Team** to your Apple ID
3. If prompted, append your name to the bundle ID: `de.thd.roomfinder.ios.<yourname>`
4. Select your iPhone → **Run**

Sideloaded apps signed with a free Apple ID expire after 7 days.

## App Intents / Shortcuts

After install, open **Apple Shortcuts** and search `THD Room Finder`. Available intents:
- `Find Free Rooms` — returns the current free-room list
- `Open Room` — deep-links to a specific room's detail screen

## CI Delivery

| Path | Trigger |
|------|---------|
| Simulator bundle → Appetize | Push to `main` |
| TestFlight IPA | Tag `v*` (requires Apple credentials in GitHub Secrets) |
| iOS source zip → GitHub Release | Tag `v*` |

## Constraints

- iOS builds require macOS + Xcode. Linux/Windows CI can't produce signed IPAs.
- No public App Store release is planned.
- Real-device installs for testers go through TestFlight only.
- GitHub Releases attach the iOS source zip, not a signed IPA.
