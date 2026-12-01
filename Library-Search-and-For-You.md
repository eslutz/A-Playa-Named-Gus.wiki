# Library Search and For You

On iPhone and in compact iPad windows, open Library Search with the magnifying-glass button beside the tab bar. In regular-width iPad windows and on Mac, select **Search** in the sidebar. On Vision Pro, select **Search** in the vertical tab bar. The **Clear Search History** button is below the list of recent searches and asks you to confirm. On Apple TV, select the **Search** tab.

On compatible devices, describe what you want in Search and submit. Try “mystery movies released after 2010” or “audiobooks narrated by [name].” Gus shows the interpreted filters and checks matches against your signed-in Jellyfin library. Results depend on your server’s metadata. For one literal lookup, choose **Search by Keyword**. As you type, select a suggestion to fill the field. Suggestions use no model requests.

Select a genre, studio or person on a detail page to open related titles. Back returns to the detail. You can reopen the same filter from **Recent Searches**. Use **Clear Results** to finish a text search and return to your history.

Open **Gus Settings → Library Intelligence** for the controls available on this device. Each choice belongs to your current Jellyfin account on this device.

- **Natural Language Search** is on by default on compatible devices and controls both Search and [[Discover]]. Turn it off to use ordinary keyword search in both fields.
- **Allow Private Cloud Compute** is available on eligible OS 27 devices in builds provisioned for Apple’s service. Gus prefers the on-device model. When a submitted search or enabling For You needs cloud processing, Gus asks for permission if you haven’t already decided. Apple can process the submitted search or a limited set of titles, descriptions, and taste signals. These requests use your daily Apple quota. Declining runs the search by keyword or leaves For You off. You can change your choice in this section.
- **Show For You** enables picks based on your Jellyfin favorites and playback history. The first time you open an eligible build with this account, choose **Enable For You** or **Not now**. On Mac, Return enables For You and Escape chooses **Not now**. You can change your choice here later. The For You heading stays on Home while picks load, when there are no matches, and when a request needs a retry. Gus loads picks automatically for the current account. Recommendations depend on your activity and library metadata. On Apple Watch, open Browse to find For You.

Gus builds an account-specific catalog on this device and needs a Jellyfin connection to verify matches. Initial indexing may take time in large libraries. Search covers movies, series, episodes, books, audiobooks, albums and songs. Removing the account or signing out deletes the local catalog and its Library Intelligence choices. Gus keeps interpreted searches out of persistent search history.

On Apple Watch, **Browse → Search Library** offers keyword search and suggestions, including on watchOS 26. Natural-language search on a compatible watchOS 27 device uses recent items and bounded Jellyfin lookups and requires a PCC-provisioned build, a network connection, and cloud permission. Apple TV uses keyword search with predictive suggestions. For external movie, TV and person discovery, see [[Discover]].

## Show iPhone recommendations on Apple TV

1. Turn on **For You** on an eligible iPhone. Once picks appear on Home, tap **Set Up Apple TV Sync** on the shelf. You can also turn on **Sync For You to Apple TV** under **Gus Settings → Library Intelligence**.
2. Choose **Enable Sync** in the consent sheet. Both devices need the same iCloud account and the same Jellyfin server and user. On a shared Apple TV, select the matching Apple TV profile first.
3. Open Home on Apple TV. **Show Synced For You** is on by default under **Gus Settings → Library Intelligence**. Use it to hide the synced shelf on that Apple TV. Gus looks up the titles in Jellyfin and applies the Apple TV profile’s content restrictions.

The TV shows the latest available picks and refreshes them when you open or refresh Home. Missing and expired picks disappear. If you turn off sharing or For You on iPhone, Gus removes the shared picks when iCloud is reachable. Picks also expire if they cannot be refreshed.

Sync uses your private iCloud storage for the ranked Jellyfin item IDs and their freshness. Gus excludes prompts, recommendation reasons, credentials, and playback history from this sync. Reading the shelf uses no Private Cloud Compute quota.
