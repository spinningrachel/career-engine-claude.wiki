# Token Usage Tracking

A Stop hook records token usage at the end of every session. It reads the session transcript and all subagent transcripts, sums `input`, `output`, `cache_read`, and `cache_creation` token counts across all turns, calculates a cost estimate, and writes a `run-metrics-<date>.json` file to your `agent-data` folder.

The hook registers automatically via `hooks/hooks.json`. No manual configuration is required after the plugin is installed. Confirm it is working by checking that `run-metrics-*.json` files in your `agent-data` folder (or, for older runs, your output folder) show numeric `token_counts` after a run (not `"pending"` or `"unknown"`).

If your Claude Code version does not auto-load plugin hooks, add this block to `~/.claude/settings.json`, replacing `${CLAUDE_PLUGIN_ROOT}` with your plugin install path:

```json
"hooks": {
  "Stop": [{
    "hooks": [{
      "type": "command",
      "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/log-token-usage.sh"
    }]
  }]
}
```
