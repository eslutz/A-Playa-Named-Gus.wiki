# Next Up, Jellyfin Playlists and Collections

This guide describes the implementation on the unified Next Up feature branch. Signed iCloud provisioning and physical cross-device acceptance remain pending; these are not released-feature claims.

## Next Up

Home combines resumable media, next episodes, saved items, and queued video playlists in one Next Up list. Cards sort by genuine recent viewing or an explicit add/play action. Refreshing metadata does not move an item to the front. Undated saved entries retain stable order. The Home rail shows the first 20 cards; Show All opens the full list with incremental loading.

An unfinished episode suppresses that show's automatic next-episode card. Explicitly saved different episodes remain, and playlist entries preserve repetitions. Add to Next Up saves an item; it does not turn the whole Home list into an automatic player queue.

## Media context menus

Long press a media item (or open its context menu on Mac/Apple TV) in Home, libraries, search, episode lists, playlists or collections to add it to Next Up, a playlist or a collection. Movies and episodes also offer Mark Watched and Mark Unwatched. Both reset the item's resume position; Mark Watched marks it finished, while Mark Unwatched marks it unfinished. These actions update Jellyfin and retire the old local offline resume checkpoint. Playlist resume cursors remain separate from the item's watched history.

Inside Next Up or a native list, Remove from followed by the group name removes only that membership. It preserves media files and watched history. Server permissions still govern playlist and collection changes. Removing a media item from Next Up resets its Jellyfin Continue Watching position and its local offline checkpoint to zero, without marking it watched or changing playlist membership. Gus also saves a dismissal for the current device/account, so refreshes and relaunches cannot immediately restore it. Explicitly adding the item or starting playback again restores normal Next Up behavior. Mark Watched removes saved membership and resets progress; a later Mark Unwatched alone does not bring it back. Native playback completion retires the item again. Newer positive resume progress reported by Jellyfin, or newer playback activity synced from another Gus device, can also restore it; older metadata cannot undo a removal. Removing a playlist from Next Up preserves its contents and cursor; use Add to Next Up in the playlist to restore it. Automatic dismissals are device-local; saved intent and playlist queue changes retain their existing iCloud behavior.

All Next Up uses the same artwork, title typography, spacing and separators as library lists. It shows playback status and playlist position without the ambiguous Saved origin label. Grid/list selection remains local.

Next Up cards reserve one metadata row for both movies and episodes so their progress bars align. A playlist in Next Up represents all its members, so those items do not also appear individually. An unfinished episode before the playlist’s current entry is the exception: it remains independently resumable after the playlist moves ahead. Movies and current/future entries remain represented by the playlist.

## Jellyfin playlists and collections

Open Playlists from main navigation to see native playlists accessible to your Jellyfin account, including existing audio playlists. The detail screen shows the playlist cover and a thumbnail beside each entry when artwork is available. If the cover is unavailable or a content-rating limit is active, Gus uses artwork from a permitted entry when available. Jellyfin owns names, IDs, membership, order and permissions. Changes made in Gus are sent to Jellyfin. Gus caches playlists separately for each server/user account. Collections are discovered through Movies and See All; see [Jellyfin Collections](Collections).

Use the + toolbar action in Playlists to open New Playlist directly. Create a playlist and add movies or individual episodes through the Add Items toolbar icon or an item’s Add to Playlist action. The playlist title shows its item count; the content list has no heading. Open **More → Edit** to stage name, description, order and artwork changes. On a device with a file picker, a Jellyfin administrator can choose **Change Cover**, preview the image and select **Save**. If Gus cannot check artwork permissions, reconnect and choose **Retry**. Deletion asks for confirmation and preserves the underlying media. Jellyfin 10.11.11 deduplicates playlist membership: a native playlist can contain each media item only once. Gus rejects duplicate additions rather than implying that repeated entries are supported. Editing controls respect the server's permissions.

Collections are Jellyfin Collection/BoxSet library objects with their own metadata, membership and permission controls. They do not form autoplay queues. Collection management requires an online connection and does not use the playlist offline-edit queue. Deleting a playlist or collection preserves media files and watched history.

## Item-detail actions

The item-detail More menu contains Add to Playlist, Add to Collection where supported, and Mark as Watched/Unwatched. The secondary row starts with Next Up, then Start from Beginning, followed by Favorite and supported SharePlay/Download actions. Play/Resume reflects usable progress for the selected playback target, including local downloaded progress. Restart requests a zero start without preemptively resetting history or checkpoints.

## Playback

The app-wide refinement candidate carries the selected version, semantic tracks and
explicit start intent through applicable playback routes, including remote Play On.
Switching versions with progress asks for Start Over or Resume at Timestamp because
different cuts may have different timelines. Current local checkpoints keep known
source identity, and an explicitly selected version cannot silently use a different
download. Audio/subtitle remembering is opt-in on each device for the Jellyfin
account, including Watch Settings, and applies only
to later episodes in the same series. Missing or ambiguous named tracks use defaults
with a notice. Turning this setting off clears remembered tracks for the current device and account. Both this setting and Streaming Quality have an info button. Maximum allows compatible originals to play at original quality. Lower settings cap the requested bitrate.

For playlists containing only movies, episodes or video items, Play starts an untouched or finished playlist at its first item at zero; Resume continues its saved occurrence and position. The second row offers Add to Next Up or Remove from Next Up, Start from Beginning, and Shuffle when available. Tapping a video entry starts ordered playlist playback at that entry at zero, then continues through the remaining entries; it does not open item details. Play from Here does the same from the context menu. All-audio playlists start their audio queue at the tapped track; mixed-media entries continue to play individually. Ordered playlist playback runs independently of normal series autoplay. Existing all-audio playlists offer Open Audio Playlist and use Gus's audio player. Mixed-media playlists open entries individually rather than starting a video autoplay queue.

Missing, restricted or failed video entries stop with Retry, Skip and Stop. Choose Replacement uses scoped media recovery without deleting downloaded files or transferring watched progress automatically. Changes made during playback apply on the next start; entries removed during playback are not started afterward. Closing playback preserves its position.

## Offline edits and uncertain outcomes

Gus saves each list edit durably on the device for the current Jellyfin account. When the server is unavailable, cached lists show those pending changes and the app reports that they are waiting for the server. Reconnect and refresh to reconcile server state and pending operations. These server edits are not carried between devices by iCloud.

If a create or add request loses its response, it may already have succeeded on Jellyfin. Gus marks an uncertain change for review instead of blindly resending it. Under Changes Need Review, refresh and inspect the list in Jellyfin, then explicitly choose Retry After Checking Jellyfin or Discard Change as appropriate. Retrying without checking can create a duplicate list or entry. Permission changes and missing lists also require resolving the server state before editing can continue.

Collection edits remain online-only and use no playlist offline journal. The
refinement candidate blocks another mutation after an uncertain collection result
until you refresh, review the server snapshot and choose Use Current Server State.
A partially saved metadata/artwork edit is reported as partial. Watched and favorite
actions also require status reconciliation after uncertain or partial writes.

## Retired local playlist formats

The app-wide refinement candidate removes previous Gus-owned playlist imports and
old unscoped/bare-array queue readers. Data present only in those retired formats
is not carried forward. Current Jellyfin playlists, offline drafts and supplemental
playback state remain supported. See [App-wide refinement](App-Wide-Refinement).

## iCloud and accounts

Open **Settings → iCloud Sync → Sync Gus Resume and Next Up** to manage playback sync. Check the status below that switch for changes waiting to sync. Devices that support [[For You sharing|Library-Search-and-For-You]] show its switch above the playback setting. Each device must independently sign in to the same Jellyfin server/user and iCloud account. Gus uses the identity reported by the server.

For native Jellyfin lists, iCloud synchronizes Gus resume cursors, saved Next Up intent, and activity dates. Native list names, membership, order and permissions come from Jellyfin, and pending playlist edits stay on their originating device. Collections have no offline edit journal. Credentials, server URLs, signed artwork URLs, downloaded files, and imported Jellyfin watch history are excluded. Downloads remain device-local.

When iCloud sync is enabled, changing iCloud accounts isolates supplemental Gus state. When sync is disabled, iCloud account notifications leave local saved data visible. The first verified iCloud identity preserves current local saved-queue order and discovery ranks; later identities remain isolated. Changing Jellyfin server/user isolates native caches and pending server edits. Same-server playlist sharing is governed by Jellyfin's permissions; private CloudKit sync is not a public-sharing mechanism. Signed iCloud container/provisioning and physical iPhone → Apple TV sync still require acceptance.

After natural playlist completion, the detail view returns to Play and item 1 of n. The next ordered playback begins at zero; the completed playlist stays out of automatic Next Up suggestions. iPhone playlist editors use leading drag handles with accessible Move Up/Down actions.
