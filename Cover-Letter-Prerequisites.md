# Cover Letter Prerequisites

**`Why I Want This Role` is never a run blocker — in any state.** A field that is empty is a normal input: the pipeline proceeds without ever stopping to ask you for answers. (Rows intaken before 2026-07-23 may still carry an old `[COACH PROMPTS]` block — treated as empty; the coaching-questions feature is retired, replaced by the Letter Outline the coach writes into the field at intake, which carries your reviewed Opener sentence and the paragraph plan.) The design goal is for career-data to carry more of every letter over time, so you contribute less per role, not more.

 The letter-writer's primary content source is the **Motivation Bank** — a running table of your own verbatim words, built up over time from prior `Why I Want This Role` entries — not the Notion field on its own. The pipeline always attempts a letter; a **Sufficiency Gate** inside the letter-writer decides, per role, whether it has enough real material (from `Why I Want This Role` when present, or role-matched Motivation Bank entries when it isn't) to write from. Only when neither source has anything usable does it skip the letter for that role — and even then, that's the letter-writer's call, never a pre-emptive check upstream.

## What "good" looks like

Good content is specific: your actual reaction when you read the JD, what you noticed, what excited you, what connected to something you have done or want to do. A few sentences is enough, and it doesn't have to be filled in for every single role — the Motivation Bank fills the gap for roles where you haven't written anything.

**Examples that work:**
- "The thing that grabbed me was that they're building agentic SecOps — I spent two years marketing exactly this layer and I've been watching this space evolve."
- "I daydream about consumer campaigns. I've spent my whole career in B2B and I'm genuinely ready to apply what I know to products people actually want."

**Examples that are not enough:**
- "I think this role is a great fit."
- "I'm excited about this opportunity."
- "This company does interesting work."

## What happens when `Why I Want This Role` is empty

The letter-writer still runs. It writes from your role-matched Motivation Bank entries, your framework file, and your delivered letters — your motivation and emotion as already expressed anywhere are sanctioned sources, reused only where genuinely true for the new role. Only if none of those has usable material does it skip the letter for that role (CV only delivered, skip logged with the writer's own reason).

- **New Application pipeline:** letter-writer always runs; CV-only delivery only happens on an actual Sufficiency Gate skip.
- **Edit pipeline** with `Edit type = Letter` or `Both`: same — the letter-writer decides write-or-skip; the role is not pre-excluded for an empty field.
- **`--write-letter` mode / `--now` mode:** same Sufficiency Gate applies; you're only prompted if the writer genuinely has nothing to work with.

**This field is set manually by you in Notion; no pipeline agent ever writes to it.** The Motivation Bank, by contrast, is grown automatically — the pipeline promotes durable, well-written `Why I Want This Role` content into it after a role completes, so future roles with no notes of their own still draw on your real voice.
