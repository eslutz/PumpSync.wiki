# Testing and Verification

For current app changes, use the [frontend preflight](https://github.com/eslutz/PumpSync/blob/main/AGENTS.md) and [direct beta acceptance](https://github.com/eslutz/PumpSync/blob/main/Documentation/app-store/direct-beta.md). Use synthetic Tandem fixtures in automated tests. Validate the Apple Health write boundary, upgrade, reconnect, deduplication, and iOS-granted background delivery separately.

## Historical service-backed references

The remaining material documents earlier releases and workflows.

This page captures the normal validation flow for PumpSync changes across the iOS app and backend.

## iOS Project Validation

Regenerate the Xcode project whenever files or project settings change:

```sh
xcodegen generate
```

List schemes and destinations:

```sh
xcodebuild -list -project PumpSync.xcodeproj
xcodebuild -showdestinations -project PumpSync.xcodeproj -scheme PumpSync
```

Run the main iOS test lane:

```sh
xcodebuild test -project PumpSync.xcodeproj -scheme PumpSync -destination 'platform=iOS Simulator,name=iPhone 17,OS=latest'
```

Keep validation output unfiltered. Raw `xcodebuild` may print Xcode/simulator runtime warnings that are useful for diagnosis.

## iOS Test Coverage Areas

Current unit/UI coverage includes:

- Auth service behavior.
- Backend session storage.
- Cross-platform protocol 3 canonical proof-payload vectors.
- Hosted enrollment binding for the protocol domain, operation, path, installation ID, request ID, `issuedAt`, challenge digest, key ID, and signed-transaction-JWS digest.
- App Attest assertion and receipt-risk validation, encrypted receipt persistence and inactive-key cleanup, Secure Enclave signature validation, refresh rotation/replay handling, and active-session-family enforcement.
- Diagnostics log storage.
- Health access behavior.
- PumpSync subscription presentation.
- Initial import range logic.
- JSON codec behavior.
- Native diagnostics storage.
- Support bundle construction.
- Sync view behavior.
- UI launch coverage.

For iOS changes, include focused tests for the touched area and run the full `PumpSync` scheme test action when possible.

## Committed session contract snapshots

Both hosted and self-hosted consumers run in every full local, GitHub CI and Xcode Cloud suite. Frontend test resources contain sanitized, versioned snapshots from actual backend HTTP responses, with the source revision and SHA-256 checksums in `session-contract-manifest.json`. No frontend automation requires backend access, credentials or a .NET SDK. Missing snapshots fail rather than skip.

The backend HTTP tests freeze the service clock and rebase expiration dates to a fixed test-only epoch while preserving exact intervals. Credentials and identifiers are replaced with explicit test labels and only allowlisted fields are exported. Normal backend CI and deployment validation compare fresh exports with the backend's committed snapshots and reject drift. Application binaries contain neither these resources nor the exporter.

The frontend consumer drives its real API decoder, authentication service, sync coordinator and guarded Health test boundary using the recorded responses. It verifies rotated credentials, preserved connection continuity and a successful import at the test boundary; Apple attestation/StoreKit services and physical Health writes remain separate acceptance gates.

For an intentional contract change, regenerate and review the backend snapshots using `bash scripts/update-session-contract.sh`, then commit them with the backend change. From that clean committed checkout, update the frontend copies using `bash scripts/ios/update-session-contract-snapshots.sh --backend-path <checkout>` and commit the snapshots and provenance manifest. CI never silently commits contract changes. A frontend pass proves compatibility with the recorded backend revision; later backend contract changes need a reviewed frontend update before release.

For the focused frontend consumer check, run `bash scripts/ios/validate-session-contract.sh`. The local Cloud preflight additionally runs recovery once at standard text size and once at maximum accessibility text size. Extra repetitions are reserved for intermittent or timing-sensitive investigations.

Run one build runner at a time: iOS wrappers use `-jobs 1 -parallel-testing-enabled NO`; the contract exporter uses serial Release .NET execution and rejects warnings.
Keep the strict Tandem `eventCodes` regression and synthetic `/api/v1/sync/tandem` HTTP 409 protection in the full backend suite.

## Authentication reliability acceptance

Source tests distinguish ready/cached/refreshed/re-enrolled recovery from deferred recovery, required user action, rejection and cancellation.
Owned sync attempts distinguish completed, freshness-skipped, blocked, deferred, canceled, context-replaced, failed and restart-interrupted outcomes.
A completed authentication operation alone does not establish sync success; dedicated attempt history must show the owned terminal result and backend telemetry must show the actual Tandem request.
Successful counts and watermark describe confirmed import completion separately from attempted recovery.

Before candidate distribution, retain full Cloud-parity simulator/repetition evidence, independent whole-branch review and separate Beta/Release configuration checks.
Cloud Test, Archive and internal TestFlight assignment remain separate gates.
Physical acceptance must preserve the existing Health store and prove foreground renewal/import, repeat deduplication, real-preview dismissal, genuine App Attest behavior and at least two naturally granted expired-token background attempts correlated with backend requests and client completion.
Absent system scheduling is inconclusive; a warm backend does not prove an iOS execution grant.
The current source work does not authorize deployment, candidate dispatch or phone writes.

## Physical Device Validation

Physical iPhone validation is separate from simulator validation. Resolve the connected destination each time:

```sh
xcodebuild -showdestinations -project PumpSync.xcodeproj -scheme PumpSync
xcrun devicectl list devices
```

Build/install with the resolved device ID and a fresh build output path. Do not claim launch proof unless the app was installed and opened on the actual device.

## Backend Validation

Expected backend branch validation:

```sh
dotnet restore PumpSync.Backend.slnx
dotnet build PumpSync.Backend.slnx --configuration Release
dotnet test PumpSync.Backend.slnx --configuration Release
docker build -t pumpsync-backend:local .
az bicep build --file infra/bicep/main.bicep
az bicep build --file infra/bicep/main.subscription.bicep
```

Run the API directly (a bare `dotnet run` fails startup validation; the minimum environment is documented in the backend's [`docs/configuration.md`](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/configuration.md)):

```sh
PumpSync__BackendMode=SelfHosted \
PumpSync__DataSourceMode=SyntheticDemo \
PumpSync__StorageProvider=Sqlite \
SqliteStorage__DatabasePath=./pumpsync.db \
PumpSync__ServiceTokenSigningKey=$(openssl rand -base64 32) \
ASPNETCORE_URLS=http://localhost:8080 \
dotnet run --project src/PumpSync.Api/PumpSync.Api.csproj
curl http://localhost:8080/api/v1/capabilities
curl http://localhost:8080/health
```

Run the Docker Compose demo (the placeholder signing key must be replaced first):

```sh
cp .env.example .env
sed -i.bak "s#^PumpSync__ServiceTokenSigningKey=.*#PumpSync__ServiceTokenSigningKey=$(openssl rand -base64 32)#" .env
rm .env.bak
docker compose up --build
curl http://localhost:8080/api/v1/capabilities
curl http://localhost:8080/health
```

## Hosted Smoke Tests

Hosted environment smoke tests should use the trusted base URL from deployment output or operator notes instead of copying live endpoint values into public docs. Include `/api` in the base URL unless the reverse proxy intentionally maps the API at the domain root.

Capabilities:

```sh
curl --fail <hosted-api-base-url>/v1/capabilities
```

Unauthenticated status should return `401`:

```sh
curl --silent --output /tmp/status.json --write-out '%{http_code}' <hosted-api-base-url>/v1/status
```

Demo capabilities:

```sh
curl --fail https://demo.pumpsync.ericslutz.dev/api/v1/capabilities
```

Unauthenticated demo status should return `401`:

```sh
curl --silent --output /tmp/status.json --write-out '%{http_code}' https://demo.pumpsync.ericslutz.dev/api/v1/status
```

## Manual Verification

Automated tests do not replace real flow checks. For user-facing changes, verify the relevant path:

- PumpSync subscription purchase/restore in the correct StoreKit environment.
- Self-host URL entry and session creation.
- Background renewal without StoreKit, followed by an iOS-scheduled background sync and Azure request/log confirmation.
- Tandem credential save, validate, and delete.
- HealthKit permission request and Apple Health writes.
- Sync status, error, support, privacy, and settings copy.
- Duplicate-prevention behavior on repeated syncs.
- Synthetic demo connection with the public demo backend and demo credentials.
- Data deletion request link and installation ID support path.

## Build 7 TestFlight Migration

Build 7 keeps marketing version `1.0.0` and increments only `CFBundleVersion`. Before adding the candidate to testers:

1. Deploy the compatible protocol 3 backend to nonproduction and confirm capabilities reports protocol `3`.
2. Archive with the `PumpSync Beta` scheme and verify the archive carries the production App Attest entitlement while still targeting the nonproduction hosted API.
3. Test a clean hosted enrollment on a physical device. Confirm the App Attest key is created, enrolled once, reused for refresh, and reset after an explicit invalid-key response.
4. Verify hosted enrollment fails closed for a bad challenge, request-binding mismatch, and invalid local receipt. Separately exercise unavailable or non-blocking Apple risk assessment and confirm it is recorded as observe-only without preventing an otherwise valid session.
5. Verify self-hosted enrollment and renewal still use Secure Enclave proofs without an Apple Account, StoreKit entitlement, App Attest call, or receipt record.
6. Exercise foreground renewal, system-launched background renewal, and recovery after an intentionally invalidated hosted session.
7. Confirm support diagnostics report protocol `3` and the proof kind but never contain a challenge, key ID, signed transaction JWS, App Attest receipt, risk outcome, assertion, or refresh credential.
8. Verify the public privacy and deletion pages, App Store Connect privacy metadata, and TestFlight review notes match the shipped behavior before inviting testers.

## Definition of Done

A change is not complete until:

- The touched repository's focused tests pass.
- Broader iOS/backend validation is run when the behavior crosses repo boundaries.
- `git diff --check` passes.
- Route wording preserves `/api/v1` as the backend route contract.
- Wiki and source docs are updated when behavior or operational status changes.


## Safe preview candidate acceptance

Settings → Developer → Diagnostics → Inspect source data provides optional inspection through the current real connection; see [source data inspection](Architecture#source-data-inspection) for its retention, refresh, and Apple Health boundaries. The dedicated Sample Preview feature is removed; any replacement demonstration mode requires the approval process in [App Review access plan](App-Review-Access-Plan). Legitimate manual and automatic imports retain their guarded Health adapter.

Verify optional real **Settings → Developer → Diagnostics → Inspect source data** with denied Health permission; it reports downloaded records (including already imported records), effective window and concentration, never imported/new counts. It closes back to diagnostics and cannot commit cached rows. Test missing/unknown/inconsistent/stale provenance and all manual/app-open/granted-background/retry entry points.

Actual iPhone Secure Enclave/App Attest authentication, legitimate Health writes and repeat-sync deduplication, spoken VoiceOver, hosted purchase/restore, and distribution-specific acceptance remain separate release gates. Preserve personal data and use an agreed device arrangement for reinstall/reset tests. Apple's confirmation of the sample-preview plus legitimate-import-video arrangement is still pending; do not send or submit this draft without authorization.

## iOS design-review remediation

The November 6 review tracks findings F01–F17 in the frontend's `Documentation/reviews/2026-11-06-design-remediation.md`.
Connection edits are drafts until candidate authentication and durable activation succeed.
Sync summaries describe the current pump account and server; token renewal does not reset that scope.
Partial Health access imports permitted types and preserves replay coverage for deferred records within the upstream history window.

Source validation uses the latest stable Xcode, with a minimum of 27.2, instead of the previous 27.1 release-candidate pin.
The compact preflight retains iPhone SE (3rd generation) on iOS 27.0; also check a supported modern iPhone on the latest installed runtime.
Keep simulator, physical-device, hosted workflow configuration, deployment, distribution, and human acceptance separate.
The actual Xcode Cloud setting must be read back before claiming its toolchain has changed.

Eric Slutz confirmed the U-100 baseline for all pump algorithms and provided data during the design-review remediation. Apply the selected concentration factor uniformly to insulin quantities, leaving carbohydrate grams unchanged; the frontend review records the confirmation and regression evidence. Manual and physical-device acceptance checks are deferred by the owner.
Test failure, cancellation, no-op success, permission restoration, and account/server replacement alongside the main UI flows.
Retain before/after captures, accessibility audit findings, VoiceOver transcripts, and redacted example exports.
Public data-handling and deletion commitments remain canonical on the [website](https://pumpsync.ericslutz.dev/privacy/).

November 7 hosted acceptance passed on frontend implementation commit `8e3ebf1`: GitHub iOS CI and both Cloud runs (Validation 52 and Beta 53) passed all 467 tests.
The Beta archive and processing succeeded; build 53 is available to Internal Testers with API state `IN_BETA_TESTING`.
Manual/physical-device acceptance remains deferred; the frontend review and Cloud runbook retain the detailed evidence and configuration-repair boundary.
