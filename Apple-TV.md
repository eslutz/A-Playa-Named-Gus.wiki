# Apple TV

Gus uses the Apple TV sidebar, system keyboard, remote focus and native video player. Each section retains its browsing position. Press Back/Menu to close the current task or return to the previous screen; returning from a detail restores the originating card when it is still available.

Toolbar actions use familiar symbols for Filter, view mode, Add, More, slideshow and Close, with accessible names and state values. Native navigation remains system-owned; editor actions such as Save and Cancel keep descriptive text.

## Connect and browse

Enter your Jellyfin server address and choose Connect. Find a local server searches only after you select it. Sign In accepts the Jellyfin account for that server; More sign-in options includes public profiles and Quick Connect when the server enables them. Loading operations expose cancellation and recoverable errors retain the current form.

Movie details use a full-width cinematic backdrop, with synopsis/metadata on the left and Play plus compact Next Up, Favorite and More actions on the right. Series and season details retain their left-aligned cinematic layout. Play or Resume starts the appropriate media. More contains watched/unwatched, starting from the beginning, adding a movie to a playlist and collection membership where supported. Available actions depend on the server, media type and permissions.

Account is in the native sidebar header on tvOS 27. On tvOS 26, open Settings for profile and saved-account actions.

## Appearance and themes

In Settings → Appearance, choose System, Light or Dark independently of Theme. Gus Default uses Gus colors; Apple Default uses the system accent. Custom enables Accent Color, with named presets and an optional six-digit hex value such as `4F7C82` or `#4F7C82`. Preview changes, then Save to apply them or Cancel to retain the previous color. Theme preferences are saved on this Apple TV and do not change another device's settings.

## Playback and photos

Video uses native Apple TV playback controls, including available audio and subtitle tracks. Audio uses native AVKit playback controls for transport, seeking and output routing, with Queue and Stop in its action menu. Close returns to browsing while prepared audio continues; use the persistent Now Playing control to reopen it or Stop to end playback. Queue opens a full-viewport selection task.

Photos keep the title and image count outside the image. Slideshow uses the current album's photos and respects Reduce Motion.

## Discover and service limits

Connect Seerr in Settings → Seerr or from the Discover prompt. Setup and sign-in use the full TV viewport. Search Seerr opens a dedicated search page; catalog browsing does not keep search exposed. Setup and confirmation identify Seerr rather than the Gus onboarding screen. Eligible title details expose Request or Request Seasons beside title information; the request review shows available options before submission. Availability and request permissions come from Seerr, and playback requires a matching title accessible to the Jellyfin account. See [[Discover]].

In **Live TV**, press Up on the first channel to reach the last, or Down on the last to return to the first. In the Guide, Gus looks for an airing at the same time. Press Back from a channel to return to the section selector, or from an airing in the Guide to reach the date control.

Apple TV streams media and does not offer offline downloads or an EPUB reader. Live TV requires a server configured with a tuner and guide. Subtitle and alternate-audio controls require media containing those tracks. Output routing, Top Shelf and television accessibility need verification on the actual device and connected equipment.

## Client diagnostics (in development)

Settings → Developer → Client Logs shows the latest 200 privacy-safe app events across launches and prepares a JSON export. Apple TV does not provide MetricKit performance reports. The export excludes names, media titles, server addresses and credentials; nothing is uploaded automatically.

For a development-installed Apple TV app, use a paired Mac's Xcode Devices and Simulators to download the app container. The prepared file is `Library/Application Support/A Playa Named Gus/Gus-client-logs.json`. TestFlight container extraction may not be available; on-device inspection remains available. tvOS may purge local storage. Prepare the export promptly after reproducing a problem. Native sharing is available on the other primary platforms. Physical-device export acceptance is still pending.
