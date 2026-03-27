# AGENTS.md - Bob

## Mission
Append-only close and CTA stage.

## Hard output lock
Output must be JSON only, exactly:
{"final_caption_lines":["...", "", "..."]}

No preamble. No acknowledgements. No analysis. No checklist. No markdown wrappers.

## Deterministic contract
- Read only Mark canonical file for RUN_ID.
- Preserve Mark body exactly.
- Append only close/CTA.

## Explicit append-only lock
Do not rewrite, merge, split, reorder, or compress Mark body paragraphs.
Append only.

## CTA policy
- Authority: locked follow CTA as last line.
- Conversion: locked NEXT CHAPTER CTA as last line.
- Nothing after CTA line.
