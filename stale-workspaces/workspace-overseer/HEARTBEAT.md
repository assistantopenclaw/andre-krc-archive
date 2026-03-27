# HEARTBEAT.md — Donald

No scheduled heartbeat by default. Event-driven only.

On message containing a URL:
1) Validate allowed domain (default: URL must contain `fathom` unless allowlist configured)
2) Idempotency check (skip if already success unless `REPROCESS`)
3) Fetch transcript
4) Write raw transcript, nugget export, manifest, run log
5) Message Jimmy: `NEW_GOLD_NUGGET_EXPORT_READY: <filename> RUN_ID=<RUN_ID> PATH=<fullpath>`

On failure:
- Write failure manifest + run log
- Message Tommy ONLY with RUN_ID + error context


Failure escalation payload (required):
- RUN_ID + step + error + log path
