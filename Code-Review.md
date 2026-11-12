# Code Review

The rules a PR must follow (architecture, tests, Definition of Done, commits) are in
[AGENTS.md](https://github.com/Swent106/Spotted/blob/main/AGENTS.md). This page is about **how we
review**. Claim the review first: see
[Team Workflow → Claiming a PR review](Team-Workflow#claiming-a-pr-review).

## Before asking for a review (author)
- The PR meets the Definition of Done in
  [AGENTS.md](https://github.com/Swent106/Spotted/blob/main/AGENTS.md#definition-of-done),
  CI is green and the SonarCloud quality gate passes.
- The description says what, why and how to test, and contains `Closes #<issue>`.
- It is **ready for review ≥ 24h before the end of the sprint**.

## What to check, in this order
1. **Does it do what the issue asks?** Read the acceptance criteria, then the code. Run the app
   for UI changes.
2. **Is it correct?** Edge cases: empty lists, no network, permission denied, signed out, two
   quick taps, old documents without the new field.
3. **Is it tested?** Would a test fail if the feature broke? A test that asserts nothing useful
   doesn't count.
4. **Does it follow AGENTS.md?** Architecture, test tags, AI acknowledgment, View and ViewModel
   in separate PRs.
5. **Is it simple?** Duplicated code, dead code, a smaller way to do the same thing.

## How to write comments
- Start each comment with its weight:
  - **Must fix:** blocks the merge (bug, missing test, broken rule).
  - **Should fix:** better done now, but can become a follow-up issue if the author agrees.
  - **Nit:** small style point, optional.
- Say *what* is wrong and *why*, and suggest a fix. Comment on the code, not the person.
- Keep it short: a few precise comments help more than many vague ones.

## Approving
- Approve only when every *Must fix* is resolved and CI is green.
- *Request changes* when something must be fixed; *Comment* for questions.
- After the author pushes changes, review again: the approval must be on **the version that is
  merged**.
