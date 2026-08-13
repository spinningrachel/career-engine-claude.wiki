# External Connectors

The plugin connects to the following external services.

| Category | Service | Required | Notes |
|---|---|---|---|
| Job tracking | Notion | Yes (pipeline) | See [Notion setup](#notion-setup) below |
| File storage | Local filesystem | Yes | Any local path; iCloud works |
| File system bridge | Desktop Commander MCP | Yes (Cowork) | Enables file operations and pandoc calls from sandboxed Claude sessions. Required for Cowork and some Code environments. Available on macOS, Windows, and Linux. |
| Document conversion | pandoc | Yes | CLI tool; install separately. Used for all DOCX production. |
| Document post-processing | python-docx | Yes | Python package; `pip install python-docx`. Used by the subtitle update script. |
| Job search | Indeed | Optional | The only job board with a JD-fetch connector in the intake ladder. Other boards (LinkedIn, Greenhouse, Lever, Comeet, Workable, Ashby, Glassdoor, BuiltIn, investor job boards) are reached by search and rendering-capable extraction, not a dedicated connector. |
| LinkedIn research | stickerdaniel/linkedin-mcp-server | Optional | Improves research quality in intake and the LinkedIn coach; falls back to WebSearch |
| Rendering-capable extraction | Tavily, Exa, or equivalent | Optional | Used in the JD acquisition ladder for JavaScript-rendered career pages and auth-walled sites. Discovered automatically via ToolSearch when available. |

## Notion setup

The plugin expects a specific database schema. Duplicate the Notion template to get started:

**[Duplicate the Notion template →](https://abounding-trouser-bce.notion.site/13a6d072845047c0a99cfeb6b201091b?v=843875fd750c4a9d884b298748a4d331&pvs=143)**

**Or import the CSV instead.** If you would rather not duplicate a shared public page into your workspace — or you want to read the schema before committing to it — the plugin ships the same schema as a CSV at `references/job-applications-template.csv`, with six fictional example rows.

1. In Notion: **Import → CSV**, and pick the file.
2. Set the column types a CSV cannot carry: `Status` → Status; `Priority`, `Company Stage`, `Location`, `CV Type`, `Relationship type`, `Source`, `JD Fetch Status`, `Manager role confirmed`, `Edit type`, `No incumbents in this function` → Select; `Role Type`, `Target language/s`, `Message Channel with My Connection` → Multi-select; `Job URL`, `Draft Directory` → URL; the date columns → Date.
3. Delete the six example rows.

Both routes end up in the same place — the pipeline reads your database's schema at the start of every run.

After duplicating or importing:

1. Copy the database ID from the URL (`notion.so/<workspace>/<DATABASE_ID>?v=...`)
2. Run `/career-engine:setup` — it collects the ID and writes it to the career-data config

> **Note:** Do not rename Notion columns. The pipeline writes to them by exact name. Renaming any column breaks the integration silently.

If you do not use Notion, the setup agent can configure a Google Sheets or CSV-based workflow instead. In Google Sheets mode, the pipeline reads your roles but does not write results back to the sheet — outputs go to your output folder only.

## LinkedIn MCP (optional)

When configured, intake and the LinkedIn coach use this server for company research and hiring manager profiles. To install:

```bash
uvx stickerdaniel/linkedin-mcp-server --login
```

Configure it in Claude Code settings with server name `linkedin-mcp`.
