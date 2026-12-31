# Architecture

## Purpose

Pautina Lab is the automation workspace for repeatable testing of the Music For All mod for Minecraft Forge 1.20.1.

## Planned layers

### 1. Repository and CI

GitHub stores source, documentation, and workflow definitions. GitHub Actions performs lightweight validation and, later, builds and automated checks.

### 2. Test server

A separate Minecraft test server is the target environment. It must remain isolated from any production world or server. Server lifecycle control and log retrieval are not configured yet.

### 3. Test client

A dedicated Forge 1.20.1 client is intended to join the test server and exercise the mod's in-game interface. A compatible persistent or on-demand runner has not yet been selected.

### 4. Results

Test output should be collected as build artifacts and concise reports. Logs must be sanitized before publication or upload.

## Current implementation status

| Component | Status |
| --- | --- |
| GitHub repository | Created |
| Project documentation | Initial scaffold |
| GitHub Actions validation | Initial workflow |
| Test server integration | Not configured |
| Forge test client | Not provisioned |
| Automated in-game tests | Not implemented |

## Design rules

- Keep the test environment separate from production.
- Prefer small, independent components with explicit interfaces.
- Use least-privilege access for every integration.
- Never put credentials or private server details in source files.
- Do not claim a test passed unless it was actually executed and its result was captured.
