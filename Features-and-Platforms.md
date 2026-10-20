# Features and Platforms

A Playa Named Gus targets iOS, iPadOS, tvOS, visionOS, and macOS from a single SwiftUI app target, plus a watchOS companion (`GusWatch`).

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
| SharePlay / remote sessions | Implemented; SharePlay uses Apple Group Activities with item-detail system launch, remote sessions remain Jellyfin-gated |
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

- Native focus-driven layout.
- `AVPlayerViewController` playback surface.
- SharePlay can join and coordinate incoming sessions; Apple does not expose the native SharePlay sharing controller on tvOS.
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
- Native SharePlay sharing sheet from item detail for eligible media.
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

## Downloaded media and transfer feedback

The Downloaded tab/sidebar is the local library for completed media on the current device and account. Search/filter locally, browse shows by season, and start a movie, episode, audio item, or supported book directly. Manage Downloads opens transfer controls and storage information. Missing or incomplete files are not offered as playable; artwork uses a saved thumbnail or a placeholder. Home also links to Downloaded when the server cannot be reached.

The transfer screen shows bytes received even when Jellyfin does not supply the total size. A percentage and approximate time remaining appear when the total and measured rate support them. Waiting, paused, saving, and failed states are distinct; an unavailable processing estimate is shown honestly. Jellyfin device-session telemetry cannot reliably identify simultaneous download preparation, so Gus does not reuse another item's percentage.

The native transfer session is designed to continue through normal backgrounding or locking. On iOS/iPadOS the background lifecycle bridge finalizes completed files without waiting for the Downloads screen. Do not force-quit Gus while downloading. OS scheduling and connectivity can affect completion time. Offline playback uses local resume checkpoints and synchronizes them later when the account/server is reachable. The October 2026 implementation still requires physical-device background and airplane-mode acceptance.

## UI recovery update under validation

The October 2026 update keeps navigation paths and search state when switching between tabs and the sidebar. On iPhone, more than five configured sections appear as four tabs plus an explicit More list; their configured order is preserved.

Closing the music or audiobook player with Done keeps its queue playing. Use Now Playing to return to the same queue or pause it; Stop ends playback. Album playback uses the same queue. Signing out or switching accounts stops audio.

Connection attempts and media preparation offer cancellation, failed requests offer retry, and long item descriptions have Show More. Restricted library/search pages can offer Continue Searching rather than declaring an empty result prematurely.

These changes are under validation and depend on the installed release. See the app repository's `Documentation/Reviews/2026-10-10-ui-remediation/REPORT.md` for finding-by-finding evidence and remaining device/accessibility checks.

## Unified Next Up and Jellyfin lists feature branch

[[Next Up, Jellyfin Playlists and Collections|Next-Up-and-Playlists]] documents recent-activity ordering, native Jellyfin playlists and Collection/BoxSet groups, account-scoped caches and durable offline server edits. Jellyfin owns list definitions, order and permissions; private iCloud synchronization carries supplemental Gus cursors, Next Up intent and activity. Previous Gus playlists support explicit import with originals preserved; duplicate-containing legacy lists are refused because Jellyfin 10.11.11 supports unique playlist items. Existing audio playlists use the audio player; ordered video autoplay requires an all-video playlist, and collections are not queues. Source implementation is under validation; signed iCloud provisioning and physical cross-device acceptance are not claimed.

## Discover and requests

[[Discover]] documents the optional Seerr integration currently in validation across the five main platforms, including first-use connect/hide and manager approvals. Watch remains unchanged.
