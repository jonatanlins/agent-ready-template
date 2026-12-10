# Architecture

> Keep this document concise so it fits comfortably in an AI context window. Update it when system boundaries, subproject responsibilities, or cross-project communication patterns change.

## Workspace Overview

<!-- 1–2 paragraphs describing the system's high-level purpose, design philosophy, and why subprojects are separated. -->

## System Boundaries

- **`apps/`:** Deployable units that own runtime configuration, entrypoints, and delivery.
- **`packages/`:** Reusable modules and shared contracts with explicit public interfaces and no hidden runtime side effects.

## Subproject Communication

<!-- Describe how apps and packages interact (e.g., direct package imports, HTTP/RPC APIs, message queues, shared schemas) without tying to a specific framework. -->

- **App ↔ Package:** _[How shared code/contracts are consumed]_
- **App ↔ App:** _[Sync/async boundaries, APIs, or event contracts]_

## Shared Conventions

- **Configuration:** Environment variables documented in `.env.example` (per subproject or workspace-wide); fail fast on missing/invalid config.
- **Error Handling & Observability:** _[Consistent logging, error shapes, or tracing conventions across subprojects]_
- **Versioning & Compatibility:** _[How breaking changes across subprojects are coordinated]_

## Key Constraints & Invariants

- [Constraint 1 — e.g., independent deployability, strict boundary between domain and transport, etc.]
- [Constraint 2]
