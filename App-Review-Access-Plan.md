# App Review access plan

Updated 2026-10-11. Architecture and local implementation are authorized. Local candidate implementation and source review are complete; physical acceptance, deployment and Apple approval remain pending.

## Decision

Retain the existing public demo backend as a practical App Review facility.
Reviewers generally cannot exercise PumpSync's core workflow without Tandem credentials; the demo provides useful hands-on access without sharing personal credentials or health records.
A separately deployed public demo backend is not itself an Apple requirement, but it is the selected solution for PumpSync's review-access problem.
Do not remove or replace it with shipped fixtures or authentication bypasses.

Add a shared production import preview for real and synthetic records.
Downloading, conversion, presentation, and HealthKit commit become distinct operations.
Synthetic records can be inspected, but can never be committed to HealthKit or change real import state.
The preview is an explicitly disclosed product feature, not test-only behavior in the deployed app.

## Verified Apple requirements and unresolved acceptance

Apple requires full review access through an active account or a fully featured demonstration mode, with necessary backend services accessible during review.
See [Before You Submit and guideline 2.1](https://developer.apple.com/app-store/review/guidelines/#before-you-submit).

Guideline 2.1(a) specifies prior approval when substituting a built-in demonstration mode because legal or security obligations prevent providing account access.
Apple asks for video or hardware when an environment is difficult to reproduce; video alone is not a blanket exemption from meaningful hands-on access.
See [App Review preparation](https://developer.apple.com/app-store/review/#incomplete-information) and [Apple's demonstration guidance](https://developer.apple.com/videos/play/tech-talks/10885/).

Guideline 5.1.3(ii) prohibits false or inaccurate HealthKit writes.
The selected arrangement combines hands-on demo connection, credential validation, sample download and import preview with video of actual Health imports using legitimate records.
No synthetic records are written to the reviewer or customer's Health store, and no preview result claims that an import succeeded.
See [Health and Health Research](https://developer.apple.com/app-store/review/guidelines/#health-and-health-research).

Apple has not confirmed that this combination is sufficient for PumpSync.
Prepare a concrete proposal and obtain confirmation through an App Review appointment or the active submission conversation before relying on it for release.
Preparation is authorized; sending a message or submitting remains a separate user-authorized action.
If Apple requests additional access, resolve that request without adding synthetic Health writes, exposing personal credentials, or bypassing security.

## Current implementation

The local candidate implements authenticated preview, required batch provenance, capability discovery and legacy synthetic-import rejection. The app uses a shared pure planner, checks the current live context at the final Health boundary, and keeps Sample Preview in a separate in-memory session with an isolated device-proof identity. Preview cancellation, session expiry, stale failures and existing real-state preservation have automated regression coverage.

The six original UI-review fixes remain in the local baseline. Backend source review is approved; full Release tests pass, including privacy-safe Tandem logs and dependency telemetry. iOS full validation passes 290 unit and 14 UI tests with zero warnings; unsigned Beta/Release hardware builds also pass. Whole-branch review and scoped re-review are approved after fixing a padded source-mode configuration mismatch and preview privacy copy. The refreshed backend Release suite passes 302 tests; the rebuilt local synthetic container passes readiness/provenance/access smoke checks. The connected iPhone is USB-paired with Developer Mode enabled; no candidate installation or Health write has been performed. See the [candidate acceptance record](https://github.com/eslutz/PumpSync/blob/main/docs/reviews/2026-10-01-preview/acceptance.md) for exact evidence and remaining gates.

These changes are not deployed or distributed. Existing public backends and installed app releases must not be presumed protected until the protection-first rollout is verified. The user initially reported successful real-data checks on 2026-10-02, then supplied a build 33 support bundle showing repeated Tandem request failures and the last successful sync on September 28. Current real sync and candidate-specific acceptance remain unproven; retain the initial report as a user observation rather than a release pass. Subsequent upstream comparison identified the obsolete Tandem pump-log query key (`eventIds`, now `eventCodes`) as the request-contract failure. The local correction and isolated backend backport are tested; deployment and successful build 33 device recovery remain pending. Sample-preview device checks, VoiceOver and Apple's review-arrangement acceptance remain pending.

## Authentication reliability source update

The authentication/sync reliability branch adds client-owned continuity, recoverable auth commits, bounded typed recovery, one execution owner, account-owned history and bounded support-safe attempt history.
The pinned backend-to-iOS contract lane consumes actual scrubbed HTTP session responses and proves family rotation leads to an eligible test-boundary import; it preserves the strict Tandem query and synthetic-import rejection regressions.
These are source/test gates, not new reviewer access, shipped fixtures, subscription bypasses or candidate/device acceptance.
See [Architecture](Architecture), [Testing and Verification](Testing-and-Verification) and the [authentication reliability plan](Authentication-and-Sync-Reliability-Plan).

App Review acceptance still requires the existing preview arrangement, physical read-only preview checks and legitimate-record Health import evidence.
Candidate distribution, naturally granted background execution and genuine Apple hardware/service validation remain pending.
No phone installation, Health mutation, public demo change or backend deployment is part of this source task.

## Product behavior

- Sync continues to import legitimate records through the existing manual and automatic paths. Opening a preview is optional, and automatic imports do not acquire a confirmation step.
- Sync offers Preview Import for an authenticated real-data connection. The preview downloads records and shows their proposed Health values, sample type, date/time, source, concentration, and effective history window. It does not save or change import history.
- Settings offers Sample Preview as a separate navigation destination. It connects to the existing public demo service using normal Secure Enclave authentication and validates the public demo credentials through the real backend endpoint.
- Sample Preview never edits the live connection, saved Tandem credentials, Health permissions, import watermark, duplicate-prevention ledger, or concentration preference. Session tokens and entered demo credentials remain in memory; demo device-proof identity may use an explicitly separate Keychain namespace.
- Preview range and concentration selections are local to that preview. They never modify the live preferences. The initial range is Past 2 days to keep the review small.
- A shared list shows records in stable timestamp/identifier order with accessible row details. Both previews are read-only snapshots; the real preview closes back to the normal Sync action rather than committing cached records.
- Synthetic preview always says Sample data — nothing is saved to Apple Health. Real preview says Preview only — nothing has been saved to Apple Health. Counts describe downloaded records, not new imports. An empty result says No records in this range.
- Preview requires no Health write permission and requests none. Network failure, expired session, invalid credentials, and cancellation use actionable local feedback.
- Closing/backgrounding the preview cancels its task and rejects late results. Demo preview cannot start background jobs or run through app-open automatic sync.
- Entering Sample Preview is unavailable while a live import is running; it waits for no hidden cancellation or rollback. Automatic import entry points defer while Sample Preview is active and resume normal policy when it closes. Existing scheduled background requests are not replaced with demo work.

## Data and write boundaries

Add dataSourceMode to every downloaded batch, with supported values tandemSource and syntheticDemo.
Missing, unknown, or session/response-inconsistent provenance is blocked; it is never inferred to be genuine from a URL or a device-name string.
Backend provenance is derived from configured provider selection, not client request data, and preview/import share the same normalization implementation.
A user-selected custom server can still misrepresent its source: provenance enforcement is not independent attestation of clinical truth.

Add POST /api/v1/preview/tandem with the existing request fields, normal authentication, access checks, and the same aggregate download rate limit as import.
It returns records without claiming successful client import or storing payloads.
The existing POST /api/v1/sync/tandem rejects synthetic deployments with HTTP 409 and code synthetic_preview_only, returning no samples.
This protects older clients that would otherwise submit synthetic samples to Health.
Capabilities advertise supportsImportPreview; unsupported older servers produce an actionable upgrade message rather than a fallback to the import endpoint.

In the app, a pure planner produces immutable converted values using the operation's captured concentration.
The final HealthKit adapter accepts a provenance-bearing eligible batch rather than a bare sample array and checks the current session/configuration/credential revision before save.
Synthetic or unclassified batches cannot become eligible even when permissions are already granted.
Only actual confirmed Health writes update the imported ledger and real success watermark.
Keep existing stored keys, ledger digests, watermark, credentials, and real Health data; this feature requires no reset or destructive migration.

## Testing and evidence

Test doubles and synthetic UI fixtures remain in test targets or disposable external harnesses, never new shipping launch switches or security fallbacks.
Use isolated backend tests for deterministic provider behavior and recording Health writers for conversion and zero-write assertions.
Simulator evidence covers pure behavior, reachable UI, Dynamic Type, contrast, and navigation; it does not prove Secure Enclave, App Attest, spoken VoiceOver, or actual Health persistence.
On a physical iPhone, exercise Sample Preview with existing real Health write permissions granted and verify real state remains intact, then separately validate legitimate real imports, duplicate prevention, recovery, and VoiceOver.
Do not delete the app or reset its Keychain, ledger, preferences, or Health store merely to simulate a fresh installation on a personal device.

## Implementation and documentation sequence

1. Add backend provenance, protected preview access, legacy synthetic-import rejection, and their tests.
2. Add the pure app planner and the final Health write guard, then integrate every actual import entry point.
3. Add isolated demo session state and read-only preview orchestration using production networking and hardware proofs.
4. Add the shared accessible preview UI and real/demo entry points; preserve existing automatic real imports.
5. Update wiki modes/architecture/testing/review instructions, backend API/operations references, app privacy/accessibility/release material, and canonical website support/privacy copy.
6. Run full local checks, actual-device acceptance, and prepare review notes/video. Obtain Apple's arrangement confirmation before submission.
7. Roll out the demo backend protection and preview contract before exposing preview in the app. Deploy production/nonproduction real endpoints before distributing the app that requires batch provenance.

Retain public demo infrastructure throughout this work and review; no teardown is planned.
See the [implementation plan in the iOS repository](https://github.com/eslutz/PumpSync/blob/main/docs/superpowers/plans/2026-10-01-safe-import-preview.md).

## Acceptance

- Synthetic, missing, unknown, contradictory, and stale batches make zero HealthKit save calls and never advance real import state.
- Manual, app-open, system-granted background, retry, and Open PumpSync shortcut entry paths preserve this rule; no sync shortcut currently exists.
- Demo enter/validate/download/retry/exit leaves the live session configuration, credential records, concentration, imported ledger, and metadata unchanged.
- Legacy clients receive no synthetic samples from the old import endpoint after backend rollout.
- Preview requires no Health permission and makes no Health authorization request.
- Existing concentration, cancellation, coalescing, per-type permission, deduplication, and supported real import behavior pass regression tests.
- The candidate build is verified with actual device and accessibility evidence; automated passing tests are not presented as App Review approval.
- Canonical and public instructions contain no recommendation to import synthetic records into Health and delete them afterward.

Local implementation and regression checks are complete. The user authorized nonproduction and demo rollout and a new internal TestFlight build on 2026-10-02; production rollout remains pending. No Apple arrangement request or App Store submission has been made.


## Unsent arrangement request draft

PumpSync imports legitimate insulin and carbohydrate records from Tandem Source into Apple Health. Reviewers may not have a compatible pump account, and we cannot share personal credentials or health records. We propose hands-on access through the retained public demo service using ordinary Secure Enclave authentication, public demo credential validation, and the same normalization and read-only converted-record preview used for legitimate records. Synthetic records cannot be written to Apple Health; the legacy synthetic import endpoint supplies no samples. Normal hosted subscription purchase and restore remain available for review.

We will attach candidate-specific physical-iPhone video of legitimate records being imported, partial permission behavior, and repeat-sync duplicate prevention. Does this authenticated sample-preview plus legitimate-import-video arrangement satisfy guideline 2.1 for PumpSync? If not, what additional hands-on access or evidence should we provide? Please confirm any approval required for this demonstration arrangement before submission.

Draft only: not sent, booked, uploaded, or accepted by Apple. Candidate-specific steps and video must be verified before use. Reviewer sequence: open Settings → Sample Preview, connect, validate the public credentials in [Demo Mode](Demo-Mode), download Past 2 days, inspect read-only rows, retry and close; separately exercise the normal hosted subscription purchase/restore screens. Preview proves neither actual Health persistence nor hosted entitlement acceptance.

## October 2 release progress

The isolated Tandem pump-log correction (`eventIds` → `eventCodes`) is committed as `f46dc2e` and deployed to nonproduction revision `0000047`; its deployment workflow passed. Account-specific sync recovery still requires a fresh device sync and privacy-safe support bundle.

The protected demo runs backend source `d2f3180` on healthy revision `0000003`, with all old revisions drained. Its previously missing independent session master key was configured as an Azure secret. Live API verification passed normal signed enrollment, authenticated preview with `syntheticDemo` provenance, legacy import rejection (409, no samples), and unauthenticated preview rejection (401). This API check makes no Health calls and does not substitute for physical Secure Enclave acceptance. The demo must never roll back to an image permitting synthetic import.

Compatible nonproduction backend deployment passed in [run 37000644206](https://github.com/eslutz/PumpSync-Backend/actions/runs/37000644206). The iOS build 34 source passes 291 unit and 15 UI tests with no warning matches. Xcode Cloud and TestFlight availability must be recorded after the Apple session is available; device acceptance and Apple arrangement confirmation remain outstanding. Production must gain the contract before an App Store Release build is distributed.

Nonproduction is verified on healthy revision `0000048`, image source `8397225`, with 100% traffic, `tandemSource` provenance, preview capability enabled, and both protected download routes rejecting unauthenticated requests (401). The Tandem correction is included. Frontend commit `0ca6908` is pushed with build 34; its unsigned Beta device build also passed without warning/error matches. Starting Xcode Cloud is pending the user’s App Store Connect sign-in.
