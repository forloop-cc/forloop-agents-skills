---
name: scanner-planning
description: Use when planning an app that must scan a web app/domain for external security exposure — missing headers, TLS/cookie/CORS issues, exposed admin/.env/API docs, source maps, or a shareable exposure report. Produces the Scanner integration brief and ownership-verification UX. Not for exploitation, brute force, authenticated/API fuzzing, port/subdomain sweeps, or generic web search.
license: MIT
compatibility: opencode
metadata:
  audience: planners
  workflow: core-services
---

## What I do

I turn a "scan my app for security issues" requirement into an integration brief
for the ForLoop **Scanner** core service. The app never scans by itself: it
creates a target, the owner proves control, then the backend starts an async
scan and renders the findings/report.

The scanner is safe by construction: public, unauthenticated external checks
only. It is **not** a penetration test and does **not** exploit, brute force,
attack authentication, fuzz APIs, scan ports, or enumerate subdomains.

## When to use me

Use me when the user asks for:

- "Scan my web app / domain / URL for security issues"
- "Check my headers, TLS, cookies, CORS, exposed `.env`/`.git`/admin/API docs"
- "Find exposed secrets/source maps"
- "Give me an attacker's-eye exposure report I can share/fix"

Do not use me for penetration testing, exploitation, authenticated/IDOR testing,
API fuzzing, DDoS/load testing, dependency scanning, repo/cloud scanning, CVE/EPSS
enrichment, or continuous monitoring. Those are separate capabilities (some not in v1).

CVE/EPSS enrichment is **not implemented in the current scanner**; never promise
it in a brief. Plan the findings the service actually returns.

## How to use me

### 1. Discover and pin the service

```
core_services_search({ query: "scan a web app domain for security exposure findings report", directOnly: true })
```

The result should be the Scanner core service (`serviceCode: "scanner"`, kind
`system`). If it is not returned, say so and plan a custom security workflow only
after the user agrees — do not invent a service.

```
core_service_get({ agentId: "<scanner agentId>", version: "1.1.0" })
```

Use the returned contract as the source of truth. Do not invent routes, scopes,
fields, prices, or base URLs.

### 2. Explain the required flow and boundaries

The app must implement this sequence:

1. **Create target** — the backend calls `POST /v1/targets` with a host and
   scheme. The response includes verification instructions.
2. **Owner proves control** — the user publishes either
   `_forloop-scan.<host>` TXT = `forloop-verify=<token>` or
   `https://<host>/.well-known/forloop-scan.txt` with the same value.
3. **Verify** — the backend calls `POST /v1/targets/:id/verify`. Only a
   verified target can be scanned.
4. **Create async scan** — `POST /v1/scans` returns `202`; poll
   `GET /v1/scans/:id` (or use the template helper's `waitForScan`).
5. **Read findings/report** — `GET /v1/scans/:id/findings` and
   `GET /v1/scans/:id/report?format=json|pdf`.

The plan must include a real UI for step 2. The planner/developer cannot verify
ownership for the user and must never add a bypass or scan an unowned host.

### 3. Profiles, pricing, and wallet

- `external_basic` — free, app monthly quota (currently 200 scans/month/app);
  top findings + summary. No PDF.
- `external_deep` — **10 FLC per completed scan** from `APP:<appPublicId>`;
  full findings + JSON/PDF. Failed/cancelled scans release the hold.
- A paid integration needs a funded app wallet and app-subject connection. Run:

```
a2a_check_wallet({ agentId: "<scanner agentId>", quantity: 1 })
```

Surface the available balance, estimate, and shortfall. If short, ask the owner
to top up before dispatching the Developer; never start an unfunded paid
integration.

### 4. Request the app-subject connection

After the user agrees to the service and scope, create/reuse the connection
request:

```
a2a_request_connection({
  agentId: "<scanner agentId>",
  scopes: [
    "scanner.targets:write",
    "scanner.targets:read",
    "scanner.scans:write",
    "scanner.scans:read",
    "scanner.reports:read",
    "scanner.usage:read"
  ],
  reason: "Run verified external security exposure scans and show findings/reports"
})
```

Then open the owner's App Connections panel with
`a2a_open_connection_request({ requestId })`. The owner approves. Verify with
`a2a_check_connections({})`; use the real connection id and granted scopes.
Never ask the user to copy a connection id; never handle credentials.

### 5. Write the Scanner integration brief

Use the normal story brief plus these mandatory lines:

```
## Integration brief — scanner
- service: ForLoop Scanner (<agentId>), kind: system, contract version: 1.1.0
- base URL: <from core_service_get>
- scopes: scanner.targets:write, scanner.targets:read, scanner.scans:write,
  scanner.scans:read, scanner.reports:read, scanner.usage:read
- connection: <real app-subject connection id or "pending owner approval">
- auth: flc_app_ → POST /api/opencode/a2a/connections/:id/assertion →
  Authorization: Bearer <assertion>; use the template Scanner helper
- target ownership: create target → show DNS TXT / well-known file proof →
  verify; never scan an unverified or unowned host
- scan flow: POST /v1/scans (202) → poll GET /v1/scans/:id → findings/report
- cost: external_basic free quota; external_deep 10 FLC per completed scan
  (catalog scanner.external_deep); PDF is deep-only signed URL
- wallet: <available> / 10 FLC estimate; <funded or "top up X FLC before build">
- acceptance: user adds a target, proves control, starts a scan, sees ranked
  findings with evidence/fixes, and can open the report/PDF when deep
- safety: no exploitation, brute force, DoS, authenticated scan, API fuzzing,
  port/subdomain sweep, or ownership bypass
```

## Example

User: "Can the app scan my marketing site for exposed `.env` files and missing
security headers, and give me a PDF I can share?"

Plan: discover Scanner, confirm the app wallet can cover one 10-FLC
`external_deep` scan, request the six scanner scopes, have the owner publish the
DNS TXT or `/.well-known/forloop-scan.txt` proof, then create the target, verify,
start the async scan, show ranked findings, and provide the deep-only PDF link.
Do not promise CVE/EPSS enrichment or scanning without proof.

## Rules

- Propose Scanner only when `core_services_search` returns it; never invent the
  service, endpoint, scope, price, version, or base URL.
- Always surface the ownership-verification step and the safe-scan boundary.
- Always surface free vs paid and the app wallet before dispatching the
  Developer. The planner can request a connection and read a wallet; it cannot
  approve, fund, or scan.
- Do not plan a custom scanner, exploit runner, or fake findings.
- For deep scans, include the 10 FLC cost and the app-wallet funding check.
- Use `forloopStoryCreate` (or the normal story creation path) only after the
  user agrees to the Scanner brief; `scanner-planning` itself is planning-only.

## Checklist

- [ ] Scanner discovered and contract pinned
- [ ] Ownership-verification UX included
- [ ] Scopes/connection requested or marked pending approval
- [ ] Free vs deep cost and app wallet surfaced
- [ ] Scan lifecycle (create/poll/findings/report) in the brief
- [ ] Safety boundary and no-exploitation statement included
- [ ] No invented service, route, scope, price, or URL
