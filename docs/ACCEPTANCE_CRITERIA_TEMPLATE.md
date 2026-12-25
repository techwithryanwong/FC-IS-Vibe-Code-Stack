# Acceptance Criteria — <Product>

> Keep this short and human-readable (1–2 pages). This is the source of truth the AI will QA the product against in Phase 6. It is not a BRD.

## Product summary

One paragraph: what the product is, who it is for, and the single outcome it delivers.

## Primary user flows

### Flow 1 — <name>

- **Given** <starting state>
- **When** <user action>
- **Then** <observable outcome>
- **Empty / loading / error states:** <what the user sees>
- **Edge cases:** <limits, duplicates, permissions, invalid input>

### Flow 2 — <name>

- **Given** <starting state>
- **When** <user action>
- **Then** <observable outcome>
- **Empty / loading / error states:** <what the user sees>
- **Edge cases:** <limits, duplicates, permissions, invalid input>

### Flow 3 — <name>

- **Given** <starting state>
- **When** <user action>
- **Then** <observable outcome>
- **Empty / loading / error states:** <what the user sees>
- **Edge cases:** <limits, duplicates, permissions, invalid input>

## Screens & states

| Screen | Purpose | Empty state | Error state |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## Data rules

- <validation, ownership, permissions, calculations>
- <what must never happen>
- <what happens when the database is unreachable>

## Non-goals (explicitly out of scope)

- <not in v1>
- <not in v1>
- <not in v1>

## Verification checklist

- [ ] Every primary flow works end to end
- [ ] Every error, empty, and loading state renders
- [ ] Permissions verified for each role
- [ ] No console errors
- [ ] `go test ./...` passes
- [ ] `sqlc generate` is clean
- [ ] No fixture data in production paths
