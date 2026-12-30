# Design

## Context

The user manually reorganized `en/computer_8bit/DAI/DAI.md` and `en/computer_8bit/DAI/Hardware.md`:

- `DAI.md` now holds the hardware summary table and block diagram, cites `REFERENCE.md#dai-development-hardware-documentation`, uses a consolidated memory map, and points to `Hardware.md` and `Firmware1.1.md`.
- `Hardware.md` now opens with `## Memory`, contains the memory map, RAM/ROM addresses, firmware modules, devices, and the remaining hardware sections, and ends with a `# Reference` section listing the source attributions.
- The palette image moved to `Hardware.md` (`img/palette.png`, which exists under `en/`).

Current verification found one broken anchor: `DAI.md` links to `Hardware.md#Memory`, while the actual heading `## Memory` produces the slug `memory`. All other relative links and `REFERENCE.md` anchors in the two pages currently resolve, and `REFERENCE.md` `Used in` lines already mention the relevant pages. The Italian and Interlingua `DAI.md` and `Hardware.md` still contain the pre-edit structure and content.

See `proposal.md` for motivation.

## Goals / Non-Goals

**Goals:**

- Keep the user's manual English edits as the baseline and only fix link/reference defects and add the `Hardware.md` index.
- Add a navigable index at the top of `Hardware.md`.
- Bring `it/computer_8bit/DAI/DAI.md`, `it/computer_8bit/DAI/Hardware.md`, `ia/computer_8bit/DAI/DAI.md`, and `ia/computer_8bit/DAI/Hardware.md` into structural and content alignment with the revised English pages.

**Non-Goals:**

- Re-editing the technical content of the manual changes beyond link/reference fixes.
- Changing `REFERENCE.md` entries unless a `Used in` line is found inaccurate.
- Modifying any other DAI page, non-Markdown asset, or code.
- Adding an automated link checker to the repository; verification can be a one-off script.

## Decisions

### Preserve the manual reorganization and fix only broken targets

`DAI.md` keeps the summary/block diagram and `Hardware.md` keeps the detailed material and `# Reference` heading level. Only the broken anchor in `DAI.md` is corrected: `Hardware.md#Memory` becomes `Hardware.md#memory`. A slug-based check over every relative link, heading anchor, image path, and `REFERENCE.md` citation in both pages is used to confirm nothing else is broken and that each cited reference lists the page in `Used in`.

Alternative considered: moving the summary/block diagram back into `Hardware.md`. Rejected because the user deliberately made the reorganization and the spec will be updated to match it.

### Add an index section at the start of Hardware.md

A new `## Index` section is inserted after the title and source line and before `## Memory`. It contains a bullet list linking to the main sections of `Hardware.md` (for example Memory, Devices, Interrupts, Keyboard, Display, Sound and stereo, Paddles, Cassette, Generic Hardware, Reference, Checked against the French site). Links use the heading slugs of the page, so they resolve with standard Markdown heading anchors.

Alternative considered: an HTML table of contents or manually placed `<a id>` anchors. Rejected because plain Markdown heading links match the rest of the repository and require no extra markup.

### Mirror the revised pages in Italian and Interlingua

The four translated pages are updated from the revised English pages following the repository translation rules: all prose and headings translated, Markdown structure/table dimensions/code blocks/inline code preserved, local Markdown links kept within each language tree, and `REFERENCE.md` citations rewritten to the local translated entry anchors (`it`/`ia` `REFERENCE.md` already contain the matching translated headings). The index section is localized and its links target the translated heading anchors of that language's `Hardware.md`. The palette image link in the translations points to the existing English asset with the relative path `../../../en/computer_8bit/DAI/img/palette.png`, because images are not copied into `it/` or `ia/`.

Alternative considered: translating only the newly added index and leaving the rest of the translated pages stale. Rejected because the translations must mirror the English content and structure.

## Risks / Trade-offs

- Heading translations change anchor slugs → The index links in each language must be generated from that language's actual headings and verified with the same slug check.
- The `# Reference` heading is an H1 inside `Hardware.md` → Keep it as written by the user, include it in the index, and verify its anchor resolves.
- `REFERENCE.md` `Used in` lists could drift after the reorganization → Verify every citation from the two pages against the corresponding `Used in` line and update only if needed.
- Translation drift if headings are later renamed → Verify structure parity and all links after the translation updates; future heading changes must update the local index too.

## Migration Plan

1. Fix the broken anchor and verify links/references in the two English pages.
2. Add the `## Index` section to `en/computer_8bit/DAI/Hardware.md`.
3. Update the Italian and Interlingua `DAI.md` and `Hardware.md` translations to match.
4. Verify structure parity, links, references, translation coverage, and OpenSpec validation; archive the change to sync the spec.
5. Rollback is a normal revert of the documentation commit; there is no runtime migration.
