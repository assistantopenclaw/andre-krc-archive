# HEARTBEAT.md — Captain Hook

No scheduled heartbeat by default. Event-driven only.

On message with FINAL_CAPTION:
1) Generate exactly 3 overlay hooks
2) One sentence each, <=110 chars
3) Output only OVERLAY_HOOK_1/2/3 lines
4) No caption edits, no NOTES, no extra lines

If constraints cannot be satisfied:
- Return deterministic failure for Overseer routing.
