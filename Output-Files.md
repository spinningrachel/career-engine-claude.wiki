# Output Files

All pipeline output goes to:
`<output_folder>/<prefix>-<YYYY-MM-DD>/<company_dir>/`

The prefix defaults to `applications` (for example, `applications-2026-06-19`). Configure a different prefix via `output_dir_prefix` in setup. See [[Configuration Keys|Configuration-Keys]].

The company directory name is derived from the Notion Company property: lowercase, spaces to hyphens, non-alphanumeric characters stripped (for example, `"Acme Corp"` → `acme-corp`).

## What stays after a run

At the end of every New Application, Edit, or Intake run (once every role is done), the pipeline files its reports, records the run, and deletes its scratch files. Until then, working files such as `_pipeline/`, `state.json`, and `halted-roles.json` stay in the run folder (an interrupted run keeps them: `state.json` is how it resumes). See [[Run Records and Cleanup|Run-Records-and-Cleanup]].

**In each role folder (`<output_folder>/<prefix>-<date>/<company_dir>/`) only DOCX files remain:**

| File | Description |
|---|---|
| `cv-<last-name>-<roletitle>-<company>-<monYYYY>.docx` | Tailored CV |
| `coverletter-<last-name>-<roletitle>-<company>-<monYYYY>.docx` | Cover letter (absent only when the letter-writer's Sufficiency Gate skipped the role) |
| `he-cv-...docx`, `he-coverletter-...docx` | Hebrew versions (if Languages includes Hebrew) |

**In the `agent-data` folder (flat, no subdirectories):**

| File | Description |
|---|---|
| `feedback-<company>-<role>-<date>.md` | Recruiter and review feedback for a role |
| `revision-log-<company>-<date>.md` | Revision log, kept only for a flagged role (a flagged role's reason and delivered files are also in the run log) |
| `linkedin-updates-<YYYY-MM-DD>.md` | LinkedIn keyword gap analysis across all roles in the run |
| `revision-log-<YYYY-MM-DD>.md` | Run-level revision log |
| `run-metrics-<date>.json` | Run structure written by the pipeline straight into `agent-data`; the Stop hook later adds the token counts and cost estimate. See [[Token Usage Tracking|Token-Usage-Tracking]]. |
| `Applications Log.xlsx` | The run log, when you chose a workbook |

`update-prompt-<company>-<monYYYY>.md` (career-data update prompts) are written as before. See [[Update Prompts|Update-Prompts]].

## DOCX production

cv-writer outputs styled markdown using pandoc's custom-style syntax. The pipeline converts it to `.docx` using pandoc with your `.dotx` reference template, then runs a subtitle update script to write the exact JD role title into the CV document header. The user's name and contact details come from the template — no pipeline step hand-sets fonts, sizes, or colors.

The subtitle under your name in the CV is always the exact job title from the JD, not a generic descriptor. The pipeline sets this automatically using `skills/career-engine-export/scripts/update-subtitle.py`.
