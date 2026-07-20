# AI Assistant & Project Guidelines

This document helps human contributors and AI coding assistants work consistently on the **FlyRank Capstone** project.

---

## Coding Conventions

### General

- Write clear, readable code over clever one-liners.
- Keep functions small and focused on one task.
- Use meaningful variable and function names (e.g. `getUserById`, not `getData`).
- Add comments only when the *why* is not obvious from the code itself.

### JavaScript / Node.js

- Use **ES modules** (`import` / `export`) unless the project is configured for CommonJS.
- Prefer `const` by default; use `let` only when reassignment is needed. Avoid `var`.
- Use `async/await` for asynchronous code instead of raw Promise chains when possible.
- Handle errors explicitly — do not silently swallow exceptions.
- Use strict equality (`===`) unless loose equality is intentional.

### Formatting

- Use 2-space indentation.
- Use single quotes for strings unless the string contains a single quote.
- End statements with semicolons.
- Keep lines reasonably short (aim for under 100 characters).

### File naming

- Use **kebab-case** for file and folder names (e.g. `user-service.js`).
- Use **camelCase** for functions and variables.
- Use **PascalCase** for classes (e.g. `UserController`).

---

## Project Structure

This repository is organized for a Node.js capstone project. As the project grows, follow this layout:

```
flyrank-capstone/
├── src/              # Application source code
│   ├── index.js      # Entry point
│   ├── routes/       # Route handlers
│   ├── services/     # Business logic
│   └── utils/        # Shared helpers
├── tests/            # Test files
├── docs/             # Additional documentation (optional)
├── .gitignore
├── CLAUDE.md         # This file
├── LICENSE
├── package.json      # Project metadata and dependencies
└── README.md         # Project overview
```

When adding new features, place files in the most appropriate folder rather than creating ad-hoc directories.

---

## Git Commit Conventions (Conventional Commits)

All commits should follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### Format

```
<type>(<optional scope>): <short description>

[optional body]

[optional footer]
```

### Common types

| Type       | When to use                                      |
|------------|--------------------------------------------------|
| `feat`     | A new feature                                    |
| `fix`      | A bug fix                                        |
| `docs`     | Documentation only                               |
| `style`    | Formatting, no logic change                      |
| `refactor` | Code change that neither fixes nor adds a feature|
| `test`     | Adding or updating tests                         |
| `chore`    | Maintenance (deps, config, tooling)              |

### Examples

```
feat: add user login endpoint
fix(auth): handle expired session tokens
docs: update installation steps in README
chore: add eslint configuration
```

### Rules

- Use the imperative mood in the subject line ("add feature", not "added feature").
- Keep the subject line under 72 characters.
- Do not end the subject line with a period.
- Reference issue numbers in the footer when applicable (e.g. `Closes #12`).

---

## AI Assistant Guidelines

When using Cursor, Claude, or other AI tools on this project:

1. **Read before writing** — Review existing code and this file before making changes.
2. **Keep changes focused** — Solve the requested task without unrelated refactors.
3. **Match project style** — Follow the conventions above and mirror patterns already in the codebase.
4. **Explain significant changes** — Summarize what was changed and why when the diff is non-trivial.
5. **Do not commit secrets** — Never add API keys, passwords, or `.env` files to the repository.
6. **Prefer simple solutions** — Choose the straightforward approach suitable for a learning project.
7. **Update docs when needed** — If you add setup steps or change project structure, update `README.md` accordingly.
8. **Ask when uncertain** — If requirements are ambiguous, clarify before making large architectural decisions.

---

## Questions?

If something in this document is unclear or outdated, update it as part of your work and mention the change in your commit message (`docs: clarify project structure in CLAUDE.md`).
