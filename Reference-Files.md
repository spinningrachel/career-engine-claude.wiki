# Reference Files

The three core reference files live in `career-data` and govern every output the pipeline produces.

| File | What it contains |
|---|---|
| `01-writing-rules.md` | Priority framework, attribution rules, fabrication guards, operational identity, targets, voice profile, and contact details. The fabrication rule — agents never claim a fact not traceable to this file or the role's JD — governs every agent in every pipeline. |
| `02-professional-background.md` | Career content bank: approved CV summaries, role facts, approved CV bullets, testimonials, and portfolio work samples. Every CV claim must be grounded here. Also contains the Motivation Bank (reached via the router in `02-professional-background.md`; the table itself lives at `background/background-motivation-bank.md`), a record of durable Why I Want This Role content promoted from delivered applications. |
| `03-framework.md` | Positioning, voice, methodology, and domain narratives. The primary source of truth about who you are and what you are positioning toward. Contains the quantitative voice fingerprint (§Voice) used for cover letter calibration and LinkedIn optimisation. |

The plugin ships blank templates for each file. [[Setup]] synthesizes your materials into them. The [[Standalone Capabilities|Standalone-Capabilities]] `update-refs` capability maintains them over time.

## Supporting files

Three additional files support the pipeline:

| File | What it contains |
|---|---|
| `linkedin-profile.md` | Snapshot of your current LinkedIn profile (from a LinkedIn PDF export). Used by orchestrator Step 8 (LinkedIn updates file) and all LinkedIn coach modes. Optional — outputs run in fallback mode (raw signals, no profile analysis) until provided. Replace by running `update-refs` with a fresh LinkedIn export. |
| `references/delivered-letters/` | An archive of sent letters (cap: 6) used by the letter-writer for voice calibration and by the gatekeeper for the personal-voice exemption and quantitative voice metrics (Gate 10). The archive is the authoritative register source — it overrides rule-based style prescriptions when the two conflict. |
| `references/pipeline-preferences.json` | Runtime configuration. Written by setup; read at run start by the orchestrator and all standalone entry skills. See [[Configuration Keys|Configuration-Keys]] for the full schema. |

## Plugin-shipped reference files

The plugin also ships its own `references/` directory — around twenty files: blank `{{...}}` templates copied into your `career-data` at setup, the default `.dotx` templates, the CSV tracker template, and doctrine reference docs the agents read directly. `references/REFERENCES.md` in the repo is the authoritative index. Two worth knowing about here:

| File | What it contains |
|---|---|
| `cv-self-check.md` | Mandatory pre-submission self-check for CV output. Covers ATS, summary, key achievements, experience section, header, and word count. |
| ~~`job-preferences.md`~~ | **Retired.** Its contents — remote compatibility rules, target roles, seniority floor, industry fit, company stage, exclusion patterns, coaching prioritization — were folded into `pipeline-preferences.json`, which is now the single source of truth for job-search preferences. There is no such file to create or edit; see [[Configuration Keys|Configuration-Keys]]. |
