# Jellyfin Collections

This guide covers builds with native Jellyfin collection support.

## Discover collections

Open **Collections** in the main navigation to see every collection available to your account, including empty collections. This section appears by default when Jellyfin lists a Collections library for your account. In **Settings → Navigation**, you can show, hide or reorder it. On iPhone, moving it into the first three visible sections puts it directly on the tab bar. On Apple TV, select the Collections row to move or hide it. Select **Show Collections** under **Hidden** to restore it.

In **Movies**, **Books** or **Audiobooks**, choose **Collections** to see collections containing an accessible title in that format. From an individual movie library, the Movies filter matches titles in that library. A collection containing both an ebook and an audiobook appears under both format filters. Choose **All** to return to every collection. A movie’s details also link to its collections, and collections appear in search results.

Jellyfin stores each collection on its server. A collection is shared with accounts that have access. An individual title can belong to several collections, including collections that mix formats.

Series stacks in the Books and Audiobooks grids come from series metadata on the titles. You can add individual volumes to a custom collection without changing the series or the reading order. This also works for audiobooks on servers that omit series metadata. See [[Features and Platforms|Features-and-Platforms]].

## Browse a collection

The detail screen shows artwork, available metadata and accessible titles. Movies, Series, Books, Audiobooks and Other Titles have separate sections. Opening a mixed collection shows its accessible members across formats, regardless of which filter you used to find it. Default Order follows Jellyfin's returned order; Title sorts ascending; Release Date sorts oldest first, with unknown dates last. Restricted titles and their counts are not displayed.

Open an individual title to play it. A collection does not create a playback queue, save a playlist cursor or automatically start the next movie.

## Manage collections

On iPhone, iPad, Mac and Vision Pro, choose **New Collection** in the collection browser to create an empty collection. From an individual movie, ebook or audiobook, choose **Add to Collection** in the context menu or detail actions. Select an existing collection or use **Create and Add** to make one with that title.

In collection details, choose **Add Titles**, select a format, search for titles, select the ones you want, then choose **Add**. **Edit**, **Delete** and membership actions depend on your Jellyfin permissions.

Remove from the named collection changes only membership. Delete Collection removes the collection and leaves its members and watched history intact. Jellyfin's collection-management permission allows creation and membership changes; metadata and artwork editing require administrator access. Delete availability comes from Jellyfin's per-item permission. On Apple TV, use Edit to remove titles with permission. To add books or audiobooks, use iPhone, iPad, Mac or Vision Pro.

Open **Edit** to change the name or description, mark existing titles for removal, change the cover or remove it. Choose **Save** to send the staged changes to Jellyfin. **Cancel** discards the draft. An administrator can choose **Change Artwork** and select an image up to 20 MB on iPhone, iPad, Mac or Vision Pro. Apple TV supports editing and cover removal. The browser and collection details use the collection’s own cover when available, then try a permitted member’s cover. When a content-rating limit is active, Gus uses only artwork from permitted members. The fallback is displayed locally. Editing the name or description preserves other metadata. Mac collection controls also offer Command-Shift-N for New Collection and Command-Shift-E for Edit when those actions are available.

## Connection and errors

Collection edits require an online server connection and are never saved into an offline edit queue. Successful changes refresh discovery, metadata and memberships. If saving succeeds but refreshing fails, Gus reports that distinction. If metadata saves but artwork fails, it reports the partial result and keeps the editor available to retry artwork. If the response is unavailable or the membership differs from your change, refresh the collection, inspect the titles, and choose **Use Current Server State** before deciding whether to retry.

Collection data stays in session memory; existing artwork caching is reused. Durable offline collection metadata, manual ordering, date-added sorting, bulk management and drag-and-drop are deferred.
