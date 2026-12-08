# Demo 3 · Bicep without Azure (localDeploy)

Folder: `03-local-deploy` · Slide: "Bicep without Azure" · Time: 4:00

## Prerequisites

- `bn` (nightly) and **`~/.azure/bin` first in your `PATH`**. The `Command` resource runs `bicep --version` itself and does not see your aliases.
- Flags in `bicepconfig.json`: `localDeploy`, `ociEnabled`. Extensions from GHCR: `http` 0.1.4 and `utilities` 0.0.1.
- Extensions restored once: `bn restore 03-local-deploy/main.bicep`.
- macOS can block the unsigned extension binary. If it does during setup: `codesign -s - '<path from the error>'`.
- Hotspot ready: the GitHub API allows 60 anonymous calls per hour per IP, and conference Wi-Fi is shared.

## Actions

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | Show `main.bicep` | – | `targetScope = 'local'`, `extension http`, `extension utilities`, an `HttpRequest` and a `Command` resource |
| 2 | *(optional)* Log out of Azure to make the point | `az logout` | – |
| 3 | Run | `cd 03-local-deploy && bn local-deploy main.bicepparam` | Three outputs: `latestStableRelease` (e.g. `v0.49.2`), `publishedAt`, `runningLocally` (the nightly version) |

**Say:** "Bicep just called the GitHub API and ran a command on my laptop. No Azure, no ARM. Over gRPC to an extension."

**Mention:** extensions for GitHub, HTTP, local scripts, Key Vault data plane, Kubernetes, DSC v3 and Databricks. You can build your own in .NET and publish it with `bicep publish-extension`. Natural moment to mention Gijs' book, *The Microsoft DSC Handbook*.

## Watch out

- `runningLocally` empty: `bicep` is not on the `PATH` of the extension process. Swap the command for `hostname` or `gh --version`.
- Rate limit hit: use the hotspot.
- Check during setup that `utilities:0.0.1` still exists on GHCR.

## Fallback

Recording.

## Reset

`az login` again if you logged out (Demo 2 teardown and later demos may need it).
