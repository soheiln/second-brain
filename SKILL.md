---
name: second-brain
description: Capture, research, organize, and maintain an Obsidian second brain using PARA and CODE. Use when the user asks to save notes, capture research, summarize sources into Obsidian, organize inbox material, create project/area/resource notes, triage a vault, or work with Obsidian Markdown, wikilinks, tags, templates, attachments, and second-brain workflows.
---

# Second Brain

Use this skill to work in an Obsidian vault as a PARA/CODE-based second brain.

## Vault Setup

- Ask for or infer the vault path before writing. Common clues include an explicit path from the user, an open workspace, or a known Obsidian vault directory.
- Obsidian stores notes as Markdown files in the vault. Prefer normal filesystem reads and writes.
- If filesystem sandboxing blocks vault access, request the minimum approval needed for the specific read or write.
- Do not assume any user-specific folder, import, template, or machine path exists.

Recommended top-level structure:

- `00 Inbox/` for raw captures and unsorted notes
- `10 Projects/` for active outcomes with a finish line
- `20 Areas/` for ongoing responsibilities and standards
- `30 Resources/` for reusable topics, references, and research
- `40 Archive/` for inactive projects, areas, and resources
- `90 Templates/` for reusable note formats
- `99 Attachments/` for files, images, PDFs, exports, and media

If the vault uses a different structure, respect the existing structure unless the user asks to reorganize it.

## Core Workflow

1. Identify the user's intent: quick capture, researched note, organizing/triage, project setup, area/resource maintenance, or synthesis from existing notes.
2. Inspect the vault before writing when duplication is likely. Use `rg --files` and `rg` against the vault to find related notes, existing project names, and link targets.
3. Route by actionability:
   - Use `00 Inbox/` when the destination is unclear, the capture is raw, or the user wants fast dumping.
   - Use `10 Projects/` when there is an active outcome with a definition of done.
   - Use `20 Areas/` when it supports an ongoing responsibility with no endpoint.
   - Use `30 Resources/` when it is reusable knowledge, research, references, ideas, or topic material.
   - Use `40 Archive/` only for inactive material or when the user asks to archive.
4. Preserve raw user text unless the user asks for cleanup. For research and synthesis, add a concise summary while keeping sources and useful excerpts discoverable.
5. Prefer Obsidian wikilinks (`[[Note Name]]`) for internal links. Add backlinks to relevant project, area, or resource notes when obvious.
6. Keep top-level folders stable. Create subfolders only when they reduce real friction, such as one folder per substantial active project.

## Note Conventions

Use readable filenames, sentence/title case, and safe filesystem characters. Avoid `# | ^ : %% [[ ]]` in filenames.

Default frontmatter:

```yaml
---
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: inbox
para: inbox
tags: []
---
```

Set `para` to `project`, `area`, `resource`, `archive`, or `inbox`. For research notes, include `source_urls` when useful:

```yaml
source_urls:
  - https://example.com
```

## Capture

For a quick capture:

- Create the note in `00 Inbox/` unless the user names a specific destination.
- Use the user's wording as the body.
- Add a short `## Next` section only if an obvious next action exists.
- Link to an existing project/area/resource if one is clearly relevant.

For imported or messy material:

- Do not over-sort on the first pass.
- Keep one note per coherent idea/message/reference.
- Create an index note when importing many notes or files.

## Research

When the user asks for research, a source-backed summary, or a URL capture:

- Browse when the user provides URLs, asks for current information, or sources may have changed.
- Save the output as a note under `30 Resources/` unless it clearly supports an active project.
- Include sections: `## Summary`, `## Key Points`, `## Sources`, and optionally `## Open Questions` or `## How This Might Be Useful`.
- Use short quotes sparingly and respect copyright limits. Prefer paraphrase plus source links.
- Add `tags: [research]` or more specific tags when useful.

## Projects

Create or update project folders under `10 Projects/Project Name/` for active outcomes. A project note should usually include:

```md
# Project Name

## Outcome

## Current State

## Next Actions

## Notes & Research

## Links
```

Keep project knowledge in Obsidian. Task execution can live elsewhere if the user uses a task manager or calendar.

## Reviews And Triage

For inbox reviews:

- Start from the vault inbox.
- Process each note into keep, merge, move, archive, or delete candidate.
- Be conservative with deletion. Ask before deleting notes unless the user explicitly requested cleanup with deletion.
- Move completed or inactive project material to the archive, preserving links.

## Conceptual Reference

For a refresher on the system and templates, read only what is needed:

- `references/second-brain-map.md`
- `references/note-templates.md`
