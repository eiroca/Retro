# Tasks

## 1. README and root landing page

- [x] 1.1 Translate `en/README.md` into `it/README.md` and `ia/README.md`, keeping the canonical language labels/order, translating the intro and index summaries, pointing `cpu/` and `computer_8bit/` to local translated directories, and pointing `CPU_templates/` to `../en/CPU_templates/`; verify both files have a first-section language selector, localized prose, and all index links resolve.
- [x] 1.2 Replace root `README.md` with an exact copy of `ia/README.md`; verify with `cmp README.md ia/README.md` and inspect that the language section appears exactly once immediately after the H1.

## 2. CPU 65xx documentation

- [x] 2.1 Translate `en/cpu/65xx/README.md`, `6502.md`, `6502_extra.md`, `65C02.md`, `65816.md`, `65xx_tree.md`, and `cores.md` into matching `it/` and `ia/` paths; verify all 14 files exist, Markdown tables/lists match source structure, code tokens and technical identifiers are preserved, and existing unresolved source links remain unchanged.
- [x] 2.2 Translate `en/cpu/65xx/concept/65020.md` and `6502ex.md` into matching `it/` and `ia/` paths; verify the fenced code block in `65020.md` is unchanged, `6502ex` image links point to the corresponding `en/` files and resolve, and all prose is localized without translator notes.

## 3. CPU z80xx documentation

- [x] 3.1 Translate `en/cpu/z80xx/README.md`, `8080.md`, and `8085.md` into matching `it/` and `ia/` paths; verify all 6 files exist, links to local translated siblings resolve, tables keep the same row/column structure, and opcodes/mnemonics/hex values and code tokens are unchanged.

## 4. 8-bit computer documentation

- [x] 4.1 Translate `en/computer_8bit/README.md`, `Apple/README.md`, `Apple/appleI.md`, and `CPM/README.md` into matching `it/` and `ia/` paths; verify all 8 files exist, localized directory links resolve within each language tree, and headings/structure match the sources.
- [x] 4.2 Translate `en/computer_8bit/DAI/README.md`, `DAI/DAI.md`, and `DAI/KEN-DOS_OperatingManual.md` into matching `it/` and `ia/` paths; verify all 6 files exist, the `img/palette.png` link resolves to the `en/` asset, the existing unresolved `ROM_Index.md` link is preserved unchanged, and tables/headings/code tokens remain intact.

## 5. Integration verification

- [x] 5.1 Verify complete Markdown coverage and scope: every `en/**/*.md` has matching `it/` and `ia/` files, no non-Markdown files were copied into `it/` or `ia/`, and no file under `en/` changed.
- [x] 5.2 Verify all relative Markdown links in translated files resolve whenever their English source target resolves (including images/assets pointing to `en/`), and inspect translated prose for Italian technical style and Interlingua Gode/IALA grammar (verb endings, invariant `le`/`un` and adjectives, noun plurals, technical lexicon).
- [x] 5.3 Run `openspec validate translate-docs-it-ia --strict --type change` and verify it passes with no errors.

## Workflow follow-up

- Archive the change after review and verification.
