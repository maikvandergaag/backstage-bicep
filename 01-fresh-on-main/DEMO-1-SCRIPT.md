# Opening + Demo 1 · Fresh on main

Folder: `01-fresh-on-main` · Slides: "Who has seen Bicep before it ships?" and "Fresh on main" · Time: 0:30 + 4:00

## Prerequisites

- Nightly CLI (`bn`) from main **after 18 Nov 2026**: `file:` landed then (PR #20580). An older build fails with BCP189.
- Nightly VSIX in VS Code (for the visualizer and `file:` in the editor).
- `bicepconfig.json` in the folder has one flag: `artifactAliasesAndRedirects: true`.
- `01-fresh-on-main/broken-config/bicepconfig.json` contains `"experimentalFeaturesWarning": "yes"` (broken on purpose).

## Actions

### Opening (Gijs, after the show of hands)

| Do | Type | Expect |
|----|------|--------|
| Show the version | `bn --version` | A nightly version string, not `0.49.2` |

**Say:** "This is the Bicep I'm running right now. You can't download it from the docs. It was built from main yesterday. By the end of this session, you'll have it too."

### 1.1 `file:` references

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | Open `main.bicep` in VS Code | – | Two modules: `'file:./modules/network.bicep'` and `'./modules/network.bicep'` |
| 2 | Show `bicepconfig.json` | – | One flag: `artifactAliasesAndRedirects` |
| 3 | Build | `cd 01-fresh-on-main && bn build main.bicep` | Builds with an experimental-feature warning, writes `main.json` |
| 4 | *(optional)* Set the flag to `false`, build again | `bn build main.bicep` | Error on the `file:` reference |

**Say:** "`oci:` and `file:` are the first step of REP 0022. Aliases came right after: PR #20585 merged on 1 December."

### 1.2 Config errors as diagnostics

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | Build with the broken config | `cd broken-config && bn build main.bicep` | A BCP273 or BCP453 diagnostic naming `experimentalFeaturesWarning`; the build carries on with the built-in config |
| 2 | Fix live: `"yes"` → `true` | `bn build main.bicep` | Clean build |

**Say:** "On v0.49.2 this was an unhandled exception."

### 1.3 Visual designer (optional, 30 s)

Open the visualizer on `main.bicep`. Show the Select (V) and Hand (H) tools and a marquee multi-selection.

### Payoff

**Say:** "A month ago, `--config`, version-constraint rules, `.bicepparam` snapshots and collapsible modules were nightly-only. All four shipped in v0.49.2. If you'd been backstage, you'd have known."

## Fallback

Screenshot of `bn --version`, recording of 1.1–1.3. Do not debug on stage.

## Reset

Put `"yes"` back in `broken-config/bicepconfig.json`, set the flag back to `true`, delete the `main.json` files.
