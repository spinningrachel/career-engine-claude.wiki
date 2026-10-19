# Sourcing

The Sourcing pipeline finds open roles across job boards and LinkedIn, scores them against your preferences, and deduplicates them against your Notion database.

```
/career-engine:source-open-roles
```

Roles you accept are added to Notion with Status `Needs Research`. No CV or letter writing happens at this stage.

## How it works

The agent checks your `preferred_job_sites` and `local_job_sites` (configured in setup Phase 5) first, then searches across the configured tiers. Results are scored against your saved preferences and filtered against roles already in your Notion database before being returned.

For sites with a known MCP server, the agent prefers structured results over scraping when the server is connected — currently just `startup.jobs`. See [[External Connectors|External-Connectors]] to install it. If it's relevant to a run but not connected, the run header adds one line suggesting it; the run never blocks on this.

## Matching mode

By default (`role_matching: capabilities`) sourcing matches on what a role asks you to do, not just its title. Search terms widen from your capability profile and `scope_preferences.want`; every result gets the normal metadata score, then the top ~30 are opened and scored for responsibility coverage (the same number of detail lookups as before). A role with no title match is no longer hidden. `scope_preferences.avoid` hits are down-ranked with a visible label, never excluded. Set `role_matching: titles` for the old title-only behaviour. `exclusion_patterns` still excludes by title substring in both modes. See [[Configuration Keys|Configuration-Keys]].

## Search options

| Option | Sources searched |
|---|---|
| **Tier 1** (always) | LinkedIn Jobs, Indeed, Glassdoor, BuiltIn, ChoppingBlock (AI-company jobs), Crunchbase, PitchBook, Tracxn |
| **Tier 2** (when remote preference is set) | Remote.co, We Work Remotely, Remote OK |
| **Tier 3** (always — 2–3 accelerator boards chosen by fit) | a16z, First Round, Sequoia, Bessemer, NFX, Accel, Lightspeed, Index Ventures, General Catalyst |
| **Tier 4** (by function) | Product Marketing Alliance, Sharebird, Exit Five, Wellfound, Welcome to the Jungle, Y Combinator Jobs, Techstars Jobs |

## Options and commands

Append the following options to the command to change search scope:

| Option | Description |
|---|---|
| `quick` | LinkedIn MCP only |
| `full` | All tiers plus all career-specific boards |
| `contract` | Upwork + Fiverr (contract signals, not ranked roles) |

> **Note:** The Sourcing pipeline does not research roles or write strategic properties. For research and strategic input, run [[Intake]].
