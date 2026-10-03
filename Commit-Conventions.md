# Commit Conventions
Following those conventions will facilitate code review and improve the overall maintainability of this project.

## Commit Format
```text
<Subject>

<Description>
```

- **Subject**: the short desciption of the change.
- **Description**: more detailed optional description of the change.

## Best Practices
1. Write Clear and Descriptive Messages\
   The commit message should describe the **what** and **why** but not the **how** of the change. Also avoid generic messages like "fix" or "update" as they do not provide enough context.

2. Use the Imperative Mood\
   Write the message as if you are giving an order or command.

3. Keep the Message Short and Focused\
   Limit the subject line to <u>50 characters</u>. If more detail is needed, include a blank line after the subject line, followed by a more detailed explanation in the body.

4. Capitalize the First Letter of the Subject

5. Use the Body to Explain What and Why\
   If the subject line is not enough to convey the change, add more details in the body of the commit. The body should be wrapped at <u>72 characters</u> per line to ensure readability.

6. Reference Issues or Tickets (optional)\
   If your commit relates to a specific issue, reference it in the commit message by including a ticket number or issue ID.

## Examples

### Good Commit Messages
```
Add user authentication feature

Add a new authentication system using JWT to handle user login and session management.
This update includes token generation, middleware for protecting routes, and unit tests.

Related to #42
```

```
Fix typo in the README file
```

```
refactor: extract API request logic into a service class

Moved repetitive API request logic from controllers to a dedicated service class.
This improves maintainability and adheres to the DRY principle.
```
### Bad Commit Messages

```
fix                            # Unclear, first letter must be capitalized
```

```
Changes to the login feature   # No imperative mood
```

```
Fixed bug in code              # Unclear, no imperative mood
```
