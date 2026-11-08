# Run Records and Cleanup

Applications are stored as before. This page covers what happens when a run finishes.

## The agent-data folder

One flat folder (no subdirectories), by default `agent-data` next to your output folder (`agent_data_folder` in the config). It holds the run's reports and, if you chose a workbook, the log.

## The run log

Chosen at setup (`run_records.destination`):

| Choice | What you get |
|---|---|
| `workbook` | An Excel file in `agent-data` with two sheets: **Runs** (one row per run) and **Applications** (one row per role). |
| `notion` | The same two tables as a Notion database you create (`run_records.notion_database_id`). Properties only. |
| `none` | No log. Reports are still filed. |

**Schema mode** (`run_records.schema_mode`): `default` uses the columns in `references/run-log-schema.md`. `flexible` makes your own workbook or database the schema: before every write the agent reads your live columns, maps what it knows onto them, leaves the rest blank, and never adds, renames, or deletes a column.

## Cleanup

After the reports are filed and the log write is read back, the run deletes its scratch: `_pipeline` folders, `state.json`, `halted-roles.json`, verification and manifest files, and every file in a role folder that is not a `.docx` (the CV and cover letter markdown copies). Intake deletes its `_intake_pipeline` folder the same way. An interrupted run, or one where a precondition failed, deletes nothing and says why.
