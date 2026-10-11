# Release and TestFlight

Gus uses GitHub Actions for source checks and Xcode Cloud for signed archives and
TestFlight distribution. The initial marketing version is **1.0.0**. The build number
is a separate integer; Xcode Cloud assigns build numbers for its runs.

## Prepared locally

The app repo contains the shared generated Xcode project, shared schemes, and pinned
`Package.resolved`. `project.yml` remains authoritative. Regenerate after source/resource
inventory changes and run `python3 Scripts/check-cloud-project.py` before committing.
The check tolerates Xcode's informational scheme rewrites but compares target IDs,
actions, configurations, and dependency pins. Cloud does not regenerate the project.

`ci_scripts/ci_post_clone.sh` handles Apple's working directory, verifies Team ID
`QS3GC3CT43`, and writes an automatic-signing `Config/Local.xcconfig`. Six isolated
bootstrap tests cover the Cloud directory, explicit repository path, wrong team,
missing project/lockfile, and local generation. No signing secrets belong in GitHub CI.

The current candidate includes existing offline/download work and the UI remediation.
Publish a coherent reviewed candidate, including its added source files, project and
lockfile; committing the generated project alone can leave Cloud references unresolved.
Local preparation does not establish a live Cloud workflow or a TestFlight build.

## Install the API key when available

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
