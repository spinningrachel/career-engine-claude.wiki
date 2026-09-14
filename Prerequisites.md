# Prerequisites

Before installing, verify the following are in place:

- Claude Code (desktop app or CLI) with MCP server support
- [pandoc](https://pandoc.org/installing.html) installed and on your `PATH` (required for DOCX export)
- `python-docx` installed: `pip install python-docx` (required by the subtitle update script)
- A local output folder where DOCX files will be saved (iCloud or any local path)
- Desktop Commander MCP configured (enables file operations and pandoc calls from within sandboxed Claude sessions; required for Cowork and some Code environments; available on macOS, Windows, and Linux)
- **`/skill-creator` installed in Chat** — this is the Anthropic-provided skill that builds your `career-data` skill during setup. It's official and safe. If you run setup in Cowork (the usual case), setup hands you a prompt to paste into Chat after `/skill-creator`; without it installed, that step can't complete. Install it from Chat's skill list before running setup.

The following prerequisites are required for specific features only:

- **Notion** — a Notion workspace with the plugin database schema is required for any pipeline run that reads from or writes to Notion. Not required for standalone capabilities. See [[External Connectors|External-Connectors]].
- **LinkedIn MCP** — improves research quality during intake and the LinkedIn coach. Falls back to WebSearch when not available. See [[External Connectors|External-Connectors]] for install instructions.
- **startup.jobs MCP** — gives the [[Sourcing]] pipeline structured results from `startup.jobs` instead of scraping. Falls back to `WebFetch` when not available. See [[External Connectors|External-Connectors]] for install instructions.

## Where do I run each command?

Claude has three runtime environments, and they do **not** all share the same skill store:

| Environment | Runs the plugin? | Shares skills with |
|---|---|---|
| **Chat** | No — used only to create/update `career-data` | Cowork |
| **Cowork** | Yes | Chat |
| **Code (CLI)** | Yes | its own local `~/.claude/skills/` |

A step run in the wrong environment can fail confusingly. When in doubt: run pipeline commands in **Cowork or Code**, and create/update the `career-data` skill in **Chat**. See [[Installing career-data|Installing-career-data]] for the one handoff this affects.
