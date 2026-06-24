# Getting Started

This page is for contributors setting up PumpSync locally. PumpSync has two code repositories:

- [`eslutz/PumpSync`](https://github.com/eslutz/PumpSync): iOS app, App Store/TestFlight metadata, screenshots, app legal docs, and iOS CI.
- [`eslutz/PumpSync-Backend`](https://github.com/eslutz/PumpSync-Backend): ASP.NET Core backend API, Docker/Compose self-hosting, Azure Container Apps infrastructure, backend workflows, data deletion tooling, and hosted/demo operations.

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

In the current maintainer workstation, the backend checkout may still be named `PumpSync.demo`; treat that directory as the `PumpSync-Backend` repository when its remote is `https://github.com/eslutz/PumpSync-Backend.git`.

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

Run the API directly:

```sh
ASPNETCORE_URLS=http://localhost:8080 dotnet run --project src/PumpSync.Api/PumpSync.Api.csproj
curl http://localhost:8080/api/v1/capabilities
curl http://localhost:8080/health
```

Run the synthetic demo container:

```sh
cp .env.example .env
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
- [[Self-Hosting and Demo|Self-Hosting-and-Demo]]
- [`PumpSync/README.md`](https://github.com/eslutz/PumpSync/blob/main/README.md)
- [`PumpSync-Backend/README.md`](https://github.com/eslutz/PumpSync-Backend/blob/main/README.md)
