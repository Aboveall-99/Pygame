# Commit Convention

This repo follows [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>: <short, imperative description>
```

## Types

- `feat:` — a new feature (e.g. `feat: add bullet firing for player 2`)
- `fix:` — a bug fix (e.g. `fix: correct player 2 boundary check`)
- `chore:` — maintenance, deps, config (e.g. `chore: add .gitignore`)
- `docs:` — documentation only (e.g. `docs: update README with controls`)
- `style:` — formatting, no logic change
- `refactor:` — code change that's neither a fix nor a feature
- `test:` — adding or fixing tests

## Guidelines

- Use imperative mood: "add", not "added" or "adding"
- Keep the summary line under ~50 characters
- Keep commits atomic — one logical change per commit
- Scope the message to what actually changed
