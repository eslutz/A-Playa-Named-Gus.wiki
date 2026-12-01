# Discover

Discover connects Gus to an optional Seerr movie and TV catalog on iPhone, iPad, Mac, Apple TV, and Vision Pro. The expanded integration is a development candidate under validation; availability depends on the installed build. Apple Watch keeps its existing companion interface and has no Discover destination.

## Connect or hide

Open **Discover** in the main menu (under **More** on compact iPhone layouts if needed). Choose **Connect to Seerr**, enter the full instance URL including its scheme/port/proxy path, and select **Continue**. The next screen offers the enabled **Seerr Account** or **Jellyfin Account** sign-in methods. **Back** returns to the server address and clears the transient password. Seerr local accounts use email/password. Gus does not save passwords; Apple's Password AutoFill may offer to save them separately. The resulting Seerr session stays in this device's Keychain. One connection belongs to the current Gus server/account. Each device signs in separately.

You need an existing, configured stable Seerr 3.x instance from 3.0.0. Seerr local sign-in uses email/password; Jellyfin sign-in uses the account configured for that Seerr instance. Only the sign-in methods enabled by its operator appear. This does not create a Seerr account. Legacy Overseerr and Jellyseerr instances must migrate to Seerr. Plex/Emby-only sign-in and other major versions are outside this integration's scope.

Before setup, **Hide Menu Item** appears below **Connect to Seerr**. Choose it to hide Discover and return Home. After setup, use **Settings → Seerr → Show Discover** or **Settings → Navigation** to hide or restore it, including when Seerr is offline or asks you to sign in again. Hiding Discover keeps your connection. **Disconnect This Device** in Discover Settings removes the saved connection for the current Gus account.

## Browse the catalog

Open **My Requests** from the three-dot menu in Discover to see your request history. The menu also includes **Discover Settings** and, for managers, **Manage Requests**. On Apple TV, **My Requests** is a button at the top of Discover.

When Trending is enabled, the featured carousel chooses up to eight permitted movies and series from that shelf each day. Use the previous and next arrows to change cards. The dots show your position, and the active dot fills during the seven seconds before the next card. On Vision Pro the controls sit along the bottom of the artwork. With Look to Scroll enabled, glance near a shelf’s side edges to browse titles or near the page’s upper and lower edges to move between shelves. Pause freezes the countdown, and Play resumes it. Open the displayed title by selecting anywhere on its card. Reduce Motion and VoiceOver keep rotation manual.

Seerr controls which shelves appear and their order. Browse Popular Movies and Popular TV Series, or choose a movie genre, studio, TV genre, or network to see its titles. Search Discover for movies, shows, and people. Search here uses the connected Seerr catalog.

Movie and series pages offer separate Recommendations and Similar Movies or Similar Series lists when Seerr has results. Open a genre, studio, network, or named movie collection to explore it. Meaningful Seerr statuses such as pending or available appear when supplied. Titles without a known status have no availability label. Open a person to browse their credits or a series to inspect seasons and episodes.

Catalog metadata and artwork describe the title; they do not establish that your Jellyfin account can play it. For an available title, **Find in Gus** checks provider identifiers against the current Jellyfin account. **Open in Gus**, or a choice of matching copies, appears only when accessible library media matches. Seerr can report availability on another server that this Gus account cannot access.

## Request a movie or seasons

Open a title and review its request sheet before submitting. Movie requests cover the title; show requests cover the eligible seasons you select. Already available or already requested seasons cannot be selected again. Request permissions, remaining quota, content restrictions, special-episode settings, server blocklists, and server configuration affect eligibility. Gus refreshes eligibility before submission because another request or a quota change may have occurred while the page was open.

Requests use the Seerr server's destination and quality defaults unless your account has advanced-request permission and you choose an exposed service, quality profile, root folder, or language profile. Standard and 4K requests follow separate server capabilities and permissions. Submission sends a request to that server; it does not download a file into Gus. Approval and media availability are separate states, and an approved request may still be awaiting acquisition or library import.

If a submission times out, its outcome may be unknown even though the server received it. Refresh the title and **My Requests** to reconcile the result before making another request. Gus does not treat a missing response as proof of failure or automatically replay an uncertain submission.

## Track and review requests

**My Requests** shows the signed-in Seerr account's history, with status filters and additional pages. Open a request to review its title, seasons, format, requester, and the status and timestamps returned by the server. Refresh to read current status. **Cancel My Request** is offered only for your own pending request; the confirmation identifies its title. Gus rechecks the current account and request, then reads the result back from Seerr before confirming removal.

**Manage Requests** appears only for accounts with management permission. Managers can inspect pending requests before approving or declining them. These decisions change Seerr's request state; they do not prove that the resulting media is ready to play. Account permissions and current server state are checked again when acting.

## Privacy and troubleshooting

Sign-in, catalog and person lookups, searches, requests, cancellations, manager decisions, issue reports/comments, and preference updates go to your chosen Seerr operator. Seerr supplies third-party catalog metadata; posters, backdrops, and person artwork may load directly from TMDB. Those image services receive the network information needed to serve the image. Gus's developer does not receive your Seerr account details or activity from the app.

Connection metadata stays on the device, scoped to the current Gus Jellyfin server and user. Session cookies stay in this device's Apple Keychain and are not synchronized through iCloud or shared with browser sessions. Gus does not save passwords. Apple Password AutoFill may separately offer to save a password at your choice. Switching Gus accounts isolates their Seerr connections; **Disconnect This Device** removes the saved connection for the current account. Never share passwords, cookie contents, or private server URLs in issue reports.

An expired session offers **Sign In Again**; a network failure offers retry. A timeout while submitting may have reached the server: refresh the title before retrying. Check the configured proxy path and normal TLS certificate trust if connection fails; Gus does not bypass certificate checks.

## Preferences, issues, and the blocklist

**Discover Settings → Catalog and Notifications** opens native Seerr account preferences. Choose a discovery region, streaming region, or original language and save the catalog preferences. If email notifications are enabled on Seerr, the app offers event choices for request approval, media availability, request decline, issue comments, and issue resolution. Gus updates those choices without configuring delivery agents or their credentials. These settings belong to your Seerr account, not Gus's system-notification settings, and do not establish push-notification delivery.

With the relevant permissions, **Issues** shows your issue history and status filters. Open an issue to read comments, add a comment, or resolve/reopen it when allowed. A title known to Seerr can offer **Report an Issue** with a problem type and description. If an issue submission has an uncertain outcome, check the issue history before submitting it again.

**Blocklist** is permission-gated. Authorized users can review blocked titles, choose **More actions → Add to blocklist** on its detail page, or remove it after confirmation. Read the removal confirmation carefully: Seerr also removes the title's catalog record and associated request/issue history. This does not delete media files from the media server.

Requests for other users and full server setup or administration remain outside this integration. The refresh button in the toolbar reloads the current preferences, issues or blocklist view. **Open Seerr** has an external-link arrow and opens the server's web interface. All of these additions remain under candidate validation; a design proposal does not establish release acceptance.

The iOS connection and sign-in flows use a balanced, keyboard-aware layout with prominent actions. Submission confirmation distinguishes pending approval from availability and links to My Requests. Empty history and confirmed removal have compact states with a clear return path.
