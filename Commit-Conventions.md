# Commit Conventions
Following those conventions will facilitate code review and improve the overall maintainability of this project.

## Commit Format
```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

- **Type**: the category of change (see [Commit Types](#commit-types)).
- **Scope** (optional): the part of the codebase affected, in parentheses.
- **Description**: a short summary of the change.
- **Body** (optional): the motivation behind the change and what was done.
- **Footer** (optional): issue references and breaking changes.

## Commit Types

| Type       | Usage                                           | Example                                      |
|------------|-------------------------------------------------|----------------------------------------------|
| `feat`     | New feature                                     | `feat(report): add lost pet form`            |
| `fix`      | Bug fix                                         | `fix(map): correct marker offset`            |
| `docs`     | Documentation only                              | `docs: update wiki home page`                |
| `style`    | Formatting only, no change in behavior          | `style: apply prettier formatting`           |
| `refactor` | Code restructuring without behavior change      | `refactor(pet): split service into modules`  |
| `perf`     | Performance improvement                         | `perf(search): add index on pet location`    |
| `test`     | Adding or updating tests                        | `test(search): cover empty results`          |
| `build`    | Build system or dependencies                    | `build: upgrade framework to latest version` |
| `ci`       | Continuous integration configuration            | `ci: add lint job to workflow`               |
| `chore`    | Other maintenance tasks                         | `chore: update gitignore`                    |
| `revert`   | Revert a previous commit                        | `revert: remove photo upload`                |

## Best Practices

1. Make Atomic Commits\
   One commit = one logical change. If a commit fits several types, go back and split it. Smaller commits are easier to review, revert, and understand.

2. Use the Imperative Mood\
   Write as if giving a command: `add`, `fix`, `remove`, not `added` or `adds`. A good test: the message should complete the sentence "If applied, this commit will...".

3. Do Not Capitalize the Description\
   The description starts with a lowercase letter: `feat: add login`, not `feat: Add login`.

4. Keep the Subject Line Short\
   Aim for 50 characters or less for the whole first line, and do not end it with a period.

5. Describe the What and the Why\
   Avoid vague messages like `fix` or `update stuff`. Use the body to explain the reasoning when the subject is not enough.

6. Use the Body When Needed\
   Leave a blank line after the subject, then wrap lines at 72 characters.

7. Reference Issues\
   Link the commit to its ticket in the footer (`Refs #42`, `Closes #42`).

8. Write in English\
   Keep the language consistent with branches, issues, and the code.

## Breaking Changes
A breaking change is a change that is not backward compatible. It must be flagged in one of two ways, and can be used with any type.

With a `!` before the colon:

```text
feat(api)!: change pet search response format
```

With a `BREAKING CHANGE:` footer (always uppercase):

```text
feat(api): change pet search response format

BREAKING CHANGE: the `location` field is now an object
with `lat` and `lng` instead of a string.
```

Both can be combined. If `!` is used, the footer may be omitted and the description should explain the breaking change.

## Linking Commits to Issues

Add references in the footer, after a blank line:

```text
fix(auth): resolve password reset issue

Closes #56
```

| Keyword          | Effect                                        |
|------------------|-----------------------------------------------|
| `Closes #42`     | Closes the issue when merged into `main`      |
| `Refs #42`       | Links the commit to the issue without closing |

## Examples
### Good Commit Messages
```text
feat(report): add lost pet form
```

```text
fix(map): correct marker offset on zoom

The marker position was computed before the map finished loading,
which shifted it on high zoom levels. Compute it after the load event.

Closes #57
```

```text
docs: correct spelling in installation guide
```

```text
refactor(pet): extract matching logic into a service
```

### Bad Commit Messages

```text
fix                                       # No description
Fixed bug in code                         # No type, past tense, vague
feat: Add Login.                          # Capitalized and ends with a period
update                                    # Meaningless
feat: add form, fix map and update docs   # Several changes in one commit
```
