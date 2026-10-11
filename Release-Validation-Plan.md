# Release Validation Plan

Status: **available local work complete — audit, remediation and validation completed; local commits prepared**. Planning baseline checked on October 10,
2026. The app-repo entry point is
`Documentation/Reviews/2026-10-10-release-validation/PLAN.md`.

The objective is to validate the complete Gus candidate, resolve verified defects,
strengthen automated regression coverage, and commit every existing and new repository
change once the available validation passes. Scope includes offline/download work,
UI remediation, API/Cloud preparation, all app-owned source, and the companion wiki and
website. Marketing version stays **1.0.0**; numeric build numbers remain separate.

Automated capture and checks can support design judgment; they cannot prove every
human interaction, accessibility claim, or App Review requirement. Keep a separate
release-acceptance ledger for physical devices, assistive technology, minimum OS,
portal signing, and the distributed TestFlight build.

## Starting evidence and constraints

- Local tools are Xcode 27.0 (`27A266a`), Swift 6.4, and iOS SDK 27.0. iOS 27.0 and
  26.5 runtimes are installed, along with tvOS/watchOS/visionOS 26.5. Installed iOS/tvOS
  17.5, watchOS 10.5 and visionOS 1.2 are below Gus's deployment targets. The supported
  minimum runtimes are not available locally.
- Deployment targets remain iOS/iPadOS 18, tvOS 18, macOS 15, watchOS 11 and visionOS 2.
  Adopting the iOS 27 SDK does not mean dropping older OS support. Check compatibility
  and availability before adopting newer APIs.
- `project.yml` says Xcode 26.5, GitHub CI expects `/Applications/Xcode_26.5.app` and
  macos-26, and `Config/Shared.xcconfig` uses Swift 5 mode with minimal concurrency
  checking. These need an evidence-based reconciliation, not a blind version replacement.
- Review all 145 current app-owned Swift files. The shipped architecture already uses
  Observation, environment injection, async/await and native SwiftUI/AVKit. Do not
  replace those with a new architecture because of a style preference.
- Prior reports record 274 tests in 46 suites on four platforms, six platform builds,
  selected screenshot/runtime evidence, and an unsigned iOS archive including Watch.
  Treat those reports as regression context. The final candidate needs fresh results.
- Existing in-repo UI tests only exercise Connect launch, largest text and
  pseudolocalization. External remediation harnesses provide additional starting points
  but need review before becoming durable automation.
- Previous runtime gaps include a 40 mm Watch album-navigation stall before the audio
  player, disconnected physical phone, locked Mac, assistive input, spatial input,
  minimum OS and incomplete loading/error/interruption coverage. Recheck access during
  execution; do not assume those environmental states are still current.
- Initial inventory has 853 dirty/untracked app entries, including roughly 628 MB of
  review evidence; the largest inspected evidence file is approximately 12 MB.
  `sample_media` is an untracked machine-specific symlink and is not currently ignored.
  Wiki and website also have existing changes. The API key remains unavailable.

## 1. Preserve the candidate and define reproducible evidence

1. Record branch, HEAD, staged/unstaged diffs, untracked inventory, file hashes and tool
   versions for app, wiki and website. Preserve recovery copies of source/docs and a
   manifest of evidence. Do not copy secrets into review artifacts.
2. Work from the current checkout, carrying its complete candidate into a validation
   branch if needed. Do not start from a clean default-branch worktree that omits the
   existing offline/download and UI changes. Avoid reset, clean, broad stash, or deleting
   downloads to simplify testing.
3. Assign every dirty path a disposition: versioned change, private configuration,
   ignored generated artifact, or preserved external data. The default is to include all
   safe existing source, tests, configuration, docs, original reports, both addenda and
   the complete evidence/screenshot directories in the final app commit. Review the
   approximately 628 MB cost before adding more redundant binary artifacts.
4. Never stage `.env.local`, `.env.asc.local`, `.p8`, signing material, device credentials,
   build caches or the `sample_media` symlink. Add the intended local-only ignore entries
   during remediation without deleting the symlink or its target. Sanitize evidence if
   it contains secrets; retain protected originals outside the committed set. If any
   artifact exceeds GitHub's regular-file limit, resolve its storage before committing
   rather than dropping it silently. There is no such oversized file in the inspected
   review sample. [GitHub large-file guidance](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
5. Use the rights-cleared local Jellyfin demo server and isolated users/data. Prepare
   fixtures for movie/episode/audio/audiobook/photo/PDF/EPUB/live-TV metadata; long and
   missing metadata/artwork; content restrictions; empty/large libraries; and offline
   downloads. A prerecorded fixture is not proof of live tuner, streaming or DRM behavior.
6. Capture baselines for appearance, text size, contrast/motion/transparency settings,
   orientation, simulator boot state and Mac windows before changing them. Restore them
   after each run. Stop only audit-owned players, simulators, proxy and demo services.
7. Save future runs under `Documentation/Reviews/<execution-date>-release-validation/`.
   Store commands, exits, target/runtime/configuration, source hashes, fixture version,
   test counts/skips, warnings, accepted screenshots and evidence links. Large new raw
   `.xcresult`, Instruments traces and build output may remain ignored with exported
   summaries and hashes; existing review evidence stays preserved.

Gate: a candidate manifest accounts for all three working trees and contains no secret
values. Fixtures and capture tooling are ready before the audit begins.

## 2. Audit iOS 27 and Swift practice across the project

Perform the initial checks with existing settings or temporary overrides in an isolated
copy. Queue persistent changes for step 7, after the report.

- Create a source/target ledger covering App, Models, Providers, Services, Stores,
  Features, SharedUI, Platform, Watch, TopShelf, CarPlay and Immersive, plus test/release
  tooling. Every app-owned file must be reviewed or have a reasoned not-applicable entry.
  Prioritize asynchronous ownership, credentials, playback and downloads, then cover
  untouched modules as well as the dirty diff.
- Confirm the Xcode 27 release notes and installed SDK interfaces; inventory deprecated
  calls and new availability boundaries. Evaluate APIs against actual supported OS and
  platform targets. Check guards, fallback behavior and entitlements; a grep match alone
  is not a finding. Retest Readium/Jellyfin platform constraints against pinned versions
  before changing feature availability.
- Review `@State` ownership of `@Observable` models, environment injection, binding
  propagation, view identity and restoration. Trace root session changes, per-section
  paths/search, adaptive layouts, sheets and persistent player hosts. Preserve state
  deliberately across rotation/window changes; use model-driven presentation where it
  expresses ownership correctly. [Apple Observation guidance](https://developer.apple.com/documentation/swiftui/migrating-from-the-observable-object-protocol-to-the-observable-macro)
- Review actor isolation, mutable shared state, `Sendable`, reentrancy, request generation,
  cancellation and observer/socket/delegate lifetimes. Verify obsolete work cannot publish
  into another search, account, selected item or presentation. Check SwiftUI `.task`
  lifetimes and cooperative cancellation rather than assuming dismissal cancels all
  unstructured tasks. [Apple task guidance](https://developer.apple.com/documentation/swiftui/view/task(id:priority:_:))
- Run a complete-concurrency diagnostic lane in Swift 5 mode for app-owned targets, then
  a target-scoped Swift 6 experiment. Separate first-party diagnostics from dependencies.
  Use an incremental migration: small extension/shared boundaries first, then app,
  Watch and test targets. Do not change language mode for every package through a global
  build override, and do not resolve errors by sprinkling `@unchecked Sendable`,
  `nonisolated(unsafe)`, `@preconcurrency` or unsafe pointer wrappers. Document any justified
  boundary, invariants and test; an unresolved dependency requires a concrete issue and
  explicit target status. [Official Swift migration guide](https://www.swift.org/migration/documentation/swift-6-concurrency-migration-guide/)
- Use the current compiler without treating Swift 6 mode as a substitute for a source
  review. Prefer Swift 6 for app-owned targets once correctness and the platform matrix
  pass. If a specific target must remain in Swift 5, use complete checking, document the
  blocker and avoid claiming the migration is complete.
- Review composition, testability, error propagation, stable collection identities,
  expensive work in `body`, main-thread I/O and image decoding. Split a large view only
  when the change improves ownership, behavior or measured rendering; preserve the
  native-first architecture and approved runtime dependency policy.
- Inspect Debug/Release differences, debug demo/reset/launch routes, logging/privacy,
  local API scripts, fixture isolation, and whether private configuration can enter an
  app bundle. Trace public API use and background modes to actual functionality.

Gate: complete file/target coverage, compiler diagnostic inventory, and actionable
findings with source locations and consequences. No broad rewrite based only on style.

## 3. Capture journeys and review UI/UX, design and HIG alignment

Use the Product Design screenshot-first framework and Build iOS Apps guidance with native
Xcode/XCTest/simulator interaction. Use the Codex browser for web support pages; Computer
Use is a fallback for native interaction not exposed by dedicated tools. This is an
app review, not a browser recreation or unsolicited Figma redesign.

For each journey, record numbered actions and expected versus observed behavior. Capture
and inspect the exact saved image before accepting it. Reject wrong-window, malformed,
blank or unintended loading captures. Deliberate loading/error states are labeled as
such. New captures establish the new audit; old screenshots identify regression targets.

| Journey | Required assertions and design review |
|---|---|
| Connect/sign-in | Valid/invalid HTTP and HTTPS inputs, Quick Connect, saved-server refresh, cancel pending connect, expiry/failed auth, recovery and accessible form/keyboard behavior. |
| Browse/navigation | Home/Continue Watching, each enabled library section, More, search, restrictions/Continue pagination, detail, season/episode changes, deep links, Settings and Downloads; correct back/cancel and one coherent navigation stack. |
| Video | Direct play and controlled transcode, loading/failure/retry/close, paused rotation, streamed and downloaded playback, subtitles/audio/chapter controls, dismissal and re-entry, interruptions and playback reporting. |
| Music/audiobooks | Play/Shuffle, queue, seek, speed/chapters, loading/failure/retry, Done while prepared audio continues, Now Playing return, Stop, dismissal during preparation and account changes. |
| Books/photos | PDF/EPUB open/read/close, long synopsis, photo outside initial page, next/previous images, missing artwork/metadata, long/translated titles and loading/error/cancel. |
| Downloads | Admission, source resolution, progress/cancel/retry, no-network local playback, relaunch persistence, deletion and refresh, corrupted/missing local media, quota/disk errors and background/session-event behavior consistent with the actual ADR. |
| Platform integrations | Keyboard/menus, tvOS remote focus/Menu/Top Shelf links, Watch browse/audio/remote and pairing boundaries, spatial window size, Handoff/Spotlight/App Intents/SharePlay where safely testable; clearly identify unsupported fixture/hardware cases. |

Review hierarchy, density, action priority, empty/error copy, status feedback, trust,
consistency, reachability, native navigation and predictable dismiss/stop semantics.
Compare actual screens with the existing Winter Chill brand assets and semantic colors.
Check iOS 27 system bars, safe areas, sheets, keyboard avoidance and content visibility.
Prefer native components; use Liquid Glass for the functional navigation/control layer
and avoid spreading it across media/content cards. [Apple HIG materials](https://developer.apple.com/design/human-interface-guidelines/materials)

Cross-reference all 24 original findings and both addenda. Include default, loading,
empty, failure, interrupted and restored states, rather than only attractive populated
screens. Clearly distinguish a reproducible defect from a subjective design suggestion.

Investigate the Watch stall early: reproduce from a fresh isolated fixture on 40 mm and
larger sizes, compare fixture/server/source variants, collect logs and a hang sample,
then retest album entry and the actual audio player. Unchanged WatchAlbumView source does
not prove a simulator issue. Failure to reach the player cannot count as player acceptance.

Gate: every declared journey has fresh inspected evidence and assertions or a named
blocked/not-applicable state. Design findings refer to a screen/step and HIG rationale.

## 4. Accessibility and adaptive/input matrix

Choose a bounded matrix with complete high-risk coverage, not a full Cartesian product.
Use OS/runtime IDs rather than device names where names are ambiguous.

| Surface | Baseline and required stress coverage |
|---|---|
| iPhone | Smallest supported available geometry and a large phone on iOS 27; portrait/landscape; standard and largest accessibility text; loaded players and long forms; iOS 26.5 fallback smoke. |
| iPad | Mini and 13-inch Pro; portrait/landscape; narrow split/window sizes and live resizing; audio/book/video/detail flows, pointer and hardware keyboard where supported. |
| Mac | Native narrow/wide windows; keyboard-only navigation, Tab/Shift-Tab, Return/Escape, menu shortcuts, multiple/player windows, window close/reopen and sheets. |
| Apple TV | Actual 1080p/4K viewport where available; remote focus, select/Menu, More/search/settings, full-width details and audio return; avoid treating pointer taps as remote acceptance. |
| Watch | 40 mm and larger layouts; album/audio controls, small display and large text where supported; Crown and physical connectivity remain separate where automation cannot represent them. |
| Vision | Available simulator windows and minimum resize bounds; player/detail/reading layout. Spatial input, immersive rendering/3D comfort and device focus require hardware. |

Across primary iPhone/iPad screens apply light/dark, standard/AX5 text, Increase Contrast,
Reduce Motion, Reduce Transparency and Differentiate Without Color. Use pairwise samples
for secondary screens and combine AX5 with narrow layouts on core actions. Exercise
pseudolocalized expansion and RTL separately; verify actual supported translations for
quality and plural/format correctness. A fake language setting is not translation proof.

- Run `XCUIApplication.performAccessibilityAudit` on supported SDK/platform combinations
  after navigating to each stable state. Use Accessibility Inspector for applicable
  checks not exposed to tests; save the report. Automated audits cover the current screen,
  so scroll to lower content and repeat after modal/error transitions.
- Check labels/values/hints/traits, decorative artwork duplication, grouping, reading
  order, adjustable/custom controls, reachability, platform-appropriate target size,
  clipping, truncation, enabled-state contrast and non-color status. Check controls over
  different media backdrops. Use the current HIG contrast criteria and actual captured
  colors; a named semantic color does not prove sufficient contrast.
- Assert accessibility elements are visible/hittable after scrolling; do not diagnose
  an offscreen element as missing. Prefer semantic identifiers and condition-based waits
  to coordinates or fixed sleeps. Keep intentionally loading states distinguishable.
- Fail on unexplained audit issues. Maintain a narrow false-positive ledger with issue
  type, screen, evidence and reason; no global handler that marks all issues acceptable.
  Preserve the prior disabled-control/debug-footer/clipping warnings for explicit triage.
- Require real VoiceOver testing for speech, rotor, focus restoration and announcements.
  Switch Control, Voice Control, Full Keyboard Access, physical edge-hit tolerance and
  interruption behavior need actual supported interaction. If unavailable, provide exact
  steps and leave the result blocked/unverified rather than deriving it from a tree.

[Apple accessibility audits](https://developer.apple.com/documentation/accessibility/performing-accessibility-audits-for-your-app)
explain the automated screen checks; [HIG accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)
provides the design reference. Neither a screenshot nor a clean automated audit proves
complete assistive-technology support.

Gate: no unexplained failures in tested core states; coverage and human/device limits
are explicit. Restore changed system settings and simulator/device orientation.

## 5. Performance, reliability and developer/review guideline checks

### Measured reliability

Use Debug for diagnostics and Release for performance comparisons. Capture repeated
cold/warm launch, library/search latency, scrolling, artwork load, player startup,
queue changes and download progress. Use existing DiagnosticsHub signposts with
Instruments/xctrace templates supported by the installed tools. Record median/tail time,
main-thread work, memory peak and repeat-cycle retention against the same fixtures.
The existing launch script measures process spawn, not first usable frame.

Repeat player open/Done/reopen/Stop, navigation/rotation, reader/photo presentation and
account switch cycles. Inspect observer/task/socket/player cleanup and stale results.
Use Main Thread Checker, targeted Address/Thread Sanitizer runs where supported and
hang/memory tools for a reproduced symptom. Report unsupported tools by target.
Do not claim energy, thermal, background-transfer, AirPlay, spatial comfort or network
radio behavior from simulator metrics. Set budgets from measured baseline and fixture
variance; investigate a material regression before adopting arbitrary timing limits.

### Policy/configuration applicability

Re-read the linked Apple requirements at execution time. Build a guideline matrix with
applicability, code/config evidence, check result and pending portal/device evidence.
Keep source facts distinct from portal answers and legal/policy judgments.

- Check app completeness/reviewer access, accurate metadata/screenshots, age/content
  handling, remote input, public APIs, legitimate background work, and Mac sandboxing.
- Reconcile actual collection/sharing, diagnostic/log data and credential handling with
  privacy manifests, permission descriptions, required-reason APIs, dependency manifests,
  hosted policy text and proposed App Privacy answers. Include transitive pinned SDKs.
- Validate ATS/server connection behavior, export answers against actual crypto use,
  bundle/version identity and entitlements for main/Watch/Top Shelf. Keep ungranted
  CarPlay entitlements unwired; do not claim portal capabilities from simulator success.
- Evaluate media rights/download rules, reader/account/sign-in/payment/UGC obligations
  only where Gus's functionality makes them applicable. Do not introduce server-account
  deletion or Sign in with Apple solely because Gus connects to an existing server.
  Record applicability rationale and any uncertain policy interpretation.
- Verify support/privacy/accessibility URLs, metadata claims, rights-cleared review
  media and reachable demo backend/review instructions. Keep review credentials private.
  Avoid claiming incomplete platform features are shipped.

Use [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
and the app's current `Documentation/AppStore` packet. Passing this self-audit does not
predict Apple's acceptance. Inspect App Store Connect read-only only when access exists;
otherwise continue local work and leave metadata/capability answers unverified.

Gate: source/bundle checks pass; privacy and guideline applicability are mapped; no
unresolved verified release defect is hidden behind an automated-test pass.

## 6. Complete the audit report before fixing

Produce one consolidated `REPORT.md` with baseline/environment, numbered flow health,
representative accepted screenshots, source review coverage, compiler/build/test results,
accessibility/performance/policy evidence, and checked/failed/blocked/not-checked/not-
applicable matrix entries. Retain original finding IDs; assign stable IDs to new findings.

Group findings as Blocker, High, Medium and Polish. Each includes classification
(verified defect, source-supported risk, subjective recommendation, or environment gap),
file/symbol where relevant, exact reproduction, expected/observed impact, evidence,
recommended correction and retest criteria. Deduplicate root causes across UI and code.
List automated local readiness separately from device/assistive/Cloud/TestFlight readiness.

Gate: the report exists and covers the declared scope. Product fixes begin only after
this audit gate; temporary external harnesses and isolated build experiments are allowed.

## 7. Remediate and retain useful regression automation

Address Blocker/High findings first, then material Medium issues. Do not mix unrelated
redesign into a verified correction. Add meaningful Swift Testing cases for domain/state
behavior and XCTest journeys/audits for interactions that would catch the real failure.
Promote the reliable external harness portions into maintained test helpers; use safe
fixtures and avoid production-only debug escape hatches.

Strengthen strict concurrency incrementally as described in step 2. Reconcile project
metadata, supported Xcode/compiler, simulator selection and GitHub/Cloud configuration.
Verify runner/toolchain availability before selecting a runner label or Cloud toolchain;
local Xcode 27 availability does not prove a hosted runner has it. Keep dependency pins
stable unless an intentional update is needed and independently validated.

Regenerate XcodeGen after source/resource changes and run the project drift checker.
Synchronize roadmap, wiki and website claims/limitations. Resolve stale documentation
including the current wiki `_Sidebar.md` presence conflicting with its guidance not to
use a sidebar. Preserve prior content rather than overwriting entire pages.

Gate: each addressed finding has a focused fix and matching regression result, and any
remaining recommendation or unavailable check has a clear disposition.

## 8. Validate the final candidate and make checks repeatable

Create a reusable validation runner and explicit test/capture configuration rather than
leaving important commands only in a chat. Discovery must identify installed Xcode,
runtimes, schemes and tool capability; use isolated DerivedData and distinct result
bundles. Fail on test failures, unexpected skips, missing evidence, leaked fixture data,
project drift and first-party warnings introduced by this work.

The final gate includes:

1. SwiftFormat for all app/test sources and changed Swift tools; JSON/String Catalog,
   plist/privacy/entitlement/YAML/Markdown validation; localization and private API/source
   risk inventory. Resolve existing lint failures rather than linting only the new diff.
2. Build iOS, iPadOS, macOS, tvOS, visionOS and Watch against the selected Xcode 27
   toolchain and available runtimes; execute unit suites on iOS/macOS/tvOS/visionOS and
   the maintained UI suites on their applicable platforms. Record actual counts and
   skips rather than assuming the earlier 274-test count.
3. Full primary iOS 27 UI/a11y matrix and affected cross-platform journeys. Repeat
   timing-sensitive failures only when a fix or observed flakiness justifies repetition;
   do not hide a failure with blind retries. Minimum-OS runs stay blocked until compatible
   runtimes/device access exists; do not test on an OS below the deployment target.
4. Target-scoped complete-concurrency/Swift 6 diagnostics with agreed settings; targeted
   sanitizer checks and final Release performance comparisons where changes affect them.
5. Unsigned Release archives for iOS (including Watch), tvOS (including Top Shelf),
   visionOS and macOS. Inspect actual bundle version/build/IDs, privacy manifests,
   architecture, resources, entitlements intent, debug-feature exclusion and package pins.
   Unsigned archive success cannot establish distribution signing or upload validation.
6. Existing keyless checks:

   ```sh
   python3 Scripts/test-cloud-bootstrap.py
   python3 Scripts/check-cloud-project.py
   swift Scripts/app-store-connect.swift self-test
   swift Scripts/app-store-connect.swift preflight
   ```

   Pending credentials are the expected preflight result until a key exists. Keep tokens
   out of logs. Revalidate API request templates against the current Apple OpenAPI schema
   if they change; live inspection is a later read-only credential gate.
7. Companion wiki links/UTF-8/whitespace and source consistency; website `npm test`
   (production build and existing assertions), relevant responsive/accessibility checks
   and consistency of feature/support/privacy claims. Use the configured Node runtime.
8. Stage the reviewed manifest, materialize that staged candidate into an isolated
   temporary checkout without ignored `Config/Local.xcconfig`/secret files, and prove it
   builds with the shared project/Package.resolved and standard settings. Run the final
   matrix on those source hashes. This catches local-only resources and symlink reliance.
   If any source/config changes afterward, rerun the affected gate; only report/doc
   changes need their relevant checks. Keep staging and validation sequential.

Gate: available checks pass on the files being committed, source hashes match, and all
remaining blocked/manual checks are explicitly recorded. No unresolved verified Blocker
or High core-task defect may be described as completed. Medium/Polish dispositions must
be visible, not silently ignored.

## 9. Commit every validated repository change

The user has requested this end state. Do not ask again merely because changes predate
the validation task. Include the complete offline/download, UI, release-tooling and
validation work, all safe review evidence, and companion documentation changes.

1. Compare final status with the initial candidate manifest. Review staged diff/file
   names, additions/deletions, ignored paths, generated project and all untracked files.
   Scan text/binary metadata for credentials, private keys, fixture tokens and actual
   account data without printing matched values. Confirm there are no conflict markers,
   unresolved Git links, missing source references or artifact-size problems.
2. Keep a complete candidate commit in the app repo; don't commit the generated project
   without its newly referenced sources/tests/assets. Use a concrete message and record
   validation in the commit description. Do not amend old user commits or rewrite history.
3. Commit all validated wiki and website changes in their own repositories. Link their
   documentation to the app commit where useful and report each SHA. Preserve intended
   existing edits; don't limit those commits to only newly added plan text.
4. Verify `git diff --check`, `git diff --cached --check`, final inventories and clean
   non-ignored working trees in all three repositories. Confirm HEAD source hashes match
   tested files and every baseline dirty path has the stated disposition. Ignored secret
   files, caches and preserved media remain on disk; cleanliness is not permission to
   delete them.
5. Report commit SHAs, automated evidence location, remaining device/assistive/minimum-OS
   and portal gates, and local versus published status. No push or upload is part of
   this plan. Wiki/website pushes would publish immediately and require their own task.

Local commits can complete while the Apple key or hardware is unavailable, provided
available validation passes and remaining gaps are honest. A recorded gap does not turn
an unresolved reproduced core-task failure into a pass. Missing portal access does not
need to block committing validated local work.

## 10. Follow-on release acceptance

After credentials and access become available, run the read-only API connectivity check,
complete initial Cloud/GitHub onboarding and capability verification, trigger a signed
Cloud build of the committed candidate, verify all Cloud actions/processing/distribution,
and test the actual TestFlight build. Execute the documented physical phone, VoiceOver,
Mac input, Watch/Crown and spatial checks. Keep this as a separate release stage; the
plan does not authorize upload, invitations, submission or publishing.

## Reference sources and workflow

Sources reviewed during planning; refresh time-sensitive requirements during execution:

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Xcode SDK/system/compiler support](https://developer.apple.com/xcode/system-requirements)
- [Xcode 27 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- [Swift concurrency migration](https://www.swift.org/migration/documentation/swift-6-concurrency-migration-guide/)
- [Apple Observation documentation](https://developer.apple.com/documentation/swiftui/migrating-from-the-observable-object-protocol-to-the-observable-macro)
- [Apple SwiftUI task documentation](https://developer.apple.com/documentation/swiftui/view/task(id:priority:_:))
- [Accessibility audits](https://developer.apple.com/documentation/accessibility/performing-accessibility-audits-for-your-app)

Use the Build iOS Apps SwiftUI patterns/refactor/performance/Liquid Glass guidance and
Product Design audit framework, with the project's native-first conventions taking
priority over generic style advice. Context7 supplied official Swift migration and Apple
Observation/task references; check availability and SDK-specific details against primary
Apple documentation and installed interfaces. Reuse the installed `ios-ui-review` and
`app-store-readiness-review` report contract for the consolidated audit.


## Execution outcome

The app's `Documentation/Reviews/2026-10-10-release-validation/VALIDATION.md` records
six builds, 282 unit tests on each of four platforms, 29 maintained and 22
expanded native UI executions, eight state/recovery tests, two 282-test macOS sanitizer
lanes, three Release performance tests and four unsigned archives. The 40 mm Watch
stall and book action reachability defects have passing scoped retests. All original
review files/screenshots/addenda remain byte-identical. Website tests/build and wiki
validation passed; safe existing/new changes are included in the three local commits.

The native iPad contrast sampler remains blocked (RV-015), and full iPad contrast,
physical/assistive-device checks, minimum OS, native Mac interaction, five upstream
Swift migration diagnostics, signing/API connectivity and TestFlight acceptance remain
release gates. No push, upload, submission or tester invitation is part of this work.
The planning baseline above is historical, not the current compiler/test status.
