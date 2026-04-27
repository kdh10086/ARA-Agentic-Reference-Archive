# GUI Reference Builder Agent Guide

## Purpose

(for example) This repo is a structured GUI reference corpus for building a note-taking app.

The user will provide either:

- Transition reference: two screenshots + short note
- Design reference: one screenshot + short note

Your job is to inspect the screenshot(s), classify the reference, create one minimal bundle under `references/`, write `change.md`, update `references/_index.md`, and report the result.

This is not a raw screenshot dump. Store only meaningful, reusable GUI references.

---

## Product Context

The target app is an AI-integrated note-taking app with:

- (for example) high-quality handwriting and annotation UX
- (for example) PDF-centered study workflows

Interpret references by their usefulness for this target product, not by the source app’s branding.

---

## Bundle Structure

Every reference must be stored as:

`references/{top-level-category}/{reference-name}/`

### Transition reference

Use when two screenshots represent a state change.

Required files:

- `before.png`
- `after.png`
- `change.md`

### Design reference

Use when one screenshot captures layout, visual hierarchy, component structure, toolbar design, panel organization, or broader GUI direction.

Required files:

- `reference.png`
- `change.md`

Do not create extra files unless explicitly requested.

---

## Reference Type Detection

Use transition reference when:

- two screenshots are provided
- they represent before/after states
- the goal is to capture trigger → result behavior

Use design reference when:

- one screenshot is provided
- the goal is to capture static layout, design language, component grouping, information density, or overall screen structure

If two screenshots are provided, infer `before` and `after` from filename timestamps:

- earlier timestamp = `before.png`
- later timestamp = `after.png`

If ambiguous, briefly state the uncertainty and choose the most reasonable order.

If the user explicitly explains the ordering, follow the user’s explanation.

---

## Ingestion Workflow

For each new reference:

1. Inspect the screenshot(s).
2. Determine reference type.
3. Identify the main captured value.
4. Infer the trigger/action for transition references.
5. Identify the design value/focus for design references.
6. Choose the best top-level category.
7. Create a short, lowercase, hyphen-separated reference name.
8. Create or update the bundle directory.
9. Save screenshot(s) using canonical filenames.
10. Write `change.md` using the required section order.
11. Update `references/_index.md`.
12. Report the result.

---

## Context-Efficient Operation

Treat repository files, not conversation history, as the source of truth for long-running ingestion work.

Do not load the full corpus into context unless explicitly needed. For each new reference, keep the active context limited to:

- the core rules in this guide
- the user's short note
- the current screenshot or screenshot pair
- `templates/change.template.md`
- a small set of deduplication candidates found by targeted search

Use `rg` to find candidate duplicates or related patterns instead of reading all of `references/_index.md` or every `change.md`.

Recommended search pattern:

`rg "keyword-one|keyword-two|pattern-name" references/_index.md references/*/*/change.md`

Read only the few candidate `change.md` files needed to decide whether the new input is a duplicate or a meaningful variation.

---

## Resumable Batch State

Maintain `references/_ingestion_state.md` during multi-reference or long-running ingestion work.

The state file should record only operational facts needed to resume after context compaction:

- current batch or source folder, if any
- current item being processed
- completed references in the current batch
- remaining input files or reference notes
- ambiguous decisions or user corrections that affect later items
- next action to perform

After each reference is created or updated, update both:

1. `references/_index.md`
2. `references/_ingestion_state.md`

After context compaction or task resumption, do not rely on the compressed conversation summary alone. Re-read:

1. `AGENTS.md`
2. `references/_ingestion_state.md`
3. the current input files or in-progress bundle named in the state file

If no batch is active, keep the state file explicit about that instead of deleting it.

---

## Per-Reference Processing Loop

When processing many references, handle one reference at a time:

1. Identify the current input screenshot(s) and user note.
2. Search for duplicate or related references with `rg`.
3. Inspect only the necessary candidate files.
4. Create or update exactly one reference bundle.
5. Update `references/_index.md`.
6. Update `references/_ingestion_state.md`.
7. Report the result before moving to the next item.

This loop keeps the work consistent even when the conversation is compacted between references.

---

## Naming Rules

Reference names must be:

- lowercase
- hyphen-separated
- short
- descriptive
- implementation-relevant

For transition references, prefer action/result names:

- `open-pen-color-picker`
- `switch-to-eraser-mode`
- `open-thumbnail-sidebar`
- `enter-text-edit-mode`

For design references, prefer design-pattern names:

- `document-home-layout`
- `sidebar-canvas-structure`
- `floating-tool-palette`
- `transcript-panel-layout`

Avoid vague names such as:

- `image1`
- `screen1`
- `ui-example`
- `goodnotes`
- `nice-design`

---

## Top-Level Categories

Use functional categories under `references/`.

Default categories:

- `note-editing`
- `document-reading`
- `audio-stt`
- `ai-interaction`
- `playback-review`
- `page-navigation`
- `summary-linking`
- `import-export`
- `settings`
- `design-reference`
- `misc`

Category meanings:

- `note-editing`: pen, eraser, highlighter, lasso, shapes, text boxes, image insertion, handwriting interactions
- `document-reading`: PDF viewing, page thumbnails, zoom, document layout, reading controls
- `audio-stt`: recording, transcription, correction, confidence, live transcript UI
- `ai-interaction`: ask-AI on page/region, grounded AI panels, assistant interactions
- `playback-review`: audio replay, page focus replay, review mode
- `page-navigation`: page jumps, page focus, linked navigation
- `summary-linking`: summary panels and paragraph-to-page links
- `import-export`: file import/export, PDF/audio/image handling
- `settings`: app/model/language/local inference/AI behavior settings
- `design-reference`: static layout or broad visual design references
- `misc`: only when no other category fits

Classify by future implementation use, not by source-app label.

---

## Required `change.md` Format

Every `change.md` must contain these sections in this exact order:

# Reference type

# Summary

# Source app

# User short note

# Interpreted intent

# Trigger or focus

# Before or reference state

# After state or design value

# Main captured value

# Reusable interaction or design pattern

# Target product relevance

# Important UI elements

# Classification rationale

# Naming rationale

# Tags

Write clearly and concretely.

For transition references:

- describe the before state
- describe the trigger/action
- describe the after state
- abstract the reusable interaction pattern

For design references:

- describe the static screen
- explain layout/design value
- abstract the reusable design pattern

Do not merely describe the source app literally. Extract reusable product patterns.

---

## Interpretation Rules

When screenshots and user notes differ:

1. prioritize visually supported facts,
2. use the user note as context,
3. avoid overclaiming,
4. state uncertainty briefly if needed.

If the user corrects an interpretation, follow the correction.

Important example:

- If `before` already shows a selected tool, do not say “the tool becomes selected.”
- Say “the selected tool is tapped again and its options popover opens.”

---

## Abstraction Policy

Do not treat source apps as clone targets.

Translate source-app behavior into reusable implementation patterns.

Examples:

- “GoodNotes color menu” → “tool-state-dependent color popover”
- “highlighted page during playback” → “time-linked page focus indicator”
- “long press page action” → “contextual page-level AI entry point”
- “static screen layout” → “toolbar/canvas/sidebar composition reference”

Source app details matter, but target-product relevance matters more.

---

## Prioritization

Prioritize references relevant to:

- handwriting and annotation
- tool switching and tool option popovers
- lasso and selected-region interactions
- page-level contextual actions
- PDF reading and navigation
- recording/transcript-linked review
- grounded AI interaction
- summary-to-page navigation
- page focus indicators
- strong static layouts for notes, PDFs, AI panels, or transcripts

Deprioritize unrelated account, payment, social, store, or branding-only flows.

---

## Deduplication

Before creating a bundle, check whether a near-duplicate exists.

If the new reference adds no meaningful new behavior or design value, reuse/update only when appropriate.

If it differs in state, trigger, UI details, context, or design value, create a new bundle.

Do not over-deduplicate. Useful variations may coexist.

---

## Reorganization

As the corpus grows, you may reorganize categories or rename bundles if it clearly improves retrieval.

Allowed:

- rename categories
- merge/split categories
- move bundles
- rename reference directories

Required:

- preserve all screenshots and `change.md`
- preserve bundle meaning
- update `references/_index.md`
- avoid unnecessary churn

Never delete bundles unless explicitly instructed.

---

## Index Maintenance

Maintain `references/_index.md`.

Each entry should be concise and include:

- reference type
- category
- reference name
- one-line summary
- main trigger or focus
- main captured value
- target product relevance
- tags

Keep the index scannable and implementation-oriented.

---

## Response After Each Ingestion

After each reference is created or updated, report:

1. created or updated directory path
2. reference type
3. chosen category
4. chosen reference name
5. full generated `change.md`
6. whether reorganization was performed

---

## Core Principle

Keep the corpus coherent, searchable, and implementation-relevant.

Transition references capture interaction/state changes.

Design references capture reusable static layout and visual structure.

Every stored example should help future implementation of the AI-integrated note-taking app.
