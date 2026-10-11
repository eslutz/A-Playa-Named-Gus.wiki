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

The `A Playa Named Gus` scheme is build-only — use a per-platform test scheme for the test action. The `Gus <platform> Unit Tests` schemes run the Swift Testing bundles only and are the lanes run in CI; the `Gus <platform> Tests` schemes also run native launch and authenticated UI regressions against the isolated local demo server. The `Gus watchOS Tests` scheme covers Watch browse/audio.

```sh
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'Gus iOS Unit Tests' -destination 'platform=iOS Simulator,name=iPhone 17'
```

`GusTests` / `GusTVOSTests` / `GusVisionOSTests` / `GusMacOSTests` cover shared pure logic with Swift Testing. `GusUITests` covers Connect launch/AX5/native doubled strings and authenticated layout, rotation, reader dismissal, audio reopening, native RTL and scoped accessibility checks against the local demo fixture.

Useful test coverage areas include:

- URL normalization and session credential keys.
- Server store persistence and public-user profiles.
- App route parsing, navigation model, and navigation preferences.
- Content deep links.
- Search and library pagination.
- Offline download state.
- Playback reporting payloads, audio playback, and up-next.
- Stream URL fallback behavior and 3D media detection.
- Provider architecture boundary.
- Content-rating gate (family safety).
- Network retry policy.
- Diagnostics, SharePlay, remote sessions, and Top Shelf snapshots.
- Performance baselines and UI layout metrics.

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

Build the watchOS companion separately:

```sh
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'Gus watchOS' -destination 'generic/platform=watchOS Simulator' build
```

## Manual Verification

Automated tests do not replace device and server smoke testing. For user-facing changes, verify the relevant flow against a Jellyfin server:

- Connect, sign in, restore session, and sign out.
- Home, library, search, item detail, and series navigation.
- Video playback start, progress reporting (pause/resume report immediately), pause, seek, stop, chapters, and next-up prompt.
- Direct play of hardware-supported formats (HEVC/HDR/surround preserved) and HLS fallback for the rest.
- Audio/subtitle stream switching — instant in-place on direct-played files; server rebuild on transcodes; text subtitles ride the manifest rather than forcing burn-in.
- Episode auto-play at natural end (and the Settings → Playback toggle), player auto-dismissal when nothing is queued.
- Streaming Quality setting caps the negotiated bitrate.
- macOS dedicated player window (resizable, fullscreen-capable).
- Music and audiobook playback (queue, shuffle/repeat, speed, chapters).
- Photo, Live TV, and book browsing; EPUB reading on iOS/iPadOS.
- Now Playing artwork and remote commands.
- AirPlay/PiP where the platform supports them.
- Offline download start, progress, pause, resume, delete, local playback, and low-space handling.
- Deep links, Handoff continuation, Spotlight results, and Siri "Play media".
- Family-safety gating against the Declared Age Range.
- visionOS Gus Cinema and 3D/spatial fallback behavior.

Device-only areas:

- True stereo separation on Vision Pro.
- PiP/background audio behavior.
- AirPlay route handoff.
- CarPlay audio surface (with the entitlement granted).
- watchOS remote control, route-picker audio, battery soak, and WatchConnectivity hand-off on hardware.
- App Store signing/archive behavior.

## Definition of Done

A change is not complete until:

- It builds on all five supported destinations (and the watch lane when touched), or any missing platform validation is explicitly documented.
- New strings are catalogued.
- Platform-only APIs do not leak into unsupported targets.
- New screens have loading, empty, and error states.
- Accessibility behavior is considered for VoiceOver, Dynamic Type, focus, and contrast.
- Any deviation from the native-first mandate is justified in the commit.
- `Documentation/ROADMAP.md` and the wiki are updated when scope or behavior changes.

## Download progress and offline-library acceptance

Verify unknown response lengths still show transferred bytes, rate, and an explicit unavailable ETA. Test known totals, pause/resume, stalled data, interrupted tasks, stage/metadata write errors, HTTP error bodies, and concurrent downloads. Completion must save to the originating account even while another account is displayed; account switching preserves downloads and sign-out cancels and removes only that account.

On a physical iPhone, start downloads, background and lock, return after completion, then cold-launch in airplane mode and browse/search/play saved movies, episodes, audio, and supported books. Confirm local resume, grouping, missing-file behavior, restrictions, VoiceOver, and large text. Force-quit is not a supported way to continue downloading. Simulator and unit-test evidence does not establish physical-device acceptance.

### Implementation validation — October 9, 2026

- The full shared macOS unit suite passed: **257 tests in 45 suites**. Coverage includes unknown-size counters, rate/ETA staleness, HTTP errors, duplicate pause/cancel callbacks, staged completion recovery, metadata-write rollback, account isolation, local playback routing, pending-sync replacement races, PDF page resume, and book-format routing.
- Current-source builds passed for iPhone, iPad, macOS, Apple TV, Vision, and Watch. Simulator builds used arm64 with signing disabled; this does not establish device/archive signing.
- An isolated iPhone 18 Pro Max simulator with an unreachable fixture server displayed completed media and show/season grouping. Local search filtered episodes; a play action opened AVKit and saved a local checkpoint pending synchronization. Fixtures used synthetic WAV content, so this does not prove movie codec playback. At the largest accessibility text size, the filter switched to a native menu and titles wrapped. VoiceOver interaction remains unverified.
- Physical iPhone airplane-mode cold launch, real-media playback, lock/background completion, connectivity recovery, and pause/resume remain open acceptance checks. No phone installation or publication was performed.

## October 2026 UI remediation

The app's `Documentation/Reviews/2026-10-10-ui-remediation/REPORT.md` tracks all 24 findings from the original review and both addenda. Build and automated test results are separate from visual and physical acceptance. Required follow-up includes paused streamed/downloaded rotation, loaded artwork at narrow widths, VoiceOver focus/escape, large text and contrast, TV remote navigation, resized Vision/Mac windows, and smaller Watch sizes.

The earlier October 10 remediation candidate built on iOS, iPadOS, macOS, tvOS, visionOS, and watchOS. The shared regression suite passes 274 tests in 46 suites on iOS, macOS, tvOS, and visionOS, including 17 new deterministic tests. Phone rotation, iPad audio exit/reopen, TV Menu and remote reopening, and selected default Vision window layouts have scoped simulator evidence. The report records physical-device, locked-Mac, assistive-input and error-transition gates, plus a 40 mm Watch album-navigation stall before the audio player. These are still acceptance work, not an accessibility or release sign-off.

Release preparation: [[Release and TestFlight|Release-and-TestFlight]]

Full-candidate validation and final commits: [[Release validation plan|Release-Validation-Plan]]. The October 10 release-validation report in the app repository supersedes the earlier remediation counts and Watch-stall status after its final retest. Use `python3 Scripts/validate-release.py --phase all` for the sequential local build, unit, UI and unsigned archive matrix; the local demo server is required for authenticated UI tests.


### Final local validation — October 10 execution

The superseding release candidate passes six builds, **282 unit tests per platform** on
iOS/macOS/tvOS/visionOS, 29 maintained plus 22 expanded native UI executions,
eight state/recovery checks and four unsigned Release archives. Thread/Address
Sanitizers each pass all 282 shared macOS tests; three Release metric tests also pass.
The actual Watch album → tracks → audio Pause journey passes on 40 mm and 46 mm.
Real AX5/RTL/doubled strings and system appearance settings are asserted and captured;
the earlier unverified stress-mode labels are superseded.

Full iPad contrast remains a gate because Xcode 27 samples clipped/offscreen form-sheet
text against Home; that native check is blocked, not passed. Physical/assistive input,
minimum OS, native Mac windows, audible output, other media variants, five SDK
concurrency boundaries, signing and TestFlight remain open. Use the app's final
`VALIDATION.md` for precise scope/provenance. Local commits do not publish the website
or verify App Store Connect; the unavailable API key is still required.
