# Getting Started

This page is for contributors setting up A Playa Named Gus locally.

## Requirements

- macOS with a modern Xcode install (Xcode 27.1 or newer) that supports the iOS, tvOS, visionOS, macOS, and watchOS SDKs.
- Xcode command line tools selected with `xcode-select`.
- XcodeGen installed locally.
- A Jellyfin server for manual smoke testing (or the bundled demo server — see below).

Minimum deployment targets: iOS/iPadOS 26.0, tvOS 26.0, visionOS 26.0, macOS 26.0, and watchOS 26.0. Gus uses newer OS 27.x features when available, with compatible behavior on OS 26. Build success does not replace minimum-OS runtime or physical-device acceptance.

Install XcodeGen once:

```sh
brew install xcodegen
```

## Clone and Generate the Project

```sh
git clone https://github.com/eslutz/A-Playa-Named-Gus.git
cd 'A Playa Named Gus'
xcodegen generate
```

`A Playa Named Gus.xcodeproj` is generated output and is intentionally not committed. The source of truth is `project.yml`.

Run `xcodegen generate` after adding, removing, or renaming source/resource files. XcodeGen globs the file tree when the project is generated, so new files are invisible to `xcodebuild` until regeneration.

## Resolve Packages

```sh
xcodebuild -resolvePackageDependencies -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus'
```

Runtime dependencies are `jellyfin-sdk-swift` and — on iOS/iPadOS only — the Readium toolkit for in-app EPUB reading (ADR 0009). XcodeGen is a build-time dev tool, not a shipped dependency.

## Build

First list the destinations installed on the current machine:

```sh
xcodebuild -showdestinations -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus'
```

Example build commands (names match a stock Xcode 27.0 install — verify with `-showdestinations`, as simulator names drift between Xcode versions):

```sh
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPhone 17' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPad Pro 11-inch (M5)' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=tvOS Simulator,name=Apple TV 4K (3rd generation)' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=macOS' build
```

For visionOS, target by simulator ID because more than one "Apple Vision Pro" simulator can exist:

```sh
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=visionOS Simulator,id=<UUID>' build
```

Build the watchOS companion with its own scheme:

```sh
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'Gus watchOS' -destination 'generic/platform=watchOS Simulator' build
```

## Run Tests

The `A Playa Named Gus` scheme is build-only. Use the per-platform test schemes for the test action. The `Gus <platform> Unit Tests` schemes run the Swift Testing bundles only (these are the CI lanes); the `Gus <platform> Tests` schemes also run the narrow launch UI tests.

```sh
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'Gus iOS Unit Tests' -destination 'platform=iOS Simulator,name=iPhone 17'
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'Gus tvOS Unit Tests' -destination 'platform=tvOS Simulator,name=Apple TV 4K (3rd generation)'
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'Gus macOS Unit Tests' -destination 'platform=macOS'
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'Gus visionOS Unit Tests' -destination 'platform=visionOS Simulator,id=<UUID>'
```

Run a single Swift Testing test with:

```sh
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'Gus iOS Unit Tests' -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:GusTests/<Suite>/<test>
```

If Swift Testing selector matching is uncertain, run the whole `GusTests` target:

```sh
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'Gus iOS Unit Tests' -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:GusTests
```

## Format and Validate Strings

```sh
swiftformat Sources Tests
swiftformat Sources Tests --lint
jq empty Resources/Localizable.xcstrings
```

## Demo Server

`Tests/Fixtures/Servers/demo-server.sh` runs a local Jellyfin container over the rights-cleared `sample_media/` folder (git-ignored). Debug builds sign straight in via the `--gus-demo-server` launch argument or the Connect screen's demo button. See `Documentation/AppStore/demo-server.md`.

## Jellyfin promotional playback

In Gus builds with promotional playback, connect to a Jellyfin server running the Projectionist Promos plugin. Open **Settings → Playback** and turn on **Promos Before Movies** or **Promos Before and Between Episodes**. Both are off by default. Gus saves each choice for the signed-in Jellyfin account on that device, including Apple Watch.

If Gus can’t reach Projectionist Promos, both switches are disabled and Playback settings explains the requirement. Choose **Check Again** after installing the plugin or restoring the connection.

The server chooses which trailers, pre-rolls, or announcements to play. Choose **Skip Promotions** during preparation or playback to start the feature, or **Skip Clip** while a clip is playing. On Apple TV, look for these controls in the player or in its transport menu. Resuming a title or playing a downloaded video opens the feature directly. **Start Over** can play a promo when the server has a clip available.

## Manual Smoke Test

Use a real or demo Jellyfin server and verify:

- Connect to a server.
- Sign in or use Quick Connect.
- Browse Home, Search, Library, Item Detail, Settings, and Downloads.
- Start video playback; play a song or audiobook through the audio player.
- Verify track selection, chapters, next-up prompt, Now Playing, AirPlay, and PiP where the platform supports them.
- Verify direct play of a compatible file (HEVC/HDR/surround preserved) and instant audio/subtitle switching on it; verify a text-subtitle selection on an incompatible file triggers a transcode with subtitles in the manifest.
- Let an episode reach its natural end: it should auto-play the next episode (Settings → Playback toggle) or close the player.
- Change Settings → Playback → Streaming Quality and confirm a lower cap forces a transcode.
- On macOS, confirm video opens in its own resizable player window (green-button fullscreen works).
- On non-tvOS platforms, start, pause, resume, delete, and play from an offline download.
- On visionOS, enter Gus Cinema and test spatial/stereo fallback behavior where device support exists.

When locating a built `.app`, scope `find` to the correct product directory such as `Debug-iphonesimulator` or `Debug-appletvsimulator`. A broad `find build` can return another platform's product and cause simulator install failures.

## Useful Source Links

- [[Architecture|Architecture]]
- [[Testing and Verification|Testing-and-Verification]]
- [`AGENTS.md`](https://github.com/eslutz/A-Playa-Named-Gus/blob/main/AGENTS.md)
- [[Roadmap|Roadmap]]

## iPhone redesign candidate

The current iPhone candidate uses Home, Movies and Series as the default content tabs when those categories are available, with More for the remaining destinations and a separate Search control for the Jellyfin library. Existing account-specific navigation preferences keep their first three visible sections. Use Settings → Navigation to control visibility and ordering. Swipe a row in Hidden and tap **Show in Navigation** to restore it. The plus button in Edit mode also restores hidden destinations.

On compact iPhone, Libraries opens as a native list with a grid toggle, and media libraries offer grid/list switching. For a text-free library row, assign a title-free image to that library’s **Thumb** in Jellyfin. Gus tries the library’s backdrop and then its primary image if the thumbnail is unavailable. The grid uses the library’s primary artwork. Live TV, Music, and Photos have built-in covers when Jellyfin artwork is unavailable. Music separates albums and artists; playlists remain in Playlists. The sign-in screen places Quick Connect and public profiles under More sign-in options. The audio player exposes its current queue and the system volume control. These changes are under validation; availability depends on the installed build.
