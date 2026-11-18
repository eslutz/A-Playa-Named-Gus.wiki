# Missing artwork and unavailable saved items

Jellyfin may assign a new item ID after moving, removing, or rebuilding a library item. Older saved references can then stop resolving even when the movie is still in the library.

Gus refreshes saved Next Up references when the account opens, the app returns to the foreground, or you refresh Home. It reconnects automatically only when a supported external identity uniquely matches a compatible current item. A title match alone does not reconnect an item.

If an entry shows **Unavailable on this server**, use **Retry**, **Choose Replacement**, or **Remove**. Choose Replacement lets you search your accessible library and select the correct movie, episode, or edition. Older entries without external IDs require this selection.

Downloaded files remain available under their original local identity. Choosing a replacement updates the remote reference without moving or deleting downloaded bytes, and does not make the replacement's Play action use a different item's downloaded file. Downloads management exposes Choose Replacement for an unavailable remote reference.

Saved playback or reading progress needs a separate **Transfer Progress** confirmation before upload to a replacement item. **Keep Progress Local** retains the original local position. File-specific book reading locations are never copied to a replacement file.

Image loading tries alternative available artwork before using a placeholder. Being offline does not delete a saved reference or prove an item has been removed. If a saved queue cannot be read, Gus preserves its file and reports the error.

These controls are part of the October 12 stale-reference repair; older installed builds may not expose them. See the app repository's [validation report](https://github.com/eslutz/A-Playa-Named-Gus/blob/main/Documentation/Reviews/2026-10-12-stale-media-references/VALIDATION.md) for delivery and acceptance status.
