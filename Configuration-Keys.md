# Configuration Keys

All configuration lives in `${CAREER_DATA}/references/pipeline-preferences.json`. Written by [[Setup]] Phase 5; updated by re-running that phase or applying an update prompt. The pipeline reads this file at run start and resolves every `{{CONFIG}}` placeholder from it.

| Key | Required | Default | What it does |
|---|---|---|---|
| `notion_database_id` | Yes (Notion runs) | — | 32-character Notion database ID. Required for any pipeline that reads from or writes to Notion. |
| `output_folder` | Yes | — | Absolute path to your local output folder. All DOCX files, feedback files, and run artifacts go here. |
| `draft_dir_url_base` | No | `skip` | Base URL for your cloud file browser (Anchorpoint, Dropbox, etc.), ending just before the date-folder segment. Written to the `Draft Directory` Notion property after each role completes. Set to `skip` or leave empty to disable. |
| `output_dir_prefix` | No | `applications` | Prefix for the run folder name. Run folders are named `<prefix>-YYYY-MM-DD`. |
| `default_language` | No | `English` | Language used for output when the Notion row's `Languages` field is empty. |
| `notion_needs_editing_view_url` | No | — | URL of the "Needs Editing" Notion view (including `?v=...`). Used by the edit pipeline as the fast path for querying its queue. |
| `gap_handling` | No | `enabled` | Whether the coach identifies and documents skill gaps for each role. `"enabled"` or `"disabled"`. Suppress for a single run by adding "no gap handling" to your prompt. |
| `location_compatibility` | No | both empty | Object with `my_location` (your city/country/region) and `notion_property` (name of the Notion property to write compatibility to). Both empty = check skipped. |
| `favorite_brands` | No | `[]` | Array of company name strings. Roles at these companies score one tier higher than the coach would otherwise assign. |
| `preferred_job_sites` | No | `[]` | Up to 5 job boards to search on every sourcing run, before plugin defaults. |
| `local_job_sites` | No | `[]` | Up to 2 local or region-specific job boards to prioritize in sourcing. |

**Required for any run:** `output_folder`. **Also required for any Notion run:** `notion_database_id`. A missing required key produces a hard stop with a message directing you to re-run setup Phase 5.

**CV, cover-letter, and Hebrew templates are not configured — they resolve by fixed filename, not a config key.** `cv_template` and `word_templates_path` are retired: templates now live at `${CAREER_DATA}/references/templates/` under fixed names — `cv.dotx`, `cover-letter-template.dotx`, `cvHe.dotm` (note the `.dotm` extension, not `.dotx`), and `he-letter.dotx`. Swap any of these files freely as long as the named Word styles inside stay intact; there's nothing to point a config key at. See [Installing career-data](https://github.com/spinningrachel/career-engine/wiki/Installing-career-data).
