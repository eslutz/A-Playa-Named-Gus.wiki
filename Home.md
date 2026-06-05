# Gus

Gus is an Apple-first, multiplatform Jellyfin client for iOS, iPadOS, tvOS, visionOS, and macOS. The project goal is one native SwiftUI app that feels first-party on every Apple platform while staying small, reviewable, and dependency-light.

The app is named for *Psych* - "A Playa Named Gus." Bundle identifier: `dev.ericslutz.gus`.

## Project Principles

- Prefer Apple and system frameworks over custom or third-party runtime code.
- Keep `jellyfin-sdk-swift` as the only third-party runtime dependency.
- Use SwiftUI, Observation, AVKit, Security, MediaPlayer, URLSession, FileManager, OSLog, and String Catalogs instead of custom equivalents.
- Isolate platform differences in `Sources/Platform` or narrowly scoped guarded modifiers.
- Keep the repository README concise; use this wiki and `Documentation/` for deeper project documentation.

## Current Status

Gus currently covers the core Jellyfin flow:

- Connect to a Jellyfin server.
- Sign in with credentials or Quick Connect.
- Browse home sections, libraries, search results, item details, and series seasons/episodes.
- Play media through AVKit, with Now Playing metadata, chapter targets, track selection, next-up prompts, and AirPlay/PiP surfaces where supported.
- Use offline downloads on iOS, iPadOS, macOS, and visionOS.
- Enter the visionOS Gus Cinema immersive playback space.

App Store readiness work is still in progress. The privacy, signing, screenshots, TestFlight, and submission docs are drafted, but release execution is not complete.

## Wiki Index

- [[Getting Started|Getting-Started]]
- [[Architecture|Architecture]]
- [[Features and Platforms|Features-and-Platforms]]
- [[Testing and Verification|Testing-and-Verification]]
- [[Contributing|Contributing]]
- [[Roadmap|Roadmap]]
- [[App Store Readiness|App-Store-Readiness]]

## Source Documents

The source repository remains the authority for implementation details:

- `README.md` - compact project summary and build commands.
- `AGENTS.md` / `CLAUDE.md` - maintainer and agent working context.
- `Documentation/ROADMAP.md` - milestone plan to App Store submission.
- `Documentation/adr/` - accepted architecture decisions.
- `Documentation/AppStore/` - draft App Store readiness packet.
