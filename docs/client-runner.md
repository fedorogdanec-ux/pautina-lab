# Forge 1.20.1 Client Runner

## Selected runner

The first on-demand client runner is a standard GitHub-hosted Ubuntu runner. Since this repository is public, GitHub currently documents standard hosted runners for public repositories as free and unlimited. The `ubuntu-latest` standard runner provides 4 vCPUs and 16 GB RAM. Hosted jobs are temporary and have a maximum execution time of 6 hours; this project's smoke workflow sets a shorter 45-minute timeout.

The workflow uses:

- Java 17 and Gradle 8.8 to build the current Music For All source archive.
- The four required runtime mods, downloaded from pinned Modrinth version IDs: Cloth Config 11.0.99, Otyacraft Engine 3.7.0-alpha.2, Architectury API 9.2.14, and Iam Music Player 3.22.0-alpha.5.
- HeadlessMC to install and launch Minecraft Forge 1.20.1 in CI.
- A CI-only `pack.mcmeta` injection into the staged Music For All JAR. Forge 1.20.1 treats mod JARs as resource packs; without this file it raises a harmless `fml.modloading.brokenresources` warning screen, which MC-Runtime-Test currently treats as fatal. The injection changes only the copied test JAR, not the source archive or original build output.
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

The first run built Music For All but Forge rejected startup because the four required libraries were missing. The next run downloaded the pinned library versions; the crash report confirmed that Music For All and all four dependencies reached Forge's `DONE` state.

The second run then stopped on Forge's warning screen for the mod JAR's missing `pack.mcmeta` (`Missing metadata in pack mod:musicforall`). Forge 1.20.1 raises a `fml.modloading.brokenresources` warning for this condition, and MC-Runtime-Test currently treats any Forge `ErrorScreen` subclass—including this warning screen—as fatal. The workflow now adds a minimal valid 1.20.1 resource-pack metadata file to the CI copy of Music For All only. It does not alter the source archive or original compiled JAR.

The third run succeeded. The log shows that the client entered its single-player world and reached `Running game tests...`; the runtime test then reported `TestFunctions: []`, so no actual GameTest methods are registered in Music For All yet. This confirms startup and world entry, not GUI automation or multiplayer behaviour.

The GitHub runner has no host audio device. OpenAL fails to open an output device and Minecraft disables sounds/music. Actual audio-path testing will need a virtual audio backend or capture sink; a successful client boot alone does not prove audible playback.

## What this proves

The successful smoke run verifies that the current source archive builds, the resulting mod JAR and required runtime mods are staged, and a real Forge 1.20.1 client can load them and enter a temporary single-player world under MC-Runtime-Test.

## What this does not prove yet

- It does not connect to the separate Play Hosting test server.
- It does not yet operate the Music For All GUI or verify streamed audio.
- It does not keep a client or server alive 24/7.
- It does not verify multiplayer synchronization.

The current MC-Runtime-Test integration exercises a temporary single-player world. The next integration layer will be a small Forge 1.20.1-compatible test-control mod for joining the external server, observing state, exercising the mod's GUI, and writing machine-readable results. The published HMC-Specifics compatibility table does not currently list Forge 1.20.1, so we should not assume its GUI-control commands work on this exact version without a separate compatibility test.

## Public-repository safety

The workflow contains no server address, username, password, token, or other credentials. Do not add such values to workflow inputs, source files, command-line arguments, or logs. When the external server is integrated, use GitHub Actions secrets for values that must remain private; the repository and workflow logs themselves are public.
