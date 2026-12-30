# Tasks

## 1. English link and reference verification

- [x] 1.1 Audit every relative link, heading anchor, and image path in `en/computer_8bit/DAI/DAI.md` and `en/computer_8bit/DAI/Hardware.md`, fix the broken `Hardware.md#Memory` anchor to `Hardware.md#memory`, and verify with a slug check that all links, anchors, and `img/palette.png` resolve.
- [x] 1.2 Verify each `REFERENCE.md` citation in `DAI.md` and `Hardware.md` resolves to an entry whose `Used in` line includes that page, and update `REFERENCE.md` only if an entry is inaccurate.

## 2. Hardware index

- [x] 2.1 Add a `## Index` section to `en/computer_8bit/DAI/Hardware.md` after the title/source line and before `## Memory`, listing links to the page's main sections, and verify every index link resolves to an existing heading anchor.

## 3. Italian and Interlingua translations

- [x] 3.1 Update `it/computer_8bit/DAI/DAI.md` and `it/computer_8bit/DAI/Hardware.md` to mirror the revised English content and structure, including the localized index, local links and `REFERENCE.md` anchors, and the palette image link to `../../../en/computer_8bit/DAI/img/palette.png`; verify heading structure, table dimensions, inline code, and link targets match the English pages.
- [x] 3.2 Update `ia/computer_8bit/DAI/DAI.md` and `ia/computer_8bit/DAI/Hardware.md` with the same parity requirements, localized Interlingua index, local links and `REFERENCE.md` anchors, and the palette image link to `../../../en/computer_8bit/DAI/img/palette.png`; verify heading structure, table dimensions, inline code, and link targets match the English pages.

## 4. Integration verification

- [x] 4.1 Verify every Markdown file under `en/computer_8bit/DAI/` still has matching `it/` and `ia/` counterparts, no non-Markdown asset was copied into `it/` or `ia/`, all relative links and heading anchors in the three DAI trees resolve, and the four updated pages have structural parity with English.
- [x] 4.2 Run `openspec validate manual-edit --strict --type change` and `openspec validate --specs`, and verify both pass.

## Workflow follow-up

- Archive the change after review and verification.
