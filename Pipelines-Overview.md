# Pipelines Overview

The application pipeline processes roles through a sequence of stages, each handing off to the next via Notion status transitions. Each stage is a separate invocation — run them in order, or pick up where you left off if a run is interrupted. All pipeline stages read your career materials from `career-data` at run start.

## Status flow

```
Needs Research ──intake──▶ Researched ──you decide──▶ Interested ──New Application / Edit──▶ CV Ready for Review
                                                  ▲                                          │
                                                  └──────────── Needs Editing ◀──────────────┘
                                                                   (routes to Edit)
```

The pipeline never skips a stage or back-fills properties it does not own.

## The stages

| Stage | Command | What it does |
|---|---|---|
| [[Sourcing]] | `/career-engine:source-open-roles` | Finds open roles, scores them, dedupes against Notion. Adds accepted roles as `Needs Research`. |
| [[Prioritization]] | "run prioritization" | Cheap JD-only triage of `New` roles: provisional Priority, Role Summary, Location. Promotes to `Needs Research`. Optional — intake works without it. |
| [[Intake]] | `/career-engine --coach-skills` | Researches `Needs Research` roles, runs the career coach, writes strategic properties. Advances to `Researched`. |
| [[New Application|New-Application]] | `/career-engine` | Drafts and refines CV + cover letter for `Interested` roles, exports DOCX. |
| [[Edit]] | `/career-engine --edit` | Refines existing outputs for `Needs Editing` roles. |
| [[Fast Track|Fast-Track]] | `/career-engine --now <url or JD>` | Full per-role pipeline on a single role with no Notion row. |
| [[Localization]] | (automatic) | Translates approved CV + letter into your second language when the role's `Languages` includes it. |

To run two sessions of the same pipeline at once, see [[Running Sessions in Parallel|Running-Sessions-in-Parallel]]. See also [[Utility Modes|Utility-Modes]] for single-pass tools (`--check`, `--review`, `--write-letter`, `--coach`, `--status`) and [[Cover Letter Prerequisites|Cover-Letter-Prerequisites]] for what the letter pipeline requires.
