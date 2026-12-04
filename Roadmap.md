# Roadmap

Track implementation work in [GitHub issues](https://github.com/eslutz/A-Playa-Named-Gus/issues). This page summarizes the current milestones.

## Milestone Summary

| Milestone | Theme | Status |
|---|---|---|
| M0 | Foundation slice | Complete |
| M1 | Brand and identity | Complete |
| M1.5 | Winter Chill theme alignment | Code complete; visual/screenshot recapture pending |
| M2 | Engineering quality and CI | Accepted on current source after unchanged iPad retry; first failure cause unresolved |
| M3 | Core feature completeness | Complete |
| M4 | Playback depth | Complete; some manual/device verification remains |
| M5 | Platform polish and accessibility | Implementation and local review complete; device/assistive and full iPad contrast acceptance pending |
| M6 | Performance and resilience | Implementation and scoped local measurements complete; device/thermal/battery acceptance pending |
| M7 | Media server provider architecture | Complete |
| M8 | App Store readiness | In progress |
| M9 | Submission and launch | Not started |

## Current App Scope

A Playa Named Gus covers connect, sign-in, browse, search, item detail, video playback, music/audiobook playback, photos, Live TV, books (EPUB on iOS/iPadOS), settings, downloads, and the visionOS Gus Cinema. It also ships a watchOS companion, system integration (deep links, Handoff, Spotlight, Siri/App Intents, content-aware Top Shelf), family-safety gating, and diagnostics. It uses one generated Xcode project, one multiplatform SwiftUI app target plus a watchOS target, and only `jellyfin-sdk-swift` (plus Readium on iOS/iPadOS for EPUB) as runtime dependencies. M7 isolated all Jellyfin-specific assumptions behind a media-server provider boundary. CarPlay templates are implemented but inert and unwired pending Apple entitlement approval; they are not a shipping capability.

## M8 App Store Readiness

M8 is the active release-readiness milestone. The readiness packet under `Documentation/AppStore/` is drafted, the privacy manifest (`Resources/PrivacyInfo.xcprivacy`) is bundled, the paid Developer Team ID is committed, and GitHub PR Checks and Xcode Cloud Gus PR Tests cover PR qualification. Gus has its App Store Connect record; account-wide API authentication and initial Cloud onboarding are verified. The app repairs and bootstrap repair are published to `origin/main`. Cloud Build 1 failed its account/signing identifier guard; repaired Build 2 passed all four iOS/macOS/tvOS/visionOS BUILD actions at code commit `084a470`, resolving all 16 pinned repositories. All 9/9 bootstrap checks pass. Remaining release work:

- App Store Connect privacy answers.
- Signed Release archive and per-platform capability validation.
- Metadata and App Privacy answers on the existing App Store Connect app record.
- Screenshot and preview capture.
- Review-guidelines compliance sign-off.
- Internal beta through Gus Internal TestFlight. Qualify external beta candidates through Gus Release Candidate.

## M9 Submission & Launch

- Release regression matrix across every core flow on every platform.
- Create an App Store–eligible archive with Gus Release Candidate and submit it for review in App Store Connect.
- Review response and resubmission.
- Post-launch crash/feedback monitoring and a 1.0.x backlog.

## Future Features

These features are outside the 1.0 launch path. Several originally-future items have since shipped (customizable navigation, content deep links and system integration, and substantial music/photos/Live TV/books/CarPlay/SharePlay/family-safety/watchOS work). Still genuinely future:

- Expanded immersive environments for Gus Cinema.
- An Apple Intelligence library assistant and generated artwork.
- User-initiated diagnostic export.
- Advanced accessibility enhancements.
- Additional media-server backends (e.g. Emby), enabled by the M7 provider boundary.

Promote future features into a milestone only after the 1.0 launch scope is stable.

## October 2026 offline experience (#15, #16)

Download feedback and the Downloads library are implemented locally with automated and platform-build verification tracked in the app repository. Physical iPhone background completion and airplane-mode playback remain acceptance gates; these issues stay open until those checks pass.

## Current October 11 validation

The preceding candidate passed **13/13 required GitHub jobs** in [run 38192282611](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38192282611) at `edd06e6636cd32b877622dbcb4ccb34524a1b3c1`: six builds, five unit lanes, lint and docs. Each lane passed 288 Swift Testing cases in 49 suites and three separate XCTest measurements, including strengthened native audio completion/replay and local deletion/no-stream checks. Their one-second 48 kHz PCM fixture retains the eight-second limit; the earlier 400 ms/8 kHz failure's cause remains unresolved, with no production workaround. That tested app source matched successful Cloud `084a470`. Current GUS-UI-040 source `64505d9dfd337c90f390c7c66503912eac252d3f` changes hero/About fallback symbols and hides decorative artwork from accessibility. Cloud Build 3 passed all four BUILD actions, with zero errors and seven warnings unchanged from Build 2; 16 pins are unchanged, without a fresh-fetch claim for Build 3. [GitHub run 38194318738, attempt 1](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38194318738/attempts/1) passed 12/13 jobs, with one iPad native first-completion issue. Its unchanged-source targeted retry passed in [attempt 2](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38194318738/attempts/2), accepting **13/13 current checks**: iPad alone reran and the other 12 successes were carried forward. Each accepted unit lane passed 288 Swift Testing cases in 49 suites plus three distinct XCTest performance measurements and both actual native audio cases. iPad replay/deletion passed in 5.097/1.278 seconds. The first failure’s cause remains unresolved; subsequent acceptance does not establish a reliable fixture or platform-only fix. Current Cloud, first-attempt failure, retry summary, accepted lane counts, and native-case evidence are under `Documentation/AppStore/cloud-onboarding-evidence/run-3/` and `github-ci/run-38194318738-*` in the app repository. Build 2 remains historical source/package-resolution proof; sampled Duo runtime acceptance predates UI040. Internal-only TestFlight is authorized and its source-pipeline prerequisite is met. Cloud Build 4 failed iOS export and Mac App Store Connect preparation; tvOS/visionOS internal-only `1.0.0 (4)` uploads are valid/ready, but all distribution post-actions were skipped, `Gus Internal` has zero builds, and its selected tester remains `NOT_INVITED`. Release/account-access/install acceptance is unmet; the generic errors do not establish their cause. See the app release report at `Documentation/AppStore/internal-testflight-release.md` and final API proof at `cloud-onboarding-evidence/internal-testflight/run-4-summary.json`. Manual VoiceOver/current physical/full Mac/minimum-OS acceptance remains pending.

Physical phone flows are finished on build 11 and the phone is released. Home search and full narrow-screen portrait/landscape repairs are verified on simulators; later source fixes are not installed on the phone. The final focused playback run passed 23/23. Nested EPUB chapter navigation uses a native sheet and retains Readium’s directional navigation adapter; chapter selection, portrait/landscape reading, forward/backward paging, and return acceptance passed 1/1 on the isolated iOS simulator. Xcode 27.1 RC and SDK-backed Duo adaptation are installed; closed, flat-open, and partially folded simulator checks passed individually. The sampled native audio continuity/control flow through closed → open → partially open → closed and Pause/resume/Stop also passed, with the same title and intentional Repeat One wraps. Cloud Build 2 passed 4/4 platform BUILD actions for published code commit `084a470`; later documentation, CI configuration, and test-isolation changes retain that app-source build provenance. Broader Duo video/navigation/sheet transitions, exact minimum-OS execution, manual VoiceOver, signed Release archive validation, upload and TestFlight acceptance remain open. See the app's current repair report for evidence and scope; the sampled Duo check does not measure audible gaps or black-frame duration.
