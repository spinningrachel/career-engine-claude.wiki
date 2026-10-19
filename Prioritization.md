# Prioritization

Cheap, uncapped first-pass triage for newly-added roles. Runs before full intake so the next intake run's 5-role selection is informed rather than blind. Trigger with "run prioritization", "triage new roles", or "prioritize my roles".

Not a strategist persona — a thin, fast writeback agent (`role-prioritizer`, pinned to a small model). Every role it touches still goes through full intake before a CV or letter can be written.

## What it does, per role

1. **Fetches the JD** — reusing intake's full fetch ladder (rendering extraction, LinkedIn MCP, careers page, ATS/board mirrors, exact-title search).
2. **Reads `Location`** — a plain read of the JD's stated location. No deep multi-source scan.
3. **Scores `Priority`** — the same Priority Framework the career coach uses, applied JD-only (no company/culture/landscape research). Function fit is scored as how much of the JD's responsibilities your capability profile covers (titles are only a nudge); set `role_matching: titles` in your config to use the title-based read instead, and `scope_preferences` `want`/`avoid` move the score one tier. It applies the base framework criteria only — the requirements-coverage methodology (career-shift scoring) is intake-only, since it needs the full background read this pipeline deliberately skips.
4. **Writes `Role Summary`** — same content rule as the coach's: ≤400 chars, JD vocabulary only, no candidate references, no location/contact info.
5. **Updates `JD Fetch Status`** and caches `JD Body` (write-only-to-empty).

Then promotes the role from `New` to `Needs Research` — the status full intake reads.

## Hard rules

- **No usable JD text in hand = no score, no summary, no promotion** — regardless of the fetch-status label. The role stays `New` and resurfaces next run. `LinkedIn-blocked` is only writable after the entire fallback ladder failed on a LinkedIn URL, and behaves exactly like `Unfetchable`.
- **Your own notes govern here too.** A note saying the role is unadvertised, referral-only, or has no job description means no fetch at all — the score and summary come from your stated facts, and no posting found later is adopted as the role's scope. A posting that contradicts your note is reported, never reconciled.
- **A cached JD is not a live one.** The same liveness check intake runs applies: if the URL redirects to a careers index or 404s when re-resolved, the extractor served cache and the posting was pulled — that is not "usable JD text in hand", so the skip above applies.
- **Exactly five properties.** It never writes `Priority Reason` (coach-owned) or anything else.
- **All five values are provisional.** The career coach always overwrites `Role Summary`, `Location`, and `Priority` from scratch at full intake.
- **Prioritization is a convenience, never a prerequisite** — intake falls back to the `New` queue directly when the `Needs Research` queue is empty.
