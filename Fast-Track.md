# Fast Track

Runs the full per-role pipeline on a single role without a Notion row. Pass a URL or JD text directly. The pipeline requires `Role emphasis`, `Keywords`, and `Strategy` inline — the career coach does not run in fast-track mode.

```
/career-engine --now <url or JD text>
```

The pipeline asks for `Why I Want This Role` content in chat before the letter step; if you skip or decline, the letter-writer's Sufficiency Gate falls back to your role-matched Motivation Bank entries rather than skipping outright — CV-only delivery only happens if neither source has usable material (see [[Cover Letter Prerequisites|Cover-Letter-Prerequisites]]). Fast track never reads from or writes to Notion. Output files go to your configured output folder.

> **Note:** Hebrew output is not supported in fast-track mode. No Notion row exists, so the `Languages` property cannot be read. Add the role to Notion and run the standard pipeline if Hebrew files are required.
