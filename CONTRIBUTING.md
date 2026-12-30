# Contributing to Mobile DevKit

Thank you for helping improve Mobile DevKit. The project is currently specification-first; implementation contributions should follow the approved architecture and the status of each specification.

## Before contributing
- Read the root README and `docs/README.md`.
- Read the PRD, technical architecture, security model and relevant module specification.
- For substantial changes, open an issue or discussion describing the problem and proposed approach.
- Do not include real signing keys, credentials, private project files or personal diagnostic logs.

## Branch naming
Use lowercase, descriptive names:
- `feat/<area>-<short-description>`
- `fix/<area>-<short-description>`
- `docs/<short-description>`
- `refactor/<area>-<short-description>`
- `test/<area>-<short-description>`
- `chore/<short-description>`

## Pull requests
- Keep changes focused and explain the user or engineering problem.
- Link related issues and identify affected docs/modules.
- Include tests and manual verification steps.
- Call out migrations, project-file mutations, permission changes and security implications.
- Update documentation and compatibility notes when behaviour changes.
- Do not mark a specification implemented merely because scaffolding exists.

## Engineering standards
- TypeScript strictness and Rust safety/lint standards are expected once code is introduced.
- Use typed command and event contracts; avoid arbitrary shell interfaces.
- External processes must go through the process supervisor.
- Prefer small modules, explicit errors and deterministic tests.
- Never log secrets or silently mutate user projects.
- Follow existing formatting and lint configuration; do not reformat unrelated files.

## Review checklist
- Requirements and acceptance criteria are addressed.
- Failure and cancellation paths are covered.
- Security and privacy boundaries are preserved.
- Tests cover normal, invalid and failure cases.
- User-visible behaviour and docs are updated.
- No generated binaries, credentials or unrelated files are committed.

## Reporting problems
Use GitHub Issues for bugs and feature proposals. For suspected vulnerabilities, follow the private reporting instructions in the root `SECURITY.md`; do not disclose exploitable details publicly.
