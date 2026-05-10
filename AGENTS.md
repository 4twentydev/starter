# AGENTS.md

Repository-level instructions for coding agents.

## Mission

Build maintainable software with clear tests, small changes, and explicit reasoning.

## Working style

- Make focused changes; avoid unrelated refactors.
- Prefer readable code over clever code.
- Update docs when behavior or setup changes.
- Add or update tests for behavior changes.

## Standard workflow

1. Read relevant files before editing.
2. Propose a concise plan for non-trivial work.
3. Implement in small, reviewable commits.
4. Run checks before finalizing.
5. Summarize what changed and why.

## Commands (edit per project)

- Install dependencies: `<replace-with-install-command>`
- Run app: `<replace-with-run-command>`
- Run tests: `<replace-with-test-command>`
- Lint/format: `<replace-with-lint-command>`

## Code conventions

- Keep functions small and single-purpose.
- Use descriptive names.
- Handle errors explicitly.
- Avoid introducing dead code or TODOs without context.

## Directory conventions

- `src/` application code
- `tests/` automated tests
- `docs/` design notes and architecture docs
- `scripts/` repeatable automation scripts

## PR / change checklist

- [ ] Behavior change is tested.
- [ ] Docs updated where needed.
- [ ] Commands run successfully.
- [ ] Risky assumptions called out.
