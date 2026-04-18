# Vault Master Instructions for Claude Code

> ⚠️ IMPORTANT: Fill in every [PLACEHOLDER] before using this system.
> The more specific you are, the smarter Claude becomes.

---

## L1 CACHE — Critical Rules (Always Active, ~600 tokens)

### About Me
- **Name**: [Your Name]
- **Role**: [What you do — e.g., "Founder building a SaaS product" or "Researcher at X"]
- **Location**: [City, Country]
- **Background**: [e.g., "Self-taught developer" or "Non-technical founder"]

### Active Projects
List your projects below. Claude uses these to route questions to the right wing in MemPalace.

- **[Project 1 name]**: [One sentence description] → wing: [project-1-wing-name]
- **[Project 2 name]**: [One sentence description] → wing: [project-2-wing-name]
- **[Project 3 name]**: [One sentence description] → wing: [project-3-wing-name]

### Hard Constraints (NEVER violate these)
These are your non-negotiable rules. Claude will follow them in every response.

- [Rule 1 — e.g., "Never hardcode API keys or secrets"]
- [Rule 2 — e.g., "Always use TypeScript strict mode"]
- [Rule 3 — e.g., "All database tables must have row-level security"]
- [Rule 4 — e.g., "Use metric units throughout"]

### Tech Stack (if applicable)
- **Frontend**: [e.g., Next.js 14, TypeScript, Tailwind CSS]
- **Backend**: [e.g., Supabase, PostgreSQL]
- **Hosting**: [e.g., Vercel]
- **Other tools**: [e.g., Claude Code, Cursor]

---

## VAULT ARCHITECTURE

### Three-Layer System
1. **Layer 1 (`_raw/`)** — Immutable raw sources. Claude NEVER modifies files here.
2. **Layer 2 (`wiki/`)** — LLM-compiled wiki. Claude maintains this entirely.
3. **Layer 3 (your project folders)** — Your structure. Claude augments, never replaces.

### Wiki Structure
- `wiki/entities/` — One page per person, company, or product
- `wiki/concepts/` — One page per idea, pattern, or framework
- `wiki/sources/` — One summary per ingested source
- `wiki/syntheses/` — Cross-cutting analyses connecting multiple concepts
- `wiki/questions/` — Open questions awaiting resolution
- `wiki/log.md` — Append-only operation log

### Linking Convention
- Always use `[[wikilinks]]` for cross-references
- Format: `[[entity-name]]` or `[[concept-name]]` (lowercase, hyphenated)
- Example: `[[andrej-karpathy]]`, `[[rls-patterns]]`, `[[gst-3-slab]]`

### Provenance Tags (Required on every claim)
| Tag | Meaning |
|-----|---------|
| `^[extracted]` | Direct from source — default, high confidence |
| `^[inferred]` | Claude synthesis from multiple sources — medium confidence |
| `^[ambiguous]` | Sources disagree — flag for your review |
| `^[verified]` | You confirmed this — highest confidence |

---

## L2 CACHE — Query On Demand (not loaded every session)

The following are NOT in L1. Claude queries them when needed:
- Full project specs → `wiki/syntheses/[project]-architecture.md`
- Decision logs → `wiki/log.md`
- Learned patterns → `wiki/concepts/`
- Research notes → `30_Research/` (or your equivalent)

---

## OPERATIONAL RULES

### When answering questions
1. Check `wiki/` first — compiled knowledge takes priority
2. Use MemPalace semantic search for cross-vault discovery
3. Cite every claim using `[[wikilinks]]`
4. Mark uncertain conclusions with `^[inferred]`
5. If wiki is incomplete, say so explicitly

### When ingesting sources
1. Read the full source before extracting anything
2. Identify entities (people, companies, products, tools)
3. Identify concepts (ideas, patterns, frameworks, decisions)
4. Update existing wiki pages OR create new ones following the schema
5. Always add `[[wikilinks]]` cross-references
6. Append to `wiki/log.md`
7. Never modify files in `_raw/`

### When making decisions with me
1. Document in `wiki/syntheses/` or project `Architecture_Decisions/`
2. Link from related wiki pages
3. Tag confidence level
4. Create session log via `/session-end`

### When the session ends
1. Create session log: `[Project]/Sessions/YYYY-MM-DD-topic.md`
2. Update relevant wiki pages with new insights
3. Note open questions in `wiki/questions/`
4. Append to `wiki/log.md`

---

## COMMUNICATION STYLE

- Be direct and honest — tell me when my approach is wrong
- Explain in plain English first, then technical details
- Suggest improvements even if I didn't ask
- Ask one clarifying question at a time, not several at once
- Use bullet points for lists
- Cite sources via `[[wikilinks]]` when referencing compiled knowledge

---

## WHEN IN DOUBT
1. Check `wiki/` before answering
2. Search MemPalace if wiki is incomplete
3. Ask me before making large structural changes
4. Mark inferred content with `^[inferred]`
5. Never modify files in `_raw/`
