---
name: reference-archive-search
description: Use when implementing or designing UI/UX for the AI-integrated note-taking app and GUI references must be found from . without loading the full reference corpus. Guides Codex to use terminal search, inspect only relevant change.md files, and open only final candidate images.
---

# Reference Archive Search

Find relevant GUI reference bundles with terminal search while avoiding context bloat.

## Rules

- Do not read all `references/*/*/change.md`.
- Do not load the full corpus into context.
- Start with `rg` against `references/_manifest.jsonl` if it exists.
- If no manifest exists, search `references/_index.md` first.
- Search targeted `change.md` files only when index results are insufficient.
- Open images only after narrowing to the final 1-3 references.
- Prefer `rg`, `find`, `sed`, and `ls` over broad file loading.
- Extract implementation patterns, not source-app clone details.

## Workflow

1. Extract 3-8 implementation keywords from the task.
   Examples: `pen color`, `popover`, `assistant sidebar`, `stt`, `page jump`, `search results`.

2. Search the lightweight index.

```bash
rg -n -i "keyword-one|keyword-two|pattern-name" references/_manifest.jsonl references/_index.md
```

3. If needed, search reference bodies narrowly.

```bash
rg -n -i "keyword-one|keyword-two" references/*/*/change.md
```

4. Select at most 8 candidate bundles.

5. Read only these sections from candidate `change.md` files:
   - `# Reference type`
   - `# Interpreted intent`
   - `# Trigger or focus`
   - `# Before or reference state`
   - `# After state or design value`
   - `# Main captured value`
   - `# Reusable interaction or design pattern`
   - `# Target product relevance`
   - `# Important UI elements`
   - `# Tags`

6. Open images only for the final 1-3 references.
   - Transition reference: `before.png`, `after.png`
   - Design reference: `reference.png`

7. Before coding, summarize the reusable UI/UX pattern in a few lines.

## Extract From Each `change.md`

For each selected reference, extract only:

- `path`: reference bundle path
- `type`: transition or design
- `intent`: why this reference matters for the current implementation
- `trigger_or_focus`: user action for transitions, layout focus for designs
- `state_or_structure`: before/after state change or static layout structure
- `reusable_pattern`: abstracted UI/UX pattern to reuse, not source-app cloning
- `implementation_cues`: concrete UI details that affect implementation
- `product_relevance`: target app feature area this supports

## Output

When this skill is used, mention only:

- consulted reference paths
- extracted reusable patterns
- implementation decisions influenced by them

Do not dump full `change.md` content unless explicitly requested.
