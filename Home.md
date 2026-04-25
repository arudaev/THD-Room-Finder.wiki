# THD Room Finder

Multi-platform app (Android + iOS) that helps THD students find free study rooms in real time. Queries THD's public **THabella** scheduling system and cross-references occupied rooms against all 289 known rooms — no custom backend required.

## Platform Quick-Start

| Platform | Build | Install |
|----------|-------|---------|
| **Android** | `./gradlew assembleDebug` | `./gradlew installDebug` |
| **iOS** | Xcode → Run | Xcode → Run on device |

→ Full instructions: **[[Building from Source]]** · **[[Installing on Device]]**

## Wiki Pages

| Page | Contents |
|------|----------|
| [[Building from Source]] | Prerequisites, build commands for Android and iOS (debug + release) |
| [[Installing on Device]] | ADB install, release signing, cert-mismatch fix, iOS sideloading |
| [[Architecture]] | Clean Architecture layers, MVVM, dependency injection, data flow |
| [[API Reference]] | THabella endpoints, request/response schemas, field quirks |
| [[App Features]] | Screen-by-screen walkthrough |
| [[Contributing]] | Branch naming, commit style, code conventions, PR process |
| [[iOS Build and Sideload]] | iOS-specific: Xcode signing, simulator, TestFlight |
| [[cloud-testing]] | Appetize browser preview, CI delivery pipeline |

## Repository

- **Source:** [github.com/arudaev/THD-Room-Finder](https://github.com/arudaev/THD-Room-Finder)
- **License:** GPL-3.0
- **Platforms:** Android 8.0+ · iOS 16+

## Core Features

- Free Room Finder — rooms not occupied right now
- Building filter — FilterChip row by building code
- Time-based lookup — check availability at a future date/time
- Room details — capacity, facilities, contact info, day schedule
- Room priority sorting — main-campus teaching rooms first
- Student-friendly visibility — exclude admin/server rooms by default
- Offline support — Room DB cache (Android); local-first (iOS)
- Auto-refresh — silent 5-minute background refresh
- iOS App Intents — Siri / Shortcuts integration
