# FC-IS Vibe Code Stack

**Stop building software factories. Start engineering with AI.**

A manifesto, a methodology, and two agent skills for building software with AI: server-rendered HTML, Go, SQL as the source of truth, and Functional Core / Imperative Shell, so the model has one obvious place for every decision.

Read the manifesto → [MANIFESTO.md](MANIFESTO.md)

---

## The thesis in 30 seconds

- **Vibe coding is a trap in production.** AI is brilliant at executing a clear task. It cannot read your mind, has no taste, and should not own the plan.
- **Your stack is not fit for AI.** If AI writes most of your code, optimize for what the model reasons about best and what costs least to run: Go, server-rendered HTML, Tailwind CDN, vanilla JS/htmx, SQL + sqlc. No React by default, no ORM, no npm/build step.
- **Architecture is the prompt.** Functional Core / Imperative Shell gives every decision exactly one home. Fewer files, smaller context, fewer hallucinations.
- **Never ask for everything at once.** Mock → acceptance criteria → Go skeleton → data layer → flow-by-flow integration → QA → security → UX → ship.

## Repository map

| Path | What it is |
|---|---|
| [MANIFESTO.md](MANIFESTO.md) | Why software development with AI needs constraints, not software factories |
| [docs/FC-IS_Methodology.md](docs/FC-IS_Methodology.md) | The full Go + htmx + MariaDB + sqlc implementation specification |
| [docs/BUILD_WORKFLOW.md](docs/BUILD_WORKFLOW.md) | The 8-phase build workflow with exit gates |
| [docs/ACCEPTANCE_CRITERIA_TEMPLATE.md](docs/ACCEPTANCE_CRITERIA_TEMPLATE.md) | Short, human-readable acceptance criteria template |
| [skills/fc-is-vibe-code/SKILL.md](skills/fc-is-vibe-code/SKILL.md) | Agent skill that runs the full build workflow |
| [skills/fcis-scope/SKILL.md](skills/fcis-scope/SKILL.md) | Agent skill that scopes any change to the smallest layer and file set |
| [LICENSE](LICENSE) | MIT |

## The stack at a glance

| Layer | Choice |
|---|---|
| Backend | Go (net/http + chi) |
| Frontend | Go `html/template` + htmx (CDN, for dynamic components) + Tailwind (CDN) + vanilla JS when needed |
| Database | MariaDB 10.6+ / MySQL + sqlc |
| Architecture | Functional Core, Imperative Shell (three layers, cross-contamination forbidden) |
| Delivery | One compiled binary on a cheap VPS |

## The workflow at a glance

1. **Mock first**: HTML + Tailwind CDN + minimal vanilla JS for dynamic interactions, split into `app.js`, `content.js`, `data.js`, and HTML templates.
2. **Acceptance criteria**: short, human-readable, testable; the QA source of truth.
3. **Go skeleton**: port every mock page to server-rendered Go templates (htmx partials for dynamic components) with no data wiring.
4. **Data layer**: SQL schema first → migrate → sqlc → pure core rules + tests → mappers.
5. **Integrate flow by flow**: one user flow at a time; never the whole product in one prompt.
6. **QA**: verify every acceptance criterion ("verified, not read").
7. **Security pass**: checklist audit and fixes.
8. **UX pass**: real-user review and fixes. Ship.

Full details: [docs/BUILD_WORKFLOW.md](docs/BUILD_WORKFLOW.md).

## Dynamic components with HTMX

Server-rendered does not mean static. When a screen needs a dynamic component, use [htmx](https://htmx.org) (loaded from CDN, no build step):

- Markup declares the behavior: `hx-get`, `hx-post`, `hx-put`, `hx-delete`, `hx-target`, `hx-swap`, `hx-trigger`, plus `hx-indicator` and `hx-confirm` for loading and confirmation states.
- The Go handler receives the request and returns an HTML partial from `templates/partials/`. htmx swaps that fragment into the target element.
- State stays on the server. No client-side store, no JSON API contract, no npm.
- Good fits: live search, inline edit, modals, tabs, polling, dependent form fields, toast errors, and confirming destructive actions.
- Partials are named for their swap target: `task-rows.html` returns `<tr>` rows, `error-toast.html` returns a `<div>`.
- Use vanilla JS only for what HTML and htmx cannot express (clipboard, drag and drop, canvas, complex local-only widgets).
- Plain links and forms must still work without JavaScript.
- If the product genuinely requires a rich SPA, treat React as an explicit, case-by-case exception.

```html
<input type="search" name="q"
       hx-get="/tasks/search"
       hx-target="#task-list"
       hx-swap="innerHTML"
       hx-trigger="keyup changed delay:300ms"
       hx-indicator="#search-spinner">
<div id="task-list">{{template "task-rows.html" .Tasks}}</div>
```

## The three layer laws

| Layer | Owns | Never contains |
|---|---|---|
| Functional Core (`internal/core/`) | Pure business logic, validation, calculations, domain types | I/O, HTTP, DB, templates, `time.Now()`, `os` |
| Imperative Shell (`internal/shell/`) | HTTP handlers, DB queries, rendering, config, wiring | Business-rule `if` statements |
| Presentation (`templates/`) | HTML, htmx attributes, display toggles | Business logic or calculations |

Plus: SQL is the source of truth (sqlc, not an ORM). Never edit generated `internal/db/` code.

## Using the skills

The repo ships two Agent Skills following the [Agent Skills](https://agentskills.io) standard:

| Skill | Use it when |
|---|---|
| `fc-is-vibe-code` | Starting a new product or feature from an idea, or advancing the build workflow phase by phase |
| `fcis-scope` | Fixing or changing an existing FC-IS codebase; finds the smallest owning layer and file set before reading code |

**Install (Command Code / Claude Code / other Agent Skills-compatible tools):**

```bash
# project-level (inside the repo you are working on)
mkdir -p .commandcode/skills
cp -R /path/to/FC-IS-Vibe-Code-Stack/skills/fcis-scope /path/to/FC-IS-Vibe-Code-Stack/skills/fc-is-vibe-code .commandcode/skills/

# or user-level (available in every project)
mkdir -p ~/.commandcode/skills
cp -R /path/to/FC-IS-Vibe-Code-Stack/skills/fcis-scope /path/to/FC-IS-Vibe-Code-Stack/skills/fc-is-vibe-code ~/.commandcode/skills/
```

If your tool reads `.agents/skills/` instead, copy the same two skill folders there.

Then invoke `/fc-is-vibe-code start <idea>` or `/fcis-scope <what to change>`.

## Credit & references

Functional Core, Imperative Shell was named by **Gary Bernhardt** in his 2012 talk *Boundaries*.

- [Boundaries (Gary Bernhardt, 2012)](https://www.destroyallsoftware.com/talks/boundaries)
- [Functional Core, Imperative Shell (Destroy All Software screencast)](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell)
- [Simplify Your Code: Functional Core, Imperative Shell (Google Testing Blog)](https://testing.googleblog.com/2025/10/simplify-your-code-functional-core.html)

Written by **Ryan Wong**, CTO of Manaknight Inc. and CEO of AIOTF Software.

## License

MIT. See [LICENSE](LICENSE).
