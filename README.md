# Pautina Lab

Experimental automation and testing environment for the Music For All Minecraft mod (Forge 1.20.1).

## Goal

Build a repeatable workflow to compile the mod, run automated checks, collect sanitized logs and artifacts, and coordinate a separate test server with a dedicated test client.

## Current status

The repository scaffold and validation workflow are in place. The Forge 1.20.1 client smoke test now succeeds: Music For All and its four required dependencies load, and MC-Runtime-Test reaches the single-player world and GameTest stage. No GameTest functions are registered yet. The workflow adds pack metadata only to the temporary CI copy of the JAR to avoid a known harmless Forge warning.

This repository is public. Never commit passwords, tokens, private server addresses, personal data, or other secrets.

## Components

1. **GitHub repository** — source references, documentation, and workflow definitions.
2. **GitHub Actions** — builds, validation, and temporary on-demand test runners.
3. **Forge client runner** — HeadlessMC and MC-Runtime-Test are configured for an initial Forge 1.20.1 boot/single-player smoke test.
4. **Separate test server** — isolated from production; connection and lifecycle control are not configured yet.
5. **Reports** — build logs and test diagnostics, with secrets redacted before publication.

## Security principles

- Keep credentials in an appropriate secrets manager, never in source files.
- Grant each component only the permissions it needs.
- Redact credentials and tokens from logs.
- Keep testing isolated from production.
- Treat obfuscation as a secondary measure; it does not replace access control or secret management.

## Milestones

- [x] Establish repository structure and initial documentation.
- [x] Add a minimal repository validation workflow.
- [x] Select an on-demand Forge 1.20.1 runner and add a manual smoke-test workflow.
- [x] Complete a Forge 1.20.1 client startup smoke test in GitHub Actions.
- [ ] Connect the test client to the separate test server.
- [ ] Add targeted GUI, synchronization, and audio checks with sanitized reporting.

## Limitations

GitHub Actions runners are temporary. The current Forge client workflow boots the mod in a temporary single-player test scenario; it does not yet join the external test server, operate the Music For All GUI, or verify streamed audio. The GitHub runner has no audio device, so Minecraft disables sound output in this environment. The next integration step needs a Forge 1.20.1-compatible test-control component and a secure way to provide the server endpoint.
