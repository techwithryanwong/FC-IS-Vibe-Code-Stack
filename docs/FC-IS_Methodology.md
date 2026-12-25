# METHODOLOGY: FC-IS + Go + htmx Implementation Plan
## For AI Agent Execution | Version 1.0

> **Attribution:** Functional Core, Imperative Shell was named by Gary Bernhardt in his 2012 talk [*Boundaries*](https://www.destroyallsoftware.com/talks/boundaries). This document is Ryan Wong's implementation specification for AI-agent execution on this stack.

---

## 1. ARCHITECTURE MANDATE

**Stack:** Go + htmx + MariaDB 10.6+ + sqlc  
**Pattern:** Functional Core, Imperative Shell (FC-IS)  
**Goal:** Eliminate frontend/backend impedance mismatch and minimize AI hallucination surface area.

### Core Principle
Every line of code must belong to exactly one of three layers. Cross-contamination is forbidden.

| Layer | Responsibility | What It CAN Do | What It CANNOT Do |
|-------|---------------|----------------|-------------------|
| **Functional Core** (`core/`) | Business logic, validation, calculations, rules | Pure functions, structs, algorithms, domain types | I/O, HTTP, DB, logging, templates, `time.Now()`, `os` |
| **Imperative Shell** (`shell/`) | I/O, HTTP handlers, DB queries, template rendering, config | Call Core functions, execute sqlc queries, render HTML, handle errors | Contain `if` statements about business rules |
| **Presentation** (`templates/`) | HTML markup, htmx attributes, CSS classes | Display data, trigger HTTP requests via htmx | Contain business logic, calculations, or conditional logic beyond simple display toggles |

---

## 2. TECHNOLOGY STACK & VERSIONS

```
Go:              1.22+
Router:          github.com/go-chi/chi/v5
Database:        MariaDB 10.6+
SQL Generator:   sqlc v1.25+
Frontend:        htmx 1.9+ (CDN, no build step)
Templating:      Go html/template + embed
Testing:         go test (standard library)
Migrations:      golang-migrate or plain .sql files
```

**Development database (required):** Always run MariaDB locally for development on `localhost:3306` with username `root` and password `root`. Application config and `Makefile` defaults must target this instance unless overridden by environment variables for staging/production.

Default DSN (Go): `root:root@tcp(localhost:3306)/[database]?parseTime=true`  
Default migrate URL: `mysql://root:root@localhost:3306/[database]?multiStatements=true`  
(sqlc and golang-migrate use the `mysql` driver identifier for MariaDB wire protocol.)

---

## 3. DIRECTORY STRUCTURE (ENFORCED)

```
project/
│
├── cmd/
│   └── server/
│       └── main.go                 # ONLY entry point. Wires DB, router, starts server.
│
├── internal/
│   ├── core/                       # FUNCTIONAL CORE: Pure business logic
│   │   ├── domain/
│   │   │   ├── task.go             # Domain structs + constructors + validation
│   │   │   ├── user.go
│   │   │   └── [entity].go
│   │   ├── rules/
│   │   │   ├── task_rules.go       # Business rules (CanDelete, CanEdit, etc.)
│   │   │   └── auth_rules.go
│   │   ├── calc/
│   │   │   ├── pricing.go          # Pure calculations
│   │   │   └── sorting.go
│   │   └── export/
│   │       ├── csv.go              # Pure data transformation (structs -> string)
│   │       └── json.go
│   │
│   ├── shell/                      # IMPERATIVE SHELL: I/O and wiring
│   │   ├── http/
│   │   │   ├── router.go           # Chi route definitions ONLY
│   │   │   ├── handlers/
│   │   │   │   ├── task_handler.go # HTTP handlers (call core, call db, render)
│   │   │   │   └── [entity]_handler.go
│   │   │   ├── middleware/
│   │   │   │   ├── auth.go
│   │   │   │   └── logging.go
│   │   │   └── mapper/
│   │   │       ├── task_mapper.go  # db.Task <-> core.Task conversions ONLY
│   │   │       └── [entity]_mapper.go
│   │   ├── db/
│   │   │   └── conn.go             # sql.DB connection setup
│   │   ├── template/
│   │   │   ├── renderer.go         # TemplateRenderer interface + implementation
│   │   │   └── embed.go            //go:embed templates/*
│   │   └── config/
│   │       └── config.go           # Env var loading, struct-based config
│   │
│   └── db/                         # sqlc GENERATED: READ ONLY. NEVER EDIT.
│       ├── models.go
│       └── queries.sql.go
│
├── templates/                      # HTML + htmx: NO LOGIC BEYOND DISPLAY
│   ├── layouts/
│   │   └── base.html
│   ├── pages/
│   │   ├── index.html
│   │   └── [page].html
│   └── partials/
│       ├── task-row.html           # htmx swap fragments
│       ├── error-toast.html
│       └── [entity]-[action].html
│
├── sql/
│   ├── schema/                     # Database schema source of truth
│   │   ├── 001_init.sql
│   │   └── 002_[feature].sql
│   └── queries/                    # sqlc query definitions
│       ├── task.sql
│       └── [entity].sql
│
├── sqlc.yaml                       # sqlc configuration
├── go.mod
├── go.sum
├── Makefile                        # Standard commands (see Section 9)
└── README.md
```
**Diagram explanation:** The project follows a layered architecture. `cmd/server/main.go` is the single entry point. `internal/core/` holds pure business logic (domain structs, rules, calculations, exports) with zero I/O. `internal/shell/` handles all I/O (HTTP handlers, middleware, DB connection, template rendering, mappers, config). `internal/db/` is auto-generated by sqlc and must never be edited manually. `templates/` contains HTML layouts, pages, and htmx partials. `sql/` contains schema migrations and query definitions for sqlc.

---

## 4. LAYER LAWS (ABSOLUTE CONSTRAINTS)

### 4.1 Functional Core Laws

```go
// LAW 1: No side effects. No I/O. No external dependencies.
// FORBIDDEN imports in core/:
// "database/sql", "net/http", "html/template", "os", "log/slog"
// "github.com/go-chi/chi", "github.com/go-sql-driver/mysql" (MariaDB driver package name)

// LAW 2: time.Now() is BANNED. Pass time as parameter.
func CalculateOverdue(task Task, now time.Time) bool {  // CORRECT
    return now.After(task.DueDate)
}
func CalculateOverdue(task Task) bool {                   // WRONG: hidden side effect
    return time.Now().After(task.DueDate)
}

// LAW 3: Constructors validate. Zero values are illegal for domain objects.
func NewTask(title string, priority int) (Task, error) {   // CORRECT
    if title == "" { return Task{}, errors.New("title required") }
    if len(title) > 200 { return Task{}, errors.New("title too long") }
    if priority < 1 || priority > 3 { return Task{}, errors.New("priority 1-3") }
    return Task{Title: title, Priority: priority}, nil
}

// LAW 4: Business rules are explicit functions, not inline conditionals.
func CanDelete(task Task, userRole string) bool {          // CORRECT
    return task.Done || userRole == "admin"
}
// WRONG: if task.Done || userRole == "admin" { ... } inside a handler

// LAW 5: No nil pointers in domain. Use zero values or error.
func GetHighPriority(tasks []Task) (Task, error) {         // CORRECT
    for _, t := range tasks {
        if t.Priority == 3 { return t, nil }
    }
    return Task{}, errors.New("no high priority task")
}
```

### 4.2 Imperative Shell Laws

```go
// LAW 1: Handlers are thin. Max 20 lines of non-boilerplate logic.
// Sequence: Parse -> Validate (call core) -> Execute DB -> Render

// LAW 2: Shell contains ALL I/O. Core never sees a request or row.
func (h *TaskHandler) Create(w http.ResponseWriter, r *http.Request) {
    // 1. Parse raw input (shell concern)
    title := r.FormValue("title")
    priority, _ := strconv.Atoi(r.FormValue("priority"))

    // 2. Call Core for validation (NEVER inline validation)
    task, err := core.NewTask(title, priority)
    if err != nil {
        h.RenderError(w, err)  // Shell handles presentation of Core error
        return
    }

    // 3. Execute DB (shell concern)
    dbTask, err := h.Queries.CreateTask(r.Context(), mapper.ToDB(task))
    if err != nil { ... }

    // 4. Render (shell concern)
    h.Render(w, "task-row.html", mapper.ToCore(dbTask))
}

// LAW 3: Mappers are the ONLY place db <-> core conversion happens.
// If a field is added to schema, ONLY mapper and sqlc regenerate.
func ToCore(t db.Task) core.Task {
    return core.Task{
        ID:        int(t.ID),
        Title:     t.Title,
        Done:      t.Done,
        Priority:  int(t.Priority),
        CreatedAt: t.CreatedAt,
    }
}

// LAW 4: No business logic in handlers. No business logic in mappers.
// A mapper is a mechanical field copy. If you write an `if`, it belongs in Core.

// LAW 5: Templates are rendered through an interface for testability.
type Renderer interface {
    Render(w io.Writer, name string, data any) error
    RenderError(w http.ResponseWriter, status int, err error)
}
```

### 4.3 Template Laws

```html
<!-- LAW 1: No business logic. Only display logic (if/else for rendering). -->
<!-- CORRECT: Toggle display based on state passed from handler -->
<tr class="{{if .Done}}done{{end}}">

<!-- WRONG: Calculating state in template -->
<tr class="{{if gt .Priority 2}}high{{end}}">  <!-- BANNED. Calculate in Core. -->

<!-- LAW 2: htmx attributes ONLY. No JavaScript files. No npm. No build. -->
<!-- CORRECT -->
<button hx-post="/tasks" 
        hx-target="#task-list" 
        hx-swap="afterbegin"
        hx-on::after-request="this.reset()">
    Add
</button>

<!-- LAW 3: Partial templates are named for their swap target. -->
<!-- task-row.html returns a <tr>. error-toast.html returns a <div>. -->
<!-- The handler decides which partial to render, not the template. -->
```

### 4.4 Dynamic Components with htmx

Server-rendered pages are the default. When a screen needs dynamic behavior, use htmx (CDN, no build step) instead of adding a client-side framework. The pattern is always the same:

1. The template declares the interaction with htmx attributes:
   - `hx-get` / `hx-post` / `hx-put` / `hx-delete`: the request method and URL.
   - `hx-target`: which element receives the response.
   - `hx-swap`: how the response replaces the target (`innerHTML`, `outerHTML`, `afterbegin`, etc.).
   - `hx-trigger`: when the request fires (click, change, `keyup changed delay:300ms`, `every 5s`).
   - `hx-indicator`, `hx-confirm`, `hx-push-url`: loading states, confirmations, and browser history.
2. The Imperative Shell handler parses the input, calls the core, runs the query, and renders an HTML partial from `templates/partials/`.
3. htmx swaps the returned HTML partial into the target. State stays on the server.

```html
<!-- Live search: the server returns a partial with matching rows -->
<input type="search" name="q"
       hx-get="/tasks/search"
       hx-target="#task-list"
       hx-swap="innerHTML"
       hx-trigger="keyup changed delay:300ms"
       hx-indicator="#search-spinner">

<div id="task-list">
    {{template "task-rows.html" .Tasks}}
</div>
```

**Rules:**

- Partials are named for their swap target: `task-rows.html` returns `<tr>` rows, `error-toast.html` returns a `<div>`.
- Handlers return a full page for navigation and a partial for htmx requests. No JSON API unless a non-HTML client needs it.
- Templates stay display-only. View fields for partials are computed in the Shell, not in the template.
- Use vanilla JS only for behavior htmx cannot express (clipboard, drag and drop, canvas, complex local widgets).
- Plain links and forms must still work without JavaScript. htmx is progressive enhancement.

---

## 5. DATABASE & SQLC WORKFLOW

### 5.1 Schema-First Development

1. **Write `sql/schema/XXX_feature.sql`**: This is the ONLY source of truth for schema.
2. **Run migrations** against local MariaDB (`root`/`root` on `localhost:3306`).
3. **Write `sql/queries/entity.sql`**: Annotated queries for sqlc.
4. **Run `sqlc generate`**: Produces `internal/db/`.
5. **Write mapper** in `shell/http/mapper/` to connect sqlc types to core types.
6. **Write Core logic** using core types.
7. **Write Shell handlers** that wire DB -> Mapper -> Core -> Mapper -> Template.

### 5.2 sqlc Query Standards

```sql
-- Name the query and tag the return type
-- name: GetTask :one
SELECT id, title, done, priority, created_at
FROM tasks
WHERE id = $1;

-- name: ListTasks :many
SELECT id, title, done, priority, created_at
FROM tasks
ORDER BY priority DESC, created_at DESC;

-- name: CreateTask :one
INSERT INTO tasks (title, priority)
VALUES ($1, $2)
RETURNING id, title, done, priority, created_at;

-- name: UpdateTask :exec
UPDATE tasks
SET title = $2, priority = $3, done = $4
WHERE id = $1;

-- name: DeleteTask :exec
DELETE FROM tasks WHERE id = $1;
```

### 5.3 Development MariaDB

- Keep a MariaDB server running on the developer machine at all times (`localhost:3306`, user `root`, password `root`).
- Create the application database once (example): `mariadb -h 127.0.0.1 -u root -proot -e 'CREATE DATABASE IF NOT EXISTS app;'`
- `shell/config/config.go` and `shell/db/conn.go` must default to the development DSN above when `DATABASE_URL` (or equivalent) is unset.

### 5.4 sqlc.yaml Configuration

```yaml
version: "2"
sql:
  - engine: "mysql"  # MariaDB: sqlc engine name for MySQL-compatible servers
    queries: "sql/queries/"
    schema: "sql/schema/"
    gen:
      go:
        package: "db"
        out: "internal/db"
        sql_package: "database/sql"
        emit_json_tags: true
        emit_prepared_queries: false
        emit_interface: true
        emit_empty_slices: true
```

---

## 6. AI AGENT ROLE DEFINITIONS

When assigning tasks to AI agents, use these exact role boundaries. Agents must not cross into forbidden layers.

### Agent Alpha: Schema & Data Layer
**Scope:** `sql/`, `internal/db/` (generated), `shell/db/conn.go`
**Instructions:**
- Design MariaDB schema in `sql/schema/`
- Write sqlc queries in `sql/queries/`
- Run `sqlc generate` after every schema change
- NEVER write business logic
- NEVER edit `internal/db/` manually

### Agent Beta: Functional Core
**Scope:** `internal/core/`
**Instructions:**
- Write pure Go functions with zero external dependencies
- All validation in constructors (`NewXxx()`)
- All business rules in explicit rule functions (`CanXxx()`, `CalculateXxx()`)
- Return `(T, error)` never nil pointers
- Write comprehensive unit tests in same package (`*_test.go`)
- Import whitelist: `errors`, `fmt`, `strings`, `time`, `math`, `sort`, `slices`, `maps`
- Import blacklist: `database/sql`, `net/http`, `html/template`, `os`, `log`

### Agent Gamma: Imperative Shell
**Scope:** `internal/shell/`, `cmd/server/main.go`
**Instructions:**
- Write HTTP handlers that are thin adapters (max 20 lines logic)
- Implement mappers between `db.Xxx` and `core.Xxx` types
- Handle all errors by rendering appropriate template partials
- Implement middleware (auth, logging, recovery)
- Write integration tests using `httptest.Server`
- NEVER write business validation (delegate to `core.NewXxx()`)
- NEVER put business rules in `if` statements

### Agent Delta: Presentation Layer
**Scope:** `templates/`
**Instructions:**
- Write Go HTML templates with htmx attributes
- Create reusable partials for htmx swap targets
- Use `{{if}}` ONLY for display toggles (class names, button text)
- NEVER calculate values in templates
- NEVER write JavaScript beyond `hx-on` inline handlers
- Layouts in `templates/layouts/`, pages in `templates/pages/`, partials in `templates/partials/`

---

## 7. IMPLEMENTATION PHASES

### Phase 0: Bootstrap (1 AI cycle)
- [ ] Create directory structure
- [ ] Initialize `go mod init [module]`
- [ ] Install dependencies: `go get github.com/go-chi/chi/v5 github.com/go-sql-driver/mysql` (MariaDB)
- [ ] Ensure local MariaDB is running on `localhost:3306` with `root` / `root`
- [ ] Install sqlc: `go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest`
- [ ] Create `sqlc.yaml`
- [ ] Create `Makefile` with standard targets
- [ ] Set up `cmd/server/main.go` with basic server startup

### Phase 1: Schema & Domain (1 AI cycle)
- [ ] Write initial `sql/schema/001_init.sql`
- [ ] Write `sql/queries/` for primary entities
- [ ] Run `sqlc generate`
- [ ] Agent Beta writes `internal/core/domain/` structs and constructors
- [ ] Agent Beta writes `internal/core/rules/` for primary business rules
- [ ] Agent Beta writes unit tests for all core functions
- [ ] Run `go test ./internal/core/...`: must pass 100%

### Phase 2: Shell Wiring (1 AI cycle)
- [ ] Agent Gamma writes `shell/db/conn.go`
- [ ] Agent Gamma writes `shell/http/mapper/` for all entities
- [ ] Agent Gamma writes `shell/http/router.go`
- [ ] Agent Gamma writes `shell/http/handlers/` for CRUD operations
- [ ] Agent Gamma writes `shell/template/renderer.go`
- [ ] Wire everything in `cmd/server/main.go`
- [ ] Run `go test ./internal/shell/...`: integration tests pass

### Phase 3: Presentation (1 AI cycle)
- [ ] Agent Delta writes `templates/layouts/base.html`
- [ ] Agent Delta writes `templates/pages/` for each route
- [ ] Agent Delta writes `templates/partials/` for htmx swap targets
- [ ] Add htmx CDN to base layout: `<script src="https://unpkg.com/htmx.org@1.9.12"></script>`
- [ ] Test all htmx interactions manually (add, edit, delete, swap)

### Phase 4: Feature Addition (Repeatable)
For each new feature:
- [ ] Agent Alpha: Add migration + sqlc queries + regenerate
- [ ] Agent Beta: Add core domain types + rules + unit tests
- [ ] Agent Gamma: Add mapper + handler + wire into router
- [ ] Agent Delta: Add template partials + page updates
- [ ] Run full test suite: `make test`
- [ ] Run linter: `make lint`

---

## 8. TESTING STRATEGY

### Core Tests (Unit, Fast, No Mocks)
```go
// internal/core/domain/task_test.go
func TestNewTask(t *testing.T) {
    cases := []struct {
        name     string
        title    string
        priority int
        wantErr  bool
    }{
        {"valid", "Buy milk", 2, false},
        {"empty title", "", 1, true},
        {"too long", strings.Repeat("x", 201), 1, true},
        {"bad priority", "Task", 0, true},
        {"bad priority high", "Task", 4, true},
    }
    for _, c := range cases {
        t.Run(c.name, func(t *testing.T) {
            _, err := NewTask(c.title, c.priority)
            if (err != nil) != c.wantErr {
                t.Fatalf("NewTask(%q, %d) err=%v, wantErr=%v", c.title, c.priority, err, c.wantErr)
            }
        })
    }
}
```

### Shell Tests (Integration, httptest)
```go
// internal/shell/http/handlers/task_handler_test.go
func TestCreateTask(t *testing.T) {
    // Setup test DB (use testcontainers or sqlite for speed)
    // Setup handler with mocked/queries
    // POST form data to /tasks
    // Assert response contains expected HTML fragment
    // Assert DB contains new row
}
```

### Template Tests (Render + Assert HTML)
```go
func TestTaskRowTemplate(t *testing.T) {
    tmpl := template.Must(template.ParseFiles("templates/partials/task-row.html"))
    var buf bytes.Buffer
    task := core.Task{ID: 1, Title: "Test", Done: true, Priority: 2}
    err := tmpl.ExecuteTemplate(&buf, "task-row.html", task)
    if err != nil { t.Fatal(err) }
    html := buf.String()
    if !strings.Contains(html, "done") {
        t.Fatal("expected 'done' class for completed task")
    }
}
```

---

## 9. MAKEFILE STANDARDS

```makefile
.PHONY: all build test lint generate migrate run

# Local dev MariaDB (root / root @ localhost:3306)
DB_NAME ?= app
DB_URL ?= root:root@tcp(localhost:3306)/$(DB_NAME)?parseTime=true
MIGRATE_DATABASE ?= mysql://root:root@localhost:3306/$(DB_NAME)?multiStatements=true

all: generate test build

build:
	go build -o bin/server ./cmd/server

test:
	go test -v -race ./...

test-core:
	go test -v ./internal/core/...

test-shell:
	go test -v ./internal/shell/...

generate:
	sqlc generate

migrate-up:
	migrate -path sql/schema -database "$(MIGRATE_DATABASE)" up

migrate-down:
	migrate -path sql/schema -database "$(MIGRATE_DATABASE)" down

lint:
	golangci-lint run ./...

run:
	go run ./cmd/server

dev:
	air -c .air.toml
```

---

## 10. ANTI-PATTERNS (ZERO TOLERANCE)

| Anti-Pattern | Why It's Banned | Correct Location |
|-------------|----------------|------------------|
| Business validation in HTTP handler | Shell becomes untestable, logic scattered | `core.NewXxx()` |
| `time.Now()` in Core | Hidden side effect, tests become flaky | Pass `time.Time` as parameter |
| DB queries in Core | Core becomes untestable without DB | `shell/http/handlers/` |
| HTML template logic calculating values | Display layer encroaches on business logic | `core/` functions, pass result to template |
| JavaScript files or npm build | Violates htmx zero-build mandate | htmx attributes only |
| Editing `internal/db/` manually | sqlc regeneration will overwrite | Edit `sql/queries/` and regenerate |
| GORM or other ORM | Violates sqlc type-safety mandate | sqlc + mappers |
| React/Vue/SPA frontend | Violates htmx hypermedia mandate | Go templates + htmx |
| Business rules in SQL triggers | Logic hidden from Core, untestable in Go | `core/rules/` |
| `panic()` in Core | Core must be safe and predictable | Return errors always |

---

## 11. DECISION LOG

### Why sqlc over GORM/Ent?
- AI generates SQL. Types are mechanically derived. Zero reflection magic. Zero "forgot to update model" bugs.

### Why htmx over React/Vue?
- Frontend is HTML. AI writes HTML templates, not JSX components. No state management. No API contract drift. No npm vulnerabilities.

### Why FC-IS over MVC/Service Layer?
- Business rules live in one place (`core/`). They are pure, testable, and AI-friendly. The Shell is just plumbing that AI can generate reliably because it has no conditional logic.

### Why Go standard library + Chi over Gin/Fiber?
- Chi uses `http.HandlerFunc`. No context magic. No JSON binding annotations. Explicit is better than implicit for AI generation.

### Why no ORM?
- ORMs require AI to understand framework-specific tags, hooks, and migration systems. SQL is universal. sqlc is mechanical.

---

## 12. HANDOFF CHECKLIST

Before declaring a feature complete, verify:

- [ ] `go test ./internal/core/...` passes with 100% coverage of new rules
- [ ] `go test ./internal/shell/...` passes (integration)
- [ ] `sqlc generate` produces no errors
- [ ] `make lint` passes with zero warnings
- [ ] All new handlers are < 30 lines of non-boilerplate
- [ ] No `if` statements in handlers about business rules (only error checking)
- [ ] All templates render without `nil` pointer panics (test with empty data)
- [ ] htmx interactions work: add, edit, delete, swap, error display
- [ ] No JavaScript files added to project
- [ ] No business logic leaked into templates
- [ ] Mappers are mechanical copies (no `if` statements)
- [ ] `core/` package has zero imports from `shell/` or `db/`

---

## 13. EXAMPLE: ADDING A NEW FEATURE

**Feature:** Add "due date" to tasks with rule "cannot mark done if overdue."

**Agent Alpha (Schema):**
```sql
-- sql/schema/002_add_due_date.sql
ALTER TABLE tasks ADD COLUMN due_date TIMESTAMP;

-- sql/queries/task.sql
-- name: UpdateTaskDueDate :exec
UPDATE tasks SET due_date = $2 WHERE id = $1;
```
Run `sqlc generate`.

**Agent Beta (Core):**
```go
// internal/core/domain/task.go
func NewTask(title string, priority int, dueDate time.Time) (Task, error) {
    // ... existing validation ...
    if dueDate.Before(time.Now()) { // WRONG: time.Now() banned!
    // CORRECT: validate in shell, or accept any date and rule-check later
    }
    return Task{Title: title, Priority: priority, DueDate: dueDate}, nil
}

// internal/core/rules/task_rules.go
func CanMarkDone(task Task, now time.Time) bool {
    if task.Done { return false } // already done
    if !task.DueDate.IsZero() && now.After(task.DueDate) { return false }
    return true
}
```
Write `task_rules_test.go`.

**Agent Gamma (Shell):**
```go
// internal/shell/http/handlers/task_handler.go
func (h *TaskHandler) Toggle(w http.ResponseWriter, r *http.Request) {
    id, _ := strconv.Atoi(chi.URLParam(r, "id"))
    dbTask, _ := h.Queries.GetTask(r.Context(), int32(id))
    task := mapper.ToCore(dbTask)

    // Business rule delegated to Core
    if !core.CanMarkDone(task, time.Now()) {
        h.RenderError(w, http.StatusForbidden, errors.New("cannot mark overdue task done"))
        return
    }

    // ... execute toggle ...
}
```

**Agent Delta (Templates):**
```html
<!-- templates/partials/task-row.html -->
<td>{{.DueDate.Format "2006-01-02"}}</td>
<button hx-put="/tasks/{{.ID}}/toggle" 
        hx-target="closest tr" 
        hx-swap="outerHTML"
        {{if .Done}}disabled{{end}}>
    {{if .Done}}Completed{{else}}Mark Done{{end}}
</button>
```

**Verification:** `make test` passes. Feature complete.

---

## 14. AGENT PROMPT TEMPLATE

When assigning work to an AI agent, use this exact prompt structure:

```
ROLE: [Alpha/Beta/Gamma/Delta]
LAYER: [core/shell/templates/db]
FEATURE: [brief description]

CONTEXT:
- Existing schema: [paste relevant SQL]
- Existing core types: [paste relevant Go]
- Existing handlers: [paste relevant Go]
- Existing templates: [paste relevant HTML]

TASK:
[Specific instruction following the Laws of the assigned layer]

CONSTRAINTS:
- Follow the Layer Laws in Section 4 of the methodology.
- Max [20 lines for handlers / pure functions only for core / htmx only for templates].
- Write tests for all new code.
- Do NOT touch forbidden layers.

OUTPUT FORMAT:
[File path]
[Complete file content]
```

---

**Document Version:** 1.0  
**Stack:** Go + htmx + MariaDB + sqlc + FC-IS  
**Purpose:** AI Agent Execution Specification  
**Enforcement:** Layer Laws are absolute. Anti-patterns are zero tolerance.
