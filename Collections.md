# Jellyfin Collections

This guide describes the collection implementation candidate. It has not been released; authenticated runtime and device acceptance are tracked separately from builds and unit tests.

## Discover collections

Open Movies to see a Collections poster shelf. Each movie library shows collections containing an accessible movie from that library. See All opens all accessible collections on the current Jellyfin server. A movie can belong to several collections; its detail screen links to each one. Search results label collections and open their collection details.

Collections from different servers remain distinct, even when their names match. Jellyfin owns artwork, metadata and membership. Gus does not create a competing collection database.

## Browse a collection

The detail screen shows artwork, available metadata and accessible titles. Movies, Series and Other Titles have separate sections so mixed-media collections retain their contents. Default Order follows Jellyfin's returned order; Title sorts ascending; Release Date sorts oldest first, with unknown dates last. Restricted titles and their counts are not displayed.

Open an individual title to play it. A collection does not create a playback queue, save a playlist cursor or automatically start the next movie.

## Manage collections

On iPhone, iPad, Mac and Vision Pro, New Collection is available in See All when permitted. A movie's context menu or detail action opens Add to Collection. Collection details offer Add Movies, Edit and Delete according to permissions. The movie picker supports multiple selections. Existing non-movie members remain browseable and removable.

Remove from the named collection changes only membership. Delete Collection removes the collection and leaves its members and watched history intact. Jellyfin's collection-management permission allows creation and membership changes; metadata and artwork editing require administrator access. Delete availability comes from Jellyfin's per-item permission. Apple TV offers browsing and individual playback without collection management.

Edit changes the name and description while preserving other metadata. Change Artwork imports an image file smaller than 20 MB and uploads a normalized JPEG as the primary poster. Mac collection controls also offer Command-Shift-N for New Collection and Command-Shift-E for Edit when those actions are available.

## Connection and errors

Collection edits require an online server connection and are never saved into an offline edit queue. Successful changes refresh discovery, metadata and memberships. If saving succeeds but refreshing fails, Gus reports that distinction. If metadata saves but artwork fails, it reports the partial result and keeps the editor available to retry artwork. If a response is unavailable, check Jellyfin and refresh before retrying because the change may already have succeeded.

Collection data stays in session memory; existing artwork caching is reused. Durable offline collection metadata, manual ordering, date-added sorting, bulk management and drag-and-drop are deferred.
