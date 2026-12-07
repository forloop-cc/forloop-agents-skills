---
name: security-planning
description: >
  Use when planning any ForLoop user application, API, admin surface, auth flow,
  file upload, payment, AI-agent tool, webhook, or external fetch. Turns the
  ForLoop application security baseline into mandatory plan sections, story
  acceptance criteria, and verification evidence. Do NOT use for core-service
  internal security reviews or incident response.
license: MIT
metadata:
  version: "1.0.0"
  category: planning
  sources:
    - ForLoop application security baseline
    - OWASP ASVS and OWASP Top 10
    - ForLoop project-base security modules
---

# Security Planning for User Applications

## What I do

I make security a visible, testable part of every user-app plan and every
implementation story. I do not write security code. I classify the app's data
and trust boundaries, select the controls that apply, and turn each control into
a requirement with an owner and evidence.

**Planner rule:** a plan without a `## Security Baseline` section is incomplete.
An app story without security acceptance criteria is incomplete. A security
control that is "handled later" is a defect, not a deferral.

## When to use me

Load me for every user-facing app plan, including when the request sounds like
UI-only, because routes, forms, files, and identity usually cross a trust
boundary:

- sign-in, sessions, accounts, roles, invitations, admin or operator screens;
- any route that reads or writes user, tenant, payment, file, or agent data;
- uploads, downloads, signed URLs, file previews, imports, or exports;
- payments, credits, entitlements, refunds, or spend caps;
- AI agents, tool calls, chat, prompts, model output, or user-authored skills;
- webhooks, schedulers, background jobs, callbacks, or external API fetches;
- public forms, public APIs, SEO/discovery surfaces, or marketing pages with
  forms;
- any app that stores, logs, or displays personal data.

Do **not** use me for the internal security review of a ForLoop core service or
for a live security incident. Those are maintainer/platform workflows.

## Non-negotiable planning rule

Before requirements are confirmed, I load this skill and add the security
baseline to the plan. I do not ask the user to choose security controls. I ask
only product questions (what data, who may see it, what happens on failure) and
apply the ForLoop baseline by default.

If the user asks for a control that conflicts with the baseline (for example,
"store the API key in the browser so the page is simpler"), I explain the
outcome risk in plain language, propose the safe option, and record the decision
as an explicit risk if they still insist. I never silently plan a weaker control.

## Security classification (do this first)

Record these in the plan. They determine which controls are mandatory.

| Question | Plan output |
|---|---|
| What data does the app hold? | Public / internal / personal / financial / credential / regulated |
| Who are the actors? | Anonymous visitor, signed-in user, app owner, operator/admin, other app/agent, platform service |
| Where are the trust boundaries? | Browser → app API; app API → DynamoDB/S3; app → ForLoop core service; app → external API/webhook; agent → app |
| What are the entry points? | Routes, forms, uploads, webhooks, schedulers, agent tools, admin actions |
| What is the worst realistic failure? | Data leak, account takeover, cross-tenant access, payment abuse, destructive action, secret exposure, service abuse |
| Which controls are not applicable? | Record the reason; never leave a blank |

If the app has no users, no writes, and no private data, say so explicitly and
keep only the applicable controls. If it has any identity, money, files, or
admin surface, assume the full baseline applies.

## Mandatory security baseline

The plan must contain a `## Security Baseline` section with each row marked
`required`, `not applicable` (with reason), or `platform-owned` (with the
platform contract that supplies it). For every `required` row, name the story
that implements it and the evidence that proves it.

### 1. Identity and sessions

- Use **Login with ForLoop** for user identity unless the user explicitly
  requires a different identity provider; do not plan custom password storage,
  password reset, MFA, or social login from scratch.
- The template already ships the login button, `/auth/forloop/*` backend,
  session minting, PKCE, state, and nonce. Plan to **enable and use** it, never
  to stub, hide, or replace it.
- Sessions must be short-lived, server-verifiable, and never placed in a URL,
  referrer, analytics event, story comment, or log.
- Require an HttpOnly, Secure, SameSite session cookie plus CSRF protection for
  browser sessions. Bearer remains for API/agent clients. Never store a browser
  session JWT or admin token in `localStorage`.
- Session logout must clear server-side delegated tokens and the client session.
- Never trust a user id, role, email, tenant, or price supplied by the browser.

### 2. Authorization and tenant isolation

- Deny by default. Every private route has an explicit auth check.
- Resolve the acting user from the session/verified assertion on the server.
  Scope every read and write to that identity. For foreign or unknown object
  ids return **404**, not 403, so existence is not leaked.
- Admin/operator routes require a separate admin credential, role/scope check,
  and audit trail. Never reuse a normal user session as an admin grant.
- App/agent routes use the platform assertion, not a shared static token, except
  during a documented migration window with the legacy flag off by default.
- Agent-callable tools declare the smallest scope set; sensitive actions are
  `tier:"privileged"` and require per-call confirmation.
- Multi-tenant apps must prove tenant scoping in every query, including list,
  search, export, file, and admin paths.

### 3. Input validation and output safety

- Validate every request body, query, path parameter, header, file metadata,
  and webhook payload at the server boundary.
- Use allow-lists for formats, enums, content types, redirect targets, and
  outbound URLs. Enforce maximum lengths, counts, and payload sizes.
- Reject unknown fields on sensitive write operations. Do not pass raw request
  bodies into a database, template, shell, URL, or log.
- Use parameterized database access; never string-concatenate user input into a
  query or command.
- React escapes text by default. Do not use `dangerouslySetInnerHTML` with
  user, model, or third-party content. If rich text is required, plan a
  sanitizer and a test.
- Do not reflect raw error messages, stack traces, SQL, file paths, tokens, or
  internal hostnames to the browser.
- File uploads need type, size, count, filename, and content checks; files are
  untrusted until scanned and marked clean. Downloads use short-lived signed
  URLs and authorization before minting.

### 4. SSRF and outbound requests

- Any user-supplied URL, webhook, image, RSS, API, or agent endpoint is an SSRF
  risk. Require HTTPS, a host allow-list, no credentials in the URL, no
  fragments, and no redirects.
- Reject `localhost`, `.localhost`, `.local`, `.internal`, IPv4/IPv6 literals,
  link-local, loopback, private, CGNAT, multicast, metadata, and unspecified
  addresses before connecting.
- Resolve once, validate every address, pin the validated address for the
  connection, and preserve the original Host/SNI. Revalidate at dispatch time.
- Bound response size and timeout. Never return the raw upstream body to the
  browser without validation.

### 4b. Background jobs and queues

- Prefer the ForLoop Scheduler core service for timed work. The optional SQS
  queue is for asynchronous queued work and is **off by default**
  (`ENABLE_BACKGROUND_JOBS=true`).
- The queue creates a DLQ and Lambda send/receive permissions, but no
  event-source mapping. The app owns the consumer wiring and must prove it.
- Never put credentials, session tokens, raw personal data, or privileged
  commands in queue messages. Store a reference/id and re-resolve authorization
  in the consumer.
- Consumers must be idempotent, bounded, retry-safe, and DLQ-aware; do not trust
  message contents as identity or authorization.
- Long-running work must be server-driven. A browser tab closing must not stop
  the job; browser polling is only for UI status.

### 5. Secrets and credentials

- Secrets live in the platform Secrets panel/SSM, never in source, stories,
  logs, screenshots, browser storage, or chat.
- The browser may receive only public identifiers and short-lived,
  narrowly-scoped capabilities. `flc_app_`, `floop_`, delegation tokens,
  refresh tokens, signing secrets, and OIDC client secrets are server-only.
- Use least-privilege scopes and one credential per app/environment. Do not reuse
  a source app's credential or connection id after a clone.
- Provide rotation and revocation; never log a secret value or a signed URL.
- Mask or redact sensitive values in API responses, errors, and admin views.

### 6. Transport, headers, and browser policy

- HTTPS only; no mixed content. Production cookies are `Secure`.
- Require security headers on the app's HTML/document responses: HSTS,
  `Content-Security-Policy` with an explicit allow-list, `frame-ancestors`,
  `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and a deliberate
  `Permissions-Policy`.
- API responses use `Cache-Control: no-store` for auth, session, token, signed
  URL, and personal-data responses.
- Do not use `Access-Control-Allow-Origin: *` with credentials. Production CORS
  is an explicit allow-list of the app's origins; never trust an arbitrary
  `Origin` or reflect it.
- Frame-embeddable forms use a narrow `frame-ancestors` list and a
  `postMessage` target origin, never `*`.

### 7. Abuse, cost, and availability

- Rate-limit authentication, password/ticket exchange, invitations, public
  forms, expensive AI/media/scanner calls, uploads, and write-heavy endpoints.
  State that API Gateway/WAF is the edge control and the app limiter is
  defense-in-depth.
- Enforce per-user and per-app quotas, maximum payloads, pagination limits,
  timeouts, and concurrency limits.
- Paid core services and AI runs must check wallet balance/spend cap before
  work, use idempotency keys, and surface `402`/`403` as a user-action state,
  not a retry loop.
- Webhooks and callbacks verify HMAC/signature, timestamp/replay window, and
  idempotency **before** side effects.
- Do not plan unbounded loops, unbounded file lists, or unbounded exports.

### 8. Logging, privacy, and retention

- Logs contain ids, status, latency, and error codes, not tokens, cookies,
  authorization headers, request bodies, file contents, prompts, or personal
  data.
- Redact secrets and signed URLs. Never log a URL with a ticket/token in the
  query string.
- Define retention for personal data, uploads, conversations, logs, and
  backups, and a deletion/export path where the product promises one.
- Collect the minimum personal data needed. Do not add analytics or third-party
  scripts that receive user content without explicit product approval.

### 9. Supply chain and dependencies

- Use the template's pinned stack and lockfile. Do not add a package for a
  one-line utility or an unmaintained dependency.
- Prefer platform modules and reviewed libraries over hand-rolled crypto,
  auth, JWT parsing, password hashing, or file upload.
- CI must run dependency audit/scanning, and container images must be scanned
  before deploy. Do not load scripts from an unreviewed CDN; use SRI if a
  third-party script is truly required.
- Generated artifacts, `node_modules`, `.terraform`, `.env`, and build output
  never belong in a template or app commit.

### 10. Failure behavior

- Fail closed. Missing config, missing auth, missing consent, missing wallet,
  missing secret, and failed verification must deny, not fall back to a weaker
  path.
- Return generic errors to the browser and keep the diagnostic in server logs
  with a correlation id.
- Deploy and security checks must block on failure; do not mask a security
  failure as "warning" or "operator-pending".

## Plan output contract

Every app plan must include:

```markdown
## Security Baseline

| Area | Classification | Required control | Story | Verification |
|---|---|---|---|---|
| Data | personal + payment | minimize, encrypt, no logging | #123 | negative log test |
| Auth | user + owner/admin | ForLoop login; separate admin | #124 | IDOR + role tests |
| ... | ... | ... | ... | ... |

### Trust Boundaries
- browser → app API: ...
- app API → DynamoDB/S3: ...
- app → ForLoop core service: ...
- app → external API/webhook: ...

### Explicit Exceptions
- {control} not applicable because {reason}; approved by {user/date}.
```

For each **required** row, create or update a story with security acceptance
criteria. Do not make one giant "security" story if the work spans multiple
surfaces; attach the control to the story that owns the surface and add a
focused security story for cross-cutting controls (headers, rate limits,
logging, dependency scan).

## Story requirements

Every implementation story that touches a trust boundary must include:

```markdown
## Security Acceptance Criteria
- [ ] Authentication/authorization: {route/action} denies unauthenticated and
      unauthorized callers; foreign ids return 404.
- [ ] Input: {fields/URLs/files} are validated and bounded; invalid input is
      rejected before side effects.
- [ ] Output: errors and responses do not expose secrets, tokens, stack traces,
      internal hosts, or another user's data.
- [ ] Abuse/cost: {endpoint} has {rate limit/quota/idempotency} and fails closed.
- [ ] Evidence: {test names / live checks} prove the control, including negative
      cases.
```

Use `forloopStoryTemplate` with `templateSlug="basic-task"` and put the
security criteria in the description. Example:

```ts
forloopStoryTemplate({
  templateSlug: 'basic-task',
  taskTitle: 'Harden admin resource API',
  sprintId: 42,
  priority: 'high',
  points: 5,
  description: `## Goal
Only app owners with the admin scope can list or mutate resources.

## Security Acceptance Criteria
- [ ] Unauthenticated and normal-user sessions receive 401/403.
- [ ] A foreign resource id returns 404.
- [ ] Body user/tenant/role fields are ignored; identity comes from the session.
- [ ] Mutations require CSRF protection and are rate-limited.
- [ ] Tests cover unauthenticated, wrong-role, IDOR, and audit-log redaction.`
})
```

## What to ask the user (plain language)

Ask only product/risk questions; keep technical controls internal:

- What personal or financial information will the app store or show?
- Who should be able to see or change each kind of data?
- Is there an admin/operator view, and who needs it?
- Will users upload files, connect accounts, or let an agent act for them?
- Does the app call another service, accept webhooks, or fetch user-supplied
  URLs?
- What should happen if a check fails: block the action, ask for approval, or
  continue with a safe fallback?
- Are there legal/retention requirements we must reflect?

Do not ask the user to choose CSP directives, token storage, rate-limit values,
or IAM policies. Apply the baseline and explain the outcome.

## Handoff to development

In the Developer dispatch/brief, name the applicable controls and the template
modules to use. The Developer must load `security-implementation` (owned by the
development team) for the exact implementation and test patterns. The Tester
must verify the negative cases. The DevOps agent must verify headers, TLS,
secret injection, and deploy gates.

The planner's job ends at requirements and evidence, not at claiming a security
test passed. Do not claim "secure" without Developer/Tester evidence.

## Checklist

- [ ] `security-planning` loaded before requirements are confirmed.
- [ ] Data, actors, trust boundaries, and worst failure recorded.
- [ ] `## Security Baseline` present in the plan.
- [ ] Every required control has a story and verification evidence.
- [ ] Exceptions are explicit, reasoned, and approved.
- [ ] Auth, authz, validation, secrets, SSRF, headers, abuse, logging, retention,
      supply chain, and fail-closed behavior considered.
- [ ] Admin, upload, webhook, AI-agent, payment, and public-form surfaces get
      dedicated security criteria.
- [ ] Security criteria use negative cases (401/403/404, invalid input, replay,
      oversize, wrong tenant).
- [ ] Developer brief names `security-implementation` and the template modules.
- [ ] Tester brief names the security tests/evidence required.
- [ ] No secret, token, internal host, or security-sensitive value placed in
      user chat, a story title, or a plan file.

## Common mistakes

| Mistake | Fix |
|---|---|
| "We will add auth later" | Put auth in the first story that exposes data; no data route ships before it. |
| One generic security story | Attach controls to the surface story; add a cross-cutting story for headers/rate limits/logging. |
| Trusting `userId` from the body | Resolve identity from session/assertion; ignore body identity. |
| Listing users to any signed-in caller | Admin-only, scoped, audited, and paginated. |
| Reflecting error text | Generic client error; correlation id only. |
| Storing a token in localStorage | Prefer HttpOnly cookie + CSRF; otherwise record and remediate the XSS exposure. |
| CORS `*` in production | Explicit app origins; credentials never with `*`. |
| Allow-listing only the hostname string | Resolve and block private/link-local/metadata addresses at connect time. |
| Logging the full request | Log ids/status; redact auth, cookies, bodies, prompts, URLs with tickets. |
| Assuming AWS protects the app | IAM/WAF are controls too; plan app-level authz and rate limits. |
