---
name: aiagent-planning
description: Plan a ForLoop AI Agent (aiagent) integration for a user app — conversational copilot, agent draft/publish, app-executed tools, custom or platform skills, runs, usage, and activation. Use when the app needs its own AI chat/assistant that can call app APIs, not an A2A peer, peer form, coding agent, or custom LLM runtime.
license: MIT
compatibility: opencode
metadata:
  audience: planners
  workflow: core-services
---

## What I do

I turn a conversational-AI requirement into a ForLoop AI Agent (`aiagent`) plan the
development team can build. I fix the ownership boundary, the app-owned tool bridge, the
agent and skill activation sequence, the run loop, billing, and the integration brief.

`aiagent` is a core service. The app owns its UI, end-user identity, data, and tool
execution. The service owns tenancy, immutable AgentVersions, conversations/runs/tool-call
state, the skill overlay, polling/SSE, usage, and token billing. The service never calls an
app URL; the app executes tools through pending tool calls.

## When to use me

Use me when the app needs:

- An in-app AI chat, copilot, research assistant, support assistant, or multi-turn agent.
- An assistant that calls this app's own APIs/tools (orders, inventory, CRM, files, search).
- App-installed instruction skills (platform catalog or app-authored custom skills).
- Agent publishing, an owner activation flow, run progress, or token/FLC usage.
- A plan for the owner-only AI Agent skills summary and the aiagent console.

## Do not use me for

- **A2A target/delegation** — another app or agent calling this app. Use
  `a2a-agent-card-dev` (planner) / `a2a-agent-spec` (developer). That runtime exposes
  `app_request`; `aiagent` uses app-executed pending tool calls.
- **Peer forms** — structured input inside an A2A conversation. Use
  `peer-form-planning`; peer forms are A2A-only.
- **ForLoop coding agents** — `forloopAgentQuery`, `agent-auto-assignment`, or story
  assignment. Those are platform agents, not the app's end-user copilot.
- **A custom LLM runtime** — no provider/model key, no hand-rolled message loop, no
  vector store unless the app itself needs one. The service owns the model and runtime.
- **Seller-side paid app-to-app** — use `paid-app-to-app-planning`.
- **A brand-new service** — `aiagent` is already a core service.

## Fail closed before planning

Do not write an integration brief that pretends these exist. Run discovery and stop if any
is missing:

- [ ] `core_services_search({ query: "<the requirement>", directOnly: true })` returns
      `aiagent` as a `system` service, and `core_service_get({ agentId, version })` returns
      the pinned contract (currently `1.0.0`).
- [ ] The contract's `auth.mode` is `app` (app-subject only), lists the nine `aiagent.*`
      scopes, and publishes the operations the plan needs.
- [ ] The generated app type `backend/src/generated/aiagent-contract.d.ts` exists. If it
      does not, the consumer-kit/template work is incomplete; do not plan around it.
- [ ] The template module `backend/src/forloop/aiagent/` exists (assertion client,
      connection resolution, agent/skills/run helpers, tool bridge). If it does not, stop
      and report the missing consumer kit.
- [ ] The app owner can approve an app-subject connection. The planner can request it but
      can never approve it.
- [ ] The app wallet is funded and the owner knows where to set the cumulative spend cap.
      AI Agent usage is billed per 1,000 tokens; failed/canceled/timed-out runs are free.
- [ ] The app can declare public, non-internal tools with exact input schemas (required)
      and output schemas (recommended; enforced when declared) in `forloop-manifest.json`.
      `publish_agent` reads that manifest; it never invents tools.
- [ ] The A2A lane / agent bridge for the app is enabled and the manifest is ingested.
      In the app space this is **App Connections → This app → Enable for testing**;
      without it, activation returns `409 manifest_not_ready`; `app_disabled` is the
      internal platform cause, not the aiagent API code. Do not plan around a manual
      schema or a hidden tool.

If the contract, generated type, template module, connection, or manifest readiness is
missing, say so plainly. Do not substitute an A2A peer, peer form, or custom LLM runtime.

## 1. Discover and quote the contract

Run discovery first, then quote only what the tools return:

- service name, `serviceCode` (`aiagent`), `agentId`, `kind` (`system`)
- pinned `version` / contract `1.0.0`
- `application.baseUrls[env]` (the manifest `baseUrl` is prd; never hardcode a host)
- `auth.mode` and the nine scopes
- the tools the plan uses
- billing unit and price (per 1,000 tokens), payer `APP:<appPublicId>`

Never invent an endpoint, scope, version, base URL, error, or price. If the contract
differs from this skill, the contract wins.

## 2. Decide the architecture

| Concern | Owner | Rule |
|---|---|---|
| End-user login/session | App | `endUserId` is app-owned and opaque; store the mapping server-side |
| Chat UI, history, tool execution | App | Browser calls app routes, never aiagent with a credential |
| Agent persona/model/tools | App config, aiagent version | Save a draft, then publish an immutable AgentVersion |
| Skills | App owner installs; aiagent serves | Separate mutable overlay with immutable revisions |
| Runs/transcripts/tool state | aiagent | One active run per conversation; app polls or streams |
| Billing | aiagent → app wallet | Payer comes from the verified assertion; never a body field |
| Tool results | App | Must match the manifest output schema exactly |

The app must not expose its `FLC_APP_CREDENTIAL`, an assertion, or a raw conversation id
from the browser. The browser calls app routes authenticated by the app's own session; the
backend exchanges the app credential and scopes every run to the signed-in user.

## 3. Connection, wallet, and consent

AI Agent uses an **app-subject** connection, not a user-subject connection. The app's
end users do not approve it; the app owner does.

1. Present the capability, scopes, pinned version, token price, and what it replaces.
2. Wait for the user to agree.
3. Request the connection with exactly the needed `aiagent.*` scopes:
   `a2a_request_connection({ agentId, scopes, reason })`.
4. Bring the panel forward with `a2a_open_connection_request({ requestId })`.
5. After the owner approves, read the real id/scopes with `a2a_check_connections({})`;
   never ask the user to paste a connection id.
6. Run `a2a_check_wallet({ agentId, quantity })` with `quantity` as the expected
   **token count** (for example `15000`). The catalog's `perUnits` is 1000, so the
   tool estimates `ceil(tokens / 1000) × token price`; the displayed unit is
   **per 1,000 tokens**. If the balance is short, tell the owner to top up before
   the Developer starts. The owner sets the cumulative spend cap on
   **Credits → app wallet → Spend cap**.

The planner never approves, mints, or moves funds. A pending request is not a grant.

## 4. Agent version and activation

Plan an owner-only activation flow that is idempotent and resumable:

1. Resolve the approved connection and the pinned contract.
2. Save the agent draft with persona, allowlisted model, enabled app tool ids, context
   window, and guardrails (`maxSteps`, `maxToolCalls`, `maxWallClockSeconds`). The default
   model id is `platform-default`; there is no list-models endpoint.
3. Publish the immutable AgentVersion. Publish pins the app manifest tool schemas; a
   manifest/tool change requires a new AgentVersion. A message cannot start a run until
   an AgentVersion is published.
4. Install the skills the app needs (platform catalog and/or custom), pinned by version,
   after publish when the skill declares tool/capability prerequisites. Installing a
   prerequisite-bearing platform skill before the first publish returns `422
   skill_prerequisite_missing`.
5. Verify the published version and the installed skill-set revision.
6. Redirect the owner to the owner-only usage panel.

Important:

- One agent per app per environment. AgentVersion does not embed skills.
- Tools are app manifest tool ids; they must be public/non-internal and have an input
  schema. Internal tools are filtered by `app.getManifest`. Output schemas are strongly
  recommended and are enforced only when declared; declare them for every tool whose result
  the model will cite.
- `publish_agent` can return `409 manifest_not_ready` or `422 tool_not_available`; surface
  the exact repair (enable the A2A lane/ingest the manifest, or fix the tool), never retry
  blindly.
- Activation must be safe to re-run; do not create duplicate skills or versions.

## 5. App manifest and tool bridge

The app manifest is the tool catalog. Plan it explicitly:

- Declare each app-executed tool with an input schema (required) and an output schema
  (recommended; enforced when declared).
- Do not mark aiagent tools `internal`; internal tools never reach the agent.
- The agent runtime does not call a tool URL. It emits `pendingToolCalls`; the app backend
  executes the handler and posts a result.
- The result is a JSON object that **exactly** matches the pinned output schema, including
  every required field the model will cite. Shape drift is the top cause of
  `422 tool_result_invalid`; a contract-conformance test is mandatory.
- Never ship raw Search/API envelopes to the model unless the declared schema is exactly
  that envelope. Normalize to the compact, citation-ready result the model expects.
- No automatic retry of a non-idempotent tool. A denied result is terminal for that call.
- Tool arguments and results have size limits; a slow tool must stay within the pinned
  timeout. Late results after timeout/cancel are rejected.
- Every mutation needs a unique `Idempotency-Key`.

## 6. Run loop

Plan the serverless-safe loop:

1. `POST /v1/conversations` with the app's opaque `endUserId`.
2. `POST /v1/conversations/{id}/messages` to start exactly one run.
3. Poll `GET /v1/runs/{id}` (or use SSE when the deployment supports it). Read
   `run.status` and `pendingToolCalls`.
4. For each pending call: execute the app handler, then
   `POST /v1/runs/{id}/tool-calls/{toolCallId}/result` with
   `{status:"success"|"error"|"denied", result?, error?, durationMs?}`.
5. Keep polling until a terminal status: `completed`, `failed`, `canceled`, `timed_out`,
   or `executor_lost`.
6. On abandon, `POST /v1/runs/{id}/cancel`; do not leave the only active run stuck.

Rules:

- One active run per conversation; a second message returns `409 run_in_progress`.
- `createMessage` requires a published AgentVersion; otherwise it returns
  `409 manifest_not_ready` before creating a run.
- `waiting_for_tool` means the app must act; it is not a terminal state.
- Failed, canceled, timed-out, and executor-lost runs release billing and are free.
- Prefer polling as the guaranteed path. SSE is optional and deployment-gated; a stream
  ticket exposes text/status only, never tool arguments/results.
- Do not hold a Lambda request open for the whole run. The run must be advanced by a
  server-owned trigger (ForLoop Scheduler, the optional SQS background-jobs queue, or a
  platform worker), not by a browser tab. The browser may poll app status or receive
  realtime updates for UX only; closing the page must not stop the run.

## 7. Skills

Plan the skill overlay:

- Platform catalog skills are ForLoop-reviewed and installed by pinned version.
- Custom skills enter quarantine as upload/draft/import, then scan, dry-run test, owner
  approval, publish immutable version, and install. Never auto-install a draft.
- Install/enable/disable/uninstall/rollback each write an immutable `SkillSetRevision`;
  in-flight runs stay on their pinned revision. There is no public `/v1` update endpoint:
  install a newer published version, or use the console update action.
- Limits and prerequisites come from the contract (20 skills, 32 KB `SKILL.md`, 256 KB
  total, 64 files; platform global disable wins). Fail closed on `skill_limit_exceeded`,
  `skill_prerequisite_missing`, `skill_not_ready`, or `skill_scan_blocked`.
- The sprint-space **AI Agent Skills** pane is owner-only and read-only. It shows source,
  version, enabled state, prerequisites, and token estimate, and links to the aiagent
  console. All install/enable/disable/authoring happens in the console, not the pane.

## 8. Usage and billing

Plan an owner-only usage view and an end-user-visible progress/cost disclosure:

- `GET /v1/usage` returns tokens, FLC charged/pending, runs, conversations, summaries,
  by-model/by-day rollups, and the live wallet balance/spend cap.
- Payer is `APP:<appPublicId>` from the assertion, never the request body.
- Price is per 1,000 tokens; the catalog/modelRates are authoritative. Failed runs are
  free. Show the effective price and free-on-failure behavior before the first run.
- Funding and the spend cap are owner actions on the platform Credits page. The planner
  and the app cannot move funds.

## 9. Integration brief extension

Use the standard brief plus:

```text
- Service: aiagent (<agentId>), kind: system, contract version: 1.0.0
- Base URL: <from contract>
- Auth: app credential (flc_app_) -> POST /api/opencode/a2a/connections/<id>/assertion -> Authorization: Bearer <assertion>
- Connection: <real app-subject connection id or "pending owner approval">
- Scopes: <exactly the aiagent.* scopes used>
- Agent: one app/env; draft -> publish immutable version; manifest tools public/non-internal
- Skills: <platform/custom ids + pinned versions>; install at activation; console authoring
- Tool bridge: app owns execution; pendingToolCalls -> submit_tool_result; result matches output schema
- Run loop: conversation -> message/run -> poll get_run -> execute tools -> terminal; cancel on abandon
- Streaming: polling guaranteed; SSE optional/deployment-gated
- Usage: GET /v1/usage; APP wallet; per 1,000 tokens; failures free; spend cap on Credits
- Generated type: backend/src/generated/aiagent-contract.d.ts
- Template module: backend/src/forloop/aiagent/
- Errors: manifest_not_ready | tool_not_available | run_in_progress | tool_call_conflict | tool_result_invalid | insufficient_balance | spend_cap_exceeded | insufficient_scope | contract_version_*
- Error envelope: flat {error, message, requestId}; preserve requestId; never log secrets/tool payloads.
- Acceptance: cited/final answer, tools executed by app, no 422, usage increases, second user isolated
```

## 10. Story split

Plan these stories (combine only when genuinely small):

1. **Connection + wallet + app readiness** — app-subject connection, funded app wallet,
   spend cap, A2A lane enabled, manifest tools declared.
2. **Agent + activation** — draft, publish, owner-only activation, versions, usage link.
3. **Skills** — platform/custom install, scan/test/publish, enable/disable/rollback, console
   link; read-only sprint summary.
4. **Run + tool bridge** — conversation/message, pending tool loop, result schema
   conformance, polling, cancel, terminal/error states.
5. **App UX** — chat/progress, citations/tool activity, history, owner usage; second-user
   isolation.
6. **Verification** — contract fixture, tool-result conformance, failed-run-free, 409/410
   negatives, live activation/run/usage E2E.

Assign implementation to `forLoopDeveloper`; validation to `forLoopTester`; deployment and
smoke to `forLoopDevops`. Dispatch with `forloopAgentQuery` only after the plan is
approved. The planner never edits app code.

## 11. Verification and acceptance

- [ ] Discovery/contract are quoted; generated type and template module exist.
- [ ] App-subject connection approved; app wallet funded; spend cap understood.
- [ ] Agent draft/publish succeeds; `manifest_not_ready` and `tool_not_available` paths
      are handled with exact repair steps.
- [ ] Every app tool has an input schema; every cited-result tool has an output schema;
      a real result passes the pinned output schema; no `422 tool_result_invalid`.
- [ ] Conversation/run reaches `completed`; pending tool calls are executed by the app;
      one active run rule is enforced; cancel works.
- [ ] Failed/canceled/timed-out runs are free; `502`/`402`/`409` paths are surfaced.
- [ ] Skills install/enable/disable/rollback work; sprint pane is read-only; console
      authoring is reachable.
- [ ] Usage increases in tokens/FLC and is visible to the owner; another user cannot read
      the conversation or run.
- [ ] No provider/model key, credential, assertion, or raw transcript leaks to the
      browser/logs.

## Example

User: "Add an AI assistant that answers questions about our orders and can look up an order."

Plan: run `core-service-discovery`; load this skill because the app needs a conversational
assistant with app tools, not an A2A target. Pin `aiagent` 1.0.0; request the app-subject
connection with the needed scopes; fund the app wallet; plan the manifest's `get_order`
tool with an exact input schema and an output schema for cited results; plan activation
(draft, publish agent, then install prerequisite-bearing catalog skills), the
conversation/run loop with a backend tool bridge, polling progress, owner usage, and the
read-only sprint skills pane with a working console link. Do not plan
`app_request`, a peer form, or a custom LLM runtime.

## Rules

- `aiagent` is the runtime; never build a custom LLM loop or store a model provider key.
- App owns end-user identity, UI, data, and tool execution; aiagent owns runs and billing.
- The app manifest is the tool catalog; tools must be public/non-internal with schemas.
- A tool result must match the pinned output schema exactly; normalize, do not leak raw
  service envelopes.
- Connection approval is owner-only; the planner requests and reads, never approves.
- Never invent a service, endpoint, scope, version, price, state, or error.
- Never plan a user-subject connection for an app-owned assistant, or an app-subject
  connection for user data.
- Never use `X-Forloop-Subject`/`X-A2A-User-Authorization` for aiagent; it is app-subject
  only.
- Never put credentials, assertions, app credentials, tickets, or raw transcripts in a
  story, chat, log, or browser.
- Polling is guaranteed; SSE is optional. Fail closed if the contract, type, module,
  connection, or manifest readiness is missing.
