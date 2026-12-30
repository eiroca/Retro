# Proposal

## Why

The upstream repository `esp32-systems/dai` has four development documents under `documents/development/`:

- `hardware.md`: DAI hardware architecture, memory and ROM layout, device registers, interrupts, keyboard, display, sound, paddles, cassette, connectors, power-on behaviour, and memory/video sharing;
- `sddos.md`: how SD-DOS replaces cassette storage and communicates with the DAI over the DCE bus;
- `semicompiler.md`: the DAI BASIC semi-compiler, encoded program format, expressions, symbol table, heap, execution, and listing;
- `dai-files.md`: the layout of DAI program files (`.dai`, `.bas`, `.bin`, `.tab`) and composite tapes (`.dtp`).

These details are mostly missing from `en/computer_8bit/DAI/`. The current DAI pages contain only summaries of the memory map, I/O devices, storage options, DCE bus, firmware ROM index, and KEN-DOS, without the detailed hardware reference, SD-DOS internals, BASIC encoding format, or program-file format.

## What Changes

- Replace the previous `documents/components/` scope: those files are no longer part of this change.
- Add four uniform entries to `en/computer_8bit/DAI/REFERENCE.md` for the four `documents/development/` sources, mirror them in `it/` and `ia/`, and preserve the source documents' own attributions (RM, FM, ROM source, SCH, Bruno Vivien's site, DAI-SD-DOS repository/manual).
- Create focused English pages under `en/computer_8bit/DAI/`, each citing its `REFERENCE.md` entry:
  - `Hardware.md` from `hardware.md`
  - `SD-DOS.md` from `sddos.md`
  - `Semicompiler.md` from `semicompiler.md`
  - `DAI-files.md` from `dai-files.md`
- Reconcile overlap with existing pages: `Hardware.md` holds the detailed hardware reference, `DAI.md` keeps a concise summary with links, and DCE-bus connector caveats from `hardware.md` are merged into `DCE.md` rather than duplicating the existing pinout. Conflicting existing details are aligned with the cited source or clearly attributed.
- Add brief links from `en/computer_8bit/DAI/DAI.md` to `Hardware.md` from the technical/memory/I/O sections, to `SD-DOS.md` from Storage Options, and to `Semicompiler.md` and `DAI-files.md` from a new Software section.
- Add the four new pages to the DAI language README indices.
- Mirror all new and updated Markdown files in `it/computer_8bit/DAI/` and `ia/computer_8bit/DAI/`, keeping the repository translation and cross-language link rules.
- **BREAKING**: None.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `dai-reference-documentation`: Adds the four `esp32-systems/dai` development documentation sources to the reference register and adds requirements for the hardware, SD-DOS, BASIC semi-compiler, and DAI program-files pages and their navigation from the main DAI page and language READMEs.

## Impact

Affected documentation:

- `en/computer_8bit/DAI/REFERENCE.md`
- `en/computer_8bit/DAI/DAI.md`
- `en/computer_8bit/DAI/DCE.md`
- `en/computer_8bit/DAI/README.md`
- `en/computer_8bit/DAI/Hardware.md` (new)
- `en/computer_8bit/DAI/SD-DOS.md` (new)
- `en/computer_8bit/DAI/Semicompiler.md` (new)
- `en/computer_8bit/DAI/DAI-files.md` (new)
- Matching new and updated files under `it/computer_8bit/DAI/` and `ia/computer_8bit/DAI/`
- `openspec/specs/dai-reference-documentation/spec.md` (via change delta)

No source code, emulator source, or non-Markdown asset is modified or copied.
