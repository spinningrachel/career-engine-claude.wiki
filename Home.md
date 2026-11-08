# Career Engine

A Claude Code (and Cowork) plugin for senior technology professionals who want their career to work for them — whether that means landing the right next role, building a credible professional presence, or maintaining the materials and positioning that make both possible on short notice.

The plugin covers three surfaces:

- **Application pipeline** — connects your career materials to a Notion job-tracking database and runs a multi-agent workflow that researches roles, writes tailored CVs and cover letters, routes them through recruiter review, gatekeeps them against fabrication rules, exports them to DOCX, and writes results back to Notion.
- **Presence and brand** — covers LinkedIn optimisation and personal brand development, with richer pipelines for LinkedIn content, blog posts, and broader thought leadership coming.
- **Maintenance layer** — keeps your reference files, positioning framework, and delivered-letter archive current so every pipeline run starts from accurate material.

All three surfaces draw from a single source of truth: `career-data`, a separate skill that holds your positioning framework, career content bank, and approved voice. `career-data` is never modified by plugin runs or plugin updates — it lives outside the plugin on your own machine. See [[career-data Overview|career-data-Overview]].

---

## How it works

The plugin operates through slash commands after a one-time setup. Each pipeline run reads your career materials from `career-data` and routes work through specialized agents — one per task, each loading only the doctrine it needs. The orchestrator handles sequencing and Notion state transitions; it never authors content.

The core pipeline stages run in sequence, handing off via Notion status transitions:

1. **Sourcing** — finds open roles across job boards and LinkedIn, scored against your preferences, deduplicated against your Notion database.
2. **Prioritization** *(optional)* — cheap JD-only triage of newly-added roles: provisional priority, role summary and location, then promotion to `Needs Research` so intake's selection has real signal. Intake works without it.
3. **Intake** — researches a role, runs the career coach, and writes strategic properties (priority, emphasis, keywords, strategy) to Notion. No CVs yet.
4. **New Application** — drafts and refines a CV and cover letter through recruiter review and gatekeeper checks, then exports DOCX files to your output folder.
5. **Edit** — refines existing CV and cover letter outputs for roles already processed.

The pipeline never skips a stage or back-fills properties it does not own. Status moves `Needs Research` → `Researched` (intake) → `Interested` (you decide to apply) → `CV Ready for Review` (New Application or Edit completes); `Needs Editing` routes a role back through the Edit pipeline.

**Flag-and-deliver:** a role that exhausts its revision caps still delivers its files AND advances its status exactly like a clean role — the unresolved violations are reported loudly (in `halted-roles.json`, the run report, and the role's feedback file), never by withholding output or status. The pipeline never halts a role without delivering.

---

## Unique advantages

| Advantage | Description |
|---|---|
| **Your voice, not a generic voice** | The letter-writer calibrates against your delivered-letters archive — actual sent letters, not a rule list — and the gatekeeper measures quantitative voice metrics against the same archive's statistics. When a style rule and a sent letter conflict, the sent letter wins. |
| **Fabrication-proof by architecture** | The fabrication rule is enforced structurally, not by prompt instruction. The gatekeeper checks every CV claim against your career content bank (`02-professional-background.md`) and refuses to pass a document that asserts something not traceable to an approved source. Every claim is verifiable, so your materials can be bold and specific rather than hedged. |
| **Specialized agents for every stage** | A distinct agent handles each role: career coach, CV writer, letter writer, recruiter reviewer, gatekeeper, localization agent. Each loads only the doctrine it needs. The orchestrator handles routing and never authors content. |
| **Framework primacy** | Your positioning framework (`03-framework.md`) governs every output. The LinkedIn coach, the career coach, and the personal brand skill all treat it as the source of truth about who you are and where you are heading. A single application or run's signals do not pull your positioning off course. |
| **State-backed crash recovery** | The orchestrator writes `state.json` per run and deletes it when the run completes. If a session ends mid-pipeline, `--status` reports exactly which roles completed, which files exist on disk, and what is missing. |
| **No personal data in the plugin** | Your career materials, filled reference files, and delivered letters live in `career-data`, a separate skill the plugin never touches. Plugin updates carry no risk to your data. There is no second copy to keep in sync. |
| **Regression-guarded** | Failure modes discovered in live runs are turned into explicit guards written into the relevant agents and skills. The QA agent runs as a mandatory gate after every plugin change — it checks each guard is still present and asserts structural integrity before a new build ships. |

---

## Documentation map

**Getting Started**
- [[Installation]] — install, update, uninstall, marketplace install
- [[Prerequisites]] — what you need before you start
- [[Setup]] — the one-time onboarding interview
- [[Installing career-data|Installing-career-data]] — the Chat handoff step to get right

**Your Data**
- [[career-data Overview|career-data-Overview]]
- [[Updating career-data|Updating-career-data]]
- [[Personal Data Boundary|Personal-Data-Boundary]]
- [[Reference Files|Reference-Files]]
- [[Configuration Keys|Configuration-Keys]]

**Application Pipeline**
- [[Pipelines Overview|Pipelines-Overview]]
- [[Sourcing]] · [[Prioritization]] · [[Intake]] · [[New Application|New-Application]] · [[Edit]] · [[Fast Track|Fast-Track]] · [[Localization]]
- [[Cover Letter Prerequisites|Cover-Letter-Prerequisites]] · [[Utility Modes|Utility-Modes]]

**Standalone Capabilities**
- [[Standalone Capabilities|Standalone-Capabilities]] — LinkedIn coach, personal brand, career coach, update references, plugin builder, technical writer

**Outputs & Operations**
- [[Output Files|Output-Files]] · [[Update Prompts|Update-Prompts]] · [[Run Records and Cleanup|Run-Records-and-Cleanup]] · [[State File and Crash Recovery|State-File-and-Crash-Recovery]] · [[Token Usage Tracking|Token-Usage-Tracking]]

**Reference & Architecture**
- [[Architecture]] · [[External Connectors|External-Connectors]] · [[Capability Status|Capability-Status]]
