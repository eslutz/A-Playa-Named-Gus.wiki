# Library Search and For You

On compatible devices, describe what you want in Search and submit. Try “mystery movies released after 2010” or “audiobooks narrated by [name].” Gus shows the interpreted filters and checks matches against your signed-in Jellyfin library. Results depend on your server’s metadata. For one literal lookup, choose **Search by Keyword**. As you type, select a suggestion to fill the field. Suggestions use no model requests.

For a Library search such as “something scary with robots,” Gus looks for both a scary tone and robots in the story. Genres, tags and descriptions can support a match even if the title uses different words, such as “android.” If Gus finds no strong match, you can broaden the search to a single concept or search by keyword. Ask for a particular episode to find it directly.

Open **Gus Settings → Library Intelligence** for the controls available on this device. Each choice belongs to your current Jellyfin account on this device.

- **Natural Language Search** is on by default on compatible devices and controls both Search and [[Discover]]. Turn it off to use ordinary keyword search in both fields.
- **Allow Private Cloud Compute** is available on eligible OS 27 devices in builds provisioned for Apple’s service. Gus prefers the on-device model. When a submitted search or enabling For You needs cloud processing, Gus asks for permission if you haven’t already decided. Apple can process the submitted search or a limited set of titles, descriptions, and taste signals. These requests use your daily Apple quota. Declining runs the search by keyword or leaves For You off. You can change your choice in this section.
- **Show For You** enables picks based on your Jellyfin favorites and playback history. The first time you open an eligible build with this account, choose **Enable For You** or **Not Now**. You can change your choice here later. Picks appear on Home once the account has enough activity and matching library metadata. For a TV recommendation, the card opens the series. Episode activity helps Gus choose series. Next Up opens the episode to play. On Apple Watch, open Browse to find For You.

Gus builds an account-specific catalog on this device and needs a Jellyfin connection to verify matches. Initial indexing may take time in large libraries. Search covers movies, series, episodes, books, audiobooks, albums and songs. Removing the account or signing out deletes the local catalog and its Library Intelligence choices. Gus keeps interpreted searches out of persistent search history.

On Apple Watch, **Browse → Search Library** offers keyword search and suggestions, including on watchOS 26. Natural-language search on a compatible watchOS 27 device uses recent items and bounded Jellyfin lookups and requires a PCC-provisioned build, a network connection, and cloud permission. Apple TV uses keyword search with predictive suggestions. For external movie, TV and person discovery, see [[Discover]].

## Show iPhone recommendations on Apple TV

1. Turn on **For You** on an eligible iPhone. Once picks appear on Home, tap **Set Up Apple TV Sync** on the shelf. You can also turn on **Sync For You to Apple TV** under **Gus Settings → iCloud Sync**.
2. Choose **Enable Sync** in the consent sheet. Both devices need the same iCloud account and the same Jellyfin server and user. On a shared Apple TV, select the matching Apple TV profile first.
3. Open Home on Apple TV. **Show Synced For You** is on by default under **Gus Settings → iCloud Sync**. Use it to hide the synced shelf on that Apple TV. Gus looks up the titles in Jellyfin and applies the Apple TV profile’s content restrictions.

The TV shows the latest available picks and refreshes them when you open or refresh Home. Missing and expired picks disappear. If you turn off sharing or For You on iPhone, Gus removes the shared picks when iCloud is reachable. Picks also expire if they cannot be refreshed.

Sync uses your private iCloud storage for the ranked Jellyfin item IDs and their freshness. Gus excludes prompts, recommendation reasons, credentials, and playback history from this sync. Reading the shelf uses no Private Cloud Compute quota.
