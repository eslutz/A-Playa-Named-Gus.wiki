# Features and Platforms

A Playa Named Gus targets iOS, iPadOS, tvOS, visionOS, and macOS from a single SwiftUI app target.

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
| AVKit playback | Implemented |
| Playback progress reporting | Implemented |
| Audio and subtitle track selection | Implemented |
| Chapters and next-up prompt | Implemented |
| Now Playing metadata | Implemented, device verification still matters |
| AirPlay and PiP surfaces | Implemented where supported, manual verification still matters |
| Offline downloads | Implemented on non-tvOS platforms |
| visionOS Gus Cinema | Implemented |
| visionOS spatial/stereo playback | Implemented with direct-play requirements and graceful fallback |

## Platform Notes

### iOS and iPadOS

- Native SwiftUI navigation and system controls.
- Background-capable downloads.
- AVKit playback, PiP/AirPlay surfaces, and Now Playing integration where supported.
- Dynamic Type and VoiceOver are part of the acceptance bar.

### tvOS

- Native focus-driven layout.
- `AVPlayerViewController` playback surface.
- Top Shelf extension routes to Home, Search, and Settings.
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
- Window sizing and sidebar state restoration.

## Unsupported or Deferred

- watchOS companion app is a future feature, not part of the 1.0 App Store path.
- Expanded immersive environments are future work.
- MVC 3D decoding is unsupported because Apple platforms do not provide a usable decoder.
- Offline subtitle sidecar downloads are not in the current download scope.
