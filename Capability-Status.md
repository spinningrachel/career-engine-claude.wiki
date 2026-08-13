# Capability Status

Not all pipelines have the same level of production hardening.

| Pipeline / capability | Status | Notes |
|---|---|---|
| [[Sourcing]] | Production | Runs against live job boards; scoring and deduplication tested across many runs |
| [[Setup]] | Production | Runs once; scaffolds `career-data`, collects config, and verifies dependencies before exit. |
| [[Prioritization]] | Production | Cheap JD-only triage ahead of intake; pinned to a small model. Optional — intake falls back to the `New` queue without it. |
| [[Intake]] | Production | Multi-step JD acquisition ladder; rendering-capable fallbacks; coach writeback tested |
| [[New Application|New-Application]] | Production | Every known failure mode from live runs has an explicit guard, verified by the QA agent on every build |
| [[Edit]] | Production | Edit pipeline mirrors new-application coverage; own regression history |
| [[Fast Track|Fast-Track]] | Production | Tested; fewer Notion integration points than the main pipeline |
| [[Localization]] | Production | Translation-only; no drafting or revision |
| [[Utility Modes|Utility-Modes]] (`--check`, `--review`, `--write-letter`, `--coach`, `--status`) | Production | Single-pass; no state management |
| Update references | Production | Approval-gated; conservative by design |
| LinkedIn coach | Early capability | Framework-grounded; profiles read from saved export or MCP; not yet run through the same regression volume as the application pipeline |
| Personal brand | Early capability | Skill produces structured strategic output but has not been through iterative hardening. Outputs require more hands-on direction. Treat as a strong starting framework rather than a finished deliverable. |
| Plugin builder | Internal tooling | Tested against the plugin's own change history |
| Mind dump | Early capability | Captures and structures ideas into the Notion idea bank; dedupes before writing. |
| Content pipeline | Early capability | Batch-drafts LinkedIn posts from the idea bank and returns a review queue; does not schedule or publish. |
| LinkedIn post writer / reviewer | Early capability | Drafts and grades single posts; usable standalone or from the content pipeline. |
| Freelance manager | Early capability | Fiverr and Upwork gig copy and proposals, via browser automation — no native MCP for account management. |
| Technical writer | Production | Doctrine-driven; used to produce this document |

**Early capability** means the skill exists, produces substantively useful output, and is safe to use — expect to provide more direction, correct more often, and iterate more manually than with the production pipelines. These are capabilities worth using, not capabilities to avoid.
