# iOS Build and Sideload Guide

THD Room Finder includes a native SwiftUI iPhone app in [`ios/THDRoomFinder.xcodeproj`](../ios/THDRoomFinder.xcodeproj).

This document is the **maintainer and developer path** for working with the iOS project locally on a Mac.

The supported end-user and tester install path is now:

- **TestFlight** for real iPhone installs

This local Xcode path is designed for:

- local simulator testing on a Mac
- personal-device sideloading with a free Apple account
- maintainer verification outside GitHub Actions

It does **not** produce a public App Store release or a redistributable `.ipa` from GitHub. Public GitHub Releases ship the iOS source bundle only, while tagged CI can upload a signed beta build to TestFlight when the Apple credentials are configured.

## What the GitHub Release Contains

Each tagged release can include:

- the signed Android APK
- an `iOS source` zip containing the full `ios/` Xcode project and this guide

It does **not** include a public iPhone installable binary.

## Prerequisites

- macOS with the latest stable Xcode
- an Apple ID signed into Xcode
- an iPhone or iOS Simulator

## Open the Project

1. Extract the iOS source bundle or clone the repository.
2. Open [`ios/THDRoomFinder.xcodeproj`](../ios/THDRoomFinder.xcodeproj) in Xcode.
3. Select the `THDRoomFinder` target.

If you prefer the CLI-first path on macOS, you can also use [`ios/scripts/build-and-launch.sh`](../ios/scripts/build-and-launch.sh) after installing Xcode command line tools.

## Configure Signing

For simulator-only runs, no device provisioning change is needed.

For personal-device sideloading:

1. Open the `THDRoomFinder` target.
2. Go to `Signing & Capabilities`.
3. Choose your Apple ID team under `Team`.
4. If Xcode asks for a unique bundle identifier, change `de.thd.roomfinder.ios` to your own variant such as `de.thd.roomfinder.ios.<yourname>`.

## Run the App

1. Choose an iPhone simulator or your connected iPhone.
2. Press `Run`.
3. Verify the core flows:
   - home summary
   - free-room list
   - building filter
   - date/time lookup
   - room detail
   - shortcuts handoff to the prioritized room list or room detail

## App Intents / Shortcuts

The iOS app includes:

- `Find Free Rooms` intent
- `Open Room` intent
- room entity suggestions backed by cached room data
- app shortcuts for finding rooms and opening a room directly

After the first successful run, open Apple Shortcuts and search for `THD Room Finder`.

## Known Constraints

- TestFlight is the supported iPhone tester path.
- No App Store public release is planned.
- No installable iOS binary is attached to GitHub Releases.
- iOS build validation must be done on macOS or in GitHub Actions on `macos-latest`.
- Personal-device sideloading still requires you to manage your own Apple ID signing in Xcode.

## If THD Wants Broader iOS Distribution Later

- Keep using TestFlight for internal or invited beta testers, or
- enroll a paid Apple Developer Program account for a broader release path, or
- request an educational fee waiver if THD qualifies

Apple reference links:

- https://developer.apple.com/help/account/membership/programs-overview/
- https://developer.apple.com/help/account/devices/devices-overview/
- https://developer.apple.com/help/account/membership/fee-waivers/
