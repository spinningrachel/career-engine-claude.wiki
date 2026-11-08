# Configuration Keys

All configuration lives in `${CAREER_DATA}/references/pipeline-preferences.json`. Written by [[Setup]] Phase 5; updated by re-running that phase or applying an update prompt. The pipeline reads this file at run start and resolves every `{{CONFIG}}` placeholder from it.

| Key | Required | Default | What it does |
|---|---|---|---|
| `database_id` | Yes (database runs) | — | 32-character database ID (legacy name `notion_database_id` still read). Required for any pipeline that reads from or writes to the tracker. |
| `database_backend` | No | `notion` | Which tracker backend the pipeline talks to. Notion is the only backend shipped today. |
| `output_folder` | Yes | — | Absolute path to your local output folder. All DOCX files, feedback files, and run artifacts go here. |
| `draft_dir_url_base` | No | `skip` | Base URL for your cloud file browser (Anchorpoint, Dropbox, etc.), ending just before the date-folder segment. Written to the `Draft Directory` Notion property after each role completes. Set to `skip` or leave empty to disable. |
| `agent_data_folder` | No | `agent-data` next to `output_folder` | Flat folder for reports and the run-log workbook. See [[Run Records and Cleanup|Run-Records-and-Cleanup]]. |
| `run_records` | No | `destination: none`, `schema_mode: default` | Where finished runs are logged: `destination` (`workbook`/`notion`/`none`), `schema_mode` (`default`/`flexible`), `workbook_file`, `notion_database_id`. |
| `output_dir_prefix` | No | `applications` | Prefix for the run folder name. Run folders are named `<prefix>-YYYY-MM-DD`. |
| `default_language` | No | `English` | Language used for output when the Notion row's `Languages` field is empty. |
| `database_edit_view_url` (+5 siblings) | No | — | Optional fast-path view URLs (including `?v=...`), one per status view: `database_new_view_url`, `database_hold_view_url` (Needs Research), `database_interested_view_url`, `database_researched_view_url`, `database_cv_ready_view_url`, `database_edit_view_url` (legacy name `notion_needs_editing_view_url` still read). When set, pipelines skip the large database-discovery fetch; when empty, views are found by name. Each URL must be the view for exactly its own status. |
| `gap_handling` | No | `enabled` (absent key) | Whether the coach identifies and documents skill gaps. `"enabled"` or `"disabled"` — an **empty value counts as disabled**; only a missing key on an older config defaults to enabled. The resolved mode is passed to every pipeline agent; when disabled, no agent produces or enforces gap framing anywhere, and letters never name a gap regardless. |
| `cv_type` | No | `Detailed` | Object with `mode` (`Detailed`, `Brief`, or `Variant` — Variant defers to the per-role `CV Type` database field) and optional `brief_has_photo` (whether your Brief template has a photo). |
| `cv_footer.inject` | No | `true` | Whether the pipeline appends your `static-cv-footer.md` (Education/Languages) to every exported CV. Set `false` if you manage that content yourself outside the pipeline. |
| `screening_answers` | No | `{}` | Standing answers (travel / relocation / security_clearance / compensation_floor / availability). Sourcing down-ranks and labels roles that conflict — never silently excludes. `compensation_floor` doubles as the salary floor. |
| `role_matching` | No | `capabilities` | How roles are matched. `capabilities` (default) scores fit as responsibility coverage against your capability profile, with titles only a nudge — in sourcing, Prioritization and the coach. `titles` is the rigid, official-titles-only choice: title-based read, and the CV plan defaults to Keep. |
| `scope_preferences` | No | `{}` | Object with `want` and `avoid` arrays — responsibilities you want more of or refuse to do, in generic discipline vocabulary. Adjusts a score by one tier; never excludes a role. |
| `cv_title_rules` | No | `[]` | Standing per-employer CV title rules: `{employer, disposition: keep \| retitle-as \| coach-led, title, note}`. `keep` = always show your real title at that employer; `retitle-as` = always show the exact title you give; `coach-led` = the coach decides per role (also the default for any employer with no entry). Only `keep` and `retitle-as` are locks. Replaces the per-role `CV Title Preferences` tracker field (still read if present). |
| `title_variants` | No | derived | Per-target-title variant sets (~6-8 each) that sourcing searches; seeded on first run, editable. |
| `location_compatibility` | No | empty | Object with `my_location` (your city/country/region) — feeds sourcing, the coach's location research, and CV-format defaults. The compatibility-verdict property (`database_property`/legacy `notion_property`) was retired 2026-07-23; an old key is ignored. |
| `cv_type.market_norms` | No | empty | Your own free-text CV-format rules of thumb per market (e.g. "Israeli tech: Brief unless C-suite"). When set, it is the authoritative first source for the coach's per-role CV Type recommendation. |
| `favorite_brands` | No | `[]` | Array of company name strings. Roles at these companies score one tier higher than the coach would otherwise assign. |
| `preferred_job_sites` | No | `[]` | Up to 5 job boards to search on every sourcing run, before plugin defaults. |
| `local_job_sites` | No | `[]` | Up to 2 local or region-specific job boards to prioritize in sourcing. |

**Role tailoring:** the per-role plan lives in the tracker's `CV Titles` property; your standing wishes live in `cv_title_rules` (above). A legacy per-role `CV Title Preferences` column is still read if your tracker has one, but setup no longer creates it — see [[New Application|New-Application#role-tailored-cvs]].

**Required for any run:** `output_folder`. **Also required for any database run:** `database_id`. A missing required key produces a hard stop with a message directing you to re-run setup Phase 5.

**CV, cover-letter, and Hebrew templates are not configured — they resolve by fixed filename, not a config key.** `cv_template` and `word_templates_path` are retired: templates now live at `${CAREER_DATA}/references/templates/` under fixed names — `cv.dotx`, `cover-letter-template.dotx`, `cvHe.dotm` (note the `.dotm` extension, not `.dotx`), and `he-letter.dotx`. Swap any of these files freely as long as the named Word styles inside stay intact; there's nothing to point a config key at. See [Installing career-data](https://github.com/spinningrachel/career-engine/wiki/Installing-career-data).

## Job-search preferences

`pipeline-preferences.json` is the **single source of truth for job-search preferences** — the retired `job-preferences.md` was folded into it. All of these are optional; a run completes without any of them and reports what is empty.

| Key | Type | Used by |
|---|---|---|
| `target_titles` | array | Sourcing scoring; coach fit assessment |
| `title_variants` | object | Sourcing query expansion |
| `remote_preference` | string | Sourcing scoring |
| `seniority_floor` | string | Coach fit assessment (optional context, not a hard rule) |
| `target_function` | string | Coach fit assessment; career-shift detection |
| `industry_fit` | object | Coach fit assessment |
| `company_stage_fit` | object | Coach fit assessment |
| `employment_type_preference` | object | Sourcing; coach fit assessment |
| `exclusion_patterns` | array | Sourcing filtering; coach fit assessment. (The Priority *hard floors* — open application, crypto, structural geography — are defined in `coach-analysis.md`, not by this key.) |
| `default_search_time_range` | string | Sourcing query window |
| `coaching_prioritization` | string/object | Coach fit assessment |

## Non-pipeline surfaces

These configure the standalone capabilities rather than the application pipelines.

| Key | Type | Used by |
|---|---|---|
| `idea_bank` | object | Mind dump, content pipeline |
| `linkedin_post` | object | Content orchestrator (the post writer and reviewer do not read it directly) |
| `content_calendar` | object | Content pipeline |
| `freelance` | object | Freelance manager (Fiverr/Upwork) |

## View-URL fast paths

All six are optional. When populated, the pipeline skips a large database-discovery fetch; when empty or stale, it finds the view by name instead. **Each key names the view for exactly one status — never point one at a sibling status's view.**

| Key | Status its view must filter to |
|---|---|
| `database_new_view_url` | `New` |
| `database_hold_view_url` | `Needs Research` |
| `database_hold_view_url` | `Needs Research` |
| `database_interested_view_url` | `Interested` |
| `database_researched_view_url` | `Researched` |
| `database_researched_view_url` | `Researched` |
| `database_cv_ready_view_url` | `CV Ready for Review` |
| `database_edit_view_url` | `Needs Editing` |
| `database_edit_view_url` | `Needs Editing` |
