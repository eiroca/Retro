# Design

## Context

The repository currently has `cpu/`, `computer_8bit/`, and `CPU_templates/` at the root, plus a root `README.md` that links to the first two. The documentation is in English, while `LICENSE`, `.gitignore`, and `openspec/` are repository metadata rather than language-specific content. The requested layout introduces `en/`, `it/`, and `ia/` at the first level without translating any content. See `proposal.md` for motivation.

## Goals / Non-Goals

**Goals:**

- Make language the top-level organizational axis for documentation.
- Keep all existing English content byte-for-byte intact and reachable by its existing internal relative links.
- Provide a first-section language selector, in the required order, at every top-level entry point.
- Keep the empty Italian and Interlingua directories present in version control without fabricating content.

**Non-Goals:**

- Translating README files or documentation.
- Adding Italian or Interlingua landing pages with prose.
- Introducing language tooling, build steps, or a documentation generator.
- Renaming or rewriting files moved under `en/`.

## Decisions

### Move all existing content directories under `en/`

Move `cpu/`, `computer_8bit/`, and `CPU_templates/` to `en/cpu/`, `en/computer_8bit/`, and `en/CPU_templates/`. Moving the content as complete directory trees preserves all internal relative links without edits. `CPU_templates/` is not translatable, but it supports the English CPU material and moves with it so the first level remains a clean language partition.

Alternative considered: keep language-neutral assets in a root `shared/` directory. Rejected because it adds a fourth top-level content directory not requested by the layout and requires updating any future references across languages.

### Keep non-content metadata at the repository root

`LICENSE`, `.gitignore`, and `openspec/` remain at the root because they apply to the repository as a whole. The root `README.md` remains the repository landing page and language portal.

### Root README as language portal; en/README.md as English landing page

The root `README.md` starts, immediately after its title, with a multilingual section listing `English (en)`, `Italiano (it)`, and `Interlingua (ia)` in that order, each linking to its top-level language directory. It retains a short repository description but delegates the existing CPU and 8-bit computer navigation to `en/README.md`.

`en/README.md` carries the same language section first, followed by the existing "Retro Computing / Information about retrocomputing" content and navigation links (`cpu`, `computer_8bit`), which resolve correctly from inside `en/`.

Alternative considered: keep all original links in the root README and point directly into `en/`. Rejected because the English directory would then lack a landing page for its language link, and the root README would mix portal and language-specific navigation.

### Use tracked placeholders for it/ and ia/

Create `it/.gitkeep` and `ia/.gitkeep` so the directories exist in Git without adding Italian or Interlingua prose. README links point to the directories (`it/`, `ia/`) rather than to nonexistent translated README files. Once translations are authored, the placeholder files can be removed and language-specific READMEs added.

Alternative considered: create minimal English-language placeholder READMEs inside `it/` and `ia/`. Rejected because it adds untranslated content inside language directories and could be mistaken for a translated landing page.

### Preserve relative-link validity

No links inside moved documentation need rewriting because each tree moves intact. Only links authored in the root README and `en/README.md` are new or updated to point at the new locations.

## Risks / Trade-offs

- [External links to old root paths such as `cpu/65xx/README.md` will break] → This is a deliberate breaking change; document it in the change summary and rely on the stable new paths under `en/`. A redirect layer is unavailable in a plain Git repository.
- [Language links to `it/` and `ia/` lead to placeholder directories with no readable landing page] → Accepted because translations are explicitly out of scope; placeholders reserve the required layout for future content.
- [The language selector is duplicated in root and `en/README.md`, creating drift risk] → The spec requires the same order and entries in both; verification checks the first section in each file.
- [Non-text `CPU_templates/` lives under `en/` despite being language-neutral] → Accepted for a clean top-level language split; it can be extracted later if other languages need shared access.

## Migration Plan

1. Move `cpu/`, `computer_8bit/`, and `CPU_templates/` under a new `en/` directory using Git-aware moves so history follows the files.
2. Create `it/` and `ia/` with `.gitkeep` placeholders.
3. Replace the root `README.md` with the language portal and add `en/README.md` with the language section plus the existing English navigation.
4. Verify the resulting top-level layout, that multi-language section ordering is correct in both READMEs, that existing English content is unchanged, and that all relative Markdown links in the root and English READMEs resolve to existing paths.
5. Rollback is the reverse move plus restoring the original README content; no application state or data migration is involved.
