# Installation

To install the plugin, download the `.plugin` file and upload it through the Claude Desktop app.

**[⬇ Download career-engine.plugin](https://raw.githubusercontent.com/spinningrachel/career-engine-claude/main/career-engine.plugin)**

1. Click the link above to download `career-engine.plugin`.
2. Open the Claude Desktop app and go to **Customize → Connectors → Personal plugins**.
3. Click **+** → **Create plugin** → **Upload plugin**.
4. Select the downloaded `career-engine.plugin` file.
5. The plugin installs immediately and becomes available in Cowork and Claude Code. (The plugin does not run in Chat — Chat is only used to create and update your `career-data` skill. See [[Installing career-data|Installing-career-data]].)

After installation, run `/career-engine:setup` to create your `career-data` skill and configure the plugin for your environment. Setup runs once. See [[Setup]].

## Marketplace install (Claude Code)

The plugin is also installable as a Claude Code marketplace, which keeps it updated automatically:

```
/plugin marketplace add spinningrachel/career-engine-claude
/plugin install career-engine@cheyfitz
```

Direct `.plugin` download still works for manual installs.

## Update the plugin

To update, download the latest `.plugin` file from the link above, then go to **Customize → Connectors → Personal plugins**, find career-engine, and upload the new file. `career-data` is never affected by a plugin update.

If you installed via the marketplace, update from a terminal:

```
claude plugin marketplace update cheyfitz
claude plugin update career-engine@cheyfitz
```

**If a stale version keeps loading** (the update reports success but the plugin still fails or behaves like the old build): Claude Code caches a marketplace plugin by its version number and never re-fetches an unchanged one. Every shipped build raises the version, so this only happens if you updated before a bump landed. Clear the cache and update again:

```
rm -rf ~/.claude/plugins/cache/cheyfitz
claude plugin marketplace update cheyfitz
claude plugin update career-engine@cheyfitz
```

## Uninstall the plugin

To uninstall, go to **Customize → Connectors → Personal plugins**, find career-engine, and remove it.

## Manage your career-data skill

To install, update, or remove `career-data`, go to **Customize → Skills**. This is where you upload the `.skill` file after setup or after applying an update prompt. See [[Updating career-data|Updating-career-data]].
