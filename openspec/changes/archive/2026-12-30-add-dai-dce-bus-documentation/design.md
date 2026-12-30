# Design

## Context

`en/computer_8bit/DAI/DAI.md` is the main technical document for the DAI Personal Computer. It already contains memory maps, the memory-mapped I/O table (including `FE00-FEFF` as `8255 PIO (DCE bus)`), the ROM index, and a graphics section, but it does not describe the DCE-bus modes, port usage, or card pinout, and it has no storage option comparison or documentation inventory.

The Electrickery page `https://electrickery.nl/comp/dai/daidiv.html` covers exactly those missing topics, plus a monospaced pinout table and an image of a breadboard card. The repository also requires every English Markdown file to have Italian and Interlingua counterparts and keeps per-language README indices.

## Goals / Non-Goals

**Goals:**

- Integrate all missing facts from the Electrickery page into the DAI documentation without duplicating facts already present.
- Keep DCE-bus specifications in a dedicated `DCE.md` page, with a short summary and link from `DAI.md`.
- Establish `REFERENCE.md` as the single register of external references and cite it from the added material.
- Keep all three language trees, READMEs, and Markdown links consistent.

**Non-Goals:**

- Reworking or re-verifying existing DAI documentation beyond the missing content identified during comparison.
- Copying external images or other binary assets into the repository.
- Adding a build system or automated link checker.

## Decisions

### Put DCE-bus specifications in DCE.md and link them from DAI.md

The DCE-bus overview, operating modes, port A/B/C usage, pinout table, and breadboard image will live in a dedicated `en/computer_8bit/DAI/DCE.md` page. `en/computer_8bit/DAI/DAI.md` will contain only a brief description of the DCE-bus with a relative link to `DCE.md`. This keeps the main DAI page readable while giving the bus specifications their own focused document. The storage options table and documentation list stay in `DAI.md`, because they describe system-level capabilities and documentation rather than bus wiring.

Each imported section carries a short line linking to its entry in `REFERENCE.md`, while the original in-text attributions (DAI Reference Manual, DAInamic issues) are preserved verbatim.

`REFERENCE.md` will use one heading per source with a stable slug anchor, the source URL, an access date, and a note of where it is used. Example entry:

```markdown
## Electrickery DAI page

- URL: <https://electrickery.nl/comp/dai/daidiv.html>
- Accessed: 2026-12-30
- Used in: [DCE.md](DCE.md), [DAI.md](DAI.md)
```

Citations from `DCE.md` and `DAI.md` link to the anchor (for example `[Electrickery DAI page](REFERENCE.md#electrickery-dai-page)`). Future references can append new headings without changing existing anchors.

Alternative considered: keeping the full DCE-bus section inside `DAI.md`. Rejected because the user wants the bus specifications on their own page, and `DAI.md` is already a long reference document.

### Preserve the pinout in a fenced code block and link the image externally

The pinout on the source page is a preformatted ASCII table with two connector columns. It will remain a fenced code block with unchanged spacing and labels so alignment is preserved. The breadboard image will be referenced by its absolute source URL (`https://electrickery.nl/comp/dai/rwcfcard.jpg`) rather than downloaded, avoiding copying an external asset into `en/`.

### Mirror additions across languages and update README indices

The DAI documentation is translated under `it/` and `ia/`. `DCE.md` and `REFERENCE.md` are new English Markdown files, so `it/computer_8bit/DAI/` and `ia/computer_8bit/DAI/` will each receive translated `DCE.md` and `REFERENCE.md` files. Added sections in `DAI.md` will also be translated in both trees, with `DCE.md` and `REFERENCE.md` links remaining relative inside each language tree. Each DAI `README.md` gains index links to its local `DCE.md` and `REFERENCE.md`.

### Comparison before addition

During implementation the existing `en/computer_8bit/DAI/` tree will be searched for each topic (DCE, 8255, storage systems, documentation list). Facts already present remain untouched; only missing topics are inserted, and `DCE.md` can point to the existing 8255 memory-mapped entry in `DAI.md` instead of repeating it.

## Risks / Trade-offs

- Source-page technical wording contains minor inconsistencies (for example "address bus" and "an standard") → Keep the meaning faithful in the conversion and translate the prose; do not introduce technical claims not present in the source.
- Splitting DCE-bus details between `DAI.md` and `DCE.md` could drift → Keep the main-page mention to a short summary with a link, and verify in tasks that the full specifications appear only in `DCE.md`.
- Heading-based anchors could change if an entry title is edited later → Keep entry titles stable and verify links resolve; if a title must change, update all citing links in the same change.
- External image URL could stop resolving → The link is attributed to the source page so the original context remains discoverable.
- Translated citations could break if paths are copied blindly → Verify every relative link in `it/` and `ia/` points within the same language tree, with external URLs unchanged.

## Migration Plan

1. Implement the English `DCE.md`, `REFERENCE.md`, and `DAI.md` changes, then mirror them in `it/` and `ia/`.
2. Update the three DAI README files.
3. Validate links, translation coverage, and OpenSpec strict validation; archive the change to sync the new spec.
4. Rollback is a normal revert of the documentation commits; there is no runtime migration.
