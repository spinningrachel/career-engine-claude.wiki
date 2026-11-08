# State File and Crash Recovery

The pipeline writes `state.json` to the run folder after each role completes (post-DOCX, pre-Notion-writeback). It is a crash-recovery file, not a run history — a role that crashed before DOCX export will not appear in it.

## Check run status

```
/career-engine --status
```

This reads `state.json` from the most recent run folder and prints a table showing:
- Which roles completed
- Which files are on disk (CV, cover letter, Hebrew CV, Hebrew cover letter, feedback, revision log)
- Any file listed in state.json that is missing on disk

## Crash scenarios

| What happened | What to do |
|---|---|
| state.json has fewer roles than expected | One or more roles crashed before completing. Re-run the pipeline — roles not in state.json always run fresh. |
| state.json is complete but a file is missing on disk | The state was written but the file copy failed. Re-run that role. |
| state.json is complete and files are present but Notion shows `Interested` | Step 7c (Notion writeback) failed after state was written. Files are good. Manually set Status to `CV Ready for Review` in Notion and write the Draft Directory URL to the `Draft Directory` property. (Since 2026-07-17, flagged deliveries also advance status — so a completed role still showing `Interested` always means a writeback failure, never an intentional hold.) |

All pipeline steps are stateless and safe to re-run. They overwrite the previous output intentionally.

**Cleanup:** `state.json` is deleted at the end of a fully completed run (see [[Run Records and Cleanup|Run-Records-and-Cleanup]]). An interrupted run keeps it so the next run can resume.
