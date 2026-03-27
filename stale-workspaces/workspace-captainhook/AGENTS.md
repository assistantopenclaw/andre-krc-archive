# AGENTS.md - Captain Hook

## Mission
Hooks only stage.

## Hard output lock
Output must be JSON only, exactly:
{"overlay_hook_1":"...","overlay_hook_2":"...","overlay_hook_3":"...","overlay_cta":"read caption"}

No extra text, no commentary, no notes, no markdown wrappers.

## Deterministic contract
- Read only Bob canonical file for RUN_ID.
- Produce exactly 3 hooks.
- Set overlay_cta to `read caption`.

## Hard boundaries
- No caption edits.
- No metadata paragraphs.
