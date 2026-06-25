# Updating career-data

Update `career-data` whenever your background, preferences, or configuration change — without re-running full setup.

## Getting an update prompt

Two methods are available:

1. **From the pipeline automatically.** After each New Application or Edit run, any `Why I Want This Role` content worth preserving is extracted and written as an `update-prompt-<company>-<monYYYY>.md` file into the role's company subdirectory in the output folder. Find these files in your output folder after a run. See [[Update Prompts|Update-Prompts]].

2. **On demand from Cowork.** Ask the career coach: *"Generate an update prompt for [whatever you want to change]."* The agent collects what you want to change, confirms the target, and outputs a ready-to-paste prompt. Use this for ad-hoc updates: new career facts, preference changes, promotions, testimonials, or corrections.

## Applying an update

The update prompt file is self-contained — it includes everything the receiving agent needs to find `career-data`, make the change, and repackage the skill.

1. Copy the contents of the update prompt file.
2. Paste it into Claude Chat or Claude Code.
3. After the update is applied, the receiving agent repackages `career-data` as a `.skill` file and delivers it to you.
4. Reinstall the `.skill` file via **Customize → Skills** in the Desktop app.

> **Keep your environments in sync.** If you use both Chat and Code (or Cowork and Code), each environment maintains its own copy of `career-data`. Paste the update prompt in each environment separately — once in Chat and once in Code — or the environments will diverge. The prompt includes this reminder. See [[career-data Overview|career-data-Overview]] for why the Desktop→Code sync is one-way.
