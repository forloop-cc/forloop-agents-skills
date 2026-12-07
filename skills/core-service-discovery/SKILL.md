---
name: core-service-discovery
description: Discover directly-integrable ForLoop core services while planning an app, present cost and scopes, and record the agreed integration as an integration brief
license: MIT
compatibility: opencode
metadata:
  audience: planners
  workflow: core-services
---

## What I do

While planning an app, I find ForLoop core services that already provide a capability the app needs (scheduling, notifications, payments, AI Agent, and so on), then turn the chosen service into an integration brief the development agent can build against.

## When to use me

Use me while planning an app, when a requirement implies a capability a core service may provide. Examples:

- "Send the user an email when the job finishes" → notifications
- "Add an AI assistant that can look up orders" → AI Agent (`aiagent`)
- "Run this every Monday at 09:00" → scheduling
- "Charge the customer once the order ships" → payments
- "Users upload photos/documents; app A stores them and app B reads what the user shares" → Storage (user-owned files)
- "Let a user share one file with another app or another ForLoop user" → Storage grants/invites
- "Generate an image/speech/music track, describe a stored image, transcribe audio, or OCR a PDF/image" → Media
- "Scan my web app/domain for exposed admin panels, missing headers, TLS/CORS issues, leaked secrets, or a security report" → Scanner

End-user payments for an app's own virtual products are
not a core-service purchase. If buyers pay the app in FLC (buyer USER wallet →
app APP wallet), load `flc-commerce-planning`; if buyers pay by card/USD, load
`stripe-planning`. Do not propose a core service for either.

**Media is one service with six modalities:** image generation, speech (TTS), music, stored-image understanding, audio transcription (ASR), and document OCR. It is app-subject (`authMode: app`), uses `media.jobs:read|write`, and bills the app wallet per modality. For ASR/OCR, the plan must include the presigned upload flow: `POST /v1/uploads` → direct S3 PUT → `POST /v1/uploads/{id}/complete` → `POST /v1/transcriptions` or `POST /v1/ocr` → poll `get_job`. ASR returns `job.text`; OCR returns a JSON `document` asset. V1 OCR accepts PDF/images only (25 MiB/1,000 pages); Word/PPT are deferred. Do not route runtime user-owned files here; that is Storage.

Do not use me to design a brand-new service, or to integrate a public third-party API. Those are outside the core-service path.

If discovery returns Storage, load `storage-planning` after this skill. If discovery returns Scanner, load `scanner-planning` after this skill; it carries ownership verification, free/deep pricing, async scan/report, and the no-exploitation boundary. Sprint S3 uploads
(`file-management`) are not runtime user storage; account storage quotas (`user-management`)
are not Storage capacity.

## How to use me

### 1. Search the registry with the requirement

Use the planner tool — never curl and never construct a URL:

```
core_services_search({ query: "<the requirement sentence>", directOnly: true })
```

Search is tokenized, so pass the requirement itself rather than a single keyword. Add `tool: "<tool id>"` when you already know the operation you need.

### 2. Read the contract for each viable candidate

```
core_service_get({ agentId: "<agentId>", version: "<pinned version>" })
```

`version` is optional; when omitted the tool resolves the current registry version. The response includes the OpenAPI document, the tool index, and the version status/deprecation/sunset dates.

### 3. Rank the candidates

Rank candidates by fit to the requirement. For each candidate you present, quote what the tools actually returned:

- `name`, `description`, `kind` (`system` = ForLoop core service, `user` = user app)
- `serviceCode`, `baseUrl`
- `tools` (id, name, and `whenToUse`/description)
- `scopes`, `authMode`
- `version`, `versionStatus`, `sunsetAt`
- `billingPrice`, `billingUnit`, `billingCurrency` (or `price TBD`)

Do not paraphrase scopes or tools, and do not add a capability the listing does not claim.

**Translate `authMode` before proposing:**

- `none` — no user/app assertion; not valid for user-owned Storage.
- `app` — app-subject connection required: **“Acts as this app”**. Used by Scheduler,
  Notify, Media, Search, Realtime, AI Agent, and standing app grants.
- `user` — delegated user assertion for user-owned data; requires a **user-subject**
  connection: **“Acts as you.”**

An app-to-app/core-service call needs an app-subject connection. For Storage
user-owned data, the user-subject grant authorizes the user's data, **and** the app
also needs an app-subject connection as the target hint (**“Acts as this app”**) or
`FORLOOP_STORAGE_AGENT_ID`. A user-subject connection alone is not discoverable by
the app and does not provide the target. An app-subject connection is **not a substitute for user consent**.

For Storage, also record: owner (`user:<id>` vs app), subject type (`user`/`app`),
connection type (`user-subject`/`app-subject`), the app-subject target hint or agent
id, grant type, payer, console/management URL, and conformance requirements
(owner=user, grant matrix, pending scan/quarantine, quota, trash/restore, revoked grant).

The app template already ships the Storage UI/BFF (`StorageButton`, `StorageManager`,
`StoragePicker`, `StorageObjectPreview`, `/api/storage`, server-side upload sessions,
direct-to-S3 upload). Plan to reuse them; a custom file manager is a new story only
when the requirement is beyond browse/select/upload/delete/collections. Browser direct
uploads require the Storage core service CORS rule to be deployed.

### 4. Present the decision to the user

For each viable candidate, present:

- **Capability** — what it does for this requirement
- **Per-success price** — from the registry (`billingPrice`); otherwise write `price TBD`
- **Requested scopes** — exactly those needed for the planned calls
- **Pinned version** — the `version` from the registry/contract
- **Data flow** — what data leaves the app, where it goes, and what comes back
- **What it replaces** — the code or infrastructure the app no longer needs to build

### 4b. Decide who pays and whether the owner adds a user gate

Every paid core service debits the **APP wallet**, never the end user's wallet.
Before writing the brief, record the owner's decision:

- **Owner absorbs usage:** no app-side user gate; the app wallet and its spend
  cap are the hard stop.
- **Users pay:** the app needs its own per-user gate and a FLC commerce product
  (buyer USER wallet -> app APP wallet). Load `flc-commerce-planning`; the
  developer loads `flc-commerce-integration`.

The planner must state this decision in the brief. Do not silently rely on a
core-service daily cap for user fairness: those caps are app-level and one user
can exhaust them for everyone. A core-service daily cap is not a substitute for
an owner-chosen user gate.

### 4c. Check the app wallet before build (paid services)

A paid service debits the app wallet (`APP:<sprint publicId>`), not the user's
personal wallet. Before writing the brief or dispatching the Developer, call:

```
a2a_check_wallet({ agentId: "<agentId>", quantity: <expected billable units> })
```

Quote the available balance, the unit price, the estimate, and the shortfall it
returns. If `shortfall > 0`, tell the user to top up the app wallet **before the
Developer starts** (otherwise the first call fails with `402
insufficient_balance`). If the tool reports `price TBD`, say the cost is not yet
published rather than inventing one.

This tool is read-only. Never claim you funded, reserved, or moved credits — the
planner cannot move funds.

Storage is free in v1. For a Storage candidate with `billingPrice` 0/absent, skip the wallet
check and say the user pays nothing per call; only run it if the registry publishes a
positive price.

### 5. Wait for agreement, then create and open the request

Create nothing until the user agrees. On agreement, call:

```
a2a_request_connection({
  agentId: "<agentId>",
  scopes: [<exactly the agreed scopes>],
  reason: "<why the app needs it>"
})
```

This persists (or idempotently reuses) a **pending app-subject connection
request** and returns the request id, the stored scopes, and the approval link.
It is not a grant and never handles credentials. Dropped scopes mean the target
manifest no longer declares them; surface that instead of widening the request.

For user-owned Storage, the **data** connection is **user-subject**: pass
`subjectType: "user"` to `a2a_request_connection` and describe the user's consent,
never the app owner's approval. If the platform cannot create or return a user-subject
request, write `Connection: pending user consent (UI-only)` and continue.

Storage also needs an **app-level target hint**. Plan one of:

- an app-subject Storage connection (**“Acts as this app”**), approved by the app
  owner; the planner's `a2a_request_connection` may refuse an explicit app-subject
  request for a `user`-auth target by design—use the owner's App Connections panel
  instead; or
- `FORLOOP_STORAGE_AGENT_ID` set to the Storage `agentId` from discovery.

Without one, the app cannot discover the target and Storage calls can fail with
`storage_unavailable` even though the user consented. Never use an app-subject
request as a substitute for user consent.

Then bring the panel forward:

```
a2a_open_connection_request({ requestId: "<request id>" })
```

This emits a socket action that opens the owner's **App Connections** panel
focused on the request. (`a2a_open_connection_request` also accepts
`agentId` + `scopes` and creates/reuses the request itself when no id is known.)

Branch on the result:

- **`socket delivered: yes` / "App Connections opened"** → the panel is already
  open on the request. Tell the user to click **Approve**. Do not paste the link
  and do not repeat manual steps.
- **`socket delivered: no`** → the client was offline. Give the user the returned
  `link` (it opens the same focused panel) and the step to click **Approve**.

Never ask the user to copy/paste a connection id. The planner cannot approve the
request: approval is an **owner-only** action in the UI (collaborators can view
the request but cannot approve it).

When the user says they approved, verify with:

```
a2a_check_connections({})
```

Use the **real connection id and granted scopes** it reports — a pending request
is not a grant. If the request is still pending, say it is waiting for the app
owner and do not write a connection id into the brief. If it was denied or
expired, ask before creating a new request. Never say a request does not exist
after `a2a_open_connection_request` succeeds, and never claim the planner
approved it.

If the owner cannot complete the approval, write `Connection: pending owner
approval` in the brief and continue. Do not block the plan and do not ask again.
After approval, confirm the spend cap with `a2a_check_wallet` and tell the app
owner to set it in the platform UI: **Credits → select the app wallet → Spend
cap** (cumulative wallet cap; leave unset for unlimited). The planner cannot set
it and must not claim a different location. Never read, print, or store
credentials.

### 6. Write the integration brief into the story

Use this template verbatim:

```
## Integration brief — <serviceCode>
- service: <name> (<agentId>), kind: <system|user>, contract version: <version>
- base URL: <baseUrl>
- scopes: <list>
- connection: <real connection id from a2a_check_connections, or "pending owner approval" / "pending user consent">
- owner: <`user:<id>`|app>; subject type: <`user`|`app`>; connection type: <`user-subject`|`app-subject`> (Storage only)
- app connection: <app-subject “Acts as this app” connection id or "pending owner approval", OR `FORLOOP_STORAGE_AGENT_ID=<agentId>`> (Storage only)
- grant type: <interactive app|standing app|user invite|object|collection>; payer: <user|app> (Storage only)
- management: <service-provided console URL, link only> (Storage only)
- conformance: <owner=user; grant matrix; scan/quota/trash; revoked grant> (Storage only)
- endpoints: <method + path per tool>
- response shape: <per operation: success status + the top-level fields from the contract's `output` schema. Do not summarize as `202 { job }`; list the job fields, e.g. `jobId`, `status`, `params`, `assets`, `expiresAt`.>
- contract: stored checksum `<checksum>`; generated checksum `<generatedChecksum>` (matches `contract-artifact.json`); generated app types `backend/src/generated/<service>-contract.d.ts`
- auth: app credential (flc_app_) → POST /api/opencode/a2a/connections/:id/assertion → Authorization: Bearer <assertion>
- errors: invalid_credential | revoked | expired | insufficient_scope | not_direct_integrable | app_not_found | contract_version_required | contract_version_not_found | contract_version_retired
- cost: <billingPrice / billingUnit>; spend cap: <amount or "unlimited"> (cumulative; owner sets it on Credits → app wallet → Spend cap)
- wallet: <available balance> / <estimate>; <"funded" or "top up X FLC before implementation">
- acceptance: <observable behaviour>
- docs: contract <version> via core_service_get({ agentId, version })
```

For Media ASR/OCR, add to the brief: the `create_upload` → S3 PUT → `complete_upload` sequence, the expected `pageCount` for documents, whether the result is `job.text` (ASR) or a signed JSON `document` asset (OCR), the 120-second/50 MiB audio cap, the 25 MiB/1,000-page OCR cap, and the source-upload deletion rule. Use the pinned contract for exact fields.

## Rules

- Propose only services returned by `core_services_search`; never invent a service.
- Never invent an endpoint, scope, version, base URL, or price. Quote the registry and the pinned contract.
- Always surface cost and scopes before asking for agreement.
- For a paid service, run `a2a_check_wallet` and surface the balance, estimate, and shortfall before the brief/Developer dispatch. Never let an unfunded integration reach runtime (`402 insufficient_balance`).
- Never create a connection, grant, or spend cap before the user agrees — the planner can request and read connections but never approve or mint a grant.
- `a2a_request_connection` DOES persist a pending request; say so accurately. Approval is the app owner's action for an app-subject grant and the end user's consent for a user-subject grant; only `a2a_check_connections` confirms the resulting grant.
- Never ask the user to copy/paste a connection id; read it back with `a2a_check_connections` after they approve.
- Never use curl, wget, or construct API URLs directly.
- Never handle, log, or store credentials.
- If no listed service fits, say so plainly and plan to build the capability instead.
- App-to-app/core-service integrations use an app-subject connection (**“Acts as this app”**). User-owned data additionally requires a user-subject connection (**“Acts as you”**); one does not replace the other.
- For user-owned Storage, plan the user-subject consent **and** an app-subject target hint (**“Acts as this app”**) or `FORLOOP_STORAGE_AGENT_ID`. An app-subject connection is not a substitute for user consent. Never use sprint S3.
- Never plan Storage without the pinned contract and delegated-user exchange; fail closed if either is missing.
