# Forge 1.20.1 Client Runner

## Selected runner

The first on-demand client runner is a standard GitHub-hosted Ubuntu runner. Since this repository is public, GitHub currently documents standard hosted runners for public repositories as free and unlimited. The `ubuntu-latest` standard runner provides 4 vCPUs and 16 GB RAM. Hosted jobs are temporary and have a maximum execution time of 6 hours; this project's smoke workflow sets a shorter 45-minute timeout.

The workflow uses:

- Java 17 and Gradle 8.8 to build the current Music For All source archive.
- The four required runtime mods, downloaded from pinned Modrinth version IDs: Cloth Config 11.0.99, Otyacraft Engine 3.7.0-alpha.2, Architectury API 9.2.14, and Iam Music Player 3.22.0-alpha.5.
- HeadlessMC to install and launch Minecraft Forge 1.20.1 in CI.
- MC-Runtime-Test to start the client in a virtual display, load the mod, enter a temporary single-player world, and exit after its smoke check.
- GitHub Actions artifacts for available diagnostics.

The MC-Runtime-Test action is pinned to commit `1b891c928eeadfcff3009fbb169b11e15bfd29b5` (release 5.1.0).

## How to run

1. Open the repository's **Actions** tab.
2. Select **Forge 1.20.1 client smoke test**.
3. Press **Run workflow** on the `main` branch.
4. Open the run to inspect its status and logs. Download `forge-1.20.1-smoke-diagnostics` if an artifact is produced.

The workflow is manual by design. It does not keep a machine running between test sessions.

## First-run finding

The first run successfully built Music For All and staged the JAR, but Forge rejected the client launch because the four mandatory runtime mods were not present in `run/mods`. The workflow now downloads pinned compatible files for those dependencies before launching the client. The follow-up run must pass before the client environment can be considered validated.

The log also showed an expected authentication warning from the offline test identity; the client proceeded to mod loading. The fatal error in that first run was the missing dependency set, not the authentication warning.

## What this proves

A successful follow-up run will verify that the current source archive builds, the resulting mod JAR and required runtime mods are staged, and a real Forge 1.20.1 client can load them and complete the MC-Runtime-Test smoke scenario.

## What this does not prove yet

- It does not connect to the separate Play Hosting test server.
- It does not yet operate the Music For All GUI or verify streamed audio.
- It does not keep a client or server alive 24/7.
- It does not verify multiplayer synchronization.

The current MC-Runtime-Test integration exercises a temporary single-player world. The next integration layer will be a small Forge 1.20.1-compatible test-control mod for joining the external server, observing state, exercising the mod's GUI, and writing machine-readable results. The published HMC-Specifics compatibility table does not currently list Forge 1.20.1, so we should not assume its GUI-control commands work on this exact version without a separate compatibility test.

## Public-repository safety

The workflow contains no server address, username, password, token, or other credentials. Do not add such values to workflow inputs, source files, command-line arguments, or logs. When the external server is integrated, use GitHub Actions secrets for values that must remain private; the repository and workflow logs themselves are public.
