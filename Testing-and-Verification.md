# Testing and Verification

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

## Pinned session contract lane

From the frontend checkout, run:

```sh
bash scripts/ios/validate-session-contract.sh --backend-path ../PumpSync.backend
```

The backend checkout must be clean and match the exact source revision in the frontend test-only `PumpSyncTests/session-contract-manifest.json`.
CI checks out `eslutz/PumpSync-Backend` at that revision.
Backend tests exercise actual hosted/self-hosted routes, challenges, refresh use cases, HTTP serialization, tokens, bearer guard and SQLite compare-and-swap; only external Apple attestation/StoreKit verification is substituted.
A scheduling decorator makes two real refresh use cases read the same persisted source, while forwarding every repository operation and CAS result unchanged; exactly one response wins, the loser is rejected, and the winning bearer remains usable.
The suite checks changed families/tokens, old-bearer rejection, proof/request replay, hosted monotonic counters and refresh-reuse revocation.
Self-hosted signature validation uses actual ECDSA proofs; App Attest hardware/certificate/service acceptance remains a separate physical-device gate.

Tests export an allowlist of fields from actual before/after HTTP JSON, replacing credential/family values with test-only labels.
The script copies these exact exports temporarily into the XCTest resource bundle and drives the real API decoder, `AuthService`, owned `SyncCoordinator` and guarded Health test boundary.
An injected session-store clock triggers renewal without altering exported JSON.
The consumer asserts one rotated refresh, one fresh download, preserved local connection continuity and one confirmed test-boundary import.
No fixture, verification replacement or authentication bypass enters either deployed binary.
The script removes generated resources, regenerates the project and preserves logs, result bundle, exports and backend source revision under ignored `TestResults/`.
Both consumers are required in full automated local, GitHub CI and Xcode Cloud test runs. The shared preparation script generates resources from the clean pinned backend before test-project generation; it installs the backend SDK if unavailable. Missing resources fail the tests instead of skipping. GitHub CI prepares the backend checkout and SDK before its full suite, and Xcode Cloud prepares resources in its post-clone hook. Direct Xcode test runs require preparation first. The local Cloud preflight runs the recovery UI check once at standard text size and once at maximum accessibility text size; extra repetitions are reserved for investigating intermittent or timing-sensitive failures.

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

Settings → Developer → Diagnostics → Inspect source data provides optional read-only inspection using the current real connection. Inspection performs no Health write, ledger, watermark, scheduler, or live preference mutation. Records are cleared on dismissal/backgrounding. The dedicated Sample Preview feature is removed; any replacement demonstration mode requires the approval process in [App Review access plan](App-Review-Access-Plan). Legitimate manual and automatic imports retain their guarded Health adapter.

Verify optional real **Settings → Developer → Diagnostics → Inspect source data** with denied Health permission; it reports downloaded records (including already imported records), effective window and concentration, never imported/new counts. It closes back to diagnostics and cannot commit cached rows. Test missing/unknown/inconsistent/stale provenance and all manual/app-open/granted-background/retry entry points.

Actual iPhone Secure Enclave/App Attest authentication, legitimate Health writes and repeat-sync deduplication, spoken VoiceOver, hosted purchase/restore, and distribution-specific acceptance remain separate release gates. Preserve personal data and use an agreed device arrangement for reinstall/reset tests. Apple's confirmation of the sample-preview plus legitimate-import-video arrangement is still pending; do not send or submit this draft without authorization.
