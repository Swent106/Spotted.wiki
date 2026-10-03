# Branch Naming Conventions

Consistent branch names make it easy to understand what the branch is about and what it is meant to deliver.

## Branch format

```text
<type>/<issue-number>-<short-description>
```

- **Type**: the category of work (see [Branch Types](#branch-types)).
- **Issue number**: the ticket the branch relates to (e.g., `42` for issue `#42`).
- **Short description**: 2 to 5 words summarizing the work, separated by hyphens.

## Branch Types

| Type        | Usage                                      | Example                            |
|-------------|--------------------------------------------|------------------------------------|
| `feature/`  | New feature or enhancement                 | `feature/42-report-lost-pet`       |
| `fix/`      | Bug fix                                    | `fix/57-map-marker-offset`         |
| `hotfix/`   | Urgent fix applied directly on production  | `hotfix/63-login-crash`            |
| `docs/`     | Documentation only                         | `docs/12-update-wiki-home`         |
| `refactor/` | Code restructuring without behavior change | `refactor/30-split-pet-service`    |
| `test/`     | Adding or updating tests                   | `test/48-pet-search-endpoint`      |
| `chore/`    | Maintenance, dependencies, tooling, CI     | `chore/21-upgrade-dependencies`    |
| `release/`  | For branches preparing a release           | `release/v1.2.0`                   |

## Best Practices
1. Use the Right Type\
   Pick the prefix that best describes the main purpose of the branch. If a branch mixes several types of work, consider splitting it into several branches.

2. Reference the Issue\
   Always include the issue number right after the prefix. It links the branch to its requirement and makes it easy to find the context.

3. Write Short, Meaningful Descriptions\
   Use 2 to 5 words that describe the goal of the branch, not the technical details. Avoid vague names like `update` or `stuff`.

4. Use Lowercase and Hyphens\
   Write everything in lowercase and separate words with hyphens (`-`). Avoid spaces, underscores, accents, and special characters.

5. Write in English\
   Keep the language consistent with commits, issues, and the rest of the project.

6. Keep Branches Short-Lived\
   A branch should live for days, not weeks. Merge early and often to limit conflicts, and split large features into smaller branches.

## Examples

### Good Branch Names

```text
feature/42-report-lost-pet
feature/45-found-pet-notification
fix/57-map-marker-offset
docs/12-update-wiki-home
refactor/30-split-pet-service
```

### Bad Branch Names

```text
fix                                                            # No issue, no description
my-branch                                                      # Meaningless
Feature/Report_Lost_Pet                                        # Uppercase and underscores
feature/42                                                     # No description
john-work                                                      # Personal name instead of purpose
feature/add-the-new-lost-pet-reporting-form-with-photo-upload  # Far too long
```