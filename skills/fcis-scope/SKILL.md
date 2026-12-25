---
name: fcis-scope
description: Narrow a requested change to the smallest FC-IS layer and file set in a Go + htmx + sqlc repo before reading code. Use when fixing, changing, or adding behavior and you want to avoid loading the whole repo, or when deciding which files own a UI, rule, handler, schema, or wiring change.
argument-hint: "<what to change/fix>"
---

# FC-IS Change Scope

Goal: read the minimum files that can own the change. An FC-IS repo enforces Functional Core / Imperative Shell with hard layer boundaries, so file location predicts responsibility.

## 1. Classify the change (pick the smallest bucket)

| If the change is... | Owns it | Read first | Usually DO NOT read |
|---|---|---|---|
| Copy/layout/styling/htmx swap/visible text | `templates/pages/*.html`, `templates/partials/*.html` | the exact template rendering that screen/fragment | `internal/core/*`, `internal/db/*`, `sql/*` |
| Validation, business rule, calculation, state transition, domain type | `internal/core/domain/` or `internal/core/rules/` (+ its `*_test.go`) | the specific rule/domain file + its test | `templates/*`, `internal/db/*`, `sql/*`, handlers except to confirm call site |
| HTTP route/param parsing, status codes, calling core+db, rendering choice | `internal/shell/http/handlers/*_handler.go` (+ `router.go` only if route missing) | the specific handler + its test | `internal/core/*` internals beyond the function you call, unrelated handlers |
| DB shape or query | `sql/schema/*.sql`, `sql/queries/*.sql` then regenerate (`make generate`/`sqlc generate`) | only the relevant schema + query file | `internal/db/*` by hand (generated; read only to confirm generated shape) |
| Mapping db <-> core <-> view | `internal/shell/http/mapper/` | only the mapper function for that entity | templates/core rules |
| AI integration (optional) | `internal/shell/ai/` | the client file + its test | unrelated shell packages |
| Config/bootstrap | `internal/shell/config/`, `cmd/server/main.go` | the one config/entry file | everything else |

Scoped fixes usually touch a handful of files. A full new feature is the exception: it crosses schema → core → shell → templates.

## 2. Locate the exact files (do not browse)

Use one targeted search, then read only matches:

- Route/endpoint: `rg -n "POST /path|GET /path|/items" internal/shell/http/router.go internal/shell/http/handlers`
- Handler name/symbol: `rg -n "FuncName|HandleThing" internal/shell/http/handlers`
- Domain/rule: `rg -n "TypeName|RuleName" internal/core/domain internal/core/rules`
- Template fragment: `rg -n "id=|name=|hx-post|text shown" templates`
- SQL/query name: `rg -n "QueryName|table_name" sql/queries sql/schema`
- Mapper: `rg -n "ToCore|ToDB|ViewName" internal/shell/http/mapper`

Read the smallest set: the owning file + its colocated `_test.go`. Only expand when the symbol crosses a layer boundary.

## 3. Apply the layer laws while scoping

- `internal/core/` is pure (no I/O, no `time.Now()`, no `os`/`http`/`sql`/`template` imports). A business-rule bug lives here, not in a handler or template.
- `internal/shell/http/handlers/` are thin adapters: parse → call core → call db → render. No business-rule `if`s.
- `internal/shell/http/mapper/` is mechanical field copy only.
- `templates/` are display-only (htmx attributes are fine; dynamic components are server-returned partials, not client-side components; no business logic or calculations).
- `internal/db/` is sqlc-generated. Never edit it; change `sql/` and regenerate.

## 4. Minimal read recipes

- **Bug in a rule/calculation:** read `internal/core/rules/<x>.go` + `<x>_test.go` (or nearest). Fix in core; run `go test ./internal/core/...`.
- **UI-only change:** read the one `templates/pages|partials/<x>.html` (+ the handler test only if it asserts markup). No core/sql.
- **Handler/wiring bug:** read the one handler + the mapper function it calls + the template it renders. Skip unrelated handlers.
- **New DB-backed field/feature (end to end, the expensive case):** `sql/schema` + `sql/queries` → `make generate` → `internal/core/domain` + `core/rules` + tests → `shell/http/mapper` → `shell/http/handlers` + router → `templates`. Read only the files for that entity; follow an existing sibling entity as the pattern.
- **"Why does this render/show X?":** start at the template, grep the view field name in `shell/http/mapper/view.go`/handlers, then the core rule that produced it. Stop when found.

## 5. Context budget (why this matters)

The whole repo is a budget you spend on the model. A well-scoped change touches 3–8 files and leaves the rest of the repo unread. Do not load `internal/db/` generated code unless you need to confirm the generated shape. If you find yourself reading more than ~10 files for a single change, stop and re-check which layer owns it.

## 6. Report the scope before editing

State: "Owning layer: X. Files to read: [list]. Skipping: [layers]." Then read only those files and proceed.
