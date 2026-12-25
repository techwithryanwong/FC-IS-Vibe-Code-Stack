# The FC-IS Vibe Code Manifesto

**Stop building software factories. Start engineering with AI.**

*Ryan Wong, CTO, Manaknight Inc. · CEO, AIOTF Software*

*Version 1.0 · 2026*

---

## The promise and the lie

Everyone is selling the same dream: describe your idea, let the AI write the whole plan, then let it write the whole product. They call it vibe coding. They call it a software factory.

For a non-developer who needs a throwaway prototype, that is magic.

For a developer building software that has to survive real users, it is a trap.

Not because AI cannot code. Because the moment you hand over the whole problem in one prompt, you have handed over the part that makes software good: the judgment.

An AI cannot read your mind. It does not know your customers. It has no taste. It does not know what to leave out.

It will produce a plan with confident sentences. The plan may be wrong. Then it will produce an architecture to match.

The model is not the problem. The missing engineering is.

## The hard part moved. It did not disappear.

AI is extremely good at execution.

Point at a bug, it fixes it. Give it a clear change, it implements it. Ask for tests, it writes them. That is what these models were built to do.

The hard part of software has never been typing.

It is deciding what to build, what not to build, how it should feel, who it is for, and what constraints it has to live inside.

AI cannot do that for you. There is no prompt that extracts taste.

So split the work honestly:

- Humans own the taste, the plan, the acceptance criteria, and the constraints.
- AI owns the execution, inside the constraints.

You do not outsource the thinking. You make the thinking cheap to verify.

## Your stack is not built for AI

Here is the uncomfortable truth about the modern default stack: it was chosen for human familiarity, not for AI legibility. React. TypeScript. A Python backend. Postgres. A dependency tree with a thousand leaves.

It works. It also burns resources, hides behavior behind layers of framework magic, and gives a model an enormous surface area to get wrong.

If AI writes most of your code, you should choose the stack that is easiest for the model to reason about and cheapest to run.

That stack is not the default one.

## The stack: small, explicit, server-rendered, Go

```
Backend:      Go (net/http + chi)
Frontend:     Go html/template + htmx (CDN, server-driven partials) + Tailwind (CDN) + vanilla JS
Database:     MariaDB 10.6+ / MySQL + sqlc (SQL as source of truth)
Architecture: Functional Core, Imperative Shell
Delivery:     one binary on a cheap VPS
```

**Go on the backend.** Compiled, fast, boring, easy to read, easy to reason about, one binary to ship. Go was designed for fast builds, and it shows: the edit-run loop stays short. Rust is excellent for systems and when you need maximum control, but for web products it taxes you with longer compile times and a slower feedback cycle you do not need. When AI writes the code, you capture the efficiency of Go without paying the human learning cost.

**Server-rendered HTML.** The industry walked away from server rendering because PHP apps were messy. We invented SPAs, then Next.js "server components", then quietly reinvented server rendering. Server rendering was right the first time. Build the app with Go templates and HTML.

**Dynamic components? Use htmx.** Server-rendered does not mean static. When a screen needs a dynamic component, htmx is the tool: markup declares the behavior with attributes (`hx-get`, `hx-post`, `hx-target`, `hx-swap`, `hx-trigger`), the Go handler returns an HTML partial, and htmx swaps it into the page. State stays on the server. There is no client-side store, no JSON API contract, and no build step. Live search, inline edit, modals, tabs, polling, and validation can all be server-driven HTML fragments. Use vanilla JavaScript only for what HTML and htmx cannot express (clipboard, drag and drop, canvas, complex local-only UI). Links and forms still work without JavaScript. If the product genuinely needs a rich SPA, make React the deliberate exception, not the default.

**Tailwind via CDN, no build step.** No npm, no bundler, no node_modules, no build pipeline. CSS and vanilla JS where the page needs them.

**SQL as the source of truth.** No ORM. Your schema lives in SQL. sqlc generates the types mechanically. No reflection magic, no hidden query behavior, no "forgot to update the model" bug.

**A database you can run anywhere.** MariaDB/MySQL is my preference, but the principle matters more than the pick: a relational database, explicit SQL, migrations you can read.

**A cheap VPS.** This stack fits on a $10-a-year VPS. Performance that used to require a container orchestra fits next to a spreadsheet. You do not need a platform team to serve your first thousand users.

And Go has a quieter advantage: the ecosystem is small. There are fewer packages, fewer habits, fewer bad patterns in the training data than in JavaScript's npm free-for-all. When AI reaches for Go, it reaches for the standard library more often and a trendy dependency less often.

## The architecture: Functional Core, Imperative Shell

The pattern has a name, and it is not mine. Gary Bernhardt named it **Functional Core, Imperative Shell** in his 2012 talk *Boundaries*.

The idea is simple: put every decision in the middle. Put everything that touches the outside world at the edge.

- **Functional Core**: pure business logic, validation, calculations, rules. No I/O. No database. No HTTP. No clock. No randomness.
- **Imperative Shell**: HTTP handlers, database queries, template rendering, config, logging. Thin adapters that gather input, call the core, execute the result, and render.
- **Presentation**: HTML templates and display-only markup. No business logic.

Every line of code belongs to exactly one layer. Cross-contamination is forbidden.

That rule is worth more with AI than it ever was with humans.

An AI gets lost in a codebase with five places for everything. It makes assumptions. It puts a business rule in a handler because that is where it happened to be looking. It stamps `time.Now()` inside a pure function and makes the test flaky. It edits generated code because nobody told it not to.

FC-IS removes the ambiguity. Each decision has one obvious home. Each change has one obvious layer. There are fewer files, a smaller context window, fewer assumptions, and fewer places for the model to be confidently wrong.

The architecture is the prompt.

## Software has two jobs. AI does one.

After the architecture is in place, treat every task as one of two jobs.

**Job one: fix a known problem.** You can point at the issue, the expected behavior, the failing test. AI is excellent here. Give it the exact surface. Let it work.

**Job two: decide what to build and how.** This is where products are won and lost. AI cannot read your mind, cannot know your user, and has no taste. You have to do this part. You can use AI as a thinking partner, but you own the decision.

The mistake is letting AI do job two because it is confident.

The gain is doing job two yourself and letting AI carry job one at speed.

## The workflow: never ask for everything at once

The biggest determinant of whether AI produces good software is not the model. It is the size of the step you ask it to take.

Big prompt, big context, big surface, big mistakes.

Small step, clear layer, explicit acceptance check, correct result.

Build in this order:

### 1. Mock first

Before a backend, before a database, before a framework, build the prototype in HTML that runs.

Use Tailwind via CDN and vanilla JavaScript. For dynamic pieces in the mock, prototype interactions with minimal vanilla JS; once the Go server exists, those dynamic components become htmx partials. Split the files so the mock is portable:

- `app.js`: behavior and state
- `content.js`: every string in one place
- `data.js`: fixture data
- HTML templates: structure only

This is not a throwaway. If you keep it as HTML, fine. If you migrate it to React or another SPA later, fine. You built the interface in the cheapest possible medium and can move it anywhere.

And if the mock is right, half the battle is already won.

### 2. Write the acceptance criteria

Write a short, human-readable acceptance criteria document. Not a forty-page BRD. A list of outcomes a human can read and check.

It does two jobs:

- It makes you decide what "done" means before AI starts.
- It gives the AI a source of truth to QA the product against.

No acceptance criteria, no done.

### 3. Stand up the Go skeleton

Create the FC-IS Go project. Move every mock page into Go server-rendered templates, one page at a time, with no data wiring yet.

The goal is a running server that serves every screen from the real routing and template structure. Frontend seated, backend empty. Wire dynamic components with htmx: the handler returns an HTML partial from `templates/partials/`, and the markup uses `hx-get`, `hx-post`, `hx-target`, `hx-swap`, and `hx-trigger`. Use vanilla JS only for interactions htmx cannot express.

Do not add the database yet. Do not integrate flows yet.

### 4. Build the data layer

Now the schema. SQL first. Run the migration. Write the sqlc queries. Generate the types. Build the domain types and pure rules in the core. Write the mappers.

No ORM. No business logic in SQL triggers. No editing generated files.

Run the core tests. They are pure, fast, and need no mocks.

### 5. Integrate flow by flow

Now connect the two sides, one user flow at a time.

For each flow: the core rule, the query, the mapper, the thin handler, the template (a full page or an HTML partial for htmx). Verify it works. Then start the next flow.

Never send the whole product in one prompt. Flow by flow is how you keep the AI from making assumptions across files it cannot hold in its head.

### 6. QA against the criteria

Run the product against the acceptance criteria. Click it, curl it, render it, test it. "Verified, not read" is the standard.

Fix failures one at a time.

### 7. Security pass

Run a security checklist against the finished product. Auth, sessions, input validation, access control, secrets, injection, XSS, CSRF, rate limiting, headers, dependency hygiene.

Have AI find the issues. Fix them. Re-test.

### 8. UX pass

Put the product in front of a human. Find the confusing screen, the empty state, the error message, the extra click. Fix it.

Now it is a SaaS, not a demo.

## Default choices that save weeks

- **Magic-link login for everything.** No passwords, no reset flow, no password storage, no "forgot password". One email link and a session.
- **SMTP2GO for email.** Boring, reliable delivery.
- **Stripe for payments.** Do not build billing. Integrate it properly, including idempotent webhooks.
- **Real data only.** If the database is down, fail loudly. Fixtures are for tests, not production. Never serve invented data.

## What AI must never decide for you

AI can propose all of these. It must not decide any of them:

- What to build, and just as importantly, what to leave out
- Who the user is and what they need
- What the product feels like
- The data model and its trade-offs
- Access control, permissions, and what is private
- Anything involving money, billing, or entitlements
- What "done" means

The model is a brilliant pair of hands. It is not the owner of the product.

## The objections

**"My product is too complex and dynamic for server-rendered HTML."**
Usually it is not. Most "we need React" apps are forms, lists, modals, and tables. Server-rendered HTML plus htmx handles them with a fraction of the code: the server returns an HTML partial and htmx swaps it into the page. Use vanilla JS only for what HTML and htmx cannot express. If you genuinely need a rich SPA, use one. Make it a case-by-case decision, not the starting assumption.

**"Rust is safer and faster than Go."**
Sometimes. Rust is the right tool when you need systems-level control. For a web product with an AI-assisted loop, compile time is a product feature. Go's fast feedback keeps the iteration tight, and Go's efficiency still puts you far ahead of the default stack.

**"Everyone uses React/Python/Postgres. AI knows it better."**
AI also knows how to produce enormous, dependency-heavy, framework-warped codebases. Training exposure is not the same as fit. You are not trying to blend in with the training data. You are trying to ship software the model can reason about and you can afford to run.

**"Our team doesn't know Go."**
If AI is writing most of the code, that matters less every month. What you need to know is the architecture, the acceptance criteria, and how to verify. FC-IS makes the code small enough to learn while you ship it.

**"This is anti-AI."**
The opposite. This is only possible because AI is this good at execution. The manifesto is about giving AI the best possible conditions: a small, explicit, server-rendered, well-layered codebase with one obvious place for every decision.

## The challenge

Do not prompt a software factory.

Write the mock. Write the acceptance criteria. Stand up the skeleton. Build the data layer. Wire one flow at a time. Verify. Secure it. Polish the UX. Ship.

Then do it again.

The model was never the differentiator. The constraints were.

**You are already holding the prompt.** It is your codebase.

---

*FC-IS (Functional Core, Imperative Shell) was named by Gary Bernhardt in his 2012 talk "Boundaries". Further reading: [Boundaries](https://www.destroyallsoftware.com/talks/boundaries) · [Functional Core, Imperative Shell screencast](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell) · [Google Testing Blog: Simplify Your Code](https://testing.googleblog.com/2025/10/simplify-your-code-functional-core.html).*
