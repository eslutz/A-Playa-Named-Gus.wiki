# App Store Readiness

Gus has an App Store Connect record, a privacy manifest, and tracked signing
inputs. GitHub PR Checks and Xcode Cloud Gus PR Tests cover PR qualification.
Use Gus Internal TestFlight for internal-only betas and Gus Release Candidate
for builds eligible for external testing or App Store submission. Manual
promotion, signed archive verification, review, and install acceptance are
separate release steps. See [[Release and TestFlight|Release-and-TestFlight]].

The October onboarding evidence below records the initial Cloud and local
bootstrap results for their original revisions.

## Source Packet

Materials live in `Documentation/AppStore/`:

- `README.md` - packet index and status.
- `privacy-policy.md` - draft privacy policy text (including tvOS text).
- `privacy-labels.md` - draft App Privacy answers.
- `review-compliance-audit.md` - App Review self-audit, including downloaded media.
- `signing-capabilities.md` - signing and capability gaps.
- [Pipeline policy](https://github.com/eslutz/A-Playa-Named-Gus/blob/main/Documentation/AppStore/pipeline-policy.md) - PR checks, release signing, and distribution workflows.
- `app-store-metadata.md` - draft product metadata.
- `accessibility.md` - accessibility readiness and release validation matrix.
- `diagnostics-reliability.md` - Apple-native crash/MetricKit/performance/diagnostics plan.
- `review-support-pages.md` - required hosted support, privacy, marketing, and age-suitability pages.
- `demo-server.md` - local demo Jellyfin container over rights-cleared sample media.
- `performance-baselines.md` - recorded performance baselines and re-measurement steps.
- `screenshots-and-testflight.md` - screenshot matrix and beta checklist.

Feature briefs (acceptance artifacts) live one level up in `Documentation/`: `family-safety-brief.md`, `watchos-brief.md`, and `visionos-3d-playback-plan.md`.

## Current Positioning

A Playa Named Gus is a client for user-provided Jellyfin servers. The app itself does not collect user data for the developer, but it connects to user-controlled servers and stores local app data such as server records, tokens, preferences, and downloads. The bundled `Resources/PrivacyInfo.xcprivacy` declares no tracking and no collected data types, with required-reason API entries for Disk Space (`E174.1`) and UserDefaults (`CA92.1`). The watch target carries the same manifest.

Confirm all privacy claims against final implementation before submission.

## Open Work

- Keep `PrivacyInfo.xcprivacy` aligned with actual required-reason API and data-use behavior, then complete App Privacy answers in App Store Connect.
- Validate signed Release archives and portal-backed entitlements, bundle IDs, and per-platform capabilities (background audio, tvOS User Management, macOS sandbox, Optic ID string, the CarPlay audio entitlement).
- Finalize metadata and App Privacy answers on the existing App Store Connect app record.
- Capture screenshots and previews for required device classes.
- Sign off the review-guidelines compliance pass.
- Upload a TestFlight build and run internal/external beta checks.

## Review Considerations

Areas to audit before submission:

- Self-hosted server support and ATS behavior.
- Offline downloaded media storage and deletion.
- Background audio and background download behavior.
- Local Network permission wording and user intent.
- Family-safety gating and age-suitability presentation.
- Export compliance for HTTPS and media streaming.
- No private API usage.
- Clear support and privacy URLs.

Do not treat this page as legal advice. It is an implementation checklist for maintainers preparing the submission.


## Completed local validation

The preceding candidate passed required hosted GitHub CI: [run 38192282611](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38192282611) at `edd06e6636cd32b877622dbcb4ccb34524a1b3c1` passed **13/13 jobs**, covering six builds, five unit lanes, lint and docs. Each lane passed 288 Swift Testing cases in 49 suites and three separate XCTest measurements, including both strengthened real native audio completion/replay and deletion/no-stream cases. The one-second 48 kHz PCM fixture retains the eight-second deadline. Prior short-fixture failures remain recorded with their cause unproven; no production workaround was introduced. That app source/production configuration matched successful Cloud `084a470`. Current GUS-UI-040 source `64505d9dfd337c90f390c7c66503912eac252d3f` changes hero/About fallback symbols and hides decorative artwork from accessibility. Cloud Build 3 passed all four BUILD actions, with zero errors and seven warnings unchanged from Build 2; 16 pins are unchanged, without a fresh-fetch claim for Build 3. [GitHub run 38194318738, attempt 1](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38194318738/attempts/1) passed 12/13 jobs, with one iPad native first-completion issue. Its unchanged-source targeted retry passed in [attempt 2](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38194318738/attempts/2), accepting **13/13 current checks**: iPad alone reran and the other 12 successes were carried forward. Each accepted unit lane passed 288 Swift Testing cases in 49 suites plus three distinct XCTest performance measurements and both actual native audio cases. iPad replay/deletion passed in 5.097/1.278 seconds. The first failure’s cause remains unresolved; subsequent acceptance does not establish a reliable fixture or platform-only fix. Current Cloud, first-attempt failure, retry summary, accepted lane counts, and native-case evidence are under `Documentation/AppStore/cloud-onboarding-evidence/run-3/` and `github-ci/run-38194318738-*` in the app repository. Build 2 remains historical source/package-resolution proof; sampled Duo runtime acceptance predates UI040. Internal-only TestFlight is authorized and its source-pipeline prerequisite is met. Cloud Build 4 failed iOS export and Mac App Store Connect preparation; tvOS/visionOS internal-only `1.0.0 (4)` uploads are valid/ready, but all distribution post-actions were skipped, `Gus Internal` has zero builds, and its selected tester remains `NOT_INVITED`. Release/account-access/install acceptance is unmet; the generic errors do not establish their cause. See the app release report at `Documentation/AppStore/internal-testflight-release.md` and final API proof at `cloud-onboarding-evidence/internal-testflight/run-4-summary.json`. Manual VoiceOver/current physical/full Mac/minimum-OS acceptance remains pending.

The October 10 candidate passed platform builds/unit/UI/state checks and four unsigned Release archives, including embedded privacy/version inspection. The October 11 phone flows completed on build 11 and the phone is released. Later Home/narrow-layout repairs have simulator evidence, and the final scoped playback regression run passed 23/23; native-sheet EPUB chapter selection, portrait/landscape reading, forward/backward paging, and return acceptance passed 1/1 on the isolated iOS simulator. The sampled Duo audio continuity/control flow through closed → open → partially open → closed and Pause/resume/Stop passed with the same title and intentional Repeat One wraps; audible gaps, black-frame duration, and broader video/navigation/sheet transitions are not established by these snapshots. Cloud Build 2 additionally passed 4/4 platform BUILD actions for code commit `084a470`; later documentation, CI configuration, and test-isolation changes retain that app-source build provenance. These results do not establish signed Release archives or TestFlight acceptance. The app repository repair report and final VALIDATION.md record exact scope. Full iPad contrast remains blocked by the native SDK sampler; minimum-OS execution, manual VoiceOver, full Mac window/keyboard checks, broader Duo transitions, physical acceptance of later source changes, approved capabilities, distribution signing, upload, and TestFlight installation remain open. Local website/wiki changes are not publication.
