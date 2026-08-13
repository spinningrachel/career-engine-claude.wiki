# Update Prompts

After each New Application or Edit run, the pipeline writes an `update-prompt-<company>-<monYYYY>.md` file into the role's company subdirectory when `Why I Want This Role` contains durable content worth preserving in your motivation bank (`02-professional-background.md` §5).

**Where to find them:** `<output_folder>/<run_folder>/<company_dir>/update-prompt-<company>-<monYYYY>.md`

Prompts generated outside a pipeline run — when you ask the career coach to update your background, preferences, or positioning directly — have no company folder, so they go to `<output_folder>/_career-data-updates/update-prompt-<topic>-<YYYYMMDD>.md`.

> **These files contain your personal career data**, so they are only ever written under your own `output_folder` — never into the plugin repo, never into whatever directory the session happens to be running in.

**What to do with them:** paste the file contents into Claude Chat or Claude Code. The prompt is self-contained — it includes instructions for updating your career-data and repackaging the skill. If you use both Chat and Code, paste in both environments to keep them in sync. See [[Updating career-data|Updating-career-data]].

**What they contain:** a fixed context block (the same every time) plus a variable content block with the company, role title, date, and the Why I Want This Role content that qualified for promotion. The receiving agent appends it to `02-professional-background.md` §5 (Motivation Bank).
