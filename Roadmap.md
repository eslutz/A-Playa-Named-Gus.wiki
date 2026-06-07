# Roadmap

The detailed source-of-truth roadmap lives in `Documentation/ROADMAP.md`. This wiki page summarizes the current milestone shape.

## Milestone Summary

| Milestone | Theme | Status |
|---|---|---|
| M0 | Foundation slice | Complete |
| M1 | Brand and identity | Complete |
| M2 | Engineering quality and CI | Complete |
| M3 | Core feature completeness | Complete |
| M4 | Playback depth | Mostly complete, some manual verification remains |
| M5 | Platform polish and accessibility | Complete |
| M6 | Performance and resilience | Complete |
| M7 | App Store readiness | Not complete |
| M8 | Submission and launch | Not started |

## Current App Scope

A Playa Named Gus currently covers connect, sign-in, browse, search, item detail, playback, settings, downloads, and visionOS Gus Cinema. It uses one generated Xcode project, one multiplatform SwiftUI app target, and only `jellyfin-sdk-swift` as a runtime dependency.

## M7 App Store Readiness

M7 is the next major release-readiness milestone. Draft docs exist under `Documentation/AppStore/`, but implementation is still required for:

- Privacy manifest and App Privacy answers.
- Signing and capabilities.
- App Store Connect record.
- Screenshot and preview capture.
- Review-guidelines compliance pass.
- TestFlight beta.

## Future Features

The following are intentionally outside the 1.0 App Store path:

- watchOS companion app.
- Expanded immersive environments for Gus Cinema.

Promote future features into a milestone only after the 1.0 launch scope is stable.
