# Design

## Context

See `proposal.md` for motivation. The repository has parallel `en/`, `it/`, and `ia/` Markdown trees plus non-Markdown resources only under `en/`. Existing README indexes and several translated asset links hard-code `computer_8bit/` and `cpu/`; `CPU_templates/` is currently a top-level English-only directory. Apple documentation currently consists of an Apple landing README and an almost empty Apple I page.

## Goals / Non-Goals

**Goals:**

- Apply one consistent directory layout to all three language trees: `RetroComputer/` and `RetroCPU/`.
- Place all CPU templates under `en/RetroCPU/CPU_templates/` while keeping translated trees Markdown-only.
- Give Apple models isolated folders, concise sourced overview pages, and a DAI-style reference register.
- Keep all Markdown links, README indexes, guidelines, and specifications coherent after the move.

**Non-Goals:**

- Expand the Apple documentation beyond the initial 20-30 line overviews and the reference register.
- Translate or copy spreadsheet, image, or other non-Markdown files into `it/` or `ia/`.
- Archive downloaded Wikipedia pages in the repository.
- Change DAI technical content or CPU technical content beyond path-related link updates.

## Decisions

### Exact directory names

Use the directory names `RetroComputer/` with its capitalization, `RetroCPU/` without a space, and `AppleIII/` for the Apple /// model because POSIX filesystems cannot store `/` in a single directory name. Visible link text may still use `Apple ///`. `RetroCPU` contains no spaces, so Markdown link targets use plain directory paths without percent-encoding.

Alternative considered: a spaced directory name. Rejected to keep paths and Markdown link targets simple.

### Move existing content instead of copying

Use Git-aware moves so history is preserved:

- `computer_8bit/` → `RetroComputer/` in all language trees.
- `en/CPU_templates/` → `en/RetroCPU/CPU_templates/`.
- `cpu/` → `RetroCPU/` in all language trees, after moving the templates into the English CPU tree.

Translated asset links that target English resources are rewritten relative to the new paths, notably DAI `Hardware.md` image references and 6502EX concept image references. Links inside DAI documents to sibling DAI pages remain unchanged.

### Apple I page location

Move the existing Apple I page to `RetroComputer/Apple/AppleI/AppleI.md` in each language tree, normalizing the basename capitalization to match the folder and the requested `AppleI.md` name. Update links from the Apple README and add the new page to the `AppleI/README.md` overview as the related detailed document.

Alternative considered: keep `appleI.md` as the basename. Rejected to avoid a case mismatch between the folder and file names.

### One concise overview per model folder

Each of `AppleI/`, `Apple2/`, and `AppleIII` gets a `README.md` in `en/`, `it/`, and `ia/`.

- `AppleI/README.md`: Apple I overview.
- `Apple2/README.md`: Apple ][, Apple ][+, Apple //e, Apple //c, and Apple IIGS overview using a short subsection or bullet list per model.
- `AppleIII/README.md`: Apple /// overview.

Each overview body is 20-30 Markdown content lines (excluding the H1 and blank lines where practical), written in English first and translated with matching structure in Italian and Interlingua. The content is a concise factual synthesis from the linked Wikipedia articles; the full articles are not copied or saved. The Apple II overview necessarily compresses each of its five models to only its defining characteristics.

### Apple reference register

Create `RetroComputer/Apple/REFERENCE.md` in all three language trees, modeled on `DAI/REFERENCE.md`. Use one H2 per English Wikipedia article:

- Apple I
- Apple II
- Apple II Plus
- Apple IIe
- Apple IIc
- Apple IIGS
- Apple III

Each entry has `- URL: <...>`, `- Accessed: 2026-12-31`, and `- Used in: [README.md](.../README.md)` metadata bullets. `Used in` links point within the same language tree: Apple I to `AppleI/README.md`, the five Apple II family articles to `Apple2/README.md`, and Apple III to `AppleIII/README.md`. Keep heading anchors stable and allow future entries without changing existing entries.

### Navigation and documentation metadata

The `RetroComputer/Apple/README.md` page becomes the index for the three model folders and `REFERENCE.md`. Root and language README indexes are updated to the new paths, including a direct `RetroCPU/CPU_templates/` link from `it/` and `ia/` to the English templates. `AGENTS.md` path examples and reference rules are updated to use the new layout and to document the Apple register alongside DAI.

### Specification path synchronization

The `multilingual-repository-layout` and `dai-reference-documentation` deltas update all path-specific requirements so archived specs no longer point at removed directories. New Apple behavior is captured in the new `apple-documentation` capability.

## Risks / Trade-offs

- **Case-sensitive naming mismatch (`RetroCPU` versus differently cased or spaced variants)** → use the exact `RetroCPU` name across directories, READMEs, specs, and guidelines, and validate every relative link after moving.
- **Moved English assets break translated image links** → search all `en/computer_8bit/` and `en/cpu/` references and rewrite them to `en/RetroComputer/` and `en/RetroCPU/`.
- **Wikipedia facts change or are over-compressed** → fetch the current articles during implementation, state the fixed access date, and limit summaries to stable identifying facts rather than volatile pricing or detailed specifications.
- **20-30 line limit is hard across translations** → use the same short structure in all languages and verify line counts after translation.
- **The visible model name `Apple ///` contains slashes** → use `AppleIII/` for the filesystem directory, keep `Apple ///` as link text, and verify every link to the directory resolves.
- **Specs retain stale old paths** → update the two affected capability specs through delta files and run strict validation.

## Migration Plan

1. Move and rename the directories in `en/`, `it/`, and `ia/`, relocate the templates into `en/RetroCPU/CPU_templates/`, and update all relative links and README indexes.
2. Create the Apple model folders, move the Apple I pages, add the English overview pages and translations, and add the three `REFERENCE.md` registers.
3. Update `AGENTS.md` and any remaining path references.
4. Validate Markdown coverage, link resolution, line counts, translations, README mirroring, and OpenSpec validation.

Rollback is a Git revert of the implementation commit(s); no data or external state is modified.
