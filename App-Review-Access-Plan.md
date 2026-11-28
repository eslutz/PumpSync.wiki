# App Review access plan

> **Historical reference.** This page describes the former server-backed architecture. The hosted service has been retired and the current app connects directly to Tandem. See [Architecture](Architecture) for the current client.

Updated 2026-10-12. The dedicated Sample Preview experience is removed from the client source. No replacement demonstration mode is approved or implemented, and no request has been sent to Apple as part of this change.

## Current decision

Review should exercise PumpSync's ordinary connection, pump-account setup, concentration, sync, progress, recovery, and diagnostics screens.
The app no longer has a separate Sample Preview account form, session, or Settings entry point.
Real-data inspection remains an optional read-only tool at Settings → Developer → Diagnostics → Inspect source data; it is not a required sync step or a replacement for reviewing actual imports.
The existing synthetic backend is not a shipped reviewer-access arrangement, and its availability does not establish Apple's approval.
Removing the client feature does not stop or redeploy that backend.
Synthetic and unverified batches remain blocked from real HealthKit writes and import-success state.

## Apple requirements

[Guideline 2.1(a)](https://developer.apple.com/app-store/review/guidelines/#app-completeness) requires complete review access and prior Apple approval when a built-in demonstration mode substitutes for account access because of legal or security obligations.
[Apple's complete-review guidance](https://developer.apple.com/help/app-review/before-submitting-for-review/complete-review) says a demonstration mode should show the app's full features and functionality using demonstration data.
[Guideline 5.1.3(ii)](https://developer.apple.com/app-store/review/guidelines/#health-and-health-research) prohibits false or inaccurate HealthKit writes.
An app-review video, a working synthetic backend, an advisory appointment, or a successful TestFlight build does not by itself grant approval for a proposed demonstration arrangement.

## Request and record approval before implementing a replacement

Apple does not publish a universal self-service “approve demonstration mode” API or a guaranteed approval timetable.
The steps below are PumpSync's process for obtaining written confirmation through Apple's review/support channels, not a claim that each channel automatically grants approval.

1. Prepare an access brief with the app name and bundle identifier, proposed release/version, normal user workflow, external Tandem account dependency, and why supplying a personal pump account would expose sensitive credentials or health records.
   Explain the specific privacy/security constraint; do not describe simple inconvenience as a legal obligation.
2. Describe the proposed integrated demonstration mode before building it: how reviewers enter and exit it, which ordinary screens and processing paths it exercises, how demonstration state is isolated, and how synthetic records are kept out of the real Health store.
   State plainly that simulated import completion cannot establish actual HealthKit writes.
   Include subscription purchase/restore review through Apple's sandbox and the proposed coverage for automatic/background sync.
3. Prepare supporting material: annotated normal-flow screenshots, a coverage table identifying real versus simulated boundaries, and a privacy-scrubbed video of legitimate pump records importing on a physical iPhone with the result visible in Apple Health.
   List any functionality that cannot be exercised hands-on with demonstration data and ask what additional access or evidence Apple requires.
4. Before the first submission, use [Apple Developer's App Store contact route](https://developer.apple.com/contact/app-store/) and select the available App Review/access topic after signing in.
   Explicitly ask for prior approval under 2.1(a), identify PumpSync, and attach the brief if the form permits attachments.
   If no appropriate topic or attachment route is available, ask Apple Developer Support to route the request to App Review.
   An optional [one-on-one App Review appointment](https://developer.apple.com/help/app-review/before-submitting-for-review/app-review-appointment) can clarify the arrangement; ask the representative how to obtain written confirmation, rather than treating the appointment as approval. Apple explicitly states that appointments cannot preapprove apps or features.
5. If an App Review conversation already exists for a submission, use App Store Connect → Apps → PumpSync → App Review to open Apple's message and choose Reply to App Review.
   Provide the same brief and request an explicit response about the proposed demonstration mode and the unexercised HealthKit boundary.
   See [contact App Review for help with a submission](https://developer.apple.com/help/app-review/after-submitting-for-review/contact-app-review).
6. Record Apple's written answer, case/submission identifier, date, scope, conditions, and the exact design/version it covers in the private release record.
   Public documentation should contain only a sanitized decision summary, not credentials or private correspondence.
   Silence, generic advice, and acknowledgment of receipt leave this gate pending.
7. Implement only the agreed design, test the normal user flow plus sample isolation, and obtain the required physical-device and subscription evidence.
   If the design or covered functionality changes materially, ask whether the prior agreement still applies.
8. In the candidate version's App Review Information, provide exact entry/exit steps, explain demonstration limitations, attach the agreed evidence, reference the approval/case, and provide any authorized accounts Apple requested.
   Re-test the supplied access immediately before submission and keep required services available during review.
   Do not use personal credentials, a hidden authentication/subscription bypass, or synthetic Health writes to satisfy access.

## Draft request

> We are requesting prior approval under guideline 2.1(a) for an integrated demonstration mode in PumpSync. The normal app requires a user's Tandem pump account and imports that user's insulin/carbohydrate records into Apple Health. Providing a personal account would disclose sensitive credentials and health records. Our proposed mode would use the ordinary setup, account, concentration, Sync, progress, recovery, and diagnostics screens with isolated demonstration data. It would not write synthetic records to HealthKit or represent simulated completion as a real Health import. We can provide a privacy-scrubbed physical-iPhone video and validation evidence of legitimate Health imports, and normal sandbox subscription purchase/restore access. Please confirm whether this arrangement is acceptable and specify any additional hands-on access or evidence required, particularly for the HealthKit and background-sync boundaries.

## Release gate

Prior demonstration-mode approval: **pending; request not sent**.
Replacement demonstration mode: **not implemented**.
Complete reviewer-access arrangement: **unresolved until Apple's response or another authorized full-access arrangement is verified**.
The current source changes do not assert App Store readiness or authorize submission.
