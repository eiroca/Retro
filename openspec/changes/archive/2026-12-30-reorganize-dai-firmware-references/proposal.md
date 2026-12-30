# Proposal

## Why

The `ROM ROM_Index` section makes `en/computer_8bit/DAI/DAI.md` much longer than its other technical sections and mixes hardware reference content with a large firmware listing. The `Documentation` paragraph in the same file is a list of reference sources rather than technical information about the computer. `REFERENCE.md` also needs a common entry style because future sources may be web pages, magazines, or printed manuals without a URL.

## What Changes

- Create `en/computer_8bit/DAI/Firmware1.1.md` containing the contents of the `ROM ROM_Index` section from `DAI.md`, with its source reference in the first lines after the title.
- Add the `DAInamic 18 (October 1983)` source entry to `REFERENCE.md` for the ROM index data.
- Move the `Documentation` list from `DAI.md` into `REFERENCE.md` as the `DAI documentation` reference entry, preserving its items.
- Replace the extracted ROM index and documentation content in `DAI.md` with brief links to `Firmware1.1.md` and to the documentation entry in `REFERENCE.md`.
- Add `Firmware1.1.md` to the DAI language READMEs.
- Define one uniform style for all `REFERENCE.md` entries (heading plus ordered metadata bullets, supporting both online URLs and offline citations) and update the repository guidelines accordingly.
- Mirror the new and changed Markdown documents in `it/` and `ia/`.
- **BREAKING**: None.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `dai-reference-documentation`: Extends the reference register to cover web, magazine, and documentation sources with one consistent entry format, adds the extracted firmware ROM index page requirement, and records that the documentation inventory lives in `REFERENCE.md` with links from `DAI.md`.

## Impact

Affected documentation and guidelines:

- `en/computer_8bit/DAI/Firmware1.1.md` (new)
- `en/computer_8bit/DAI/DAI.md`
- `en/computer_8bit/DAI/REFERENCE.md`
- `en/computer_8bit/DAI/README.md`
- `it/computer_8bit/DAI/Firmware1.1.md` (new), `it/computer_8bit/DAI/DAI.md`, `it/computer_8bit/DAI/REFERENCE.md`, `it/computer_8bit/DAI/README.md`
- `ia/computer_8bit/DAI/Firmware1.1.md` (new), `ia/computer_8bit/DAI/DAI.md`, `ia/computer_8bit/DAI/REFERENCE.md`, `ia/computer_8bit/DAI/README.md`
- `AGENTS.md`
- `openspec/specs/dai-reference-documentation/spec.md` (via change delta)

No source code or non-Markdown asset is modified.
