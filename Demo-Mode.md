# Demo mode

> **Historical reference.** This page describes the former server-backed architecture. The hosted service has been retired and the current app connects directly to Tandem. See [Architecture](Architecture) for the current client.

The client’s dedicated Sample Preview feature has been removed.
There is currently no supported demonstration-mode entry point in the app.
The separately deployed synthetic backend and its synthetic-import rejection remain infrastructure/testing facilities; their existence is not an approved App Review access arrangement.
This client change does not shut down, redeploy, or change that service.

A future demonstration mode must use the ordinary app workflow, identify its sample state, isolate credentials and import history, and keep synthetic records out of Apple Health.
Implementation is deferred until the review arrangement is agreed with Apple.
See [App Review access plan](App-Review-Access-Plan) for the request process, draft brief, evidence requirements, and approval gate.

Real connected users can inspect downloaded records without importing them through Settings → Developer → Diagnostics → Inspect source data.
This diagnostic tool does not provide sample credentials, change the live configuration, or commit cached rows to HealthKit.
