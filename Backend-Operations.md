# Backend Operations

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

Renewable authentication uses protocol 2 exclusively. PumpSync-hosted mode enrolls with App Attest, self-hosted mode enrolls with a Secure Enclave P-256 key, and both modes rotate device-bound refresh credentials. Exact configuration, Key Vault bootstrap, Application Insights queries, and deployment checks live in the backend repository's [`docs/authentication-operations.md`](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/authentication-operations.md).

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
