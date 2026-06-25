# New Application

The full per-role pipeline. Runs against all roles with Status `Interested`. For each role:

1. Checks that required strategic properties (Role emphasis, Keywords, Strategy) are populated — roles missing any of these are excluded with a log message directing you to run intake first
2. Drafts a tailored CV against the role's strategic properties
3. Gates the CV through the gatekeeper (ATS checks, fabrication checks, formatting rules)
4. Runs a recruiter review
5. Revises the CV until it passes (cap: 3 revision passes)
6. Drafts a cover letter if `Why I Want This Role` is populated in Notion
7. Gates the letter through the gatekeeper (cap: 3 revision passes)
8. Runs a coach strategic review on the gatekeeper-approved letter
9. Runs the humanizer to remove AI writing patterns
10. Gates the humanized letter one final time
11. Exports CV and cover letter to DOCX using pandoc and your `.dotx` template
12. Runs the Hebrew localization step if `Languages` includes Hebrew
13. Writes file paths and results back to Notion; writes a LinkedIn updates file to the output folder

```
/career-engine
```

**Queue cap:** the pipeline processes up to 5 `Interested` roles per run, ordered by Priority (Highest first, then First, Second, Third, Fourth, Fifth). Unscored roles fill any remaining slots. Roles beyond the cap remain in the queue for the next run.

**Cover letter prerequisite:** the letter pipeline requires `Why I Want This Role` to be filled in the role's Notion row before the run. If it is empty, the pipeline delivers a CV only and logs the skip reason. See [[Cover Letter Prerequisites|Cover-Letter-Prerequisites]].

**Gatekeeper rules:** the gatekeeper checks for fabricated claims, ATS formatting issues, CV content that directly repeats the cover letter opener, word count compliance (maximum 320 words for cover letters; no minimum), and voice rule violations. It never rewrites. It returns PASS or FAIL with specific violations. The pipeline retries up to 3 passes before flagging and continuing.

**LinkedIn updates file:** after all roles complete, the pipeline writes `linkedin-updates-<YYYY-MM-DD>.md` to your output folder. It aggregates keywords across all roles processed in the run, compares them against your saved LinkedIn profile (if available), and surfaces which terms are genuinely missing, already covered, or present but buried. One file is produced per run, not per role. See [[Output Files|Output-Files]].
