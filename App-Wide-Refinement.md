# App-wide refinement

This guide describes the implementation candidate. Current refinement runtime
validation is simulator-only; physical-device and native macOS runtime acceptance
are not established. Release availability is tracked separately; this guide does
not announce an App Store or TestFlight release.

## Accounts and recovery

An expired Jellyfin credential asks you to sign in again without deleting current
saved queues, playlist positions or downloaded media. A permission-denied action
is a separate error and does not sign you out. Changing credentials or a server
endpoint rebuilds the active connection, including the Watch companion. Explicit
Sign Out retains its existing data-removal policy and remains separate from expiry recovery.

## Browsing and actions

Refreshing keeps usable content visible and offers retry feedback when the refresh
fails. If a full list stops before Jellyfin's advertised total, the loaded items
stay visible with retry. Filter changes supersede older requests. Full albums,
photos, episodes and Live TV lists continue beyond a first page; Home and Watch preview shelves remain
intentional previews. Recently Added can expand on the main Apple platforms.
Series initially follows the resume/next episode target unless you have selected
a season. Cards share complete episode identity and playback status for VoiceOver.

Responsive player, album, music-library and About-card layouts keep one set of controls and native focus targets while adapting to width or larger text. The standard artwork-backed detail header keeps an opaque background behind its title, metadata and synopsis at every width. Native focus and contrast checks remain in progress.

On Apple TV, closing a playlist or collection task returns to More. Finishing or canceling a version choice returns to Version on the detail page.

On Vision Pro, up to eight visible sections appear directly. Larger configurations show the first seven in order plus More, preserving each section's navigation history. When More is no longer needed, selection returns to the first direct section.

Live TV distinguishes not-configured and restricted access from request failures;
successful sections remain usable when another fails. Actions distinguish a pending
request, server acceptance, observed confirmation and an uncertain result. Remote
Play On preserves selected source, tracks and start position; acceptance alone does
not confirm the other player's state. Inspect that player before repeating an
uncertain command. Profile saves require readback before confirmation. Canceling
a save after it was sent may still leave changes on Jellyfin; reload the profile
before saving again. If a username
change succeeds but playback preferences are denied, Gus reports the partial result
and shows the current Jellyfin username. Known partial success is not labeled as
uncertain. A watched
action can reset progress before its later status write fails; Gus reports that
partial outcome and asks for a status refresh.

Collection edits remain online-only. After an uncertain collection change, refresh,
review the server collections and explicitly choose Use Current Server State before
another edit. Playlist and Seerr edits retain their existing review journals;
Seerr authentication errors affect its connection independently. Initial reader
opening failures offer Try Again. Later missing or unreadable book content, including
prefetched resources, shows a nonblocking notice while retaining the current reader
and last valid saved locator. Dismiss keeps the reader open; Try Again opens a new
native navigator from that saved position. Chapter selection checks the target
resource before requesting navigation, with one 30-second readiness budget. Closing
the reader or retiring its account rejects late callbacks.

## Playback

Gus continues to use AVPlayer with Apple's native AVKit controls. Preparing media
and actually playing it are distinct states. Errors close the current playback
session and trigger bounded cleanup attempts for known live resources. Failed
cleanup is reported as unconfirmed. If the system cannot activate playback audio,
Gus shows a recoverable error for audio or video. Try Again begins a new attempt. An interrupted
server response may leave an allocation whose identifier the client never received;
server cleanup still matters for that case.

Compatible files remain eligible for direct delivery. When Jellyfin repackages video,
Gus advertises fMP4 HLS first and an H.264 HLS option with TS segments for Live TV
compatibility mode. Live TV still requires configured channels and account access.

When alternate versions are available, changing version asks whether to start over
or use the existing timestamp. Different cuts may have different timelines.
After playback starts, reopening uses that version's new progress instead of
repeating the earlier start choice. Canceling preparation preserves the choice.
Resume is unavailable when its timestamp is at or beyond the selected version's known length.
Remembering audio/subtitle choices is opt-in for each device and Jellyfin account,
including Watch Settings. It applies
semantic choices to later episodes of the same series, with server/system defaults
when no unambiguous match exists, with a notice. Custom track names are matched
conservatively, including non-English titles. Remembered preferences contain no
source-local stream numbers.

With remembering enabled, original downloaded episodes also use these preferences
when their saved embedded tracks match. Explicit audio/subtitle choices, including
Subtitles Off, take priority over remembered choices. Original media-file downloads
do not include separate subtitle/audio sidecars. A remembered or explicitly
requested track that is unavailable offline falls back to defaults with a notice.

When CarPlay audio is enabled by the app's entitlement, items with multiple eligible versions or audio tracks open native Playback Choices before Play. Single-choice items start directly. Version changes with progress ask for Start Over or Resume at Timestamp; audio choices keep their semantic identity across the selected version. CarPlay remains audio-only.

On Watch, audio and video show a notice when a selected track is unavailable. After audio has been prepared, the player keeps track details visible during later loading or failure, with transport disabled until ready. Video loading offers Cancel. Play On distinguishes an accepted command from a player update confirmed by the server; acceptance alone does not prove remote playback.

Local checkpoints retain known version identity. Downloads with an identified
source cannot silently stand in for another selected version. An existing download
whose source is unknown remains usable as the downloaded version; it does not
satisfy an explicit alternate-version choice. Selected audio is retained when a
non-native audio source is converted for download. Offline playback uses the saved
version's known duration. For remuxed or converted downloads, Gus omits original
server track choices that cannot be verified against the saved file. Online
automatic 3D detection follows the selected or negotiated version; local video
keeps its existing 2D playback policy.

Compatible HLS I-frame renditions are preserved for previews where native AVKit
exposes them; thumbnail UI depends on the platform. The observed iPhone simulator
run verifies seeking, not thumbnail display. Apple TV chapter markers/artwork are
a separate feature when available. Jellyfin JPEG image playlists alone do not
supply AVKit scrubber thumbnails. Gus does not add a custom scrubber or another
playback engine.

## Artwork

Artwork keeps native AsyncImage rendering and ordered alternatives for missing
images. OS 26 retains the system's native image transport/cache behavior. OS 27
uses an account/connection-owned native image session with a memory-only cache;
retiring that connection cancels requests and clears its cache. This does not
establish identical cache behavior on every OS/device.

## Saved data

Current server-backed playlists, offline draft reconciliation, saved intent,
playback positions and current iCloud identity ownership remain supported.
Retired local-only playlist imports and old unscoped/bare-array queue readers have
been removed. Data that exists only in those retired formats is not imported.
First verified iCloud identity ownership still applies to current local data;
subsequent accounts cannot claim another account's records.

Storage usage and active/paused counts show Unavailable when download metadata cannot be read.

Unreadable current download metadata is preserved and shown as a load error with
Try Again. A readable snapshot for the same account stays visible; another account
never inherits it. Gus does not label an unreadable download catalog as empty or
overwrite it to recover. Completed transfers retain staging until file and metadata
finalization succeeds; the background completion barrier waits for finalization.
If saving a transfer observation fails, its latest observed state remains visible
with a storage error. This does not mean that the latest state was saved to disk.

Diagnostics remain local and contain typed numeric/boolean events. Disk writes run
through a coalescing worker. Flush waits for the local write; abrupt termination
can lose events that have not reached that barrier.
