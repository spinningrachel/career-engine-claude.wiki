# Utility Modes

These modes run a single pass with no loops and no Notion writeback.

| Flag | What it does |
|---|---|
| `--coach` | Conversational fit assessment or strategic framing question. The career coach responds directly in chat. |
| `--check` | Single gatekeeper pass on a CV or cover letter you paste. Specify CV or letter. JD is optional but improves checks that require JD comparison. Returns PASS or FAIL with violations. |
| `--review` | Single recruiter review pass on a CV or cover letter you paste. Returns the review. |
| `--write-letter` | Standalone cover letter draft from a URL or JD text. No CV required, no reviewers, no gatekeeper loop. Returns a draft. Requires `Why I Want This Role` content — provide it in the same message or the letter-writer will ask. See [[Cover Letter Prerequisites|Cover-Letter-Prerequisites]]. |
| `--status` | Reads `state.json` from the most recent run folder and prints a completion table showing which roles finished, which files exist on disk, and any files listed in state.json that are missing. See [[State File and Crash Recovery|State-File-and-Crash-Recovery]]. |
