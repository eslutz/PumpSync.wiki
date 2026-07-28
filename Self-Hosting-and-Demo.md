# Self-Hosting and Demo

PumpSync supports real self-hosting for users with Tandem accounts and synthetic demo mode for reviewers or testers without Tandem accounts.

## Docker Self-Host Quickstart

Self-hosting defaults:

- `PumpSync__BackendMode=SelfHosted`
- `PumpSync__DataSourceMode=TandemSource`
- `PumpSync__StorageProvider=Sqlite`
- `SqliteStorage__DatabasePath=/data/pumpsync.db`
- API listens on port `8080`

Build locally with Docker Compose:

```sh
cp .env.example .env
sed -i.bak 's/^PumpSync__DataSourceMode=.*/PumpSync__DataSourceMode=TandemSource/' .env
sed -i.bak "s#^PumpSync__ServiceTokenSigningKey=.*#PumpSync__ServiceTokenSigningKey=$(openssl rand -base64 32)#" .env
rm .env.bak
docker compose up --build
```

The signing key step above replaces the placeholder from `.env.example` with a real random secret — the backend rejects the placeholder value at first use, and everyone who skipped that step would otherwise share the same well-known key.

Smoke test:

```sh
curl http://localhost:8080/api/v1/capabilities
```

In the PumpSync app, enter:

```text
http://localhost:8080/api
```

For a remote Docker host, use the HTTPS URL for that host and include `/api` unless the reverse proxy intentionally maps the API at the domain root.

## Public Self-Host Image

The published self-host image is:

```text
ghcr.io/eslutz/pumpsync-backend-self-hosted:latest
```

That package is public in GitHub Container Registry and can be pulled without GHCR authentication. Local `docker compose up --build` remains available for users who want to build from source.

## Persistence

`docker-compose.yml` mounts local `./data` into the container at `/data`. Back up `data/pumpsync.db` before replacing the host or volume.

Self-host users must provide their own `PumpSync__ServiceTokenSigningKey` and protect the SQLite database and reverse-proxy TLS private key.

The container runs as a non-root user and serves plain HTTP; it does not terminate TLS itself. The PumpSync app requires `https://` for any self-hosted URL other than `localhost`/`127.0.0.1`, so any deployment reachable outside the host machine needs a TLS-terminating reverse proxy (Caddy, nginx, Traefik) in front of it. See `docs/docker-self-host.md` in the backend repository for the exact non-root data-directory permission fix if upgrading an existing self-host deployment.

## Real Tandem Credentials

Tandem credentials are entered in the PumpSync app. The backend receives them only for the validate or sync request and does not persist them.

## Synthetic Demo and App Review

Synthetic demo is a backend mode, not a separate implementation.

Demo settings:

- `PumpSync__BackendMode=SelfHosted`
- `PumpSync__DataSourceMode=SyntheticDemo`
- `PumpSync__StorageProvider=Sqlite`

The Tandem authenticator accepts configured demo credentials and the event client returns deterministic synthetic insulin and carbohydrate samples. No Tandem network calls are made.

Hosted demo app backend URL:

```text
https://demo.pumpsync.ericslutz.dev/api
```

Demo Tandem credentials:

```text
Username: demo@pumpsync.app
Password: PumpSyncDemo123!
Region: us
```

The user is responsible for entering the documented URL exactly. Omitting `/api` changes the route PumpSync calls.

Run a local demo container:

```sh
cp .env.example .env
docker compose up --build
curl http://localhost:8080/api/v1/capabilities
```
