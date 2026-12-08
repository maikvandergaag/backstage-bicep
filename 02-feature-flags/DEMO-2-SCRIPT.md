# Demo 2 · Feature flags in action

Folder: `02-feature-flags` · Slide: "Feature flags in action" · Time: 7:00

## Prerequisites

- `bn` (works on the nightly and on stable v0.49.2).
- Flags in `bicepconfig.json`: `deployCommands`, `userDefinedConstraints`, `testFramework`, `assertions`.
- `az login` done, `az account show` = **sandbox**.
- Environment variables set in the demo terminal (the `.bicepparam` files read them with `readEnvVar`):

```bash
export AZURE_SUBSCRIPTION_ID="<sandbox-subscription-id>"
export AZURE_RESOURCE_GROUP="rg-backstage-bicep-demo"
```

- Resource group exists and is empty.
- Safety net: deploy `stack.bicepparam` once the day before, so you can skip the live deploy if needed.

## Actions

### 2.1 Deploy commands

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | What-if | `cd 02-feature-flags && bn what-if deployment.bicepparam` | Diff with one storage account to create |
| 2 | Show the `with` block in `stack.bicepparam` | – | `mode: 'stack'`, `scope`, `actionOnUnmanage`, `denySettings` |
| 3 | Deploy the stack | `bn deploy stack.bicepparam` | A Deployment Stack with one storage account (30–60 s: talk over it) |

**Say:** "Everything about this deployment lives in one file: scope, mode, stack settings. No `az deployment` command with ten flags in my pipeline."

### 2.2 `@validate()`

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | Show the decorator on `name` in `main.bicep` | – | `@validate(x => startsWith(x, 'app-'), 'Name must start with app-')` |
| 2 | Run with an invalid name (`web-backstage`) | `bn what-if invalid.bicepparam` | Failure with `Name must start with app-` |

> Check during rehearsal **where** the error appears. The rule is stored in the ARM template and checked by Azure Resource Manager at deployment, not at compile time. Say what you see.

### 2.3 Unit tests (teaser only)

Show `naming.bicep` and `tests/main.test.bicep` briefly.

**Say:** "And there's a testing story too. Hold that thought, Demo 5 is all about it."

### 2.4 Teardown

| # | Do | Type | Expect |
|---|----|------|--------|
| 1 | Remove the stack | `bn teardown stack.bicepparam` | Stack and storage account removed |

## Fallback

If the deploy is slow or fails: show `what-if` live, use the stack you deployed the day before, and run `teardown` on that one. Recording for the rest.

## Reset

Resource group empty again (`az resource list -g "$AZURE_RESOURCE_GROUP" -o table`).
