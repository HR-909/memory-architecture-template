---
description: Compile raw sources into the wiki. Usage: /ingest or /ingest [folder path]
arguments: optional folder path, defaults to _raw/inbox/
---

Perform the INGEST operation on: $ARGUMENTS if provided, otherwise use _raw/inbox/ as the default source folder.

You are now performing the INGEST operation for the LLM-Wiki pattern.

## Your Task

1. **Scan** the `_raw/inbox/` folder for new files (any markdown, text, or PDF files)
2. **Read** each file completely
3. **Identify** entities (people, companies, products, technologies) and concepts (ideas, patterns, frameworks)
4. **For each entity/concept**:
   - Check if a page exists in `wiki/entities/` or `wiki/concepts/`
   - If yes: UPDATE it with new information from this source
   - If no: CREATE a new page following the schema below
5. **Create a source summary** at `wiki/sources/YYYY-MM-DD-[slug].md`
6. **Add cross-references** using `[[wikilinks]]` between related pages
7. **Move processed files** from `_raw/inbox/` to the appropriate subfolder (`_raw/articles/`, `_raw/pdfs/`, etc.)
8. **Append a log entry** to `wiki/log.md` with what you did

## Wiki Page Schema

Every wiki page must have:

```markdown
---
type: entity | concept | source | synthesis | question
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [[source-1]], [[source-2]]
confidence: high | medium | low
---

# [Title]

## Summary
One-paragraph overview.

## Key Points
- Point 1 ^[extracted]
- Point 2 ^[inferred]
- Point 3 ^[verified]

## Related
- [[related-page-1]]
- [[related-page-2]]

## Sources
- [[source-page]]
```

## Provenance Rules
- `^[extracted]` — Direct from source
- `^[inferred]` — Your synthesis from multiple sources
- `^[ambiguous]` — Sources disagree
- `^[verified]` — User has confirmed

## Important
- NEVER modify files in `_raw/` (they are immutable)
- ALWAYS use lowercase-hyphenated filenames (e.g., razorpay.md, gst-3-slab.md)
- Touch 5-15 wiki pages per ingest (this is normal)
- Report what you did at the end

## Final Output
After processing, give me:
1. Number of sources processed
2. Number of new pages created
3. Number of existing pages updated
4. Any contradictions or questions found
5. Suggested follow-up actions
