# Configuration Keys

All configuration lives in `${CAREER_DATA}/references/pipeline-preferences.json`. Written by [[Setup]] Phase 5; updated by re-running that phase or applying an update prompt. The pipeline reads this file at run start and resolves every `{{CONFIG}}` placeholder from it.

| Key | Required | Default | What it does |
|---|---|---|---|
| `notion_database_id` | Yes (Notion runs) | — | 32-character Notion database ID. Required for any pipeline that reads from or writes to Notion. |
| `output_folder` | Yes | — | Absolute path to your local output folder. All DOCX files, feedback files, and run artifacts go here. |
| `cv_template` | Yes | — | Path to your CV `.dotx` template, relative to `${CAREER_DATA}` (for example, `references/my-cv.dotx`). |
| `draft_dir_url_base` | No | `skip` | Base URL for your cloud file browser (Anchorpoint, Dropbox, etc.), ending just before the date-folder segment. Written to the `Draft Directory` Notion property after each role completes. Set to `skip` or leave empty to disable. |
| `output_dir_prefix` | No | `applications` | Prefix for the run folder name. Run folders are named `<prefix>-YYYY-MM-DD`. |
| `default_language` | No | `English` | Language used for output when the Notion row's `Languages` field is empty. |
| `word_templates_path` | No | — | Absolute path to the folder containing Hebrew `.dotx` templates (`cvHe.dotx`, `he-letter.dotx`). Required for Hebrew export. |
| `notion_needs_editing_view_url` | No | — | URL of the "Needs Editing" Notion view (including `?v=...`). Used by the edit pipeline as the fast path for querying its queue. |
| `gap_handling` | No | `enabled` | Whether the coach identifies and documents skill gaps for each role. `"enabled"` or `"disabled"`. Suppress for a single run by adding "no gap handling" to your prompt. |
| `location_compatibility` | No | both empty | Object with `my_location` (your city/country/region) and `notion_property` (name of the Notion property to write compatibility to). Both empty = check skipped. |
| `favorite_brands` | No | `[]` | Array of company name strings. Roles at these companies score one tier higher than the coach would otherwise assign. |
| `preferred_job_sites` | No | `[]` | Up to 5 job boards to search on every sourcing run, before plugin defaults. |
| `local_job_sites` | No | `[]` | Up to 2 local or region-specific job boards to prioritize in sourcing. |

**Required for any run:** `output_folder`, `cv_template`. **Also required for any Notion run:** `notion_database_id`. A missing required key produces a hard stop with a message directing you to re-run setup Phase 5.
