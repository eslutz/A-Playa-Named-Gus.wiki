# Features and Platforms

A Playa Named Gus targets iOS, iPadOS, tvOS, visionOS, and macOS from a single SwiftUI app target, plus a watchOS companion (`GusWatch`).

## OS Compatibility

The current source targets OS 26.0 or later on every platform and uses OS 27.x features when available. On tvOS 26, the account menu appears above the tabs; tvOS 27 places it in the tab sidebar header. On iOS 26.0, a bottom Now Playing return bar replaces the conditional tab accessory available from iOS 26.1. Vision stereo playback retains native rendering paths for both OS generations. See [Getting Started](Getting-Started) for build requirements; runtime and signed-release acceptance remain separate.

## Core Features

| Area | Status |
|---|---|
| Manual server connect | Implemented |
| User-initiated local server discovery | Implemented |
| Username/password sign-in | Implemented |
| Quick Connect | Implemented |
| Multi-server and multi-user switching | Implemented |
| Home sections | Implemented |
| Library browsing with pagination | Implemented |
| Global search | Implemented |
| Item detail metadata | Implemented |
| Series, seasons, episodes | Implemented |
| AVKit video playback | Implemented (direct play at original quality where hardware supports it; HEVC-preferred HLS fallback) |
| Playback progress reporting | Implemented (pause/resume report immediately) |
| Audio and subtitle track selection | Implemented (instant in-place switching on direct-played files) |
| Streaming quality and auto-play settings | Implemented (Settings → Playback) |
| Chapters, next-up prompt, and episode auto-play | Implemented |
| Now Playing metadata | Implemented, device verification still matters |
| AirPlay and PiP surfaces | Implemented where supported, manual verification still matters |
| Music and audiobook playback | Implemented (queue, shuffle/repeat, speed, chapters) |
| Photo library browsing | Implemented |
| Live TV / DVR | Implemented |
| Books (EPUB reading on iOS/iPadOS) | Implemented |
| Offline downloads | Implemented on non-tvOS platforms |
| Customizable main navigation | Implemented |
| Deep links, Handoff, Spotlight, Siri/App Intents | Implemented |
| Content-aware tvOS Top Shelf | Implemented |
| CarPlay audio surface | Implemented, gated on the `carplay-audio` entitlement |
| Family-safety content gating | Implemented |
| SyncPlay / remote sessions | Implemented, Jellyfin-gated |
| watchOS companion | Implemented (on-device verification matrix pending) |
| visionOS Gus Cinema | Implemented |
| visionOS spatial/stereo playback | Implemented with direct-play requirements and graceful fallback |

## Platform Notes

### iOS and iPadOS

- Native SwiftUI navigation and system controls.
- Background-capable downloads.
- AVKit playback, PiP/AirPlay surfaces, and Now Playing integration where supported.
- In-app EPUB reading via Readium (iOS/iPadOS only).
- CarPlay audio templates (inert until the `carplay-audio` entitlement is granted).
- Handoff, Core Spotlight, and Siri/App Intents integration.
- Dynamic Type and VoiceOver are part of the acceptance bar.

### tvOS

- Native focus-driven layout. [PR #28](https://github.com/eslutz/A-Playa-Named-Gus/pull/28) adds artwork card focus, a full-screen appearance-aware browsing canvas, readable system focus contrast, and TV-sized cast and About sections. Play has its own row; Next Up, Favorite, Watched/Unwatched, and Add to Playlist (movies and episodes) are exposed as second-row icons. More contains Start from Beginning. Light, Dark, and System apply to Settings and browsing; dark contrast is scoped to controls over the detail artwork. Physical Apple TV acceptance and TestFlight availability remain pending.
- `AVPlayerViewController` playback surface.
- Content-aware Top Shelf surfacing Continue Watching plus Home/Search/Settings routes.
- Offline downloads are intentionally unavailable.

### visionOS

- Split navigation and glass presentation surfaces.
- Gus Cinema immersive space.
- MV-HEVC spatial playback through AVKit direct play.
- SBS/TAB frame-packed playback through the RealityKit stereo screen.
- MVC and unavailable direct play fall back to 2D.

### macOS

- Native split navigation.
- Menu commands and keyboard shortcuts.
- Downloads and AVKit playback.
- Video opens in a dedicated resizable player window (green-button fullscreen) rather than a sheet.
- Window sizing and sidebar state restoration.

### watchOS (companion)

- Ships inside the iOS app archive (no separate store record) and is standalone-capable.
- Session status glance, Sessions-API remote control with live WebSocket updates and polling fallback.
- Quick resume to a chosen client, lightweight per-library browse.
- On-watch audio through the shared audio engine, with offline audio downloads under a watch-specific budget.
- Constrained on-watch video, standalone Quick Connect sign-in, and WatchConnectivity credential hand-off from the iPhone.

## Unsupported or Deferred

- Expanded immersive environments for Gus Cinema are future work.
- An Apple Intelligence library assistant / generated artwork is future work.
- MVC 3D decoding is unsupported because Apple platforms do not provide a usable decoder.
- Offline subtitle sidecar downloads are not in the current download scope.
- Additional media-server backends (e.g. Emby) are deliberately out of the 1.0 scope; the provider boundary keeps the path open.

## October 16 TV refinements (under validation)

The follow-up TV interface uses the same plus symbol for Add to Next Up and the list-with-plus symbol for Add to Playlist throughout Gus. Resume progress sits on the bottom of artwork; watched posters use a written Watched status. TV detail actions have visible labels. The sidebar header contains the current account and server avatar, with profile editing and saved-account switching. Library filters scroll with the library heading. Cast captions have inset, wrapping text, and About uses wide sections instead of narrow horizontal cards.

On TV, open the account menu at the top of the expanded sidebar and choose **View and Edit Profile**. On iPhone, iPad, Mac, and Vision Pro, open **Settings → Account → View and Edit Profile**. Edit the username and preferred languages, then choose **Save Changes**. The editor confirms a successful server save.

Profile editing loads the authenticated Jellyfin user and saves the username and preferred audio/subtitle languages back to the server, preserving unrelated configuration. Changing a username changes the Jellyfin sign-in name. The avatar is retrieved from Jellyfin; photo uploading is not part of this editor. Server permission or update errors remain visible, and account changes remain scoped to the active session. An unavailable avatar uses the fallback image without invalidating a successful save. Updated iPhone profile names are republished to the paired Watch; delivery depends on WatchConnectivity.

Playback Details describes delivery, source video metadata, and tracks as readable information. Native AVKit audio/subtitle selectors are retained; a distinct Server Tracks menu appears only for choices that require Jellyfin. These changes are in PR #30 and still require signed distribution and physical-device acceptance. Mac visual verification remains incomplete; source builds and hosted Mac unit tests pass. The owner confirmed the earlier HEVC playback repair works on their TV.

Hero download controls use the same sizing as neighboring actions on iPhone, iPad, Mac, and Vision Pro, including queued, active, paused, and completed states. tvOS does not support downloads.
