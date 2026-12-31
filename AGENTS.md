# AGENTS.md

This file summarizes the specification and working conventions for agents contributing to this repository. The authoritative specs are:

- `openspec/specs/multilingual-repository-layout/spec.md`
- `openspec/specs/technical-documentation-translation/spec.md`
- `openspec/specs/dai-reference-documentation/spec.md`
- `openspec/specs/apple-documentation/spec.md`

If this file and a spec disagree, the spec is authoritative. Changes to requirements should go through the OpenSpec propose/apply/archive workflow.

## Repository layout

- The first-level language directories are `en/`, `it/`, and `ia/`, corresponding to English, Italian, and Interlingua (ISO 639-1: `en`, `it`, `ia`).
- All existing English documentation and its supporting assets live under `en/`.
- Language-neutral repository metadata stays at the repository root: `LICENSE`, `.gitignore`, `openspec/`, `AGENTS.md`, and the root `README.md`.
- `it/` and `ia/` contain translated **Markdown only**. Do not copy or translate `.txt` files, source code, firmware, spreadsheets, images, binaries, or other non-Markdown resources from `en/`.
- Every Markdown file under `en/` must have a counterpart at the same relative path in both `it/` and `ia/` (for example `en/RetroCPU/65xx/6502.md` → `it/RetroCPU/65xx/6502.md` and `ia/RetroCPU/65xx/6502.md`).
- Computer documentation lives under `RetroComputer/` and CPU documentation under `RetroCPU/` in each language tree; non-Markdown CPU templates live only under `en/RetroCPU/CPU_templates/`.
- Apple documentation is organized under `RetroComputer/Apple/` with model folders `AppleI/`, `Apple2/`, and `AppleIII/` in each language tree.
- Never modify or translate the English source files under `en/` as part of a translation change.

## README rules

### Root README

- `README.md` must have the same H1 as `ia/README.md`.
- Its first section after the H1 must be the language-selection section, listing languages in this exact order with ISO codes:
  1. English (`en`)
  2. Italiano (`it`)
  3. Interlingua (`ia`)
- Each language entry must link to the corresponding top-level `README.md` (`en/README.md`, `it/README.md`, `ia/README.md` from the repository root).
- After the language-selection section, the root README must reproduce the remaining content of `ia/README.md` (everything after the Interlingua language section), with relative link paths adjusted for the repository root.
- The root README must **not** duplicate the language-selection section; the language section appears exactly once, immediately after the H1.
- When `ia/README.md` changes, update `README.md` so it remains mirrored.

### Language READMEs

- Each language directory has a localized `README.md` containing an index of content directories up to two levels beneath that language directory.
- Every indexed entry must link to a Markdown page (use the target directory's `README.md` when it has no dedicated page) and include a summary of at most one line. Markdown links must never target a directory directly.
- Index entries for non-translated resources absent from that language directory (for example `RetroCPU/CPU_templates/`) must link to the corresponding `README.md` under `en/`.
- If a language directory has no local content directories, its index has no entries and shows a localized empty-index message.
- `en/README.md` preserves the English landing page and navigation links.

## Translation rules

### Fidelity and structure

- Translate all prose, headings, table descriptive cells, list items, and image alt text. Do not omit content and do not add translator notes or extra sections.
- Preserve exactly: fenced code blocks, inline code, CLI commands, file paths, variables, HTML/XML tags, code snippets, URLs, and code comments. Do not translate code comments unless explicitly requested.
- Preserve Markdown structure: heading levels, list nesting, table rows/columns, emphasis, and link syntax.
- Preserve technical identifiers, product names, register names, opcodes, mnemonics, hex values, and CPU model numbers.

### Cross-language links

- Links to translated Markdown documents stay relative within the same language tree.
- Links to images and other non-translated resources that exist under `en/` must use a relative path pointing to the corresponding file under `en/` (preserve `#anchors`).
- Links that are already unresolved in the English source must be preserved unchanged; do not invent targets.
- External URLs, `mailto:` links, and pure anchors remain unchanged.

### Italian style

- Use clear, objective technical Italian with an impersonal or imperative manual tone.
- Keep universal technical terms, acronyms, identifiers, and proper names when there is no established Italian equivalent (for example CPU, API, file-format names).

### Interlingua style

Follow Alexander Gode's grammar and IALA/IED vocabulary:

- Verbs are invariant by person and number.
- Infinitives: `-ar` / `-er` / `-ir`.
- Present: `-a` / `-e` / `-i` (e.g. `es`, `ha`, `face`).
- Past: `-ava` / `-eva` / `-iva`.
- Future: `-ara` / `-era` / `-ira`.
- Past participles: `-ate` / `-ite` / `-ite`.
- Articles and adjectives are invariant: use `le` and `un` with no gender or number agreement.
- Nouns form plurals with `-s` after a vowel and `-es` after a consonant.
- Prefer standard international vocabulary such as `computator`, `base de datos`, `rete`, `immagazinar`, `configurar`, `usator`, `systema`, `interfacie`, `implementar`, `expedir`.
- Keep universal technical anglicisms without a settled equivalent unchanged (for example API, JSON, Docker, webhook).

## Reference register rules

- `en/RetroComputer/DAI/REFERENCE.md` is the canonical register of external sources used by the DAI documentation, and `en/RetroComputer/Apple/REFERENCE.md` is the canonical register for the Apple documentation, with matching translated registers under `it/` and `ia/`.
- Every reference entry uses an H2 heading followed by metadata bullets in this consistent order when present: `URL` (online sources), `Citation` (printed/offline sources), `Published`, `Accessed`, and `Used in`. Each entry must include at least one source locator (`URL` or `Citation`) and a `Used in` line with relative links to the documents using it. Optional descriptive bullets or lists may follow the metadata.
- Keep metadata field names in English across all language versions so entries retain the same structure; translate headings, citations, descriptions, and list content.
- Add new external sources to the reference register and cite the corresponding entry from the document that uses it.
- Do not store downloaded copies of external articles in the repository; record their URLs, access dates, and usage in the corresponding `REFERENCE.md`.

## OpenSpec workflow

- Specs live under `openspec/specs/`; active changes under `openspec/changes/`.
- Planning and implementation are separate: propose creates planning artifacts only; apply implements and ticks tasks; archive syncs specs and moves the change to `openspec/changes/archive/YYYY-MM-DD-<name>/`.
- Validate changes with `openspec validate <change-name> --strict --type change`.
- Validate main specs with `openspec validate --specs`.

## Verification checklist

Before considering documentation changes complete:

1. Every `en/**/*.md` has matching `it/**/*.md` and `ia/**/*.md` files.
2. No non-Markdown files were copied into `it/` or `ia/`; `en/` is unchanged.
3. All relative links resolve when their English source target resolves; asset links point to `en/`; unresolved source links are preserved.
4. Markdown structure, table dimensions, code fences, and inline-code spans match the English source.
5. No translator notes or untranslated prose remain.
6. Root `README.md` mirrors `ia/README.md` with a single language-selection section that links to the top-level language `README.md` pages; no Markdown link targets a directory directly.
7. `openspec validate <change-name> --strict --type change` and `openspec validate --specs` pass.
