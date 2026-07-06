# Intake

Researches roles with Status `Needs Research` in your Notion database, runs the career coach, and writes strategic properties — priority, role emphasis, keywords, strategy, role type, and relationship type — back to Notion. Status advances from `Needs Research` to `Researched`.

```
/career-engine --coach-skills
```

Alternatively, run intake on a single role by pasting a URL or JD directly:

```
/career-engine:career-coach <url or JD text>
```

## Options and commands

| Option | Description |
|---|---|
| `--coach-skills` | Notion-fetch mode: queries all `Needs Research` roles from Notion, acquires their JDs, runs the career coach for each, and writes results back to Notion. |
| `/career-engine:career-coach <url or JD>` | Inline mode: no Notion interaction — runs the coach and delivers output conversationally. |

## JD acquisition

Intake fetches the JD from the role's URL using a multi-step ladder. It tries rendering-capable extraction tools first (Tavily, Exa), falls back to web search for mirrored postings (company careers page, ATS boards, LinkedIn, BuiltIn), and marks a role `needs-manual` only after exhausting all fetch paths. Indeed URLs route through the Indeed job search connector rather than plain web fetch.

**Job URL auto-correction.** When the original Job URL is genuinely broken and a fallback rung finds a working alternate for the same role, intake corrects the tracked `Job URL` property to the working link — previously the alternate was only ever noted in a log, never written back, so a role's saved link stayed broken indefinitely even after the pipeline had already found and used a replacement. The career coach can also flag a correction during its own research as a backstop for what the fetch ladder didn't catch.

> **Note:** The Intake pipeline does not write CVs or cover letters, and it never creates or modifies Notion views. For CV and cover letter production, run [[New Application|New-Application]].
