# Installation

To install the plugin, download the `.plugin` file and upload it through the Claude Desktop app.

**[⬇ Download career-engine.plugin](https://raw.githubusercontent.com/spinningrachel/career-engine/main/career-engine.plugin)**

1. Click the link above to download `career-engine.plugin`.
2. Open the Claude Desktop app and go to **Customize → Connectors → Personal plugins**.
3. Click **+** → **Create plugin** → **Upload plugin**.
4. Select the downloaded `career-engine.plugin` file.
5. The plugin installs immediately and becomes available in Cowork and Claude Code. (The plugin does not run in Chat — Chat is only used to create and update your `career-data` skill. See [[Installing career-data|Installing-career-data]].)

After installation, run `/career-engine:setup` to create your `career-data` skill and configure the plugin for your environment. Setup runs once. See [[Setup]].

## Marketplace install (Claude Code)

The plugin is also installable as a Claude Code marketplace, which keeps it updated automatically:

```
/plugin marketplace add spinningrachel/career-engine
/plugin install career-engine@cheyfitz
```

Direct `.plugin` download still works for manual installs.

## Update the plugin

To update, download the latest `.plugin` file from the link above, then go to **Customize → Connectors → Personal plugins**, find career-engine, and upload the new file. `career-data` is never affected by a plugin update.

If you installed via the marketplace, Claude Code refreshes the plugin for you — no manual download needed.

## Uninstall the plugin

To uninstall, go to **Customize → Connectors → Personal plugins**, find career-engine, and remove it.

## Manage your career-data skill

To install, update, or remove `career-data`, go to **Customize → Skills**. This is where you upload the `.skill` file after setup or after applying an update prompt. See [[Updating career-data|Updating-career-data]].
