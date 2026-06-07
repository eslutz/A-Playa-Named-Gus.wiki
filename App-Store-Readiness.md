# App Store Readiness

A Playa Named Gus has draft App Store readiness documents, but the App Store milestone is not complete.

## Source Packet

Draft materials live in `Documentation/AppStore/`:

- `privacy-policy.md` - draft privacy policy text.
- `privacy-labels.md` - draft App Privacy answers.
- `review-compliance-audit.md` - App Review self-audit.
- `signing-capabilities.md` - signing and capability gaps.
- `app-store-metadata.md` - draft product metadata.
- `screenshots-and-testflight.md` - screenshot matrix and beta checklist.

## Current Positioning

A Playa Named Gus is a client for user-provided Jellyfin servers. A Playa Named Gus itself should not collect user data for the developer, but it connects to user-controlled servers and stores local app data such as server records, tokens, preferences, and downloads.

Confirm all privacy claims against final implementation before submission.

## Open Work

- Add and validate `PrivacyInfo.xcprivacy`.
- Complete App Privacy answers in App Store Connect.
- Configure signing, entitlements, bundle IDs, and capabilities for all platforms.
- Create the App Store Connect app record.
- Capture screenshots and previews for required device classes.
- Complete review-guidelines compliance documentation.
- Upload a TestFlight build and run internal/external beta checks.

## Review Considerations

Areas to audit before submission:

- Self-hosted server support and ATS behavior.
- Offline downloaded media storage and deletion.
- Background audio and background download behavior.
- Local Network permission wording and user intent.
- Export compliance for HTTPS and media streaming.
- No private API usage.
- Clear support and privacy URLs.

Do not treat this page as legal advice. It is an implementation checklist for maintainers preparing the submission.
