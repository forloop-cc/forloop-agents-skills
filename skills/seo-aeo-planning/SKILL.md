---
name: seo-aeo-planning
description: >
  Plan public discoverability for a ForLoop user application: classify every
  route as public or private, require per-route metadata, generated robots.txt,
  sitemap.xml and llms.txt, truthful structured data, AI-crawler access, and
  post-deploy verification. Use when planning an app with a landing page,
  pricing, docs, blog, store, public API, or any page users can reach without
  signing in. Do not use for private admin screens, authenticated-only routes,
  local SEO, paid ads, or ranking-factor speculation.
license: MIT
compatibility: opencode
metadata:
  audience: planners
  workflow: planning
---

## What I do

I turn "the app needs a public page" into a planned discoverability baseline
that the Developer and Tester can build and verify. I use the project template
as the implementation baseline, then add the app-specific route and content
decisions.

I cover SEO (crawl, index, canonical, sitemap), GEO/AEO (AI answer engines,
initial HTML, citability, entity/schema signals), and the measurement story.
I do **not** promise rankings or citations.

## When to use me

Use me while planning when any surface is public:

- A marketing home, pricing, store, docs, blog, changelog, or public API page.
- A page a signed-out user can reach.
- A page that should appear in Google, ChatGPT, Claude, Perplexity, Gemini, or
  AI Overviews.
- A new app surface inventory, even if the initial answer is "private only".

Do **not** use me for:

- Admin, account, checkout, success, auth callback, or other signed-in routes
  beyond recording their noindex disposition.
- Local business/GBP/NAP work, paid media, or generic link building.
- Building the app yourself. I am planning-only.

## Non-negotiable model

Every route gets exactly one classification:

| Classification | Meaning | Discovery behavior |
|---|---|---|
| `public` | Safe for anonymous users and search/AI crawlers | Indexable, in the sitemap and `llms.txt` |
| `private` | Login, account, admin, checkout, auth, health, or internal data | Noindex, no sitemap/`llms.txt` entry |
| `not-applicable` | No page or not part of this app | Do not create a URL |

Unknown routes default to **private**. Never infer "public" from the fact that
the SPA currently renders it.

The implementation is the same in the user application's **dev** and **prd**
deployments. Do not add environment-specific SEO branches to the app. Dev
access control is a separate platform concern and is out of scope for this
skill.

## How to use me

### 1. Build the route inventory

Read the approved app surface inventory and the template routes. Add a
`Discoverability` column (or a separate table) with:

| Screen | Route | Class | Indexable | Canonical | Sitemap | Notes |
|---|---|---|---|---|---|---|
| Home | `/` | public | yes | deployment origin | yes | Product proposition |
| Pricing | `/pricing` | public | yes | deployment origin | yes | Real prices only |
| Health | `/health` | private | no | none | no | Operational endpoint |
| Users | `/users` | private | no | none | no | Signed-in data |

For every route, record the **states** that affect discovery:

- signed-out vs signed-in view;
- empty/loading/error states that must not replace the real page;
- redirects and their final URL;
- whether a page reuses another page's content (duplicate risk).

The Planner must get user approval for the route classification before creating
the stories.

### 2. Set the canonical origin

The canonical origin is the deployed frontend origin for that app environment.
Do not hardcode a platform host or a `.cc` host in the app.

- The pipeline supplies the deployment origin; local builds use a local
  fallback only.
- Canonical URLs must be absolute, final, and fetchable.
- Never canonicalize to a redirect.
- One canonical identity per content page. Do not let an alias host compete.
- Do not emit a localhost canonical from a deployed build.

If the app has a custom domain and a platform host, choose one canonical origin
explicitly and make the other redirect or stay out of the discovery assets.

### 3. Require the template baseline in the story

The project template owns the mechanism. Public pages get:

- a route entry in `frontend/src/seo/routes.json` with title, description,
  priority, and public classification;
- the shared `Seo` component mounted in the app shell;
- root `index.html` metadata plus the no-JS fallback injected by Vite;
- generated `robots.txt`, `sitemap.xml`, and `llms.txt` from the route registry;
- a truthful `WebSite` / `Organization` / page JSON-LD graph;
- absolute Open Graph/Twitter metadata only when real assets exist;
- an answer-first H1 and a 40–80 word direct answer near the top;
- factual pricing, limits, security, and integration statements where relevant.

The Developer story must reuse the template module. A bespoke metadata system,
hand-edited generated files, or a second route list is a defect.

### 4. Plan the content for citation

For each public page, state:

- the exact question the page answers;
- the direct answer in the first 40–80 words;
- the named entity (product, company, author, place);
- the concrete facts (price, limit, date, availability, constraint);
- the internal links that support the claim;
- the source or first-hand evidence for any number.

Do not plan superlatives, invented benchmarks, fake reviews, fake FAQs, or
"AI-only" pages. One useful page serves humans and agents.

### 5. Plan private routes

Private routes get:

- a page-level `noindex` instruction in the route registry;
- no sitemap entry and no `llms.txt` entry;
- a generated `robots.txt` Disallow for the private path/prefix;
- no public canonical or social preview;
- authentication/authorization owned by the app or platform, not by hiding the
  URL;
- no private data in a public schema or metadata field.

If an app has **no public routes**, the plan still records the route inventory
and the explicit noindex decision. Do not create an empty sitemap just to have
one.

### 6. Hand off to the development team

Create or update the discoverability story with the exact files and checks.
Keep the story small enough for one Developer pass:

| Story | Scope |
|---|---|
| Public route inventory + registry | `routes.json`, route titles/descriptions, public/private classification |
| Shared SEO surface | `Seo` component, helpers, root HTML metadata, Vite injection |
| Generated discovery assets | `robots.txt`, `sitemap.xml`, `llms.txt`, build/deploy guard |
| Content/AEO | Public page copy, answer-first sections, schema facts |

The story must include:

1. the exact route(s) and classification;
2. the exact source files to change;
3. acceptance criteria for local build output;
4. raw-HTTP checks for the Tester/DevOps;
5. a note that dev and prd use the same app behavior.

### 7. Verification belongs in the story

Do not mark a SEO story done from source code alone. Require evidence from the
built or deployed output:

- `robots.txt` is correct and references the sitemap;
- `sitemap.xml` contains every public route and no private/unknown route;
- `llms.txt` lists public canonical pages only;
- public page HTML has title, description, canonical, robots, OG/Twitter, and
  JSON-LD in the initial response when the platform supports initial HTML;
- private/unknown routes are noindex and absent from the sitemap;
- no localhost or platform-internal URL appears in generated assets;
- raw-HTML checks are performed by the Tester or DevOps, not the Planner.

The template's SPA limitation must be stated honestly: runtime metadata and
root-shell metadata are implemented now; per-route initial HTML for every SPA
route requires a platform prerender/SSG capability. Do not claim otherwise.

## Planning output template

Add this to the sprint plan or the app surface inventory:

```markdown
## Public Discoverability

- App deploy environments: dev and prd (same behavior)
- Canonical origin: <deployment origin or explicit custom-domain rule>
- Public routes: <route, title, description, sitemap priority>
- Private routes: <route, why private, noindex expected>
- Unknown routes: noindex
- Generated assets: robots.txt, sitemap.xml, llms.txt
- Structured data: WebSite + Organization + page metadata
- OG image: <real raster asset or "not planned">
- AI crawler policy: <allow public pages; no private data>
- Measurement: <prompt panel / AI referrals / monthly review>
- SPA limitation: <root-shell only / platform prerender required>
```

## Example story

```text
Title: Add public discoverability for the landing and pricing pages

Scope:
- Classify `/` and `/pricing` as public; `/users`, `/checkout`, `/success`,
  `/auth/*`, `/admin/*`, and `/health` as private.
- Add both public routes to frontend/src/seo/routes.json.
- Reuse the template Seo component and generated robots/sitemap/llms pipeline.
- Add the real product description, pricing facts, and WebSite/Organization
  JSON-LD; do not invent prices or claims.

Acceptance criteria:
1. Built sitemap contains exactly `/` and `/pricing` with absolute URLs.
2. Built robots.txt references the sitemap.
3. Built llms.txt lists only the two public pages.
4. Private routes are noindex and absent from both discovery files.
5. No localhost, dev-only host, token, or internal id appears.
6. Tester verifies the built output and, after deploy, the deployed URLs.

Use forloopStoryTemplate({ templateSlug: "basic-task", ... }) for the story and
forloopStoryUpdate to attach the approved route inventory.
```

## Rules

- **No public route without a class.** Public, private, or not-applicable.
- **No secret pages in discovery files.** Ever.
- **No fake schema or metrics.** Truthful Organization, WebSite, and page data.
- **No app-level env branching for SEO.** Dev and prd use the same behavior.
- **No app-level dev login gate from this skill.** That is a platform concern.
- **No localhost canonical.** The deploy guard must reject it.
- **No ranking promises.** Report evidence and coverage, not outcomes.
- **No implementation by the Planner.** Hand off exact stories and checks.

## Checklist

- [ ] Public/private route inventory approved by the user
- [ ] Canonical origin chosen for the app deployment
- [ ] Public routes have title, description, and answer-first copy
- [ ] Private routes have noindex and no discovery entries
- [ ] Generated assets and template reuse are in the story
- [ ] Truthful schema/entity facts named
- [ ] OG image disposition recorded
- [ ] SPA initial-HTML limitation stated
- [ ] Tester/DevOps verification steps included
- [ ] No app-level dev gate, secrets, or localhost in scope
