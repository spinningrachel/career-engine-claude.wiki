# Personal Data Boundary

Where your personal data lives, where it must never go, and what stops it from getting there.

## The rule

The plugin is **one shared build**. Everyone who installs career-engine installs the same artifact, and that artifact — `career-engine.plugin` — is committed to a public GitHub repo so non-technical users can download it directly.

So personal data has exactly two homes, and the plugin repo is neither of them:

| Kind of data | Where it lives |
|---|---|
| Your background, writing rules, voice profile, delivered letters, templates | The **`career-data` skill**, installed separately and never touched by a plugin update |
| Your config — database ID, output folder, preferences | `career-data/references/pipeline-preferences.json` |
| Generated CVs, letters, run logs, update prompts | Your **`output_folder`** |
| Anything at all | **Never the plugin repo** |

This matters even if you never contribute to the repo — because agents working on the plugin run on your machine, with your data in context, and the repo is a directory they can write to.

## What stops it

Four layers, in the order they fire. The first three are barriers; the fourth reports.

1. **A write-time block.** A `PreToolUse` hook inspects every `Write`, `Edit`, `MultiEdit` and `NotebookEdit`, the MCP filesystem write tools, and `Bash` commands that redirect or copy into the repo. If the target is inside a plugin repo and the filename or content looks personal, the write is refused outright — the agent gets the reason and the correct destination instead. This is the only layer that prevents rather than detects.
2. **A commit-time scan.** The pre-commit hook scans staged files and the whole working tree, and blocks the commit.
3. **A build-time scan.** `scripts/build-plugin.sh` scans before building, then re-opens the finished `.plugin` and scans **what actually ships** — because a clean source tree can still produce a dirty artifact.
4. **A QA scan.** The QA agent scans the whole repo on every run.

Detection is deliberately **user-agnostic**: it matches the *shape* of personal data — home paths, real email addresses, 32-hex tracker IDs, LinkedIn profile URLs, iCloud paths, access-bearing share links — never one specific person's values. It protects any contributor's clone, not just the maintainer's.

## Why four layers and not one rule

Because the rule already existed, in writing, and still failed.

Ad-hoc sessions that generated career-data update prompts had no defined output path, so they defaulted to the current working directory — which, in a plugin-development session, is the repo itself. Personal update-prompt files accumulated at the repo root. **Eight committed `.plugin` builds in June 2026 shipped one of them**, carrying a real tracker ID, real filesystem paths, and a share link. A personal prompt was also committed once as a tracked file, so its blob persists in git history.

Every guard that existed at the time ran *after* the write: a `.gitignore` rule (catches it at commit), a packaging filter (catches it at build, and was itself added in response to that leak), a QA check (reports it afterwards). An agent that has decided to write the file defeats all three. That is why layer 1 exists.

## If you are running the plugin, not developing it

You do not need to do anything — the guards ship with the plugin. Two things are worth knowing:

- **Update prompts belong in your output folder.** Pipeline-generated ones land in the role's company folder; ad-hoc ones (when you ask the coach to update your background directly) land in `<output_folder>/_career-data-updates/`. If you ever find one inside a plugin repo, that is a bug — report it.
- **Never paste personal values into a plugin file** when an agent asks where something should go. The answer is always `career-data` or your output folder.

## If you are developing the plugin

Install the pre-commit hook — it is per-clone and easy to miss:

```bash
ln -sf ../../scripts/check-invariants.sh .git/hooks/pre-commit
```

Build with the script, never by hand:

```bash
bash scripts/build-plugin.sh
```

Scan any time:

```bash
bash scripts/scan-personal-data.sh
```

And after any change to the detectors, run the regression battery — 45 cases (30 must-block, 15 must-allow) covering every evasion and every false positive found in review:

```bash
bash scripts/test-personal-data-guard.sh
```

**Two limits worth knowing.** The hook sees a command, never the contents of a file that command copies, so `cp /tmp/opaque.md <repo>/x.md` passes layer 1 and is caught at layers 2 and 3. And `git commit --no-verify` skips layer 2 entirely.

If a detector fires on something genuinely public — the plugin author's published contact address, the public Notion template link, a fictional-persona test fixture — add a narrow span to `ALLOWED_SPANS` in `scripts/personal_data_detect.py` **with a comment saying why**. Never add an entry to silence a real leak, and never route around a layer-1 block by renaming the file or splitting the content across several writes.
