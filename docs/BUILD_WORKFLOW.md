# The FC-IS Build Workflow

One idea → production SaaS in eight phases. Never skip a phase. Never ask AI to build the whole product in one prompt.

The reason is simple: AI is excellent at executing a bounded task and poor at owning the plan. Each phase shrinks the step size and gives you a gate to verify before moving on.

```
1 Mock → 2 Acceptance → 3 Go skeleton → 4 Data layer → 5 Flow-by-flow → 6 QA → 7 Security → 8 UX → Ship
```

## Ground rules

- **Human owns:** what to build, what not to build, taste, scope, acceptance criteria, data-model trade-offs, security posture, anything touching money, and what "done" means.
- **AI owns:** execution inside the plan.
- **One phase per step.** Stop at each exit gate and get approval before advancing.
- **Verified, not read.** Click it, curl it, render it, test it.
- **Real data only.** If the database is unreachable, fail loudly. Fixtures are for tests, not production.
- **The stack is fixed unless deliberately overridden:** Go (net/http + chi), Go `html/template`, htmx (CDN), Tailwind (CDN), vanilla JS when needed, MariaDB 10.6+ / MySQL, sqlc. No React by default, no ORM, no npm/build step.

## Dynamic components with htmx

Server-rendered pages are the default. When a screen needs a dynamic component, use htmx (CDN, no build step) instead of a client-side framework.

- The template declares the interaction with `hx-get` / `hx-post` / `hx-put` / `hx-delete`, `hx-target`, `hx-swap`, `hx-trigger`, plus `hx-indicator` and `hx-confirm` for loading and confirmation states.
- The Go handler receives the request and returns an HTML partial from `templates/partials/`. htmx swaps the returned HTML into the target element.
- State stays on the server. No client-side store, no JSON API contract, no npm.
- Good fits: live search, inline edit, modals, tabs, polling, dependent form fields, validation errors, and confirming destructive actions.
- Partials are named for their swap target: `task-rows.html` renders `<tr>` rows, `error-toast.html` renders a `<div>`.
- Use vanilla JS only for what HTML and htmx cannot express (clipboard, drag and drop, canvas, complex local-only widgets).
- Plain links and forms must still work without JavaScript. htmx is progressive enhancement.
- If the product genuinely requires a rich SPA, treat React as an explicit, case-by-case exception and get human approval first.

## Phase 1: Mock first

**Goal:** get the product's interface and behavior fully right in the cheapest possible medium.

**Deliverables in `mock/`:**

- `index.html` (and any other screens): HTML templates only
- `app.js`: behavior and state
- `content.js`: every string in one place
- `data.js`: fixture data

**Rules:**

- Tailwind via CDN. Prototype dynamic interactions with minimal vanilla JS in the mock (there is no server yet). In Phase 3 those components become htmx partials. No npm, no bundler, no framework.
- Every screen and flow from the idea exists and works with fixture data.
- All visible text lives in `content.js`. All fixtures live in `data.js`.
- No backend calls. No build step.
- Keep HTML structure, strings, logic, and data separated so the mock can move to any stack later.

**Exit gate:**

- [ ] Opens in a browser with no console errors.
- [ ] Every flow is clickable end to end.
- [ ] Human approves the mock before Phase 2.

## Phase 2: Acceptance criteria

**Goal:** define "done" in a form both a human and an AI can check.

**Deliverable:** `ACCEPTANCE.md`, created from [ACCEPTANCE_CRITERIA_TEMPLATE.md](ACCEPTANCE_CRITERIA_TEMPLATE.md).

**Rules:**

- 1–2 pages, human-readable. Not a forty-page BRD.
- Every criterion is a testable outcome (Given/When/Then or a checklist item).
- Include error, empty, and loading states. Include explicit non-goals.
- This file is the source of truth for Phase 6 QA.

**Exit gate:**

- [ ] Every primary flow has acceptance criteria.
- [ ] Human approves `ACCEPTANCE.md`.

## Phase 3: Go skeleton

**Goal:** stand up the real FC-IS Go project and move every mock page into server-rendered templates, with no data wiring yet.

See the full directory structure in [FC-IS_Methodology.md](FC-IS_Methodology.md).

**Rules:**

- `cmd/server/main.go` is the only entry point.
- Port every mock screen into `templates/pages/` and layouts; extract `templates/partials/` for repeated fragments and htmx swap targets.
- Router + template renderer + config only. No database. No business rules.
- Handlers are thin: parse input → hand view data to template → render.
- Templates are display-only. No calculations or business logic.
- Dynamic components use htmx: the handler returns an HTML partial from `templates/partials/`; markup uses `hx-get`, `hx-post`, `hx-target`, `hx-swap`, and `hx-trigger`. Use vanilla JS only for what htmx cannot express.
- `internal/db/` stays an empty placeholder until Phase 4.

**Exit gate:**

- [ ] `go run ./cmd/server` starts the server.
- [ ] Every mock screen renders from Go with no console errors.
- [ ] Dynamic components swap HTML partials via htmx with no client-side state framework.
- [ ] No business-rule `if` statements in handlers; no calculations in templates.

## Phase 4: Data layer

**Goal:** build the schema-first data layer and pure business core before wiring any flow.

**Order:**

1. `sql/schema/001_init.sql`: the schema is the source of truth. Apply the migration to the local database.
2. `sql/queries/*.sql`: annotated sqlc queries.
3. `sqlc generate` → `internal/db/` (generated; read-only).
4. `internal/core/domain/`: domain structs + validating constructors.
5. `internal/core/rules/` and `internal/core/calc/`: pure rule functions + unit tests.
6. `internal/shell/http/mapper/`: mechanical `db ↔ core` conversions.
7. `internal/shell/db/conn.go`: connection and config.

**Rules:**

- No ORM. No business rules in SQL triggers. Never edit `internal/db/` by hand.
- Constructors validate. No nil pointers in the domain.
- No `time.Now()` in the core: pass time as a parameter.
- Core tests need no mocks and no database.

**Exit gate:**

- [ ] Migration applies cleanly (up and down).
- [ ] `sqlc generate` produces no errors.
- [ ] `go test ./internal/core/...` passes.
- [ ] No generated files edited by hand.

## Phase 5: Integrate flow by flow

**Goal:** connect the interface and data one user flow at a time so the AI never has to make assumptions across the whole app.

**For each flow, in order:**

1. sqlc query(s)
2. mapper
3. core rule/domain (pure + test)
4. thin handler + route
5. template/partial + htmx attributes (minimal vanilla JS only when htmx cannot express it)
6. verify: curl, browser, and/or test

**Rules:**

- Never integrate more than one flow in a step.
- Never ask for or produce the whole app's integration in one prompt.
- Check each flow against `ACCEPTANCE.md` before starting the next.

**Exit gate:**

- [ ] Each flow matches its acceptance criteria.
- [ ] Handler has no business-rule `if`s; the rule lives in the core.
- [ ] `go test ./...` passes.

## Phase 6: QA against acceptance criteria

**Goal:** prove the product matches what was promised.

Go through `ACCEPTANCE.md` line by line. For every criterion, test it and record evidence: command output, curl result, rendered HTML, screenshot. Fix one issue at a time and re-run.

**Exit gate:**

- [ ] Every acceptance criterion verified with evidence.
- [ ] Error, empty, and loading states checked.
- [ ] No regressions.

## Phase 7: Security pass

**Goal:** find and fix security issues before launch.

Audit against this checklist, fix every finding, and retest:

- **Auth & sessions:** magic-link tokens single-use, expiring, hashed at rest; cookies `HttpOnly` + `Secure` + `SameSite`
- **Access control:** every read/write checks ownership and permission (IDOR)
- **Input validation:** all input validated in the core; never trust client input
- **SQL injection:** sqlc parameterized queries only; no string-built SQL
- **XSS:** `html/template` escaping; never mark user data as `template.HTML`
- **CSRF:** protect state-changing requests
- **Secrets:** `.env` gitignored; no secrets in logs, templates, or error pages
- **Rate limiting:** auth, magic-link, and expensive endpoints
- **Error handling:** generic client errors; no stack traces or internals leaked
- **Headers:** CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame protection
- **Dependencies:** minimal, audited; no npm
- **Billing:** verify webhook signatures; idempotent webhooks; never trust client-side amounts

**Exit gate:**

- [ ] All findings fixed and re-tested.

## Phase 8: UX pass

**Goal:** turn a working product into one a real person wants to use.

Review every screen as a real user:

- Empty, loading, error, and success states exist and read clearly
- Copy is plain and specific; no placeholder text
- Mobile layout works; tap targets are usable
- Keyboard navigation and labels are accessible
- Destructive actions require confirmation
- Forms keep input on validation error; no dead ends

**Exit gate:**

- [ ] All UX issues fixed and re-verified.

## Ship defaults

- **Magic-link login** for everything: no passwords.
- **SMTP2GO** for transactional email.
- **Stripe** for payments, including idempotent webhooks.
- **Real data only:** if the database is unreachable, exit 1 and return 503. Never fall back to fixture data.
- **Deploy:** single Go binary + MariaDB on a cheap VPS.

## Anti-patterns (zero tolerance)

| Anti-pattern | Why it is banned | Correct location |
|---|---|---|
| Business validation in an HTTP handler | Shell becomes untestable, logic scattered | `core.NewXxx()` / `core/rules` |
| `time.Now()` in the core | Hidden side effect, flaky tests | Pass `time.Time` as a parameter |
| DB queries in the core | Core becomes untestable without a DB | `shell/http/handlers/` → sqlc |
| Calculations in templates | Presentation layer encroaches on business logic | `core/` function, pass the result in |
| JavaScript files, npm, or a build step | Violates the no-build mandate | htmx attributes + minimal vanilla JS |
| Editing `internal/db/` by hand | Regeneration overwrites it | Edit `sql/queries/` and regenerate |
| ORM (GORM, Ent, etc.) | Hides SQL and adds reflection magic | sqlc + mappers |
| React/Vue SPA by default | Huge surface area and a build pipeline | Server-rendered templates + htmx |
| Business rules in SQL triggers | Logic hidden from the core, untestable in Go | `core/rules/` |
| `panic()` in the core | Core must be predictable | Return errors always |
| Serving fixture data in production | Users see invented data | Fail loudly, return 503 |
