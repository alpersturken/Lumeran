---
name: write-lumeran-story
description: Support fiction writing for the Lumeran workspace by maintaining story continuity files and chapter files. Use when Codex is asked to write, continue, revise, or organize Lumeran story content; add a chapter; update characters, items, plot metadata, or chapter summaries; or apply the workspace convention using characters.md, items.md, index.md, and "Chapter 001.md" style files.
---

# Lumeran Story Writing

Use this skill to keep Lumeran narrative work consistent across chapter drafts and auxiliary files.

## Core Files

- `characters.md`: Keep brief descriptions of every relevant character.
- `items.md`: Track important artifacts, objects, locations, and other recurring story elements.
- `index.md`: Keep the story title, short plot summary, and chapter list with concise descriptions.
- `Chapter 001.md`, `Chapter 002.md`, etc.: Store chapter text in sequentially numbered files.

## Workflow

1. Inspect the workspace before writing.
   - Read existing `characters.md`, `items.md`, `index.md`, and relevant chapter files.
   - Use existing auxiliary files to preserve continuity, names, tone, and plot state.
   - Update the skill when the user provides new Lumeran style or story rules, and retain those updates unless the user explicitly states otherwise.
   - For prose tone and style, also use `Skills/WritingStyle.md` as the persistent Lumeran writing rule set.
   - Before any writing, editing, or analysis involving magic, read `Resources/Lumeran Buyu Sistemi.md` and treat it as the current magic-system authority.
2. Determine whether the request starts a new story, continues an existing story, or revises existing content.
3. For a new story, create or update `characters.md`, `items.md`, and `index.md` first, then ask the user to confirm the setup before writing chapter prose.
4. For an existing story, update auxiliary files as needed before or alongside chapter work.
5. Write chapter files using the exact pattern `Chapter 001.md`, incrementing the number from existing chapters.
6. Keep chapter titles concise and add or update the matching chapter entry in `index.md`.

## Decision Points

- If chapter number or placement is unclear, infer the next chapter from existing files when safe; otherwise ask a targeted question.
- If a requested chapter depends on missing story facts, ask only for the facts needed to continue.
- If the user asks for large new chapter content for a new story, confirm the auxiliary-file setup and major beats before drafting.
- If the user asks for revision, clarify whether to overwrite the existing chapter file or create a new version only when the request does not make that clear.

## Quality Bar

- Preserve continuity across character descriptions, item references, plot state, and chapter summaries.
- Keep auxiliary files concise and useful for future writing.
- Avoid inventing contradictions when existing files establish facts.
- Match the language, tone, and style already present unless the user requests a change.
