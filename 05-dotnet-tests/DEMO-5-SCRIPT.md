# Demo 5 · Unit testing with Bicep

Folder: `02-feature-flags` (reuses Demo 2's files) · Slide: "Unit testing with Bicep" · Time: 3:00

## Prerequisites

- `bn` (nightly or stable v0.49.2).
- Flags in `02-feature-flags/bicepconfig.json`: `testFramework` **and** `assertions`.
- `tests/main.test.bicep` still contains the `failingNaming` test (fails on purpose).
- Ran once tonight on this exact build: the test framework is experimental since 2023 and its syntax can change.

> The slide shows a simplified `storage.bicep` example. The live demo uses the repo's `naming.bicep`: same idea, files that are already tested.

## Actions

### 01 · Assert in the module

Open `naming.bicep`:

```bicep
assert nameStartsWithApp = startsWith(name, 'app-')
assert nameIsLowercase = name == toLower(name)
assert prodRunsInWestEurope = env != 'prod' || location == 'westeurope'
```

**Say:** "The rule lives in the file it checks. Plain Bicep functions, true or false."

### 02 · Mock the inputs

Open `tests/main.test.bicep`: three `test` blocks (`prodNaming`, `devNaming`, `failingNaming` with `app: 'Backstage'`).

**Say:** "Each test feeds fake parameters to the module. Nothing is deployed."

### 03 · Run it

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | Run the tests | `cd 02-feature-flags && bn test tests/main.test.bicep` | `prodNaming` and `devNaming` pass, `failingNaming` fails on `nameIsLowercase` |
| 2 | Fix: in `failingNaming` change `'Backstage'` to `'backstage'` | `bn test tests/main.test.bicep` | All three pass |

**Say:** "Seconds, no subscription, in every PR pipeline."

### Points to make

- Max 32 asserts per file (linter rule `max-asserts`).
- `@validate()` checks the input of whoever **uses** your template, at deployment. `assert` + `test` let you, the **author**, test your template offline.
- Beyond `bicep test`: `Azure.Bicep.Testing.Framework` on NuGet (PR #20574) for MSTest, xUnit and NUnit, and Anthony Martin's community `bicep-testing`.

## Fallback

Recording.

## Reset

`'backstage'` back to `'Backstage'` in `failingNaming`, so the next run fails again.
