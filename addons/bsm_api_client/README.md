# Bedrock Server Manager API for Minecraft

Reusable Bedrock scripting client for Bedrock Server Manager.

Generated against the canonical BSM OpenAPI from backend **dev**. The pack exposes **165 HTTP operations** plus the native BSM WebSocket through a cross-addon ScriptEvent bus.

## BDS requirements
Enable Beta APIs and add `@minecraft/server-net` to `config/default/permissions.json`.

## Configuration
`variables.json`: `bsmApiUrl` (and optional `bsmApiWsUrl`).

Create a named integration token in BSM's account security settings, then set the complete bearer header in BDS `secrets.json`:

```json
{
  "bsmApiAuthorization": "Bearer bsm_it_REPLACE_WITH_INTEGRATION_TOKEN"
}
```

The `Bearer ` prefix is required because Bedrock resolves the opaque SecretString only when sending a header. The token is never converted to JavaScript text or transmitted through ScriptEvents. Use HTTPS/WSS for non-loopback endpoints. The client checks HTTP readiness using `GET /api/account` (`account:read`); grant only the additional permissions required by installed addons. BSM must support bearer headers on WebSocket upgrades for live updates. HTTP polling continues independently when WebSocket authentication is unavailable.

Existing installations should replace the username/password secrets with the named token, remove the old login bridge plugin, and restart BDS after changing its secrets. Expired or revoked tokens require replacement; the client does not log in or retry rejected operations.

## Add-on IPC
Requests use `bsmapi:request`; responses use `bsmapi:response`; WebSocket messages use `bsmapi:event`; connection state uses `bsmapi:status`. Payloads are chunked automatically to stay below ScriptEvent message limits.

The complete operation catalog is included as `raw/scripts/core/contract.js`.


## OpenAPI model support

This build is generated from the backend-owned canonical OpenAPI export. It includes **165 operations** and **235 component schemas**. Request bodies and parameters are validated against their OpenAPI schemas before transmission, and JSON responses are validated against documented response schemas. The public client exposes `operations`, `models`, `call(operationId, args)`, `validateModel(name, value)`, and `createModel(name, value)`.

Transfer UI consumes BSM through operation IDs over ScriptEvent IPC; it does not construct native BSM HTTP routes itself.

Regenerate the catalog with `python scripts/generate_bsm_contract.py /path/to/backend-openapi.json`. Export with `python -m bedrock_server_manager.web.contract --output /tmp/backend-openapi.json`. Use `python scripts/generate_bsm_contract.py /tmp/backend-openapi.json --check` to verify the catalog. Operation IDs follow the current backend; old path-derived IDs are no longer accepted.

Run mocked transport tests with `node --experimental-vm-modules --test addons/bsm_api_client/tests/client.test.mjs`. These tests do not require a running Bedrock server.

## Live contract discovery

The bundled contract remains the startup baseline. Set the boolean `bsmApiDiscoverContract` to `true` in `variables.json` to refresh it at startup, call `BsmApi.refreshContract()`, send `{ "action": "refresh-contract" }` on `bsmapi:control`, or issue the reserved IPC operation `refresh_contract`.

Discovery reads authenticated `/openapi.json`, including plugin operations present in that document. A valid catalog replaces operations and component models together. An invalid or failed refresh leaves the active catalog intact. `contractStatus` and `bsmapi:status` report source, backend version, added/missing operations, refresh time, and errors. Discovery supports GET/POST/PUT/PATCH/DELETE with JSON and the client's existing form body handling; multipart/file upload operations need a separate transport implementation.

## Transport and diagnostics

Chunked output is paced at four frames per tick with a bounded ordered queue. Frames are sized after JSON escaping and UTF-8 encoding; Unicode text stays within the 2,048-byte frame budget. Outgoing depth, queued bytes, overloads, and send errors appear in status.

Chunk receivers bound message/chunk sizes and incomplete stream counts, reject malformed or conflicting frames, and expire abandoned streams. Replies up to 1,400 characters use `bsmapi:response:direct`; larger replies use chunked `bsmapi:response`.

IPC HTTP requests use two active slots and at most 64 waiters. Waiting requests expire after 400 ticks; overflow receives an explicit error. Incoming tick-queue overload receives a 429 response when the request ID is available. Status includes active/waiting HTTP requests and queue metrics.

Use a named BSM integration token with permissions appropriate for the installed addons. Operator-only Minecraft provider actions are checked locally, while BSM enforces the token's HTTP permissions. Other installed scripts can observe or emit ScriptEvents; this bus is not a security boundary between addons.

## IPC deadlines and cancellation

Requests may include a `consumerId` and an absolute Unix-millisecond `deadline` in the payload. The client checks the deadline before acquiring a slot, immediately before HTTP dispatch, and when processing the response. Requests without a deadline receive a 20-second budget from receipt for compatibility; consumers should supply the absolute deadline so time spent assembling/queuing messages is included.

Cancel a queued request with `{ "action": "cancel-request", "consumerId": "your-addon", "requestId": "request-stream-id" }` on `bsmapi:control`. Consumer/request IDs must match. Cancellation arriving before request assembly is remembered temporarily. Once HTTP has been dispatched, cancellation cannot undo the operation: a late/expired result explicitly says the operation may have completed. Do not blindly retry a modifying request after an uncertain dispatch result.


The bundled operation catalog now includes the backend's event catalog/activity
and web runtime status/shutdown contracts. Call them by operation ID through
`BSM_API.call`/the existing IPC operation interface. They require the corresponding permissions. Submit `{body:{}}` to `shutdown_web_runtime`; its 202 receipt means
cleanup was accepted, not completed, and has no background-task ID. Core event
WebSocket envelopes retain `event_id` and `correlation_id`. Custom HTTP event
triggers must name a declared custom event; built-in/private events are not
external emission targets. Regenerate using the canonical backend exporter and
`scripts/generate_bsm_contract.py` before rebuilding behavior packs.


## Backend diagnostics

Integration tokens with the required administrative permissions can call `get_application_diagnostics`, `get_subsystem_diagnostics` (with `path: {subsystem: "runtime"}`), `get_diagnostic_history`, `get_diagnostic_runs`, `get_diagnostic_trace`, `get_diagnostic_report`, and `compare_diagnostic_snapshots` through the existing operation-ID interface.

History and trace accept `query: {limit: 50, cursor: "…"}`; continue only with a cursor returned by the backend. History also supports subsystem, instance, owner, outcome, code, operation, and correlation filters. A trace may have unavailable event/task/history sources; inspect the availability flags independently. Snapshot comparison sends `body: {before, after}`; counter deltas depend on matching instance IDs.

These are on-demand metadata operations, not Transfer UI lifecycle responsibilities. Null readings and unresolved plugin statuses remain unchanged; do not infer zero or Loaded. The backend enforces administrator access. Report responses can be larger than a typical ScriptEvent reply and use the existing bounded chunked IPC transport; failed or oversized responses must not be treated as complete reports.


## Plugin runtime metadata

`call("list_plugins")` returns configured `enabled` state separately from runtime
`status` (`LOADED`, `DISABLED`, `ERROR`, `UNLOADED`, or `UNKNOWN`). An enabled plugin
may have failed to load. Each plugin also reports its declared `permissions` and
`has_settings`, `has_global_settings`, and `has_server_settings` flags. Permission
names are backend-defined strings; retain unfamiliar names. These plugin
capabilities describe backend API and filesystem access, separately from the
HTTP permissions of the account used by this Minecraft client.

## Standardized access metadata

Bundled and discovered operations preserve `security` alternatives and `access` (`x-bsm-access`). Server logs require `servers:logs`; application logs require `application:logs`. Capability metadata is advisory; the backend enforces current credentials, server assignments, and contextual checks.

Integration tokens are scoped by BSM's current permissions and server assignments.
WebSocket connections send the same opaque authorization header during the
upgrade and then an authentication frame without a token; the server validates
expiry, revocation, and permissions as for any integration connection.
