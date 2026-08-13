# Standalone Capabilities

The following capabilities run independently of the application pipeline and require no prior pipeline setup beyond installation.

---

## LinkedIn coach

Reviews and optimises your LinkedIn presence across five modes.

```
/career-engine:linkedin-coach
```

| Mode | What it covers |
|---|---|
| A — Full Profile Audit | Complete profile review against your target positioning or a specific role |
| B — Content Review | Analysis of existing posts for audience alignment and impact |
| C — Content Strategy | Sustainable 3x/week posting strategy built from your content pillars |
| D — Headline Optimisation | Headline-only focus; returns three rewrites with trade-off notes |
| E — Video Introduction | 30-second profile video script |

**Framework primacy:** the LinkedIn coach treats `03-framework.md` as the source of truth about your positioning. Recommendations strengthen the direction your framework describes, not the nearest open role.

The coach reads your profile from `${CAREER_DATA}/references/linkedin-profile.md` (a saved LinkedIn PDF export) if present, falls back to the LinkedIn MCP if connected, and asks you to paste sections if neither is available. Without a profile on file, recommendations are based on raw market signals rather than analysis of your actual profile.

---

## Personal brand

Builds or refreshes your personal brand using the Why You / Why Them / Why Now framework.

```
the triggers "build my personal brand" / "refresh my bio" / "help me with my positioning". The `personal-brand` skill exists and is invocable directly, but the registry routes these phrases through `career-coach` Option 3, which loads it
```

| Capability | What it produces |
|---|---|
| A — Brand Foundation | Positioning statement, one-line elevator version, three-word brand summary, and the "permission slip" (the specific experience that earns the right to speak on this topic) |
| B — Audience and Channel Map | Named audience segment with problem, platform map, and channel-specific tone guidance |
| C — Content Pillars and Cadence | Three to four content pillars with weekly cadence and post-type recommendations |
| D — Bio Library | Bios in four lengths (tweet, LinkedIn About, speaker deck, long-form) calibrated to each platform's norms |
| E — Brand Refresh | Gap analysis of your current presence against your framework, with a concrete refresh plan |

**Capability status:** personal brand is an early-stage capability. The skill produces well-structured strategic output, but the workflow has not been run through the same volume of iteration and regression hardening as the application pipeline. Outputs are substantively useful but may require more hands-on direction than the intake or new-application pipelines. See [[Capability Status|Capability-Status]].

**Coming:** dedicated pipelines for LinkedIn post drafting, blog content, and broader thought leadership — grounded in your content pillars and voice fingerprint, with the same fabrication rules and delivered-archive calibration as the application pipeline.

---

## Career coach

Provides conversational coaching on a role, a strategic framing question, or a fit assessment. No Notion writeback. No documents produced.

```
/career-engine --coach
```

The career coach also powers the intake pipeline (`--coach-skills`), where it runs in a structured mode: fetches JDs, scores priority, writes strategic properties to Notion. The `--coach` flag bypasses all of that and gives you a direct conversational response. See [[Intake]].

---

## Update references

Folds new career materials into your reference files — a new CV, a testimonial, a promotion, a completed project, or updated contact details.

```
/career-engine:update-refs
```

The agent reads the material you provide, classifies it against the reference map (`REFERENCES.md`), proposes specific additions or modifications, and applies them only after you approve each change. It never rewrites a reference without explicit approval.

> **Note:** Update references does not write application content and does not write to Notion.

---

## Plugin builder

Development partner for extending or maintaining this plugin. Reads `CLAUDE.md` and the plugin-builder skill before touching anything, enforces single-build architecture rules, and ends every session by running the QA agent and rebuilding the `.plugin` artifact.

```
/career-engine:plugin-builder
```

---

## Technical writer

Principal systems architect for technical documentation. Covers API docs, PRDs, specs, READMEs, runbooks, SOPs, tutorials, how-to guides, conceptual explanations, and prompt writing.

```
/career-engine:technical-writing
```

Three modes: Write (create from scratch), Edit (improve existing documentation), Review (evaluate against quality standards with verbatim findings).

## Also standalone

These are registered pipelines in their own right, triggered by phrase rather than flag. They do not touch the CV/cover-letter pipelines.

| Capability | Trigger | What it does |
|---|---|---|
| **Mind dump** | "mind dump" · "capture an idea" · "I have an idea to save" | Interviews you to surface and structure raw ideas, dedupes against the existing bank, and creates structured pages in the Notion idea bank. |
| **Content pipeline** | "draft my posts" · "run the content pipeline" · "batch my LinkedIn posts" | Selects a batch from the idea bank, runs the post writer and reviewer for each, and returns a review queue. Does not schedule or publish. |
| **LinkedIn post** | "write a LinkedIn post" · "draft a post" · "review this post" | Drafts a single post from one idea (format A/B/C) or reviews a draft you supply, graded against the post checklist. |
| **Freelance manager** | "create/update a Fiverr gig" · "write an Upwork proposal" · "respond to a freelance inquiry" | Drafts and revises Fiverr/Upwork listings and proposals. Browser automation — there is no native MCP for account management on either platform. |
| **Technical writer** | "write documentation" · "draft a README" · "create a PRD" · "write a runbook" | Documentation writing, editing, and review against the technical-writing doctrine. |
| **Update references** | "update my references" · "update refs" · "here's my updated CV" | Approval-gated updates to your `career-data` reference files. |
| **Plugin builder** | "help me work on the career-engine" · any request to modify the plugin | Plugin development assistant. Internal tooling. |
