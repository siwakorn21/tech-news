# Repository Guidelines

## Project Structure & Module Organization

- `src/`: application code (modules, CLI, services).
- `tests/`: unit/integration tests mirroring `src/` tree.
- `scripts/`: one-off utilities (data import, maintenance).
- `assets/`: static files (images, sample data).
- `docs/`: design notes and ADRs.
- `.github/`: CI workflows and issue/PR templates.

Keep modules small and focused. Group by feature (e.g., `src/feed/`, `src/ui/`) rather than by layer when possible.

## Build, Test, and Development Commands

Use Make targets as a thin, cross-language wrapper. Add or adapt as the stack evolves.

- `make install`: install dependencies (e.g., `pip install -r requirements.txt` or `npm ci`).
- `make dev`: run the app locally with hot-reload where available.
- `make test`: run the full test suite with coverage.
- `make lint`: run linters and type checks.
- `make format`: apply code formatters.
- `make build`: produce a production build or artifact.

If no Makefile yet, run the underlying tool directly (e.g., `pytest -q`, `npm test`, `python -m src.main`).

## Coding Style & Naming Conventions

- Indentation: 4 spaces (Python); 2 spaces (JS/TS).
- Naming: `snake_case` for files/functions (Python), `camelCase` for variables, `PascalCase` for classes; folders use `kebab-case`.
- Formatting: Python — Black; JS/TS — Prettier.
- Linting: Python — Ruff/mypy; JS/TS — ESLint/TypeScript.
- Keep functions under ~40 lines; prefer pure, testable helpers.

## Testing Guidelines

- Frameworks: Python — pytest; JS/TS — Vitest/Jest.
- Layout: mirror `src/` (e.g., `tests/feed/test_parser.py`).
- Naming: test files `test_*.py` or `*.spec.ts`/`*.test.ts`.
- Coverage: target ≥ 80%; add regression tests with every bugfix.
- Run: `make test` (or `pytest -q` / `vitest run`).

## Commit & Pull Request Guidelines

- Commits: follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`). Keep messages imperative and scoped (e.g., `feat(feed): add RSS fetcher`).
- PRs: include description, linked issues, screenshots/logs for UX/CLI changes, and notes on testing/risks. Keep focused and under ~300 lines when feasible.
- Checks: PRs must pass `lint`, `test`, and `build` workflows.

## Security & Configuration

- Secrets: never commit; use `.env` and add `.env.example` with safe defaults.
- Inputs: validate and sanitize external data (feeds, URLs, files).
- Dependencies: update regularly; prefer pinned versions and lockfiles.

