---
name: angular-code-style
description: Michael's TypeScript and Angular code style, taken from his own commits in the MiCOURT Finance UI. Use whenever writing, editing, or reviewing TypeScript or Angular code (services, components, specs) in a MiCOURT UI repo, and tell any subagent that writes such code to follow ~/.claude/skills/angular-code-style/SKILL.md. Covers structure, naming, constants, braces, templates, and test shape. For comments, follow the code-comments skill; this one only adds how rarely they appear.
---

# Angular code style

Derived from Michael's commits in `MiCourt.Finance.Ui` (excluding commits co-authored by Claude), compared against Claude-written code he flagged as not his style. The repo's lint and prettier config still win on formatting; these are the choices lint leaves open.

## Comments: fewer than you think

- No doc comment on a class, service, or component. Of ~400 non-spec files in Finance, 5 have a `/** */` block. The class name and its public methods say what it is.
- Most functions and fields have no comment. Comment only a real trap or workaround, in one plain line, per the `code-comments` skill.
- He writes the reason the way he'd say it: `// sessionStorage may be full or unavailable; fall back to in-memory only.`, `// We don't want to do expensive array traversal on every re-render.`
- Don't leave a comment justifying each tuning value or design choice ("Long enough for X to land after Y"). If the number needs a reason, one short clause.

## Constants

- Module constants are private: `const USER_POLICIES_CACHE_TTL_MS = 10 * 60 * 1000;`. Export one only when other production code uses it.
- Don't export constants just so specs can import them. Specs redeclare the value at the top (`const USER_POLICY_STORAGE_KEY_PREFIX = 'financeUserPolicyCache:';`) or write it inline (`nowSpy.mockReturnValue(10 * 60 * 1000 + 1)`).

## Structure and naming

- Plain, direct code over clever constructs. Build cache keys with a small named helper returning a template string (`userPolicyCacheKey(tenantKey, policyName)` → `` `${tenantKey}::${policyName}` ``), not `JSON.stringify([a, b])`.
- Name locals for what they are: `inMemory`, `persisted`, `response$`, `remainingCount`, `moreResultsExist`, `fewResultsShown`. Pulling a condition into named booleans before an `if` is his habit.
- Keep the cache shape simple: a `Map` with the entry type inline, set on request and deleted on error. Don't add guards for races that can't matter in practice (like "only evict if this entry is still the current one").
- Braces on every `if` that does something: `if (!raw) {\n  return null;\n}`. A one-line `if (x) { return false; }` is fine; a braceless `if (x) doSomething();` is not.
- Arrow callbacks in `tap`, `catchError`, `subscribe` get explicit return types where lint wants them: `next: (response): void => { ... }`.

## Components

- Template in its own `.html` file with `templateUrl`, not an inline `template:` string, even for a small wrapper.
- No class doc comment on the component.

## Tests

- Start a service or component spec with `it('should be created', ...)`.
- Group with `describe` by method or concern: `describe('getUserPolicies caching', ...)`.
- Test names are short and state one behavior: `'reuses a cached response on repeated calls for the same tenant'`, `'does not cache failed requests'`, `'re-fetches after the cache TTL expires'`, `'re-fetches for another tenant'`.
- No compound names joined by ", and", ", so", or "once ... and ...". If a name needs two clauses, it's two tests.
- Subscribe in the test directly and assert inside or after; don't wrap calls in an `outcome` object helper with `failed` flags.
- Assert calls with `toHaveBeenCalledTimes` and `toHaveBeenNthCalledWith`.
- Spy on time with `const nowSpy = jest.spyOn(Date, 'now'); nowSpy.mockReturnValue(0);` and restore it with `nowSpy.mockRestore()`.

## Before and after

| Claude wrote | His style |
|---|---|
| A three-line `/** ... */` above `UserCourtsService` explaining retries and why the portal selector needs them | No class comment |
| `export const USER_COURTS_CACHE_TTL_MS` imported by the spec | `const USER_COURTS_CACHE_TTL_MS` in the service; the spec uses `10 * 60 * 1000` |
| `if (this.entries.get(userId) === entry) this.entries.delete(userId);` | `this.userCourtsCache.delete(userId);` inside `error: (): void => { ... }` |
| `template: \`@if (courts(); as courts) { ... }\`` inline | `templateUrl: './court-selector.component.html'` |
| `it('errors once every retry has failed, and reads again on the next call')` | `it('errors after the last retry fails')` and `it('does not cache failed requests')` |
| `it('shows the selector with no courts when the load fails, so it reads them itself')` | `it('passes the selector an empty list if loading courts fails')` |
