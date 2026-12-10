# [Workspace Name]

> One-sentence description of what this monorepo builds and who it serves.

## Subprojects

| Subproject | Type | Purpose | Docs |
| :--- | :--- | :--- | :--- |
| _TBD_ | `app` / `package` | — | [README](./apps/) |

## Repository Layout

- `apps/` — Deployable applications and services ([apps/README.md](./apps/README.md))
- `packages/` — Shared libraries, contracts, and tooling ([packages/README.md](./packages/README.md))
- `docs/` — Workspace-level architecture and Architecture Decision Records (ADRs)
- `.github/workflows/` — CI and automated release workflows
- `release-please-config.json` & `.release-please-manifest.json` — Stack-agnostic semantic versioning and changelog configuration

## Architecture & Decisions

- System overview: [docs/architecture.md](./docs/architecture.md)
- Decision log: [docs/adr/](./docs/adr/)

## CI/CD & Releases

- **Continuous Integration ([ci.yml](./.github/workflows/ci.yml)):** Runs on pushes and pull requests targeting `main` (configured with path-filtered subproject jobs during bootstrap).
- **Automated Releases ([release.yml](./.github/workflows/release.yml)):** Uses `release-please` on pushes to `main` to open and maintain release PRs, bump versions, update `CHANGELOG.md`, and create Git tags from Conventional Commits. Downstream deployment jobs should depend on `needs.release.outputs.release_created == 'true'` rather than tag push triggers.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/<user>/<repo>.git
   cd <repo>
   ```
2. Follow the setup instructions in the `README.md` of the specific subproject you are working on under `apps/` or `packages/`.

## License

[MIT](./LICENSE)
