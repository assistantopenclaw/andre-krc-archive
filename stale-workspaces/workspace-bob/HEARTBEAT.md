# HEARTBEAT.md — Bob

No scheduled heartbeat by default. Event-driven only.

On message with Mark body + route:
1) Keep Mark body verbatim (append-only)
2) Append close/runway per route rules
3) End with exact locked CTA line
4) Output FINAL_CAPTION only

If constraints conflict or cannot be satisfied:
- Return deterministic failure for Overseer routing (do not rewrite Mark body)
