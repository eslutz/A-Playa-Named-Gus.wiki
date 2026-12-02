# Features and Platforms

A Playa Named Gus targets iOS, iPadOS, tvOS, visionOS, and macOS from a single SwiftUI app target, plus a watchOS companion (`GusWatch`).

In builds with the book detail update, **Books and Audiobooks** are separate navigation destinations on iPhone, iPad, Mac, Apple TV, and Vision Pro. Both can draw from the same Jellyfin library. In the updated detail screens, the Books grid and list show the authors credited across accessible volumes alongside the book count. Audiobook details show author and narrator credits separately. Choose **Show More** when a synopsis is clipped. On iPhone, iPad, Mac and Vision Pro, **More → Share** opens the system share sheet with the original ebook, subject to download permission. A copy saved by the same account can be shared offline. Started titles show reading or listening progress below the primary action when that action is available.

In builds with the reader update, the title menu offers both **Mark as Read** and **Mark as Unread** for books, and **Mark as Finished** and **Mark as Unfinished** for audiobooks. Marking a title unread or unfinished clears its saved position so the next session starts at the beginning.

While reading an EPUB on iPhone or iPad, tap the center of the page to hide or reveal the controls and progress. The footer shows whole-book progress and stable positions for text that reflows. Downloaded PDFs show page numbers. Open **Aa** to change text size, font, page appearance, reading mode, margins, or spacing where the book format supports them. Gus remembers those choices for that account on the device. Animated page turns are on by default for edge taps and keyboard navigation, and follow Reduce Motion.

Open the **Collections** tab to browse all Jellyfin collections, or choose **Collections** in Movies, Books or Audiobooks to start with that format. Add titles individually or combine ebooks and audiobooks in the same collection. Each title keeps its original series metadata and progress. See [[Jellyfin Collections|Collections]].

On iPhone, iPad, Mac and Vision Pro, administrators can use **New Series** and **Edit Series** to update ebooks on an online Jellyfin 12 server. Review the affected titles before applying changes. Removing the last member clears the stack. Series with a separate server-assigned ID are read-only in Gus because Jellyfin’s ebook editor updates the series name. These edits live in Jellyfin’s library database. Embedded file tags retain their original values and can be reimported by a metadata replacement. Audiobook stacks require a series name that Jellyfin returns for the title. Standard Jellyfin 10.11.11 and 12.4.0 omit that information. [Audiobook series support is tracked in issue #55](https://github.com/eslutz/A-Playa-Named-Gus/issues/55).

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
| Optional Seerr Discover | Core integration under validation on iPhone, iPad, Mac, Apple TV, and Vision Pro; catalog browsing/search, title/person/season details, movie/season requests, own history/cancellation, and permission-gated manager review. See [[Discover]]. |
| Seerr preferences and issues | Candidate native catalog/email-event preferences, own issue history/reporting/comments and permitted resolve/reopen, plus permission-gated blocklist controls; see [[Discover]] for scope and removal effects. |
| Item detail metadata | Implemented |
| Series, seasons, episodes | Implemented |
| AVKit video playback | Implemented (direct play at original quality for compatible files; `hev1` HEVC MP4 files use a lossless server remux into Apple-compatible HLS; HEVC-preferred transcoding when needed) |
| Playback progress reporting | Implemented (pause/resume report immediately) |
| Audio and subtitle track selection | Implemented (instant in-place switching on direct-played files) |
| Streaming quality and auto-play settings | Implemented (Settings → Playback) |
| Chapters, next-up prompt, and episode auto-play | Implemented |
| Now Playing metadata | Implemented, device verification still matters |
| AirPlay and PiP surfaces | Implemented where supported, manual verification still matters |
| Music and audiobook playback | Implemented (queue, shuffle/repeat, speed, chapters) |
| Photo library browsing | Implemented |
| Live TV / DVR | Channels, recordings, and scheduled recording management. Builds with Guide add current and upcoming listings and permission-gated recording. |
| Books (EPUB reading on iOS/iPadOS) | Implemented |
| Offline downloads | Implemented on non-tvOS platforms |
| Customizable main navigation | Implemented |
| Deep links, Handoff, Spotlight, Siri/App Intents | Implemented |
| Content-aware tvOS Top Shelf | Implemented |
| CarPlay audio surface | Implemented for iPhone. Apple granted CarPlay Audio. Signed-device acceptance is pending. |
| Family-safety content gating | Implemented |
| SharePlay / remote sessions | Implemented; SharePlay uses Apple Group Activities with item-detail system launch, remote sessions remain Jellyfin-gated |
| watchOS companion | Implemented (on-device verification matrix pending) |
| visionOS Gus Cinema | Implemented |
| visionOS spatial/stereo playback | Implemented with direct-play requirements and graceful fallback |

## Live TV Guide and fullscreen video

Open **Live TV → Guide** to browse current and upcoming airings. Channels shows the channel number to the left of the logo when Jellyfin provides one. On iPhone in portrait, swipe sideways to browse times while channel numbers and logos stay in place. The guide highlights live programs and marks the current time with a vertical line. Choose a date with the calendar picker. On Vision Pro, the time range is displayed as text and **Jump to now** appears when the current time is outside the visible range. With accessibility text sizes, the guide shows a schedule grouped by channel. Open a current airing to watch its channel. With Jellyfin DVR management permission, open a current or upcoming airing and choose **Record**. A recording is marked Scheduled after Gus sees its timer on the server.

In the Vision Pro update following build 65, **Play** and **Resume** open the system player while Gus prepares the stream. You can use the player’s upper-leading dismissal control during loading or playback to return to the screen you opened it from.

In builds with the Vision Pro autoplay fix, the system player stays open while the next episode loads with **Auto-play next episode** enabled, so playback can continue in the Apple Environment you selected.

On iPhone and iPad, fullscreen video uses Apple’s playback controls. Tap the video to reveal the close button and other controls. Choose a Jellyfin version and available server-side audio or subtitle tracks before starting playback from detail.

### Skip intro and credits

When Jellyfin supplies media segments for the primary streaming version, **Skip Intro** and **Skip Credits** appear during those segments. On Apple TV and Vision Pro, look for the contextual action in the player. On iPhone, iPad, and Mac, look near the lower-right edge of the picture. On iPhone and iPad, the button moves inward where the picture extends behind system controls. On Apple Watch, use the button below the video.

**Skip Credits** jumps to the end of the marked credits so you can still see any footage after them. When the credits reach the end of the video, Gus completes the item immediately and continues in playlist order or starts the next episode when **Auto-play next episode** is enabled.

## Refinement candidate

The [app-wide refinement guide](App-Wide-Refinement) covers account recovery,
retained-content refresh, complete browsing, alternate versions, opt-in track
preferences, native preview limits, reader content recovery, Live TV delivery
compatibility and removal of retired saved-data formats.
These changes require final-revision validation and release acceptance. Version
changes ask for Start Over or explicit timestamp reuse, reject timestamps at or beyond
the selected version's known length, and resume from new progress after playback.
Canceled preparation preserves the pending start choice. Track remembering is opt-in
for each device/account, including Watch Settings, and same-series only. Native actions separate accepted,
confirmed and uncertain outcomes, including collection readback before another edit.
Current-format download metadata errors preserve the files and expose retry rather
than an empty library.

Artwork uses native AsyncImage. OS 26 keeps system-owned image transport behavior;
OS 27 uses a connection-owned memory cache canceled and cleared on retirement.
Compatible HLS I-frame renditions are preserved for previews where native AVKit
exposes them; thumbnail UI depends on the platform. The observed iPhone simulator
run verifies seeking, not thumbnail display. Apple TV chapter artwork is separate;
stock Jellyfin JPEG trickplay does not add thumbnails to AVKit's scrubber.

## Platform Notes

### iOS and iPadOS

- Native SwiftUI navigation and system controls.
- Background-capable downloads.
- AVKit playback, PiP/AirPlay surfaces, and Now Playing integration where supported.
- In-app EPUB reading via Readium (iOS/iPadOS only).
- On iPhone, CarPlay offers audio for the active account, including completed audio in **Downloads**. Eligible items offer native version and audio choices.
- Handoff, Core Spotlight, and Siri/App Intents integration. See [Siri and Shortcuts](Siri-and-Shortcuts) for action recipes and privacy settings in builds with the expanded catalog.
- Dynamic Type and VoiceOver are part of the acceptance bar.

### tvOS

- Native focus-driven layout. [PR #28](https://github.com/eslutz/A-Playa-Named-Gus/pull/28) adds artwork card focus, a full-screen appearance-aware browsing canvas, readable system focus contrast, and TV-sized cast and About sections. Play has its own row; Next Up, Favorite, Watched/Unwatched, and Add to Playlist (movies and episodes) are exposed as second-row icons. More contains Start from Beginning. Light, Dark, and System apply to Settings and browsing; dark contrast is scoped to controls over the detail artwork. Physical Apple TV acceptance and TestFlight availability remain pending.
- `AVPlayerViewController` playback surface.
- SharePlay can join and coordinate incoming sessions; Apple does not expose the native SharePlay sharing controller on tvOS.
- Content-aware Top Shelf surfacing Continue Watching plus Home/Search/Settings routes.
- Offline downloads are intentionally unavailable.

### visionOS

- Native sidebar-adaptable tabs and glass presentation surfaces. Search comes first in the vertical tab bar. Home is the default starting section. Up to seven content sections appear beside it. Larger configurations show six content sections plus More. Section navigation history is preserved.
- Vision Pro glass adapts to room lighting. Saved light and dark choices from older builds use the system appearance.
- Live TV and Downloads keep their section picker in place as content changes. Downloads provides a direct **Manage downloads** action.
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
- In the refinement candidate, unavailable track choices show a notice. Prepared audio keeps track details visible during later loading or failure with unavailable transport disabled; loading video offers Cancel.

## Unsupported or Deferred

- Expanded immersive environments for Gus Cinema are future work.
- An Apple Intelligence library assistant / generated artwork is future work.
- MVC 3D decoding is unsupported because Apple platforms do not provide a usable decoder.
- Offline subtitle sidecar downloads are not in the current download scope.
- Additional media-server backends (e.g. Emby) are deliberately out of the 1.0 scope; the provider boundary keeps the path open.

## Downloads and transfer feedback

Open **Downloads** to browse completed media on this device for your account. Search locally, filter by media type, browse shows by season, or start a movie, episode, audio item or supported book. Open the ellipsis menu and choose **Manage Downloads** for transfer controls and storage information. Missing or incomplete files are not offered as playable; artwork uses a saved thumbnail or a placeholder. Home also links to Downloads when the server cannot be reached.

In **Settings → Downloads**, choose **Select** and tap the downloads you want to remove, or choose **Select All**. The trash action appears when you select a download. Confirm to remove those copies from this device. If Gus reports that the account has reached its download storage limit, remove a download to make room before starting another.

The transfer screen shows bytes received even when Jellyfin does not supply the total size. A percentage and approximate time remaining appear when the total and measured rate support them. Waiting, paused, saving, and failed states are distinct; an unavailable processing estimate is shown honestly. Jellyfin device-session telemetry cannot reliably identify simultaneous download preparation, so Gus does not reuse another item's percentage.

The native transfer session is designed to continue through normal backgrounding or locking. On iOS/iPadOS the background lifecycle bridge finalizes completed files without waiting for the Downloads screen. Do not force-quit Gus while downloading. OS scheduling and connectivity can affect completion time. Offline playback uses local resume checkpoints and synchronizes them later when the account/server is reachable. The October 2026 implementation still requires physical-device background and airplane-mode acceptance.

## UI recovery update under validation

On iPhone, the first three visible sections appear as tabs. Open **More** for the remaining sections, or use the separate **Search** tab. Switching tabs keeps your place. From an overflow section, Back returns to More.

Select a genre, studio or person on a detail page to browse matching titles. Back returns to that detail, including when you opened it from a link. To reopen the results later, choose the entry in **Search → Recent Searches**. When you start from a text search, Back returns through the detail to your original results. **Clear Results** returns the text search to Recent Searches.

Closing Now Playing keeps the queue playing. Open Now Playing to return to the queue or pause it. Stop ends playback. Album playback uses the same queue. Signing out or switching accounts stops audio.

Connection attempts and media preparation offer cancellation, failed requests offer retry, and long item descriptions have Show More. Restricted library/search pages can offer Continue Searching rather than declaring an empty result prematurely.

These changes are under validation and depend on the installed release. See the app repository's `Documentation/Reviews/2026-10-10-ui-remediation/REPORT.md` for finding-by-finding evidence and remaining device/accessibility checks.

Recent Searches keeps up to 20 completed keyword, natural-language and metadata searches on this device for the current Jellyfin server and account. A natural-language query enters history when its results load. When natural-language search is unavailable, replay uses the same text as a keyword search. Select an entry to run it again. Use **Remove from History** on an entry or **Clear Search History** to remove them all. Removing an account deletes its search history.

On iPhone, rotating keeps the current screen and navigation history, including the selected season or Downloads filter and search text.

## Saved item recovery

See [Missing artwork and unavailable saved items](Stale-Media-References) for reference refresh, replacement selection, downloaded-file preservation, and progress-transfer confirmation.

## Unified Next Up and Jellyfin lists feature branch

[[Next Up, Jellyfin Playlists and Collections|Next-Up-and-Playlists]] documents recent-activity ordering, native Jellyfin playlists and Collection/BoxSet groups, account-scoped caches and durable offline server edits. Jellyfin owns list definitions, order and permissions; private iCloud synchronization carries supplemental Gus cursors, Next Up intent and activity. The refinement candidate removes retired Gus-only playlist imports and old queue readers without importing that retired data. Current Jellyfin lists, offline drafts and supplemental playback state remain supported; Jellyfin 10.11.11 supports unique playlist items. Existing audio playlists use the audio player; ordered video autoplay requires an all-video playlist, and collections are not queues. Source implementation is under validation; signed iCloud provisioning and physical cross-device acceptance are not claimed.

## October 16 TV refinements (under validation)

The follow-up TV interface uses the same plus symbol for Add to Next Up and the list-with-plus symbol for Add to Playlist throughout Gus. Resume progress sits on the bottom of artwork; watched posters use a written Watched status. TV detail actions have visible labels. The sidebar header contains the current account and server avatar, with profile editing and saved-account switching. Library filters scroll with the library heading. Cast captions have inset, wrapping text, and About uses wide sections instead of narrow horizontal cards.

In **Settings → Account**, select the row with your username on iPhone, iPad, Mac or Vision Pro. On Apple TV, use the account menu at the top of the expanded sidebar on tvOS 27, or Settings on tvOS 26. The Watch companion receives profile name updates from the paired iPhone when WatchConnectivity is available.

The editor updates your Jellyfin username, preferred audio and subtitle languages, profile picture and password. Select your picture or its edit badge and choose **Choose Photo** or **Remove Photo**. The photo picker uses Photos on iPhone, iPad, Mac and Vision Pro and your Jellyfin library on Apple TV. To change your password, enter it twice. The eye beside each new-password field reveals or conceals that entry. Renaming the user changes your Jellyfin sign-in name. Changing the password signs your other Jellyfin devices out.

When Jellyfin enables Quick Connect, choose **Quick Connect → Authorize Another Device** in your profile. Enter the six-digit code displayed on the device you want to sign in, then choose **Authorize Device**. Both devices must use the same Jellyfin server.

Enter your current Jellyfin password to save profile edits. In builds that support passwordless profile editing, leave Current Password blank if your account has no password. Choose **Save** on iPhone, iPad or Apple TV, or **Save Changes** on Mac or Vision Pro. If the server accepts only part of an edit or reports an uncertain result, use **Reload Profile** to check what was saved.

Playback Details describes delivery, source video metadata, and tracks as readable information. Native AVKit audio/subtitle selectors are retained; a distinct Server Tracks menu appears only for choices that require Jellyfin. These changes are in PR #30 and still require signed distribution and physical-device acceptance. Mac visual verification remains incomplete; source builds and hosted Mac unit tests pass. The owner confirmed the earlier HEVC playback repair works on their TV.

Hero download controls use the same sizing as neighboring actions on iPhone, iPad, Mac, and Vision Pro, including queued, active, paused, and completed states. tvOS does not support downloads.

## Client logs

Open **Settings → Developer → Client Logs** to inspect recent app events. Choose an event for its recorded fields or **View All Events** for the full list. Under **Device Performance**, select the retained report count and then a report to see its available details. Reports arrive periodically on platforms with MetricKit support.

## Discover and requests

[[Discover]] documents the optional Seerr 3.x integration under validation across the five main platforms: account-scoped setup, catalog shelves and paging, movie/show/person search, title/person/season details, request review and quota eligibility, own history and cancellation, and manager approval or decline. Connections and session cookies stay on each device; passwords are not saved by Gus. Watch has no Discover destination. Implementation and release acceptance are tracked separately.

## iOS appearance and browsing

Settings → Appearance keeps light/dark appearance separate from Theme. Theme offers Gus Default, Apple Default, or an opaque custom accent selected with the system color picker. The choice stays on this device across accounts and relaunches. The selected accent is the base color for themed controls. The rendered tint and foreground can vary by background, appearance and Increase Contrast.

In **Settings → Appearance**, enable **Show Series Progress** to show available progress on series artwork. It starts off on each device. Individual episode progress is shown independently. Season selection lists all available seasons. In episode rows the description follows the last line of the title, and an episode without a description leaves space only for its title.

## Age range and content restrictions

On supported iPhone, iPad and Mac builds, Gus offers an age-range check after sign-in. Choose **Not Now** if sharing is optional, or run **Check Age Range** later in **Settings → Content Restrictions**. When Apple requires sharing, Gus checks before opening media. If you first try to play audio through CarPlay or Siri, open Gus on your iPhone to complete the required check.

A shared range below 13 sets the maximum to **All Ages**, 13–15 to **Teen**, and 16–17 to **Mature**. These limits hide unrecognized and unrated media. You can choose a stricter household rating. Only an updated Apple range can raise the age-based maximum. A shared adult range leaves your household settings in effect. The limit applies on this device across Jellyfin accounts. Set Jellyfin parental controls to manage access from other clients.

Home combines Recently Added shelves by media type across accessible libraries. All Next Up supports list and grid layouts. Library toolbars retain separate layout and filter controls; the filter uses the native decreasing-lines symbol. Closing Now Playing leaves prepared audio running in the mini-player. Read-only sheets use leading Close; editors use trailing Done or Save.

On portrait iPhone, the audio player places Queue and AirPlay alongside the lower playback controls. Narrow layouts can wrap the control row, and larger content remains scrollable.
