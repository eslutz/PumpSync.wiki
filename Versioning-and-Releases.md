# Versioning and Releases

The current release path is the free direct-client beta. Use the [direct beta acceptance instructions](https://github.com/eslutz/PumpSync/blob/main/Documentation/app-store/direct-beta.md). Verify simulator checks, signed archive, TestFlight availability, and physical-device acceptance independently.

## Historical service-backed references

The remaining material documents earlier releases and workflows.

PumpSync uses component-owned [Semantic Versioning](https://semver.org/) for the iOS app and backend. The app and backend begin at `1.0.0` but advance independently. The public website and this wiki are not versioned components.

## Version Format

Stable component versions use `MAJOR.MINOR.PATCH` with no omitted components, leading zeroes, prerelease suffix, or build metadata.

- Increment PATCH for backward-compatible fixes.
- Increment MINOR for backward-compatible functionality.
- Increment MAJOR for breaking public behavior or interfaces.

Git tags add a `v` prefix, such as `v1.0.0`. Container release tags use the numeric form, such as `1.0.0`.

The `/api/v1` route is an API compatibility generation, not the backend product version. It changes only when the HTTP contract needs a new incompatible route generation.

## iOS App

`MARKETING_VERSION` in `project.yml` is authoritative and must contain all three SemVer components. `CFBundleVersion` is a separate monotonically increasing App Store Connect build number.

Successive TestFlight candidates for one intended release keep the same marketing version and increment only the build number. For example, `1.0.0 (2)`, `1.0.0 (3)`, and `1.0.0 (4)` are different candidates for the same eventual App Store release. App Store Connect and the source commit SHA provide candidate traceability; TestFlight builds do not receive Git tags.

Build 7 is the protocol 3 migration candidate for marketing version `1.0.0`; it does not change `MARKETING_VERSION`. Deploy and validate the compatible backend before distributing the build. A Build 7 candidate is not ready for testers until nonproduction capabilities reports protocol `3`, physical-device hosted enrollment and renewal pass, self-hosted Apple independence is confirmed, and the public/App Store privacy disclosures include App Attest receipt and risk-outcome handling.

After Apple accepts the final production build, create `v1.0.0` on that build's exact source commit and publish one GitHub Release. Never move the stable tag. After `1.0.0` is public, any changed app release advances to `1.0.1`, `1.1.0`, or `2.0.0` according to the change.

### Xcode Cloud validation and internal beta

Use the manual **PumpSync Validation** workflow for routine app checks.
Use the separate manual **PumpSync Internal Beta** workflow when a new TestFlight build is intended; it retains required tests on the release candidate before distribution.
November 7 API readback confirmed Latest Release Xcode (currently 27.2) on Validation, External Beta and App Store Release; their compact test destination uses the supported iOS 27.2 runtime. The existing Internal Beta workflow requires a browser repair before use. See the frontend Cloud runbook for configuration, rollback and the temporary archive-to-internal-testing route.
These settings permit cache reuse; measured compute savings are not established.
Run the frontend's required local Cloud preflight before starting either workflow.
On November 4, 2026, the pinned local preflight passed the full 32-test UI suite and both dedicated large-text recovery checks for frontend commit `e5398dbc9c8f111b97ac3f02721203c24da52645`.
Internal Beta Build 51 was then created from `main`; creation and queue acceptance do not establish hosted test success or TestFlight availability.
Check the [Build 51 results](https://appstoreconnect.apple.com/teams/1f3fb703-e0b0-42fc-bc0b-d00a3bfdf58e/xcode-cloud/products/2E9036C0-9B68-4B35-9F7C-1867AB66EAC1/builds/46c6f0f3-e98e-4e6d-bc15-7aa7e36c2d5b/summary) for the hosted outcome.
Exact workflow settings and rollback evidence live in the frontend [Xcode Cloud runbook](https://github.com/eslutz/PumpSync/blob/main/Documentation/app-store/xcode-cloud/README.md).

## Backend and Container Images

`VersionPrefix` in `Directory.Build.props` is authoritative for backend assemblies, tools, the capabilities response, and OCI image metadata. `/api/v1/capabilities` returns the deployed component version as `serviceVersion`.

Unreleased and nonproduction images use immutable commit-SHA tags. A matching stable backend Git tag publishes the same image content under its numeric SemVer tag. The hosted and self-host/demo images carry both `org.opencontainers.image.version` and `org.opencontainers.image.revision` labels.

Container Apps deploy immutable SHA tags or digests even when a human-readable SemVer alias exists. `latest`, `prod-latest`, and `nonprod-latest` are convenience pointers and are never deployment evidence. `latest` moves only for a stable release; unreleased `main` builds do not change it.

The backend `v1.0.0` tag and GitHub Release may be created before or after the app's `v1.0.0` because the components have independent release schedules. A released Git tag or container SemVer tag must never be repointed at different content.

## Release Verification

Before creating a stable tag, verify the worktree is clean, `HEAD` matches its upstream, and the tag is absent locally and remotely. Run the component's complete tests and release checks, then record the source commit, build number where applicable, container digest, and deployed image revision in the release evidence.

If a release candidate changes before production acceptance, keep the intended SemVer version and create a new TestFlight build or backend SHA artifact. Create the stable tag only when that component's production artifact is final.

## Hosted purchase environment and review gates

The iOS client routes StoreKit-verified sandbox entitlements to the fixed nonproduction service and production entitlements to production, including purchases made during review of a Release archive. A persisted environment and backend-bound session govern relaunch and background recovery. Missing bindings require foreground recovery; self-hosted connections remain independent. Each backend continues to enforce its own App Store environment and the existing `/api/v1` contract.

Exact frontend configuration and isolation behavior are documented in the [hosted routing reference](https://github.com/eslutz/PumpSync/blob/main/Documentation/app-store/hosted-environment-routing.md). Routing implementation is not production deployment or review-readiness evidence. For a sandbox-only external beta, verify the sandbox deployment revision, readiness, notifications, pinned frontend preflight, and physical-device behavior before distribution. Production ingress, TLS, DNS, strict production purchases, monitoring, and rollback are additional gates for the later App Store release. Reviewer access remains a separate required gate; obtain the accepted access arrangement before submitting either review.

The first external beta uses the existing invite-only group; keep its public link disabled. Support-operated deletion continues through the published email request flow. Deletion recovery, shared-entitlement safety, and retention must be validated with synthetic data before the updated deletion implementation is deployed.
