# Discover

Discover brings Seerr movie/show discovery and requests into Gus on iPhone, iPad, Mac, Apple TV, and Vision Pro. This implementation is in validation; see the [app acceptance record](https://github.com/eslutz/A-Playa-Named-Gus/blob/main/Documentation/Reviews/2026-10-18-discover/VALIDATION.md) for current evidence. Watch keeps its existing companion interface.

## Connect or hide

Open **Discover** in the main menu (under **More** on compact iPhone layouts if needed, or in Vision Pro’s native **More** sidebar when it is a secondary destination). Choose **Connect to Seerr**, enter the full instance URL including its scheme/port/proxy path, and select **Continue**. The next screen offers the enabled **Seerr Account** or **Jellyfin Account** sign-in methods. **Back** returns to the server address and discards entered credentials; **Cancel** closes setup from either screen. Seerr local accounts use email/password. Gus does not save passwords; Apple’s Password AutoFill may offer to save them separately. The resulting Seerr session stays in this device’s Keychain. One connection belongs to the current Gus server/account. Each device signs in separately.

You need a configured stable Seerr 3.x instance from 3.3.0. Legacy Overseerr and Jellyseerr have been superseded; follow the [upstream migration guide](https://docs.seerr.dev/migration-guide). Plex/Emby-only sign-in and untested major versions are not supported by this first implementation.

Choose **Hide Menu Item** to return Home without connecting. Restore it with **Settings → Navigation**, or **Settings → Discover → Show Discover in Menu**. Hiding an existing connection preserves it. Settings → Discover also reconnects, replaces, or disconnects an account; disconnect removes the local saved session.

## Browse, request, and track

Use the native section tabs to switch between Browse, My Requests, and Manage Requests. At larger text sizes or narrow widths, these sections appear in a menu. On iPhone and iPad, labels and approval controls adapt to orientation and accessibility text size.

On keyboard devices, Return continues server validation, advances from account name to password, then signs in. Escape cancels the connection sheet. Command-F opens Discover catalog search on iPhone, iPad, and Mac when Discover is selected.

Browse trending movies/shows or search the Seerr catalog. Open a title to request a movie or select requestable seasons. Requests use your server's destination and quality defaults. Permissions, quotas, existing requests, content restrictions, special-episode settings, and server blocklists apply. **My Requests** shows your history; **Manage Requests** appears only with management permission and allows pending requests to be approved or declined.

Refresh to read current status. Approval means the server accepted a request, not that media is available to play. **Open in Library** appears only after matching provider identifiers to an accessible title on your current Gus server. Multiple copies let you choose a version. Seerr can report availability on another server that this Gus account cannot access.

## Privacy and troubleshooting

Searches, sign-in, requests and decisions go to your chosen Seerr operator. Poster artwork may load from TMDB. Gus's developer does not receive those account details. Connection metadata stays on device, and sessions are not synchronized with iCloud. Never share passwords, cookie contents, or private server URLs in issue reports.

An expired session offers **Sign In Again**; a network failure offers retry. A timeout while submitting may have reached the server: refresh the title before retrying. Check the configured proxy path and normal TLS certificate trust if connection fails; Gus does not bypass certificate checks.

Advanced destination/profile/folder controls, requests for other users, blocklist administration, issue management and push notifications are follow-ups.
