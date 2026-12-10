# First-Time Setup (`BOOTSTRAP.md`)

Follow these steps once to initialize this monorepo from the template, then delete this file.

> **Quick Start Prompt (copy & paste to your AI agent):**
> "Read `BOOTSTRAP.md` and initialize this monorepo. Workspace name: `[name]`, goal: `[1-sentence goal]`. Initial subprojects: `[e.g., apps/api (Python/FastAPI), apps/web (TypeScript/Next.js)]`."

## 1. Gather Workspace Details

Ask the user for:
- **Workspace name** and a **1-sentence goal** describing what the repository builds.
- **Initial subproject(s)** to create: for each, confirm its **name**, **path** (`apps/<name>` or `packages/<name>`), and **tech stack**.

## 2. Scaffold Initial Subproject(s)

For each requested subproject:
- Create its directory under `apps/` or `packages/`.
- Initialize the chosen stack cleanly inside that subproject directory (keep the repository root free of stack-specific lockfiles or build configs).
- Create a local `README.md` (purpose, prerequisites, how to run) and a local `AGENTS.md` (stack, key conventions, and exact install/dev/lint/test/build commands).

## 3. Update Root Files & CI

- **Root `README.md`:** Fill in the workspace name, 1-sentence goal, and populate the **Subprojects** table.
- **Root `AGENTS.md`:** Fill in the **Workspace Overview** and populate the **Workspace Map** table.
- **`.gitignore`:** Add stack-specific ignore rules needed by the initial subproject(s).
- **`.github/workflows/ci.yml`:** Replace the placeholder job with path-filtered CI jobs per subproject (using `on.push.paths` / `on.pull_request.paths` or `dorny/paths-filter`).
- **Release Automation (`release-please`):**
  - **Standard product, app, or library:** Update `release-please-config.json` and `.release-please-manifest.json` to match the scaffolded stack(s) and `apps/*` / `packages/*` subprojects (choosing either independent per-package versioning or root-synchronized versioning via `extra-files`), and wire up the `deploy` job in `.github/workflows/release.yml` if applicable.
  - **Throwaway spike or experiment:** If the user explicitly states the repository will never have releases, remove `release-please-config.json`, `.release-please-manifest.json`, and `.github/workflows/release.yml`.
- **Governance & Metadata:** Configure owners in `.github/CODEOWNERS` and review author/year in `LICENSE` if needed.

## 4. Document Initial Architecture

- Create `docs/adr/0001-initial-architecture.md` (using `docs/adr/0000-template.md`) documenting the monorepo layout and initial stack choices.
- Register ADR-0001 in `docs/adr/README.md`.
- Update `docs/architecture.md` with initial system boundaries and subproject relationships.

## 5. Clean Up

- Delete `BOOTSTRAP.md`.
- Remove the first-time setup notice at the top of root `AGENTS.md`.
