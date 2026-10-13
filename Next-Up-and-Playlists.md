# Next Up, Jellyfin Playlists and Collections

This guide describes the implementation on the unified Next Up feature branch. Signed iCloud provisioning and physical cross-device acceptance remain pending; these are not released-feature claims.

## Next Up

Home combines resumable media, next episodes, saved items, and queued video playlists in one Next Up list. Cards sort by genuine recent viewing or an explicit add/play action. Refreshing metadata does not move an item to the front. Legacy entries with unknown dates retain stable order. The Home rail shows the first 20 cards; Show All opens the full list with incremental loading.

An unfinished episode suppresses that show's automatic next-episode card. Explicitly saved different episodes remain, and playlist entries preserve repetitions. Add to Next Up saves an item; it does not turn the whole Home list into an automatic player queue.

## Jellyfin playlists and collections

Open Playlists & Collections from main navigation to see native lists accessible to your Jellyfin account, including existing audio playlists. Jellyfin owns their names, IDs, membership, playlist order and permissions. Changes made in Gus are sent to Jellyfin and become available to other clients through that server. Refresh to load current server state. Gus keeps a separate cache for each server/user account so previously loaded lists remain browsable without a connection.

Create a playlist and add movies or individual episodes through Add Media or an item's Add to Playlist action. Rename, remove entries, and reorder with native list controls or Move Up/Move Down. Jellyfin 10.11.11 deduplicates playlist membership: a native playlist can contain each media item only once. Gus rejects duplicate additions rather than implying that repeated entries are supported. Editing controls respect the server's permissions.

Collections are Jellyfin Collection/BoxSet groups. Create or rename a collection, add titles, and open their details. Collections do not form ordered autoplay queues. Deleting a playlist or collection removes that server list, preserving media files and watched history.

## Playback

For playlists containing only movies, episodes or video items, Play from Beginning starts the first entry at zero, Continue Playlist resumes the saved entry and position, and Play from Here starts the selected entry. Ordered playlist playback runs independently of normal series autoplay. Existing all-audio playlists offer Open Audio Playlist and use Gus's audio player. Mixed-media playlists open entries individually rather than starting a video autoplay queue.

Missing, restricted or failed video entries stop with Retry, Skip and Stop. Choose Replacement uses scoped media recovery without deleting downloaded files or transferring watched progress automatically. Changes made during playback apply on the next start; entries removed during playback are not started afterward. Closing playback preserves its position.

## Offline edits and uncertain outcomes

Gus saves each list edit durably on the device for the current Jellyfin account. When the server is unavailable, cached lists show those pending changes and the app reports that they are waiting for the server. Reconnect and refresh to reconcile server state and pending operations. These server edits are not carried between devices by iCloud.

If a create or add request loses its response, it may already have succeeded on Jellyfin. Gus marks an uncertain change for review instead of blindly resending it. Under Changes Need Review, refresh and inspect the list in Jellyfin, then explicitly choose Retry After Checking Jellyfin or Discard Change as appropriate. Retrying without checking can create a duplicate list or entry. Permission changes and missing lists also require resolving the server state before editing can continue.

## Import previous Gus playlists

Import Gus Playlists offers an explicit copy of previous Gus-owned playlists into Jellyfin. It does not silently migrate or discard the originals. Original records remain preserved; successfully imported lists appear as native Jellyfin lists and no longer need another import. An uncertain import outcome follows the same review process as a create/add request. Only entries usable in the current Jellyfin account can be imported. A legacy list containing repeated media items stays intact and cannot be imported until duplicates are explicitly removed; Gus reports the limitation instead of silently collapsing entries.

## iCloud and accounts

Settings → iCloud Sync controls supplemental Gus synchronization through your private CloudKit database. Each device must independently sign in to the same Jellyfin server/user and iCloud account. Server-reported identity is used; matching names or URLs are insufficient.

For native Jellyfin lists, iCloud synchronizes Gus resume cursors, saved Next Up intent, and activity dates. Native list names, membership, order and permissions come from Jellyfin, and pending server edits stay on their originating device. Legacy Gus-owned playlist records remain preserved for explicit import. Credentials, server URLs, signed artwork URLs, downloaded files, and imported Jellyfin watch history are excluded. Downloads remain device-local.

When iCloud sync is enabled, changing iCloud accounts isolates supplemental Gus state. When sync is disabled, iCloud account notifications leave local saved data visible. The first verified iCloud identity preserves an upgraded installation's undated saved-queue order and discovery ranks; later identities remain isolated. Changing Jellyfin server/user isolates native caches and pending server edits. Same-server playlist sharing is governed by Jellyfin's permissions; private CloudKit sync is not a public-sharing mechanism. Signed iCloud container/provisioning and physical iPhone → Apple TV sync still require acceptance.
