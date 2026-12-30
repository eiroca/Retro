# Design

## Context

The upstream repository `esp32-systems/dai` has four Markdown documents in `documents/development/`:

- `hardware.md`: "DAI Personal Computer: hardware", compiled from the reference manual (RM), firmware manual (FM), the V1.1 ROM source (ROM), and Indata schematics revision 7.1 (SCH), with a comparison against Bruno Vivien's DAI site;
- `sddos.md`: "SD-DOS: how it works and how it connects to the DAI", based on the SD-DOS source, manual, Arduino program, and the DAI-SD-DOS repository;
- `semicompiler.md`: "The DAI BASIC semi-compiler", describing BASIC encoding, memory layout, tokens, expressions, symbol table, heap, execution, listing, errors, tape format, and source files;
- `dai-files.md`: "DAI program files", describing `.dai`/`.bas`/`.bin`/`.tab` layouts, checksums, exclusions, and `.dtp` composite tapes.

The current DAI documentation under `en/computer_8bit/DAI/` covers the DCE bus, firmware ROM index, KEN-DOS, and brief memory/I/O/storage summaries in `DAI.md`, but not the detailed hardware reference, SD-DOS internals, BASIC encoding format, or DAI program-file layouts. `REFERENCE.md` already defines the uniform reference entry style.

## Goals / Non-Goals

**Goals:**

- Add the missing information from the four `documents/development/` sources as focused DAI Markdown pages.
- Register each source in `REFERENCE.md` using the established uniform entry format and cite it from the new pages.
- Preserve the source documents' original attributions and explicit notes where sources disagree.
- Reconcile overlapping material in `DAI.md` and `DCE.md` so facts are not duplicated or contradictory.
- Keep the DAI language READMEs and Italian/Interlingua documentation in sync.

**Non-Goals:**

- Merging any file from `documents/components/` (control link, CPU core, emulator, video emulation, floppy card, TICC, or WD1793 notes).
- Rewriting or correcting the upstream documents' technical claims beyond reconciling overlaps with existing DAI pages.
- Copying C/assembly source files, binaries, images, or other non-Markdown assets.
- Integrating unrelated upstream documents such as `documents/tapes.md`, `documents/roms.md`, or the other development notes.

## Decisions

### One focused page per document

To keep `DAI.md` readable, each source gets a dedicated page:

- `Hardware.md` <- `hardware.md`
- `SD-DOS.md` <- `sddos.md`
- `Semicompiler.md` <- `semicompiler.md`
- `DAI-files.md` <- `dai-files.md`

Each new page starts with an H1 title and a source line linking to the corresponding `REFERENCE.md` entry. Prose, headings, tables, code blocks, addresses, filenames, and technical identifiers are preserved; cross-references between these four source documents are rewritten to local relative links (`hardware.md` -> `Hardware.md`, `semicompiler.md` -> `Semicompiler.md`, `sddos.md` -> `SD-DOS.md`). Source-only paths such as `documents/reference/rom-source/` or `source/scripts/daitape.py` remain technical identifiers/text. External links to documents not in scope (for example `documents/tapes.md`) are preserved as source references or left unresolved according to the repository rules.

Alternative considered: appending the four documents to `DAI.md`. Rejected because `hardware.md` alone is nearly 400 lines and the combined material would make the main page unwieldy and mix hardware, storage, BASIC encoding, and file formats.

### Reference register entries

Add one entry per source document to `REFERENCE.md` using the established metadata order, for example:

```markdown
## esp32-systems/dai hardware documentation

- URL: <https://github.com/esp32-systems/dai/blob/main/documents/development/hardware.md>
- Accessed: 2026-12-30
- Used in: [Hardware.md](Hardware.md), [DAI.md](DAI.md), [DCE.md](DCE.md)

## esp32-systems/dai SD-DOS documentation

- URL: <https://github.com/esp32-systems/dai/blob/main/documents/development/sddos.md>
- Accessed: 2026-12-30
- Used in: [SD-DOS.md](SD-DOS.md), [DAI.md](DAI.md)

## esp32-systems/dai semi-compiler documentation

- URL: <https://github.com/esp32-systems/dai/blob/main/documents/development/semicompiler.md>
- Accessed: 2026-12-30
- Used in: [Semicompiler.md](Semicompiler.md)

## esp32-systems/dai program files documentation

- URL: <https://github.com/esp32-systems/dai/blob/main/documents/development/dai-files.md>
- Accessed: 2026-12-30
- Used in: [DAI-files.md](DAI-files.md)
```

The source documents cite their own external sources. Keep those attributions in the new pages as prose (RM, FM, ROM source, SCH, Bruno Vivien's site, DAI-SD-DOS repository and SD-DOS manual). If retained as clickable external URLs, add separate uniform entries in `REFERENCE.md` for them and cite those entries, rather than leaving unregistered external links. Translated registers keep the metadata field names and order while translating headings/descriptions; local pages link to local translated anchors.

### Hardware page and reconciliation with existing pages

`Hardware.md` becomes the detailed hardware reference from `hardware.md`: summary, block diagram, 48K memory map, main RAM arrangements, ROM banks and switching, device address sections (`$FB00`, `$FC00`, `$FD00`, `$FE00`, `$FF00`), interrupt table and stack-overflow behaviour, keyboard matrix, display line format/colours/modes, sound/stereo, paddles, cassette, connectors, power-on sequence, comparison notes, and memory/video sharing.

Existing material is reconciled instead of copied blindly:

- `DAI.md` keeps its concise technical/memory/I/O summary and adds a relative link to `Hardware.md`. Detailed registers, RAM arrangements, keyboard/display/sound/cassette material, and source comparison notes live in `Hardware.md`.
- Where `DAI.md` conflicts with `hardware.md` (for example the `$FD06` bit assignments, the `$F000-$F7FF` stack-overflow write trigger, or the `$F900-$FAFF` spare range), align the summary or explicitly link to the attributed `Hardware.md` description so both pages do not state contradictory facts.
- `DCE.md` retains the DCE-bus mode description and full pinout from the Electrickery source. Merge the `hardware.md` connector caveats (hand-altered scan pins, 31-pin schematic numbering differing on supply pins) into `DCE.md` with attribution; `Hardware.md` links to `DCE.md` for the full DCE pinout instead of duplicating it. Cassette, paddle, stereo, and RS232 connector tables remain in `Hardware.md`.

### Main page and README navigation

`DAI.md` gets:

- a link to `Hardware.md` near Technical Information / Memory Map / Memory Mapped I/O,
- a brief `SD-DOS` entry/link under Storage Options (without inventing storage-time figures absent from the source),
- a new brief `Software` section linking to `Semicompiler.md` (DAI BASIC semi-compiler) and `DAI-files.md` (program file and composite tape formats).

The English, Italian, and Interlingua DAI READMEs gain index entries for all four new pages. Every new and updated Markdown file is mirrored under `it/` and `ia/` with translated prose and local relative links; code blocks, identifiers, addresses, tables, and URLs keep their source form.

## Risks / Trade-offs

- `hardware.md` is source-attributed and records disagreements between RM, FM, ROM, and SCH -> Preserve those caveats and attributions rather than flattening them into unqualified claims.
- Existing `DAI.md`/`DCE.md` content may overlap or conflict with the source -> Reconcile explicitly; keep summaries in `DAI.md`/`DCE.md` and detailed material in `Hardware.md`, with cross-links.
- New pages contain many addresses, tables, and code snippets -> Preserve technical identifiers and structure; translation verification checks code fences, tables, and links against the English pages.
- Source relative paths refer to upstream files not present locally -> Keep them as technical text/unresolved references where they are not local Markdown pages; only rewrite links between the four new local pages.
- Translated `REFERENCE.md` anchors differ by language -> Each translated page links to its local translated anchor and link verification checks all.

## Migration Plan

1. Add the four development documentation entries (and any retained external source entries) to all three `REFERENCE.md` files.
2. Create `Hardware.md`, `SD-DOS.md`, `Semicompiler.md`, and `DAI-files.md` in English, citing their references and rewriting cross-references between the new pages.
3. Update `DAI.md`, `DCE.md`, and `README.md` with links, summaries, and reconciled caveats; mirror all changes under `it/` and `ia/`.
4. Verify coverage of the four source documents, translation counterparts, links, and OpenSpec validation; archive the change to sync the spec.
5. Rollback is a normal revert of documentation commits.
