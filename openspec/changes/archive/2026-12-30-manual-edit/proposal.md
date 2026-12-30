# Proposal

## Why

The manual edits to `en/computer_8bit/DAI/DAI.md` and `en/computer_8bit/DAI/Hardware.md` reorganized the DAI technical content (summary and block diagram in `DAI.md`, memory map and firmware modules in `Hardware.md`, sources moved to a `Reference` section), but left a broken anchor (`Hardware.md#Memory`), no index in `Hardware.md`, and stale Italian and Interlingua translations. The edits need link and reference verification, an index section for `Hardware.md`, and synchronized translations.

## What Changes

- Audit every relative link and `REFERENCE.md` anchor in the manually edited `en/computer_8bit/DAI/DAI.md` and `en/computer_8bit/DAI/Hardware.md`, fixing broken targets (for example `Hardware.md#Memory` to the actual `memory` anchor) and verifying that `REFERENCE.md` entries and their `Used in` links remain accurate.
- Add an index (contents) section at the beginning of `en/computer_8bit/DAI/Hardware.md`, after the title and source line, with links to the page's main sections whose anchors resolve.
- Update the Italian and Interlingua counterparts `it/computer_8bit/DAI/DAI.md`, `it/computer_8bit/DAI/Hardware.md`, `ia/computer_8bit/DAI/DAI.md`, and `ia/computer_8bit/DAI/Hardware.md` to mirror the revised English content and structure, including the localized index and corrected local links/anchors.
- Update the `dai-reference-documentation` specification to reflect the reorganized hardware/DAI page split, the `Hardware.md` index, and link/reference integrity.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `dai-reference-documentation`: update the hardware reference page requirement for the manual reorganization (summary and block diagram in `DAI.md`, memory map and firmware modules in `Hardware.md`) and add requirements for the `Hardware.md` index and for resolving links and references in the edited pages.

## Impact

Affected documentation:

- `en/computer_8bit/DAI/DAI.md`, `en/computer_8bit/DAI/Hardware.md`
- `it/computer_8bit/DAI/DAI.md`, `it/computer_8bit/DAI/Hardware.md`
- `ia/computer_8bit/DAI/DAI.md`, `ia/computer_8bit/DAI/Hardware.md`
- `en/computer_8bit/DAI/REFERENCE.md` only if a `Used in` line needs correction
- `openspec/specs/dai-reference-documentation/spec.md` after archive

No source code or non-Markdown asset is modified, and the existing manual content of the two English pages is preserved except for the index and link/reference fixes.
