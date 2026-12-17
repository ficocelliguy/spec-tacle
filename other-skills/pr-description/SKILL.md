---
name: pr-description
description: Write a pull request title, description, and "To test:" notes in Michael's style for the current branch. Use when asked to write, draft, or fill in a PR description, PR summary, testing notes, or test steps for a branch or Azure DevOps PR.
---

# PR description and testing notes

Derived from Michael's merged PRs across the MiCOURT repos (ReportDistribution, Finance, Forms, BatchPostcardNotices, TaxGarnishment). Match that voice; don't add structure his PRs never use.

## Gather

1. Find the fork point and read the whole diff: `git fetch origin`, then `git diff origin/master...HEAD` (and `--stat`). Read the non-test code first; skim tests only to learn what behavior is covered.
2. Get the story number from the branch name (`65800_subscription_endpoint` → `65800`).
3. Collect the concrete values a tester needs: endpoint routes and verbs, request body shapes, required permissions, seed scripts in `scripts/`, local URLs, a known tenant key (`TD54B-33-0625219-00-00` is the usual one), sample ids from seeds or tests.
4. If an ADO PR already exists for the branch, look it up (az needs `dangerouslyDisableSandbox`, since it writes logs to `~/.azure`):
   `az repos pr list --org https://dev.azure.com/mi-jis --project MiCOURT --source-branch <branch> --status all -o table`

## Title

`[<story#>] <Imperative sentence describing the change>`

- Sentence case, no trailing period. Says what the PR does, in plain words: "Prevent saving duplicate postcards", "Add caching policy to Forms API", "Correctly hilight invalid/missing fields in edit personal info flyout".
- It can be long when the "why" fits in it: "Prevent race condition between data dog and refit by setting up refit clients on app start instead of on first request".
- Split API/UI pairs get the same title with a suffix: "...Screens: API", "...Screens: UI".

## Description body

No headings, no bold, no "Summary"/"Changes" sections, no emoji, no checklists. Plain paragraphs, then the test steps.

Open with one of these two shapes:

- **New capability:** "This PR adds ..." / "This PR changes ..." / "This PR ensures ...", followed by what it's for. One to three sentences. E.g. "This PR adds several new endpoints to support creating and editing groups of users. These groups will later be used to subscribe to report slices."
- **Bug fix or behavior change:** "Previously, <what went wrong, in user terms>." then "This PR changes that." or a sentence saying what happens now. E.g. "Previously, finance UI would have issues when tokens expired. It would spam 401 or other error toasts... This branch intercepts requests with expired tokens and refreshes them first."

Then, only as needed:

- When the PR makes a few distinct changes, list them: "This PR makes two changes." followed by `1)` `2)` lines, or a `-` list of formatting/behavior rules.
- Secondary or unrelated commits go in a parenthetical aside: "( There is also a commit that silences several errors that unrelated unit tests were cluttering the logs with... )".
- Call out when most of the diff is tests or a migration: "Unit tests have been updated accordingly (which are the majority of the changes here)".
- Say so when nothing user-facing changes: "There are no user-facing changes."
- Mention permissions, migrations, or new config/secrets a reviewer needs to know about, briefly.
- Context links (Teams thread, spec-tacle page) go on their own line: "For history / context, see:" or "A visual summary and overview is here:". Only include links you actually have.

Keep it short. Explain the why in one clause, not a paragraph. No marketing words, no "robust", "comprehensive", "seamless". Don't restate the diff file by file.

## To test

A line reading `To test:` then a `-` bullet list (use `1)` numbering only when steps are separate scenarios). Write it for a teammate running it on their own machine.

- Imperative, casual, second person: "Spin up the front and back end together (remember to start the docker container with the API's db!)", "Open swagger at https://localhost:44388/docs, click Authorize, and paste your bearer token."
- Start with setup when it isn't obvious: `docker compose up`, run the API to migrate, point at the local DB not dev, seed scripts with their flags, where to get a bearer token (copy it from the report UI), which IAM permission is needed and that the tester probably has it.
- Give real values inline in backticks: tenant keys, ids, case numbers, form types, curl commands, endpoint paths with the verb (`GET /v1/slices/{id}/definition`).
- Put request bodies in a fenced block the tester can paste, with placeholders like `"<version from the GET>"`.
- State the expected result for each action, using "ensure ..." / "verify ..." / "It should ...". Nest a sub-list when a response has several things to check.
- Finish with negative cases prefixed "Error testing:", each with the expected status code (400, 404, 409, 403).
- For UI flows: list the user actions as "Ensure you can ..." lines.
- When there's nothing to click through: "To test: just smoke test and make sure the API works; no user-facing behavior changes".
- Mention people or resources to ask when data is hard to set up ("ask Miranda for details") only if the user tells you who.

## Output

- Run the draft through the `no-ai-slop` skill before showing it, keeping the style rules above (they win over generic edits).
- Show the title and the description in one fenced markdown block the user can paste into ADO.
- Don't update the ADO PR unless the user says to. If they do, write the body to a file and run
  `az repos pr update --org https://dev.azure.com/mi-jis --id <id> --title "<title>" --description "$(cat <file>)"` (outside the sandbox).
- Don't mention Claude or add attribution lines to the description unless the user asks.
