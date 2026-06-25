# Cover Letter Prerequisites

The cover letter pipeline will not run without `Why I Want This Role` filled in the role's Notion row. This is a hard gate — the letter-writer never generates motivation on your behalf.

## What "good" looks like

Good content is specific: your actual reaction when you read the JD, what you noticed, what excited you, what connected to something you have done or want to do. A few sentences is enough.

**Examples that work:**
- "The thing that grabbed me was that they're building agentic SecOps — I spent two years marketing exactly this layer and I've been watching this space evolve."
- "I daydream about consumer campaigns. I've spent my whole career in B2B and I'm genuinely ready to apply what I know to products people actually want."

**Examples that are not enough:**
- "I think this role is a great fit."
- "I'm excited about this opportunity."
- "This company does interesting work."

## What happens when it's empty

- **New Application pipeline:** cover letter step is skipped; CV only is delivered; skip is logged.
- **Edit pipeline** with `Edit type = Letter` or `Both`: the role is excluded from the edit run with a log message.
- **`--write-letter` mode:** the letter-writer will ask you to provide this content before proceeding.
- **`--now` mode:** the pipeline asks you in chat before Step 5; if you decline, CV only is delivered.

**This field is set manually by you in Notion.** No pipeline agent ever writes to it.
