# Self-Hosting and Demo

PumpSync supports real self-hosting for users with Tandem accounts and a synthetic demo mode for reviewers or testers without Tandem accounts. This page is the end-to-end walkthrough for both; the backend repository's [`docs/docker-self-host.md`](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/docker-self-host.md) and [`docs/synthetic-demo.md`](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/synthetic-demo.md) are the repo-local quickstarts these steps stay in sync with.

## Try the Demo (no server, no Tandem account)

The hosted demo returns deterministic synthetic insulin and carbohydrate data. It never contacts Tandem, only accepts the demo credentials below, and identifies itself to the app as a demo service.

1. Install PumpSync and open **Settings**.
2. In **Connection**, set the connection mode to **Self-hosted**.
3. Enter the server URL exactly, including `/api`:

   ```text
   https://demo.pumpsync.ericslutz.dev/api
   ```

4. Tap **Connect**. The status should read that you are connected to a **demo service**.
5. Open **Settings → Tandem Account** and enter the demo credentials, then tap **Save Credentials**:

   ```text
   Username: demo@pumpsync.app
   Password: PumpSyncDemo123!
   Region: United States
   ```

6. Open **Settings → Apple Health** and allow insulin and carbohydrate write access.
7. Go to the **Sync** tab, optionally pick a history range (past 2 / 7 / 14 days), and tap **Start Initial Sync**.

The demo writes synthetic samples (three meals a day with matching boluses, attributed to device `demo-tandem-pump`) into the real Apple Health store of the device — use a test device, or delete the samples from Apple Health afterward.

## Self-Host Your Own Backend

This mode is for users with real Tandem accounts who want to run their own PumpSync-compatible backend. You need Docker, and — to reach the server from a physical iPhone — a TLS-terminating reverse proxy.

### 1. Run the server

Using the published image (no build needed; it is public on GitHub Container Registry):

```sh
mkdir pumpsync && cd pumpsync
curl -fsSLO https://raw.githubusercontent.com/eslutz/PumpSync-Backend/main/.env.example
cp .env.example .env
sed -i.bak 's/^PumpSync__DataSourceMode=.*/PumpSync__DataSourceMode=TandemSource/' .env
sed -i.bak "s#^PumpSync__ServiceTokenSigningKey=.*#PumpSync__ServiceTokenSigningKey=$(openssl rand -base64 32)#" .env
rm .env.bak
mkdir -p data
docker run --detach --name pumpsync-backend \
  --publish 127.0.0.1:8080:8080 \
  --env-file .env \
  --volume "$PWD/data:/data" \
  --restart unless-stopped \
  ghcr.io/eslutz/pumpsync-backend-self-hosted:latest
```

Or build from source with Docker Compose:

```sh
git clone https://github.com/eslutz/PumpSync-Backend.git && cd PumpSync-Backend
cp .env.example .env
sed -i.bak 's/^PumpSync__DataSourceMode=.*/PumpSync__DataSourceMode=TandemSource/' .env
sed -i.bak "s#^PumpSync__ServiceTokenSigningKey=.*#PumpSync__ServiceTokenSigningKey=$(openssl rand -base64 32)#" .env
rm .env.bak
docker compose up --build -d
```

Two things both paths do, and why:

- The **`DataSourceMode` change** switches off the demo data source that `.env.example` ships with — without it, your real Tandem credentials would be rejected and only demo data would exist.
- The **signing key step** replaces a well-known placeholder with a real random secret. The backend refuses to start with the placeholder.

### 2. Verify it

```sh
curl http://localhost:8080/api/v1/capabilities
curl http://localhost:8080/health
```

The capabilities response should include `"serviceMode":"selfHosted"` and `"dataSourceMode":"tandemSource"`. The backend also logs its active mode in its first startup lines (`docker logs pumpsync-backend`), and warns if demo mode is still on.

### 3. Expose it safely (physical iPhone)

The container serves plain HTTP and is bound to loopback on purpose — in self-hosted mode it issues app sessions without authentication, so it must never be directly reachable over plain HTTP from other machines.

- **iOS Simulator on the same machine:** nothing more to do; use `http://localhost:8080/api` in the app.
- **Physical iPhone:** put a TLS-terminating reverse proxy (Caddy, nginx, Traefik) in front of `127.0.0.1:8080` and use `https://your-host.example/api`. The app refuses plain `http://` for anything other than loopback, so there is no insecure remote option to misconfigure.

If your reverse proxy appends the real client IP to `X-Forwarded-For`, you may set `PumpSync__TrustForwardedHeaders=true` in `.env` so rate limiting keys on real client addresses. Leave it unset otherwise.

### 4. Connect the app

1. **Settings → Connection**: set the mode to **Self-hosted**, enter the server URL (including `/api`), tap **Connect**. The app creates a 12-hour session token automatically and renews it as needed.
2. **Settings → Tandem Account**: enter your real Tandem username, password, and region, then **Save Credentials**. The backend validates them against Tandem Source and never stores them — they live only in your device's Keychain.
3. **Settings → Apple Health**: allow insulin and carbohydrate write access.
4. **Sync** tab: pick the initial history range and tap **Start Initial Sync**. Tandem Source retains roughly 14 days of history, so that is the maximum lookback.

### Maintenance

- **Persistence:** operational state (never credentials, tokens, or health samples) lives in `data/pumpsync.db`. Back it up before host or volume changes.
- **Permissions:** the container runs as non-root UID `1654`; on Linux, `./data` must be writable by that UID (`chown 1654:1654 data`).
- **Upgrades:** stop the container, back up `data/pumpsync.db`, pull the new image (or `git pull` for source builds), start again, and re-run the capabilities smoke test. The image is republished on every backend change that lands on `main`.
- **Key rotation:** changing `PumpSync__ServiceTokenSigningKey` invalidates outstanding app sessions; the app reconnects on its next use.
- **Data deletion:** the backend repo's [`docs/data-deletion.md`](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/data-deletion.md) covers removing an installation's rows from your SQLite database.

## Run the Demo Locally

`.env.example` is already configured for demo mode — only the signing key needs replacing:

```sh
cp .env.example .env
sed -i.bak "s#^PumpSync__ServiceTokenSigningKey=.*#PumpSync__ServiceTokenSigningKey=$(openssl rand -base64 32)#" .env
rm .env.bak
docker compose up --build
curl http://localhost:8080/api/v1/capabilities
```

Expect `"dataSourceMode":"syntheticDemo"`. Connect from the iOS Simulator with `http://localhost:8080/api` and the demo credentials above.

## Troubleshooting

- **Container exits immediately:** the signing key is still the placeholder, or `./data` is not writable by UID 1654. Check `docker logs`.
- **App says the URL is invalid:** self-hosted URLs must be `https://` unless the host is loopback (`localhost`, `127.0.0.1`, `::1`), and should end in `/api`.
- **Real Tandem credentials rejected:** the backend is still in demo mode — the startup log and `/api/v1/capabilities` (`dataSourceMode`) both show this.
- **"Sync limit reached":** the backend rate-limits sync/validate to 12 per hour per user; wait and retry.
- **"Re-save your Tandem account credentials":** Tandem rejected the stored password (for example after you changed it on tandemdiabetes.com); re-enter it under Settings → Tandem Account.
