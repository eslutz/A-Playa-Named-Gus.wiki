# Next Up and Video Playlists

This guide describes the implementation on the unified Next Up feature branch. Signed iCloud and physical cross-device acceptance remain pending; it is not a released-feature claim.

## Next Up

Home combines resumable media, next episodes, saved items, and queued playlists in one Next Up list. Cards sort by genuine recent viewing or an explicit add/play action. Refreshing metadata does not move an item to the front. Legacy entries with unknown dates retain stable order. The Home rail shows the first 20 cards; Show All opens the full list with incremental loading.

An unfinished episode suppresses that show's automatic next-episode card. Explicitly saved different episodes remain, and playlist entries preserve repetitions. Add to Next Up saves an item; it does not turn the whole Home list into an automatic player queue.

## Playlists

Open Playlists from main navigation. Create a named list and add Jellyfin movies or individual episodes through Add Media or an item's Add to Playlist action. Rename, remove entries, and reorder through native list controls or Move Up/Move Down actions. Repeated entries remain separate.

Play from Beginning starts at the first entry at zero; Continue Playlist resumes the saved entry/position; Play from Here starts at the selected entry. Playlist playback follows the saved order independently of normal series autoplay. Missing/restricted/failed entries stop with Retry, Skip, and Stop. Choose Replacement reuses scoped media recovery without deleting downloaded files or copying progress blindly.

Edits made during playback apply on the next start; entries removed during playback are not started afterward. Closing playback preserves its position. Deleting a playlist removes only that list, not media or watched history.

## iCloud and accounts

Settings → iCloud Sync controls Sync Playlists and Next Up. When available, the app uses your private CloudKit database. Each device must independently sign in to the same Jellyfin server/user and iCloud account. Server-reported identity is used; matching names or URLs are insufficient.

Sync includes playlist names, entry references/order, playlist position, saved Next Up intent, and Gus activity dates. It excludes credentials, server URLs, signed artwork URLs, downloaded files, and imported Jellyfin watch history. Downloads remain device-local. Offline edits persist locally and wait for sync; the app reports its sync state.

Switching iCloud or Jellyfin accounts isolates lists and pending changes. The same iCloud account is required for cross-device sync; public sharing and external streaming-service integrations are not included.
