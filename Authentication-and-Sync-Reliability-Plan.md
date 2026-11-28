# Authentication and sync reliability implementation plan

> **Historical reference.** This page describes the former server-backed architecture. The hosted service has been retired and the current app connects directly to Tandem. See [Architecture](Architecture) for the current client.

Current product update (2026-10-12): the dedicated Sample Preview flow is removed. Real source inspection is available only under Developer diagnostics. See [App Review access plan](App-Review-Access-Plan) for the required approval process before any replacement demonstration mode. Historical preview-specific steps below are superseded where they refer to that removed flow.

> **For agentic workers:** Use `superpowers:subagent-driven-development` or `superpowers:executing-plans` to implement the tasks below. Complete each task's regression tests and review before advancing. Source implementation is now authorized. Completed source work, independent reviews, candidate distribution and physical release acceptance are separate gates.

**Goal:** Make expired-session recovery lead reliably to an owned sync, while preserving authentication strength, verified data provenance, duplicate prevention, and existing Apple Health data.

**Architecture:** Keep protocol 3 and the backend's rotating credential families. Introduce a persistent, client-owned connection identity for import continuity, explicit recovery outcomes, recoverable auth commits, and one owner for each sync intent. Refactor the affected lifecycle boundaries rather than replacing the authentication stack.

**Tech stack:** Swift concurrency, Keychain, App Attest, Secure Enclave, StoreKit, BackgroundTasks, HealthKit; ASP.NET Core, xUnit, XCTest, Xcode Cloud.

**Spec:** The request to address the October 8 build 39 failures and examine upstream/downstream consequences, together with [Architecture](Architecture) and [Testing and Verification](Testing-and-Verification).

## Evidence and decisions

- The supplied October 8 support bundle records successful background renewals followed immediately by failed tasks, with no new sync attempt or success after October 5. Earlier Azure inspection correlated those renewals and found no Tandem sync requests. These are observed results from October 6–8, not a claim about current live activity.
- `RefreshDeviceSessionUseCase` changes `sessionFamilyId` on every successful refresh. `SyncCoordinator` captures that value before recovery and rejects the rotated value afterward. Current tests mistakenly model ordinary refresh with an unchanged family.
- Family rotation also invalidates older bearer tokens through `BackendAccessGuard`. Changing the backend to preserve the family would weaken existing behavior; do not do that.
- An interrupted subscription enrollment can leave `registeredAssertionSubmitted`. Refresh then fails locally, while later enrollment may succeed without resuming foreground bootstrap. The existing subscription callback retries only `.openSubscription` failures.
- Session/proof persistence and cancellation are additional confirmed source risks: some successful enrollments ignore persistence failures; a failed save after refresh can restore credentials already consumed by the backend. They are not separately proven causes of the supplied device failure.
- The original [Tandem upstream's October 5 empty-filter change](https://github.com/jwoglom/tconnectsync/commit/ca0bbc8cd5bdd34a8e8ae777ede0fe8980c14452) omits `eventCodes` when requesting all event types. PumpSync sends a fixed nonempty supported filter. Keep the existing query correction and normalization behavior; this auth incident does not justify adding event types or changing clinical mappings.

## Global constraints

- Preserve `/api/v1`, protocol 3 wire contracts, rotating refresh credentials, bearer-family enforcement, one-time enrollment challenges, assertion signature/counter validation, and refresh reuse detection.
- No subscription bypass, simulator authentication bypass, deployed test-only code, new Health permissions, synthetic Health writes, or deletion of existing Health data.
- Preserve Debug/Beta/Release environment mapping, device-only Keychain protection, ledger HMAC keys, Health sync identifiers, conversion rules, and history-window overlap.
- Keep nonproduction Bicep `backendMinReplicas=0`. The manual minimum-one setting is a testing override; verify it after any deployment without changing the default.
- Treat Keychain unavailability, cancellation, an uncertain server response, invalid credentials, and a replaced connection as distinct outcomes.
- A background operation requires an unexpired system-granted execution lease. Auth recovery never grants permission to start unowned background work.

## Review focus

1. Server commit immediately before cancellation, process termination, or a local storage failure must not cause blind reuse of consumed credentials.
2. Late callbacks after disconnect, account change, or backend change must not resurrect auth or alter the replacement connection.
3. A successful recovery must resume at most one eligible operation, retaining its original trigger and deadline.
4. Confirmed Health writes must remain ledgered even when cancellation or replacement prevents publishing sync success.
5. Normal renewal must preserve the history cursor and deduplication state; changing Tandem accounts must not inherit another account's cursor.

## Source completion and local validation status (October 12)

Tasks 1–6 have completed source implementation and independent scoped review, including bounded attempt diagnostics, actual backend-to-iOS session-contract tests and narrative/operations documentation.
Task 7's focused lifecycle and accessibility corrections have also passed independent scoped review.
Local validation passed the pinned cross-repository contract lane, backend Release build and all 309 backend tests, and the entire required Xcode 27.0/iOS 27.0 isolated-iPhone-SE wrapper.
The final frontend source is `aef507e9f27e9c19117c318f52705e837fdf6b89`; its full local suite recorded 405 tests: 403 passed, two documented absent-export consumers skipped and separately covered by the contract lane, and zero failures.
All five standard and five actual maximum-accessibility preview repetitions passed; separate unsigned Beta and Release generic-iOS compilation/archive checks passed, with zero compiler/build-tool warnings throughout.
Earlier failed attempts remain preserved in the local evidence; focused or partial passes were not substituted for the final complete wrapper.
Fresh complete-branch review and scoped re-review of its final Health-submission execution guard and joined-subscription correlation fixes are complete, with no remaining findings.
Signed source commits and local validation evidence are complete; source delivery is distinct from deployment and distribution.
Cloud build 40 exposed a test-only floating-point boundary error: an accessibility frame height of `43.999999999999986` failed a strict 44-point minimum comparison.
The reviewed correction permits only `1e-9` points of numerical noise, retains rejection of a 43.999-point target, and changes no production code.
Focused iPhone 16 testing and the complete local gate passed before the replacement candidate.
Xcode Cloud build 41 passed Test and Archive on the final source; Test recorded 403 passed tests, two expected skips and no reported issues across all four iOS 27 destinations.
Its internal TestFlight distribution post-action succeeded, and version 1.0.0 (41) was independently verified in the Internal Testers group with status Testing.
The deployed hosted and demo backend runtime source already matches the branch; backend changes are tests and documentation only, so no runtime rollout was required.
Physical-device/release gates remain pending, including genuine App Attest/Health acceptance and two naturally granted background attempts.

## Task 1: Separate connection continuity from rotating credentials

**Owning repository:** Frontend.

**Files:** Modify `PumpSync/Sources/Auth/BackendSessionStore.swift`, `Auth/AuthService.swift`, `Sync/ImportPlan.swift`, and the sync/preview consumers. Create `Auth/AuthConnectionState.swift`. Extend the session-store, auth, import-plan, sync, and preview tests.

**Interfaces:** Define storage-only `AuthConnectionIdentity` containing a UUID and persistent binding to canonical backend, access mode, installation, and auth purpose. Define `AuthenticatedConnection` containing the response and identity. `ImportSessionSnapshot` uses the local UUID in place of `sessionFamilyId`; its other provenance/configuration/credential checks remain.

- [x] Add regressions in which actual ordinary-refresh semantics change both token and family, but the original operation remains eligible; enrollment or explicit replacement still invalidates it.
- [x] Run those tests and capture the current failure before implementation.
- [x] Centralize session installation: verified refresh of the exact captured source preserves identity; enrollment/re-enrollment creates a new identity. Keep family/token comparison for refresh ownership and coalescing. Never obtain the local identity from network JSON.
- [x] Persist session and identity in one Keychain item, preserving existing top-level response fields and adding storage-only fields. Older decoders can ignore the additions. Migrate a readable legacy session once against the existing live configuration; a failed migration write blocks use without deleting the old data. Never confuse an unreadable Keychain with an absent item.
- [x] Verify restart, legacy migration, same-family and rotating-family refresh, replacement during download, self-hosted mode, real preview, and isolated in-memory Sample Preview. Commit the focused change after review.

**Acceptance:** Normal rotation survives import-context comparisons. Replaced backend/account/session or contradictory data provenance never becomes eligible through token refresh. Existing ledger and Health identifiers remain unchanged.

## Task 2: Make auth submission and local commit recoverable

**Owning repository:** Frontend.

**Files:** Create `Auth/AuthOperationJournal.swift` and `Auth/AuthSessionCommitter.swift`. Modify the auth/session store, install reconciliation, and device-proof provider; extend their tests.

**Interfaces:** Add a persistent auth invalidation generation, and a Keychain journal with `prepared`, `submitted`, and `responseReceived` phases. Records bind operation kind/ID, connection identity, canonical backend/mode/installation/purpose, source credential fingerprint, and applicable proof request/key. A received-response record includes the validated replacement response and intended final local proof state.

- [x] Add failure-injection tests for each persistence boundary, including restart after server success but before session/proof writes finish.
- [x] Serialize all auth state mutations, including self-hosted flows, through the committer. Before commit/replay, match operation ID, persistent invalidation generation, backend/mode/installation/purpose binding, and expected source credential fingerprint; matching only the connection UUID is insufficient. Recognize an already committed target response as an idempotent replay, not permission to overwrite a newer response.
- [x] Persist the submitted marker immediately before POST; if that write fails, do not send the request. Journal a validated response before updating session/proof records, replay commits idempotently at startup, and clear the journal last. Publish usable auth only after the durable commit succeeds. Coalesced operations wait for the current auth owner before acquiring their own lease; never hold a mutation lease while awaiting an operation that needs it to commit.
- [x] Keep confirmed responses that still belong to the current persistent binding even when a sync waiter has canceled; they may repair auth, but cannot revive its canceled sync. Respect execution deadlines and preserve the journal if completion cannot finish.
- [x] For a submitted request without a validated response, retain an explicit uncertain state. Do not assume the old refresh credential remains usable. Resolve it through fresh authenticated enrollment at the next permitted opportunity, not replay of the old request or assertion. This creates a new local connection identity.
- [x] Persist a fail-closed invalidation tombstone before acknowledging explicit disconnect or configuration replacement; invalidate in-memory ownership immediately. An authoritative persisted configuration change can also invalidate a mismatched journal on restart. If both durable writes fail, report the action incomplete, keep the current process blocked, and do not claim restart-safe disconnection: startup can only recover the last durably stored state. Reject journals belonging to a superseded persistent generation. Verify all failure points and commit after review.

**Acceptance:** A storage error cannot silently turn consumed credentials into the current connection. Restart cannot resurrect a connection after a durably completed disconnect. Transient Keychain errors defer recovery without wiping credentials, proof keys, ledger, or Health history; failed durable invalidation is visibly incomplete.

## Task 3: Consolidate typed, bounded recovery

**Owning repository:** Frontend; backend contract/security verification accompanies it.

**Files:** Create `Auth/SessionRecoveryOutcome.swift`; modify `AuthService` and `DeviceSessionProofProvider`. Extend auth/proof tests and backend enrollment/refresh integration tests.

**Interfaces:** `recoverSessionIfNeeded(policy:)` returns `SessionRecoveryOutcome`: ready with `AuthenticatedConnection` and transition (`cached`, `refreshed`, `reenrolled`), deferred with reason, requires-user-action with reason, rejected with reason, or canceled. Convenience access-token callers use this result rather than independently deciding how to repair state.

- [x] Reproduce `registeredAssertionSubmitted` across process restart and verify it requests reconciliation before attempting refresh with potentially superseded credentials.
- [x] Give pending proof/submission states explicit recovery dispositions. Reuse the existing key for fresh challenge/assertion enrollment when the backend accepts it; generate a new key only for invalid-key or explicit new-enrollment-required outcomes. Preserve the normal missing-session enrollment path.
- [x] Serialize hosted proof ownership through the entire submission/response/commit lifecycle. A canceled or timed-out Apple callback cannot release a lease belonging to a newer operation or submit a late assertion. Counter gaps are acceptable; repeated or decreasing accepted counters remain rejected.
- [x] Bound one recovery cycle to one ordinary refresh, one fresh enrollment/reconciliation, and at most one explicit fresh-key fallback. No loops, automatic purchase prompts, background StoreKit synchronization UI, or background Health prompts. Missing entitlement/network/Keychain access defers to a later owned opportunity.
- [x] Test cached and expired sessions, StoreKit updates concurrent with refresh, uncertain enrollment and refresh responses, canceled waiters, invalid keys, unavailable Apple service, valid entitlement, missing/revoked entitlement, self-hosted renewal, and explicit disconnect. Commit after review.

Apple documents reuse of attested keys and increasing assertion counters, and distinguishes temporary attestation-service failure from invalid key state. Preserve those rules rather than treating any timeout as permission to reset keys: [client integrity](https://developer.apple.com/documentation/devicecheck/establishing-your-app-s-integrity), [server validation](https://developer.apple.com/documentation/devicecheck/validating-apps-that-connect-to-your-server).

## Task 4: Resume sync through a single execution owner

**Owning repository:** Frontend.

**Files:** Create `Sync/SyncIntent.swift`; modify `AppServices`, `ForegroundRecoveryController`, `SyncCoordinator`, `BackgroundSyncScheduler`, and real-preview recovery. Extend their tests.

**Interfaces:** `SyncIntent` captures trigger (`manual`, `appOpen`, `background`), configuration/credential guards, and its foreground or granted-background lease. Use a detailed `SyncRunOutcome` distinguishing completed, blocked/deferred, canceled, context-replaced, and failed results, while preserving freshness/preview skip outcomes.

- [x] Add an end-to-end coordinator regression: expired access token → changed family → Tandem download → guarded confirmed Health save → completion. Add a foreground-bootstrap regression where StoreKit recovery finishes after the initial bootstrap returned.
- [x] Replace the subscription-specific callback retry with one app-level recovery reconciliation signal. Merge it with existing auth/sync work and reevaluate freshness; preserve the original trigger rather than relabeling an automatic retry as manual.
- [x] Allow at most one replacement attempt per intent after re-enrollment, using a fresh snapshot and fresh download. Never rebind previously downloaded records to a replacement identity. Resume only if configuration/credentials still match and the execution lease is valid.
- [x] If auth succeeds after foreground cancellation or background expiration, retain durably committed auth and end that intent. The next active scene or system-granted task supplies a new owner. Notification dismissal affects presentation only; it does not release the sync owner or stop the normal button spinner.
- [x] Verify overlapping manual/app-open/background triggers coalesce, one canceled waiter preserves shared work, the final canceled waiter stops new work, and stale callbacks cannot invalidate replacement credentials. Commit after review.

**Acceptance:** Auth success produces one eligible sync or an explicit reason it cannot run. It never starts an unowned background request or duplicate import.

## Task 5: Protect downstream Health state and history ownership

**Owning repository:** Frontend.

**Files:** Modify the guarded Health adapter only where needed for the new context type; extend Health/import regression tests. Add account ownership to the existing Tandem validation record and successful-sync metadata.

**Interfaces:** Persist a storage-only Tandem account UUID with the Keychain validation record. Make validation status explicit and retain an unvalidated ownership record when validation is invalidated; the current deletion-based invalidation must not delete the account UUID. Keep the UUID for revalidation/password changes of the same username and region; replace it when account identity changes or credentials are deleted. Bind the cursor to this account UUID and canonical real backend, not to a rotating auth connection UUID.

- [x] Preserve checks immediately before Health submission and every existing provenance/permission/conversion gate. On cancellation or context replacement during submitted writes, ledger confirmed writes, but do not publish success or advance the watermark.
- [x] On an actual account/backend change, reset the active cursor and account-specific success display to the selected initial history range; retain the ledger, Health identifiers, import preferences, and all Health data. Ordinary auth renewal/re-enrollment and same-account password changes do not reset the cursor.
- [x] Legacy metadata has no durable account/backend ownership. Do not infer it from currently validated credentials: clear an unbound active cursor and use the configured initial range, preserving ledger/Health identifiers and recording the migration reason. Preserve a cursor only when an existing durable binding proves its owner. Bind new successes explicitly, and test migration before and after a credential replacement.
- [x] Test repeated imports, partial permissions, submitted-save cancellation/replacement, ledger failure, normal renewal, validation rejection followed by same-account revalidation, account/backend changes, and real preview. Sample Preview must preserve all live records byte for byte and make zero Health calls.
- [x] Commit after review, with explicit evidence that no dedup namespace or Health sync identifier changed.

## Task 6: Make failures visible and test the real cross-layer contract

**Owning repositories:** Frontend and backend; canonical narrative in the wiki.

**Files:** Add a frontend `SyncAttemptStore` and extend support-bundle/diagnostics tests. Extend backend `RefreshDeviceSessionUseCaseTests`, `BackendAccessGuardTests`, and `PumpSyncApiIntegrationTests`; add a contract-export helper in the backend test project and a frontend validation script.

- [x] Record every owned attempt from recovery onward with operation ID, original trigger, stage, terminal outcome/reason, duration, and available backend correlation ID. Keep successful import counts/watermarks separate. Early stale-context or proof failures must no longer leave a misleading `Last Error: None` without an attempt explanation.
- [x] Store a bounded support-safe attempt history; retain the latest 20 attempts plus active-attempt state. Interrupted attempts become interrupted on restart. Emit stage/terminal events into the existing log and show the dedicated history in support bundles so the 50-event log tail cannot hide the whole background outcome.
- [x] Never log/store secret proofs, tokens, challenges, JWS, private identifiers, credentials, raw Tandem events, or Health values. Do not let a stale attempt overwrite a replacement account's successful metadata or invalidate its credentials.
- [x] Exercise real backend use cases, serialization, rotation, bearer guard, and repository compare-and-swap in backend tests, replacing only external Apple/StoreKit verification at the test boundary. Assert changed families, rejected old bearer/refresh credentials, replay rejection, monotonic counters, and concurrent-rotation behavior for hosted and self-hosted modes.
- [x] Export scrubbed before/after response JSON from those tests. A frontend test consumes that exact export through its HTTP test boundary and completes the auth-to-import flow. Replace the same-family-only fixtures. Add `validate-session-contract.sh --backend-path <checkout>` to export to temporary artifacts and run the consumer; CI checks out the backend revision pinned in a frontend test-only manifest. No server bypass or fixture enters either deployed binary.
- [x] Retain the strict `eventCodes` Tandem regression and synthetic-sync rejection tests. Update architecture, testing, App Review acceptance notes, and backend authentication operations with the lifecycle, outcome meanings, migration/rollback limits, and required evidence. Commit independently in each owning repository after review.

## Task 7: Validate and release with distinct acceptance gates

- [x] Run focused regressions first and the new cross-repository contract lane. Every specified failure must be reproduced before its fix; keep raw failure and success evidence.
- [x] Run backend Release build and full tests: `dotnet build PumpSync.Backend.slnx --configuration Release` and `dotnet test PumpSync.Backend.slnx --configuration Release`. Run `git diff --check` in each changed repository.
- [x] Regenerate through XcodeGen if needed. Run `bash scripts/ios/validate-cloud-tests.sh` on the verified Cloud Xcode build and iOS 27 runtime, including the full suite on the isolated iPhone SE and all standard/maximum-accessibility preview repetitions. Run Beta and Release compilation/archive checks as separate configuration gates. A focused test or larger-device pass is insufficient.
- [x] Perform a fresh independent review of the complete change, concentrating on persistence transitions, cancellation ordering, all session assignments, preview callers, Health commit checks, StoreKit updates, and hosted/self-hosted compatibility. Resolve findings before a Cloud candidate.
- [x] Commit focused changes and record exact source SHAs and evidence. Start one Xcode Cloud candidate only after the local gates pass. Verify Test, Archive, and actual internal TestFlight assignment separately; do not promise Cloud success from a local pass.
- [ ] Validate the candidate on the existing physical iPhone without uninstalling or resetting its Health data: ordinary foreground sync, repeat-sync deduplication, foreground recovery after token expiry, and real-preview dismissal. Inject synthetic records/failures only into test-target doubles; no fake Health writes on this phone.
- [ ] Observe at least two naturally granted background attempts after access-token expiry with an active entitlement and the warm nonproduction backend. Review backend logs before asking the user to open the app; then correlate support-bundle task stages, real Tandem requests, and confirmed client completion. If no task is granted, record scheduling as inconclusive rather than declaring success or manufacturing a system execution.
- [ ] Include a separate controlled lost-response/cancellation/restart check using test-target persistence/network boundaries, and genuine App Attest enrollment/assertion verification on the physical candidate. Simulator tests cannot certify the Apple hardware/service boundary.
- [ ] Release acceptance requires local gates, Cloud distribution, and device evidence. Backend production deployment is outside this plan. No backend application rollout is expected: the chosen fix keeps the API unchanged; backend changes are contract/security tests and documentation.

## Rollback and operating defaults

- Record the previous frontend/backend source and serving revision before candidate distribution. Stop expanding the beta if new proof failures, credential-reuse revocations, stale contexts after ordinary refresh, duplicate Health imports, or missing terminal outcomes appear.
- Preserve the journal and migrate forward; never roll back by clearing Health data, the ledger, HMAC key, or Tandem credentials. Old clients can read completed session records, but cannot replay the new journal. A downgrade with an unresolved auth operation may require explicit reconnection and must be reported as such.
- Keep the backend's synthetic-import protection on rollback. Do not redeploy the known obsolete Tandem query contract.
- Document warm-backend testing separately from the nonproduction scale-to-zero default. Cold-start tests must verify bounded deferral and recovery; minimum one is not evidence that iOS granted or completed a background task.
- Do not claim these issues resolved until the candidate's device evidence shows recovery followed by actual sync. This plan and its source reviews do not constitute runtime acceptance.
