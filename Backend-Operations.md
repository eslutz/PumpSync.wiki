# Backend Operations

> **Historical reference.** This page describes the former server-backed architecture. The hosted service has been retired and the current app connects directly to Tandem. See [Architecture](Architecture) for the current client.

PumpSync.backend runs the same ASP.NET Core container image for hosted service and self-host/demo distribution, with different configuration.

## Hosted Mode

Hosted PumpSync runs on Azure Container Apps with Azure Table Storage.

- `PumpSync__BackendMode=Hosted`
- `PumpSync__DataSourceMode=TandemSource`
- `PumpSync__StorageProvider=AzureTableStorage`
- Azure Container Apps scale minimum: `0`
- Public app base URL includes `/api`
- App Store Server Notification URL is `/api/v1/app-store/notifications`

## Infrastructure

`infra/bicep/main.subscription.bicep` creates or updates:

- Resource group.
- Azure Container Apps managed environment.
- Backend container app (with HTTP liveness/readiness probes against `/health`).
- User-assigned managed identity.
- Key Vault.
- Application Insights and Log Analytics.
- Storage account and Table Storage tables.
- Optional managed identity role assignments.

An App Configuration store from an earlier iteration is no longer part of the template; nothing reads or writes it, so any live instance can be deleted.

Build the templates:

```sh
az bicep build --file infra/bicep/main.bicep
az bicep build --file infra/bicep/main.subscription.bicep
```

Deploy with the GitHub `Deploy Backend` workflow. The workflow restores, builds, tests, builds and pushes the Docker image to GitHub Container Registry, deploys Bicep with that image, runs smoke tests, and prints the hosted API base URL and App Store Server Notification URL.

Renewable authentication uses protocol 3 exclusively beginning with Build 7. PumpSync-hosted mode validates request-bound App Attest enrollment, stores the locally validated receipt encrypted, and fails closed when proof or local receipt validation does not pass. The backend may submit stored receipts to Apple's optional risk exchange; that exchange is currently disabled and remains observe-only when enabled, so an exchange outage or non-blocking Apple response does not reject an otherwise valid enrollment. Self-hosted mode enrolls with a Secure Enclave P-256 key and has no Apple dependency; both modes rotate device-bound refresh credentials. Exact configuration, encryption-key bootstrap, receipt-retention cleanup, Application Insights queries, and deployment checks live in the backend repository's [`docs/authentication-operations.md`](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/authentication-operations.md).

Protocol 3 hosted deployment order is strict: deploy and validate the compatible nonproduction backend first, then distribute Build 7. Confirm `/api/v1/capabilities` reports session protocol `3`, complete new-key enrollment and renewal on a physical device, verify receipt assessment and cleanup telemetry without logging receipt or key material, and only then repeat the sequence for production. Do not promote an app build that can silently downgrade hosted access when protocol 3 is unavailable.

## Image Registry Policy

| Image use | Registry | Visibility | Notes |
| --- | --- | --- | --- |
| Hosted production/nonprod API | GitHub Container Registry | Private | `ghcr.io/eslutz/pumpsync-backend`. Nonprod publishes SHA + `nonprod-latest`; a production workflow run from a matching stable Git tag also publishes the numeric SemVer tag, `prod-latest`, and `latest`. |
| Self-host/demo distribution image | GitHub Container Registry | Public | `ghcr.io/eslutz/pumpsync-backend-self-hosted`. Every `main` build publishes its SHA; a matching stable Git tag also publishes the numeric SemVer tag and moves `latest`. Used by Docker self-hosters and the demo Container App. |

The iOS app does not choose a registry. It only stores a backend base URL.

## Hosted Environment Validation

Public docs intentionally avoid listing live hosted backend endpoint values. Use the `Deploy Backend` workflow output, Azure Container Apps configuration, or trusted operator notes to retrieve the current hosted base URL.

Container Apps run the commit-SHA image tag printed by the deploy workflow, not a floating or numeric alias. See [[Versioning and Releases|Versioning-and-Releases]] for the component version contract.

Smoke test:

```sh
curl --fail <hosted-api-base-url>/v1/capabilities
curl --silent --output /tmp/status.json --write-out '%{http_code}' <hosted-api-base-url>/v1/status
```

The unauthenticated status call should return `401`.

## Hosted Synthetic Demo

Hosted demo API base URL:

```text
https://demo.pumpsync.ericslutz.dev/api
```

Current demo Container App recorded in backend docs:

```text
ca-pumpsync-demo-api
```

The demo image recorded in backend deployment output must be an immutable released commit-SHA reference:

```text
ghcr.io/eslutz/pumpsync-backend-self-hosted:<released-commit-sha>
```

The demo Container App pulls the public self-host/demo GHCR image without registry credentials and is redeployed explicitly for each stable backend release.

## Private GHCR Pull Token

Hosted Container Apps pulls from private GitHub Container Registry with a classic GitHub token that has only `read:packages`.

Do not grant:

- `repo`
- `write:packages`
- `delete:packages`

The runtime token is stored in Key Vault as `GitHubContainerRegistry--PullToken` and exposed to Container Apps through a Key Vault-backed secret named `ghcr-pull-token`.

## Data Deletion Tooling

`tools/PumpSync.DataDeletionRequest` is the operator CLI for hosted and self-host data deletion requests. For the build/dry-run/execute commands, see the backend repo's [`docs/data-deletion.md`](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/data-deletion.md).

Hosted deletion includes the encrypted App Attest receipt and categorical risk outcome associated with the deleted key. Independently of a request, retention cleanup must remove both no later than 30 days after the key becomes inactive. Self-host storage has neither record because self-hosted authentication never uses App Attest.


## Preview-capable release boundary

This documents the new local candidate contract; rollout and actual-device acceptance are pending. Every downloaded batch requires server-derived `dataSourceMode` (`tandemSource` or `syntheticDemo`). Capabilities advertise `supportsImportPreview`. Missing, unknown, contradictory, or stale provenance is blocked, never inferred from an endpoint URL. A custom backend can misrepresent its source; provenance is not independent clinical attestation.

`POST /api/v1/preview/tandem` accepts the existing sync request fields, requires normal session/access checks, shares the aggregate download rate limit, and reuses normalization without claiming a client Health commit. Synthetic `POST /api/v1/sync/tandem` returns HTTP 409 `synthetic_preview_only` without samples, including for legacy clients. Unsupported servers require upgrade, with no preview-to-sync fallback.

Settings → Developer → Diagnostics → Inspect source data provides optional inspection through the current real connection; see [source data inspection](Architecture#source-data-inspection) for its retention, refresh, and Apple Health boundaries. The dedicated Sample Preview feature is removed; any replacement demonstration mode requires the approval process in [App Review access plan](App-Review-Access-Plan). Legitimate manual and automatic imports retain their guarded Health adapter.

Deploy the protected demo image first, drain every old serving replica, then deploy provenance-capable real backends before distributing the new app. Use an immutable released commit SHA; verify authentication, capabilities, preview provenance, and synthetic legacy rejection. Rollback must retain synthetic-import protection. The minimum compatible backend release is the release tag selected for this contract; no numeric version is assigned yet.

## Correlating app and backend activity

Updated iOS support bundles connect an owned sync operation to its individual HTTP requests and the backend's distributed traces.
The Application Insights 3.x backend is deployed to hosted nonproduction, with a successful deployment and live ingestion verification on November 4, 2026.
Synthetic requests verified request correlation, log scopes, and health-probe filtering; a subsequent successful app sync verified correlated Tandem dependencies with sanitized URLs and metadata.
The observed samples establish nonproduction behavior; production, the separate demo deployment, and self-hosted installations require their own verification.
Exact deployed revisions, CI/deployment links, counts, and the Azure exporter's dependency-name behavior are recorded in the [backend deployment and live verification record](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/backend-observability.md#nonproduction-deployment-and-live-verification-on-november-4-2026).
Each transmission has a distinct request reference, including retries; recovery and download requests share the owning operation UUID.
The trigger reports the client's claimed `background`, `appOpen`, or `manual` context and is diagnostic metadata only.
Azure proves server receipt and completion; the app proves its execution context and Health import outcome.
A coalesced recovery request keeps its creating task's diagnostic context, and its bounded request history is copied into joining sync attempts.
For recovery started before an owned sync, use the copied request references to find the associated Azure traces.
Older clients remain supported, but historical requests cannot acquire the new metadata retroactively.

Expected first-use rate-limit bucket misses now return empty successful queries instead of dependency 404s.
Entitlement enforcement emits categorical allowed/denied decisions without transaction receipts, account identifiers, or exact expiration dates.
These decisions distinguish missing, expired, revoked, and inactive records from storage faults; session refresh remains separate from subscription access and sync completion.
See the [backend observability reference](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/backend-observability.md) for exact fields, categories, retention limits, and operational queries.
