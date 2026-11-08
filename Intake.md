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

## Your own notes come first

Anything you wrote yourself about a role — in a notes property, an "advertised by / HR person" field, the page body, or `Why I Want This Role` — outranks any posting, careers page, or search result the pipeline finds. You spoke to the referrer or saw the email; nothing it can fetch has that standing.

A gate runs before any fetch:

- **A note saying the role is unadvertised, referral-only, or has no job description stops the fetch entirely.** The role is analysed from your facts plus company research. No JD is constructed, and no posting found later becomes the role's scope.
- **Any other first-hand note** — "they're replacing X", "open to negotiations depending on seniority" — is carried into the run as authoritative, above the JD.
- **A found posting that contradicts your note is never reconciled by an agent.** It is labelled unconfirmed, barred from deriving role emphasis, keywords, JD proof, role summary, strategy, or the letter outline, and comes back to you as a plain question in the run briefing: *is this the same role you were referred to?*

## The CV titles plan

For every fully researched role the coach writes a `CV Titles` plan: the level the role reads at, then one line per past employer — retitle, descriptor, keep, or fold — each with its factual basis from your record. Review and edit it in your tracker before any CV is written. Lines that come from your saved rules read "set in your preferences file (pipeline-preferences.json)"; the gatekeeper checks that such a rule really exists. Put your own wishes for a role in `CV Title Preferences`; the coach applies them as written, and nothing ever writes to that field. See [[New Application|New-Application#role-tailored-cvs]] for what each treatment means and the limits that keep tailoring from becoming lying or hiding.

## Core Company Facts

For every fully researched role the coach also fills a `Core Company Facts` property: exactly seven lines — Founded, Headquarters, Leadership (founders only), USP (1–2 sentences, only for the product the role is hired for), Key Scale & Adoption, Funding, Valuation. Values only: no sources, no commentary. Add a text property named `Core Company Facts` to your tracker; without it the facts are skipped. The Landscape property no longer carries a Company & Org section.

The coach gathers these facts, and the competitors in Landscape, from Crunchbase, PitchBook, Growjo, RocketReach, the company's own pages and a plain Google/Gemini query — no connectors needed. Competitors are chosen by product category and buyer, not by country or company size.

## JD acquisition

Intake fetches the JD from the role's URL using a multi-step ladder. It tries rendering-capable extraction tools first (Tavily, Exa), falls back to web search for mirrored postings (company careers page, ATS boards, LinkedIn, BuiltIn), and marks a role `needs-manual` only after exhausting all fetch paths. Indeed URLs route through the Indeed job search connector rather than plain web fetch. A row with no Job URL at all still gets the search rungs — its company and title are all those need.

**Liveness check.** A rendering-capable extractor proves a posting *existed*, never that it is still live — these tools serve their own cache and will happily return a listing that was pulled months ago. So whenever JD text comes back from one, the URL is re-resolved during the same run with a non-caching fetcher. If it redirects to a careers index or the site root, or returns 404, the posting has been **pulled**: the role is marked as possibly closed, `JD Fetch Status` is not set to `Fetched`, `JD Body` is not written, and no Job URL correction is made. The cached text may still inform the coach, clearly labelled as historical.

**Job URL auto-correction.** When a fallback rung finds a working alternate for the same role, intake corrects the tracked `Job URL` property to that link — previously the alternate was only ever noted in a log, never written back, so a role's saved link stayed broken indefinitely even after the pipeline had already found and used a replacement. The career coach can also flag a correction during its own research as a backstop for what the fetch ladder didn't catch. **Only a URL that live-resolves during the run is ever written** — a tracked link that redirects away is worse than an empty field, because it looks checked.

> **Note:** The Intake pipeline does not write CVs or cover letters, and it never creates or modifies Notion views. For CV and cover letter production, run [[New Application|New-Application]].
