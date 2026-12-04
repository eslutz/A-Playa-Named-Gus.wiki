# Release and TestFlight

## Current release workflows

GitHub requires **PR Checks** for every PR. **Gus PR Tests** builds and tests
macOS in Xcode Cloud for code and configuration changes. Markdown-only and
Design-only PRs skip Cloud. Local test results and signed archive acceptance
remain separate. See the [pipeline policy](https://github.com/eslutz/A-Playa-Named-Gus/blob/main/Documentation/AppStore/pipeline-policy.md).

Both release workflows run manually from `main`. They make clean archives for
iOS, macOS, tvOS, and visionOS and distribute processed builds to **Gus Internal**.

| Workflow | Archive audience | Use |
| --- | --- | --- |
| Gus Internal TestFlight | TestFlight (Internal Testing Only) | Routine internal betas |
| Gus Release Candidate | App Store Connect | A candidate eligible for external TestFlight or App Store submission |

Qualify the exact release-candidate build internally before adding it to an
external group in App Store Connect. External promotion and TestFlight App
Review are manual. Archive eligibility is chosen when the build is exported.

Watch is embedded in iOS and Top Shelf in tvOS. Verify signed exports,
processing, group availability, and tester installation separately. The runs
below are historical evidence for their recorded revisions.

## Build 23 recovery

Build 23 failed before tests ran because the architecture preflight required repository files during Cloud's `test-without-building` phase. [PR #29](https://github.com/eslutz/A-Playa-Named-Gus/pull/29) scopes that check to compilation; ARM-only builds and archives remain enforced. PR #29 merged as `6fd4a86` after all 13 required checks passed, with no review findings. Build 24 completed all 12 test, archive, and internal TestFlight actions successfully. Its 18 raw log bundles contain zero Intel build actions but two multiple-matching-destination warnings in Mac and visionOS test execution, so strict warning-free acceptance remains open.

Gus uses GitHub Actions for source checks and Xcode Cloud for the macOS PR
build and test action, signed archives, and TestFlight distribution. The initial marketing version is **1.0.0**. The build number
is a separate integer; Xcode Cloud assigns build numbers for its runs.

## Prepared locally

The app repo contains the shared generated Xcode project, shared schemes, and pinned
`Package.resolved`. `project.yml` remains authoritative. Regenerate after source/resource
inventory changes with `SWIFT_DETERMINISTIC_HASHING=1 xcodegen generate` and commit the
result. GitHub PR Checks verifies generated project drift and dependency pins
for code and configuration PRs. Cloud builds the checked-in project.

`ci_scripts/ci_post_clone.sh` handles Apple's working directory and accepts only the
verified Cloud account UUID or Developer Team ID. It always writes signing Team ID
`QS3GC3CT43` into the automatic-signing `Config/Local.xcconfig`; the account UUID never
becomes a signing Team ID. The October onboarding run passed **9/9** isolated bootstrap tests, covering both
accepted identifiers, missing/wrong identifiers before any signing write, required
project/pins, repository paths, and local generation. No signing secrets belong in GitHub CI.

The October candidate included offline/download work and UI remediation.
Publish a coherent reviewed candidate, including its added source files, project and
lockfile; committing the generated project alone can leave Cloud references unresolved.
The reviewed app repairs, shared project/pins and bootstrap repair are published to `origin/main`. Initial Cloud onboarding and the manual-only validation workflow are verified. Cloud Build 2 passed all four required iOS/macOS/tvOS/visionOS BUILD actions at code commit `084a470683a78256e939bd63b416bc2fb0150bb2`, with all 16 pinned repositories resolved. Later documentation, CI configuration, and test-isolation changes retain that app-source build provenance. Signed Release archive validation, upload and TestFlight acceptance remain separate gates.

The required GitHub pipeline passed **13/13 jobs** in [run 38192282611](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38192282611) at exact commit `edd06e6636cd32b877622dbcb4ccb34524a1b3c1`: six builds, five unit lanes, lint and docs. Each lane passed 288 Swift Testing cases in 49 suites and three separate XCTest measurements; all strengthened native audio completion/replay and deletion/no-stream cases passed with the one-second 48 kHz PCM fixture and unchanged eight-second limit. Earlier short-fixture failure causes remain unproven and no production workaround was added. This accepts source CI for that preceding candidate, not signed archive or distribution acceptance. Current GUS-UI-040 source `64505d9dfd337c90f390c7c66503912eac252d3f` changes hero/About fallback symbols and hides decorative artwork from accessibility. Cloud Build 3 passed all four BUILD actions, with zero errors and seven warnings unchanged from Build 2; 16 pins are unchanged, without a fresh-fetch claim for Build 3. [GitHub run 38194318738, attempt 1](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38194318738/attempts/1) passed 12/13 jobs, with one iPad native first-completion issue. Its unchanged-source targeted retry passed in [attempt 2](https://github.com/eslutz/A-Playa-Named-Gus/actions/runs/38194318738/attempts/2), accepting **13/13 current checks**: iPad alone reran and the other 12 successes were carried forward. Each accepted unit lane passed 288 Swift Testing cases in 49 suites plus three distinct XCTest performance measurements and both actual native audio cases. iPad replay/deletion passed in 5.097/1.278 seconds. The first failure’s cause remains unresolved; subsequent acceptance does not establish a reliable fixture or platform-only fix. Current Cloud, first-attempt failure, retry summary, accepted lane counts, and native-case evidence are under `Documentation/AppStore/cloud-onboarding-evidence/run-3/` and `github-ci/run-38194318738-*` in the app repository. Build 2 remains historical source/package-resolution proof; sampled Duo runtime acceptance predates UI040. Internal-only TestFlight is authorized and its source-pipeline prerequisite is met. Cloud Build 4 failed iOS export and Mac App Store Connect preparation; tvOS/visionOS internal-only `1.0.0 (4)` uploads are valid/ready, but all distribution post-actions were skipped, `Gus Internal` has zero builds, and its selected tester remains `NOT_INVITED`. Release/account-access/install acceptance is unmet; the generic errors do not establish their cause. See the app release report at `Documentation/AppStore/internal-testflight-release.md` and final API proof at `cloud-onboarding-evidence/internal-testflight/run-4-summary.json`. Manual VoiceOver/current physical/full Mac/minimum-OS acceptance remains pending.

## API-key setup and recovery

1. In App Store Connect, an Account Holder enables API access when necessary. An Account
   Holder or Admin creates a **Team API key** with the App Manager role. Team keys are
   account-wide; if app-specific restrictions are needed, evaluate an individual key
   tied to a user with the appropriate app access instead.
2. Record the **Key ID** and **Issuer ID** and download the `.p8` once. Store it outside
   git at `~/.appstoreconnect/private_keys/AuthKey_<KEY_ID>.p8` and set its mode to 600.
   The prepared key directory has mode 700. Keep the downloaded key out of chat.
3. Fill the ignored app-repo `.env.asc.local`:

   ```dotenv
   ASC_KEY_TYPE=team
   ASC_KEY_ID=<key-id>
   ASC_ISSUER_ID=<issuer-uuid>
   ASC_PRIVATE_KEY_PATH=~/.appstoreconnect/private_keys/AuthKey_<KEY_ID>.p8
   ASC_BUNDLE_ID=dev.ericslutz.gus
   ```

   For an individual key, use `ASC_KEY_TYPE=individual` and omit the issuer. This
   format produces `sub: user` instead of `iss` in Apple's JWT.
4. From the app repo, run:

   ```sh
   swift Scripts/app-store-connect.swift preflight
   swift Scripts/app-store-connect.swift inspect
   ```

   Preflight is offline. Inspect makes GET requests to Apple's API and discovers the
   app, Cloud product/workflows/repositories, builds, internal groups, and available
   Xcode/macOS versions. Configuration environment variables override local files.
   The helper reads only `ASC_*` settings and never evaluates dotenv text as shell code.
   JWTs last ten minutes and are scoped to the requested GET path. Private keys must
   resolve outside the repository and have private file permissions. Network requests
   are restricted to Apple's HTTPS API host; redirects are rejected.

## Portal and Cloud onboarding

The API key does not authorize GitHub access or create the initial Cloud product.
Sign in to App Store Connect, create/verify the app record for `dev.ericslutz.gus`, and
complete initial Xcode Cloud onboarding in Xcode/App Store Connect. Authorize the
GitHub repository, select the shared `A Playa Named Gus` scheme, and use the committed
`A Playa Named Gus.xcodeproj`. Confirm team, supported platforms, and identifiers.
Watch is embedded in the iOS archive; Top Shelf is embedded in tvOS.

Verify the existing capability checklist, especially the tvOS App Group and macOS
sandbox. API credentials alone do not establish valid signing/provisioning. Select
compatible Xcode/macOS versions from actual portal/API results; don't invent resource
IDs or assume a locally installed SDK is available in Cloud.

## Trigger and distribute builds through the API

Yes: `POST /v1/ciBuildRuns` starts a new run after onboarding. Use the existing workflow
ID and an explicit branch/tag reference ID, rather than a GitHub SHA in an ID field.
The checked-in `Documentation/AppStore/api-templates/start-build.json` supplies the
request shape. Branch references can be listed with
`GET /v1/scmRepositories/{repositoryId}/gitReferences`. Monitor the returned run through
`GET /v1/ciBuildRuns/{runId}` and the run's build-action relationships.

The four `create-workflow-*.json` drafts target Release archives using
`APP_STORE_ELIGIBLE`, so a successful build can later be considered for external testing
or the App Store. `INTERNAL_ONLY` builds cannot be promoted to those audiences. The
workflow drafts start disabled with no automatic trigger; substitute verified product,
repository and compatible toolchain IDs and deliberately enable/configure manual
triggers before starting runs. Watch does not need a separate distribution workflow.

The API helper intentionally performs discovery only. Write request templates are
prepared separately for review; no workflow, build or tester group was created during
keyless preparation. The seven request bodies were validated against Apple's published
OpenAPI 4.5.1; portal prerequisites and server-side business rules remain unverified.

After a signed archive is uploaded and processing/compliance succeeds, use an existing
internal group or `create-internal-group.json` with `POST /v1/betaGroups`. Assign the
processed build with `add-build-to-group.json` and
`POST /v1/betaGroups/{groupId}/relationships/builds`. These drafts do not invite testers.
Testers must already be eligible App Store Connect users with app access. External
beta testing additionally requires the appropriate metadata and Beta App Review.

Keep marketing version `1.0.0` and let the numeric build advance. Verify the installed
TestFlight app on actual supported devices before claiming release acceptance.

## Sources

- [App Store Connect API access and keys](https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-api/)
- [Generating API JWTs](https://developer.apple.com/documentation/appstoreconnectapi/generating-tokens-for-api-requests)
- [Preparing a project for Xcode Cloud](https://developer.apple.com/documentation/xcode/setting-up-your-project-to-use-xcode-cloud)
- [Pinned dependencies in Cloud](https://developer.apple.com/documentation/xcode/making-dependencies-available-to-xcode-cloud)
- [Custom Cloud scripts](https://developer.apple.com/documentation/xcode/writing-custom-build-scripts)
- [Starting Cloud build runs](https://developer.apple.com/documentation/appstoreconnectapi/post-v1-cibuildruns)
- [Cloud build numbers](https://developer.apple.com/documentation/xcode/setting-the-next-build-number-for-xcode-cloud-builds/)

### Account API access verified — October 11, 2026

The team API key is installed outside the repositories in `~/.appstoreconnect/private_keys/`, with shared configuration in `~/.appstoreconnect/config.env`. Account-wide app listing succeeds for five apps; Gus inspection also succeeds. Use `swift Scripts/app-store-connect.swift apps` to list all accessible apps. The key retains its account-wide App Manager permissions. The helper currently performs read-only inspection. Gus has an App Store Connect record and a persisted Cloud product. Distribution acceptance remains separate work.

October 11 Cloud onboarding is now complete. Both interactive accounts are signed in. A temporary local package-free project bypassed Xcode 27’s public-package connection blocker; the original package graph remains intact. Authenticated API reads confirm the Gus product and Gus Multiplatform Validation workflow. The workflow permits manual branch starts only, with four BUILD actions, Xcode 27.1 RC, and its compatible macOS Golden Gate 27.2 beta 2 host; no distribution post-action was configured.

The initial blocker incorrectly requested upstream organization installation for public packages, contrary to [Apple’s dependency guidance](https://developer.apple.com/documentation/xcode/making-dependencies-available-to-xcode-cloud). The app repairs, shared snapshot/pins, and corrected bootstrap are now published to GitHub main. Cloud Build 1 then failed its post-clone identity guard because the runtime reported the verified Cloud account UUID instead of the 10-character Developer Team ID. The repaired bootstrap accepts either known identifier and always signs with `QS3GC3CT43`; Build 2 completed successfully across all four required BUILD actions. Separately, the focused playback run passed 23/23, and native-sheet EPUB chapter selection, portrait/landscape paging, and return acceptance passed 1/1 on the isolated iOS simulator. Readium’s directional navigation adapter remains bound to the reader; these results do not claim hardware-key input or new physical-phone acceptance. A sampled native Duo audio flow retained the same title and playback controls through closed → open → partially open → closed, followed by Pause/resume/Stop, with intentional Repeat One wraps. Broader Duo video/navigation/sheet transitions, exact minimum-OS execution, manual VoiceOver, full Mac window/keyboard checks, signed Release archive validation, upload and TestFlight acceptance remain open; the sampled captures do not measure audible gaps or black-frame duration. Diagnostic report: `Gus/Documentation/AppStore/xcode-cloud-dependency-onboarding.md`.
