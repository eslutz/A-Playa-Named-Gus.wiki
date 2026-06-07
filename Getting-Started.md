# Getting Started

This page is for contributors setting up A Playa Named Gus locally.

## Requirements

- macOS with a modern Xcode install that supports iOS, tvOS, visionOS, and macOS SDKs.
- Xcode command line tools selected with `xcode-select`.
- XcodeGen installed locally.
- A Jellyfin server for manual smoke testing.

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

The only third-party runtime dependency is `jellyfin-sdk-swift`.

## Build

First list the destinations installed on the current machine:

```sh
xcodebuild -showdestinations -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus'
```

Example build commands:

```sh
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPhone 17' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPad Pro 11-inch (M5)' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=tvOS Simulator,name=Apple TV 4K (3rd generation)' build
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=macOS' build
```

For visionOS, target by simulator ID when multiple "Apple Vision Pro" simulators exist:

```sh
xcodebuild -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=visionOS Simulator,id=<UUID>' build
```

## Run Tests

```sh
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPhone 17'
```

Run a single Swift Testing test with:

```sh
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:GusTests/<Suite>/<test>
```

If Swift Testing selector matching is uncertain, run the whole `GusTests` target:

```sh
xcodebuild test -project 'A Playa Named Gus.xcodeproj' -scheme 'A Playa Named Gus' -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:GusTests
```

## Format and Validate Strings

```sh
Scripts/format.sh
swiftformat Sources Tests --lint
jq empty Resources/Localizable.xcstrings
```

## Manual Smoke Test

Use a real or demo Jellyfin server and verify:

- Connect to a server.
- Sign in or use Quick Connect.
- Browse Home, Search, Library, Item Detail, Settings, and Downloads.
- Start playback.
- Verify track selection, chapters, next-up prompt, Now Playing, AirPlay, and PiP where the platform supports them.
- On non-tvOS platforms, start, pause, resume, delete, and play from an offline download.
- On visionOS, enter Gus Cinema and test spatial/stereo fallback behavior where device support exists.

When locating a built `.app`, scope `find` to the correct product directory such as `Debug-iphonesimulator` or `Debug-appletvsimulator`. A broad `find build` can return another platform's product and cause simulator install failures.
