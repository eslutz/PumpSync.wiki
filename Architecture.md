# Architecture

## Direct-client beta

The iPhone uses the account’s regional Tandem service for sign-in and pump-log downloads. Swift converts delivered boluses, completed basal intervals, and linked carbohydrates into HealthKit samples. The app applies the selected concentration and Health write permissions, then records the identifiers of confirmed writes on the device. Manual sync, app-open catch-up, and iOS background refresh share one import operation. Source inspection uses the same download and conversion code and is read-only.

Upgrades validate the saved account directly before enabling sync. Matching hosted-account history carries forward. For a custom server or unbound history, the initial import range applies and the device retains duplicate protection. An existing installation ID remains available for legacy deletion requests. New installations use the free direct connection.

Current automatic sync waits an hour after the last successful import. Manual sync bypasses that local window. See [Features and Modes](Features-and-Modes) for timing and history.

Internal acceptance covers a fresh installation, an upgrade, repeated imports, and physical-device background delivery. The release record distinguishes fixture coverage from live verification.

## Historical service-backed architecture

The following sections describe retired service-backed versions and their former operational contracts. The current app has no dependency on this backend, and the hosted Azure deployment has been retired.

PumpSync is split across a frontend-only iOS repository and a backend-only ASP.NET Core repository. The iOS app owns Apple-platform behavior and App Store assets. The backend owns service tokens, Tandem Source integration, sample normalization, subscription verification, self-hosting, demo mode, storage, and deployment.

## Repository Boundary

| Repository | Owns | Does not own |
| --- | --- | --- |
| [`eslutz/PumpSync`](https://github.com/eslutz/PumpSync) | SwiftUI iOS app, HealthKit writes, StoreKit subscription UI, App Store/TestFlight metadata, screenshots, app legal docs, iOS CI. | Backend API projects, Dockerfiles, container publishing, Azure infrastructure, backend deploy workflows, data deletion tooling. |
| [`eslutz/PumpSync-Backend`](https://github.com/eslutz/PumpSync-Backend) / PumpSync.backend | ASP.NET Core API, Docker/Compose self-hosting, Azure Container Apps infrastructure, backend deploy workflows, data deletion tooling, hosted/demo operations. | iOS app UI, App Store screenshots, iOS project generation, iOS signing. |

If an iOS change requires backend behavior or URL changes, update the backend repository first, then update `project.yml` and iOS docs with the resulting base URL.

## iOS App

The iOS app is a SwiftUI application generated from `project.yml` with XcodeGen. The current source layout is:

```text
PumpSync/
  Resources/       Info.plist, asset catalog, generated app metadata
  Sources/App/     App entry point, app services, diagnostics, shortcuts
  Sources/Auth/    Backend session and access-token handling
  Sources/Health/  HealthKit permission and sample writes
  Sources/Networking/
                   API models and PumpSync backend client
  Sources/Storage/ Keychain, sync metadata, imported-sample ledger
  Sources/Sync/    Sync coordinator, initial import range, background scheduling
  Sources/Tandem/  Tandem credential form/store/value types
  Sources/UI/      Onboarding, sync, settings, privacy, developer/support views
```

The app uses:

- SwiftUI for UI.
- HealthKit for insulin and carbohydrate writes.
- StoreKit for PumpSync subscription purchase and restore.
- Keychain for Tandem credentials.
- BackgroundTasks for daily sync scheduling.
- MetricKit, OSLog, and local diagnostics for support-safe diagnostics.
- App Intents for shortcuts.

## Backend API

The backend is a plain ASP.NET Core API packaged as a container image. The current source layout is:

```text
src/
  PumpSync.Api/            HTTP API host
  PumpSync.ApiContracts/   Request/response contracts
  PumpSync.Application/    Use cases, mapping, normalization, validation, security
  PumpSync.Domain/         Domain models for auth, billing, samples, sync, Tandem, users
  PumpSync.Infrastructure/ Storage, Tandem, synthetic demo, App Store, secrets, options
tests/
  PumpSync.Tests/
tools/
  PumpSync.DataDeletionRequest/
infra/
  bicep/
  environments/
```

Hosted service, self-hosting, and synthetic demo use the same API contracts and normalization pipeline.

## Sync Flow

1. The app requests a short-lived session challenge and enrolls a protocol 3 device proof: App Attest for hosted mode, or a Secure Enclave P-256 signature for self-hosted mode.
2. Hosted enrollment binds the App Attest proof to the protocol domain, operation, `/api/v1` path, installation ID, request ID, `issuedAt`, SHA-256 challenge digest, App Attest key ID, and SHA-256 digest of the signed transaction JWS. The backend fails closed if proof, local receipt validation, request binding, or freshness checks do not pass; optional Apple risk assessment remains observe-only.
3. For a newly attested hosted key, the backend stores the locally validated App Attest receipt encrypted and may submit it to Apple for a categorical risk outcome used only for service security and fraud prevention. The optional Apple risk exchange is currently disabled, is observe-only when enabled, and does not block an otherwise valid session. Self-hosted enrollment uses the Secure Enclave proof and never enters this Apple-dependent path.
4. The backend issues a one-hour access token and rotating refresh credential. The plaintext refresh credential remains in the iOS Keychain; the backend stores only a verifier and public-key/replay state.
5. The user saves Tandem credentials in the iOS Keychain.
6. During validate, sync, or real preview, the app sends Tandem credentials — plus the device's IANA time zone, which the backend uses to anchor Tandem's pump-local timestamps — to the configured backend over HTTPS.
7. The backend validates the active session family and authenticates with Tandem Source, or with the synthetic demo authenticator in demo mode.
8. The backend clamps the requested history window to Tandem's ~14-day availability boundary and reports the effective window in the response; the app surfaces a data-gap notice when the clamp discarded part of the requested range.
9. The backend normalizes Tandem pump events into insulin and carbohydrate samples with window-independent external ids (open trailing basal segments are withheld until a later pump event closes them) and returns them to the app.
10. For legitimate sync only, the app verifies required batch provenance and current session/configuration/credential context immediately before writing authorized samples to Apple Health, records only the confirmed writes in its duplicate-prevention ledger, and advances its sync watermark from the server-reported effective window.
11. The app and backend discard raw Tandem events and normalized samples after the response/write path completes.

## Connection and sync ownership

A local `AuthConnectionIdentity` preserves import continuity through verified rotation of the exact captured refresh source.
Enrollment creates a new identity; backend session families still rotate, and older bearer tokens remain rejected.
Session and identity share one device-only Keychain record.
The auth journal records prepared, submitted and validated-response phases before publishing usable credentials; startup replays a received response only when the persistent generation, binding and exact source still belong to that operation.
An unresolved submitted request has an uncertain outcome and requires fresh enrollment at a permitted opportunity, rather than replay of consumed credentials.

One `SyncIntent` owns recovery through download and the guarded Health save, retaining its original manual, app-open or background trigger.
Overlapping callers share work while retaining individual leases; canceling the last lease fences new requests and success publication.
A background task needs a live system grant and cannot acquire foreground StoreKit or Health UI permission from auth recovery.
A re-enrollment permits at most one fresh replacement snapshot and download for that intent.
Confirmed submitted Health writes are ledgered even if cancellation or context replacement prevents success publication.

Successful counts and history watermarks belong to a storage-only Tandem account UUID and canonical real backend, independently of auth rotation.
Same-account revalidation/password changes retain that ownership; account/backend changes reset the active cursor to the selected initial range while preserving the ledger, HMAC key, Health identifiers and existing Health data.
Legacy unbound metadata cannot prove its owner and resets its active cursor with `legacyUnbound`; failed atomic credential-record migration leaves the original records intact and unavailable for use until migration succeeds.

`SyncAttemptStore` records the operation-local ID, original trigger, last stage, categorical outcome/reason, elapsed duration and an available allowlisted backend correlation ID.
It retains the latest 20 terminal attempts plus one active attempt, which becomes interrupted on restart.
Every stage/terminal transition reaches the bounded event log; support bundles also include dedicated attempt history so the 50-event tail cannot hide an early proof/recovery failure.
Attempt records have no fields for private account/installation IDs, credentials, proofs, challenges, JWS, raw pump records or Health values.
They cannot advance successful metadata or invalidate replacement credentials.

## Sync behavior

PumpSync imports available basal insulin, bolus insulin, and carbohydrate records from Tandem Source, subject to the user's Apple Health write permissions.
Insulin amounts are converted using the selected concentration; carbohydrate amounts are unchanged.
Sync Now requests a foreground sync without waiting for the freshness threshold.
On app activation, foreground recovery attempts a sync if no successful sync exists or the last successful sync is at least four hours old, after checking the current connection, account, and access requirements.
The sync icon stays still and the button retains its normal title while foreground connection recovery and freshness evaluation are pending.
Visible syncing progress starts when the automatic check permits a sync attempt or the user taps Sync Now.
When connection, account, and Health prerequisites permit, Sync Now remains available during that check and joins the existing execution, requesting a sync regardless of freshness.
Already-running sync work is shared rather than duplicated.

Background requests specify an earliest start four hours after scheduling; this is not a four-hour deadline or a guarantee that Apple Health is less than four hours behind.
iOS decides whether and when to grant background time.
A granted background task attempts a sync without applying the app-open freshness skip.
Keep the app open while a foreground sync is running; navigating within PumpSync is supported.

Last Successful Sync records a completed sync, including a completion with no new records.
It does not prove that every returned record was written: per-type Health permissions and deduplication can reduce the imported count.
A failed or canceled attempt does not replace the successful timestamp.

## Source data inspection

Settings → Developer → Diagnostics → Inspect source data loads a temporary snapshot from `POST /api/v1/preview/tandem`.
Viewing or refreshing it makes no Health write and does not mutate the import ledger, sync watermark, background schedule, or sync preferences.
The app's independent foreground/background sync policy still applies; inspection does not pause or start a Health import.

Completed records stay in memory while the inspection screen survives app inactivity, background/resume, or tab changes.
Returning to the loaded screen makes no preview request merely to restore those records.
Leaving the screen's navigation lifetime or terminating the process releases the snapshot; records are not persisted to disk.
Changes to the pump credentials, backend configuration, or connection removal invalidate the retained snapshot; renewal for the same account and configuration can retain it.

Refresh Records makes a new request using the current account's sync watermark (or initial import range) and the current time, so its window can differ from the previous snapshot.
The prior snapshot remains visible during refresh and after a transient refresh failure, with its original fetch timestamp and concentration.
An interrupted initial load can restart when the app becomes active again.
This display cache never authorizes a Health import.

Records are displayed newest first; the requested range lists Newest before Oldest, while each basal interval remains start-to-end.
Collapsed insulin rows show the pump-reported amount in pump units; expanded details separately label the calculated Apple Health equivalent in IU and the concentration used.
An equivalent is a calculation, not proof of an actual Health write.
The snapshot's concentration remains fixed until a successful refresh.

## Hosted Routing

`project.yml` defines hosted API base URLs. Public documentation should describe the environment split without publishing live hosted endpoint values.

| Purpose | Scheme | Configuration | Hosted environment |
| --- | --- | --- | --- |
| Local Xcode install | `PumpSync` | `Debug` | Nonprod hosted API |
| TestFlight upload | `PumpSync Beta` | `Beta` | Nonprod hosted API |
| App Store release | `PumpSync` | `Release` | Production hosted API |

Debug and Beta use Apple's sandbox StoreKit environment. Release uses the production App Store transaction environment.

## Storage

Hosted mode uses Azure Table Storage for operational state:

- Subscription entitlements.
- Installations and installation lookups.
- Sync attempts.
- Rate-limit buckets.
- App Store notification idempotency.
- Renewable device sessions: refresh-token verifiers, device public keys, counters, expiries, and revocation state.
- Encrypted App Attest receipts and categorical fraud-risk outcomes for active hosted keys. They are deleted on an applicable data-deletion request and automatically no later than 30 days after the key becomes inactive.
- Redacted audit/data-deletion events.

Self-host and demo mode use SQLite by default. Self-host users are responsible for backing up and protecting their SQLite database and TLS/reverse-proxy credentials.


## Preview-capable release boundary

This documents the new local candidate contract; rollout and actual-device acceptance are pending. Every downloaded batch requires server-derived `dataSourceMode` (`tandemSource` or `syntheticDemo`). Capabilities advertise `supportsImportPreview`. Missing, unknown, contradictory, or stale provenance is blocked, never inferred from an endpoint URL. A custom backend can misrepresent its source; provenance is not independent clinical attestation.

`POST /api/v1/preview/tandem` accepts the existing sync request fields, requires normal session/access checks, shares the aggregate download rate limit, and reuses normalization without claiming a client Health commit. Synthetic `POST /api/v1/sync/tandem` returns HTTP 409 `synthetic_preview_only` without samples, including for legacy clients. Unsupported servers require upgrade, with no preview-to-sync fallback.

Settings → Developer → Diagnostics → Inspect source data provides optional inspection through the current real connection; see [source data inspection](Architecture#source-data-inspection) for its retention, refresh, and Apple Health boundaries. The dedicated Sample Preview feature is removed; any replacement demonstration mode requires the approval process in [App Review access plan](App-Review-Access-Plan). Legitimate manual and automatic imports retain their guarded Health adapter.

Deploy the protected demo image first, drain every old serving replica, then deploy provenance-capable real backends before distributing the new app. Use an immutable released commit SHA; verify authentication, capabilities, preview provenance, and synthetic legacy rejection. Rollback must retain synthetic-import protection. The minimum compatible backend release is the release tag selected for this contract; no numeric version is assigned yet.
