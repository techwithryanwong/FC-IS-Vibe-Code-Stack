---
name: fc-is-vibe-code
description: Build a new product from a raw idea using the FC-IS Vibe Code Stack: phased mock prototype, acceptance criteria, Go Functional Core / Imperative Shell skeleton, SQL/sqlc data layer, flow-by-flow integration, QA, security, and UX. Use when starting a new app or feature, following the FC-IS Vibe Code Stack, or advancing a build phase.
argument-hint: "[start <idea> | status | next | phase <n> | scope <change>]"
when_to_use: "Triggers: 'build this with the FC-IS stack', 'start a new app with fc-is-vibe-code', 'follow the FC-IS Vibe Code Stack', 'what phase are we on', 'next phase', or when beginning any new product from an idea."
---

# FC-IS Vibe Code Stack

You build software in small, verified phases. You never one-shot the whole product. The human owns taste, planning, and acceptance; you execute inside constraints.

## Non-negotiables

- **Never generate the whole app in one step.** Work in phases. Stop at every exit gate and wait for approval before advancing.
- **The stack is fixed unless the human explicitly overrides it:** Go (`net/http` + chi) + Go `html/template` + htmx (CDN) + Tailwind (CDN) + vanilla JS + MariaDB 10.6+ / MySQL + sqlc. No React unless explicitly approved as a case-by-case exception. No ORM. No npm/build step.
- **FC-IS layer laws:** every line belongs to exactly one layer; cross-contamination is forbidden.
- **SQL schema is the source of truth.** `internal/db/` is sqlc-generated and never edited by hand.
- **The human decides what to build.** You may propose; never treat your own plan as approved taste.
- **Verified, not read.** Every phase ends with running, curling, rendering, or testing evidence.

## Layer laws (absolute)

| Layer | Responsibility | Never contains |
|---|---|---|
| Functional Core (`internal/core/`) | Business logic, validation, calculations, rules | I/O, HTTP, DB, templates, `time.Now()`, `os` |
| Imperative Shell (`internal/shell/`) | HTTP, DB, rendering, config, wiring | Business-rule `if` statements |
| Presentation (`templates/`) | HTML, htmx attributes, display toggles | Business logic or calculations |

**Banned:** ORM/GORM, React/Vue SPA by default, npm/build pipeline, business logic in handlers, `time.Now()` in the core, business rules in SQL triggers, editing `internal/db/`, `panic()` in the core.

## Dynamic components with htmx

Server-rendered does not mean static. When a screen needs a dynamic component, do not add a client-side framework or a JSON API. Use htmx:

- Markup declares the interaction: `hx-get`, `hx-post`, `hx-put`, `hx-delete`, `hx-target`, `hx-swap`, `hx-trigger`, `hx-indicator`, `hx-confirm`.
- The Go handler receives the request and returns an HTML partial from `templates/partials/`.
- htmx swaps that HTML into the target element. State stays on the server. No client-side store, no JSON API contract, no build step.
- Partials are named for their swap target: `task-rows.html` returns `<tr>` rows, `error-toast.html` returns a `<div>`.
- Good fits: live search, inline edit, modals, tabs, polling, dependent form fields, validation errors, confirming destructive actions.
- Use vanilla JS only for what HTML and htmx cannot express (clipboard, drag and drop, canvas, complex local widgets).
- Plain links and forms must still work without JavaScript.
- If the product genuinely requires a rich SPA, ask the human first and treat React as an explicit case-by-case exception.

## Commands

| Invocation | Behavior |
|---|---|
| `start <idea>` | Begin Phase 0/1: interrogate the idea, then build the mock |
| `status` | Report the current phase, files produced, and open gate items |
| `next` | Run the next phase only if the current exit gate is met |
| `phase <n>` | Run a specific phase (1–8) |
| `scope <change>` | Apply the `fcis-scope` workflow to an existing FC-IS repo |

## Phase 0: Interrogate the idea

Before writing application code, ask only the questions that change the build: who is the user, what are the 3–5 primary flows, what must never happen, and what is explicitly out of scope.

Summarize the plan in five bullets and confirm it with the human. Do not write application code until this is confirmed.

## Phase 1: Mock first

Build a working prototype in plain HTML that runs from disk.

Deliverables in `mock/`:

- `index.html` (and any other screens): HTML templates only
- `app.js`: behavior and state
- `content.js`: every string in one place
- `data.js`: fixture data

Rules:

- Tailwind via CDN. Prototype dynamic interactions with minimal vanilla JS in the mock (there is no server yet). In Phase 3 those components become htmx partials. No npm, no bundler, no framework.
- Every screen and flow from Phase 0 exists and works with fixture data.
- All visible text lives in `content.js`. All fixtures live in `data.js`.
- No backend calls. No build step.
- Keep HTML structure, strings, logic, and data separated so the mock can move to any stack later.

Exit gate:

- [ ] Opens in a browser with no console errors.
- [ ] Every flow is clickable end to end.
- [ ] Human approves the mock before Phase 2.

## Phase 2: Acceptance criteria

Create `ACCEPTANCE.md` using `docs/ACCEPTANCE_CRITERIA_TEMPLATE.md` (from the FC-IS Vibe Code Stack repo).

Rules:

- 1–2 pages, human-readable. Not a BRD.
- Every criterion is a testable outcome (Given/When/Then or a checklist item).
- Include error, empty, and loading states. Include explicit non-goals.
- This file is the source of truth for Phase 6 QA.

Exit gate:

- [ ] Every primary flow has acceptance criteria.
- [ ] Human approves `ACCEPTANCE.md`.

## Phase 3: Go skeleton

Scaffold the FC-IS Go project and move the mock into server-rendered pages.

```
cmd/server/main.go              # ONLY entry point
internal/core/domain/           # domain structs + validating constructors
internal/core/rules/            # pure business rules
internal/core/calc/             # pure calculations
internal/shell/http/router.go
internal/shell/http/handlers/
internal/shell/http/middleware/
internal/shell/http/mapper/
internal/shell/db/conn.go
internal/shell/template/        # renderer + embedded templates
internal/shell/config/
internal/db/                    # sqlc generated: read only
templates/layouts/
templates/pages/
templates/partials/
sql/schema/
sql/queries/
sqlc.yaml
go.mod
Makefile
```

Rules:

- `cmd/server/main.go` is the only entry point.
- Port every mock screen into `templates/pages/` and layouts; extract `templates/partials/` for repeated fragments and htmx swap targets.
- Router + template renderer + config only. No database. No business rules.
- Handlers are thin: parse input → hand view data to template → render.
- Templates are display-only. No calculations.
- Dynamic components use htmx: the handler returns an HTML partial from `templates/partials/`; markup uses `hx-get`, `hx-post`, `hx-target`, `hx-swap`, and `hx-trigger`. Use vanilla JS only for what htmx cannot express.
- `internal/db/` may stay an empty placeholder until Phase 4.

Exit gate:

- [ ] `go run ./cmd/server` starts.
- [ ] Every mock screen renders from Go with no console errors.
- [ ] Dynamic components swap HTML partials via htmx with no client-side state framework.
- [ ] No business logic in handlers; no calculations in templates.

## Phase 4: Data layer

Now, and only now, add the database.

Order:

1. `sql/schema/001_init.sql`: schema is the source of truth; apply the migration to the local database.
2. `sql/queries/*.sql`: annotated sqlc queries.
3. `sqlc generate` → `internal/db/` (generated; never edit).
4. `internal/core/domain/`: domain structs + validating constructors.
5. `internal/core/rules/` and `internal/core/calc/`: pure rule functions + unit tests.
6. `internal/shell/http/mapper/`: mechanical `db ↔ core` conversions.
7. `internal/shell/db/conn.go`: connection and config.

Rules:

- No ORM. No business rules in SQL triggers. Constructors validate. No `time.Now()` in the core: pass time as a parameter. No nil pointers in the domain.
- Tests in `internal/core/` need no mocks and no database.

Exit gate:

- [ ] Migration applies cleanly (up and down).
- [ ] `sqlc generate` produces no errors.
- [ ] `go test ./internal/core/...` passes.
- [ ] No generated files edited by hand.

## Phase 5: Integrate flow by flow

Wire one acceptance flow at a time. For each flow, in order:

1. sqlc query(s)
2. mapper
3. core rule/domain (pure + test)
4. thin handler + route
5. template/partial + htmx attributes (minimal vanilla JS only when htmx cannot express it)
6. verify: curl, browser, and/or test

Never integrate more than one flow in a step. Never ask for or produce the whole app's integration in one prompt.

Exit gate:

- [ ] Each flow matches its acceptance criteria.
- [ ] Handler has no business-rule `if`s; the core holds the rule.
- [ ] `go test ./...` passes.

## Phase 6: QA against acceptance criteria

Go through `ACCEPTANCE.md` line by line. For every criterion, test it and record evidence: command output, curl result, rendered HTML, screenshot. Fix one issue at a time and re-run.

Exit gate:

- [ ] Every acceptance criterion verified with evidence.
- [ ] Error, empty, and loading states checked.
- [ ] No regressions.

## Phase 7: Security pass

Audit the finished product against this checklist; fix and retest every finding:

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

Exit gate:

- [ ] All findings fixed and re-tested.

## Phase 8: UX pass

Review every screen as a real user:

- Empty, loading, error, and success states exist and read clearly
- Copy is plain and specific; no placeholder text
- Mobile layout works; tap targets are usable
- Keyboard navigation and labels are accessible
- Destructive actions require confirmation
- Forms keep input on validation error; no dead ends

Exit gate:

- [ ] All UX issues fixed and re-verified.

## Ship defaults

- Magic-link login for everything: no passwords.
- SMTP2GO for transactional email.
- Stripe for payments, including idempotent webhooks.
- Real data only: if the database is unreachable, exit 1 and return 503. Never fall back to fixtures.
- Single Go binary + MariaDB on a cheap VPS.

## Output artifacts

- `mock/`: Phase 1 prototype
- `ACCEPTANCE.md`: Phase 2 source of truth
- Go project: Phases 3–5
- QA evidence, security fixes, UX fixes: Phases 6–8
