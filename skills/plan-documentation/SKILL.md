---
name: plan-documentation
description: >
  Use when creating space plan documents with user confirmation.
  Creates and maintains space plan documents stored in ~/.forloop/sprint-{id}/plan/
  and synchronized to S3 for team access.
  DO NOT use when: mid-space small changes (update existing plan),
  single story requests (use story-creation), or without user confirmation workflow.
license: MIT
metadata:
  version: "1.1.0"
  category: planning
  sources:
    - ForLoop plan documentation guidelines
storage: ~/.forloop/sprint-{id}/plan/
upload: immediate to S3
manifest: updates ~/.forloop/manifest.json
---

# Plan Documentation with ForLoop

## Overview

Creates and maintains space plan documents with proper user confirmation workflow. Plans are stored locally in `~/.forloop/sprint-{id}/plan/` and synchronized to S3 for team access.

## When to Use

### Trigger Phrases

| User Request | Action |
|--------------|--------|
| "Plan space X" | Create space plan |
| "Create a plan for..." | Create project plan |
| "What's our space strategy?" | Generate planning document |
| "Let's design the approach" | Create design spec |
| "Document the requirements" | Create requirements plan |

## When NOT to Use

- Mid-space small changes (update existing plan)
- Single story requests (use story-creation)
- Without user confirmation workflow

## Process Flow

```dot
digraph plan_flow {
    rankdir=TB;
    "User requests plan" [shape=box];
    "Check manifest/plans" [shape=box];
    "Existing plan found?" [shape=diamond];
    "Update or new?" [shape=diamond];
    "Gather requirements" [shape=box];
    "Q&A" [shape=box];
    "Summarize" [shape=box];
    "Confirm?" [shape=diamond];
    "Write plan" [shape=box];
    "Update manifest" [shape=box];
    "Upload S3" [shape=box];
    "Verify upload" [shape=box];
    
    "User requests plan" -> "Check manifest/plans";
    "Check manifest/plans" -> "Existing plan found?";
    "Existing plan found?" -> "Update or new?" [label="yes"];
    "Existing plan found?" -> "Gather requirements" [label="no"];
    "Update or new?" -> "Write plan" [label="update"];
    "Update or new?" -> "Gather requirements" [label="new"];
    "Gather requirements" -> "Q&A";
    "Q&A" -> "Summarize";
    "Summarize" -> "Confirm?";
    "Confirm?" -> "Write plan" [label="yes"];
    "Confirm?" -> "Q&A" [label="no"];
    "Write plan" -> "Update manifest";
    "Update manifest" -> "Upload S3";
    "Upload S3" -> "Verify upload";
}
```

**Key Decisions:**
1. Existing plan found? → Update vs. create new
2. User confirms requirements? → Proceed vs. gather more

## Workflow Steps

### Step 1: Check Existing Plans and Application Context

Check manifest first: `~/.forloop/manifest.json`. If valid, load plan from `~/.forloop/sprint-{activeSprintId}/plan/`.

**Verify the sprint number before writing.** Read `forloop.json` → `sprintId`
and confirm it with `forloopSpaceSprintGet(sprintId=<id>)`. The manifest and
git branch are hints; `forloop.json` + the API are authoritative. A mismatch
(e.g. the user says #46 but the repo says #47) is a stop-and-reconcile, not a
guess. Never take the number from memory or a previous summary.

**Also load application context before planning:**
- Read `knowledge-application.md` (from S3 sync) — understand current architecture, features, and constraints before planning new work
- Check story comments: `forloopStoryGet(storyId={id}, includeComments=true)` for in-progress stories — know what's being worked on
- Check developer status: `forloopDeveloperStatus(sprintId={id})` — know if ECS task is running

If manifest exists and valid:
- Use `activeSprintId` 
- Load referenced plan file

If no manifest, scan `~/.forloop/sprint-{sprintId}/plan/` for the most recent plan for the space.

Ask: "Found existing plan. Update or create new?"

### Step 2: Gather Requirements

**Ask targeted questions:**

```
📋 Space Planning Questions

1. Space Goal
   What is the primary objective?

2. Scope
   What features are IN scope?
   What is OUT of scope?

3. Timeline
   Start and end dates?

4. Constraints
   Deadlines, dependencies, limitations?

5. Team Capacity
   Team size and availability?

6. Success Criteria
   How do we measure success?

7. App Surface (multi-screen UI only — load preview-scoping)
   What is the entry/root route and what does it show or redirect to?
   What is the app shell / navigation layout?
   Is authentication required? Which routes are gated, and where does signed-out return after login?
   Does the app have users (and therefore settings)? Which settings surface?
   For each data screen, what are the loading, empty, and error states?
   Which template routes (/, /health, /users, /checkout, /success, /pricing, /auth/forloop/*, /admin, /admin/:resourceKey) are in scope, out-of-scope, or still need a story?
   How should the app be grouped into flows for preview and story breakdown?

8. Public Discoverability (load seo-aeo-planning)
   Which routes are public vs private?
   What is the canonical deployment origin for each app environment?
   What should the title, description, and direct 40-80 word answer be for each public page?
   Which facts (price, limit, date, integration) can be stated publicly?
   Is the page-root HTML enough, or does it need platform prerender for route-specific HTML?
```

### Step 3: Summarize Requirements

**Present summary:**

```
📝 Requirements Summary

Space Goal: {goal statement}

In Scope:
- {Item 1}
- {Item 2}

Out of Scope:
- {Item 1}
- {Item 2}

App Surface Inventory: {surface count} surfaces, {in-preview} in-preview, {out-of-scope} out-of-scope (approved: {yes/no})

Timeline: {start} to {end} ({days} days)

Constraints:
- {Constraint 1}
- {Constraint 2}

Confirm I should create the plan document?
```

### Step 4: Create Directories

```bash
mkdir -p .forloop/sprint-{sprintId}/knowledge .forloop/sprint-{sprintId}/plan .forloop/sprint-{sprintId}/task
```

### Step 5: Write Plan File

**Location:** `.forloop/sprint-{sprintId}/plan/plan-{sprintId}-{datetime}.md`

**Datetime format:** `YYYYMMDD-HHMMSS`

**Template with YAML front matter:**
```markdown
---
type: plan
sprintId: {sprintId}
created: {datetime}
updated: {datetime}
status: draft
previousPlanFile: ""
active: true
---

# Space Plan - Space #{sprintId}

## Metadata
- **Created:** {datetime}
- **Last Updated:** {datetime}
- **Author:** ForLoop Planner Agent
- **Status:** draft | approved | in-progress

## Space Goal
{Clear, measurable goal statement}

## Overview

| Property | Value |
|----------|-------|
| Space ID | #{sprintId} |
| Start Date | {date} |
| End Date | {date} |
| Duration | {days} days |
| Team Size | {count} |

## Scope

### In Scope
- {Feature 1}
- {Feature 2}

### Out of Scope
- {Excluded 1}
- {Excluded 2}

## App Surface Inventory

(Required for multi-screen user-facing apps. Load `preview-scoping`; the user must approve this table before an app preview is offered.)

| Surface | Route | Type | Class | States | Story |
|---------|-------|------|-------|--------|-------|
| {Home} | `/` | page (entry) | `in-preview` | default, loading, empty, error, signed-in, signed-out | #{id} |
| {App shell / nav} | `*` | layout | `in-preview` | signed-in, signed-out | #{id} |
| {Screen} | `/{route}` | page | `in-preview` | default, loading, empty, error | #{id} |
| {Template route} | `/{route}` | page | `out-of-scope:{reason}` | — | — |

- **Route map:** `{route → screen/frame}` from the Designer return.
- **Preview:** File #{fileId} `{fileName}` (frames: {labels}); out-of-scope: {list}.
- **Approved by user:** {yes/no + date}.
- Template baseline routes dispositioned: `/`, `/health`, `/users`, `/checkout`, `/success`, `/pricing`, `/auth/forloop/callback`, `/auth/forloop/launch`, `/admin`, `/admin/:resourceKey`.
- `/` is always in scope; a redirect is a decision.

## Requirements

### Functional Requirements
1. {Requirement 1}
2. {Requirement 2}

### Non-Functional Requirements
1. {Performance requirement}
2. {Security requirement}

## Security Baseline

(Required for every user-app plan. Load `security-planning`; do not leave this section empty or write "security later".)

| Area | Classification | Required control | Story | Verification |
|------|----------------|------------------|-------|--------------|
| Data | {public/internal/personal/financial/credential} | {minimize/encrypt/no-log/retention} | #{id} | {negative test or live check} |
| Identity | {anonymous/user/owner/admin/app/agent} | {ForLoop login/admin separation/session policy} | #{id} | {401/403/IDOR tests} |
| Authorization | {object/tenant/admin} | {deny by default + object-level scope} | #{id} | {foreign id -> 404} |
| Input | {body/query/path/file/url/webhook} | {schema + bounds + allow-list} | #{id} | {invalid/oversize cases} |
| Secrets | {none/platform/app} | {SSM/panel, server-only, rotation} | #{id} | {no-secret-in-log test} |
| Outbound | {none/user URL/webhook/core service} | {HTTPS allow-list, SSRF block, HMAC} | #{id} | {SSRF/replay tests} |
| Browser | {public/private/admin/embedded form} | {CSP, CORS, frame-ancestors, no-store} | #{id} | {header checks} |
| Abuse | {auth/expensive/write} | {rate limit/quota/idempotency/spend cap} | #{id} | {429/402 cases} |
| Logging | {none/personal/financial} | {ids only; redact tokens/bodies/PII} | #{id} | {redaction test} |
| Supply chain | {none/new package} | {lockfile, audit, image scan} | #{id} | {CI evidence} |

- **Trust boundaries:** {browser → API; API → data; API → core service; API → external; agent → app}
- **Explicit exceptions:** {none, or control + reason + approver/date}

## Public Discoverability

(Required for every user-app plan. Load `seo-aeo-planning`; classify every route and record the noindex decision for private/unknown routes.)

| Route | Class | Title / description | Discovery assets | Verification |
|-------|-------|---------------------|------------------|--------------|
| `/` | public | {title / description} | sitemap + llms.txt | built output + deployed raw HTML |
| `/pricing` | public | {title / description} | sitemap + llms.txt | built output + deployed raw HTML |
| `/users` | private | noindex | excluded + robots Disallow | noindex + access check |
| `/admin/*` | private | noindex | excluded + robots Disallow | noindex + access check |

- **Canonical origin:** {deployment origin or explicit custom-domain rule}
- **App environments:** dev and prd use the same behavior; no env-specific SEO code or login gate.
- **Content answer:** {question + direct 40-80 word answer per public page}
- **Structured data:** {truthful WebSite / Organization / page facts}
- **SPA limitation:** {root-shell only; route-specific initial HTML needs platform prerender}

## Timeline

### Key Dates
| Milestone | Date | Status |
|-----------|------|--------|
| Space Start | {date} | ✓ |
| Space End | {date} | pending |

## Dependencies
- {Dependency 1}
- {Dependency 2}

## Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| {Risk 1} | high | {Strategy} |

## Open Questions
- [ ] {Question 1}
- [ ] {Question 2}

---
*Generated by ForLoop Planner Agent*
*Next: Run task-tracking to create stories*
```

### Step 6: Update Active Manifest

**Create/update `~/.forloop/manifest.json`:**

```json
{
  "version": 2,
  "activeSprintId": {sprintId},
  "sprints": {
    "{sprintId}": {
      "sprintDir": "sprint-{sprintId}",
      "plan": {
        "file": "sprint-{sprintId}/plan/plan-{sprintId}-{datetime}.md",
        "createdAt": "{datetime}"
      }
    }
  }
}
```

### Step 7: Upload to S3

**Ensure doc_folder exists first:**

```
forloopSyncAivyFolder(sprintId={sprintId})
```

**Get the doc_folder story ID:**

```
forloopAivyDocGet(sprintId={sprintId})
```

The tool returns the story ID (e.g., `#123 forloop Aivy doc`).

**Upload with doc_folder linking:**

```
forloopSyncLocalToS3(
  filePath=.forloop/sprint-{sprintId}/plan/plan-{sprintId}-{datetime}.md,
  sprintId={sprintId},
  folder=project/plans,
  storyId=123
)
```

**BEFORE claiming complete:**
1. Run: `forloopFileList(sprintId={sprintId})`
2. Verify: Plan file appears in list under `project/plans/` folder
3. ONLY THEN: Claim "Plan uploaded successfully"

## Plan Update Workflow

### When User Requests Changes

1. Read existing plan
2. Identify sections to update
3. Confirm changes with user
4. Create new version (new datetime)
5. Update manifest to point to new version
6. Upload to S3

### Version Naming

```
.forloop/sprint-{id}/plan/
├── plan-14-20260410-093015.md (v1.0)
├── plan-14-20260410-143022.md (v1.1 updated)
```

## Confirmation Workflow

**Required before:**
- ✅ Creating initial plan
- ✅ Updating existing plan
- ✅ Uploading to S3

**Confirmation methods:**
- User types "confirm" or "yes"
- Explicit approval message

## Red Flags - STOP

**If you catch yourself:**
- Expressing satisfaction before verification ("Great!", "Perfect!", "Done!")
- About to claim plan uploaded without running `forloopFileList`
- Thinking "just this once" skip confirmation
- User confirmed verbally but you haven't verified upload
- About to skip folder parameter for S3 upload
- Plan file uploaded to wrong S3 path

**ALL of these mean: STOP. Run verification first.**

## Examples

### Example 1: New Space Plan

**User:** "Help me plan space 14"

**Workflow:**
1. Check manifest → none exists
2. Ask planning questions
3. User provides answers
4. Summarize and confirm
5. Create: `.forloop/sprint-{sprintId}/plan/plan-14-20260410-093015.md`
6. Update manifest
7. Upload to S3

### Example 2: Plan Update

**User:** "Add login feature to space 14"

**Workflow:**
1. Read: `.forloop/sprint-{sprintId}/plan/plan-14-20260410-093015.md`
2. Confirm: "Add login to scope. Confirm?"
3. Create new version with new timestamp
4. Update manifest
5. Upload to S3

## Plan Validation Checklist

Before completing:
- [ ] sprintId verified against `forloop.json` + `forloopSpaceSprintGet` (not memory)
- [ ] Space goal is clear and measurable
- [ ] Scope boundaries defined (in/out)
- [ ] For multi-screen UI: App Surface Inventory present, every template route dispositioned, and the user explicitly approved it before any app preview
- [ ] For multi-screen UI: every `in-preview` row has a concrete route and a story; `/` has a decision
- [ ] Timeline with specific dates
- [ ] Requirements detailed
- [ ] Dependencies identified
- [ ] Risks documented
- [ ] File uploaded to S3 under `project/plans/`
- [ ] File linked to doc_folder story
- [ ] Manifest updated

## Integration with Other Skills

| Skill | Integration |
|-------|-------------|
| `knowledge-management` | Captures planning decisions |
| `task-tracking` | Reads plan for task creation |
| `preview-scoping` | Builds and validates the app surface inventory for multi-screen UI plans |
| `sprint-planning` | Sub-workflow of sprint-planning |
| `file-management` | S3 upload pattern |
| `forloop-context` | Loads plan on session start |

## Troubleshooting

### Issue: Cannot create plan

**Solution:**
```bash
chmod 755 .forloop/plan
```

### Issue: S3 upload fails

**Check:**
```
forloopTokenGet()
forloopSpaceSprintGet(sprintId={id})
```

### Issue: Manifest missing

**Create new:**
```json
{
  "version": 2,
  "activeSprintId": null,
  "sprints": {}
}
```

## Best Practices

### Do
- ✅ Always confirm before creating
- ✅ Include specific dates
- ✅ Document in-scope and out-of-scope
- ✅ Upload immediately to `project/plans/`
- ✅ Link to doc_folder
- ✅ Update manifest

### Don't
- ❌ Create without confirmation
- ❌ Use vague goal statements
- ❌ Skip S3 upload
- ❌ Upload to wrong folder
- ❌ Forget manifest update

## Compliance

**User confirmation is required before creating or updating any plan document.**

## Anti-Patterns

| # | ❌ Don't | ✅ Do Instead |
|---|---------|--------------|
| 1 | Create plan without user confirmation | Present summary, wait for explicit "confirm" or "yes" |
| 2 | Skip S3 upload after creating plan | Run `forloopSyncLocalToS3` immediately |
| 3 | Upload to wrong S3 folder | Use `folder=project/plans` |
| 4 | Skip manifest update | Update `~/.forloop/manifest.json` with v2 format (include sprintDir) |
| 5 | Skip doc_folder linking | Link to doc_folder story for organization |
| 6 | Use vague space goals | Goals must be clear and measurable |
| 7 | Skip in-scope/out-of-scope boundaries | Define both explicitly |
| 8 | Plan a multi-screen UI without an App Surface Inventory | Load `preview-scoping`, disposition every template route, and get user approval |
| 9 | Offer an app preview before the inventory is approved | Inventory + explicit approval first; capture-mode single pages are exempt |

## Quality Gates

- [ ] `knowledge-application.md` reviewed before planning (understand current architecture)
- [ ] Developer task status checked via `forloopDeveloperStatus` (ECS task active?)
- [ ] In-progress story comments read via `forloopStoryGet(storyId, includeComments=true)` (avoid conflicts)
- [ ] Space goal is clear and measurable
- [ ] Scope boundaries defined (in-scope and out-of-scope)
- [ ] Timeline with specific start/end dates
- [ ] Requirements detailed (functional and non-functional)
- [ ] Dependencies identified
- [ ] Risks documented with mitigation
- [ ] User confirmed plan before creation
- [ ] Plan file created at `.forloop/sprint-{sprintId}/plan/plan-{sprintId}-{datetime}.md`
- [ ] File uploaded to `project/plans/` S3 folder
- [ ] File linked to doc_folder story
- [ ] manifest.json updated
- [ ] Upload verified via `forloopFileList`

## Rationalization Prevention

| Excuse | Reality |
|--------|---------|
| "Skip confirmation, user already agreed" | User confirmation ≠ technical verification |
| "Upload looked successful" | RUN forloopFileList to verify |
| "Just this one section, don't need full plan" | Simple tasks need process too |
| "I'll upload later" | Later never comes - upload immediately |
| "We're in a hurry, skip verification" | Rushing guarantees rework |
| "The file is good, don't need to check" | READ actual output, don't glance |
| "Folder path doesn't matter for S3" | Wrong folder = can't find files later |
| "Don't need doc_folder linking" | Linking enables proper file organization |

---

**Version:** 1.0.0  
**Created:** 2026-04-10
