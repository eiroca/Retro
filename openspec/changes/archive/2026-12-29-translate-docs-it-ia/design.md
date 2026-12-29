# Design

## Context

The repository has 21 Markdown files under `en/` (4,084 lines) plus non-Markdown resources such as images, spreadsheets, source code, firmware, and `.txt` files. `it/` and `ia/` currently contain only placeholder READMEs. The root `README.md` mirrors `ia/README.md` per the existing layout spec. The user selected translating only Markdown, with links to `en/` for images and non-translated resources. See `proposal.md` for motivation.

## Goals / Non-Goals

**Goals:**

- Produce Italian and Interlingua counterparts for all 21 English Markdown files at identical relative paths.
- Preserve technical accuracy, Markdown structure, code, commands, paths, variables, tags, and links.
- Provide working relative links: local for translated Markdown, to `en/` for non-translated resources.
- Localize `it/README.md` and `ia/README.md` and keep the root README mirrored to `ia/README.md`.
- Apply the requested Italian technical style and Interlingua Gode/IALA conventions.

**Non-Goals:**

- Translating `.txt` files, source code, comments in code, spreadsheets, images, binaries, or firmware.
- Copying non-Markdown resources into `it/` or `ia/`.
- Fixing broken links that already exist in the English source.
- Adding automated translation tooling or a build/generation step.

## Decisions

### Scope and path mapping

Translate exactly the Markdown files under `en/` to matching paths in `it/` and `ia/`. This includes `en/README.md` → `it/README.md` and `ia/README.md`, replacing the current placeholder READMEs, and:

- `en/cpu/`: `README.md`, `65xx/README.md`, `65xx/6502.md`, `65xx/6502_extra.md`, `65xx/65C02.md`, `65xx/65816.md`, `65xx/65xx_tree.md`, `65xx/cores.md`, `65xx/concept/65020.md`, `65xx/concept/6502ex.md`, `z80xx/README.md`, `z80xx/8080.md`, `z80xx/8085.md`.
- `en/computer_8bit/`: `README.md`, `Apple/README.md`, `Apple/appleI.md`, `CPM/README.md`, `DAI/README.md`, `DAI/DAI.md`, `DAI/KEN-DOS_OperatingManual.md`.

All `.txt`, code, and asset files under `en/` remain only under `en/`.

### Link rewrite rules

For every local Markdown link in a translated file:

1. External URLs, `mailto:` links, and pure anchors remain unchanged.
2. A link to an existing translated Markdown file keeps its relative target inside the same language tree.
3. A link to a directory that exists locally because translated Markdown resides inside it keeps its relative target.
4. A link to any other existing resource under `en/` (images, spreadsheets, code, or a directory absent from the local tree such as `CPU_templates/`) is rewritten to the relative path of the corresponding file under `en/`. Anchors are preserved.
5. A link whose target does not exist under `en/` keeps its original target unchanged.

Example: `en/cpu/65xx/concept/6502ex.md` links to `6502ex_fig01.png`; the translated file at the same path under `it/` or `ia/` links to `../../../../en/cpu/65xx/concept/6502ex_fig01.png`. `it/README.md` links `CPU_templates/` to `../en/CPU_templates/`.

Alternatives rejected: copying assets (creates duplicated binaries and source code) and rewriting image links to a new shared directory (outside requested scope).

### Preserve Markdown structure and technical tokens

Translations must preserve heading levels, list nesting, table rows and columns, emphasis, link destinations (subject to the rewrite rules), and code fences. Translate prose, headings, table prose cells, list items, and image alt text. Keep code fences, inline code, commands, file paths, variables, HTML/XML tags, register names, opcodes, hex values, mnemonics, product names (`MOS`, `Apple`, `CP/M`, `DAI`, `KEN-DOS`, CPU model numbers), and code comments unchanged. Do not translate comments in code blocks. Any source table cells containing only opcodes, mnemonics, flags, or machine notation remain unchanged; descriptive cells are translated.

Translation output contains only the translated document content: no translator notes, prefaces, or extra sections.

### Italian and Interlingua conventions

Italian uses a clear, objective manual tone with impersonal or imperative forms, standard Italian technical terminology, and retains universal acronyms and identifiers where an Italian equivalent is not established.

Interlingua follows Alexander Gode's grammar and IALA/IED vocabulary:

- Verbs invariant by person and number; infinitive `-ar`/`-er`/`-ir`, present `-a`/`-e`/`-i`, past `-ava`/`-eva`/`-iva`, future `-ara`/`-era`/`-ira`, past participle `-ate`/`-ite`/`-ite`.
- Invariant articles and adjectives: `le` and `un`; no gender/number agreement.
- Nouns pluralized with `-s` after a vowel and `-es` after a consonant.
- Preferred international vocabulary such as `computator`, `base de datos`, `rete`, `immagazinar`, `configurar`, `usator`, `systema`, `interfacie`, `implementar`, `expedir`; universal technical anglicisms without a settled equivalent remain unchanged.

### Localized READMEs and root mirror

`it/README.md` and `ia/README.md` are complete translations of `en/README.md`, including their language sections, introduction, and two-level indices. Language link labels stay canonical (`English (en)`, `Italiano (it)`, `Interlingua (ia)`) in the required order so the root language-selection requirement remains satisfied. Index entries for `cpu/` and `computer_8bit/` point to local translated directories; the `CPU_templates/` entry points to `../en/CPU_templates/`.

The root `README.md` matches `ia/README.md` exactly: same H1, one language-selection section immediately after it, and the same remaining content. This avoids duplicating the language section now that `ia/README.md` itself contains one.

### Existing broken links

The source already contains unresolved links (`ROM_Index.md` in `DAI.md`, `65xx.md` and `/computer/apple/...` links in `65xx_tree.md`). These targets are preserved unchanged in both translations, matching the spec requirement not to invent destinations.

## Risks / Trade-offs

- [Large translation diff and terminology drift] → Split translation work by area (README/root, `cpu/65xx`, `cpu/z80xx`, `computer_8bit`) and review terminology, headings, and tables against the source.
- [Relative paths to `en/` assets computed incorrectly at different depths] → Verify every rewritten link programmatically resolves to an existing file.
- [Interlingua grammar drift] → Review verb endings, invariant articles/adjectives, plural rules, and lexicon in each group against the stated conventions.
- [Markdown tables corrupted by translation] → Verify table row/column counts and preserved code tokens match the source.
- [Root README and `ia/README.md` drift] → Verify exact file equality after translating `ia/README.md`.

## Migration Plan

1. Translate `en/README.md` into `it/README.md` and `ia/README.md`, update their indices, and rewrite the `CPU_templates/` link to `en/`.
2. Translate the `en/cpu/65xx` and `en/cpu/z80xx` Markdown groups into matching `it/` and `ia/` paths, rewriting resource links to `en/`.
3. Translate the `en/computer_8bit` Markdown group into matching `it/` and `ia/` paths, rewriting image links to `en/`.
4. Copy the final `ia/README.md` content into root `README.md` so the two files match.
5. Verify coverage, absence of non-Markdown copies, unchanged `en/`, link resolution, Markdown structure, code preservation, and OpenSpec validation.

Rollback removes the new translated files, restores the previous placeholder READMEs if desired, and restores the root README from Git. No runtime state or generated artifacts are involved.
