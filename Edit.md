# Edit

Refines existing CV and cover letter outputs for roles with Status `Needs Editing`. Reads the existing DOCX files, runs the relevant pipeline stages again based on the `Edit type` property (`CV`, `Letter`, or `Both`), and saves revised files to a new dated folder. CV edits follow the role's role-tailoring plan (`CV Titles`, plus your own `CV Title Preferences`) exactly as [[New Application|New-Application#role-tailored-cvs]] does — a title wish written in `Edit notes` counts as a preference. A CV written before the plan existed is revised to match it.

```
/career-engine --edit
```

## Prerequisites

- `Edit type` property must be set in the role's Notion row (`CV`, `Letter`, or `Both`) — this is a hard gate; a role with this field empty or invalid is skipped entirely, never defaulted
- The role must have been processed by the [[New Application|New-Application]] pipeline first

**`Why I Want This Role` is not required for letter edits** — same Sufficiency Gate as the New Application pipeline (see [[Cover Letter Prerequisites|Cover-Letter-Prerequisites]]): the letter-writer decides whether it has enough from your notes or the Motivation Bank to revise from, and only skips the letter track if neither has usable material.

For `Letter` or `Both`, the edit pipeline reads the Letter Outline from `Why I Want This Role` (written at intake; the coach's pre-draft outline step is a fallback for legacy rows only, since 2026-07-22) before the letter-writer revises, and grades the result on the same Tier 1 / Tier 2 model as New Application — see [[New Application|New-Application]] for what that covers, including flag-and-deliver: a role that exhausts its revision caps still delivers its files and advances its Notion status, with the unresolved violations reported loudly instead of withheld output.

## Edit notes

When `Why I Want This Role` references specific property values as content sources, the edit pipeline passes those values verbatim to the letter-writer — never paraphrased or distilled.

> **Note:** The Edit pipeline never starts from scratch. It works only with roles that have existing Notion rows and output files. If strategic properties are missing, the role is excluded with a "run intake first" message.
