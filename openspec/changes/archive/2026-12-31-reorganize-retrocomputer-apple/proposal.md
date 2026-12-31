# Proposal

## Why

The current `computer_8bit/` and `cpu/` directory names are inconsistent with the documentation topics they contain, `CPU_templates/` sits outside the CPU tree, and Apple documentation has neither dedicated model folders nor a reference register. Reorganizing these paths and adding sourced Apple overview pages makes the repository easier to navigate and keeps external references traceable in the same way as the DAI documentation.

## What Changes

- **BREAKING** Rename `computer_8bit/` to `RetroComputer/` in the `en/`, `it/`, and `ia/` language trees and update all navigation, asset links, specifications, and contributor guidance that reference the old path.
- **BREAKING** Move `en/CPU_templates/` into `en/cpu/CPU_templates/`, then rename `cpu/` to `RetroCPU/` in all three language trees, so the templates live at `en/RetroCPU/CPU_templates/`. Do not copy non-Markdown templates into `it/` or `ia/`.
- **BREAKING** Reorganize `RetroComputer/Apple/`: add `AppleI/`, `Apple2/`, and `AppleIII` folders, move the existing Apple I page into `AppleI/`, and update the Apple README navigation.
- Add one initial `README.md` inside each of the three Apple model folders. Each page is a 20-30 line summary:
  - `AppleI/README.md` summarizes the Apple I.
  - `Apple2/README.md` summarizes the Apple ][, Apple ][+, Apple //e, Apple //c, and Apple IIGS.
  - `AppleIII/README.md` summarizes the Apple ///.
- Base the summary pages on the seven English Wikipedia articles for those models, without storing downloaded copies of the articles in the repository.
- Add `en/RetroComputer/Apple/REFERENCE.md` with matching `it/` and `ia/` translations. Use the DAI reference format with an H2 entry for each Wikipedia article and stable anchors, `URL`, `Accessed`, and `Used in` metadata bullets.
- Update the root and language README indexes, translated links to moved English assets, `AGENTS.md`, and affected OpenSpec descriptions so no references to the old directory names remain.

## Capabilities

### New Capabilities

- `apple-documentation`: Defines the Apple model folder layout under `RetroComputer/Apple`, the initial model overview pages, and the Apple external-reference register.

### Modified Capabilities

- `multilingual-repository-layout`: Updates the required directory names and language README index entries for `RetroComputer/`, `RetroCPU/`, and the relocated `CPU_templates/`.
- `dai-reference-documentation`: Updates all DAI documentation paths from `en/computer_8bit/DAI/` to `en/RetroComputer/DAI/` after the directory rename.

## Impact

- Affected trees: `en/`, `it/`, and `ia/`, including all Markdown navigation and links to moved resources.
- Affected non-Markdown files: only the relocation of the five spreadsheet templates from `en/CPU_templates/` to `en/RetroCPU/CPU_templates/`; their contents remain unchanged.
- Affected metadata and guidance: root `README.md`, language READMEs, `AGENTS.md`, and OpenSpec specifications.
- Affected documentation behavior: readers gain Apple model folders, translated overview pages, and a stable Apple reference register; existing DAI and CPU documentation remains accessible at the renamed paths.
- External dependencies: English Wikipedia pages for Apple I, Apple II, Apple II Plus, Apple IIe, Apple IIc, Apple IIGS, and Apple III, cited by URL and access date only.
