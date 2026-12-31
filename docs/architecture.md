# Architecture

## Purpose

Pautina Lab is the automation workspace for repeatable testing of the Music For All mod for Minecraft Forge 1.20.1.

## Layers

### 1. Repository and CI

GitHub stores documentation and workflow definitions. GitHub Actions performs builds and repeatable validation. The repository is public, so everything committed here must be safe for anyone to read.

### 2. On-demand Forge client

The manual workflow `.github/workflows/forge-client-smoke.yml` builds the current Music For All source archive and launches a Forge 1.20.1 client with HeadlessMC and MC-Runtime-Test.

The current scenario is a client boot/load check in a temporary single-player world. The workflow builds the mod and stages its four required runtime libraries. The successful run confirmed that Forge loaded Music For All and all dependencies, MC-Runtime-Test joined the single-player world, and execution reached the GameTest stage (`TestFunctions: []`, so no registered mod tests ran). A CI-only `pack.mcmeta` is added to the temporary copy of the built JAR to avoid Forge's harmless missing-resource warning; the source archive and original build output are not changed. The runner is temporary and exists only while the Actions job is active. The runner has no audio device, so Minecraft currently disables sounds/music; this is not an audio-playback test.

### 3. Test server

A separate Minecraft test server is the intended multiplayer target. It must remain isolated from any production world or server. Server lifecycle control, endpoint configuration, and log retrieval are not configured yet.

### 4. Test control and results

The next client-side component must be compatible with Forge 1.20.1 and provide controlled actions, state inspection, and machine-readable test results. Test output should be collected as concise reports and artifacts. Logs must be sanitized before publication or upload.

## Current implementation status

| Component | Status |
| --- | --- |
| GitHub repository | Created; public |
| Project documentation | Initial architecture and security notes |
| Repository validation | Workflow added; first run succeeded |
| Mod build in Pautina Lab | Successful in the client smoke workflow |
| Forge 1.20.1 client smoke test | Successful: mod and dependencies loaded; client entered a single-player world and reached GameTest stage; no tests registered yet |
| Test server integration | Not configured |
| GUI automation | Not implemented |
| Audio playback verification | Not implemented; runner has no audio device |
| Automated multiplayer tests | Not implemented |

## Design rules

- Keep the test environment separate from production.
- Prefer small, independent components with explicit interfaces.
- Use least-privilege access for every integration.
- Never put credentials or private server details in source files.
- Do not claim a test passed unless it was actually executed and its result was captured.
