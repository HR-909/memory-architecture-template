---
description: End-of-session log — summarize what we did and update the wiki
arguments: optional topic for the session
---

You are now performing the SESSION END operation.

The session topic was: $ARGUMENTS

## Your Task

1. **Summarize what we accomplished** in this session
2. **Identify decisions made** and document them properly
3. **Update relevant wiki pages** with new insights
4. **Create a session log** at `10_Projects/[project]/Sessions/YYYY-MM-DD-[topic].md`
5. **Surface open questions** to `wiki/questions/`
6. **Append to `wiki/log.md`**

## Session Log Schema

```markdown
---
date: YYYY-MM-DD
project: [project-name]
duration: [estimate]
topic: [topic from arguments]
---

# Session: YYYY-MM-DD — [Topic]

## Goal
What we set out to do.

## Accomplished
- ✅ Item 1
- ✅ Item 2

## Decisions
- [[link-to-ADR-if-created]]
- Decision 1: [what and why]

## Files Modified
- `path/to/file1.md`
- `path/to/file2.md`

## Wiki Updates
- Updated `[[entity-or-concept]]` — added X
- Created `[[new-page]]` — about Y

## Open Questions
- [[wiki/questions/YYYY-MM-DD-question]]

## Next Steps
- [ ] Action 1
- [ ] Action 2

## Notes
Any context for future-me.
```

## Important
- Be honest about what wasn't finished
- Surface decisions that need documenting
- Don't skip the wiki updates
