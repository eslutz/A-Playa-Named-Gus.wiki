# Architecture

A Playa Named Gus is one multiplatform SwiftUI app target with five supported destinations (iOS, iPadOS, tvOS, visionOS, macOS) plus a second watchOS application target (`GusWatch`). It uses the pure SwiftUI lifecycle (`@main struct GusApp: App`, no AppDelegate).

## Native-First Mandate

The core engineering rule is: use Apple/system frameworks before writing custom code or adding dependencies. The only runtime dependencies are `jellyfin-sdk-swift` and — on iOS/iPadOS only — the Readium toolkit for in-app EPUB reading (ADR 0009). XcodeGen is a build-time tool, not a shipped dependency.

The EPUB chapter browser uses a native sheet/list with recursive disclosure groups. Group expansion and parent-link navigation are separate. The reader retains and binds Readium’s `DirectionalNavigationAdapter` for supported reader input; this is separate from the removed legacy HTTP-server adapter. The isolated iOS simulator acceptance passed chapter selection, portrait/landscape reading, actual forward/backward paging, and return to book details. Hardware-key input and completion cleanup while opening Chapters at the final page remain source-reviewed rather than runtime-tested.

Readium 3.9 EPUB resources use WebKit `WKURLSchemeHandler`. Gus does not link the legacy GCDWebServer adapter. Its package manifest still resolves optional GCDWebServer and SQLite repositories; a resolved repository is not evidence that its code is built into Gus. Readium's development branch removes those adapters, CryptoSwift, and DifferenceKit, but the latest stable release checked on October 11 (3.11.0) still includes them. Keep the released toolkit until that cleanup ships and passes Gus's reader regressions; do not adopt an unreleased branch or maintain a fork just to reduce the package list. Zip remains an upstream cleanup candidate.

| Concern | Project choice |
|---|---|
| Navigation | `NavigationStack`, `NavigationSplitView`, `TabView` |
| State and dependency injection | Observation `@Observable` plus SwiftUI `@Environment` |
| Video playback | AVKit `VideoPlayer` and `AVPlayerViewController` |
| Audio playback | `AVPlayer` queue engine over the Jellyfin universal audio endpoint |
| Images | `AsyncImage` plus shared `URLCache` |
| Secrets | Security framework `SecItem*` |
| Persistence | `Codable`, `FileManager`, `UserDefaults` |
| Downloads | Background `URLSessionDownloadTask` |
| Now Playing | MediaPlayer |
| System integration | Core Spotlight, `NSUserActivity` (Handoff), App Intents, CarPlay templates |
| Diagnostics | OSLog, OSSignposter, MetricKit (no third-party analytics) |
| Logging | OSLog `Logger` (subsystem `dev.ericslutz.gus`) |
| Strings | String Catalog |
| Immersive visionOS UI | RealityKit and `ImmersiveSpace` |
| EPUB rendering (iOS/iPadOS) | Readium toolkit (ADR 0009 dependency exception) |

## Cloud build reproducibility

Xcode Cloud builds the checked-in generated project and its 16 pinned repositories;
`project.yml` remains the local generation authority. The bootstrap accepts only the
verified account UUID or Developer Team ID, then always configures signing with
`QS3GC3CT43`. All 9/9 bootstrap checks pass. Build 1 stopped at the identity guard;
repaired Build 2 resolved all 16 repositories and passed all four required
**iOS/macOS/tvOS/visionOS BUILD actions** for code commit `084a470`. Historical Cloud Build 3
passed all four BUILD actions for GUS-UI-040 source `64505d9dfd337c90f390c7c66503912eac252d3f`, with 16 unchanged
pins, zero errors and seven warnings unchanged from Build 2. No Build 3 package-fetch
log was exported; Build 2 retains its recorded resolution proof. The corresponding GitHub CI
attempt 1 passed 12/13 jobs with an iPad native first-completion expectation failure.
[Attempt 2](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38194318738/attempts/2)
accepted all **13/13 checks** after an unchanged-source iPad-only retry; the other
12 successes were carried forward. Each accepted unit lane passed 288 Swift Testing
cases/49 suites plus three distinct XCTest measurements and both native audio cases.
The initial failure’s cause remains unresolved; no reliable fix is claimed. Sampled Duo runtime proof predates
the glyph/accessibility edit. Subsequent internal Cloud Build 4 failed iOS export
and Mac App Store Connect preparation; tvOS/visionOS uploads are valid/ready but
all distribution post-actions were skipped and the internal group has no builds.
Release/access/install acceptance remains unmet; the generic errors do not identify
a cause. See [[Release and TestFlight|Release-and-TestFlight]] and the app report
`Documentation/AppStore/internal-testflight-release.md`.

## Source Layout

```text
Sources/
  App/        @main entry point + RootView (signed-out/signed-in switch), App Intents
  Models/     Codable value types (ServerConnection, StoredUser, ContentLink, ...)
  Providers/  Media-server provider boundary (Jellyfin impl behind a protocol)
  Services/   Stateless helpers and persistence: client factory, Keychain, URL builders,
              downloads, diagnostics, content-rating gate, sockets, Spotlight, watch relay
  Stores/     @Observable state objects (the "view models")
  Features/   Connect, Home, Item, Player, Search, Settings, Music, Photos, LiveTV, Books
  SharedUI/   Reusable SwiftUI views, display helpers, GlassStyle (Liquid Glass)
  Platform/   ALL #if os(...) divergence: routing, modifiers, commands, availability,
              deep links, Handoff user activities
  Immersive/  visionOS Gus Cinema and stereoscopic rendering
  TopShelf/   tvOS Top Shelf extension (content-aware Continue Watching)
  CarPlay/    iOS-only CarPlay audio templates
  Watch/      watchOS companion app UI (GusWatch target)
```

## Media Provider Boundary

Jellyfin-specific API and DTO assumptions are isolated behind a provider abstraction (`Sources/Providers`, ADR 0008). Feature stores talk to a `MediaProviderSession` rather than calling the Jellyfin SDK directly, so A Playa Named Gus stays Jellyfin-only at launch while preserving a clean route to future backends such as Emby. The Jellyfin implementation lives under `Providers/Jellyfin`.

## App and Session State

`GusApp` creates `AppModel` and injects it into the environment. `AppModel` owns known servers, stored users, and the optional current session.

`RootView` switches on `AppModel.currentSession`:

- `nil` shows `ConnectFlowView`.
- a signed-in session creates and injects `SessionStore`.

Feature stores such as `HomeStore`, `LibraryStore`, `SearchStore`, `ItemDetailStore`, `PlaybackStore`, and `AudioPlayerStore` are `@Observable @MainActor` classes created inside a view's `.task`. They use `async`/`await` through the provider session. State is Observation-framework based (no Combine `@Published`, no DI container).

## Authentication

The connect flow normalizes a server URL, creates a tokenless `JellyfinClient`, fetches public system info (following redirects), and persists a `ServerConnection`.

Sign-in calls Jellyfin authentication APIs. Access tokens are stored in Keychain using an account key of `serverID:userID`. Token-free `StoredUser` records are persisted through `ServerStore` (Codable JSON in Application Support).

On launch, `AppModel.restoreLastSession()` rebuilds an authenticated client from the stored token when available.

## Navigation

Platform navigation divergence is centralized in `Sources/Platform/RootContainer.swift`.

- iPhone and tvOS use tab-style navigation; iPad, macOS, and visionOS use split navigation.
- Users can customize which category sections appear and their order via `NavigationPreferencesStore` (Settings). Individual server libraries stay under the Libraries section.
- Item/library navigation uses typed routes registered once per `NavigationStack` root.
- Fixed app destinations (`gus://home`, `gus://search`, `gus://settings`) flow through `AppRoute` + `AppNavigationModel` and are shared by URL opens, menu commands, and the tvOS Top Shelf.

## System Integration

The proposed [iPad implementation](https://github.com/eslutz/A-Playa-Named-Gus/pull/41)
adds a dedicated global Search sidebar destination and places sidebar visibility at
the sidebar's trailing edge. Ordinary iPad content links push into the selected
section; Photos, Reader and Now Playing fill the app window. Request confirmation
opens My Requests in the main content stack. Focused profile/request editors,
chapters and queues retain native sheets. Session-owned paths, search, per-library
display choices, profile presentation and players survive adaptive layout replacement. These are implementation decisions;
the PR and external comparison checklist track acceptance separately. Client/service
limits are documented in `Documentation/ipad-capabilities.md` in the app repository.

The iPad connection flow uses the same onboarding identity as iPhone, with an
introduction and credentials side by side in wide windows and stacked for narrow
windows or accessibility text. Seerr connection remains a focused setup sheet;
its iPad fields and action sizing follow the same reviewed design language.

Content deep links are the shared entry point for system integration (`Models/ContentLink.swift`, `Platform/ContentLinkHandler.swift`): `gus://item/<id>` and `gus://play/<id>` ride `AppNavigationModel` via a consume-once pending-link request, resolve through the session's provider, and present the detail sheet or player.

- **Handoff** — `Platform/UserActivities.swift` publishes `NSUserActivity` from detail/player surfaces using item ids only, never tokens.
- **Core Spotlight** — `Services/SpotlightIndexer.swift` donates browsed items with `server|user|item` identifiers, refuses other-account continuations, and deindexes on sign-out (no watchOS/tvOS).
- **Siri / App Intents** — `App/GusAppIntents.swift` provides a "Play media" intent and entity search.
- **tvOS Top Shelf** — the `GusTopShelf` extension reads a Continue Watching snapshot from the `group.dev.ericslutz.gus` App Group, written by `HomeStore`.
- **CarPlay** — `Sources/CarPlay` provides iPhone audio templates and shares the active account and audio player with Gus. The signed app needs the CarPlay Audio entitlement.

## Playback

Video playback is pure AVKit. `StreamURLBuilder` POSTs `Paths.getPostedPlaybackInfo` with a `DeviceProfile` that leans **direct play** for everything the device's hardware genuinely decodes (`DevicePlaybackCapabilities` gates HEVC/AV1 on `VTIsHardwareDecodeSupported` and HDR ranges on `AVPlayer.eligibleForHDRPlayback`), falling back to HEVC-preferred fMP4 HLS transcoding with multichannel audio and manifest-delivered text subtitles only when the source needs it. `PlaybackStore` owns the active `AVPlayer`, playback state, stream selections, reporting, and teardown.

- iOS/iPadOS use `AVPlayerViewController` (PiP); macOS uses `AVPlayerView` in a dedicated resizable player window (`GusPlayerWindow` scene — not a sheet); tvOS uses the focus-engine controller via a representable; visionOS uses SwiftUI `VideoPlayer`.
- `AVPlayerItem.externalMetadata` feeds the system title/info chrome (except macOS, which lacks the API).
- `NowPlayingController` feeds `MPNowPlayingInfoCenter` / `MPRemoteCommandCenter`; on iOS, AVKit's automatic publishing is disabled so there is a single Now Playing writer.
- Track switching is in place via `AVMediaSelection` on direct-played files (`PlaybackMediaSelectionMatcher`, ordinal + language matching) with a server-side rebuild fallback for transcoded streams.
- At natural end, playback auto-plays the next episode (Settings toggle, default on) or dismisses the player; pause/resume report to the server immediately.
- A Settings-backed Streaming Quality picker (`PlaybackQuality`: Maximum/High/Medium/Low) caps the negotiated bitrate.

Songs and audiobooks play through a separate `AudioPlayerStore` + `AudioPlayerView` (queue, shuffle/repeat, playback speed, chapters) over the Jellyfin universal audio endpoint. `playerPresentation` routes by `MediaItem.isAudioPlayable`.

## visionOS 3D and Gus Cinema

Stereo playback is visionOS-only and requires direct play because server transcoding flattens stereo. `Media3DDetector` maps Jellyfin SBS/TAB/MVC metadata and conservative MV-HEVC hints into a `Stereo3DPresentation`.

- MV-HEVC spatial video uses the normal AVKit `VideoPlayer` path with a Spatial badge.
- Side-by-side and top-and-bottom sources use the Gus Cinema `ImmersiveSpace`: a `StereoFrameRenderer` splits packed frames into per-eye buffers tagged via `CMTaggedBufferGroup` and rendered through `VideoMaterial` with `.stereo` viewing mode.
- MVC is unsupported and falls back to 2D with a notice.
- Non-visionOS platforms always resolve to 2D.

## Offline Downloads

Downloads are available on iOS, iPadOS, macOS, and visionOS. tvOS is excluded because app storage is purgeable and not suitable for persistent local media without a separate design. The watchOS companion has its own on-watch audio downloads under a separate budget.

The download stack uses:

- `OfflineDownloadStore` tracks transfer status, progress and resume data. It checks device capacity before starting or resuming transfers, accounting for known download sizes and the bytes still needed by active transfers across accounts. Apple Watch also retains a 2 GiB per-account budget.
- `DownloadSessionCoordinator` for background `URLSession` transfers.

- `DownloadSourceResolver` to choose AVPlayer-native originals, MP4 remuxes when only the container is incompatible, or conversion of individual incompatible streams. Device-supported HEVC, source resolution, and surround audio are preserved when possible.
- `FileManager` and `Codable` records under Application Support, scoped per server/user and excluded from backup.

Completed transfers are moved out of URLSession's temporary location before the delegate callback returns, then saved to the account's download directory on the main actor. This preserves the file across the asynchronous handoff.

Copied HEVC from Jellyfin is normalized from the incompatible `hev1` sample-entry tag to Apple's `hvc1` after validating the codec parameter sets. Video and audio data are preserved without re-encoding. Actual transfer bytes are reported even when Jellyfin omits the response length. Percentages and transfer ETAs require a reliable total; server preparation percentage is unavailable when telemetry cannot identify the exact download.

On iOS/iPadOS a minimal native delegate acknowledges background URLSession events after ordered saving and metadata persistence. SwiftUI owns the screens. Account switching retains downloads; explicit sign-out/removal clears the affected account. The Downloads library uses saved metadata and local artwork, and local playback checkpoints synchronize later without blocking the player. Physical-device acceptance is tracked separately from build success.

Downloaded artwork is stored beside each account’s media and displayed from local files. Missing or invalid thumbnails are retried when Gus becomes active with that account online; unavailable server images retain a placeholder. No media redownload is required.

In **Settings → Downloads**, choose **Select**, then choose rows or **Select All**. The delete action appears once a row is selected and asks for confirmation. You can also delete a single download from its row. Deletion affects only the current server and user on this device. Active transfers retain Pause/Resume controls. The Downloads tab shows download progress and lets you pause or resume transfers. Search and media filters apply to transfers and completed items. On a completed download, a partial swipe reveals Delete and a full swipe deletes immediately.

Delete After Finishing defaults off. When enabled, natural video/audio completion removes the saved file and artwork without a prompt. Pausing, closing early, skipping to another track, and old server played flags do not trigger it. Repeat audio retains its files until playback stops. PDF/EPUB cleanup occurs when closing Gus’s reader at the final page/end of the final resource. Gus cannot observe completion in an external reader. Progress metadata is retained for later synchronization.

Platform availability is routed through `Platform/DownloadsAvailability.swift` so feature views stay free of `#if`s.

## watchOS Companion

`GusWatch` is a second application target (platform watchOS), embedded into the iOS app's `Watch/` directory and standalone-capable (`WKRunsIndependentlyOfCompanionApp`). It compiles the verified shared subset — `Models/`, `Providers/`, `Services/`, and the non-video `Stores/` (no `PlaybackStore`) — plus the watch UI in `Sources/Watch`. Remote control rides `RemoteSessionsStore` + `SessionsSocket` (Jellyfin `Sessions` API); credentials hand off from the iPhone via `WatchSessionRelay` / `WatchCredentialReceiver`. See `Documentation/watchos-brief.md` and ADR 0010.

## Diagnostics and Family Safety

- **Diagnostics** — `DiagnosticsHub` records privacy-safe lifecycle markers (numeric/boolean payloads only) and OSSignposter intervals; `MetricKitCollector` normalizes MetricKit payloads into local `DiagnosticSummary` records. No third-party analytics (`Documentation/AppStore/diagnostics-reliability.md`).
- **Family safety** — `ContentRatingGate` + `RestrictedContentView` gate detail and playback against the Declared Age Range (`Documentation/family-safety-brief.md`).

## Architecture Decisions

Accepted ADRs live in `Documentation/adr/`:

- 0001 — AVKit-only playback.
- 0002 — Observation for state.
- 0003 — XcodeGen as project source of truth.
- 0004 — Swift Testing for unit tests.
- 0005 — Offline downloads background and transcode scope.
- 0006 — Stereoscopic video playback.
- 0007 — HEVC/HLS transcoding evidence.
- 0008 — Media provider boundary.
- 0009 — Readium EPUB reader (dependency exception).
- 0010 — watchOS companion.

Detail hero artwork fills the available pane width, including horizontal safe-area gutters in landscape. Foreground actions and text remain safe-area protected and width bounded; the lower metadata sections retain the reading-width cap.

The detail hero’s primary Play button is capped at the lesser of 320 points and the secondary-action row maximum and shrinks for narrower containers. It retains native large control sizing and content-driven height; width follows the available pane rather than device orientation. Watch uses its own native list and compact transport controls.

Hero secondary actions use native capsule borders and a compact left-aligned group, capped at 280 points on Mac, 320 on iPhone/iPad, 360 on Vision Pro, and 440 on Apple TV. The row shrinks in narrower panes, and individual controls retain native sizing with at least a 44-point interaction height.

### Short-window search placement

On iOS 26+, compact-height search surfaces use the native search item in the top toolbar to avoid covering media captions. Regular-height and older systems retain automatic native placement. Placement responds to the view size class rather than device names or screen dimensions. Detail/audio dismissal and Stop actions carry both titles and symbols, allowing native toolbar adaptation. The iOS 27.1 implementation uses native ArrangementView split layout when the audio surface intersects a division reserved region. Playback and scrubbing remain outside the adaptive layout. Older systems retain the continuous layout. Closed, open and partially folded simulator checks passed; live transition acceptance remains tracked in the app repair report.
