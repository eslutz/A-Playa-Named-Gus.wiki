# Architecture

A Playa Named Gus is one multiplatform SwiftUI app target with five supported destinations: iOS, iPadOS, tvOS, visionOS, and macOS.

## Native-First Mandate

The core engineering rule is: use Apple/system frameworks before writing custom code or adding dependencies.

| Concern | Project choice |
|---|---|
| Navigation | `NavigationStack`, `NavigationSplitView`, `TabView` |
| State and dependency injection | Observation `@Observable` plus SwiftUI `@Environment` |
| Playback | AVKit `VideoPlayer` and `AVPlayerViewController` |
| Images | `AsyncImage` plus shared `URLCache` |
| Secrets | Security framework `SecItem*` |
| Persistence | `Codable`, `FileManager`, `UserDefaults` |
| Downloads | Background `URLSessionDownloadTask` |
| Now Playing | MediaPlayer |
| Logging | OSLog `Logger` |
| Strings | String Catalog |
| Immersive visionOS UI | RealityKit and `ImmersiveSpace` |

## Source Layout

```text
Sources/
  App/        App entry point and root signed-in/signed-out switch
  Models/     Codable value types
  Services/   Stateless helpers and persistence services
  Stores/     @Observable state objects
  Features/   Connect, Home, Item, Player, Settings, Search
  SharedUI/   Reusable SwiftUI views and display helpers
  Platform/   Platform-specific routing, modifiers, commands, availability
  Immersive/  visionOS Gus Cinema and stereoscopic rendering
  TopShelf/   tvOS Top Shelf extension
```

## App and Session State

`GusApp` creates `AppModel` and injects it into the environment. `AppModel` owns known servers, stored users, and the optional current session.

`RootView` switches on `AppModel.currentSession`:

- `nil` shows `ConnectFlowView`.
- a signed-in session creates and injects `SessionStore`.

Feature stores such as `HomeStore`, `LibraryStore`, `SearchStore`, `ItemDetailStore`, and `PlaybackStore` are `@Observable @MainActor` classes. They use `async`/`await` and Jellyfin SDK calls through `session.client.send(...)`.

## Authentication

The connect flow normalizes a server URL, creates a tokenless `JellyfinClient`, fetches public system info, and persists a `ServerConnection`.

Sign-in calls Jellyfin authentication APIs. Access tokens are stored in Keychain using an account key of `serverID:userID`. Token-free `StoredUser` records are persisted through `ServerStore`.

On launch, `AppModel.restoreLastSession()` rebuilds an authenticated client from the stored token when available.

## Navigation

Platform navigation divergence is centralized in `Sources/Platform/RootContainer.swift`.

- iPhone and tvOS use tab-style navigation.
- iPad, macOS, and visionOS use split navigation.
- Typed routes are used for item/library navigation and fixed app destinations.
- URL routes such as `gus://home`, `gus://search`, and `gus://settings` are shared by menu commands and tvOS Top Shelf.

## Playback

Playback is AVKit-first.

- iOS, macOS, and visionOS use SwiftUI `VideoPlayer`.
- tvOS uses `AVPlayerViewController` through a representable.
- `StreamURLBuilder` asks Jellyfin for posted playback info with a profile biased toward HLS transcoding for ordinary playback.
- `PlaybackStore` owns the active `AVPlayer`, playback state, stream selections, reporting, and teardown.
- `NowPlayingController` feeds Now Playing metadata and remote commands.

## visionOS 3D and Gus Cinema

Stereo playback is visionOS-only and requires direct play because server transcoding flattens stereo.

- MV-HEVC spatial video uses the normal AVKit path.
- Side-by-side and top-and-bottom sources use Gus Cinema and RealityKit stereo rendering.
- MVC is unsupported and falls back to 2D with a notice.
- Non-visionOS platforms always resolve to 2D.

## Offline Downloads

Downloads are available on iOS, iPadOS, macOS, and visionOS. tvOS is excluded because app storage is purgeable and not suitable for persistent local media without a separate design.

The download stack uses:

- `OfflineDownloadStore` for user-facing state.
- `DownloadSessionCoordinator` for background `URLSession` transfers.
- `DownloadSourceResolver` to choose original downloads or Jellyfin progressive MP4 transcodes.
- `FileManager` and `Codable` records under Application Support, scoped per server/user and excluded from backup.

## Architecture Decisions

Accepted ADRs live in `Documentation/adr/`:

- AVKit-only playback.
- Observation for state.
- XcodeGen as project source of truth.
- Swift Testing for unit tests.
- Offline downloads background and transcode scope.
- Stereoscopic video playback.
