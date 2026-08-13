# New Application

The full per-role pipeline. Runs against all roles with Status `Interested`. For each role:

1. Checks that required strategic properties (Role emphasis, Keywords, Strategy) are populated — roles missing any of these are excluded with a log message directing you to run intake first
2. Drafts a tailored CV against the role's strategic properties
3. Gates the CV through the gatekeeper (ATS checks, fabrication checks, formatting rules)
4. Runs a recruiter review
5. Revises the CV until it passes (cap: 3 revision passes)
6. Reads the Letter Outline written into `Why I Want This Role` at intake (template token + your reviewed Opener sentence + paragraph subjects) — the coach is only spawned as a fallback for legacy rows without one
7. Drafts a cover letter — always attempted, whether or not `Why I Want This Role` is populated (unanswered coach questions in that field count as empty and never stop the run — see [[Cover Letter Prerequisites|Cover-Letter-Prerequisites]]). The writer reads your real delivered letters at its Voice Gate, defaults its opener to your own template's opening bank (recording which variant it used), and builds the letter by assembling your verbatim material along the coach's outline
8. Gates the letter through the gatekeeper (cap: 3 revision passes)
9. Verifies letter-plan conformance via the gatekeeper's own gates (the per-role coach review was removed 2026-07-22; the humanizer was retired 2026-07-26 — the letter that passes its final gatekeeper round IS the shipped text)
10. Runs a guaranteed mechanical pre-export checklist directly in the orchestrator (word count, banned-vocabulary greps, the Opener verbatim diff against your reviewed Opener line)
11. Exports CV and cover letter to DOCX using pandoc and your templates
12. Runs the Hebrew localization step if `Languages` includes Hebrew
13. Writes file paths and results back to Notion; writes a LinkedIn updates file to the output folder

```
/career-engine
```

**Queue cap:** the pipeline processes up to 5 `Interested` roles per run, ordered by Priority (Highest first, then First, Second, Third, Fourth, Fifth). Unscored roles fill any remaining slots. Roles beyond the cap remain in the queue for the next run.

**Cover letter prerequisite:** `Why I Want This Role` is no longer required — the letter-writer always runs and decides, per role, whether it has enough real material (your own notes, or role-matched Motivation Bank entries) to write from. See [[Cover Letter Prerequisites|Cover-Letter-Prerequisites]].

**Gatekeeper rules:** cover letters are graded on a **Tier 1 / Tier 2** model, not a simple pass/fail checklist. **Tier 1** (100% required, no exceptions) covers structural correctness — greeting/sign-off format, the opening paragraph's context check (role + company named within two sentences), CV-repetition, fabrication, and **Gate 9 — Structural Completeness** (all five letter blocks present and functioning: Opening, Philosophy, Proof, Objection-Preemption, Close, plus an identity-idiom check) — plus the curated banned-vocabulary and fit-declaration lists. **Tier 2** (aggregate ≥70% required) covers calibration and polish — word count (maximum 320 words; no minimum), sentence rhythm, quantitative voice metrics measured against your delivered-letter statistics (Gate 10), and dozens of named style checks. The gatekeeper never rewrites; it returns PASS or FAIL with specific violations, and the pipeline retries up to 3 passes before flagging and continuing. A `Strategic`-type letter has a tighter 250-word ceiling (320 otherwise). **A flagged role still delivers its files and advances its Notion status exactly like a clean role** — the flag is reported in `halted-roles.json`, the run report, and the role's feedback file, and every cited violation is verified against the delivered text.

**LinkedIn updates file:** after all roles complete, the pipeline writes `linkedin-updates-<YYYY-MM-DD>.md` to your output folder. It aggregates keywords across all roles processed in the run, compares them against your saved LinkedIn profile (if available), and surfaces which terms are genuinely missing, already covered, or present but buried. One file is produced per run, not per role. See [[Output Files|Output-Files]].
