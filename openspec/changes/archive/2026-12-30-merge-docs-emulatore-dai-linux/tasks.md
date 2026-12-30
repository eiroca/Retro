# Tasks

## 1. Reference register

- [x] 1.1 Add `esp32-systems/dai` development documentation entries to `en/computer_8bit/DAI/REFERENCE.md` for `documents/development/hardware.md`, `sddos.md`, `semicompiler.md`, and `dai-files.md`, each with its URL, access date `2026-12-30`, and `Used in` links to `Hardware.md`/`DAI.md`/`DCE.md`, `SD-DOS.md`/`DAI.md`, `Semicompiler.md`, and `DAI-files.md` respectively; verify metadata order matches the uniform format and anchors are linkable.
- [x] 1.2 If the new pages retain clickable external URLs for sources cited inside the four upstream documents (for example Bruno Vivien's DAI site or the DAI-SD-DOS repository), add separate uniform `REFERENCE.md` entries for them and cite those entries from the pages; update `Used in` links accordingly.

## 2. English pages and navigation

- [x] 2.1 Create `en/computer_8bit/DAI/Hardware.md` from `documents/development/hardware.md` with an H1 title and a source line linking to its `REFERENCE.md` entry; preserve the summary, block diagram, memory map, RAM layouts, ROM banks, device address sections, interrupts, keyboard matrix, display/colours/modes, sound/stereo, paddles, cassette, connectors, power-on sequence, comparison notes, and memory/video sharing; verify all source sections, tables, code blocks, and source attributions are present.
- [x] 2.2 Reconcile `Hardware.md` with existing hardware material: keep detailed hardware material in `Hardware.md`, update `en/computer_8bit/DAI/DAI.md` with a brief link from the technical/memory/I/O sections and align or attribute conflicting summary details (`$FD06` bits, stack-overflow write trigger, spare range, etc.), and merge the `hardware.md` DCE-bus connector caveats into `en/computer_8bit/DAI/DCE.md` with attribution while linking `Hardware.md` to `DCE.md` for the full pinout; verify no detailed section is duplicated.
- [x] 2.3 Create `en/computer_8bit/DAI/SD-DOS.md` from `documents/development/sddos.md` with its source reference; preserve the two halves, BASIC integration (RAM vectors, input hook, command tables, REM commands), entry points, RAM table, DCE boot sequence, 8255 mode/ports, order/answer tables, byte handshake, save/load flow, file extensions, other commands, errors, and verification notes; rewrite `hardware.md` references to local links and preserve DAI-SD-DOS/manual attributions.
- [x] 2.4 Create `en/computer_8bit/DAI/Semicompiler.md` from `documents/development/semicompiler.md` with its source reference; preserve the encoding/run timing, memory layout, program and direct-command format, keyword/token tables, expressions/numbers/operators/types, prefix-order algorithm, symbol table, heap, statement operands, functions, interpreter/FOR/NEXT, lister, typing errors, `requiredType` quirk, tape format, and source map; rewrite `hardware.md` references to local links.
- [x] 2.5 Create `en/computer_8bit/DAI/DAI-files.md` from `documents/development/dai-files.md` with its source reference; preserve the record layout, type/extension/block table, block/checksum format and example, tape-only exclusions, converter/BASIC/machine-code notes, and `.dtp` composite tape reference; rewrite the `semicompiler.md` reference to a local link and preserve the `documents/tapes.md` reference appropriately.
- [x] 2.6 Update `en/computer_8bit/DAI/DAI.md` Storage Options with a brief `SD-DOS.md` link/mention without inventing performance figures, add a brief Software section linking `Semicompiler.md` and `DAI-files.md`, and update `en/computer_8bit/DAI/README.md` to index all four new pages; verify all links resolve.

## 3. Italian and Interlingua mirroring

- [x] 3.1 Update `it/computer_8bit/DAI/REFERENCE.md` and `ia/computer_8bit/DAI/REFERENCE.md` with the translated development documentation entries (and any retained external source entries) while keeping metadata field names/order and valid local anchors; verify `Used in` links point to local `Hardware.md`, `SD-DOS.md`, `Semicompiler.md`, and `DAI-files.md` as applicable.
- [x] 3.2 Create `it/computer_8bit/DAI/Hardware.md`, `SD-DOS.md`, `Semicompiler.md`, and `DAI-files.md` and the matching `ia/` files, translating prose/headings while preserving code blocks, identifiers, addresses, tables, and URLs and linking to the local `REFERENCE.md` anchors and local cross-references; verify structure matches the English pages.
- [x] 3.3 Mirror the `DAI.md`, `DCE.md`, and `README.md` updates in `it/computer_8bit/DAI/` and `ia/computer_8bit/DAI/`, including the reconciled hardware summaries/DCE-bus caveats and all four README links; verify all local links resolve.

## 4. Integration verification

- [x] 4.1 Verify every Markdown file under `en/computer_8bit/DAI/` including the four new pages has matching `it/` and `ia/` counterparts, no non-Markdown asset or source file was copied, all added relative links and reference anchors resolve, and every fact from the four `documents/development/*.md` sources is covered by the new pages or existing docs.
- [x] 4.2 Confirm no material from `documents/components/` is included in this change and that `DAI.md`/`DCE.md`/`Hardware.md` do not contain duplicated or contradictory overlapping sections.
- [x] 4.3 Run `openspec validate merge-docs-emulatore-dai-linux --strict --type change` and `openspec validate --specs`, and verify both pass.

## Workflow follow-up

- Archive the change after review and verification.
