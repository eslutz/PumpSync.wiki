# Demo Mode

The public demo remains available for authenticated Sample Preview. These instructions describe the new preview-capable release; deployment, authenticated physical-device acceptance, and Apple's agreement remain pending. Older synthetic-import walkthroughs must not be used.

## Sample Preview on an iPhone

1. Open **Settings → Sample Preview** without changing the live Connection or Tandem Account settings.
2. Connect to the public demo service, `https://demo.pumpsync.ericslutz.dev/api`, through normal Secure Enclave authentication.
3. Enter public demo credentials: username `demo@pumpsync.app`, password `PumpSyncDemo123!`, region United States. Validate them through the backend.
4. Keep the initial **Past 2 days** range and local **U100** concentration, or adjust these preview-only choices.
5. Download the preview. Read **Sample data — nothing is saved to Apple Health**, the downloaded-record count, effective range, and converted insulin/carbohydrate row details.
6. Close the preview. Backgrounding also cancels work and clears fetched records and transient demo credentials/tokens. Your real connection, credentials, concentration, ledger, watermark, and Health records remain intact.

No Health permission, import action, or sample deletion is required. Preview cannot demonstrate Health persistence, duplicate prevention, or hosted purchase/restore. Those require separate legitimate-data device evidence and normal hosted subscription steps. Opening Sample Preview is unavailable during a real import; automatic imports defer while it is active.

## Backend and troubleshooting

Use the backend-owned [synthetic demo quickstart](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/synthetic-demo.md) and [configuration reference](https://github.com/eslutz/PumpSync-Backend/blob/main/docs/configuration.md) for local containers. Local integration tests do not prove iPhone Secure Enclave authentication; there is no simulator software-key bypass.

Capabilities must advertise `dataSourceMode: syntheticDemo` and `supportsImportPreview: true`. Protected `POST /api/v1/preview/tandem` uses normal authentication and returns provenance-bearing records. Protected `POST /api/v1/sync/tandem` rejects synthetic deployments with HTTP 409 `synthetic_preview_only` and no samples. An older server requires upgrade; never fall back to the import endpoint.

Invalid credentials, expired sessions, unavailable services, and cancellation should produce actionable local feedback. Demo input must never contain real Tandem credentials. See [App Review access plan](App-Review-Access-Plan) for release gates and the unsent Apple arrangement proposal.
