# Running Sessions in Parallel

You can start a second session of the same pipeline (orchestrator, intake, edit, or prioritization) while the first is still working. Each session claims the roles it picked, and later sessions skip them.

## Setup (once)

Add a **select** property named `Agent Status` to your Notion database with two options: `No Status` and `In Progress`. New trackers made from the setup CSV already have it. It is optional: without it, pipelines behave as before and print a one-line notice that parallel runs may pick the same roles.

## How to use it

1. Start the first session.
2. **Wait for the line "Queue claimed (N roles) — safe to start another session."** That means its roles are marked `In Progress`.
3. Start the second session. It skips every `In Progress` role and picks its own from the rest, and reports how many it skipped.

Starting the second session before that line appears can make both sessions pick the same roles.

## When the claim clears

- The pipeline clears `Agent Status` in the same write that advances each role's Status. Flagged deliveries clear it too.
- Roles a run claimed but never finished (interrupted run, skipped role) are cleared at the run's wrap-up.
- A claim whose page has not been edited for about 3 hours is treated as stale and picked up again.
- If a session crashes and Notion does not expose last-edited time, set the stuck role's `Agent Status` back to `No Status` by hand.

Pipelines never touch a claim another session wrote.
