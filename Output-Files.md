# Output Files

All pipeline output goes to:
`<output_folder>/<prefix>-<YYYY-MM-DD>/<company_dir>/`

The prefix defaults to `applications` (for example, `applications-2026-06-19`). Configure a different prefix via `output_dir_prefix` in setup. See [[Configuration Keys|Configuration-Keys]].

The company directory name is derived from the Notion Company property: lowercase, spaces to hyphens, non-alphanumeric characters stripped (for example, `"Acme Corp"` → `acme-corp`).

## Files per role

| File | Description |
|---|---|
| `cv-<last-name>-<roletitle>-<company>-<monYYYY>.docx` | Tailored CV |
| `coverletter-<last-name>-<roletitle>-<company>-<monYYYY>.docx` | Cover letter (always attempted; absent only when the letter-writer's Sufficiency Gate skipped the role) |
| `he-cv-<last-name>-<roletitle>-<company>-<monYYYY>.docx` | Hebrew CV (if Languages includes Hebrew) |
| `he-coverletter-<last-name>-<roletitle>-<company>-<monYYYY>.docx` | Hebrew cover letter (if Languages includes Hebrew) |
| `feedback-<roletitle>-<company>-<monYYYY>.md` | Recruiter feedback |
| `revision-log-<roletitle>-<company>-<monYYYY>.md` | Per-role revision log and validation results |
| `update-prompt-<company>-<monYYYY>.md` | career-data update prompt (when Why I Want This Role qualifies). See [[Update Prompts|Update-Prompts]]. |
| `_pipeline/` | Intermediate working files — not deliverables. Includes reviewer output, per-round gatekeeper violation files, per-round draft snapshots (`letter-draft-round-<n>.md`), `opener-derivation.txt` (which opening-bank variant the letter used, or why it deviated), `role-properties.md` (the property slice each agent reads instead of a Notion dump), and the extracted outline/template files. Kept for traceability. |

## Files per run

| File | Description |
|---|---|
| `state.json` | Crash recovery — roles that completed DOCX export. See [[State File and Crash Recovery|State-File-and-Crash-Recovery]]. |
| `linkedin-updates-<YYYY-MM-DD>.md` | LinkedIn keyword gap analysis across all roles in this run |
| `revision-log-<YYYY-MM-DD>.md` | Run-level revision log |
| `run-metrics-<date>.json` | Token usage and cost estimate (written by the Stop hook). See [[Token Usage Tracking|Token-Usage-Tracking]]. |
| `halted-roles.json` | Flagged-roles ledger (legacy filename) — every role delivered with unresolved violations, with the step, the specific cap that was exhausted, and the delivered file paths. Flagged roles still deliver and still advance status; this file is where their state is recorded. |

## DOCX production

cv-writer outputs styled markdown using pandoc's custom-style syntax. The pipeline converts it to `.docx` using pandoc with your `.dotx` reference template, then runs a subtitle update script to write the exact JD role title into the CV document header. The user's name and contact details come from the template — no pipeline step hand-sets fonts, sizes, or colors.

The subtitle under your name in the CV is always the exact job title from the JD, not a generic descriptor. The pipeline sets this automatically using `skills/career-engine-export/scripts/update-subtitle.py`.
