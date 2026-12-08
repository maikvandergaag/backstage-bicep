# 00 · Setup (macOS) — do this before the talk

Shared prerequisites for Demo 1–5. Repo: `github.com/maikvandergaag/backstage-bicep`. Do the full setup the evening before, and run the checklist again one hour before the session.

## 1. Tools

```bash
brew install gh azure-cli          # skip what you already have
gh auth login && gh auth status    # nightly scripts download CI artifacts through gh
az login
az account set --subscription "<sandbox-subscription>"
```

## 2. Get the repo

```bash
git clone https://github.com/maikvandergaag/backstage-bicep ~/demo/backstage-bicep
cd ~/demo/backstage-bicep
```

## 3. Install the builds

| Build       | Where it goes        | Used in                                   |
|-------------|----------------------|-------------------------------------------|
| Nightly CLI | `~/.azure/bin/bicep` | Demo 1–5                                  |
| Nightly VSIX| VS Code              | Demo 1 (visualizer, `file:` in the editor)|

```bash
# Nightly CLI -> ~/.azure/bin/bicep (default location)
bash <(curl -Ls https://aka.ms/bicep/nightly-cli.sh)

# Nightly VS Code extension, then reload the window
bash <(curl -Ls https://aka.ms/bicep/nightly-vsix.sh)
```

Without options the scripts take the latest green build of main.

## 4. Demo terminal

Add to `~/.zshrc`, then `source ~/.zshrc`:

```bash
export PATH="$HOME/.azure/bin:$PATH"     # plain 'bicep' = nightly too (Demo 3 needs this)
alias bn="$HOME/.azure/bin/bicep"        # nightly
export AZURE_SUBSCRIPTION_ID="<sandbox-subscription-id>"
export AZURE_RESOURCE_GROUP="rg-backstage-bicep-demo"
```

> The `PATH` line matters: in Demo 3 the extension runs `bicep --version` itself, and it does not know your aliases.

## 5. VS Code

- Settings: `"extensions.autoUpdate": false`, so the nightly VSIX is not replaced during the talk.
- Zoom level 2–3, dark theme, open the repo folder.

## 6. Pre-run per demo (once, on venue Wi-Fi or hotspot)

```bash
az group create -n "$AZURE_RESOURCE_GROUP" -l westeurope                # Demo 2
bn restore 03-local-deploy/main.bicep                                    # Demo 3: extensions in cache
(cd 04-no-flag-commands && bn snapshot main.bicepparam --mode overwrite) # Demo 4: baseline
```

## 7. Checklist (1 hour before)

- [ ] `bn --version` shows a nightly (not `0.49.2`). Write the version down for the opening.
- [ ] `type bn` points at `~/.azure/bin/bicep`. `which bicep` → `~/.azure/bin/bicep`.
- [ ] `gh auth status` OK, `az account show` = **sandbox**.
- [ ] Resource group exists and is empty.
- [ ] Demo 3 ran once without errors (macOS may block the extension binary: `codesign -s - '<path from the error>'`).
- [ ] Demo 4: `main.snapshot.json` exists, no `README.md` left in `04-no-flag-commands/modules`.
- [ ] Recordings of every demo on the laptop **and** on a USB stick.
- [ ] Terminal font 20pt+, notifications off (Focus mode).

## Do not

- Run `az bicep upgrade` or `az bicep install` before the talk: that overwrites the nightly in `~/.azure/bin`.

## After the talk

```bash
bn teardown 02-feature-flags/stack.bicepparam     # if Demo 2 was cut short
az group delete -n "$AZURE_RESOURCE_GROUP" --yes
az bicep install                                  # back to stable
```

Reinstall the Bicep extension from the Marketplace and turn extension auto-update back on.
