# Pautina Lab

Experimental automation and testing environment for the Music For All Minecraft mod (Forge 1.20.1).

## Goal

Build a repeatable workflow to compile the mod, run automated checks, collect sanitized logs and artifacts, and coordinate a separate test server with a dedicated test client.

## Current status

This repository is an initial project scaffold. The planned infrastructure is not deployed yet.

This repository is public. Never commit passwords, tokens, private server addresses, personal data, or other secrets.

## Planned components

1. GitHub repository — source code, documentation, and workflow definitions.
2. GitHub Actions — builds and repeatable CI checks.
3. Separate test server — isolated from production.
4. Dedicated Forge 1.20.1 test client — for in-game checks, if a reliable runner can be provisioned.
5. Sanitized reports — logs and build artifacts with secrets redacted.

## Security principles

- Keep credentials in an appropriate secrets manager, never in source files.
- Grant each component only the permissions it needs.
- Redact credentials and tokens from logs.
- Keep testing isolated from production.
- Treat obfuscation as a secondary measure; it does not replace access control or secret management.

## Milestones

- [ ] Establish repository structure and documentation.
- [ ] Add a minimal build and validation workflow.
- [ ] Confirm runner limits and supported runtime.
- [ ] Connect the separate test server using least-privilege access.
- [ ] Evaluate persistent or on-demand Forge client options.
- [ ] Add automated tests and sanitized reporting.

## Limitations

GitHub Actions runners are temporary. Do not assume they provide a persistent, fully interactive Minecraft client. Full in-game testing requires a compatible client environment and reliable server access.
