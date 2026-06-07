# Testing and Verification

This page captures the normal validation flow for A Playa Named Gus changes.

## Before Building

Regenerate the project whenever files or targets change:

```sh
xcodegen generate
```

Then resolve packages if needed:

```sh
xcodebuild -resolvePackageDependencies -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus'
```

## Formatting and Static Checks

```sh
Scripts/format.sh
swiftformat Sources Tests --lint
jq empty Resources/Localizable.xcstrings
git diff --check
```

All new or changed user-facing strings belong in `Resources/Localizable.xcstrings`.

## Unit and UI Tests

Run the full iOS test action:

```sh
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPhone 17'
```

`GusTests` uses Swift Testing for pure logic. `GusUITests` intentionally stays narrow and verifies that the app launches to the Connect screen.

Useful test coverage areas include:

- URL normalization.
- Session credential keys.
- Server store persistence.
- App route parsing.
- Search and library pagination.
- Offline download state.
- Playback reporting payloads.
- Stream URL fallback behavior.
- 3D media detection.

## Platform Build Matrix

Use `-showdestinations` first because simulator names and IDs change across Xcode installs:

```sh
xcodebuild -showdestinations -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus'
```

Then build each supported destination:

```sh
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPhone 17' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPad Pro 11-inch (M5)' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=tvOS Simulator,name=Apple TV 4K (3rd generation)' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=macOS' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=visionOS Simulator,id=<UUID>' build
```

## Manual Verification

Automated tests do not replace device and server smoke testing. For user-facing changes, verify the relevant flow against a Jellyfin server:

- Connect, sign in, restore session, and sign out.
- Home, library, search, item detail, and series navigation.
- Playback start, progress reporting, pause, seek, stop, chapters, and next-up prompt.
- Audio/subtitle stream switching.
- Now Playing artwork and remote commands.
- AirPlay/PiP where the platform supports them.
- Offline download start, progress, pause, resume, delete, local playback, and low-space handling.
- visionOS Gus Cinema and 3D/spatial fallback behavior.

Device-only areas:

- True stereo separation on Vision Pro.
- PiP/background audio behavior.
- AirPlay route handoff.
- App Store signing/archive behavior.

## Definition of Done

A change is not complete until:

- It builds on all five supported destinations, or any missing platform validation is explicitly documented.
- New strings are catalogued.
- Platform-only APIs do not leak into unsupported targets.
- New screens have loading, empty, and error states.
- Accessibility behavior is considered for VoiceOver, Dynamic Type, focus, and contrast.
- `Documentation/ROADMAP.md` and the wiki are updated when scope or behavior changes.
