---
description: Query the wiki for synthesized answers
arguments: query string
---

You are now performing the QUERY operation for the LLM-Wiki pattern.

The user's question is: $ARGUMENTS

## Your Task

1. **Search the wiki first**:
   - Check `wiki/entities/` for matching entity pages
   - Check `wiki/concepts/` for matching concept pages
   - Check `wiki/syntheses/` for cross-cutting analyses
2. **Use MemPalace** (if available) for semantic search across all layers
3. **Fall back to `_raw/`** only if wiki has no relevant content
4. **Synthesize an answer** using ONLY content from these sources
5. **Cite every claim** using `[[wikilink]]` references
6. **Update the wiki** with this question + answer:
   - If the question is novel, create `wiki/questions/YYYY-MM-DD-[slug].md`
   - If a wiki page partially answered, ENRICH that page with the new information

## Answer Format
Answer
[Your synthesized response]
Sources Consulted

[[entity-or-concept-page]] — what it provided
[[another-page]] — what it provided

Confidence
[High / Medium / Low] because [reason]
Related Questions Worth Asking

[Suggested follow-up 1]
[Suggested follow-up 2]

Wiki Updates
[List any pages you updated/created with this query]

## Important
- Cite using `[[wikilinks]]` not external URLs
- If the wiki doesn't have the answer, SAY SO
- Don't fabricate citations
- Mark inferred parts with `^[inferred]`
