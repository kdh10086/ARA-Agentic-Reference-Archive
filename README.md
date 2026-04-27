# ARA: Agentic Reference Archive

An agent-driven workflow for turning source materials into structured, searchable reference archives.

ARA is designed for workflows where a human collects rough source material, ChatGPT turns it into a clearer handoff prompt, and Codex stores the result as a consistent archive bundle.

The current default use case is a GUI reference archive built from screenshots, but the pattern can be adapted to other reference-heavy domains.

## What This Solves

Raw screenshots and short notes are easy to collect but hard to reuse during implementation. ARA turns them into small, searchable reference bundles with:

- canonical file names
- structured `change.md` descriptions
- a searchable `_index.md`
- resumable ingestion state
- clear separation between collection, interpretation, and archival

## Repository Shape

```text
reference_archive/
  ChatGPT_Project_Source/
    GUI-Reference-Prompt-Generation-Guidelines.txt
  AGENTS.md
  README.md
  reference-archive-search/
    SKILL.md
  references/
    _index.md
    _ingestion_state.md
    {category}/
      {reference-name}/
        change.md
        before.png
        after.png
  templates/
    change.template.md
```

For static design references, the bundle uses `reference.png` instead of `before.png` and `after.png`.

## Initial Setup Workflow

1. Give Codex the archive-building skill or setup instructions.
2. Tell Codex what app or product you are building and what the archive will be used for.
3. Ask Codex to adapt the archive rules for that product by updating files such as `AGENTS.md`, `references/_index.md`, and `references/_ingestion_state.md`.
4. Create a ChatGPT Project for prompt preparation.
5. Add the project instructions from `ChatGPT_Project_Source/GUI-Reference-Prompt-Generation-Guidelines.txt`.
6. Collect the raw screenshots or other source materials.

This separates product-specific archive policy from the later ingestion loop.

## Ingestion Workflow

1. Prepare a source item:
   - transition reference: before screenshot, after screenshot, and a rough short note
   - design reference: one screenshot and a rough short note
2. Send the screenshot set and rough note to the ChatGPT Project.
3. ChatGPT reads the image context and rough note, then writes a more formal Codex handoff prompt.
4. Send that handoff prompt plus the original screenshot files to Codex.
5. Codex classifies the item, chooses the category/name, writes the bundle, updates `_index.md`, and updates `_ingestion_state.md`.
6. Repeat one reference at a time.

The key idea is that ChatGPT prepares the human-facing rough input into a precise instruction, while Codex performs the filesystem-safe archival work.

## Reference Types

### Transition Reference

Use this when two screenshots represent a state change.

Required files:

- `before.png`
- `after.png`
- `change.md`

The archive should capture the trigger, before state, after state, and reusable interaction pattern.

### Design Reference

Use this when one screenshot captures layout, hierarchy, visual structure, or component organization.

Required files:

- `reference.png`
- `change.md`

The archive should capture the static structure, design value, and reusable layout pattern.

## Context-Efficient Use

When using the archive during development, do not load the full corpus. Search first, then inspect only the relevant bundles.

Recommended lookup flow:

```bash
rg -n -i "keyword-one|keyword-two|pattern-name" references/_index.md references/*/*/change.md
```

Then read only the most relevant `change.md` files and open images only for final candidates.

For Codex, keep search/usage rules in a separate installed skill so the archive directory can remain mostly data-only.

## Core Principle

ARA is not a screenshot dump. Each archived item should become a reusable implementation reference: small, structured, searchable, and meaningful outside the original source app or source context.
