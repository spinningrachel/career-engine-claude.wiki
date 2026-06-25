# Edit

Refines existing CV and cover letter outputs for roles with Status `Needs editing`. Reads the existing DOCX files, runs the relevant pipeline stages again based on the `Edit type` property (`CV`, `Letter`, or `Both`), and saves revised files to a new dated folder.

```
/career-engine --edit
```

## Prerequisites

- `Edit type` property must be set in the role's Notion row (`CV`, `Letter`, or `Both`)
- For letter edits (`Letter` or `Both`): `Why I Want This Role` must be populated
- The role must have been processed by the [[New Application|New-Application]] pipeline first

## Edit notes

When `Why I Want This Role` references specific property values as content sources, the edit pipeline passes those values verbatim to the letter-writer — never paraphrased or distilled.

> **Note:** The Edit pipeline never starts from scratch. It works only with roles that have existing Notion rows and output files. If strategic properties are missing, the role is excluded with a "run intake first" message.
