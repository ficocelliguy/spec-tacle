---
name: code-comments
description: Michael's style for code comments and doc comments (//, ///, /** */, XML summaries, docstrings) in any language. Use whenever writing, editing, or reviewing comments in code, including comments a subagent writes. Short, plain, one line when possible, and only when the comment says something the code can't.
---

# Code comments

How I write comments. Apply it to every comment you add or touch, in any language. When you dispatch a subagent that writes code, tell it to follow this skill (subagents don't load it on their own).

## When to comment

Write a comment only when it tells the reader something the code and its names don't:

- **Why**, when the reason isn't visible. `// Shared so that concurrent 401s spend the refresh token once.`
- **A workaround** for a library, framework, or tool quirk, naming the quirk. `// SQL Server orders a uniqueidentifier by its last six bytes first, not by its first bytes as .NET does.`
- **A non-obvious rule or ordering.** `// Build the interceptor first, so it sees the renewal start rather than a replay of it.`
- **A trap** someone would walk into if they "fixed" the code. `// Not named tenantKey: the policy would then demand view in that court.`
- **A TODO** with its trigger. `// TODO: remove this once the API supports the "missing ssn" filter.`

If deleting the comment loses nothing, delete it. Most code needs none.

## How it reads

- **One line.** Two if the reason truly needs it. Never a paragraph.
- **Plain words, short sentences.** Say it the way you'd say it to a teammate at the desk.
- **Lead with the point.** No "This method...", "Note that...", "The X that...", "Here we...".
- **Don't restate the name or signature.** A summary of `GetDetails` doesn't say "Gets the details". A property `Version` doesn't need "The version".
- **Present tense, active voice.** `// The raw update moved the row version, so the service read would fail. Ask the table.`
- **Name the real thing.** "SQL Server", "swagger's generated types", "the library's renewal" — not "the system", "the framework", "downstream".
- **No defensive essays.** Don't explain every case, every caller, or what could happen "if this ever changes". One reason is enough.
- **No spec or ticket ids** (`[AC-13.1]`, story numbers). The commit and the PR carry those.
- **No history.** Not "previously", "now", "changed to", "used to". Describe the code as it is.
- **No em dashes, no "simply", "just", "basically", "ensure", "robust".**
- Semicolons are fine for joining two short related clauses: `// sessionStorage may be full or unavailable; fall back to in-memory only.`

## Doc comments (XML `///`, JSDoc `/** */`)

Use them only where something consumes them: public API docs (e.g. Swagger on controller actions) or where the project's analyzers require them. Elsewhere prefer a plain `//` comment, or nothing.

- **One-line summary, verb first:** `/// <summary>Gets a slice's definition, filters and version.</summary>`
- Constructors: `/// <summary>Creates the controller.</summary>` and nothing more.
- `<param>` only when it adds a rule the name doesn't: allowed values, units, what blank means. `/// <param name="pageSize">10, 25 or 50.</param>`. Drop params that would only repeat the name.
- Class summaries say what the class is for in one line. `/// <summary>Reads and saves a slice's query definition and filters.</summary>`
- Interfaces, DTOs, models, entities: no summary that restates the type or property name. Comment only the rule: `// Bumped on each save so a save made from an older read is refused instead of overwriting.`

## Tests

- Arrange / Act / Assert markers are fine.
- A file-level comment only when the setup is non-obvious: `// Each test works in courts of its own and removes its slices afterwards.`
- Comment a test value only when why it was picked isn't clear: `// Has a hidden court column, a column with no heading and one whose heading needs trimming.`
- The test name says what's tested. Don't repeat it in a comment.

## Rewrites I've made

| Before | After |
|---|---|
| `// Not "...V1.Services": that namespace would shadow MiCourt.ReportDistribution.Data.Services for the "Services." names other tests use.` | `// Not "...V1.Services", which would shadow Data.Services for the "Services." names other tests use.` |
| `// A definition with a hidden court column, a column that leaves out its heading and one whose heading needs trimming.` | `// Has a hidden court column, a column with no heading and one whose heading needs trimming.` |
| `// IssuedDate is what the sort, and the filter below, name.` | `// The sort and the filter below both name IssuedDate.` |
| `/// <summary>Reads a slice's stored definition, filters and version in the caller's selected court.</summary>` | `/// <summary>Gets a slice's definition, filters and version.</summary>` |
| A five-line summary on a class saying what its endpoints do, who may call them, and which permission each needs | `/// <summary>Reads and saves a slice's query definition and filters.</summary>` |
| `/// <summary>Creates the controller</summary>` plus a `<param>` per injected service | `/// <summary>Creates the controller.</summary>` |
| Three-line `<summary>` on a property explaining a version counter, who bumps it, and why | `// Bumped on each save so a save made from an older read is refused instead of overwriting.` |
| `/// <summary>Each problem the request has, one message apiece.</summary>` | (deleted: the name says it) |

## Checklist before finishing

1. Does each comment say something the code can't? If not, delete it.
2. Is it one line? If two, does the second line earn its place?
3. Does it lead with the point and avoid restating the name?
4. Would a teammate say it this way out loud?
