# Getting Started

This page is for contributors setting up PumpSync locally. PumpSync has two code repositories:

- [`eslutz/PumpSync`](https://github.com/eslutz/PumpSync): iOS app, App Store/TestFlight metadata, screenshots, app legal docs, and iOS CI.
- [`eslutz/PumpSync-Backend`](https://github.com/eslutz/PumpSync-Backend): PumpSync.backend source repository for the ASP.NET Core backend API, Docker/Compose self-hosting, Azure Container Apps infrastructure, backend workflows, data deletion tooling, and hosted/demo operations.

## Requirements

For the iOS app:

- macOS with a current Xcode install that supports the iOS 26.0 deployment target.
- Xcode command line tools selected with `xcode-select`.
- XcodeGen installed locally.

For the backend:

- The .NET SDK version pinned by `global.json`.
- Docker for container/self-host validation.
- Azure CLI and Bicep for hosted infrastructure validation.

Install XcodeGen once:

```sh
brew install xcodegen
```

## Clone the Repositories

```sh
git clone https://github.com/eslutz/PumpSync.git
git clone https://github.com/eslutz/PumpSync-Backend.git
```

On maintainer workstations, use `PumpSync.backend` as the local backend checkout name. If an older local checkout still uses the previous demo-era directory name, rename it after confirming its remote is `https://github.com/eslutz/PumpSync-Backend.git`.

## iOS App Setup

From the iOS repository:

```sh
xcodegen generate
xcodebuild -list -project PumpSync.xcodeproj
xcodebuild test -project PumpSync.xcodeproj -scheme PumpSync -destination 'platform=iOS Simulator,name=iPhone 17,OS=latest'
```

`project.yml` is the XcodeGen source of truth for schemes, configurations, build settings, entitlements, and generated project files. Do not hand-edit generated Xcode project or scheme files unless XcodeGen cannot represent a setting.

Run `xcodegen generate` after adding, deleting, or renaming source/resource files or changing project settings.

## Backend Setup

From the backend repository:

```sh
dotnet restore PumpSync.Backend.slnx
dotnet build PumpSync.Backend.slnx
dotnet test PumpSync.Backend.slnx
```

Run the API directly (a bare `dotnet run` fails startup validation — the signing key is required and the default `Hosted` mode expects Azure storage):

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

Run the synthetic demo container (the placeholder signing key in `.env.example` must be replaced — the backend refuses to start with it):

```sh
cp .env.example .env
sed -i.bak "s#^PumpSync__ServiceTokenSigningKey=.*#PumpSync__ServiceTokenSigningKey=$(openssl rand -base64 32)#" .env
rm .env.bak
docker compose up --build
curl http://localhost:8080/api/v1/capabilities
curl http://localhost:8080/health
```

## Backend URL Shape

PumpSync app-entered backend URLs should include `/api` unless a reverse proxy intentionally maps the backend API at the domain root. The app appends `/v1/...` endpoint paths.

Public docs intentionally avoid listing live hosted backend endpoint values. Use the iOS `project.yml` configuration when working in the app repository, and use backend deployment outputs or trusted operator notes when validating hosted environments.

| Use | Base URL |
| --- | --- |
| Local Docker/API | `http://localhost:8080/api` |
| Public demo | `https://demo.pumpsync.ericslutz.dev/api` |

## Useful Links

- [[Architecture|Architecture]]
- [[Testing and Verification|Testing-and-Verification]]
- [[Self-Hosting|Self-Hosting]]
- [[Demo Mode|Demo-Mode]]
- [`PumpSync/README.md`](https://github.com/eslutz/PumpSync/blob/main/README.md)
- [`PumpSync.backend README`](https://github.com/eslutz/PumpSync-Backend/blob/main/README.md)


## Preview-capable release boundary

This documents the new local candidate contract; rollout and actual-device acceptance are pending. Every downloaded batch requires server-derived `dataSourceMode` (`tandemSource` or `syntheticDemo`). Capabilities advertise `supportsImportPreview`. Missing, unknown, contradictory, or stale provenance is blocked, never inferred from an endpoint URL. A custom backend can misrepresent its source; provenance is not independent clinical attestation.

`POST /api/v1/preview/tandem` accepts the existing sync request fields, requires normal session/access checks, shares the aggregate download rate limit, and reuses normalization without claiming a client Health commit. Synthetic `POST /api/v1/sync/tandem` returns HTTP 409 `synthetic_preview_only` without samples, including for legacy clients. Unsupported servers require upgrade, with no preview-to-sync fallback.

Settings → Developer → Diagnostics → Inspect source data provides optional read-only inspection using the current real connection. Inspection performs no Health write, ledger, watermark, scheduler, or live preference mutation. Records are cleared on dismissal/backgrounding. The dedicated Sample Preview feature is removed; any replacement demonstration mode requires the approval process in [App Review access plan](App-Review-Access-Plan). Legitimate manual and automatic imports retain their guarded Health adapter.

Deploy the protected demo image first, drain every old serving replica, then deploy provenance-capable real backends before distributing the new app. Use an immutable released commit SHA; verify authentication, capabilities, preview provenance, and synthetic legacy rejection. Rollback must retain synthetic-import protection. The minimum compatible backend release is the release tag selected for this contract; no numeric version is assigned yet.
