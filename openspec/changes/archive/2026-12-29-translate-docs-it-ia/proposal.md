# Proposal

## Why

The repository has a complete English documentation set under `en/`, but `it/` and `ia/` currently contain only localized placeholder READMEs. Readers of Italian and Interlingua cannot access the CPU and 8-bit computer documentation in their language. Translating the existing Markdown documents establishes real Italian and Interlingua documentation sets while preserving the English source unchanged.

## What Changes

- Translate all 21 Markdown documents under `en/` into Italian under `it/` and into Interlingua under `ia/`, preserving the relative directory and file structure (for example `en/cpu/65xx/6502.md` → `it/cpu/65xx/6502.md` and `ia/cpu/65xx/6502.md`).
- Replace the placeholder `it/README.md` and `ia/README.md` with Italian and Interlingua translations of `en/README.md`, including localized two-level indices.
- Translate only Markdown documents. Do not translate or copy `.txt` files, source code, firmware, spreadsheets, images, binaries, or other `en/` assets.
- In translated Markdown, keep links to other translated Markdown documents within the same language tree. Rewrite links to images and any non-translated resource to point to the corresponding file under `en/` using a relative path.
- Preserve code blocks, CLI commands, file paths, variables, HTML/XML tags, and Markdown syntax unchanged; do not translate comments inside code unless explicitly requested.
- Translate Italian prose with clear, objective technical Italian. Translate Interlingua following Alexander Gode's grammar and IALA/IED vocabulary, including invariant verbs by person and number, invariant articles/adjectives, noun plurals, and standard international technical terms.
- Update the root `README.md` so its body continues to mirror `ia/README.md` after the required language-selection section.
- Modify `multilingual-repository-layout`: replace the placeholder-language requirement with translated-documentation requirements and allow language README indices to link non-translated resources to `en/`.
- **BREAKING**: None.

## Capabilities

### New Capabilities

- `technical-documentation-translation`: Defines translation coverage, source fidelity, link handling, Italian technical style, and Interlingua grammatical and lexical conventions for localized documentation.

### Modified Capabilities

- `multilingual-repository-layout`: Removes the requirement that `it/` and `ia/` remain translation-free placeholders and updates the language README index requirement to permit entries linking non-translated resources under `en/`.

## Impact

Affected files:

- 21 new Italian Markdown files under `it/` mirroring `en/` (including replacement of the `it/README.md` placeholder)
- 21 new Interlingua Markdown files under `ia/` mirroring `en/` (including replacement of the `ia/README.md` placeholder)
- `README.md` (mirrors the updated `ia/README.md` body)
- `openspec/specs/multilingual-repository-layout/spec.md` and the new `technical-documentation-translation` specification

No file under `en/` is modified. No non-Markdown resource is translated or duplicated.
