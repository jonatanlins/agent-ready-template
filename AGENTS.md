# AGENTS.md

> **First-Time Setup:** If `BOOTSTRAP.md` exists in the repository root, read and follow it before doing any other work.

## Workspace Overview

<!-- 2–3 sentences: what this monorepo/workspace is for, target users, and core constraints. -->

- **Structure:** Monorepo organized into `apps/` (deployable applications/services) and `packages/` (shared libraries/tooling).
- **Architecture:** See `docs/architecture.md` and `docs/adr/` before proposing structural or cross-project changes.

## Workspace Map

<!-- Populate as subprojects are added under apps/ and packages/. -->

| Subproject | Path | Purpose | Local Docs |
| :--- | :--- | :--- | :--- |
| _TBD_ | `apps/...` or `packages/...` | — | `README.md`, `AGENTS.md` |

## Scoped Context

Each subproject under `apps/` or `packages/` must maintain its own `README.md` and local `AGENTS.md` defining its specific tech stack, setup, and exact lint/test/build commands.

- **Always read both:** Before editing a subproject, read this root `AGENTS.md` **and** the target subproject's `AGENTS.md`.
- **Keep root stack-agnostic:** Do not place language-specific lockfiles, package manager configs, or build artifacts in the repository root unless an ADR explicitly approves a workspace-level tool.

## Working Agreements

1. **Check ADRs first:** Never reverse a decision documented in `docs/adr/` without explicitly flagging it and drafting a superseding ADR.
2. **Small, verifiable steps:** Prefer minimal diffs. Run the affected subproject's tests and linters before concluding a task, and cite exact command results when reporting checks as passing. When modifying a shared package under `packages/`, identify and run tests/builds for all dependent subprojects under `apps/`.
3. **No silent fallbacks:** Fail loudly on invalid state or missing configuration instead of swallowing errors.
4. **Dependencies:** Do not add new third-party dependencies without justifying why the standard library or existing packages are insufficient.
5. **Documentation hygiene:**
   - Always update relevant documentation (`README.md`, `AGENTS.md`, `docs/architecture.md`, or `docs/adr/`) whenever code changes affect architecture, behavior, commands, or structure.
   - Whenever you notice any documentation that is outdated, inaccurate, or contradicts the current codebase—even outside the immediate task—update it (or flag it explicitly if it involves an architectural decision).

## Versioning & Commits

- All commits and PR titles must strictly follow **Conventional Commits** (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `ci:`, or `feat!:` / `BREAKING CHANGE:`). Scope with the subproject name when helpful (e.g., `feat(api): ...`).
- Keep commit messages in English, imperative mood, concise subject line (< 72 chars).
- **Never** manually edit `version` fields in manifests (`package.json`, `Cargo.toml`, `pyproject.toml`, etc.) or manually edit `CHANGELOG.md`; all version bumps, changelog updates, and Git tags are managed automatically by `release-please`.
- Never commit secrets, `.env` files, or local scratch artifacts.

## Boundaries (Do Not)

- Do not modify files outside the scope of the request (except for fixing outdated documentation under Documentation Hygiene).
- Do not disable lint rules or skip tests to make CI pass.
- Do not invent APIs, environment variables, or file paths—verify in the codebase first.
