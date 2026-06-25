# Installing career-data (the step to get right)

This is the closing step of [[Setup]] — and the one piece of platform reality that trips people up.

**The plugin runs in Cowork and Claude Code, but not in Chat — and skills are created in Chat.** Chat and Cowork share the same skill store, so a skill built in Chat is instantly available in Cowork. That's why setup, which you run in Cowork, finishes by handing the skill-creation step to Chat.

## In Cowork (the usual case)

At the end of setup the agent does **not** install `career-data` from Cowork. Cowork can't save a skill — if it tries, you'll see:

> `SKILL.md file must be in the top-level folder, not nested deeper.`

That error means the handoff was skipped. Instead, setup gives you a ready-to-paste prompt. Follow these four steps:

```
  ┌──────────────┐   ┌──────────────┐   ┌────────────────────┐   ┌──────────────┐
  │  ① COPY      │ → │  ② OPEN      │ → │  ③ TYPE            │ → │  ④ PASTE     │
  │  the prompt  │   │  Chat        │   │  /skill-creator    │   │  + press     │
  │  from setup  │   │  (not Cowork)│   │  (install it first)│   │  Enter ⏎     │
  └──────────────┘   └──────────────┘   └────────────────────┘   └──────────────┘
```

1. **Copy** the prompt setup produced.
2. **Open Chat** (not Cowork).
3. **Type `/skill-creator`** first — install it from Chat's skill list if you haven't. It's the Anthropic-provided skill that packages `career-data` correctly. Prepending it makes Chat behave reliably.
4. **Paste** the prompt after it and press Enter.

Once Chat confirms the skill is installed, return to Cowork — `career-data` is already available there (shared skill store). Every subsequent pipeline run reads your personal data from it.

### If setup didn't generate the prompt

If Cowork tried to save the skill directly (and you hit the top-level error) instead of handing you a prompt, ask Cowork:

> "I'm going to get help from another agent. Give me a prompt with all the relevant data so Chat can create the `career-data` skill properly — with the context that it belongs to this plugin."

Then paste that into Chat with `/skill-creator` in front, as above.

## In Claude Code

If you run setup in Claude Code instead, the agent writes `career-data` directly to `~/.claude/skills/career-data/` — no Chat handoff.

> A Code-only skill is invisible to Chat and Cowork. If you use both Code and the Desktop app, build it in Chat too, or the two copies will diverge. See [[Updating career-data|Updating-career-data]].

## More detail

Full detail lives in [`references/career-data-skill-handoff.md`](https://github.com/spinningrachel/career-engine/blob/main/references/career-data-skill-handoff.md) in the repo.
