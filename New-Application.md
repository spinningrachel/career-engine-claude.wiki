# New Application

The full per-role pipeline. Runs against all roles with Status `Interested`. For each role:

1. Checks that required strategic properties (Role emphasis, Keywords, Strategy) are populated — roles missing any of these are excluded with a log message directing you to run intake first
2. Drafts a tailored CV against the role's strategic properties, following the role-tailoring plan in `CV Titles` (see below)
3. Gates the CV through the gatekeeper (ATS checks, fabrication checks, formatting rules)
4. Runs a recruiter review
5. Revises the CV until it passes (cap: 3 revision passes)
6. Reads the Letter Outline written into `Why I Want This Role` at intake (template token + your reviewed Opener sentence + one argument-plan line per paragraph: the claim it must make, the work to lead with, and what stays secondary) — the coach is only spawned as a fallback for legacy rows without one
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

**Gatekeeper rules:** cover letters are graded on a **Tier 1 / Tier 2** model, not a simple pass/fail checklist. **Tier 1** (100% required, no exceptions) covers structural correctness — greeting/sign-off format, the opening paragraph's context check (role + company named within two sentences), CV-repetition (evidence the outline requires, such as team leadership, may appear when the letter adds decision logic the CV lacks), fabrication, outline conformance (each paragraph must make its planned claim and open on its lead work), and **Gate 9 — Structural Completeness** (all five letter blocks present and functioning: Opening, Philosophy, Proof, Objection-Preemption, Close, plus an identity-idiom check, plus, for senior roles (Manager, Lead, Head, Director, VP, Chief, GM or Principal titles, or Strategic letters), one or two sentences woven into a proof paragraph saying how the seat is judged, using KPIs that fit the company's stage and motion, never a standalone paragraph) — plus the curated banned-vocabulary and fit-declaration lists. **Tier 2** (aggregate ≥70% required) covers calibration and polish — word count (maximum 320 words; no minimum), sentence rhythm, quantitative voice metrics measured against your delivered-letter statistics (Gate 10), and dozens of named style checks. The gatekeeper never rewrites; it returns PASS or FAIL with specific violations, and the pipeline retries up to 3 passes before flagging and continuing. A `Strategic`-type letter has a tighter 250-word ceiling (320 otherwise). **A flagged role still delivers its files and advances its Notion status exactly like a clean role** — the flag is reported in `halted-roles.json`, the run report, and the role's feedback file, and every cited violation is verified against the delivered text.

**Detailed CV length ceilings:** each role overview is 120 characters or fewer, each role title line (title, company, city, dates) is 95 or fewer, and the whole CV is 890 words or fewer, not counting Education, Languages and Additional. Brief CVs are held to one page instead.

**LinkedIn updates file:** after all roles complete, the pipeline writes `linkedin-updates-<YYYY-MM-DD>.md` to your output folder. It aggregates keywords across all roles processed in the run, compares them against your saved LinkedIn profile (if available), and surfaces which terms are genuinely missing, already covered, or present but buried. One file is produced per run, not per role. See [[Output Files|Output-Files]].

## Role-tailored CVs

Every CV is built for one role, including its job titles. For each past employer the plan in the role's `CV Titles` property gives one of four treatments:

| Treatment | When | What appears |
|---|---|---|
| **Retitle** (the default) | Your record shows the target function was real, standing work in that role | The target role's title, or its nearest truthful variant |
| **Descriptor** | Some documented work in the target function, but not the substance of the role — the usual career-shift case | Your recorded title with the target function in parentheses |
| **Keep** | The recorded title already fits, or you asked for it | The recorded title, with a stated reason |
| **Fold** | Nothing in that role answers this one | No entry — the employer is named in one line that points to your full history |

Four limits never bend: a title never rises above your recorded seniority; employer names and dates never change; a title must describe work your record documents; and every employer appears, as an entry or by name in the folded line. That line is the usual `Earlier:` line — or `Additional experience:` when a folded role is more recent than the oldest full entry.

When the role is junior to your record, the whole CV is written down to its level: lowered titles, execution bullets first, leadership scope out of the summary.

The career coach writes the plan during [[Intake]]. You can edit `CV Titles` in your tracker before running this pipeline — the CV writer executes whatever the field holds, and the gatekeeper never second-guesses a planned title. Standing per-employer rules in `pipeline-preferences.json` can lock a title (`keep`, `retitle-as`) or leave it to the coach (`coach-led`). `CV Title Preferences` is yours alone: no agent writes it, and it outranks the coach's line for the same employer. A tracker without either property still runs; the CV writer then makes the title calls itself, inside the same four limits.
