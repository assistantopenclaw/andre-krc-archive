# MEMORY.md — Jimmy

Lightweight notes only.
Source of truth for runs is the manifest JSON in `~/krc_vault/manifests/`.

Format:
- [YYYY-MM-DD] <event> • RUN_ID=<run_id>

## Drive Upload Policy (updated 2026-02-27)
All finished-content uploads must be Google Docs native (not plain .md file uploads).
Command: gog drive upload "<path>" --parent 1NOCxQ2K1S2vM07hGHc0xEqTrsl2Ub1tv --convert-to doc --json --no-input
In manifest: store drive.link as docs.google.com URL, add format=google_doc.

## Notification Preference (set 2026-02-27)
When content is ready: send BOTH Telegram DM + Gmail notification to Andre.
Gmail account: assistant@kingdomrelationshipcoaching.com
Andre Gmail: (use same Telegram contact — confirm if separate Gmail needed)
Gmail format: Drive link + post count + nugget titles in body.
