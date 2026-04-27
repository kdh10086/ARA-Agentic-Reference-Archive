# GUI Reference Index

This index tracks the GUI reference corpus by functional category for the target AI-integrated note-taking app.

## design-reference

- (for example) `Design reference` | `design-reference` | [content-first-document-thumbnail-grid](./design-reference/content-first-document-thumbnail-grid): folder-internal document thumbnail grid with metadata-rich file cards. Focus: static file-card layout plus thumbnail-selection policy. Captured value: previews should prefer the first annotated or content-bearing page instead of always using PDF page 1. Relevance: improves recognition-first browsing in dense PDF study folders where many covers look similar. Tags: design-reference, document-library, folder-grid, document-cards, thumbnail-generation, content-aware-thumbnail, metadata-layout, favorite-icon, pdf-library

## document-reading

- (for example) `Transition reference` | `document-reading` | [open-document-details-popover](./document-reading/open-document-details-popover): opens a compact document metadata popover from the centered title area in the editor. Focus: tapping the top-center document title and chevron. Captured value: quick file identity and status inspection plus a nearby move-folder action without leaving the reading/editing context. Relevance: supports lightweight document management and metadata checks while staying on the active page. Tags: transition-reference, document-reading, document-details, metadata-popover, title-anchor, file-info, move-folder, editor-chrome

## ai-interaction

- (for example) `Transition reference` | `ai-interaction` | [open-custom-summary-prompt-modal](./ai-interaction/open-custom-summary-prompt-modal): opens a centered prompt-authoring modal from the summary settings menu. Focus: tapping `직접 프롬프트 작성` inside the summary settings popover. Captured value: progressive disclosure from compact summary settings into a keyboard-focused freeform instruction surface for user-guided summarization. Relevance: supports transcript-based summary conditioning in GenNotes while preserving the page-grounded sidebar workflow and the `supergemma4 E4B` model position. Tags: transition-reference, ai-interaction, assistant-sidebar, summary-tab, custom-summary-prompt, prompt-modal, summary-settings, keyboard-focus, supergemma4-e4b

## audio-stt

- (for example) `Transition reference` | `audio-stt` | [start-audio-recording](./audio-stt/start-audio-recording): starts in-editor audio recording and replaces the idle trigger with a recording-status pill containing stop control and elapsed time. Focus: top-left audio recording button in the note editor. Captured value: recording activation without leaving the editing workspace, with persistent top-bar status. Relevance: supports simultaneous note-taking and audio/STT capture during study or lecture workflows. Tags: transition-reference, audio-stt, audio-recording, recording-start, recording-status-pill, elapsed-time, in-editor-recording

## import-export

- (for example) `Transition reference` | `import-export` | [open-create-import-popover](./import-export/open-create-import-popover): opens a create/import action popover from the home placeholder. Focus: `신규...` launcher in the document library. Captured value: in-place create-or-import action grouping. Relevance: supports low-friction notebook, folder, and import entry points. Tags: transition-reference, import-export, create-menu, import-menu, popover

## page-navigation

- (for example) `Transition reference` | `page-navigation` | [drill-down-into-folder-grid](./page-navigation/drill-down-into-folder-grid): opens a folder while preserving the same grid-based browsing layout. Focus: folder tile in the document library. Captured value: same-layout hierarchical drill-down with title and back affordances. Relevance: supports low-friction navigation through nested study folders. Tags: transition-reference, page-navigation, folder, drill-down, grid

## playback-review

- (for example) `Transition reference` | `playback-review` | [enter-audio-recordings-edit-mode](./playback-review/enter-audio-recordings-edit-mode): switches the audio details popover from normal recordings browsing into a multi-select edit state. Focus: `편집` action in the open audio details popover. Captured value: in-place batch-selection workflow for recorded clips with conditional export action enablement. Relevance: supports lightweight audio clip management and batch export without leaving the playback review surface. Tags: transition-reference, playback-review, audio-playback, recordings-list, edit-mode, multi-select, batch-export, audio-popover

## settings

- (for example) `Transition reference` | `settings` | [create-custom-template-group](./settings/create-custom-template-group): creates a new custom template group after confirming the naming flow. Focus: template group creation result. Captured value: post-creation empty-group state inside template management. Relevance: supports organizing reusable notebook template groups. Tags: transition-reference, settings, template-group, creation, template-management
