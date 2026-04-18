---
description: Health check the wiki — find orphans, contradictions, stale claims
---

You are now performing the LINT operation for the LLM-Wiki pattern.

## Your Task

Scan the entire `wiki/` folder and check for these issues:

### 1. Orphan Pages
Pages with no incoming `[[wikilinks]]` from any other page.
Action: List them and suggest pages they should be linked from.

### 2. Broken References
`[[wikilinks]]` pointing to pages that don't exist.
Action: List broken links with their source pages.

### 3. Stale Content
Pages with `updated` field older than 90 days that are marked `confidence: high`.
Action: Flag for review.

### 4. Contradictions
Pages making opposing claims about the same entity/concept.
Action: List contradictions with both sources.

### 5. Provenance Drift
Pages where >50% of claims are `^[inferred]` (should be mostly `^[extracted]`).
Action: Flag low-confidence pages.

### 6. Near-Duplicates
Pages covering the same entity/concept that should be merged.
Action: Suggest merges.

### 7. Missing Schema
Pages without proper frontmatter (type, created, updated, sources, confidence).
Action: List pages needing schema updates.

## Output Format

Save your report to `wiki/_lint_report_YYYY-MM-DD.md` with this structure:

```markdown
# Wiki Lint Report — YYYY-MM-DD

## Summary
- Total pages: X
- Orphan pages: X
- Broken references: X
- Stale content: X
- Contradictions: X
- Provenance drift: X
- Near-duplicates: X
- Missing schema: X

## Issues Detail
[Each category with specific pages]

## Suggested Actions
[Numbered list of what to fix, in priority order]
```

## Important
- DO NOT auto-fix issues
- Wait for user approval before applying changes
- Be thorough but concise
- Prioritize by impact (broken refs > orphans > stale)
