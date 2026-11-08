# Setup

Setup conducts a structured onboarding interview — asking about your career history, target roles, positioning, and preferences — and synthesizes the results into three core reference files and a runtime configuration, packaged as a `career-data` skill.

`career-data` does not exist before setup runs. Setup creates it.

```
/career-engine:setup
```

> **Note:** If your background, preferences, or configuration change after setup, see [[Updating career-data|Updating-career-data]] to apply changes without re-running full setup.

## Setup phases

Setup runs an environment check (Phase 0) followed by seven phases (1–7), then a closing **Build & install career-data** step that turns the files authored during setup into an installed skill. Phases 5–7 can be deferred — the standalone skills work with Phases 1–4 complete. The application pipeline requires Phase 5.

| Phase | What it does | Can defer? |
|---|---|---|
| 0 — Environment check | Detects whether you are running setup in Cowork or Claude Code and tells you up front how the final skill-build step will work (Chat `/skill-creator` handoff in Cowork, direct write in Code). | No — runs first, before the pre-flight |
| 1 — Identity and contact | Collects your name, contact details, location, profession, and language configuration. Powers file naming, agent instructions, and the CV signature. | No — nothing works without this |
| 2 — Content submission | You send existing career materials (CV, cover letters, LinkedIn export, performance reviews, portfolio). The agent reads them without storing them. | No — Phase 3 depends on it |
| 3 — Review and synthesize | Builds `03-framework.md` from your materials. Sections with limited evidence are marked `[DRAFT]` or `[REVIEW]` for the interview. | No — runs automatically after Phase 2 |
| 4 — Framework review and interview | Presents `03-framework.md` for your review. Runs a targeted interview to fill gaps, confirm positioning, and capture voice samples not in the materials. Populates `02-professional-background.md` and `01-writing-rules.md` with confirmed facts. | No — uncovered gaps produce weak outputs |
| 5 — Job tracking and output | Configures your Notion database ID, output folder path, draft directory link base, output prefix, default language, gap handling, location compatibility, and job site preferences (all written to `${CAREER_DATA}/references/pipeline-preferences.json`), and copies your CV/cover-letter/Hebrew templates into `${CAREER_DATA}/references/templates/` under fixed filenames — there's no template config key to set. | Yes — required before running any pipeline |
| 6 — Permissions | Generates the `~/.claude/settings.json` allow-list block so the pipeline runs without per-command approval prompts. Also verifies token-tracking hook registration. | Yes — skip if you prefer prompt-by-prompt approval |
| 7 — Job preferences | Configures rules for recruiter-submitted applications, remote location handling, platform submissions, and multi-language applications. Skip entirely if you apply only in your home country, in one language, submitted by yourself. | Yes — skip if not applicable |
| Build & install career-data | Closing step. Turns the `career-data` files authored during setup into an installed skill — via a Chat `/skill-creator` handoff in Cowork, or a direct write to `~/.claude/skills/career-data/` in Claude Code. Runs whenever a setup session ends. | No — if any files were authored, run this before the session ends |

> The closing **Build & install career-data** step is the one people get stuck on. Read [[Installing career-data|Installing-career-data]] before you reach it.

**Tracker properties for role-tailored CVs.** Phase 5 asks you to add one text property to your job tracker, named exactly `CV Titles`; the career coach writes its per-role title plan there. Your standing title wishes, role-matching mode and scope preferences are set in Phase 4–5 and live in `pipeline-preferences.json`, not in the tracker. Also add a text property named exactly `Core Company Facts` (the coach's seven-line company brief; skipped if absent). Title rules take `keep`, `retitle-as` or `coach-led` (the coach decides). A tracker without `CV Titles` still runs — see [[New Application|New-Application#role-tailored-cvs]].

## Resuming setup

Setup can be paused and resumed at any phase. Sections of `03-framework.md` that the interview has confirmed carry no markers; sections still needing work carry `[DRAFT]` or `[REVIEW]`. To resume a partial setup or re-run a specific phase:

```
/career-engine:setup --phase 4
```

Replace `4` with the phase number to re-run. Any phase can be re-run at any time to update your materials or configuration.

## Verification

Before confirming setup is complete, the agent runs a final check: placeholder scan, output folder and CV template existence check, pandoc and python-docx dependency check, and framework completeness check. The agent reports any failures and their fixes before exiting.
