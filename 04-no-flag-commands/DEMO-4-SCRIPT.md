# Demo 4 · Commands without a flag

Folder: `04-no-flag-commands` · Slide: "Experimental commands without a flag" · Time: 4:00

## Prerequisites

- `bn`, the **standalone** CLI: `snapshot` does not work through `az bicep`.
- On main the docs command is `bicep doc` (no longer experimental since PR #20631). `bicep docs` still works with a "renamed" warning; stable v0.49.2 only knows `bicep docs`.
- Snapshot baseline made in setup: `bn snapshot main.bicepparam --mode overwrite` → `main.snapshot.json`.
- No `README.md` files left in `modules/` from a rehearsal.
- `skuName` in `main.bicepparam` is `'Standard_LRS'`.

## Actions

### 4.1 Docs from one module (1:00)

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | Generate to the screen | `cd 04-no-flag-commands && bn doc generate ./modules/storage/main.bicep --stdout` | Markdown: name, description, Usage Examples, parameters (descriptions, defaults, allowed values), outputs |
| 2 | Scroll to "Usage Examples", open `modules/storage/examples/main.bicep` beside it | – | The example in the README is a real, compiling Bicep file |

**Say:** "Every line of this README comes from the module. The example is a real Bicep file, so it compiles. An example you type into a README by hand does not."

### 4.2 The whole library (1:00)

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | Generate for all modules | `bn doc generate --pattern './modules/*/main.bicep'` | `README.md` in `modules/storage` and `modules/key-vault` (the key vault one has "Exported Types") |

**Say:** "Regenerate these in the pipeline, and `git diff --exit-code` fails the PR when somebody changed a module and forgot the README."

### 4.3 Snapshot diff (1:30)

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | In `main.bicepparam` change `skuName` to `'Standard_ZRS'` | – | – |
| 2 | Validate against the baseline | `bn snapshot main.bicepparam --mode validate` | A what-if style diff with the SKU change, no call to Azure |
| 3 | Change it back | – | – |

**Say:** "What-if needs Azure. This doesn't: perfect for a PR pipeline without credentials."

> Microsoft lists `bicep snapshot` as GA in its 2026 recap. Joke if you like: "this one graduated while we were writing the deck."

### 4.4 Mention only

- `bicep publish-extension`: push your own extension to a registry.
- Bicep MCP server: resource schemas, best practices, diagnostics, formatting and snapshots for AI agents. Ships with the VS Code extension. Helps the AI write Bicep; it does not deploy.

## Fallback

Pre-generated README and snapshot output (screenshots).

## Reset

Delete the generated `README.md` files in `modules/` (they are in `.gitignore`). `skuName` back to `'Standard_LRS'`.
